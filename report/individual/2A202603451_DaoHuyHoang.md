# Báo cáo cá nhân — Lab 19

## 1. Thông tin

- Họ và tên: Dao Huy Hoang
- MSSV: 2A202603451
- Lớp: K5 - L3/L4 - Track2
- Repo bài nộp: https://github.com/hoang2k3ai/K5-L3L4-Track2-DAY19-DaoHuyHoang-2A202603451-Lakehouse-AI-Data
- Commit được nộp: 75eb2e3 (báo cáo) và e8a3c28 (code, log, manifest)
- Python, hệ điều hành và phiên bản dependency thực tế: Python 3.12.10, Windows (win32). Dùng môi trường ảo .venv. Cài pytest 8.4.2 và numpy 2.0.2 từ file lab/config/requirements.txt.

## 2. Tóm tắt cách làm

Đầu tiên mình đọc README và mấy file trong docs để biết phải làm gì. Sau đó tạo venv, cài dependency rồi chạy check_frozen.py. Kết quả báo FROZEN OK 17/17. Chạy thử python lab/src/template.py lúc đó vẫn chạy được nhưng các hàm còn để trống nên test chưa đạt.

Mình chỉ sửa file lab/src/template.py, còn engine, raw-data và test giữ nguyên. Mình làm lần lượt từ M1 đến M5, cuối cùng làm thêm phần stretch S1.

Ở M1 mình nạp corpus v1, gắn chunk_hash cho từng chunk rồi append vào bảng. Snapshot đầu tiên ra số 1001. Mình ghi file run_manifest.json với các thông tin snap_v1, model, dimension, prompt và index. Sau đó nạp corpus v2, thay các dòng theo chunk_id, ra snapshot 1002. Đọc lại manifest từ đĩa rồi đọc snapshot 1001 để lấy lại câu có 1.5%. Đọc latest thì ra 2.0%. Sau khi đọc snapshot cũ, current snapshot vẫn là 1002.

Ở M2 mình tạo một đối tượng DirectPathTableReader từ metadata_path. Nó đọc được 8 dòng nhưng khi gọi write_rows thì bị lỗi PermissionError. Sau đó mình dùng catalog.load_table rồi append thêm một chunk, được 9 dòng và snapshot tăng lên.

Ở M3 mình nạp 8 chunk cũ trước, rồi nạp riêng chunk thu hồi ở một commit khác. Chunk này nằm trong file riêng. Gọi logical_delete xóa CHUNK-RECALL-01. Ở latest không còn chunk này, nhưng đọc snapshot trước đó vẫn thấy, và file trên đĩa vẫn còn. Chạy expire_snapshots(keep_last=1) thì không đọc được snapshot cũ nữa nhưng file vẫn còn. Chạy thêm remove_orphan_files thì file mới mất hẳn. Mình kiểm tra bằng recall_file.exists() sau từng bước.

Ở M4 mình dùng khóa gồm chunk_hash, model_id và dimension. Mình copy danh sách embedding cũ sang output rồi mới duyệt chunk. Nếu khóa đã có thì bỏ qua, chưa có mới gọi embedder. Lần đầu 8 chunk nên gọi 8 lần. Lần v2 chỉ 2 chunk đổi nên gọi 2 lần. Lần đổi 128d thì gọi 8 lần vì dimension khác. Tổng 18 dòng, có cả 64d lẫn 128d.

Ở M5 mình tạo bảng có partition_spec với bucket 4 depot và truncate 2 region. Mình nhóm 8 chunk theo depot_id rồi append từng nhóm, được 4 file. Gọi explain_pruning với region_prefix là HN và depot_id là HN-CG thì quét 1 file, bỏ qua 3 file, trả đúng 2 chunk COD.

Phần stretch mình upgrade bảng từ version 2 lên 3 rồi xóa CHUNK-SLA-04B. Engine sinh file puffin/dv-*.json. Snapshot v2 đọc được 8 dòng, snapshot v3 được 7 dòng và có _row_id.

Engine trong bài là mô phỏng bằng JSON/JSONL, bucket dùng MD5 chứ không phải Murmur3 như Iceberg thật. Embedder cũng chỉ là test double hash, không phải model Qwen.

## 3. Kết quả và bằng chứng

Code nằm ở `../../lab/src/template.py`. Log chạy thật nằm trong `../../lab/results`. Commit chứa toàn bộ là e8a3c28. Mình không sửa tay log hay số liệu.

Lệnh chạy core:

```
python lab/tools/test_lab.py lab/tests/autograder -q -m "not stretch"
```

Kết quả 8 passed, 2 deselected. Log ở `../../lab/results/pytest-core.txt`.

### M1 — Time Travel và Run Manifest

Kết quả mình chạy ra:

- snap_v1 = 1001, snap_v2 = 1002.
- current_snapshot_after_time_travel = 1002, read_did_not_rollback = True.
- historical_cod_text có chữ "1.5%", latest_cod_text có chữ "2.0%".
- historical_chunk_hashes có đúng 8 giá trị.
- File manifest có snapshot_id 1001, model_id Qwen3-Embedding-0.6B-LocalZeroKey, dimension 64, prompt_version ops-assistant-v2.3, index_version cosine-mrl64-v1.

