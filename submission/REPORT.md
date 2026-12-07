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

Bảng Phần C (`results/branch.csv`, k = 10, `ef_search` = 40, 300 truy vấn với 1 client; chạy 2 lần, p99 ghi lần 1 / lần 2, fill và recall giống hệt nhau giữa hai lần):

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

- **C1.** Fill kỳ vọng tính tay (`ef_search` × tỉ lệ chi nhánh) so với số đo, và vì sao kiểm thử "0 dòng lạ" chưa đủ: HNSW lọc **sau** khi quét index. Index trả tối đa 40 ứng viên của cả ngân hàng, và chỉ khoảng 40 × tỉ lệ chi nhánh dòng trong đó qua được bộ lọc. Chi nhánh 1: kỳ vọng 40 × 0,0978 ≈ 3,9 dòng (fill ≈ 0,39), đo được 0,38. Chi nhánh 18: kỳ vọng 0,42 dòng (fill ≈ 0,04), đo được 0,045. Hai số khớp kỳ vọng. Chi nhánh 95: công thức cho fill ≈ 0,008 nhưng đo được 1,00, vì planner không đi HNSW (xem C2). Giao dịch viên ở chi nhánh 1% thấy trung bình chưa tới 1 trên 10 giao dịch tương tự, gần như màn hình trống, và không có lỗi nào báo. Kiểm thử chỉ đếm "0 dòng của chi nhánh khác" sẽ báo **đạt** cho `post-filter` và `rls` (`foreign_rows` = 0), trong khi recall chỉ 0,04: trả ít hoặc không trả gì thì đương nhiên không rò. Kiểm thử phải đo cả `fill`/recall lẫn rò rỉ. RLS có fill y hệt `post-filter`, vì policy cũng chỉ là một bộ lọc chạy sau index, nên RLS **không sửa được recall**. RLS còn thêm khoảng 1,3 ms ở p50 (1,75 so với 0,47 ms ở chi nhánh 1) cho việc đặt role và ngữ cảnh chi nhánh.
- **C2.** Đường planner chọn ở chi nhánh nhỏ nhất, chi phí exact-btree ở chi nhánh 10%, luật chọn đường theo kích thước chi nhánh: ở chi nhánh 95 (358 dòng), planner tự chọn `btree bitmap + sort` cho mọi chế độ. Nó lấy hết dòng của chi nhánh qua btree `branch_id` rồi tính khoảng cách chính xác, nên recall = 1,0. Planner ước lượng quét vài trăm dòng rẻ hơn duyệt đồ thị rồi bỏ gần hết ứng viên. Nhưng ở chi nhánh 18, planner vẫn chọn HNSW, dù exact-btree tốt hơn trên cả hai mặt: recall 1,0 so với 0,8997 của iterative-strict, p99 1,38 / 1,94 ms so với 10,36 / 8,24 ms. Vì vậy không nên phó mặc cho planner. Ở chi nhánh 10%, exact-btree phải quét 17 605 dòng: p50 khoảng 4,3 ms, p99 5,88 / 8,48 ms, vẫn dưới 25 ms nhưng chậm hơn iterative khoảng 3–4 lần và tốn CPU hơn. Luật đề xuất, chọn ở tầng ứng dụng theo số dòng của chi nhánh (đếm sẵn): dưới khoảng 2 000–2 500 dòng thì dùng exact-btree; lớn hơn thì dùng HNSW với `iterative_scan`; ngưỡng cần đo lại khi dữ liệu tăng.
- **C3.** `iterative-strict` so với `iterative-relaxed`, và vì sao phải sắp xếp lại bên ngoài: cả hai đều sửa được fill về 1,00 bằng cách quét tiếp index đến khi đủ k dòng qua bộ lọc. Ở chi nhánh 18, relaxed vừa có recall cao hơn (0,9373 so với 0,8997) vừa có p99 thấp hơn (6,16 / 4,00 so với 10,36 / 8,24 ms). Ở chi nhánh 1, recall chênh 0,01 và p99 chênh nhau trong mức nhiễu giữa hai lần chạy. Strict buộc trả kết quả đúng thứ tự gần đến xa nên phải quét lâu hơn. Relaxed bỏ ràng buộc thứ tự để quét nhanh hơn, đổi lại kết quả có thể lệch thứ tự. Vì vậy SQL phải gom ứng viên trong CTE `MATERIALIZED` rồi `ORDER BY` khoảng cách ở truy vấn ngoài trước `LIMIT 10`. Nếu quên, `LIMIT` cắt theo thứ tự sai, có thể bỏ mất hàng xóm gần nhất, và điểm gian lận tính sai mà không có lỗi nào báo.
- **C4.** Kết quả `leak` (`results/leak-20261207-164111.json`):

