## USE CASE HỆ THỐNG
![UCCN](https://github.com/AWAKENING-PTUDHTTTHD/He-Thong-Quan-Ly-Nha-Phan-Phoi/blob/master/Phan-Tich/Hinh-Anh/Phan-Tich-He-Thong/UCCN.jpg?raw=true)
## PHÂN TÍCH CHỨC NĂNG
![quan-ly-bao-cao](https://github.com/AWAKENING-PTUDHTTTHD/He-Thong-Quan-Ly-Nha-Phan-Phoi/blob/master/Phan-Tich/Hinh-Anh/Phan-Tich-He-Thong/Phan-Tich-Chuc-Nang/UC-QuanLy-BaoCao-KDoanh-PBo.jpg?raw=true)
### Mô tả
**Nhập và lưu báo cáo kinh doanh**

1. Tên Use Case: Nhập và lưu báo cáo kinh doanh
2. Mã số: UCCN-BC-1-1
3. Tham chiếu: [UCNV-BC-1] [HTHUCNV-BC-1]
4. Mô tả: UC bắt đầu khi Nhân viên có nhu cầu nhập báo cáo

   4.1 Dòng cơ bản
   * Nhân viên chọn chức năng nhập báo cáo.
   * Nhập các thông tin bao gồm: số lượng hàng hóa của mỗi nhà phân phối, doanh thu của mỗi nhà phân phối, loại hàng hóa, chọn theo vùng miền của nhà phần phối.
   * Lưu báo cáo trong danh sách dữ liệu báo cáo kinh doanh.

   4.2 Dòng thay thế
   * Trường hợp ở 3, nếu thông tin nhập vào không đúng hoặc thiếu sót (nếu các thông tin là bắt buộc không được để trống), sẽ có thông báo “Bạn đã nhập sai/thiếu, mời nhập lại” hiển thị trên màn hình.

**Sửa và lưu báo cáo kinh doanh**

1. Tên Use Case: Sửa và lưu báo cáo kinh doanh
2. Mã số: UCCN-BC-1-2
3. Tham chiếu: [UCNV-BC-1] [HTHUCNV-BC-1]
4. Mô tả: UC bắt đầu khi Nhân viên có nhu cầu sửa báo cáo

   4.1 Dòng cơ bản
   * Nhân viên chọn chức năng sửa báo cáo.
   * Nhân viên nhập lại một hoặc các thông tin sau: số lượng hàng hóa của mỗi nhà phân phối, doanh thu của mỗi nhà phân phối, loại hàng hóa, chọn theo vùng miền của nhà phần phối.
   * Lưu báo cáo trong danh sách dữ liệu báo cáo kinh doanh.

   4.2 Dòng thay thế
   * Trường hợp ở 3, nếu thông tin nhập vào không đúng hoặc thiếu sót (nếu các thông tin là bắt buộc không được để trống), sẽ có thông báo “Bạn đã nhập sai/thiếu, mời nhập lại” hiển thị trên màn hình.

**Gửi báo cáo kinh doanh**

1. Tên Use Case: Gửi báo cáo kinh doanh
2. Mã số: UCCN-BC-1-3
3. Tham chiếu: [UCNV-BC-1] [HTHUCNV-BC-1]
4. Mô tả: UC bắt đầu khi Ban quản lý / giám đốc có nhu cầu muốn xem báo cáo.

   4.1 Dòng cơ bản
   * Nhân viên chọn chức năng gửi báo cáo.
   * Báo cáo được gửi qua ban quản lý / giám đốc.

   4.2 Dòng thay thế
   * Trường hợp ở 2, nếu báo cáo gửi không thành công, sẽ có thông báo “Quá trình gửi thất bại” hiển thị trên màn hình.

**In báo cáo kinh doanh**

1. Tên Use Case: In báo cáo kinh doanh
2. Mã số: UCCN-BC-1-4
3. Tham chiếu: [UCNV-BC-1] [HTHUCNV-BC-1]
4. Mô tả: UC bắt đầu khi Ban quản lý / giám đốc có nhu cầu muốn đọc báo cáo.

   4.1 Dòng cơ bản
   * Nhân viên chọn chức năng in báo cáo.
   * Báo cáo được in ra bằng giấy.

   4.1 Dòng thay thế
   * Trường hợp ở 2, nếu báo cáo in không thành công, sẽ có thông báo “Quá trình in thất bại” hiển thị trên màn hình.
## PHÂN TÍCH DỮ LIỆU
![class-bc-kinh-doanh](https://github.com/AWAKENING-PTUDHTTTHD/He-Thong-Quan-Ly-Nha-Phan-Phoi/blob/master/Phan-Tich/Hinh-Anh/Phan-Tich-He-Thong/Phan-Tich-Du-Lieu/class_baocaokinhdoanh.jpg?raw=true)
### Mô tả chi tiết các lớp
**VungMien**

1. Tên class: VungMien
2. Mã số: CLS_VM
3. Tham chiếu: 
4. Mô tả: Lưu trữ thông tin tất cả vùng miền trong nước
5. Thuộc tính:
   * MaVung: Mã duy nhất của mỗi vùng, không thể thay đổi được.
   * TenVung: Tên vùng, không thể thay đổi được
6. Phương thức: Không có
7. Quan hệ: Không có

**BCKinhDoanh**

1. Tên class: BCKinhDoanh
2. Mã số: CLS_BCKD
3. Tham chiếu: [UCCN-BC-1-*] [R3]
4. Mô tả: Lưu trữ thông tin báo cáo kinh doanh hàng hóa
5. Thuộc tính:
   * NhaPP: Nhà phân phối được chọn từ bảng NhaPhanPhoi theo MaNPP, nhưng hiển thị là TenNPP đó. Vì tại bảng NhaPhanPhoi đã có liên quan đến bảng VungMien, nên khi chọn bảng NhaPhanPhoi sẽ chỉ ra NPP đó thuộc vùng miền nào.
   * SoLuongBan: Tổng số lượng hàng hóa thuộc công ty, mà nhà PP đã bán được.
   * DoanhThuBan: Tổng số tiền của hàng hóa thuộc công ty, mà nhà phân phối đó đã bán được.
   * LoaiHH: Loại hàng, được chọn từ bảng LoaiHangHoa theo MaHH, nhưng hiển thị lên là TenLoai đó, có thể thay đổi được.
6. Phương thức:
   * TinhTongDoanhThu(): Tính tổng doanh thu mà NPP đã tiêu thụ được, bao gồm tổng số lượng đã bán của mỗi loại hàng nhân với doanh thu bán của loại hàng đó, sau đó cộng hết lại.
7. Quan hệ:
   * LoaiHangHoa: Hàng hóa đã bán thì có liên quan đến loại hàng hóa, một hàng hóa chỉ thuộc 1 loại hàng hóa.
   * NhaPhanPhoi: Hàng hóa đã bán thì sẽ thuộc về nhiều nhà phân phối khác nhau. 

