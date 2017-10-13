## USE CASE HỆ THỐNG
![UCCN](https://github.com/AWAKENING-PTUDHTTTHD/He-Thong-Quan-Ly-Nha-Phan-Phoi/blob/master/Phan-Tich/Hinh-Anh/Phan-Tich-He-Thong/UCCN.jpg?raw=true)
## PHÂN TÍCH CHỨC NĂNG
![quan-ly-phan-bo](https://github.com/AWAKENING-PTUDHTTTHD/He-Thong-Quan-Ly-Nha-Phan-Phoi/blob/master/Phan-Tich/Hinh-Anh/Phan-Tich-He-Thong/Phan-Tich-Chuc-Nang/UC-QuanLy-PhanBo.jpg?raw=true)
### Mô tả
**Quản lý đơn đặt hàng**
1. Tên Use Case: Quản lý đơn đặt hàng
2. Mã số: UCCN-PBHH-1
3. Tham chiếu: [UCNV-PBHH-1] [HTHUCNV-PBHH-1]
4. Mô tả: UC bắt đầu khi nhà phân phối có nhu cầu nhập hàng.

   4.1 Dòng cơ bản
   * Nhân viên chọn chức năng nhập đơn đặt hàng.
   * Thông tin đơn đặt hàng bao gồm: MaDDH, MaNPP, SoLuongDeNghi, NgayPB, TinhTrang.
   * Nhân viên lưu đơn đặt hàng.
   * Nhân viên gửi xuống cho NV quản lý chức vụ phân bổ và giao hàng tiến hành xử lý.

   4.2 Dòng thay thế

**Quản lý hóa đơn**
1. Tên Use Case: Quản lý hóa đơn
2. Mã số: UCCN-PBHH-2
3. Tham chiếu: [UCNV-PBHH-1] [HTHUCNV-PBHH-1]
4. Mô tả: UC bắt đầu khi nhân viên tiến hành phân bổ hàng hóa.

   4.1 Dòng cơ bản
   * Nhân viên chọn chức năng nhập hóa đơn.
   * Thông tin hóa đơn bao gồm: MaHD, TenHD, MaNPP.
   * Nhân viên lưu hóa đơn và tiến hành nhập chi tiết hóa đơn.

   4.2 Dòng thay thế

**Quản lý chi tiết hóa đơn**
1. Tên Use Case: Quản lý chi tiết hóa đơn
2. Mã số: UCCN-PBHH-3
3. Tham chiếu: [UCNV-PBHH-1] [HTHUCNV-PBHH-1]
4. Mô tả: UC bắt đầu khi nhân viên tiến hành phân bổ hàng hóa.

   4.1 Dòng cơ bản
   * Nhân viên chọn chức năng nhập chi tiết hóa đơn.
   * Thông tin chi tiết hóa đơn bao gồm: MaHD, MaHH, TenHH, LoaiHH, DonGia, SoLuongDeNghi, SoLuongThucTe, NgayPB.
   * Nhân viên in hóa đơn ra và gửi kèm khi giao hàng cho nhà phân phối.

   4.2 Dòng thay thế

**Quản lý lịch phân bổ**
1. Tên Use Case: Quản lý lịch phân bổ
2. Mã số: UCCN-PBHH-4
3. Tham chiếu: [UCNV-PBHH-1] [HTHUCNV-PBHH-1]
4. Mô tả: UC bắt đầu khi các nhà phân phối có nhu cầu phân bổ hàng hóa.

   4.1 Dòng cơ bản
   * Nhân viên chọn chức năng nhập lịch phân bổ (lên lịch phân bổ).
   * Thông tin lịch phân bổ bao gồm: MaDDH, NgayPB, MoTa, TinhTrang.
   * Nhân viên lưu lịch phân bổ.
   * Nhân viên in lịch phân bổ gửi trực tiếp cho NV giao hàng.
   * Nhân viên chọn chức năng gửi cho NV thủ kho.

   4.2 Dòng thay thế

**Quản lý thanh toán**
1. Tên Use Case: Quản lý thanh toán
2. Mã số: UCCN-PBHH-5
3. Tham chiếu: [UCNV-PBHH-1] [HTHUCNV-PBHH-1]
4. Mô tả: UC bắt đầu khi nhân viên đã thực hiện xong quá trình phân bổ hàng hóa cho nhà phân phối.

   4.1 Dòng cơ bản
   * Nhân viên tiến hành chức năng nhập thông tin về thanh toán.
   * Thông tin bao gồm: MaHD, SoTaiKhoan, NgayThanhToan, NgayGioiHanTT, TinhTrang, GhiChu.
   * Nhân viên lưu lại thanh toán. 

   4.2 Dòng thay thế
   * Trường hợp, nếu nhà phân phối ghi nợ và vượt quá ngày giới hạn thanh toán, nhân viên sẽ gửi email nhắc nhở. 

**Quản lý hàng hóa**
1. Tên Use Case: Quản lý hàng hóa
2. Mã số: UCCN-PBHH-6
3. Tham chiếu: [UCNV-PBHH-1] [HTHUCNV-PBHH-1]
4. Mô tả: UC bắt đầu khi nhân viên tiến hành nhập thông tin hàng hóa.

   4.1 Dòng cơ bản
   * Nhân viên chọn chức năng nhập hàng hóa.
   * Thông tin hàng hóa bao gồm: MaHH, TenHH, LoaiHH, SoLuong, DonGia, NgayNhap, MoTa, TinhTrang.
   * Nhân viên lưu thông tin hàng hóa.

   4.2 Dòng thay thế
   * Trường hợp, nếu nhân viên nhập sai có thể chọn chức năng sửa thông tin hàng hóa, nếu hàng hóa đã quá hạn sử dụng nhân viên có thể chọn tình trạng “Không hiển thị” hàng hóa đó.

**Quản lý loại hàng hóa**
1. Tên Use Case: Quản lý loại hàng hóa
2. Mã số: UCCN-PBHH-7
3. Tham chiếu: [UCNV-PBHH-1] [HTHUCNV-PBHH-1]
4. Mô tả: UC bắt đầu khi nhân viên tiến hành nhập thông tin loại hàng hóa.

   4.1 Dòng cơ bản
   * Nhân viên chọn chức năng nhập loại hàng hóa.
   * Thông tin loại hàng hóa bao gồm: MaLoai, TenLoai, NgayNhap, MoTa, TinhTrang.
   * Nhân viên lưu thông tin loại hàng hóa.

   4.2 Dòng thay thế
   * Trường hợp, nếu nhân viên nhập sai có thể chọn chức năng sửa thông tin loại hàng hóa, nếu loại hàng hóa không còn được sử dụng nữa nhân viên có thể chọn tình trạng “Không hiển thị” loại hàng hóa đó.
## PHÂN TÍCH DỮ LIỆU
![class-quan-ly-phan-bo](https://github.com/AWAKENING-PTUDHTTTHD/He-Thong-Quan-Ly-Nha-Phan-Phoi/blob/master/Phan-Tich/Hinh-Anh/Phan-Tich-He-Thong/Phan-Tich-Du-Lieu/class_phanbohanghoa.jpg?raw=true)
### Mô tả chi tiết các lớp
**HangHoa**

1. Tên class: HangHoa
2. Mã số: CLS_HH
3. Tham chiếu: [UCCN-PBHH-6] [R2]
4. Mô tả: Lưu trữ thông tin hàng hóa
5. Thuộc tính:
   * MaHH: Mã duy nhất của mỗi đơn hàng, không thể thay đổi được.
   * TenHH: Tên hàng, có thể thay đổi được
   * LoaiHH: Loại hàng, được chọn từ bảng LoaiHangHoa theo MaHH, nhưng hiển thị lên là TenLoai đó, có thể thay đổi được.
   * SoLuong: Thể hiện có bao nhiêu hàng hiện tại đang có. Có thể thay đổi.
   * DonGia: Giá tiền gốc hiện tại của hàng đó, có thể thay đổi.
   * NgayNhap: Thời gian ngày/tháng/năm mà hàng đó được nhập vào công ty, tính theo ngày giờ hệ thống.
   * MoTa: Một vài thông tin ngắn về hàng hóa đó. Ví dụ: thông tin kí thuật, thông tin vật lí.
   * TinhTrang: Hàng đó hết hạn hay chưa, hoặc có còn lưu hành nữa không. Được thể hiện bằng “Hiển thị” hoặc “Không hiển thị”
6. Phương thức: Không có
7. Quan hệ:
   * LoaiHangHoa: Hàng hóa thì có liên quan đến loại hàng hóa, một hàng hóa chỉ thuộc 1 loại hàng hóa. Một loại hàng hóa thì có thể có nhiều hàng hóa.

**LoaiHangHoa**

1. Tên class: LoaiHangHoa
2. Mã số: CLS_LHH
3. Tham chiếu: [UCCN-PBHH-7] [R2]
4. Mô tả: Lưu trữ thông tin loại hàng hóa
5. Thuộc tính:
   * MaLoai: Mã duy nhất của mỗi loại hàng, không thể thay đổi được.
   * TenLoai: Tên loại hàng, có thể thay đổi được
   * NgayNhap: Thời gian ngày/tháng/năm mà loại hàng đó được nhập vào công ty, tính theo ngày giờ hệ thống.
   * MoTa: Một vài thông tin ngắn về loại hàng hóa đó. Ví dụ: loại hàng đó bao gồm những hàng hóa nào, xuất xứ từ đâu, v..v.
   * TinhTrang: Loại hàng đó hết hạn hay chưa, hoặc có còn lưu hành nữa không. Được thể hiện bằng “Hiển thị” hoặc “Không hiển thị”
6. Phương thức: Không có
7. Quan hệ: Không có

**HoaDon**

1. Tên class: HoaDon
2. Mã số: CLS_HD
3. Tham chiếu: UCCN-PBHH-2 
4. Mô tả: Lưu trữ thông tin hóa đơn
5. Thuộc tính:
   * MaHD: Mã duy nhất của mỗi hóa đơn, dùng để phân biết các hóa đơn với nhau.
   * TenHD: Tên hóa đơn, dùng để gọi cho dễ nghe. 
   * MaNPP: Cho biết hóa đơn đó thuộc về nhà phân phối nào.
6. Phương thức: Không có
7. Quan hệ: 
NhaPhanPhoi: Bảng NhaPhanPhoi có liên quan với bảng HoaDon, một hóa đơn có thể bao gồm nhiều nhà phân phối, và ngược lại.

**ChiTietHoaDon**

1. Tên class: ChiTietHoaDon
2. Mã số: CLS_CTHD
3. Tham chiếu: [UCCN-PBHH-3]
4. Mô tả: Lưu trữ thông tin chi tiết hóa đơn
5. Thuộc tính:
   * MaHD: Mã duy nhất của mỗi hóa đơn, cho biết chi tiết hóa đơn này là của hóa đơn nào.
   * MaHH: Trong hóa đơn có thể có nhiều hàng hóa, dùng MaHH để phân biết các mặt hàng.
   * TenHH: Để khi gọi sẽ dễ nghe hơn.
   * LoaiHH: Cho biết hàng hóa đó thuộc loại nào. 
   * SoLuongDeNghi: Số lượng ban đầu khi nhà phân phối đề nghị phân bổ hàng hóa.
   * SoLuongThucTe: Số lượng khi công ty Vinamilk phân bổ cho nhà phân phối.
   * DonGia: Tổng số tiền phân bổ.
   * NgayPB: Ngày chính thức phân bổ hàng hóa, tính theo giờ hệ thống.
6. Phương thức: Không có
7. Quan hệ:
   * HangHoa: Hai bảng HangHoa và ChiTietHoaDon có liên quan với nhau, một hóa đơn có thể có nhiều hàng hóa và ngược lại.
   * LoaiHangHoa: Hai bảng LoaiHangHoa và ChiTietHoaDon có liên quan với nhau, một hóa đơn có thể có nhiều loại hàng hóa và ngược lại.
   * HoaDon: Hai bảng HoaDon và ChiTietHoaDon có liên quan với nhau, một hóa đơn có thể có nhiều chi tiết hóa đơn, nhưng một CTHD thì chỉ thuộc một hóa đơn.

**DonDatHang**

1. Tên class: DonDatHang
2. Mã số: CLS_DDH
3. Tham chiếu: [UCCN-PBHH-1]
4. Mô tả: Lưu trữ thông tin đơn đặt hàng
5. Thuộc tính:
   * MaDDH: Mã duy nhất của mỗi đơn đặt hàng, giúp nhận định mỗi đơn đặt hàng.
   * MaNPP: Đơn đặt hàng này là của nhà phân phối nào yêu cầu phân bổ.
   * SoLuongDeNghi: Số lượng nhà phân phối mong muốn phân bổ.
   * NgayPB: Ngày nhà phân phối yêu cầu phân bổ.
   * TinhTrang: Đã phân bổ hay Chưa phân bổ. hay Hủy phân bổ.
6. Phương thức: Không có
7. Quan hệ:
   * NhaPhanPhoi: Bảng NhaPhanPhoi có liên quan với bảng DonDatHang, một đơn đặt hàng có thể bao gồm nhiều nhà phân phối, và ngược lại.

**LichPhanBo**

1. Tên class: LichPhanBo
2. Mã số: CLS_LPB
3. Tham chiếu: [UCCN-PBHH-4]
4. Mô tả: Lưu trữ thông tin lịch phân bổ hàng hóa
5. Thuộc tính:
   * MaDDH: Mã duy nhất của mỗi đơn đặt hàng, nhằm nhận dạng các đơn đặt hàng với nhau.
   * NgayPB: Ngày chính thức mà công ty Vinamilk sẽ phân bổ hàng hóa cho nhà phân phối.
   * MoTa: Ghi chú một vài nội dung cần duyệt lại, hoặc một vài yêu cầu thêm từ nhà phân phối.
   * TinhTrang: Đã tiến hành phân bổ hay chưa, hay là dời lại.
6. Phương thức: Không có
7. Quan hệ:
   * DonDatHang: Bảng DonDatHang có liên quan với bảng LichPhanBo, một lịch phân bổ có thể bao gồm nhiều đơn đặt hàng, nhưng đơn đặt hàng chỉ có duy nhất một lịch phân bổ.

**ThanhToan**

1. Tên class: ThanhToan
2. Mã số: CLS_TT
3. Tham chiếu: [UCCN-PBHH-5]
4. Mô tả: Lưu trữ thông tin thanh toán
5. Thuộc tính:
   * MaHD: Mã cho biết thanh toán này thuộc hóa đơn nào.
   * SoTaiKhoan: Sô tài khoản ngân hàng của mỗi nhà phân phối.
   * NgayTT: Ngày bắt đầu có thể thanh toán.
   * NgayGHTT: Ngày gia hạn cuối cùng có thể thanh toán.
   * GhiChu: Ghi chú một vài nội dung khi tiến hành thanh toán, ví dụ như tên Ngân hàng gì, số TK của công ty là gì, v..v.
   * TinhTrang: Đã thanh toán hoặc Chưa thanh toán.
6. Phương thức: Không có
7. Quan hệ:
   * HoaDon: Bảng HoaDon có liên quan với bảng ThanhToan, một hóa đơn có nhiều lượt thanh toán, nhưng một lượt thanh toán chỉ thuộc về một hóa đơn.