| phép thử | số dòng thấy | dòng chi nhánh khác | ý nghĩa |
|---|---:|---:|---|
| analyst + `SET LOCAL` branch | 1 864 | 0 | đường an toàn |
| analyst, quên đặt branch | 0 | 0 | fail-closed: không có ngữ cảnh thì 0 dòng |
| pool: request trước `SET` (session), request sau quên | 17 605 | 17 605 | rò: ngữ cảnh chi nhánh 1 còn bám trên connection |
| view của superuser (`security_invoker=false`) | 180 000 | 178 136 | view chạy bằng quyền owner nên bỏ qua RLS |
| view `security_invoker=true` | 1 864 | 0 | cách sửa view |
| hàm `SECURITY DEFINER` (top-k) | 10 | 8 | trả top-k của toàn ngân hàng |
| hàm `SECURITY INVOKER` (top-k) | 2 | 0 | cách sửa hàm |
| role `BYPASSRLS` (`etl_job`) | 180 000 | 178 136 | đúng thiết kế cho ETL, phải nằm trong danh sách audit |

  Cả 8 phép thử có `pass: true`, nghĩa là hành vi đúng như kịch bản, kể cả 4 ca rò, chứ không có nghĩa là an toàn. Cách sửa và kiểm thử CI cho từng đường lách trong bốn đường ở docs/GUIDE.md mục 2.4: (1) **Connection pool**: chỉ đặt ngữ cảnh bằng `SET LOCAL` hoặc `set_config('app.branch_id', b, true)` trong transaction, và `DISCARD ALL` khi trả connection về pool. Kiểm thử: trên cùng một connection, request 1 đặt chi nhánh, request 2 không đặt thì phải nhận 0 dòng. (2) **View**: mọi view trên bảng có RLS phải `security_invoker=true`. Kiểm thử: truy vấn `pg_class.reloptions`, fail nếu có view thiếu tuỳ chọn này, kèm đếm `foreign_rows` = 0 khi đọc view bằng role `analyst`. (3) **`SECURITY DEFINER`**: dùng mặc định `INVOKER`. Kiểm thử: truy vấn `pg_proc` với `prosecdef = true` trong schema ứng dụng, fail nếu có hàm ngoài allowlist. (4) **`BYPASSRLS` / superuser**: role ứng dụng là `NOBYPASSRLS`, chỉ ETL được bỏ qua RLS, và superuser luôn bỏ qua RLS kể cả khi `FORCE`. Kiểm thử: truy vấn `pg_roles` với `rolbypassrls` hoặc `rolsuper`, fail nếu khác danh sách được phép.
- **C5.** Cơ chế bắt buộc filter `branch_id` cho Qdrant và cái giá của nó: ở chi nhánh 1, 17 605 điểm khớp, vượt `full_scan_threshold` (khoảng 2 560 vector 10 chiều, `vlab/txstore.py`), nên Qdrant lọc ngay trong lúc duyệt HNSW và kết quả là xấp xỉ (recall 0,9967, fill 1,00). Ở chi nhánh 18 (1 864 điểm) và 95 (358 điểm), số điểm dưới ngưỡng nên Qdrant quét payload index và tính chính xác (recall 1,0). Đây đúng là luật ở C2, chi nhánh nhỏ thì tính chính xác, nhưng Qdrant tự áp dụng theo một ngưỡng số điểm và không phụ thuộc planner. Qdrant không có RLS, nên filter là do client tự gửi, và một request thiếu filter sẽ đọc được cả ngân hàng. Cơ chế đề xuất: chỉ cho truy cập Qdrant qua một API gateway, lấy `branch_id` từ claim của JWT đã xác thực và tự chèn filter, đồng thời chặn mạng để ứng dụng không gọi Qdrant trực tiếp. Cái giá là thêm một thành phần quan trọng về an toàn phải vận hành và kiểm thử, cộng một chặng mạng làm tăng độ trễ. Phương án mỗi chi nhánh một collection thì cô lập chắc hơn, nhưng tạo hàng trăm collection và không tra chéo chi nhánh được khi nghiệp vụ cần.

## Phần D: cuộc đua giờ cao điểm

