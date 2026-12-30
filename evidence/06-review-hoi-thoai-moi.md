# Review ở "hội thoại mới" — agent con độc lập so sánh main vs refactor

Agent con (general-purpose) được giao việc KHÔNG biết trước 4 điểm mà tôi đã tự soát. Chỉ được cấp: đường dẫn repo, tên 2 nhánh (`main`, `refactor`), và yêu cầu tự tìm mọi khác biệt hành vi.

## Nguyên văn kết quả trả về

Tôi đã so sánh chi tiết `git diff main refactor -- server/`, đọc từng dòng logic trong `server/bookings.js` (nhánh refactor) đối chiếu với các đoạn tương ứng trong `server/index.js` (nhánh main). Xác nhận không có file nào khác bị đổi.

Tìm được **4 khác biệt hành vi thực sự** (không tính việc tách file):

1. **Sai ORDER BY khi lọc theo `owner` trong GET `/api/bookings`** — nhánh refactor khi có `owner` chỉ `ORDER BY b.date ASC, b.id ASC`, mất tiêu chí `start_time`. Lộ ra khi 1 owner có ≥2 booking cùng ngày, khác giờ bắt đầu, booking tạo sau lại có giờ sớm hơn.

2. **Owner/title bị `trim()` trước khi lưu DB khi tạo booking đơn (không lặp tuần)** — nhánh refactor gọi `owner.trim(), title.trim()` ở đường non-repeat, nhánh lặp tuần vẫn không trim (không nhất quán nội bộ). Main không trim ở cả hai đường. Lộ ra khi gửi owner/title có khoảng trắng đầu/cuối.

3. **PATCH-only vs PATCH/POST cho route cancel** — main chấp nhận cả `PATCH` lẫn `POST` cho `/api/bookings/:id/cancel`; refactor chỉ còn `PATCH`. Gửi `POST` tới route này ở refactor rơi xuống 404 thay vì xử lý hủy.

4. **Thêm kiểm tra "đã hủy rồi" (409) ngay đầu route cancel** — đoạn này không tồn tại ở main. Hệ quả: hủy 1 booking tương lai đã bị hủy từ trước (scope single) → main trả 200 no-op (`cancelledIds: []`), refactor trả 409 `{error:'Lịch này đã được hủy'}`. Agent còn chỉ ra thêm 2 hệ quả phụ: (b) thông điệp lỗi khác nhau khi booking đã hủy và đã quá giờ; (c) với `scope:'following'`, nếu chính booking được chỉ định đã bị hủy trước nhưng các booking khác cùng `series_id` vẫn còn hợp lệ để hủy, main vẫn tiến hành hủy chuỗi còn lại (200), còn refactor chặn ngay từ đầu (409), không hủy được gì trong chuỗi.

Agent kết luận: tất cả 4 điểm trên không bị 27 test hiện có bắt vì bộ test không có các tình huống trên.

## Đối chiếu

Kết quả của agent **trùng khớp 100%** với 4 điểm tôi đã tự soát trước đó bằng cách đọc diff thủ công — đồng thời agent phân tích sâu hơn các hệ quả phụ của điểm số 4 (thông điệp lỗi khác nhau khi đã quá giờ, ảnh hưởng tới scope "following"). Cả 4 điểm đều đã được chứng minh bằng request/response thật (xem `04-curl-truoc-main.txt` và `05-curl-sau-refactor.txt`).
