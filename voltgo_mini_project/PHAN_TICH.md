# PHÂN TÍCH VÀ THIẾT KẾ – MINI PROJECT VOLTGO STATION

- **Họ tên:** Nguyễn Tiến Hùng
- **Lớp:** CNTT3
- **Link repository:** [Dán link GitHub public của bạn]
- **Máy đo (CPU, hệ điều hành) và phiên bản Python:** Intel Core i5-1240P, Windows 11, Python 3.12

## 1. Lựa chọn cấu trúc dữ liệu

| Chức năng | Cấu trúc đã chọn | Thao tác chính và Big-O | Lý do chọn | Phương án đã loại và vì sao |
|---|---|---|---|---|
| Hàng xe chờ (FR-01, FR-05) | Danh sách liên kết đơn tự cài (`LinkedQueue` có `head`, `tail`, `_size`) | `enqueue`: O(1); `dequeue`: O(1); `size`: O(1) | Đảm bảo nguyên tắc FIFO và thao tác thêm cuối, lấy đầu đều đạt O(1) mà không phải dịch phần tử. | `list` dùng `pop(0)` vì mỗi lần lấy đầu phải dịch toàn bộ phần tử còn lại mất O(n), tổng chi phí gọi hết n xe là O(n²). |
| Gọi xe luân phiên ưu tiên/thường (FR-06) | Hai `LinkedQueue` (hàng ưu tiên và hàng thường) kết hợp biến đếm số lượt ưu tiên liên tiếp | `goi_xe`: O(1) | Dễ quản lý 2 mức ưu tiên (pin < 20% và ≥ 20%) nhưng vẫn tránh bỏ đói xe thường bằng quy tắc tối đa 3 xe ưu tiên liên tiếp. | Một hàng đợi chung rồi duyệt tìm xe pin yếu vì `dequeue` sẽ mất O(n) và khó kiểm soát tỷ lệ luân phiên 3:1. |
| Xe rời hàng chờ (FR-07) | Duyệt tuyến tính trực tiếp trên `LinkedQueue` bằng phương thức `roi_hang(value)` | `roi_hang`: O(n) | Cho phép xoá node đầu tiên khớp biển số ở mọi vị trí (đầu, giữa, cuối, duy nhất) và cập nhật đúng `head`, `tail`, `_size` mà không cần thêm bộ nhớ phụ. | `dict` / `set` vì vi phạm ràng buộc C-03 (không dùng `dict`, `set` để tra cứu nhanh). |
| Lịch sạc có Hoàn tác, Làm lại (FR-03) | `list` (`ds_lich`) kết hợp 2 ngăn xếp `LinkedStack` (`_lich_su`, `_lam_lai`) | `push`, `pop`, `peek`, `clear`: O(1); `huy_lich`, kiểm tra trùng: O(n) | Ngăn xếp (LIFO) phù hợp tự nhiên với cơ chế Undo/Redo theo thứ tự thao tác gần nhất trước; lưu `("huy", bien_so, vi_tri)` giúp khôi phục đúng vị trí cũ. | Dùng một danh sách duy nhất tự quản lý con trỏ chỉ mục vì phức tạp hơn khi phải xoá các thao tác chờ làm lại sau khi có thao tác mới. |
| Danh sách 5 xe vừa gọi (FR-06) | `collections.deque(maxlen=5)` (`gan_day`) | Thêm xe mới vào cuối: O(1) | Tự động giữ tối đa 5 xe gần nhất theo đúng thứ tự (cũ trước, mới sau) và tự loại bỏ phần tử cũ nhất khi đầy. | `list` dùng `pop(0)` khi vượt quá 5 phần tử hoặc phải cắt mảng thủ công. |
| Tính tiền theo bậc (FR-08) | Hàm đệ quy trên bảng giá dạng `list` các tuple `[(so_kwh, don_gia), ..., (None, don_gia)]` | `tien_sac`: O(k) với k là số bậc giá | Đáp ứng đúng yêu cầu FR-08 (dùng đệ quy, không dùng vòng lặp/`sum`/`map`/`reduce`) và tự động tương thích với mọi bảng giá nhiều bậc. | Dùng vòng lặp `for` hoặc `while` vì vi phạm ràng buộc của FR-08. |

