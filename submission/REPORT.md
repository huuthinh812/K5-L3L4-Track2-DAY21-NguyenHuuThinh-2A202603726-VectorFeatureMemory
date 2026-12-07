# Báo cáo Lab 21: tra giao dịch tương tự trong luồng phê duyệt thẻ

**Họ tên** Nguyen Huu Thinh · **MSSV và mã học viên** `2A202603726`

**Máy đo** Intel Core i5-1235U, 10 lõi vật lý, 12 luồng, RAM 16 GB, Windows 11. Docker Desktop được cấp 4 CPU. Dùng `compose.yaml` cùng `compose.small.yaml`, ghim 2 CPU mỗi engine. Python 3.13.12. PostgreSQL kết nối qua IPv4 localhost.

## Phần A: ngân sách SLO

**A1.** Ngân sách minh hoạ cho một luồng tuần tự, tính bằng mili giây.

| Bước                    | Ngân sách | Chi phí dự kiến                                     |
| ----------------------- | --------: | --------------------------------------------------- |
| Mạng và API gateway     |        20 | Truyền yêu cầu, xác thực và trả phản hồi            |
| Lấy và biến đổi feature |        10 | Đọc feature và tạo đầu vào                          |
| Tra vector              |        25 | Truy vấn cùng thời gian chờ hàng đợi                |
| Rule engine             |        10 | Kiểm hạn mức và các luật giao dịch                  |
| Model chấm điểm         |        15 | Suy luận và tổng hợp tín hiệu                       |
| Ghi audit               |         5 | Xác nhận sự kiện đã được ghi hoặc xếp hàng bền vững |
| Dự phòng                |        15 | Hấp thụ biến động khi nhiều bước cùng chậm          |
| **Tổng**                |   **100** |                                                     |

Giới hạn p99 của bước tra vector bảo vệ nhóm giao dịch chậm nhất trước timeout. Trung bình có thể vẫn thấp khi một số truy vấn phải xếp hàng lâu. Cần đo p99 toàn luồng vì đuôi độ trễ của từng bước có thể trùng nhau.

**A2.** Exact PaySim có p50 **13,792 ms**, p99 **29,527 ms** và recall **1,0000**. Với khoảng 70 nghìn giao dịch, phép đo một client đã vượt ngân sách 25 ms ở đuôi. Nếu tạm coi p99 tỷ lệ thuận số dòng, ngưỡng là khoảng `70.000 × 25 / 29,527 ≈ 59.000` dòng. Đây là ước lượng từ một điểm đo. Chi phí kết nối, cache và tải đồng thời có thể làm ngưỡng thực tế đổi. Với yêu cầu hiện tại, cần thu hẹp tập exact bằng lọc hoặc thử ANN. [fraud.csv, `index=none`](../results/fraud.csv)

**A3.** Điểm gối nằm quanh **8 client**. Từ 4 lên 8, QPS tăng 828,9 → 974,2 và p99 lên 18,93 ms. Ở 16 client, QPS còn 956,4 và p99 lên 39,31 ms. Kiểm Little ở 8 client, `974,2 × 8,21 / 1.000 ≈ 8,00` yêu cầu đang xử lý. Giả sử một lượt tra cho mỗi giao dịch và cân tải đều, cần ít nhất `ceil(2.000 / 974,2) = 3` replica tương đương điểm đo 8 client để giữ p99 dưới 25 ms. Đây là ước lượng tải đọc. Cần đo lại với ghi/xoá đồng thời và khi mất một replica. [ramp.csv, `ef_search=40`](../results/ramp.csv) · [Biểu đồ ramp](../results/ramp.png)

## Phần B: index và đánh đổi

**B1.** Cả ba engine dùng build mặc định. Bảng lấy giá trị núm search nhỏ nhất trong sweep đạt recall ≥ 0,90, với 8 client.

| Engine        | Build (s) | Dung lượng (MB) | RAM container (MB) | Tham số        | Recall@10 |     QPS | p99 (ms) |
| ------------- | --------: | --------------: | -----------------: | -------------- | --------: | ------: | -------: |
| `pg-hnsw`     |      77,5 |           371,1 |              885,6 | `ef_search=20` |    0,9015 | 1.195,6 |    18,60 |
| `pg-vchordrq` |      22,0 |           394,4 |              900,3 | `probes=10`    |    0,9041 |   691,9 |    42,35 |
| `qd-int8`     |      17,1 |           402,0 |              463,4 | `ef=32`        |    0,9044 |   642,5 |    17,88 |

