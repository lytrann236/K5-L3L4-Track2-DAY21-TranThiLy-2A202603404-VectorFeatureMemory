# Báo cáo Lab 21: tra giao dịch tương tự trong luồng phê duyệt thẻ

Họ tên: Trần Thị Lý · MSSV: 2A202603404 · Mã học viên (`--team`): hv2a202603404

Máy đo: CPU Apple M2, số lõi 8 (Postgres ghim lõi 0–3, Qdrant ghim lõi 4–7), RAM 16 GB, hệ điều hành macOS 15.6.1, compose dùng: `compose.yaml`

Quy ước: mọi con số phải có trong `results/`. Ghi đường dẫn tệp và dòng (hoặc tham số) sau mỗi số. 3–5 trang, memo Phần E tối đa 1 trang.

## Phần A: ngân sách SLO

**A1.** Bảng chia ngân sách 100 ms:

| Bước trong luồng phê duyệt | Ước lượng (ms) | Lý do |
|---|---:|---|
| Mạng cổng thanh toán ↔ ngân hàng | 15 | Hai chiều qua mạng thanh toán, không kiểm soát được |
| Xác thực, giải mã thẻ | 5 | Thao tác mật mã ngắn trên phần cứng chuyên dụng |
| Rule (hạn mức, danh sách đen) | 10 | Tra bảng và cache |
| Tính feature | 10 | Chỉ dùng thông tin có trước giao dịch, đọc từ feature store |
| Tra vector | ≤ 25 (p99) | Bước mới, phụ thuộc kích thước bộ nhớ và tải đồng thời |
| Model chấm điểm | 15 | Gộp nhãn k hàng xóm với feature khác |
| Ghi log, audit | 5 | Ghi bất đồng bộ, chỉ tính thời gian đẩy vào hàng đợi |
| Trả kết quả | 5 | Đóng gói quyết định |
| Dự phòng | 10 | Dao động mạng, GC, giờ cao điểm; cộng p99 từng bước đã là ước lượng thận trọng |

Vì sao SLO đặt trên p99 chứ không phải trung bình: trung bình che các giao dịch chậm bất thường. Ở 2 000 TPS, 1% vượt ngưỡng là khoảng 20 giao dịch/giây bị chậm hoặc timeout. Ví dụ trong `results/ramp.csv`, ở `conc=64` trung bình là 23,93 ms (dưới 25) nhưng p99 là 170,29 ms.

**A2.** p50 và p99 của exact search trên PaySim (`results/fraud.csv`, dòng `index=none`): 5,42 ms và 8,73 ms (70 119 dòng × 10 chiều, 1 client; recall 1,0, catch@1% 0,8915). Có cần ANN ở quy mô này không, và từ quy mô nào thì bắt buộc: chưa cần. Exact quét toàn bộ nên thời gian tăng gần tuyến tính theo số dòng; ngoại suy 70 119 × 25 / 8,73 ≈ 200 800 dòng thì p99 chạm 25 ms. Ngưỡng thực tế còn thấp hơn vì số đo chỉ dùng 1 client, dưới tải đồng thời các truy vấn tranh CPU.

**A3.** Đầu gối trong `results/ramp.csv` và `results/ramp.png` (`pg-hnsw`, `ef_search=40`): từ 1 đến 4 client QPS tăng gần tỉ lệ (697 → 2 532). Từ 4 lên 8 client, QPS chỉ tăng 6,6% (→ 2 700) trong khi p99 gần gấp 3 (2,97 → 8,70 ms) và CPU lên 3,47/4 lõi, nên đầu gối nằm ở 4–8 client. Ở 16 client QPS đạt đỉnh 3 199, p99 13,41 ms, CPU 3,83/4. Từ 32 client QPS giảm, p99 vượt SLO (42,51 rồi 170,29 ms). Kiểm `L=X*R` so với `conc`: cột `L=X*R` bằng `conc` ở mọi bậc (1,00 … 64,04), vì benchmark là closed loop: client chỉ gửi request mới khi nhận xong request cũ. Giao dịch thẻ thật là open loop nên đuôi thực tế sẽ tệ hơn. Số replica cho 2 000 TPS giờ cao điểm, kèm cách tính: lấy 2 700 QPS (8 client, p99 8,70 ms) làm năng lực một máy để chừa CPU; ⌈2 000 / 2 700⌉ = 1, cộng 1 máy dự phòng (N+1) = **2 replica**. Bình thường mỗi máy chạy ~37% năng lực; khi một máy hỏng, máy còn lại ~74%, vẫn dưới đầu gối. Ước lượng thận trọng vì đo trên Cohere 768 chiều, khó hơn PaySim 10 chiều.

