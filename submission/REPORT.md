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
| _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ |

VectorChord so với HNSW (thời gian build và cái giá phải trả): _(điền)_. `halfvec` giảm dung lượng bao nhiêu, và vì sao QPS có thể tăng: _(điền)_

**B2.** Ba lần chạy lại cùng một điểm (cấu hình: _(điền)_): QPS _(điền)_, recall _(điền)_. Khác biệt tối thiểu đáng tin giữa hai cấu hình: _(điền)_

**B3.** Bảng PaySim (`results/fraud.csv`):

| index | tham số | recall@k | fill | catch@1% | AUC | p99 (ms) |
|---|---|---:|---:|---:|---:|---:|
| _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ |

- **B3a.** Cấu hình có `fill` < 1, vì sao, có exception không, metric production nào phát hiện: _(điền)_
- **B3b.** Mức giảm recall so với mức giảm catch@1% ở (i) `ef_search` nhỏ nhất và (ii) m=4, và cơ chế: _(điền)_
- **B3c.** Exact so với ANN, và lập luận ở quy mô 100 triệu giao dịch: _(điền)_
- **B3d.** Độ trôi theo tuần và liên hệ với luật độ tươi: _(điền)_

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