VectorChord build nhanh khoảng **3,52 lần** so với HNSW. Đổi lại, ở các điểm vừa qua ngưỡng recall, QPS thấp hơn và p99 cao hơn. Chia vector thành các cụm rồi dò thêm cụm giúp tăng recall nhưng tăng công tìm ứng viên. Dung lượng PostgreSQL là chỉ mục. Dung lượng Qdrant là collection trên đĩa. Các hàng Qdrant ghi 8 lỗi ở mỗi điểm sweep nên QPS cần đo lại trước khi so hạng. Lab này chưa đo `halfvec`. Mỗi thành phần float16 có nửa số byte của float32, nhưng phần đồ thị và bảng vẫn chiếm chỗ. Dung lượng vector nhỏ hơn có thể giảm băng thông bộ nhớ. [sweep.csv, nhóm theo `engine` và `params`](../results/sweep.csv) · [Đường cong Pareto](../results/pareto.png)

**B2.** Ba lần lặp `pg-hnsw ef_search=40` lúc 15:49:18, 15:49:36 và 15:49:53 có QPS **833,4 / 828,9 / 872,2** và đều đạt recall **0,9543**. Khoảng dao động là **43,3 QPS**, khoảng **5,1%** trung bình ba lượt. Chênh lệch ở cỡ này cần lặp thêm dưới cùng tải. Ba mẫu chỉ mô tả độ dao động quan sát được. [sweep.csv, ba hàng lặp cuối của `pg-hnsw`](../results/sweep.csv)

**B3.** Các khoảng dưới đây gộp đúng hai lần build HNSW ở mỗi tham số. Recall so với exact theo khoảng cách. Catch@1% đo tỷ lệ ca gian lận bắt được với ngân sách báo sai 1%.

| PaySim                       |          Fill |     Recall@10 |      Catch@1% |           AUC |     p99 (ms) |
| ---------------------------- | ------------: | ------------: | ------------: | ------------: | -----------: |
| Exact                        |        1,0000 |        1,0000 |        0,8915 |        0,9796 |       29,527 |
| HNSW `m=16,ef_search=5`      | 0,5005–0,5006 | 0,4716–0,4830 | 0,8679–0,8712 | 0,9652–0,9655 | 3,521–10,383 |
| HNSW `m=4,ef_search=5`       | 0,5001–0,5006 | 0,4199–0,4248 | 0,8612–0,8760 | 0,9518–0,9583 | 2,680–11,742 |
| HNSW `m=4,ef_search=10`      |        1,0000 | 0,7514–0,7586 | 0,8668–0,8707 | 0,9675–0,9681 |  2,938–8,979 |
| IVFFlat `lists=265,probes=8` |        1,0000 |        1,0000 |        0,8915 |        0,9796 |        4,378 |

[fraud.csv, lọc theo `index`, `build` và `setting`](../results/fraud.csv)

- **B3a.** `ef_search=5` cho khoảng 5/10 kết quả vì tập ứng viên hẹp. Truy vấn vẫn trả thành công. Cần cảnh báo theo phân bố `returned_count / k` và tỷ lệ truy vấn thiếu hàng, tách theo chi nhánh.
- **B3b.** So với exact, `m=16,ef_search=5` giảm **51,70–52,84 điểm phần trăm recall** và **2,03–2,36 điểm catch**. Với `m=4` ở cùng `ef_search`, mức giảm là **57,52–58,01 điểm recall** và **1,55–3,03 điểm catch**. Thứ tự catch đảo giữa hai lần build, nên chưa đủ bằng chứng cấu hình nào bắt tốt hơn ở điểm đó. Điểm gian lận thiên về hàng xóm gần có trọng số nghịch đảo khoảng cách. Đổi một số hàng xóm có thể làm recall giảm mạnh nhưng thay đổi điểm ít khi nhãn và trọng số còn lại tương tự. Nên theo dõi cả recall để bắt suy giảm index và catch@FPR để bảo vệ hiệu quả nghiệp vụ.
- **B3c.** Trên máy đo, IVFFlat `probes=8` đạt cùng recall và catch quan sát được như exact, với p99 **4,378 ms**. Nếu exact vừa ngân sách, ANN có thể cung cấp dư địa khi tăng tải. Ngoại suy quét tuần tự lên 100 triệu dòng từ A2 cho khoảng **42 giây** ở p99 theo mô hình tuyến tính, cần kiểm lại bằng dữ liệu lớn hơn.
- **B3d.** Hồ sơ đã xác nhận cũ có thể bỏ sót mẫu gian lận mới dù recall so với exact vẫn cao. Insert lag giúp giới hạn thời gian chờ của hồ sơ mới. Cần theo dõi catch theo thời gian và theo nhóm giao dịch để phát hiện độ trôi. [fraud.csv](../results/fraud.csv) · [Mô tả PaySim và độ tươi](../docs/LAB.md)