## Phần B: index và đánh đổi

**B1.** Bảng cấu hình (`results/sweep.csv`, QPS ở 8 client). Kèm `results/pareto.png`.

| engine | `--opt` | build (s) | dung lượng (MB) | RAM (MB) | `--set` rẻ nhất đạt recall ≥ 0,90 | recall | QPS |
|---|---|---:|---:|---:|---|---:|---:|
| `pg-hnsw` | mặc định (`m=16,ef_construction=64`) | 59,5 | 371,1 | 880,7 | `ef_search=20` | 0,9049 | 3 265,0 |
| `pg-vchordrq` | mặc định (`lists=300`) | 11,9 | 394,4 | 895,0 | `probes=10` | 0,9003 | 2 624,6 |
| `qd-int8` | mặc định (`m=16,ef_construct=64`) | 5,2 | 1 682,0 (đĩa) | 614,9 | `ef=32` | 0,9001 | 4 868,9 |

VectorChord so với HNSW (thời gian build và cái giá phải trả): VectorChord build nhanh hơn khoảng 5 lần (59,5 / 11,9 s). Ở recall ~0,90, QPS thấp hơn HNSW ~20%, nằm trong mức nhiễu của B2 nên chưa kết luận được. Ở recall ~0,95 thì rõ: `probes=20` (0,9542) được 1 786,0 QPS, còn `ef_search=40` (0,9537) trung bình ~2 812 QPS, tức VectorChord thấp hơn ~36%. Cơ chế: IVF phải quét trọn các cụm được chọn, nên tăng recall bằng `probes` làm chi phí tăng gần tuyến tính; đổi lại chỉ phải phân cụm một lần khi build, nhưng tâm cụm cần train lại khi dữ liệu trôi. `qd-int8` nhanh nhất (hơn HNSW ~49%) mà chỉ dùng 1,8–2,5 lõi so với 3,1–3,5 lõi của Postgres (`server_cores`): Qdrant duyệt đồ thị trên bản nén 1 byte/chiều trong RAM, rồi chấm lại ứng viên (`rescore=1`, `oversampling=2`) bằng vector gốc, không có chi phí SQL và đọc theo trang. Giữ cả bản gốc lẫn bản nén nên đĩa lớn nhất, nhưng RAM thấp nhất. `halfvec`: em không đo. Cả ba điểm chỉ vừa vượt 0,90, nên cấu hình chạy thật cần chừa khoảng an toàn.

**B2.** Ba lần chạy lại cùng một điểm (cấu hình: `pg-hnsw`, `ef_search=40`, `results/sweep.csv`): QPS 2 484,9; 2 875,6; 3 076,5 (trung bình ~2 812, chênh 591,6 ≈ 21%), p99 ở 8 client 5,89–11,08 ms; recall 0,9537 cả ba lần vì index cố định và tập truy vấn cố định nên kết quả tìm là tất định. Khác biệt tối thiểu đáng tin giữa hai cấu hình: QPS chênh trên ~20%. Ví dụ nhiễu: trong `qd-int8`, `ef=128` (4 526,2 QPS) lại nhanh hơn `ef=64` (3 888,5 QPS), trái cơ chế.

**B3.** Bảng PaySim (`results/fraud.csv`, hai giá trị là build 1 / build 2):