Lệnh kiểm tra riêng: `python lab/tools/test_lab.py lab/tests/autograder -k m1 -q` được 2 passed. Commit e8a3c28, log `../../lab/results/pytest-core.txt`, manifest `../../lab/results/run_manifest.json`.

Giải thích: mỗi snapshot là một phiên bản dữ liệu. Manifest ghim lại snapshot với mấy thông tin model, dimension, prompt và index nên mình biết lúc đó dùng đầu vào nào. Đọc snapshot 1001 bằng read_rows(snapshot_id=1001) chỉ là đọc cũ, không làm bảng quay về cũ, nên current vẫn là 1002. Nếu gọi rollback_to_snapshot thì mới đổi con trỏ, nhưng mình không làm vậy.

### M2 — Direct Path và Catalog

Kết quả:

- direct_read_count = 8.
- direct_write_blocked = True vì write_rows ném PermissionError.
- catalog_count_after_write = 9.
- catalog_snapshot_advanced = True.

Lệnh: `python lab/tools/test_lab.py lab/tests/autograder -k m2 -q` được 1 passed. Commit e8a3c28, log `../../lab/results/pytest-core.txt`.

Giải thích: đọc thẳng theo đường dẫn metadata thì chỉ đọc được, không ghi được. Muốn ghi phải đi qua catalog. Catalog giữ con trỏ trong catalog.json, mỗi lần commit phải khớp version rồi thay con trỏ bằng os.replace. Nhờ vậy snapshot cũ không bị ghi đè.

### M3 — Delete-But-Still-There

Kết quả:

- present_in_latest = False.
- present_in_prior_snapshot = True.
- physical_file_exists_after_delete = True.
- prior_snapshot_readable_after_expire = False.
- physical_file_exists_after_expire_before_orphan = True.
- physical_file_exists_after_orphan_cleanup = False.
- removed_orphan_files có 1 file, ví dụ data/part-683726e6d3.jsonl.

Lệnh: `python lab/tools/test_lab.py lab/tests/autograder -k m3 -q` được 2 passed. Commit e8a3c28, log `../../lab/results/pytest-core.txt`.

Giải thích: mình nạp chunk thu hồi ở commit riêng nên nó nằm file riêng. Lúc logical_delete, snapshot mới bỏ tham chiếu file đó, còn snapshot cũ vẫn giữ nên đọc vẫn ra và file vẫn nằm trên đĩa. Sau expire, snapshot cũ mất khỏi metadata nên không đọc được nữa, nhưng file vẫn chưa bị xóa. Đến khi chạy remove_orphan_files thì file mới bị unlink. Ba bước này cho kết quả khác nhau rõ ràng.

### M4 — Hash-Keyed Incremental Re-Embed

Kết quả:

- initial_embed_calls = 8.
- incremental_embed_calls = 2.
- cutover_dim128_calls = 8.
- total_embedding_rows = 18.
- has_both_dim64_and_dim128 = True.

Lệnh: `python lab/tools/test_lab.py lab/tests/autograder -k m4 -q` được 2 passed. Commit e8a3c28, log `../../lab/results/pytest-core.txt`.

Giải thích: khóa gồm chunk_hash, model_id và dimension. Nếu khóa có rồi thì khỏiembed lại. Corpus v2 chỉ đổi 2 chunk COD nên lần hai chỉ gọi 2 lần. Lần chuyển sang 128d thì dimension khác nên gọi lại 8 lần. Mình giữ hết dòng cũ nên tổng có 18 dòng, có cả 64d và 128d. Nếu mình để output = [] thì các vector cũ mất hết và sẽ sai yêu cầu.

### M5 — Partition Pruning

Kết quả:

- total_files = 4.
- files_scanned = 1.
- files_pruned = 3.
- matched_chunk_ids = ["CHUNK-COD-01A", "CHUNK-COD-01B"].

Lệnh: `python lab/tools/test_lab.py lab/tests/autograder -k m5 -q` được 1 passed. Commit e8a3c28, log `../../lab/results/pytest-core.txt`.

Giải thích: mình tạo bảng với bucket(4, depot_id) và truncate(2, region), append 4 nhóm theo depot nên có 4 file. Khi lọc HN-CG và vùng HN, engine nhìn summary trong manifest rồi bỏ qua 3 file chắc chắn không khớp, chỉ quét 1 file. Kết quả trả đúng 2 chunk của chính sách COD. Engine dùng MD5 cho bucket, khác với Murmur3 trong Iceberg thật.

### Stretch S1: v2→v3 (tùy chọn, +5)

Kết quả:

- format_version_after_upgrade = 3.
- v2_snapshot_count = 8.
- v3_snapshot_count = 7.
- puffin_dv_created = True.
- row_ids_present = True.

Lệnh: `python lab/tools/test_lab.py lab/tests/autograder -m stretch -q` được 2 passed, 8 deselected. Commit e8a3c28, log `../../lab/results/pytest-stretch.txt`.