## Phần C: lọc theo chi nhánh và RLS

Mỗi ô ghi **fill / recall / p99 (ms)**. `foreign_rows` bằng 0 ở cả 21 dòng đo.

| Chế độ              | Chi nhánh 1 (~9,78%)    | Chi nhánh 18 (~1,04%)  | Chi nhánh 95 (~0,20%)   | Đường truy vấn                                      |
| ------------------- | ----------------------- | ---------------------- | ----------------------- | --------------------------------------------------- |
| `post-filter`       | 0,385 / 0,3683 / 5,399  | 0,044 / 0,0427 / 2,934 | 0,007 / 0,0067 / 2,003  | HNSW                                                |
| `iterative-strict`  | 1 / 0,9120 / 8,573      | 1 / 0,9027 / 16,437    | 1 / 0,9227 / 51,633     | HNSW                                                |
| `iterative-relaxed` | 1 / 0,9220 / 6,138      | 1 / 0,9473 / 9,202     | 1 / 0,9797 / 52,043     | HNSW                                                |
| `exact-btree`       | 1 / 1 / 22,063          | 1 / 1 / 3,890          | 1 / 1 / 3,579           | Bitmap B-tree + sort                                |
| `rls`               | 0,385 / 0,3683 / 16,843 | 0,044 / 0,0427 / 7,183 | 0,007 / 0,0067 / 11,696 | HNSW                                                |
| `rls-iterative`     | 1 / 0,9120 / 11,049     | 1 / 0,9027 / 19,253    | 1 / 0,9227 / 58,225     | HNSW                                                |
| Qdrant              | 1 / 0,9933 / 5,565      | 1 / 1 / 5,888          | 1 / 1 / 6,799           | Filtered HNSW cho nhánh 1, exact cho nhánh 18 và 95 |

[branch.csv, theo `branch` và `mode`](../results/branch.csv)

**C1.** Với 40 ứng viên, kỳ vọng `fill ≈ min(1, 40 × share / 10)` lần lượt **0,391 / 0,042 / 0,008**, gần số đo **0,385 / 0,044 / 0,007** của cả post-filter và RLS. Ở nhánh 18, trung bình chỉ **0,44/10** kết quả. Kiểm riêng số dòng ngoại bằng 0 vẫn đạt dù nhiều yêu cầu ra rỗng. Cần kiểm cả quyền truy cập và độ đầy.

**C2.** Nhánh nhỏ nhất chạy `exact-btree` theo bitmap B-tree rồi xếp hạng chính xác, p99 **3,579 ms**. Nhánh lớn nhất có p99 **22,063 ms** ở đúng đường đó, sát ngân sách ở một client. Có thể chọn exact cho tập ứng viên nhỏ, rồi chuyển sang ANN có lọc khi exact chạm ngân sách qua thử tải theo kích thước. Tỷ lệ chi nhánh riêng lẻ chưa đủ để đặt ngưỡng.

**C3.** Ở nhánh 18, relaxed cho recall **0,9473** và p99 **9,202 ms** so với strict **0,9027** và **16,437 ms**. Ở nhánh 95, p99 hai chế độ đều trên 50 ms. Relaxed nới thứ tự khi duyệt ứng viên, vì vậy dùng CTE `MATERIALIZED` và sắp theo `d + 0` bên ngoài. Bỏ bước sort có thể trả hàng xóm sai thứ tự. Sort chỉ sửa thứ tự của tập đã lấy. Kết quả độ trễ cần lặp để kiểm độ ổn định. [branch.csv](../results/branch.csv)

**C4.** Kết quả kiểm thử phân quyền trong fixture của lab.