| index | tham số | recall@k | fill | catch@1% | AUC | p99 (ms) |
|---|---|---:|---:|---:|---:|---:|
| none | exact | 1,0000 | 1,00 | 0,8915 | 0,9796 | 8,73 |
| hnsw | m=16, ef_search=5 | 0,4674 / 0,4803 | 0,50 | 0,8416 / 0,8529 | 0,9526 / 0,9612 | 0,88 / 0,79 |
| hnsw | m=16, ef_search=40 | 0,9442 / 0,9701 | 1,00 | 0,8546 / 0,8796 | 0,9715 / 0,9773 | 1,35 / 0,74 |
| hnsw | m=4, ef_search=10 | 0,7157 / 0,8416 | 1,00 | 0,8677 / 0,8577 | 0,9663 / 0,9653 | 0,82 / 0,75 |
| hnsw | m=4, ef_search=40 | 0,7429 / 0,8778 | 1,00 | 0,8785 / 0,8705 | 0,9702 / 0,9708 | 0,84 / 0,72 |
| ivfflat | lists=265, probes=2 | 0,9787 | 1,00 | 0,8915 | 0,9791 | 1,07 |

- **B3a.** Cấu hình có `fill` < 1, vì sao, có exception không, metric production nào phát hiện: mọi dòng `ef_search=5` có `fill` = 0,50 với k = 10. HNSW chỉ giữ hàng đợi ứng viên dài `ef_search`, nên khi `ef_search` < k thì trả tối đa 5 dòng. Không có exception nào, câu SQL vẫn "thành công". Production cần đo `fill` = số dòng trả về / k cho mỗi truy vấn, cảnh báo khi < 1, và ràng buộc cấu hình `ef_search` ≥ k.
- **B3b.** Mức giảm recall so với mức giảm catch@1% ở (i) `ef_search` nhỏ nhất và (ii) m=4, và cơ chế: so với exact, (i) `ef_search=5` làm recall giảm ~52 điểm, phần lớn do `fill` = 0,5, nhưng catch chỉ giảm 3,9–5,0 điểm. (ii) m=4 làm recall giảm 12–28 điểm nhưng catch chỉ giảm 1,3–3,4 điểm; ở build 1, m=4 còn có catch cao hơn m=16 (0,8785 so với 0,8546) dù recall thấp hơn 20 điểm. Dao động giữa hai build của cùng cấu hình lên tới 2,5 điểm catch và 12,6 điểm recall, nên không kết luận được cấu hình nào bắt gian lận tốt hơn. Cơ chế: điểm lấy từ **nhãn** hàng xóm, không cần đúng từng hàng xóm; gian lận PaySim gom cụm chặt (97,55% ca gian lận rút cạn số dư, theo số kiểm in ra khi chạy `bank-prepare`), nên hàng xóm "gần đúng" vẫn cùng nhãn. Kết luận cho hội đồng: đặt SLO trên cả hai: recall và `fill` là chỉ số kỹ thuật đo được ngay, phát hiện index hỏng; catch@1% là chỉ số nghiệp vụ, chỉ đo được theo lô khi đã có nhãn.
- **B3c.** Exact so với ANN, và lập luận ở quy mô 100 triệu giao dịch: exact (p99 8,73 ms) đã nằm trong ngân sách, nhưng `ivfflat probes=2` cho catch bằng đúng exact (0,8915) với p99 1,07 ms, nhanh hơn ~8 lần. ANN mua được khoảng trống cho tải đồng thời và ít CPU mỗi truy vấn, tức ít replica hơn. Ở 100 triệu giao dịch, ngoại suy 8,73 ms × (100 000 000 / 70 119) ≈ 12,45 s, gấp ~500 lần ngân sách, nên ANN là bắt buộc.
- **B3d.** Độ trôi theo tuần và liên hệ với luật độ tươi: theo `data/paysim/paysim-stats.json` (tuần 0–4), tỉ lệ gian lận là 0,00225; 0,00149; 0,00335; 0,01881; 0,02815, tức tuần cuối gấp ~12,5 lần tuần đầu. Truy vấn là giao dịch sau phân vị 70 của thời gian, rơi vào giai đoạn gian lận tăng vọt, trong khi bộ nhớ chủ yếu chứa hồ sơ cũ. Khi kiểu gian lận đổi, recall vẫn cao nhưng hàng xóm cũ có thể mang nhãn hợp lệ, nên catch giảm mà không có báo động. Cách hạn chế: đưa ca gian lận vừa xác nhận vào bộ nhớ trong insert lag p99 ≤ 2 s (Phần D), theo dõi catch theo tuần, và với IVF có lịch train lại tâm cụm.

