Bánh quy tặng bạn
made by Nbaor

Một trang web nhỏ để tự phết kem, trang trí bánh quy rồi gửi tặng bằng một đường link.

Người làm bánh: chọn bột và khuôn cắt (6 loại bột, 8 hình), kéo dao để phết kem (5 loại kem, 12 màu), vẽ nét bằng túi bắt kem, rắc cốm, thả topping, chọn hộp thiếc và đồ uống, viết thiệp. Mỗi hộp có từ 1 đến 4 chiếc. Có 7 mẫu dựng sẵn.
Người nhận: mở nắp hộp, cắn từng miếng, uống từng ngụm, mở thiệp ra đọc, và xem công thức của đúng những chiếc bánh trong hộp.
Toàn bộ trang nằm trong một file index.html, không cần máy chủ hay cơ sở dữ liệu.



Link tặng bánh hoạt động thế nào
Khi bấm Đóng hộp, tạo link, cả hộp bánh (từng nét kem, cốm, topping, tên người nhận, lời chúc) được mã hoá vào phần đuôi của đường link, dạng #quy-…. Bấm Chép link rồi gửi link đó cho người nhận.

Không có dữ liệu nào được lưu trên máy chủ: ai có link là xem được hộp bánh trong link đó.
Lời chúc nằm ngay trong link, nên đừng viết thông tin riêng tư vào thiệp.
Càng nhiều nét kem thì link càng dài. Link bị cắt mất đoạn cuối sẽ không mở được hộp bánh.
Bản nháp đang làm được lưu trong trình duyệt của chính người làm (localStorage).
Sửa nội dung
Dữ liệu nằm trong thẻ <script> của index.html, phần DỮ LIỆU:

Mảng	Nội dung	Tối đa
DO	Loại bột và công thức	8
SH	Khuôn cắt	16
IC	Loại kem và công thức	8
CO	Màu kem	16
GN	Cốm rắc	8
TP	Topping đặt từng cái	16
BX	Hộp thiếc	4
DR	Đồ uống	8
PRE	Các mẫu dựng sẵn (nằm phía dưới, tìm const PRE)	không giới hạn
Link tặng bánh ghi số thứ tự của từng món trong mảng. Vì vậy hãy thêm món mới vào cuối mảng, đừng đổi thứ tự hay xoá món đã có, nếu không các link đã gửi sẽ hiện sai bánh.

