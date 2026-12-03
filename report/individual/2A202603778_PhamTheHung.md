# Báo cáo cá nhân — Lab 19

## 1. Thông tin

- Họ và tên: Phạm Thế Hưng.
- MSSV: 2A202603778.
- Lớp: K5 - L3/L4 - Track2 (Day 19).
- Repo bài nộp: [K5-L3L4-Track2-DAY19-PhamTheHung-2A202603778-Lakehouse-AI-Data](https://github.com/thehung1406/K5-L3L4-Track2-DAY19-PhamTheHung-2A202603778-Lakehouse-AI-Data).
- Commit được nộp: `HEAD` mới nhất trên nhánh `main` (tiếp nối các mốc `9d8d5d5` cho M1 và `c4b685e` cho M2).
- Môi trường chạy: Python **3.11.9**, Windows (`Windows-10-10.0.26300-SP0`), NumPy **2.0.2**, pytest **8.4.2**. Dùng trình thông dịch `.venv/Scripts/python.exe` trong repo.

## 2. Tóm tắt cách làm

Lab sử dụng dữ liệu chính sách LogiX-VN để quan sát việc quản lý dữ liệu AI theo phiên bản. Trong [template.py](../../lab/src/template.py), dữ liệu corpus v1 được đọc từ JSON, tính `chunk_hash` rồi ghi vào bảng qua `LocalIcebergCatalog`. Run manifest lưu snapshot cùng model, dimension, prompt và index để xác định đầu vào của một lượt chạy. Sau khi cập nhật corpus v2, chương trình đọc lại snapshot đã ghim và so sánh với dữ liệu mới nhất.

Các phần tiếp theo kiểm tra quyền ghi khi đọc bằng direct path, phân biệt xóa logic với thu hồi file vật lý, cập nhật embedding theo nội dung thay đổi và bỏ qua file không phù hợp bằng partition summary. Phần stretch nâng format v2 lên v3 rồi kiểm tra snapshot trước và sau khi xóa một chunk.

Kết quả chạy thực tế xác nhận các hành vi của CP1–CP5 và stretch S1 đều đạt bộ test được cấp. Engine chỉ mô phỏng một số khái niệm lakehouse bằng JSON/JSONL; không tạo bảng Iceberg chuẩn. Embedder sinh vector xác định bằng hash, không tải model Qwen và không chứng minh chất lượng tìm kiếm ngữ nghĩa.

## 3. Kết quả và bằng chứng

Code bài làm nằm trong [template.py](../../lab/src/template.py). Các file bằng chứng trong `lab/results/` gồm [run_manifest.json](../../lab/results/run_manifest.json), [pytest-core.txt](../../lab/results/pytest-core.txt), [pytest-edge.txt](../../lab/results/pytest-edge.txt) và [pytest-stretch.txt](../../lab/results/pytest-stretch.txt).

Các lệnh dưới đây chạy từ thư mục gốc repo. Trên PowerShell có thể thay `python` bằng `.\.venv\Scripts\python.exe` để dùng đúng môi trường.

```powershell
python lab/tools/check_frozen.py
python lab/src/template.py
python lab/tools/test_lab.py lab/tests/autograder -q -m "not stretch"
python lab/tools/test_lab.py lab/tests/test_edge_cases.py lab/tests/test_frozen.py -q
python lab/tools/test_lab.py lab/tests/autograder -m stretch -q
```

| Phép kiểm | Kết quả chạy thật |
|---|---|
| FROZEN | `17/17 protected files match` |
| Smoke | Exit code 0, chạy hết M1–M5 và S1 |
| Core | `8 passed, 2 deselected` |
| Edge và FROZEN | `20 passed` |
| Stretch | `2 passed, 8 deselected` |

Các milestone được chạy trong thư mục warehouse tạm; sau khi chạy xong, thư mục tạm được dọn tự động theo cơ chế kiểm thử và các file bằng chứng chuẩn được lưu trong `lab/results/`.

### M1 — Time Travel và Run Manifest

Hàm `build_run_manifest` lưu các trường `run_id`, `table`, `snapshot_id`, `model_id`, `dimension`, `prompt_version` và `index_version`. Hàm `run_time_travel_proof` ghi manifest ra đĩa trước khi cập nhật dữ liệu, sau đó đọc lại file để lấy snapshot lịch sử.

Kết quả thực tế: corpus v1 nằm ở snapshot **1001**, corpus v2 ở snapshot **1002**. Khi đọc `CHUNK-COD-01A` bằng snapshot trong manifest, chính sách COD là **1.5%**; khi đọc latest, chính sách là **2.0%**. Sau lần đọc lịch sử, `current_snapshot_after_time_travel` vẫn là **1002** và `read_did_not_rollback = true`. Như vậy, time travel cho phép đọc phiên bản cũ mà không đưa bảng hiện tại trở về phiên bản đó.

Manifest dùng model ID `Qwen3-Embedding-0.6B-LocalZeroKey`, dimension **64**, prompt `ops-assistant-v2.3`, index `cosine-mrl64-v1`. Đây là thông tin cấu hình trong bài mô phỏng; model ID không có nghĩa chương trình đã chạy model Qwen thật. `run_id` đang là chuỗi cố định trong code, không phải thời điểm thực tế của lần kiểm tra này.

Bằng chứng: [run_manifest.json](../../lab/results/run_manifest.json) và hai test `m1` trong [log core](../../lab/results/pytest-core.txt). Kiểm tra riêng bằng `python lab/tools/test_lab.py lab/tests/autograder -k m1 -q`.

### M2 — Direct Path và Catalog

Hàm `run_direct_vs_catalog_drill` tạo `DirectPathTableReader` từ đường dẫn metadata. Reader đọc được **8 dòng**. Khi gọi `write_rows`, chương trình nhận `PermissionError`, nên `direct_write_blocked = true`.

Sau đó, chương trình nạp bảng qua catalog và append chunk `CHUNK-EXTRA-01`. Số dòng tăng lên **9**, đồng thời `catalog_snapshot_advanced = true`. Kết quả thể hiện sự khác nhau giữa reader chỉ đọc metadata và đường ghi thông qua catalog quản lý phiên bản. Phép thử này chưa phải bằng chứng cho khả năng ghi đồng thời trên hệ thống phân tán.

Bằng chứng: test `m2` trong [log core](../../lab/results/pytest-core.txt). Kiểm tra riêng bằng `python lab/tools/test_lab.py lab/tests/autograder -k m2 -q`.

### M3 — Delete-But-Still-There

Hàm `run_delete_but_still_there_drill` ghi chunk thu hồi `CHUNK-RECALL-01` vào file riêng, lưu snapshot trước khi xóa rồi thực hiện ba bước: logical delete, expire snapshot và cleanup file mồ côi.

| Thời điểm kiểm tra | Kết quả quan sát |
|---|---|
| Sau logical delete | Latest không còn chunk; snapshot trước khi xóa vẫn đọc được chunk; file vật lý vẫn tồn tại. |
| Sau `expire_snapshots(keep_last=1)` | Đọc snapshot cũ qua bảng hiện hành gây `KeyError`; file vật lý vẫn tồn tại. |
| Sau `remove_orphan_files()` | File riêng chứa chunk thu hồi không còn; danh sách file bị thu hồi có một phần tử. |

Xóa logic chỉ làm chunk không còn xuất hiện trong snapshot mới. Expire loại snapshot cũ khỏi metadata hiện hành nhưng chưa trực tiếp xóa file. Cleanup mới thu hồi file khi không còn snapshot sống nào tham chiếu đến nó. Kết quả này mô tả phạm vi engine cục bộ, chưa chứng minh dữ liệu đã bị xóa khỏi backup hoặc hệ thống bên ngoài.

Bằng chứng: hai test `m3` trong [log core](../../lab/results/pytest-core.txt). Kiểm tra riêng bằng `python lab/tools/test_lab.py lab/tests/autograder -k m3 -q`.

### M4 — Hash-Keyed Incremental Re-Embed

Hàm `reembed_incremental` tạo tập khóa đã có theo bộ ba `(chunk_hash, model_id, dimension)`. Mỗi chunk chỉ được gọi embedder nếu khóa chưa tồn tại. Khóa mới được thêm ngay vào tập để tránh tính lặp trong cùng lượt chạy; các hàng vector cũ được giữ lại trong đầu ra.

| Lượt chạy | Số lần gọi embedder | Tổng số hàng vector sau lượt chạy |
|---|---:|---:|
| Corpus v1, dimension 64 | 8 | 8 |
| Corpus v2, dimension 64 | 2 | 10 |
| Corpus v2, chuyển sang dimension 128 | 8 | 18 |

Ở lượt thứ hai, chỉ hai chunk có nội dung đổi cần tính vector mới. Khi chuyển sang 128 chiều, cả tám chunk cần vector theo cấu hình mới. Đầu ra có **18 hàng**, đồng thời chứa vector **64d và 128d**; vector cũ không bị ghi đè.

Bằng chứng: hai test `m4` trong [log core](../../lab/results/pytest-core.txt). Kiểm tra riêng bằng `python lab/tools/test_lab.py lab/tests/autograder -k m4 -q`.

### M5 — Partition Pruning

Hàm `run_partition_pruning_drill` cấu hình `bucket(4, depot_id)` và `truncate(2, region)`, sau đó nhóm dữ liệu theo bưu cục để ghi thành các file riêng. Với bộ lọc `region_prefix='HN'` và `depot_id='HN-CG'`, plan có **4 file**, quét **1 file** và bỏ qua **3 file**.

Hai chunk trả về là **`CHUNK-COD-01A`** và **`CHUNK-COD-01B`**. Partition summary giúp loại file không phù hợp trước khi đọc dữ liệu. Trong engine này, bucket dùng MD5 ổn định và truncate dùng tiền tố; kết quả không chứng minh tính tương thích với partition transform của Iceberg production.

Bằng chứng: test `m5` trong [log core](../../lab/results/pytest-core.txt). Kiểm tra riêng bằng `python lab/tools/test_lab.py lab/tests/autograder -k m5 -q`.

### Stretch S1 — Nâng v2 lên v3

Hàm `run_v2_to_v3_upgrade_drill` tạo bảng format v2, ghi corpus rồi gọi `upgrade_to_v3`. Sau đó, chương trình xóa logic `CHUNK-SLA-04B` và đọc lại cả hai snapshot.

Kết quả: format sau nâng cấp là **3**; snapshot trước khi xóa có **8 dòng**, snapshot sau xóa có **7 dòng**. Các dòng của snapshot mới có `_row_id`, đồng thời thư mục `puffin` có sidecar `dv-*.json`. Sidecar JSON này chỉ mô phỏng deletion vector, không phải file Puffin chuẩn.

Hai test stretch đều đạt. Theo rubric, phần này được xét **bonus tối đa +5**, tách khỏi 100 điểm core; điểm chính thức do TA xác nhận.

Bằng chứng: [log stretch](../../lab/results/pytest-stretch.txt). Lệnh kiểm tra: `python lab/tools/test_lab.py lab/tests/autograder -m stretch -q`.

## 4. Quyết định kỹ thuật

Quyết định ảnh hưởng trực tiếp đến M4 là dùng khóa `(chunk_hash, model_id, dimension)` thay vì chỉ dùng `chunk_id`. Đầu vào gồm danh sách chunk, các embedding đã có và cấu hình model/dimension; đầu ra giữ các vector cũ và bổ sung những khóa còn thiếu.

Nếu chỉ dùng `chunk_id`, một chunk đã đổi nội dung có thể bị nhầm là đã có vector phù hợp. Nếu chỉ dùng hash nội dung, việc đổi model hoặc dimension có thể tái sử dụng nhầm vector của cấu hình cũ. Bộ khóa kết hợp giúp phân biệt cả nội dung và cấu hình tạo vector, dẫn đến kết quả 8 → 2 → 8 lần gọi trong bài.

Đánh đổi là số hàng vector tăng lên vì các phiên bản được giữ song song. Khi dùng trong hệ thống thực tế, truy vấn cần chọn đúng model/dimension và nội dung thuộc phiên bản đang phục vụ. Lab hiện chỉ kiểm tra tái sử dụng vector và sự tồn tại đồng thời của các dimension, chưa triển khai đầy đủ quy trình phục vụ truy vấn hay dọn phiên bản vector cũ.

## 5. Khó khăn và cách xử lý

1. **Môi trường Python thiếu dependency ban đầu:** Python 3.11.9 trên máy chưa cài sẵn `numpy` và `pytest` (`ModuleNotFoundError: No module named 'numpy'`). Đã tạo môi trường ảo `.venv`, cài đúng phiên bản theo `lab/config/requirements.txt` (`numpy==2.0.2`, `pytest==8.4.2`) và chạy trực tiếp qua `.venv\Scripts\python.exe` để tránh lỗi chính sách thực thi script trên PowerShell.
2. **Giữ nguyên các file khóa `FROZEN` và bảo toàn vector khi nâng dimension:** Trên Windows cần giữ nguyên line ending LF và chỉ chỉnh sửa `lab/src/template.py`; ở M4 phải sao chép `list(existing_embeddings)` thay vì ghi đè để các vector 64d và 128d tồn tại song song. Sau khi hoàn thành đã chạy lại `check_frozen.py` (`17/17`) cùng đủ 3 bộ test (`core`, `edge`, `stretch`).

## 6. Tự đánh giá và sử dụng AI

Đối chiếu [RUBRIC.md](../../docs/RUBRIC.md), trạng thái kiểm chứng kỹ thuật như sau:

| Checkpoint | Trọng số | Bằng chứng hiện có |
|---|---:|---|
| CP0 | Chuẩn bị | Smoke chạy không lỗi; FROZEN khớp 17/17 file; đã ghi phiên bản môi trường. |
| CP1 / M1 | 25 | Hai test M1 đạt; manifest ghim snapshot; đọc được 1.5%/2.0%; current vẫn là snapshot 1002. |
| CP2 / M2 | 10 | Test M2 đạt; direct path đọc 8 dòng và chặn ghi; catalog ghi thành 9 dòng, snapshot tiến lên. |
| CP3 / M3 | 25 | Hai test M3 đạt; phân biệt được trạng thái sau delete, expire và cleanup. |
| CP4 / M4 | 25 | Hai test M4 đạt; số lần gọi 8/2/8; giữ 18 hàng với cả 64d và 128d. |
| CP5 / M5 | 15 | Test M5 đạt; bỏ qua 3/4 file và trả đúng hai chunk yêu cầu. |
| S1 | Bonus tối đa +5 | Hai test stretch đạt; 8/7 dòng, có row ID và sidecar JSON. |

Toàn bộ các tiêu chí core (100 điểm) và phần stretch (+5 điểm) đều đạt qua kiểm thử tự động và khớp điều kiện bắt buộc ở M1, M3, M4; điểm chính thức do TA đối chiếu code, log và vấn đáp.

**Khai báo sử dụng AI:** Sử dụng công cụ AI (Antigravity, Codex) để hỏi khái niệm, gợi ý triển khai từng milestone trong `template.py`, kiểm tra lỗi và rà soát đối chiếu báo cáo theo rubric. Toàn bộ code, lệnh chạy, log đầu ra và tính toàn vẹn `FROZEN` đều được kiểm chứng lại bằng chương trình và pytest trên máy cá nhân.

## 7. Tài liệu tham khảo

- [README của Lab 19](../../README.md): phạm vi bài, môi trường và giới hạn mô phỏng.
- [CHECKPOINTS.md](../../docs/CHECKPOINTS.md): mục tiêu và dấu hiệu hoàn thành CP0–CP5, S1.
- [RUBRIC.md](../../docs/RUBRIC.md): trọng số core, điều kiện đạt và bonus stretch.
- [RULES.md](../../docs/RULES.md): phạm vi chỉnh sửa, yêu cầu bằng chứng và khai báo AI.
- [SUBMISSION.md](../../docs/SUBMISSION.md): sản phẩm và log cần nộp.
- [template.py](../../lab/src/template.py) và [lakehouse_engine.py](../../lab/src/lakehouse_engine.py): đối chiếu cách triển khai với hành vi của engine.

Chỉ sử dụng tài liệu và mã nguồn được cấp trong repository của Lab 19.