Dòng leaderboard tốt nhất (`results/leaderboard.csv`) và `results/race-*.json` tương ứng: lượt race 1/3, `results/race-hv2a202603404-qd-int8-20261207-171409.json`.

| team | engine | build (`--opt`) | `--set` | QPS | p99 (ms) | recall | ghosts | lỗi | `slo_met` |
|---|---|---|---|---:|---:|---:|---:|---:|---|
| hv2a202603404 | `qd-int8` | mặc định (`""`) | `ef=128` | 4 593,6 | 9,1 | 0,9737 | 0 | 0 | True |

`insert_lag_p99_s`: 0,103 s · `erasure_lag_p99_s`: 0,097 s · `write_ratio`: 0,996

Năm câu giải thích, mỗi câu dẫn số đo Phần A–C:
1. **Vì sao chọn cấu hình này.** Trước khi race, em dượt 7 lượt `churn` ở 16 client (`results/churn-*.json`). `qd-int8 ef=128` cho 4 607,4 QPS, ngang `ef=64` (4 039,2–4 764,2 QPS qua 3 lượt), nhưng recall sau churn đạt 0,9699, dư khoảng 0,07 so với ngưỡng, p99 8,39 ms và insert lag p99 0,098 s đều cách xa ngưỡng 25 ms và 2 s. Lượt race lặp lại đúng bức tranh đó (recall 0,9737, p99 9,1 ms, lag 0,103 s), nên cấu hình có khoảng an toàn ở cả 6 điều kiện khi giảng viên chạy lại trên máy khác.
2. **Vì sao vẫn đạt p99 ở 16 client.** Theo A3 (`results/ramp.csv`), Postgres HNSW ở 16 client đã qua đầu gối, CPU 3,83/4 lõi và p99 13,41 ms dù chỉ đọc. Qdrant duyệt đồ thị trên bản nén int8 rồi mới chấm lại bằng vector gốc (B1), nên ở 8 client chỉ dùng 1,8–2,5 lõi. Khi dượt `ef=128` ở 16 client có thêm ghi và xoá, nó vẫn chỉ dùng 3,24 lõi, nên hàng đợi không dồn và đuôi p99 thấp. Insert lag thấp (khoảng 0,1 s) vì điểm mới được ghi vào segment chưa đánh index và vẫn tìm thấy ngay bằng quét trực tiếp, sau đó optimizer mới gộp vào HNSW (`live_rows` 97 339 so với `indexed` 95 000 trong `stats_after` của churn).
3. **Vì sao không chọn Postgres.** Kết quả dượt: `pg-vchordrq probes=20` có p99 26,11 ms, trượt SLO, vì CPU kẹt ở 3,93/4 lõi. `pg-hnsw ef_search=40` đạt nhưng chỉ 2 911,5 QPS và insert lag p99 0,898 s, gấp khoảng 9 lần Qdrant, vì mỗi insert phải chèn nút vào đồ thị trong lúc tranh CPU với 16 client (3,88/4 lõi). `pg-hnsw ef_search=20` cho 4 353,0 QPS nhưng recall sau churn chỉ 0,9031, sát ngưỡng 0,90.
4. **Vì sao không chọn `ef` nhỏ hơn.** Theo B2, QPS của cùng một điểm dao động khoảng 21% giữa các lần chạy, nên chênh lệch QPS giữa `ef=64` và `ef=128` khi dượt là nhiễu, không phải khác biệt thật. Trong khi đó recall sau churn của `ef=64` chỉ 0,9506–0,9537, còn `ef=128` là 0,9699. Ở B1, `ef=32` vừa đạt 0,9001. Đề dặn không chọn cấu hình sát ngưỡng vì thứ hạng lấy từ lượt chạy lại trên máy khác, nên em đổi lấy khoảng an toàn recall mà gần như không mất QPS.
5. **Rủi ro còn lại và giới hạn.** Trong 4 lượt dượt Qdrant có 1 lỗi gRPC (`Exception deserializing response`, 1 trong 285 851 truy vấn). Lỗi này không phụ thuộc `ef` và có thể rơi vào lượt chạy lại, nhưng luật chấm cho chạy lại thêm một lần. Benchmark là closed loop nên đuôi thực tế dưới luồng giao dịch open loop sẽ tệ hơn số đo (A3). Lượt đua không đo cô lập chi nhánh: theo C5, Qdrant không có RLS, nên khi triển khai phải có gateway lấy `branch_id` từ JWT, tự chèn filter, và chặn truy cập trực tiếp vào Qdrant.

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
