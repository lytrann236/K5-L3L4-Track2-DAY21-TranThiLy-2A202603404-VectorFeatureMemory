# Báo cáo Lab 21: tra giao dịch tương tự trong luồng phê duyệt thẻ

Họ tên: Trần Thị Lý · MSSV: 2A202603404 · Mã học viên (`--team`): hv2a202603404

Máy đo: CPU Apple M2, số lõi 8 (Postgres ghim lõi 0–3, Qdrant ghim lõi 4–7), RAM 16 GB, hệ điều hành macOS 15.6.1, compose dùng: `compose.yaml`

Quy ước: mọi con số phải có trong `results/`. Ghi đường dẫn tệp và dòng (hoặc tham số) sau mỗi số. 3–5 trang, memo Phần E tối đa 1 trang.

## Phần A: ngân sách SLO

**A1.** Bảng chia ngân sách 100 ms:

| Bước trong luồng phê duyệt | Ước lượng (ms) | Lý do |
|---|---:|---|
| Mạng cổng thanh toán → ngân hàng | 15 | Hai chiều qua mạng thanh toán, phần không kiểm soát được |
| Xác thực, giải mã thẻ | 5 | Thao tác mật mã ngắn, chạy trên phần cứng chuyên dụng |
| Kiểm tra rule (hạn mức, danh sách đen) | 10 | Tra bảng và cache, không cần tính toán nặng |
| Tính feature giao dịch | 10 | Chỉ dùng thông tin có trước giao dịch, đọc từ feature store |
| Tra vector | ≤ 25 (p99) | Bước mới thêm, phụ thuộc kích thước bộ nhớ và tải đồng thời, nên dành phần lớn nhất sau dự phòng |
| Model chấm điểm từ nhãn hàng xóm | 15 | Gộp nhãn k hàng xóm với feature khác thành điểm rủi ro |
| Ghi log, audit | 5 | Ghi bất đồng bộ, chỉ tính thời gian đẩy vào hàng đợi |
| Trả kết quả | 5 | Đóng gói và gửi quyết định duyệt/từ chối |
| Dự phòng | 10 | Bù dao động mạng, GC, giờ cao điểm |
| **Tổng** | **100** | |

Cộng p99 của từng bước là cách tính thận trọng, vì các bước hiếm khi cùng chạm đuôi trong một giao dịch, nên 10 ms dự phòng là đủ.

Vì sao SLO đặt trên p99 chứ không phải trung bình: trung bình che mất các giao dịch chậm bất thường, còn p99 cam kết 99% giao dịch xong trong ngưỡng. Ở 2 000 TPS, 1% vượt ngưỡng là khoảng 20 giao dịch mỗi giây bị chậm hoặc timeout, tức là khách đứng chờ ở quầy, nên đuôi phân phối mới là thứ cần khống chế. Trong `results/ramp.csv`, ở `conc=64` trung bình là 23,93 ms (dưới 25) nhưng p99 là 170,29 ms. Nếu đặt SLO theo trung bình, cấu hình này sẽ bị coi là đạt dù đuôi gấp gần 7 lần ngưỡng.

**A2.** p50 và p99 của exact search trên PaySim (`results/fraud.csv`, dòng `index=none`): kNN chính xác trên 70 119 dòng × 10 chiều, 1 client, có p50 = 5,42 ms, p99 = 8,73 ms, recall = 1,0, catch@1% FPR = 0,8915 (bắt khoảng 89% ca gian lận khi chỉ chấp nhận báo nhầm 1% giao dịch thật).

Có cần ANN ở quy mô này không, và từ quy mô nào thì bắt buộc: chưa cần. Exact search phải quét toàn bộ bộ nhớ nên thời gian tăng gần tuyến tính theo số dòng. Ngoại suy tuyến tính: 70 119 × 25 / 8,73 ≈ 200 800 dòng thì p99 chạm 25 ms. Quá khoảng 200 nghìn dòng (bộ nhớ giao dịch của một ngân hàng thật cỡ hàng chục triệu dòng) thì bắt buộc dùng ANN. Ngưỡng thực tế còn thấp hơn, vì số đo lấy với 1 client, còn dưới tải đồng thời các truy vấn tranh CPU với nhau. Ngoại suy tuyến tính chỉ là ước lượng, cần đo lại ở quy mô lớn.