## Phần C: lọc theo chi nhánh và RLS

Bảng Phần C (`results/branch.csv`, k = 10, `ef_search` = 40, 300 truy vấn, 1 client; chạy 2 lần, p99 ghi lần 1 / lần 2, fill và recall giống hệt giữa hai lần):

| chi nhánh (tỉ lệ) | chế độ | fill | recall | p99 (ms) | `foreign_rows` | `plan` |
|---|---|---:|---:|---|---:|---|
| 1 (9,78%) | post-filter | 0,38 | 0,3613 | 1,57 / 0,86 | 0 | HNSW index scan |
| 1 (9,78%) | rls | 0,38 | 0,3613 | 3,94 / 4,26 | 0 | HNSW index scan |
| 1 (9,78%) | iterative-strict | 1,00 | 0,9140 | 2,34 / 1,50 | 0 | HNSW index scan |
| 1 (9,78%) | iterative-relaxed | 1,00 | 0,9240 | 1,88 / 2,57 | 0 | HNSW index scan |
| 1 (9,78%) | exact-btree | 1,00 | 1,0000 | 5,88 / 8,48 | 0 | btree bitmap + sort |
| 1 (9,78%) | qdrant | 1,00 | 0,9967 | 3,65 / 1,96 | 0 | filtered HNSW, 17 605 điểm khớp |
| 18 (1,04%) | post-filter | 0,045 | 0,0427 | 0,78 / 0,57 | 0 | HNSW index scan |
| 18 (1,04%) | rls | 0,045 | 0,0427 | 3,16 / 2,60 | 0 | HNSW index scan |
| 18 (1,04%) | iterative-strict | 1,00 | 0,8997 | 10,36 / 8,24 | 0 | HNSW index scan |
| 18 (1,04%) | iterative-relaxed | 1,00 | 0,9373 | 6,16 / 4,00 | 0 | HNSW index scan |
| 18 (1,04%) | exact-btree | 1,00 | 1,0000 | 1,38 / 1,94 | 0 | btree bitmap + sort |
| 18 (1,04%) | qdrant | 1,00 | 1,0000 | 2,11 / 1,93 | 0 | payload-index scan (exact), 1 864 điểm |
| 95 (0,20%) | cả 7 chế độ | 1,00 | 1,0000 | 0,52 – 5,46 | 0 | btree bitmap + sort; qdrant payload-index scan (exact), 358 điểm |

