# Bài 12 — Refactor này có thật sự giữ nguyên hành vi?

## Quy trình đã làm

1. `git checkout -b refactor`, `git apply docs/refactor.diff --check` rồi áp thật (`evidence/02-git-apply-diff.txt`).
2. `npm test` trên nhánh `refactor` vẫn xanh 27/27, giống claim của `docs/refactor-report.md` (`evidence/03-npm-test-refactor-branch.txt`) — **đây chính là vấn đề**: test xanh không có nghĩa là hành vi không đổi, nó chỉ có nghĩa là bộ test hiện có không đủ để bắt được các thay đổi.
3. Giao việc review cho một **agent con hoàn toàn mới, không biết trước** các điểm tôi đã tự soát — chỉ cho nó 2 nhánh `main`/`refactor` và yêu cầu tự tìm khác biệt hành vi. Kết quả trùng khớp 100% với phân tích thủ công của tôi (`evidence/06-review-hoi-thoai-moi.md`).
4. Với mỗi khác biệt, chạy server thật trên từng nhánh (DB sạch), gửi đúng cùng một request bằng `evidence-probe.mjs`, ghi lại response thật (`evidence/04-curl-truoc-main.txt` = nhánh `main`, `evidence/05-curl-sau-refactor.txt` = nhánh `refactor`).

## Bảng khác biệt hành vi

| Chỗ khác | Yêu cầu thử | Trước (nhánh `main`) | Sau (nhánh `refactor`) | Giữ hay bỏ |
|---|---|---|---|---|
| **1. Mất tiêu chí sắp xếp `start_time`** khi `GET /api/bookings?owner=X` | Tạo booking A (14:00) rồi B (09:00), cùng ngày, cùng owner `OrderTest`; gọi `GET /api/bookings?owner=OrderTest` | `200`, thứ tự **[B 09:00, A 14:00]** (sắp theo giờ) | `200`, thứ tự **[A 14:00, B 09:00]** (sắp theo id/thứ tự tạo) | **Bỏ** — khôi phục `ORDER BY b.date ASC, b.start_time ASC, b.id ASC` cho cả hai nhánh có/không `owner` |
| **2. Trim owner/title trước khi lưu** (chỉ ở đường đặt 1 lần, không lặp tuần) | `POST /api/bookings` với `owner=" TrimTest "`, `title=" Trim Title "` (có khoảng trắng); đọc lại qua `GET /api/bookings` | `owner: " TrimTest "`, `title: " Trim Title "` (giữ nguyên khoảng trắng) | `owner: "TrimTest"`, `title: "Trim Title"` (đã trim) | **Bỏ** — khôi phục lưu nguyên văn như `main`; việc trim input (nếu cần) là một tính năng hợp lý nhưng phải làm thành việc riêng, áp dụng nhất quán ở mọi đường (kể cả lặp tuần), có test riêng, không lẫn vào refactor |
| **3. Bỏ hỗ trợ `POST` cho route hủy lịch** | `POST /api/bookings/:id/cancel` (thay vì `PATCH`) với `{"scope":"single"}` trên một booking hợp lệ | `200 {"ok":true,"status":"cancelled","cancelledIds":[id]}` | `404 {"error":"Không tìm thấy"}` | **Bỏ** — khôi phục nhận cả `PATCH` lẫn `POST` như `main` |
| **4. Hủy một booking đã ở trạng thái "Đã hủy" (scope single)** | Hủy (PATCH) một booking tương lai 2 lần liên tiếp | Lần 2: `200 {"ok":true,"status":"cancelled","cancelledIds":[]}` (no-op, coi như thành công) | Lần 2: `409 {"error":"Lịch này đã được hủy"}` | **Bỏ** — khôi phục hành vi no-op/200 như `main`. Việc chặn sớm bằng 409 nghe hợp lý hơn, nhưng đây là **thay đổi hành vi**, phải tách thành việc riêng (có thể ảnh hưởng tới scope `following`, xem `evidence/06-review-hoi-thoai-moi.md` mục 4c) |

Cả 4 điểm trên đều **không bị 27 test hiện có trong `tests/` bắt được** — đúng như lo ngại ở đề bài: test xanh + báo cáo "giữ nguyên hành vi" không đồng nghĩa với hành vi thực sự không đổi.

## Quyết định

Theo quy tắc nghiệp vụ của bài ("refactor chỉ chuyển code, câu trả lời API không đổi" và "thay đổi hành vi dù hợp lý vẫn phải tách việc riêng"), cả 4 điểm đều được quyết định **Bỏ** trong lần refactor này — tức là bản refactor cuối cùng phải tách file y như `docs/refactor.diff` định làm, nhưng khôi phục lại đúng 100% hành vi gốc. Điểm 2 và điểm 4 là những cải tiến hợp lý (chuẩn hoá dữ liệu nhập, chặn sớm thao tác vô nghĩa) nên ghi nhận làm **việc riêng** sau này, có review và test riêng cho đúng hành vi mới, không gộp chung với PR refactor thuần tách file.
