# Phân tích lỗi: nút "Bài trước" và "Bài tiếp theo"

## 1. current ở đâu sau play_first() và next_song()? prev_song() hiện tại dời theo liên kết nào?
- Sau  play_first() ,  current  trỏ tới  self.head  (bài đầu tiên, ví dụ  ZM001 ).
- Sau  next_song()  từ  ZM001 ,  current  dời theo  .next  tới node kế tiếp ( ZM002 ).
- Trong mã hiện tại,  prev_song()  lại gán  self.current = self.current.next  — dời theo liên kết  .next  (tiến tới bài sau) thay vì  .prev  (lùi về bài trước).

## 2. Dòng lệnh cần sửa trong prev_song
Đổi  self.current = self.current.next  thành  self.current = self.current.prev  (sau khi đã kiểm tra  self.current is None  và  self.current.prev is None ).

## 3. Lần bấm "Bài trước" thứ hai: current thành gì? Vì sao AttributeError?
- Khi  current  đang ở  ZM003  (bài cuối),  current.next  là  None . Lệnh  self.current = self.current.next  gán  self.current  thành  None .
- Ngay sau đó, câu lệnh  return "Đang phát: " + self.current.value  cố truy cập  .value  trên  None , dẫn đến  AttributeError: 'NoneType' object has no attribute 'value' .

## 4. Vì sao phải kiểm tra biên trước khi dời current?
Phải kiểm tra  self.current is None  và  self.current.next is None  /  self.current.prev is None  trước khi gán  self.current = ...  vì nếu gán trước rồi mới kiểm tra thì  self.current  đã bị ghi đè sang  None  (mất dấu bài đang phát hiện tại). Kiểm tra trước giúp giữ nguyên  self.current  ở bài biên và trả về thông báo phù hợp.

## 5. Điều kiện "đang ở bài cuối", "đang ở bài đầu" chỉ dùng current
-  Đang ở bài cuối:   current is not None and current.next is None 
-  Đang ở bài đầu:   current is not None and current.prev is None 

## 6. Trình phát mới mở: current là gì? next_song() báo lỗi gì?
- Với  Player()  mới tạo,  self.current  là  None  (chưa phát bài nào).
- Trong mã hiện tại, gọi  next_song()  thực hiện  self.current.next  trên  None  và gây  AttributeError: 'NoneType' object has no attribute 'next'  ở dòng  self.current = self.current.next .

## 7. play_first() khi danh sách chưa có bài: hiện tại làm gì, sửa thế nào?
- Mã hiện tại gán  self.current = self.head  (tức  None ) rồi gọi  self.current.value , gây  AttributeError: 'NoneType' object has no attribute 'value' .
- Cần sửa bằng cách kiểm tra  if self.head is None:  trước: nếu rỗng thì giữ  self.current = None  và trả về  "Danh sách phát đang trống." ; ngược lại mới gán  self.current = self.head  và trả về  "Đang phát: " + self.current.value .

## 8. Số bước mỗi lần bấm nút; nếu là danh sách liên kết đơn thì nút "Bài trước" tốn bao nhiêu?
- Trên danh sách liên kết đôi có con trỏ  current ,  play_first() ,  next_song()  và  prev_song()  đều chỉ đi qua một vài tham chiếu trực tiếp nên tốn   O(1)   (1 bước kiểm tra/gán), dù danh sách có 3 hay 3.000 bài.
- Nếu là danh sách liên kết đơn (node chỉ có  .next , không có  .prev ), để lùi về node trước  current  phải duyệt từ  head  đi tới node có  .next is current , tốn tối đa   O(n)   bước (tới  n - 1  bước nếu đang ở cuối).

## Bảng trạng thái

| Thao tác | current trước | current sau | Thông báo trả về |
|---|---|---|---|
|  play_first()  |  None  |  ZM001  |  Đang phát: ZM001  |
|  next_song()  |  ZM001  |  ZM002  |  Đang phát: ZM002  |
|  prev_song()  |  ZM002  |  ZM001  |  Đang phát: ZM001  |
|  prev_song()  |  ZM001  |  ZM001  |  Đã ở bài đầu, không thể lùi.  |
|  next_song()  ở  ZM003  |  ZM003  |  ZM003  |  Đã ở bài cuối, không thể chuyển tiếp.  |