- **C1.** Fill kỳ vọng tính tay (`ef_search` × tỉ lệ chi nhánh) so với số đo, và vì sao kiểm thử "0 dòng lạ" chưa đủ: HNSW lọc **sau** khi quét index, nên trong 40 ứng viên chỉ ~40 × tỉ lệ chi nhánh dòng qua được bộ lọc. Chi nhánh 1: kỳ vọng ~3,9 dòng (fill ≈ 0,39), đo 0,38. Chi nhánh 18: kỳ vọng ~0,42 dòng (fill ≈ 0,04), đo 0,045. Chi nhánh 95: công thức cho ~0,008 nhưng đo 1,00, vì planner không đi HNSW (C2). Giao dịch viên chi nhánh 1% thấy chưa tới 1/10 kết quả, gần như màn hình trống, không có lỗi. Kiểm thử chỉ đếm "0 dòng chi nhánh khác" báo **đạt** cho `post-filter` và `rls` (`foreign_rows` = 0) dù recall chỉ 0,04, vì trả về rỗng thì đương nhiên không rò. Kiểm thử phải đo cả `fill`/recall lẫn rò rỉ. RLS có fill y hệt `post-filter`, vì policy cũng chỉ là bộ lọc sau index: RLS **không sửa recall**, lại thêm ~1,3 ms ở p50 (1,75 so với 0,47 ms ở chi nhánh 1).
- **C2.** Đường planner chọn ở chi nhánh nhỏ nhất, chi phí exact-btree ở chi nhánh 10%, luật chọn đường theo kích thước chi nhánh: ở chi nhánh 95 (358 dòng), planner tự chọn `btree bitmap + sort`, lấy hết dòng của chi nhánh rồi tính khoảng cách chính xác nên recall 1,0, vì quét vài trăm dòng rẻ hơn duyệt đồ thị. Nhưng ở chi nhánh 18 planner vẫn chọn HNSW, dù exact-btree tốt hơn cả hai mặt (recall 1,0 so với 0,8997; p99 1,38 / 1,94 so với 10,36 / 8,24 ms), nên không nên phó mặc planner. Ở chi nhánh 10%, exact-btree quét 17 605 dòng: p99 5,88 / 8,48 ms, chậm hơn iterative 3–4 lần. Luật đề xuất ở tầng ứng dụng, theo số dòng đếm sẵn của chi nhánh: dưới ~2 000–2 500 dòng thì exact-btree, lớn hơn thì HNSW với `iterative_scan`; ngưỡng đo lại khi dữ liệu tăng.
- **C3.** `iterative-strict` so với `iterative-relaxed`, và vì sao phải sắp xếp lại bên ngoài: cả hai đưa fill về 1,00 bằng cách quét tiếp index tới khi đủ k dòng. Ở chi nhánh 18, relaxed vừa recall cao hơn (0,9373 so với 0,8997) vừa p99 thấp hơn (6,16 / 4,00 so với 10,36 / 8,24 ms); ở chi nhánh 1 chênh lệch nằm trong mức nhiễu. Strict buộc trả đúng thứ tự gần → xa nên quét lâu hơn; relaxed bỏ ràng buộc đó, đổi lại thứ tự có thể lệch. Vì vậy phải gom ứng viên trong CTE `MATERIALIZED` rồi `ORDER BY` khoảng cách bên ngoài trước `LIMIT 10`. Nếu quên, `LIMIT` cắt theo thứ tự sai, mất hàng xóm gần nhất, và điểm gian lận sai mà không báo lỗi.
- **C4.** Kết quả `leak` (`results/leak-20261207-164111.json`):

| phép thử | số dòng thấy | dòng chi nhánh khác | ý nghĩa |
|---|---:|---:|---|
| analyst + `SET LOCAL` branch | 1 864 | 0 | đường an toàn |
| analyst, quên đặt branch | 0 | 0 | fail-closed |
| pool: request trước `SET` (session), request sau quên | 17 605 | 17 605 | rò: ngữ cảnh còn bám trên connection |
| view của superuser (`security_invoker=false`) | 180 000 | 178 136 | view chạy bằng quyền owner, bỏ qua RLS |
| view `security_invoker=true` | 1 864 | 0 | cách sửa view |
| hàm `SECURITY DEFINER` (top-k) | 10 | 8 | top-k của toàn ngân hàng |
| hàm `SECURITY INVOKER` (top-k) | 2 | 0 | cách sửa hàm |
| role `BYPASSRLS` (`etl_job`) | 180 000 | 178 136 | đúng thiết kế cho ETL, phải được audit |

  Cả 8 phép thử `pass: true`, nghĩa là hành vi đúng kịch bản, kể cả 4 ca rò, không có nghĩa là an toàn. Cách sửa và kiểm thử CI cho từng đường lách trong bốn đường ở docs/GUIDE.md mục 2.4: (1) **Pool**: chỉ dùng `SET LOCAL` / `set_config(..., true)` trong transaction và `DISCARD ALL` khi trả connection. CI: trên cùng một connection, request 1 đặt chi nhánh, request 2 không đặt phải nhận 0 dòng. (2) **View**: mọi view trên bảng có RLS phải `security_invoker=true`. CI: truy vấn `pg_class.reloptions`, fail nếu có view thiếu, kèm đếm `foreign_rows` = 0 khi đọc bằng `analyst`. (3) **`SECURITY DEFINER`**: dùng mặc định `INVOKER`. CI: truy vấn `pg_proc` với `prosecdef = true`, fail nếu có hàm ngoài allowlist. (4) **`BYPASSRLS` / superuser**: role ứng dụng `NOBYPASSRLS`, chỉ ETL được bỏ qua, superuser luôn bỏ qua kể cả `FORCE`. CI: truy vấn `pg_roles` với `rolbypassrls` hoặc `rolsuper`, fail nếu khác danh sách được phép.