**A3.** Đầu gối trong `results/ramp.csv` và `results/ramp.png` (`pg-hnsw`, `ef_search=40`, Cohere 768 chiều, Postgres ghim 4 lõi):

- Từ 1 đến 4 client, QPS tăng gần tỉ lệ (697 → 1 387 → 2 532), p99 ≤ 4,46 ms.
- Từ 4 lên 8 client, QPS chỉ tăng 6,6% (→ 2 700) trong khi p99 gần gấp 3 (2,97 → 8,70 ms). `srvCPU` lên 3,47/4 lõi.
- Ở 16 client, QPS đạt đỉnh 3 199, p99 = 13,41 ms, CPU 3,83/4.
- Từ 32 client trở lên, QPS giảm (3 026, 2 676) và p99 vượt SLO (42,51 rồi 170,29 ms). CPU kẹt ở khoảng 3,85–3,88/4 lõi, thêm client chỉ làm hàng đợi dài thêm.

Đầu gối nằm ở khoảng 4–8 client, chỗ CPU bắt đầu bão hoà. Điểm vận hành cao nhất còn giữ p99 ≤ 25 ms là 16 client.

Kiểm `L=X*R` so với `conc`: cột `L=X*R` bằng `conc` ở mọi bậc (1,00; 2,00; 4,00; 7,99; 15,99; 32,02; 64,04), nên phép đo nhất quán. Khớp gần tuyệt đối là do benchmark chạy closed loop: mỗi client chỉ gửi request mới sau khi nhận xong request cũ, nên số request trong hệ luôn bằng số client. Giao dịch thẻ thật đến theo open loop, khi server chậm thì request vẫn tiếp tục đến và hàng đợi dồn lên, nên đuôi thực tế sẽ tệ hơn số đo (coordinated omission).

Số replica cho 2 000 TPS giờ cao điểm, kèm cách tính: lấy 2 700 QPS ở 8 client (p99 = 8,70 ms, CPU 3,47/4) làm năng lực một máy thay cho đỉnh 3 199, để chừa khoảng trống CPU. Theo thông lượng, cần ⌈2 000 / 2 700⌉ = 1 máy. Cộng thêm 1 máy dự phòng (N+1) thì được **2 replica**. Bình thường mỗi máy chịu khoảng 1 000 TPS, tức khoảng 37% năng lực, còn đuôi dư dả cho tải open loop. Khi một máy hỏng, máy còn lại chịu 2 000 TPS, khoảng 74% năng lực, vẫn dưới đầu gối. Ước lượng này thận trọng vì đo trên Cohere 768 chiều, khó hơn PaySim 10 chiều, và cần kiểm lại với nhiều replica thật (chi phí cân bằng tải, đồng bộ dữ liệu).

## Phần B: index và đánh đổi

**B1.** Bảng cấu hình (ít nhất 3, tính cả `pg-hnsw`, có ít nhất 1 Postgres không phải HNSW float32 và 1 Qdrant có nén). Kèm `results/pareto.png`.

| engine | `--opt` | build (s) | dung lượng (MB) | RAM (MB) | `--set` rẻ nhất đạt recall ≥ 0,90 | recall | QPS |
|---|---|---:|---:|---:|---|---:|---:|
| `pg-hnsw` | mặc định (`m=16,ef_construction=64`) | 59,5 | 371,1 | 880,7 | `ef_search=20` | 0,9049 | 3 265,0 |
| `pg-vchordrq` | mặc định (`lists=300`) | 11,9 | 394,4 | 895,0 | `probes=10` | 0,9003 | 2 624,6 |
| `qd-int8` | mặc định (`m=16,ef_construct=64`) | 5,2 | 1 682,0 (đĩa) | 614,9 | `ef=32` | 0,9001 | 4 868,9 |

Nguồn: `results/sweep.csv`, QPS đo với 8 client. Cả ba điểm chỉ vừa vượt 0,90, nên cấu hình chạy thật cần chừa khoảng an toàn về recall.

