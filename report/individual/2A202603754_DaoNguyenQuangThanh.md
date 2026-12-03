# Báo cáo cá nhân — Lab 19

## 1. Thông tin

- Họ và tên: Đào Nguyễn Quang Thành
- MSSV: 2A202603754
- Lớp: L3
- Repo bài nộp: https://github.com/ThanhDao11/K5-L3L4-Track2-DAY19-DaoNguyenQuangThanh-2A202603754-Lakehouse-AI-Data
- Commit được nộp: `0d9a1e1` (code và log kiểm thử; commit kế tiếp chỉ cập nhật báo cáo)
- Python, hệ điều hành và phiên bản dependency thực tế: Python 3.12.10, Windows 10, pytest 8.4.2, NumPy 2.0.2.

## 2. Tóm tắt cách làm

Đã hoàn thành M1-M5 và hoàn thiện bổ sung S1. Run manifest ghim snapshot và cấu hình dùng để đọc lại dữ liệu lịch sử. Catalog quản lý các lần ghi và cập nhật snapshot hiện hành. Thử nghiệm xóa tách ba bước: ẩn chunk khỏi snapshot mới, loại snapshot cũ khỏi metadata hiện hành và dọn file hết tham chiếu. Phần vector chỉ tính lại khi khóa nội dung hoặc cấu hình thay đổi. Phần partition pruning dùng metadata để loại file trước khi quét dữ liệu.

Engine dùng JSON/JSONL để mô phỏng snapshot, catalog và deletion vector trên hệ thống file. Embedder sinh vector xác định từ hash để đo số lượt gọi và kiểm tra khả năng giữ hai dimension.

## 3. Kết quả và bằng chứng

Mã nguồn nằm trong [template.py](../../lab/src/template.py). Bộ core đạt **8 test** và bộ edge/FROZEN đạt **20 test**. [Log core](../../lab/results/pytest-core.txt) · [Log edge/FROZEN](../../lab/results/pytest-edge.txt)

### M1 — Time Travel và Run Manifest

Chương trình nạp corpus v1 và lưu snapshot `1001` vào `run_manifest.json` cùng cấu hình model, dimension, prompt và index. Sau khi cập nhật corpus lên v2, chương trình đọc lại manifest từ đĩa và dùng snapshot đã ghim để truy xuất chunk `CHUNK-COD-01A`.

Phí COD là **1.5%** ở snapshot v1 (`1001`) và **2.0%** ở snapshot mới nhất (`1002`). Sau khi Time Travel đọc snapshot v1, con trỏ hiện hành vẫn ở snapshot v2 (`1002`).

- **Lệnh kiểm tra** `python lab/tools/test_lab.py lab/tests/autograder -k m1 -q --basetemp <thư_mục_tạm>`
- **Kết quả** `2 passed, 8 deselected`.
- **Commit** `3169a98` (`CP1`).
- **Bằng chứng** [Log M1](../../lab/results/pytest-m1.txt) và [run manifest](../../lab/results/run_manifest.json).

### M2 — Direct Path và Catalog

Sau khi nạp corpus v1, `DirectPathTableReader` mở file metadata của snapshot ban đầu và đọc **8 dòng** từ các file dữ liệu được snapshot tham chiếu. Lệnh `write_rows()` trả về lỗi `PermissionError` vì API direct path của lab chỉ hỗ trợ đọc.

Cùng chunk đó được thêm thành công sau khi mở lại bảng qua `LocalIcebergCatalog`. Khi commit, engine kiểm tra phiên bản metadata và cập nhật con trỏ của catalog sang metadata mới. Do đó, lần đọc tiếp theo qua catalog thấy **9 dòng**. ID snapshot mới lớn hơn ID ban đầu và trùng với ID snapshot hiện hành, xác nhận bảng đã chuyển sang snapshot mới.

- **Lệnh kiểm tra** `python lab/tools/test_lab.py lab/tests/autograder -k m2 -q --basetemp <thư_mục_tạm>`
- **Kết quả** `1 passed, 9 deselected`.
- **Commit** `0eb4939` (`CP2`).
- **Bằng chứng** [Log M2](../../lab/results/pytest-m2.txt).

### M3 — Delete-But-Still-There