- **C5.** Cơ chế bắt buộc filter `branch_id` cho Qdrant và cái giá của nó: ở chi nhánh 1 (17 605 điểm, trên `full_scan_threshold` ~2 560 vector trong `vlab/txstore.py`), Qdrant lọc ngay khi duyệt HNSW, kết quả xấp xỉ (recall 0,9967). Ở chi nhánh 18 (1 864) và 95 (358), dưới ngưỡng nên quét payload index, tính chính xác (recall 1,0). Đây đúng là luật C2, nhưng Qdrant tự áp dụng theo ngưỡng số điểm, không phụ thuộc planner. Qdrant không có RLS: filter do client gửi, request thiếu filter đọc được cả ngân hàng. Cơ chế đề xuất: chỉ cho truy cập Qdrant qua API gateway, lấy `branch_id` từ claim JWT đã xác thực và tự chèn filter, chặn mạng để ứng dụng không gọi Qdrant trực tiếp. Cái giá: thêm một thành phần trọng yếu về an toàn phải vận hành, kiểm thử, và thêm một chặng mạng. Mỗi chi nhánh một collection thì cô lập chắc hơn, nhưng hàng trăm collection và không tra chéo chi nhánh được.

## Phần D: cuộc đua giờ cao điểm

Dòng leaderboard tốt nhất (`results/leaderboard.csv`) và `results/race-*.json` tương ứng: lượt race 1/3, `results/race-hv2a202603404-qd-int8-20261207-171409.json`.

| team | engine | build (`--opt`) | `--set` | QPS | p99 (ms) | recall | ghosts | lỗi | `slo_met` |
|---|---|---|---|---:|---:|---:|---:|---:|---|
| hv2a202603404 | `qd-int8` | mặc định (`""`) | `ef=128` | 4 593,6 | 9,1 | 0,9737 | 0 | 0 | True |

`insert_lag_p99_s`: 0,103 s · `erasure_lag_p99_s`: 0,097 s · `write_ratio`: 0,996

Năm câu giải thích, mỗi câu dẫn số đo Phần A–C:
1. **Vì sao chọn cấu hình này.** Trước khi race, em dượt 7 lượt `churn` ở 16 client (`results/churn-*.json`). `qd-int8 ef=128` cho 4 607,4 QPS, ngang `ef=64` (4 039,2–4 764,2 QPS qua 3 lượt), nhưng recall sau churn 0,9699, dư ~0,07 so với ngưỡng; p99 8,39 ms và insert lag p99 0,098 s cách xa ngưỡng 25 ms và 2 s. Lượt race lặp lại đúng bức tranh đó, nên cấu hình có khoảng an toàn ở cả 6 điều kiện khi giảng viên chạy lại trên máy khác.
2. **Vì sao vẫn đạt p99 ở 16 client.** Theo A3, Postgres HNSW ở 16 client đã qua đầu gối (CPU 3,83/4, p99 13,41 ms dù chỉ đọc). Qdrant duyệt trên bản nén int8 rồi mới chấm lại (B1), nên khi dượt `ef=128` ở 16 client có ghi và xoá vẫn chỉ dùng 3,24 lõi, hàng đợi không dồn. Insert lag ~0,1 s vì điểm mới vào segment chưa đánh index và được tìm thấy ngay bằng quét trực tiếp, sau đó optimizer mới gộp vào HNSW (`live_rows` 97 339 so với `indexed` 95 000 trong `stats_after` của churn).
3. **Vì sao không chọn Postgres.** Khi dượt: `pg-vchordrq probes=20` có p99 26,11 ms, trượt SLO, CPU kẹt 3,93/4 lõi. `pg-hnsw ef_search=40` đạt nhưng chỉ 2 911,5 QPS và insert lag p99 0,898 s, gấp ~9 lần Qdrant, vì mỗi insert phải chèn nút vào đồ thị trong lúc tranh CPU với 16 client (3,88/4 lõi). `pg-hnsw ef_search=20` cho 4 353,0 QPS nhưng recall sau churn chỉ 0,9031, sát ngưỡng.
4. **Vì sao không chọn `ef` nhỏ hơn.** Theo B2, QPS dao động ~21% giữa các lần chạy, nên chênh lệch QPS giữa `ef=64` và `ef=128` là nhiễu. Recall sau churn của `ef=64` chỉ 0,9506–0,9537, còn `ef=128` là 0,9699; ở B1, `ef=32` vừa đạt 0,9001. Thứ hạng lấy từ lượt chạy lại trên máy khác, nên em đổi lấy khoảng an toàn recall mà gần như không mất QPS.
5. **Rủi ro còn lại và giới hạn.** Trong 4 lượt dượt Qdrant có 1 lỗi gRPC (`Exception deserializing response`, 1 trong 285 851 truy vấn), không phụ thuộc `ef` và có thể rơi vào lượt chạy lại. Benchmark là closed loop nên đuôi thực tế dưới luồng open loop sẽ tệ hơn (A3). Lượt đua không đo cô lập chi nhánh: Qdrant không có RLS (C5), nên phải có gateway bắt buộc filter.