VectorChord so với HNSW (thời gian build và cái giá phải trả): VectorChord build nhanh hơn khoảng 5 lần (59,5 / 11,9 s). Ở mức recall khoảng 0,90, QPS của nó thấp hơn HNSW khoảng 20% (2 624,6 so với 3 265,0), nhưng chênh lệch này nằm trong mức dao động đo ở B2 nên chưa kết luận được. Ở mức recall khoảng 0,95, khoảng cách rõ hơn nhiều: `probes=20` cho recall 0,9542 với 1 786,0 QPS, trong khi `ef_search=40` cho recall 0,9537 với khoảng 2 812 QPS trung bình 3 lần chạy, tức VectorChord thấp hơn khoảng 36%, vượt mức nhiễu. Cơ chế: IVF phải quét trọn mọi vector trong các cụm được chọn, nên muốn tăng recall thì phải tăng `probes`, và chi phí tăng gần tuyến tính. HNSW thì chỉ mở rộng thêm vài nhánh trên đồ thị. Đổi lại, VectorChord build nhanh vì chỉ cần phân cụm một lần, nhưng khi phân phối dữ liệu trôi thì tâm cụm cũ không còn đúng và phải build lại. Qdrant `int8` cho QPS cao nhất, hơn HNSW khoảng 49%, trong khi chỉ dùng khoảng 1,8–2,5 lõi so với 3,1–3,5 lõi của Postgres (cột `server_cores`). Lý do là Qdrant duyệt đồ thị trên bản nén 1 byte mỗi chiều giữ trong RAM, rồi chấm lại các ứng viên top (`rescore=1`, `oversampling=2`) bằng vector gốc. Postgres còn phải chịu thêm chi phí SQL và đọc theo trang. Vì Qdrant giữ cả bản gốc lẫn bản nén nên đĩa lớn nhất (1 682 MB), nhưng RAM thấp nhất (614,9 MB). `halfvec` thì em chưa đo, nên không đưa ra con số nào.

**B2.** Ba lần chạy lại cùng một điểm (cấu hình: `pg-hnsw`, `ef_search=40`, `results/sweep.csv`, ba dòng sau dòng sweep đầy đủ): QPS lần lượt 2 484,9; 2 875,6; 3 076,5, trung bình khoảng 2 812, chênh lệch lớn nhất 591,6 (khoảng 21% trung bình); p99 ở 8 client dao động từ 5,89 đến 11,08 ms. Recall giữ nguyên 0,9537 cả ba lần, vì index đã dựng cố định và cùng tập truy vấn thì kết quả tìm kiếm là tất định. Khác biệt tối thiểu đáng tin giữa hai cấu hình: QPS phải chênh hơn khoảng 20%. Recall thì đổi lớn hơn 0,001 là có ý nghĩa với cùng một index. Ví dụ nhiễu thấy được ngay: trong `qd-int8`, `ef=128` (4 526,2 QPS) lại nhanh hơn `ef=64` (3 888,5 QPS), trái với cơ chế, nên đây là nhiễu đo chứ không phải khác biệt thật.

**B3.** Bảng PaySim (`results/fraud.csv`):

| index | tham số | recall@k | fill | catch@1% | AUC | p99 (ms) |
|---|---|---:|---:|---:|---:|---:|
| none | exact | 1,0000 | 1,00 | 0,8915 | 0,9796 | 8,73 |
| hnsw | m=16, ef_search=5 (build 1 / 2) | 0,4674 / 0,4803 | 0,50 | 0,8416 / 0,8529 | 0,9526 / 0,9612 | 0,88 / 0,79 |
| hnsw | m=16, ef_search=40 (build 1 / 2) | 0,9442 / 0,9701 | 1,00 | 0,8546 / 0,8796 | 0,9715 / 0,9773 | 1,35 / 0,74 |
| hnsw | m=4, ef_search=10 (build 1 / 2) | 0,7157 / 0,8416 | 1,00 | 0,8677 / 0,8577 | 0,9663 / 0,9653 | 0,82 / 0,75 |
| hnsw | m=4, ef_search=40 (build 1 / 2) | 0,7429 / 0,8778 | 1,00 | 0,8785 / 0,8705 | 0,9702 / 0,9708 | 0,84 / 0,72 |
| ivfflat | lists=265, probes=1 | 0,8818 | 1,00 | 0,8900 | 0,9775 | 0,79 |
| ivfflat | lists=265, probes=2 | 0,9787 | 1,00 | 0,8915 | 0,9791 | 1,07 |