| Phép thử                      | Thấy được | Ngoại chi nhánh | Quan sát                                 |
| ----------------------------- | --------: | --------------: | ---------------------------------------- |
| Analyst, ngữ cảnh transaction |     1.864 |               0 | Chỉ thấy chi nhánh đã cấp                |
| Analyst, thiếu ngữ cảnh       |         0 |               0 | Fail-closed                              |
| Pool giữ ngữ cảnh cũ          |    17.605 |          17.605 | Context của request trước bị tái sử dụng |
| View dùng quyền owner         |   180.000 |         178.136 | Quyền owner vượt chính sách              |
| View invoker                  |     1.864 |               0 | Áp dụng quyền của caller                 |
| Hàm definer                   |        10 |               8 | Đường gọi có quyền owner                 |
| Hàm invoker                   |         2 |               0 | Giữ đúng nhánh dù fill thấp              |
| Role ETL có BYPASSRLS         |   180.000 |         178.136 | Quyền đặc biệt cần tách khỏi API         |

[leak-20261207-160628.json](../results/leak-20261207-160628.json)

| Đường rò | Kiểm soát và assertion CI                                                                                                                                     |
| -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Pool     | Gắn ngữ cảnh trong transaction. Tái sử dụng một kết nối từ request A sang request thiếu context và xác nhận request sau trả rỗng.                             |
| View     | Dùng quyền invoker cho view phục vụ. CI gọi bằng role ứng dụng và xác nhận tập trả về thuộc nhánh đã cấp.                                                     |
| Hàm      | Dùng invoker, hoặc thu quyền thực thi hàm đặc quyền khỏi API. CI xác nhận lookup hợp lệ không trả hàng ngoại và đường đặc quyền bị từ chối với role ứng dụng. |
| ETL      | Tài khoản ETL riêng và tài khoản phục vụ không có BYPASSRLS. CI xác nhận role phục vụ không thể chuyển sang role ETL.                                         |

**C5.** Theo cột `plan`, nhánh 18 và 95 có **1.864** và **358** điểm dưới ngưỡng lab khoảng **2.560** vector, đi đường exact theo payload. Nhánh 1 có **17.605** điểm, đi filtered HNSW. Gateway phải lấy `branch_id` từ danh tính đã xác thực, ghép filter bắt buộc và từ chối nếu thiếu ngữ cảnh. Khoá mạng để chỉ gateway gọi Qdrant. Chi phí là thêm một lớp cần giám sát, một lần truyền và quản lý quyền truy cập. [branch.csv, nhóm `qdrant`](../results/branch.csv)

## Phần D: cuộc đua giờ cao điểm

**Cấu hình đã chọn để đua** `qd-int8`, build mặc định, `ef=64`, mã `2A202603726`. Lượt chính thức đang chờ `cog-demo` kết thúc hoặc được phép dừng. Lab yêu cầu tắt container ngoài lab trước khi đo. Số dưới đây là **lượt dượt** với tải tương ứng của bài đua, chưa có dòng leaderboard.

| Chỉ số dượt             |       Số đo | Kết quả kiểm ngưỡng                         |
| ----------------------- | ----------: | ------------------------------------------- |
| Thông lượng             | 1.049,9 QPS | Thông lượng quan sát                        |
| Recall@10 trên tập sống |      0,9539 | Đạt                                         |
| p99 truy vấn            |    33,08 ms | Trượt                                       |
| Insert lag p99          |     1,432 s | Đạt                                         |
| Ghost hit               |           0 | Đạt                                         |
| Lỗi                     |          16 | Trượt, client sẵn sàng muộn                 |
| Tỷ lệ ghi kịp           |      99,58% | Đạt, lấy min giữa insert và số khách đã xoá |
| Erasure lag p99         |     1,218 s | Chỉ số báo cáo                              |

[churn-qd-int8-20261207-162554.json](../results/churn-qd-int8-20261207-162554.json)

1. Exact ở A2 có p99 **29,527 ms**, nên ứng viên giờ cao điểm cần giảm chi phí truy vấn so với quét toàn tập. [fraud.csv, `index=none`](../results/fraud.csv)
2. Ở A3, tăng từ 8 lên 16 client đưa p99 **18,93 → 39,31 ms** trên HNSW. Vì vậy đánh giá lựa chọn bằng tải 16 client có ghi/xoá. [ramp.csv](../results/ramp.csv)
3. Điểm đọc Qdrant `ef=64` ở B1 có recall **0,9508** và p99 **22,13 ms**. Hàng đó có 8 lỗi nên cần theo dõi khởi động client khi chuyển sang đua. [sweep.csv, `qd-int8 ef=64`](../results/sweep.csv)
4. Ở B3, PaySim exact và IVFFlat `probes=8` cùng có catch **0,8915**. Cần đo catch riêng trên Qdrant trước triển khai nghiệp vụ. [fraud.csv](../results/fraud.csv)
5. Qdrant trả đủ kết quả ở chi nhánh 18 với 0 dòng ngoại trong phép đo có filter. Gateway bắt buộc lọc vẫn là điều kiện kiến trúc. [branch.csv, `branch=18,mode=qdrant`](../results/branch.csv)

