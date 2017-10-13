## USE CASE HỆ THỐNG
![UCCN](https://github.com/AWAKENING-PTUDHTTTHD/He-Thong-Quan-Ly-Nha-Phan-Phoi/blob/master/Phan-Tich/Hinh-Anh/Phan-Tich-He-Thong/UCCN.jpg?raw=true)
## PHÂN TÍCH CHỨC NĂNG
![quan-ly-npp](https://github.com/AWAKENING-PTUDHTTTHD/He-Thong-Quan-Ly-Nha-Phan-Phoi/blob/master/Phan-Tich/Hinh-Anh/Phan-Tich-He-Thong/Phan-Tich-Chuc-Nang/UC_QuanLy-NPP.jpg?raw=true)
### Mô tả
**Quản lý thông tin hợp đồng**

1. Tên Use Case: Quản lý thông tin hợp đồng
2. Mã số: UCCN-MNPP-1
3. Tham chiếu: [UCNV-MNPP-1] [HTHUCNV-MNPP-1]
4. Mô tả: UC bắt đầu khi nhân viên muốn xem, thêm, sửa, ẩn thông tin hợp đồng và đã đăng nhập vào hệ thống bằng tài khoản và mật khẩu.

   4.1 Dòng cơ bản
   * Tìm kiếm hợp đồng.
   *
      * Xem thông tin hợp đồng.
      * Nhập những thông tin của hợp đồng mới.
      * Xóa hợp đồng đã tìm kiếm.
      * Nhập những thông tin cần sữa.
   * 
      * Kết thúc khi đã xem xong.
      * Lưu những thông tin đã nhập, thêm, kết thúc.
      * Kết thúc xóa hợp đồng.
      * Lưu những thay đổi, kết thúc.

   4.2 Dòng thay thế

      * Trường hợp ở 2.2 không cần thực hiện bước 1.
      * Trường hợp ở 1, nếu tìm kiếm không thấy thì lặp lại đến khi nào có kết quả thì đến bước tiếp theo.

**Quản lý thông tin về nhà phân phối**

1. Tên Use Case: Quản lý thông tin về nhà phân phối
2. Mã số: UCCN-MNPP-2
3. Tham chiếu: [UCNV-MNPP-1] [HTHUCNV-MNPP-1]
4. Mô tả: UC bắt đầu khi nhân viên muốn xem, thêm, sửa, ẩn thông tin nhà phân phối và đã đăng nhập vào hệ thống bằng tài khoản và mật khẩu.

   4.1 Dòng cơ bản
   * Tìm kiếm nhà phân phối.
   *
       * Xem thông tin NPP.
       * Nhập những thông tin của NPP mới.
       * Xóa NPP đã tìm kiếm.
       * Nhập những thông tin cần sữa.
   *
       * Kết thúc khi đã xem xong.
       * Lưu những thông tin đã nhập, thêm, kết thúc.
       * Kết thúc xóa NPP.
       * Lưu những thay đổi, kết thúc.

   4.2 Dòng thay thế
   * Trường hợp ở 2.2 không cần thực hiện bước 1.
   * Trường hợp ở 1, nếu tìm kiếm không thấy thì lặp lại đến khi nào có kết quả thì đến bước tiếp theo.

**Xem thông tin hợp đồng**

1. Tên Use Case: Xem thông tin hợp đồng
2. Mã số: UCCN-MNPP-3
3. Tham chiếu: [UCNV-MNPP-1] [HTHUCNV-MNPP-1]
4. Mô tả: UC bắt đầu khi NPP muốn xem thông tin hợp đồng và đã đăng nhập vào hệ thống bằng tài khoản và mật khẩu.

   4.1 Dòng cơ bản
   * Tìm kiếm hợp đồng.
   * Xem thông tin hợp đồng
   * Kết thúc.

   4.2 Dòng thay thế
   * Trường hợp ở 1, nếu tìm kiếm không thấy thì lặp lại đến khi nào có kết quả thì đến bước tiếp theo.
## PHÂN TÍCH DỮ LIỆU
![class-quan-li-npp](https://github.com/AWAKENING-PTUDHTTTHD/He-Thong-Quan-Ly-Nha-Phan-Phoi/blob/master/Phan-Tich/Hinh-Anh/Phan-Tich-He-Thong/Phan-Tich-Du-Lieu/class_quanlynpp.jpg?raw=true)
### Mô tả chi tiết các lớp
*** NhanVien**
1. Tên class: NhanVien
2. Mã số: CLS_NV
3. Tham chiếu: 
4. Mô tả: Lưu trữ thông tin nhân viên
5. Thuộc tính:
   * MaNV: Mã duy nhất của mỗi nhân viên, không thể thay đổi được.
   * TenNV: Tên loại hàng, có thể thay đổi được
   * LoaiNV: Ở đây bao gồm các loại NV: NV kinh doanh, NV kế toán, NV kho.
   * DiaChi: Địa chỉ của nhà phân phối, có thể thay đổi.
   * TenDangNhap: Là tên công ty cấp cho mỗi NV, không được thay đổi.
   * MatKhau: Mật khẩu có thể được thay đổi.
6. Phương thức: 
   * KiemTraTenDangNhap(): Kiểm tra xem tên đăng nhập có đúng không. Đúng sẽ xuất ra giá trị 1, sai sẽ là 0. 
   * KiemTraMatKhau(): Kiểm tra xem mật khẩu có đúng không. Đúng sẽ xuất ra giá trị 1, sai sẽ là 0.
   * QuanLyNhaPhanPhoi(): Quản lý thông tin cần thiết về NPP
   * QuanLyHopDong(): Quản lý thông tin hợp đồng với NPP
   * QuanLyHangHoa(): Quản lý thông tin hàng hóa
   * QuanLyLoaiHangHoa(): Quản lý thông tin loại hàng hóa
   * QuanLyVungMien(): Quản lý thông tin vùng miền
   * QuanLyBCPB(): Quản lý thông tin báo cáo phân bổ
   * QuanLyBCKD(): Quản lý thông tin báo cáo kinh doanh
   * QuanLyLichPhanBo(): Quản lý thông tin về lịch phân bổ
   * QuanLyHoaDon(): Quản lý thông tin hóa đơn
   * QuanLyChiTietHoaDon(): Quản lý thông tin chi tiết hóa đơn
   * QuanLyDonDatHang(): Quản lý đơn đặt hàng
   * QuanLyThanhToan(): Quản lý thông tin về nội dung thanh toán
   * QuanLyLoaiThongKe(): Quản lý thông tin về loại thống kê
   * QuanLyChiTietThongKe(): Quản lý thông tin chi tiết từng thống kê
   * QuanLyDanhMucThongKe(): Quản lý danh mục thống kê
   * QuanLyLichSuThongKe(): Quản lý lịch sử thống kê
   * QuanLyYeuCauThongKe(): Quản lý thông tin yêu cầu thống kê
   * QuanLyChiTietYeuCau(): Quản lý thông tin chi tiết về yêu cầu thống kê
7. Quan hệ:
   * LoaiNhanVien: Có liên quan đến bảng LoaiNhanVien, một nhân viên thì thuộc một loại, nhưng một loại có thể có nhiều NV.

*** LoaiNhanVien**
1. Tên class: LoaiNhanVien
2. Mã số: CLS_LNV
3. Tham chiếu: 
4. Mô tả: Lưu trữ thông tin loại nhân viên
5. Thuộc tính:
   * MaLoai: Mã duy nhất của mỗi loại nhân viên, không thể thay đổi được. Có thể thêm nếu công ty có nhu cầu phát triển thêm loại NV.
   * TenLoai: Tên loại NV, có thể chỉnh sửa được, thêm tên loại mới nếu công ty có nhu cầu phát triển thêm loại NV.
6. Phương thức: Không có
7. Quan hệ: Không có

*** NhaPhanPhoi**
1. Tên class: NhaPhanPhoi
2. Mã số: CLS_NPP
3. Tham chiếu: [UCCN-MNPP-2]
4. Mô tả: Lưu trữ thông tin nhà phân phối
5. Thuộc tính:
   * MaNPP: Mã duy nhất của mỗi loại hàng, không thể thay đổi được.
   * TenNPP: Tên loại hàng, có thể thay đổi được
   * NgayHopTac: Thời gian ngày/tháng/năm mà loại hàng đó được nhập vào công ty, tính theo ngày giờ hệ thống.
   * DiaChi: Địa chỉ của nhà phân phối, có thể thay đổi.
   * Email: Email của NPP, có thể thay đổi
   * SDT: Số điện thoại, có thể thay đổi.
   * VungMien: Được chọn từ bảng VungMien, hiển thị theo tên mà chọn theo MaVung. NPP thì thuộc vùng miền nào.
   * MoTa: Một vài thông tin ngắn về nhà phân phối đó. Ví dụ: Giới thiệu về lịch sử phát triễn của nhà phân phối. 
   * TinhTrang: Nhà phấn phối có còn hợp tác với công ty hay không. Được thể hiện bằng “Hợp Tác” hoặc “Hủy Hợp Tác” 
6. Phương thức:
   * KiemTraEmailHopLe(): Kiểm tra xem email nhập vào đã đúng định dạng chưa. Đúng sẽ xuất ra giá trị 1, sai sẽ là 0.
   * KiemTraSDTHopLe(): Kiểm tra xem SĐT nhập vào đã đúng định dạng chưa. Đúng sẽ xuất ra giá trị 1, sai sẽ là 0.
   * XemHopDong(): Hợp đồng sẽ được hiển thị lên màn hình, NPP có thể xem được. 
7. Quan hệ: 
   * VungMien: Có liên quan đến bảng VungMien, một nhà phân phối thì chỉ thuộc một vùng miền, nhưng vùng miền thì có thể có nhiều NPP.

*** HopDong**
1. Tên class: HopDong
2. Mã số: CLS_HD
3. Tham chiếu: [UCCN-MNPP-1]
4. Mô tả: Lưu trữ thông tin hợp đồng
5. Thuộc tính:
   * MaHD: Mã duy nhất của mỗi HĐ, không thể thay đổi được.
   * NgayKi: Ngày bắt đầu chính thức kí hợp đồng hợp tác, tính theo ngày giờ hệ thống.
6. Phương thức: Không có
7. Quan hệ: Không có