Chunk `CHUNK-RECALL-01` được thêm bằng một commit riêng, tạo file dữ liệu riêng để theo dõi qua ba bước.

1. **Logical delete.** Snapshot mới nhất không còn chunk thu hồi. Đọc snapshot ngay trước khi xóa vẫn thấy chunk vì snapshot cũ còn tham chiếu đến file dữ liệu. Kiểm tra trên đĩa xác nhận file vẫn tồn tại.
2. **Expire snapshot.** `expire_snapshots(keep_last=1)` giữ lại snapshot mới nhất. Khi yêu cầu snapshot cũ qua API của bảng quản lý bởi catalog, chương trình nhận `KeyError` vì ID đó đã bị loại khỏi metadata hiện hành. File thu hồi vẫn còn trên đĩa.
3. **Orphan cleanup.** `remove_orphan_files()` xóa file thu hồi vì không còn snapshot nào trong metadata hiện hành tham chiếu đến file. Kiểm tra lại trên đĩa xác nhận file đã bị xóa.

- **Lệnh kiểm tra** `python lab/tools/test_lab.py lab/tests/autograder -k m3 -q --basetemp <thư_mục_tạm>`
- **Kết quả** `2 passed, 8 deselected`.
- **Commit** `5d00fb9` (`CP3`).
- **Bằng chứng** [Log M3](../../lab/results/pytest-m3.txt).

### M4 — Hash-Keyed Incremental Re-Embed

`reembed_incremental()` dùng khóa `(chunk_hash, model_id, dimension)` để nhận biết vector đã có. Hàm giữ toàn bộ hàng cũ và chỉ gọi embedder cho khóa chưa xuất hiện.

1. **Corpus v1, 64d:** Chưa có vector nào nên embedder chạy **8 lần** cho 8 chunk.
2. **Corpus v2, 64d:** Chỉ hai chunk đổi nội dung nên có hai hash mới. Embedder chạy **2 lần**, còn sáu chunk giữ nguyên hash dùng lại vector đã có.
3. **Corpus v2, 128d:** Dimension là một phần của khóa, nên cả tám chunk cần vector 128d dù nội dung vẫn là v2. Embedder chạy **8 lần** và thêm 8 hàng mới.

Kết quả cuối có **18 hàng vector**: 8 hàng 64d ban đầu, 2 hàng 64d cho nội dung đã đổi và 8 hàng 128d. Giá trị `has_both_dim64_and_dim128 = True` xác nhận hai dimension cùng tồn tại sau khi chuyển sang 128d.

Embedder của lab tạo vector xác định từ hash để đo số lần gọi và kiểm tra việc giữ song song hai dimension.

- **Lệnh kiểm tra** `python lab/tools/test_lab.py lab/tests/autograder -k m4 -q --basetemp <thư_mục_tạm>`
- **Kết quả** `2 passed, 8 deselected`.
- **Commit** `3f6a9e5` (`CP4`).
- **Bằng chứng** [Log M4](../../lab/results/pytest-m4.txt).

### M5 — Partition Pruning

Corpus v1 được nhóm theo bưu cục và ghi thành **4 file dữ liệu**. Metadata của mỗi file lưu bucket của `depot_id` và tiền tố hai ký tự của `region` theo cấu hình `bucket(4, depot_id)` và `truncate(2, region)`.

Khi lọc bưu cục `HN-CG` và vùng có tiền tố `HN`, engine kiểm tra bucket và tiền tố trong manifest trước khi mở file dữ liệu. Plan có **4 file**, bỏ qua **3 file** và chỉ quét **1 file**. Sau khi lọc chính xác từng dòng trong file được quét, kết quả trả về `CHUNK-COD-01A` và `CHUNK-COD-01B`.

- **Lệnh kiểm tra** `python lab/tools/test_lab.py lab/tests/autograder -k m5 -q --basetemp <thư_mục_tạm>`
- **Kết quả** `1 passed, 9 deselected`.
- **Commit** `86e7c06` (`CP5`).
- **Bằng chứng** [Log M5](../../lab/results/pytest-m5.txt).

### Stretch S1: v2→v3 (tùy chọn, +5)