- **B3a.** Cấu hình có `fill` < 1, vì sao, có exception không, metric production nào phát hiện: mọi dòng `ef_search=5` (cả m=16 và m=4) có `fill` = 0,50 với k = 10. HNSW chỉ giữ hàng đợi ứng viên dài `ef_search`, nên khi `ef_search` < k thì truy vấn trả tối đa 5 dòng. Câu SQL vẫn thành công, không có exception hay cảnh báo nào, nên kiểm thử "truy vấn chạy được" không bắt được lỗi này, và recall giảm còn khoảng một nửa (0,4674). Trong production cần đo `fill` = số dòng trả về / k cho mỗi truy vấn, theo dõi phân vị thấp của nó và cảnh báo khi < 1, đồng thời ràng buộc cấu hình `ef_search` ≥ k.
- **B3b.** Mức giảm recall so với mức giảm catch@1% ở (i) `ef_search` nhỏ nhất và (ii) m=4, và cơ chế: so với exact, (i) m=16, `ef_search=5` làm recall giảm khoảng 52–53 điểm nhưng catch chỉ giảm 3,9–5,0 điểm. Phần lớn mức giảm recall ở đây đến từ `fill` = 0,5, không phải từ việc tìm sai hàng xóm. (ii) m=4 với `ef_search=10–40` làm recall giảm 12–28 điểm nhưng catch chỉ giảm 1,3–3,4 điểm. Ở build 1, m=4 thậm chí có catch cao hơn m=16 (0,8785 so với 0,8546) dù recall thấp hơn 20 điểm. Nhưng dao động giữa hai lần build của cùng cấu hình lên tới 2,5 điểm catch (m=16: 0,8546 và 0,8796) và 12,6 điểm recall (m=4, `ef_search=10`: 0,7157 và 0,8416), nên không kết luận được cấu hình nào bắt gian lận tốt hơn. Hai cách làm giảm recall không làm giảm catch như nhau, vì điểm gian lận lấy từ **nhãn** của các hàng xóm chứ không cần đúng từng hàng xóm. Gian lận PaySim gom thành cụm chặt (theo số kiểm độ trung thực in ra khi chạy `bank-prepare`, 97,55% ca gian lận rút cạn số dư), nên hàng xóm "gần đúng" mà index trả về vẫn thường mang cùng nhãn. Kết luận cho hội đồng: đặt SLO trên cả hai. Recall (kèm `fill`) là chỉ số kỹ thuật đo được ngay và phát hiện index hỏng. Catch@1% là chỉ số nghiệp vụ mà hội đồng quan tâm, nhưng cần nhãn và chỉ đo được theo lô sau khi có nhãn.
- **B3c.** Exact so với ANN, và lập luận ở quy mô 100 triệu giao dịch: ở quy mô này exact có p99 = 8,73 ms, đã nằm trong ngân sách. Nhưng `ivfflat probes=2` cho catch đúng bằng exact (0,8915) với p99 1,07 ms, nhanh hơn khoảng 8 lần, còn HNSW cho p99 0,57–1,88 ms. ANN mua được khoảng trống cho tải đồng thời (số exact đo với 1 client, A2) và ít CPU hơn cho mỗi truy vấn, tức là cần ít replica hơn. Ở 100 triệu giao dịch, ngoại suy tuyến tính cho exact: 8,73 ms × (100 000 000 / 70 119) ≈ 12,45 s, gấp khoảng 500 lần ngân sách 25 ms, nên ANN là bắt buộc. Đây chỉ là ngoại suy, cần đo lại ở quy mô lớn.
- **B3d.** Độ trôi theo tuần và liên hệ với luật độ tươi: theo `data/paysim/paysim-stats.json` (tuần 0–4), tỉ lệ gian lận lần lượt 0,00225; 0,00149; 0,00335; 0,01881; 0,02815, tức tuần cuối gấp khoảng 12,5 lần tuần đầu. Truy vấn trong lab là giao dịch sau phân vị 70 của thời gian, rơi đúng vào giai đoạn gian lận tăng vọt, trong khi bộ nhớ chủ yếu chứa hồ sơ cũ. Khi kiểu gian lận đổi, giao dịch mới vẫn tìm được 10 hàng xóm (recall vẫn cao) nhưng hàng xóm cũ có thể mang nhãn hợp lệ, nên catch giảm mà recall không báo động gì. Cách hạn chế là đưa ca gian lận vừa xác nhận vào bộ nhớ thật nhanh, đúng ràng buộc insert lag p99 ≤ 2 s ở Phần D, kèm theo dõi catch theo tuần trên dữ liệu đã có nhãn. Với index IVF thì thêm lịch train lại tâm cụm.