Giải thích: sau khi upgrade lên version 3, lúc xóa CHUNK-SLA-04B engine ghi sidecar puffin/dv-*.json chứa danh sách row id cần xóa. Mỗi dòng cũng có _row_id. Đọc snap_v2 vẫn ra 8 dòng, snap_v3 ra 7 dòng. File sidecar này là JSON mô phỏng, không phải file Puffin binary chuẩn. Phần này là bonus +5, nằm ngoài 100 điểm core.

Ngoài ra mình chạy kiểm tra biên và FROZEN: `python lab/tools/test_lab.py lab/tests/test_edge_cases.py lab/tests/test_frozen.py -q` được 20 passed, log `../../lab/results/pytest-edge.txt`. Chạy full `lab/tests` được 35 passed.

## 4. Quyết định kỹ thuật

Mình chọn nạp chunk thu hồi ở một commit riêng, không gộp chung với 8 chunk v1.

Đầu vào là 8 chunk corpus v1 cộng thêm 1 chunk thu hồi. Đầu ra là 2 file vật lý riêng biệt. Cái được là mình thấy rõ ba trạng thái xóa: ẩn ở snapshot mới, mất khả năng đọc ở snapshot cũ sau expire, rồi mất hẳn file sau orphan cleanup. Cái mất là có thêm một file và một snapshot, nhưng với bài này thì có vậy mới kiểm tra được bằng Path.exists().

Nếu gộp chung file thì ở format v2 logical_delete sẽ tạo position delete, file vẫn được snapshot mới tham chiếu nên remove_orphan_files không xóa được. Khi đó không chứng minh được sự khác nhau giữa xóa logic và xóa vật lý. Trong Iceberg thật người ta dùng delete file hoặc deletion vector; lab thì mô phỏng bằng cách tách file cho dễ nhìn.

## 5. Khó khăn và cách xử lý

Khó nhất là phân biệt ba trạng thái "đã xóa". Mình từng nghĩ expire_snapshots là đã xóa file, nhưng thực ra nó chỉ bỏ snapshot khỏi metadata. Mình xử lý bằng cách chạy riêng từng bước trong run_delete_but_still_there_drill và in recall_file.exists() sau mỗi bước, rồi đối chiếu với hai test M3.

Khó thứ hai là giữ vector cũ khi đổi dimension. Mình lỡ nghĩ đến việc tạo danh sách mới rồi thêm dần, nhưng làm vậy sẽ mất 10 vector cũ. Cách sửa là copy existing_embeddings sang output trước, rồi chỉ thêm bản ghi mới. Mình kiểm tra lại bằng total_embedding_rows = 18 và has_both_dim64_and_dim128 = True.

Lúc mới bắt đầu, smoke chạy sạch nhưng autograder vẫn fail vì các hàm TODO còn trả giá trị mặc định. Sau khi điền xong thì chạy lại: core 8 passed, stretch 2 passed, edge và frozen 20 passed, full suite 35 passed. check_frozen.py cũng báo FROZEN OK 17/17.

## 6. Tự đánh giá và sử dụng AI

Đối chiếu với docs/RUBRIC.md:

- CP1 / M1: 25/25. Đọc được 1.5% ở snapshot cũ, 2.0% ở latest, current vẫn là snapshot v2.
- CP2 / M2: 10/10. Direct path đọc 8 dòng và chặn ghi, catalog ghi được dòng thứ 9.
- CP3 / M3: 25/25. Ba bước xóa đúng như yêu cầu.
- CP4 / M4: 25/25. Số lần gọi 8, 2, 8; tổng 18 dòng; có cả 64d và 128d.
- CP5 / M5: 15/15. Có 4 file, bỏ qua 3 file, trả đúng CHUNK-COD-01A và CHUNK-COD-01B.

Tổng core 100/100. Phần stretch được +5/5 vì đủ hai test và giải thích được row ID cùng sidecar. Điều kiện đạt là ít nhất 75 điểm và M1, M3, M4 phải đạt; bài mình thỏa mãn. Không có mục nào chưa đạt.

Về AI: mình dùng AI để hỏi lại mấy khái niệm như snapshot, time travel, hash-keyed re-embed, và nhận gợi ý cách viết các hàm TODO. AI cũng gợi ý cách trình bày báo cáo này. Mình tự kiểm chứng bằng cách chạy template.py, autograder, edge cases và check_frozen.py thật. Log được tạo bằng lệnh chạy thật, mình không sửa tay và không dùng AI để tạo hoặc đổi kết quả test. Mình cũng không dùng lời giải supporter.

## 7. Tài liệu tham khảo

- README.md và các file trong docs: student_guide.md, CHECKPOINTS.md, exercises.md, RUBRIC.md, RULES.md, SUBMISSION.md.
- docs/references/README.md và docs/references/duckdb/iceberg_duckdb_reference.sql. File SQL này chỉ để đối chiếu cú pháp, mình không chạy DuckDB thật.
- lab/src/lakehouse_engine.py để xem API của engine được cấp.
- lab/tests/autograder/test_lab.py để biết autograder mong đợi gì.
- Iceberg specification: https://iceberg.apache.org/spec/
- Puffin specification: https://iceberg.apache.org/puffin-spec/