Bảng được tạo ở format v2 và ghi 8 chunk. Sau khi nâng lên format v3, thao tác logical delete với `CHUNK-SLA-04B` tạo snapshot mới và sidecar `puffin/dv-*.json`. Sidecar mô phỏng deletion vector bằng cách lưu ID dòng bị xóa để engine bỏ qua dòng đó khi đọc snapshot v3.

Time Travel vẫn đọc được **8 dòng** từ snapshot v2. Snapshot v3 trả về **7 dòng**, mỗi dòng có `_row_id`. Kiểm tra trên đĩa xác nhận sidecar JSON đã được tạo. Về cú pháp, lệnh `AT (VERSION => ...)` trong [SQL tham khảo DuckDB](../../docs/references/duckdb/iceberg_duckdb_reference.sql) tương ứng với việc chỉ định snapshot khi đọc.

- **Lệnh kiểm tra** `python lab/tools/test_lab.py lab/tests/autograder -m stretch -q --basetemp <thư_mục_tạm>`
- **Kết quả** `2 passed, 8 deselected`.
- **Commit** `0d9a1e1` (`S1 and report`).
- **Bằng chứng** [Log S1](../../lab/results/pytest-stretch.txt).

## 4. Quyết định kỹ thuật

Dùng khóa `(chunk_hash, model_id, dimension)` để quyết định vector nào cần tính mới. Khóa cho phép tái sử dụng vector khi cả nội dung lẫn cấu hình giữ nguyên. Việc giữ các hàng 64d khi thêm 128d làm tăng số hàng lưu trữ nhưng cho phép hai cấu hình cùng tồn tại trong lúc chuyển đổi. Lab kiểm chứng số lượt tính và số hàng bằng embedder mô phỏng. Việc đánh giá chất lượng truy xuất cần chạy với model và index thực tế.

## 5. Khó khăn và cách xử lý

- **Tương thích Python và NumPy.** Khi cài dependencies trên Python 3.15, quá trình cài NumPy 2.0.2 theo requirements báo lỗi. Thử lại với `numpy>=2.1.0` trên cùng môi trường vẫn gặp lỗi. Sau khi tạo lại môi trường ảo bằng Python 3.12.10, NumPy 2.0.2 được cài thành công và các bộ kiểm thử chạy được.
- **M3 — Theo dõi chunk và file thu hồi.** Việc API không còn đọc được chunk chưa đủ để xác định file đã bị xóa trên đĩa. Chunk thu hồi được ghi vào file riêng để kiểm tra khả năng đọc snapshot và sự tồn tại của file sau từng bước. Kết quả cho thấy file vẫn còn sau logical delete và expire snapshot, rồi mới bị xóa ở bước orphan cleanup.
- **M4 — Xác định khi nào cần tính lại vector.** Dùng riêng `chunk_id` có thể bỏ sót thay đổi nội dung. Thiếu `dimension` trong khóa có thể khiến lượt 128d dùng lại vector 64d. Khóa `(chunk_hash, model_id, dimension)` và việc giữ các hàng cũ cho phép kiểm chứng số lượt gọi **8 → 2 → 8** và tổng **18 hàng vector** sau khi chuyển dimension.

## 6. Tự đánh giá và sử dụng AI

Khâu chuẩn bị môi trường mất thời gian vì lỗi tương thích NumPy chỉ xuất hiện khi cài dependencies trên Python 3.15. Việc tạo lại môi trường bằng Python 3.12.10 giúp cài đúng phiên bản NumPy theo yêu cầu. Ở bài sau, cần kiểm tra khả năng cài toàn bộ requirements ngay từ CP0 để phát hiện sớm lỗi tương thích.

Điểm làm tốt là chọn được cách kiểm tra phù hợp với từng bước. Ở M3, kiểm tra cả khả năng đọc snapshot và sự tồn tại của file giúp xác định file bị xóa ở bước cleanup. Ở M4, đối chiếu số lượt gọi embedder với số hàng vector giúp kiểm chứng cả khả năng tái sử dụng vector và việc giữ đồng thời hai dimension sau khi chuyển đổi.

- Codex hỗ trợ triển khai M1–M5 và S1. Bằng chứng kiểm tra sau khi chạy được dẫn ở từng mục.

## 7. Tài liệu tham khảo

Không dùng tài liệu tham khảo ngoài repo.