## 2. Độ phức tạp các phương thức

| Phương thức | Big-O (xấu nhất) | Lý do (một câu) |
|---|---|---|
| LinkedQueue.enqueue | O(1) | Chỉ tạo một `Node` mới và cập nhật trực tiếp con trỏ `tail` (hoặc `head` nếu hàng rỗng). |
| LinkedQueue.dequeue | O(1) | Chỉ lấy giá trị ở `head` rồi dịch `head` sang `head.next` mà không cần duyệt hay dời phần tử. |
| LinkedQueue.roi_hang | O(n) | Trường hợp xấu nhất phải duyệt qua toàn bộ n node để tìm biển số ở cuối hàng hoặc không tồn tại. |
| LichSac.huy_lich | O(n) | Phải tìm và xoá biển số trong `ds_lich`, sau đó dồn các phần tử phía sau lên. |
| LichSac.hoan_tac (thao tác huỷ) | O(n) | Lấy thao tác từ `_lich_su` là O(1), nhưng phải chèn lại `bien_so` vào đúng `vi_tri` trong `ds_lich` nên mất O(n) để dịch phần tử. |
| TramSac.xe_den | O(n) | Dù thao tác thêm vào hàng đợi là O(1), hàm phải kiểm tra trùng biển số trong cả hai hàng chờ mất O(n). |
| TramSac.goi_xe | O(1) | Chỉ kiểm tra biến đếm, gọi `dequeue()` từ một trong hai hàng đợi và thêm vào `deque` có `maxlen=5`. |


## 3. Số đo hiệu năng (chức năng 10 trên máy của bạn)

```text
n = 20000, 40000, 80000

```

Nhận xét: khi n gấp đôi, thời gian mỗi cột tăng khoảng mấy lần? Vì sao? Kết luận nên dùng cách nào cho VoltGo.

khi n gấp đôi, thời gian của cột list.pop(0) tăng khoảng 4 lần, còn LinkedQueue và deque chỉ tăng khoảng 2 lần
VÌ :ì mỗi lần gọi list.pop(0) phải dịch toàn bộ các phần tử còn lại lên trên (O(n)), nên lấy hết n phần tử có độ phức tạp O(n²); trong khi LinkedQueue.dequeue() và deque.popleft() đều là O(1) nên tổng thời gian chỉ là O(n)
## 4. Phân tích mã do AI sinh (ai_thong_ke.py)

| Hàm | Đúng/Sai với yêu cầu | Big-O | Giải thích |
|---|---|---|---|
| ai_tong_kwh |Đúng |O(n) |Duyệt qua từng phiên sạc một lần để cộng dồn phien["kwh"]. Đạt yêu cầu (dữ liệu thử: [{"kwh": 10}, {"kwh": 25}] -> 35; list rỗng [] -> 0) |
| ai_bo_phien_xong |Sai |O(n^2) |Vi phạm 2 yêu cầu: (1) dùng ds_phien.remove(phien) làm thay đổi trực tiếp danh sách gốc; (2) vừa lặp vừa xoá phần tử gây bỏ sót phần tử khi có 2 phiên "xong" đứng liền nhau Ngoài ra remove() mất O(n) trong vòng lặp nên tổng độ phức tạp là O(n²).|
| ai_dem_luot |Đúng |O(n^2) |Trả đúng danh sách (bien_so, so_luot) theo thứ tự xuất hiện đầu tiên. Tuy nhiên, mỗi lần lặp đều tạo list mới [cap[0] for cap in ket_qua] và gọi ds_bien_so.count(bs) (đều mất O(n)), khiến độ phức tạp lên đến O(n²) |
