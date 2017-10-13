## USE CASE NGHIỆP VỤ
![UCNV](https://github.com/AWAKENING-PTUDHTTTHD/He-Thong-Quan-Ly-Nha-Phan-Phoi/blob/master/Phan-Tich/Hinh-Anh/Phan-Tich-Nghiep-Vu/UCNV.jpg?raw=true)
## MÔ TẢ
### NGHIỆP VỤ PHÂN BỔ HÀNG HÓA
1. Tên Use Case: Phân bổ hàng hóa
2. Mã số: UCNV-PBHH-1
3. Tham chiếu [1]: Phân bổ hàng hóa
4. Mô tả: UC bắt đầu khi Nhà phân phối có nhu cầu lấy hàng từ công ty

   4.1 Dòng cơ bản:
   * Nhà phân phối thông báo qua điện thoại thông tin hàng hóa, tồn đọng, yêu cầu phân bổ, số lượng hàng hóa đề nghị, thông tin hóa đơn, giấy tờ xuất nhập kho, thông tin kho hàng.
   * Nhân viên công ty tiếp nhận thông tin từ nhà phân phối. 
   * Kiểm tra thông tin hóa đơn, giấy tờ xuất nhập kho.
   * Xem xét thông tin số lượng đề nghị, loại hàng hóa.
   * Nhân viên công ty lên lịch phân bổ.
   * Nhân viên  tiến hành vận chuyển hàng hóa đến nhà phân phối.
   * Nhân viên công ty ghi nhận thông tin để thống kê báo cáo. 

   4.2 Dòng thay thế:
   * Trường hợp ở bước 3, nếu nhân viên kiểm tra thấy thông tin đúng yêu cầu, sẽ tiến hành xem xét thông tin hàng hóa, tồn động, số lượng hàng hóa đề nghị. Nếu không đúng yêu cầu, sẽ báo lại với nhà phân phối.Nhà phân phối xác nhận, và kết thúc.
   * Trường hợp ở bước 4, nếu nhân viên xem xét thấy hàng hóa không đủ số lượng, sẽ báo lại với nhà phân phối, nếu đủ sẽ tiến hành lên lịch phân bổ và vận chuyển. Nhà phân phối xác nhận, và kết thúc.
### HIỆN THỰC HÓA USE CASE NGHIỆP VỤ
1. Use case: Phân bổ hàng hóa
2. Mã số: [HTHUCNV-PBHH-1]
3. Tham chiếu: [UCNV-PBHH-1]
4. Mô tả: ![phan-bo-hang-hoa](https://github.com/AWAKENING-PTUDHTTTHD/He-Thong-Quan-Ly-Nha-Phan-Phoi/blob/master/Phan-Tich/Hinh-Anh/Phan-Tich-Nghiep-Vu/phan-bo-hang-hoa.jpg?raw=true)
### ĐẶC TẢ YÊU CẦU
1. Mã số: R2
2. Tham chiếu: [UCNV-BC-1], [HTHUCNV-BC-1], [UCNV-BC-2], [HTHUCNV-BC-2]
3. Mô tả:
Quản lí quá trình phân bổ hàng hóa cho các nhà phân phối . Nhà phân phối khi có nhu cầu sẽ liên hệ với công ty và cung cấp thông tin hàng hóa cần cung cấp bao gồm: số lượng , hóa đơn, giấy tờ xuất nhập kho hàng. Nhân viên công ty sau khi kiểm tra thông tin nhà phân phối cung cấp nếu không có vấn đề sẽ lên lịch vận chuyển hàng hóa đến nhà phân phối . 