## Phần E: memo kiến trúc cho hội đồng rủi ro

Đề xuất Qdrant tách riêng ở chế độ chạy song song để đánh giá. Luồng phê duyệt hiện tại tiếp tục quyết định. Lượt dượt đạt **1.049,9 QPS**, recall **0,9539**, p99 **33,08 ms** và **16 lỗi**, nên chưa đủ căn cứ đưa vào đường phê duyệt. Phép đo chi nhánh 18 có fill **1,00**. Catch@1% **0,8915** là baseline exact PaySim. Ứng viên Qdrant còn cần phép đo catch trên cùng cách chia thời gian. [Lượt dượt](../results/churn-qd-int8-20261207-162554.json) · [Branch](../results/branch.csv) · [PaySim](../results/fraud.csv)

Gateway gắn chi nhánh theo danh tính đã xác thực và từ chối yêu cầu thiếu ngữ cảnh. Bốn nhóm lỗi trong C4 cho thấy phải thử pool, view, hàm và role đặc quyền. Cần kiểm thêm đường quản trị và khôi phục snapshot. [Kiểm thử cô lập](../results/leak-20261207-160628.json)

Thiết kế coi vector liên kết lại được qua lineage là dữ liệu cần bảo vệ như nguồn giao dịch nhạy cảm. Khi có yêu cầu hợp lệ, tra `customer_id → point_id`, chặn nạp lại, xoá ở cả index đang phục vụ và bản dự phòng. Erasure p99 dượt **1,218 s** chỉ đo thao tác trong lab. Mốc **20 ngày** thuộc quy trình xử lý yêu cầu. VACUUM và optimizer thu hồi dữ liệu ở tầng lưu trữ. Xoá an toàn còn cần kiểm snapshot, bản sao và đường khôi phục. Nếu pháp chế xác nhận căn cứ lưu giữ, cách ly phần bắt buộc giữ khỏi index phục vụ và thông báo theo quy định. [Luật 91/2025, Điều 2, Điều 4 khoản 1 điểm d, Điều 14 và 19](https://congbao.chinhphu.vn/van-ban/luat-so-91-2025-qh15-45578/57730.htm) · [NĐ 356/2025, Điều 4 và Điều 5 khoản 4](https://congbao.chinhphu.vn/van-ban/nghi-dinh-so-356-2025-nd-cp-468371.htm) · [Lượt dượt](../results/churn-qd-int8-20261207-162554.json)

Dùng kiểm soát tương ứng cấp 3 làm giả định thiết kế nếu đây là dịch vụ khách hàng 24/7. Ngân hàng xác nhận cấp độ theo Điều 5 và phân loại theo Điều 4. Đề xuất mã hoá khi lưu, sao lưu tự động, diễn tập khôi phục, log tập trung và tài khoản dịch vụ riêng có người chịu trách nhiệm. Qdrant cần quy trình vận hành và khôi phục riêng. [TT 09/2020, Điều 4, 5, 8, 22, 26 và 28](https://congbao.chinhphu.vn/van-ban/thong-tu-so-09-2020-tt-nhnn-32321/33063.htm)

Nếu catch giảm sau triển khai, tắt cờ dùng tín hiệu vector và quay lại index tốt đã xác minh sau khi phát lại các lệnh xoá. Nhắm hoàn tất trong một lần phân phối cấu hình, mục tiêu thiết kế **≤ 60 giây**, cần diễn tập để xác nhận. PaySim là mô phỏng và Cohere chỉ là proxy. Với vòng lặp đóng và 100 nghìn vector vừa RAM, phép đo có thể bỏ sót đuôi độ trễ khi yêu cầu đến độc lập hoặc dữ liệu vượt RAM. [Mô hình đo của lab](../docs/LAB.md)

## Ghi chú dùng AI

Dùng OpenAI Codex để chuẩn bị môi trường, đối chiếu CSV/JSON.
