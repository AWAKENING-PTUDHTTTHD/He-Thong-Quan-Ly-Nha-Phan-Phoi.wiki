## USE CASE NGHIỆP VỤ
![UCNV](https://github.com/AWAKENING-PTUDHTTTHD/He-Thong-Quan-Ly-Nha-Phan-Phoi/blob/master/Phan-Tich/Hinh-Anh/Phan-Tich-Nghiep-Vu/UCNV.jpg?raw=true)
## MÔ TẢ
### NGHIỆP VỤ QUẢN LÝ THỐNG KÊ
1. Tên Use Case: Quản lý thống kê
2. Mã số: UCNV-TK-1
3. Tham chiếu [1]: Quản lý thống kê
4. Mô tả: UC bắt đầu khi Ban quản lý / Giám đốc có nhu cầu xem thống kê số liệu.

   4.1 Dòng cơ bản:
   * Ban quản lý / Giám đốc gửi yêu cầu thống kê số liệu đến bộ phận Kế toán.
   * Bộ phận Kế toán tiếp nhận yêu cầu thống kê.
   * Nhân viên Kế toán thực hiện thống kê số liệu theo các mục trong yêu cầu nhận được: Đếm số lượng hàng hóa và Tính tổng giá trị hóa đơn.
   * Lưu kết quả thống kê.
   * Thông báo kết quả đến Ban quản lý / Giám đốc.

   4.2 Dòng thay thế:
   * Trường hợp ở bước 3, nếu một trong những mục thuộc yêu cầu nhân được không nằm trong các trường hợp sau, thì không thực hiện thống kê mà thông báo vấn đề đến Ban quản lý / Giám đốc:
       * ngày – ngày’
       * tuần – tuần’
       * tháng – tháng’
       * tháng/năm – tháng/năm’
       * quý – quý’
       * quý/năm – quý/năm’
       * năm – năm’
       * tháng
       * quý
### HIỆN THỰC HÓA USE CASE NGHIỆP VỤ
1. Use case: Quản lý thống kê
2. Mã số: [HTHUCNV-TK-1]
3. Tham chiếu: [UCNV-TK-1]
4. Mô tả: ![quan-li-thong-ke](https://github.com/AWAKENING-PTUDHTTTHD/He-Thong-Quan-Ly-Nha-Phan-Phoi/blob/master/Phan-Tich/Hinh-Anh/Phan-Tich-Nghiep-Vu/quan-ly-thong-ke.jpg?raw=true)
### ĐẶC TẢ YÊU CẦU
1. Mã số: R1
2. Tham chiếu: [UCNV-TK-1], [HTHUCNV-TK-1]
3. Mô tả:
Quản lí thống kê các số liệu kinh doanh theo đợt . Kế toán sẽ thống kê số liệu theo các mục yêu cầu của ban quản lí như : số lượng hàng tồn, số lượng hàng phân phối, lợi nhuận ... sau đó so sánh số liệu giữa các đợt và những số liệu tổng hợp theo quý , năm .