## Phần C: lọc theo chi nhánh và RLS

Bảng Phần C (`results/branch.csv`):

| chi nhánh (tỉ lệ) | chế độ | fill | recall | p99 (ms) | `foreign_rows` | `plan` |
|---|---|---:|---:|---:|---:|---|
| _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ |

- **C1.** Fill kỳ vọng tính tay (`ef_search` × tỉ lệ chi nhánh) so với số đo, và vì sao kiểm thử "0 dòng lạ" chưa đủ: _(điền)_
- **C2.** Đường planner chọn ở chi nhánh nhỏ nhất, chi phí exact-btree ở chi nhánh 10%, luật chọn đường theo kích thước chi nhánh: _(điền)_
- **C3.** `iterative-strict` so với `iterative-relaxed`, và vì sao phải sắp xếp lại bên ngoài: _(điền)_
- **C4.** Kết quả `leak` (`results/leak-*.json`):

| phép thử | số dòng thấy | dòng chi nhánh khác | ý nghĩa |
|---|---:|---:|---|
| _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ |

  Cách sửa và kiểm thử CI cho từng đường lách trong bốn đường ở docs/GUIDE.md mục 2.4: _(điền)_
- **C5.** Cơ chế bắt buộc filter `branch_id` cho Qdrant và cái giá của nó: _(điền)_

## Phần D: cuộc đua giờ cao điểm

Dòng leaderboard tốt nhất (`results/leaderboard.csv`) và `results/race-*.json` tương ứng: _(điền)_

`insert_lag_p99_s`: _(điền)_ · `erasure_lag_p99_s`: _(điền)_ · `write_ratio`: _(điền)_

Năm câu giải thích, mỗi câu dẫn số đo Phần A–C:
1. _(điền)_
2. _(điền)_
3. _(điền)_
4. _(điền)_
5. _(điền)_

## Phần E: memo kiến trúc cho hội đồng rủi ro (tối đa 1 trang)

Lựa chọn (pgvector trong Postgres sẵn có / Qdrant tách riêng / kết hợp): _(điền)_

1. **Số đo** (p99, QPS tại recall ≥ 0,90, catch@1% ở cấu hình chọn, fill ở chi nhánh 1%): _(điền)_
2. **Cô lập chi nhánh** (cơ chế, đường rò đã kiểm thử, rủi ro còn lại): _(điền)_
3. **Dữ liệu nhạy cảm và quyền xoá** (dẫn đúng điều, khoản; cơ chế xoá theo `customer_id`; `erasure_lag_p99_s` so với thời hạn; VACUUM và optimizer; khi nào được giữ lại hồ sơ và vector nằm ở đâu): _(điền)_
4. **Vận hành theo TT 09/2020** (cấp độ hệ thống, loại thông tin và mã hoá khi lưu, sao lưu và khôi phục, log, tài khoản dịch vụ; thêm một hệ thống thì phải làm thêm gì): _(điền)_
5. **Rollback** (cách quay lại và thời gian): _(điền)_
6. **Giới hạn của bằng chứng**: _(điền)_

## Ghi chú dùng AI

Công cụ đã dùng, dùng vào việc gì, phần nào bạn tự kiểm lại bằng số đo: _(điền)_