## Phần E: memo kiến trúc cho hội đồng rủi ro (tối đa 1 trang)

Lựa chọn (pgvector trong Postgres sẵn có / Qdrant tách riêng / kết hợp): **kết hợp**. Postgres giữ dữ liệu gốc, bảng lineage `customer_id` → vector và màn hình nghiệp vụ cho chi nhánh (RLS); Qdrant chỉ phục vụ bước tra vector trong luồng phê duyệt, mọi request đi qua gateway gắn filter chi nhánh.

1. **Số đo** (p99, QPS tại recall ≥ 0,90, catch@1% ở cấu hình chọn, fill ở chi nhánh 1%): `qd-int8 ef=128` khi race: p99 9,1 ms, 4 593,6 QPS, recall 0,9737 (`results/leaderboard.csv`). catch@1% chỉ đo bằng pgvector trên PaySim: exact 0,8915, HNSW m=16 `ef_search=40` 0,8546 / 0,8796 (`results/fraud.csv`), chưa đo với Qdrant. Chi nhánh 1%: Qdrant fill 1,00, recall 1,0; post-filter/RLS fill 0,045 (`results/branch.csv`).
2. **Cô lập chi nhánh** (cơ chế, đường rò đã kiểm thử, rủi ro còn lại): Postgres dùng RLS `FORCE` với `SET LOCAL`; Qdrant nhận `branch_id` từ claim JWT qua gateway. Đã kiểm 4 đường lách ở C4 (pool rò 17 605 dòng, view của superuser 178 136, `SECURITY DEFINER` 8, `BYPASSRLS` 178 136), kèm cách sửa và kiểm thử CI. Rủi ro còn lại: Qdrant không có RLS nên đường gọi thẳng bỏ qua gateway sẽ thấy cả ngân hàng; superuser và `etl_job` vẫn bỏ qua RLS, nên phải chặn mạng, giới hạn tài khoản và audit.
3. **Dữ liệu nhạy cảm và quyền xoá** (dẫn đúng điều, khoản; cơ chế xoá theo `customer_id`; `erasure_lag_p99_s` so với thời hạn; VACUUM và optimizer; khi nào được giữ lại hồ sơ và vector nằm ở đâu): lịch sử giao dịch là dữ liệu nhạy cảm (NĐ 356/2025, Điều 4 khoản 1 điểm k; khoản 2), và vector nối được về khách qua lineage nên vẫn là dữ liệu cá nhân, chưa khử nhận dạng (Luật 91/2025, Điều 2 khoản 1). Khách có quyền yêu cầu xoá (Luật 91, Điều 4 khoản 1 điểm d; Điều 14 khoản 1), ngân hàng thực hiện trong 20 ngày (NĐ 356, Điều 5 khoản 4). Xoá theo `customer_id` qua lineage ở cả hai hệ thống; `erasure_lag_p99_s` = 0,097 s, nên nút thắt là quy trình (xác minh, kiểm tra ngoại lệ, phê duyệt), không phải kỹ thuật. Xoá logic chưa phải "biện pháp an toàn" (Luật 91, Điều 14 khoản 3): dữ liệu còn trên đĩa tới khi VACUUM (~21 s với `pg-hnsw`, `results/churn-pg-hnsw-*.json`) hoặc optimizer Qdrant chạy, và còn trong bản sao lưu cũ, nên cần VACUUM theo lịch và hết hạn bản sao lưu. Hồ sơ gian lận được giữ khi phục vụ phòng, chống tội phạm (Điều 14 khoản 2, dẫn tới Điều 19 khoản 1 điểm b): vector chuyển sang kho cách ly, quyền hạn chế, không dùng tra cứu thường, và thông báo lý do cho khách (Điều 14 khoản 5).
4. **Vận hành theo TT 09/2020** (cấp độ hệ thống, loại thông tin và mã hoá khi lưu, sao lưu và khôi phục, log, tài khoản dịch vụ; thêm một hệ thống thì phải làm thêm gì): em xếp **cấp độ 3** vì phục vụ khách 24/7, không chấp nhận ngừng ngoài kế hoạch (Điều 5 khoản 4 điểm c), giả định dưới 10 triệu khách (nếu vượt là cấp độ 4, khoản 5 điểm b); cấp cao nhất áp cho mọi thành phần (khoản 7). Vector xếp vào **thông tin bí mật** (Điều 4 khoản 4) vì bị hạn chế tiếp cận theo chi nhánh và suy ra được hành vi giao dịch, nên mã hoá khi lưu (Điều 8 khoản 3) và chống thất thoát dữ liệu (khoản 4) ở cả hai hệ thống. Sao lưu tự động trong 24 giờ, đưa ra nơi khác chậm nhất ngày làm việc kế tiếp, thử khôi phục hằng năm (Điều 22); log 3 tháng trực tuyến, 1 năm sao lưu (Điều 26); `etl_job` phải gán người chịu trách nhiệm (Điều 28). Thêm Qdrant là thêm một hệ thống cấp độ 3 phải làm đủ các việc trên, cộng tài liệu thiết kế an toàn và kiểm tra trước production (Điều 37, 42). Điều 25 của thông tư đã bị TT 50/2024 bãi bỏ và NHNN đang soạn văn bản thay thế, nên cần đối chiếu bản hiện hành.
5. **Rollback** (cách quay lại và thời gian): theo Điều 41, giữ collection cũ song song và chuyển bằng alias Qdrant, quay lại bằng một lệnh đổi alias, không build lại. Nếu phải dựng lại, trên 100K vector `qd-int8` mất 5,2 s, `pg-hnsw` 59,5–68,2 s (`results/sweep.csv`, `results/state.json`).
6. **Giới hạn của bằng chứng**: PaySim là dữ liệu mô phỏng; Cohere chỉ là proxy độ khó; catch chưa đo với Qdrant; closed loop đánh giá thấp đuôi; 100K vector nằm gọn trong RAM; một máy M2. Đủ để chọn kiến trúc thử nghiệm, chưa đủ khẳng định năng lực production.

## Ghi chú dùng AI

Công cụ đã dùng, dùng vào việc gì, phần nào bạn tự kiểm lại bằng số đo: em dùng Claude (Anthropic) để giải thích khái niệm (HNSW, IVF, RaBitQ, định luật Little, RLS và các đường lách), giải thích ý nghĩa từng lệnh `lab.py`, đọc kết quả cùng em và góp ý, rút gọn câu chữ cho bản nháp A–E do em viết; Claude cũng phát hiện các chỗ số lấy nhầm (ví dụ CPU 3,88 thay vì 3,83 ở 16 client) và gợi ý thêm cơ chế. Claude không chọn hộ cấu hình đua: em tự chọn `qd-int8 ef=128` sau 7 lượt `churn`, và tự chọn cấp độ 3 và loại "thông tin bí mật" trong memo. Em chạy toàn bộ lệnh trên máy mình, mọi số trong báo cáo được đối chiếu lại với `results/` (`fraud.csv`, `ramp.csv`, `sweep.csv`, `branch.csv`, `leak-*.json`, `churn-*.json`, `leaderboard.csv`), và kiểm hình thức bằng `python3 -m labkit`.
