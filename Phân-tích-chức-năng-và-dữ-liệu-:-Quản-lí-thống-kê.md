## USE CASE HỆ THỐNG
![UCCN](https://github.com/AWAKENING-PTUDHTTTHD/He-Thong-Quan-Ly-Nha-Phan-Phoi/blob/master/Phan-Tich/Hinh-Anh/Phan-Tich-He-Thong/UCCN.jpg?raw=true)
## PHÂN TÍCH CHỨC NĂNG
![quan-li-thong-ke](https://github.com/AWAKENING-PTUDHTTTHD/He-Thong-Quan-Ly-Nha-Phan-Phoi/blob/master/Phan-Tich/Hinh-Anh/Phan-Tich-He-Thong/Phan-Tich-Chuc-Nang/UC-QuanLy-ThongKe.jpg?raw=true)
### Mô tả
**Gửi yêu cầu thống kê**

1. Tên Use Case: Gửi yêu cầu thống kê
2. Mã số: UCCN-TK-1
3. Tham chiếu: [UCNV-TK-1] [HTUCNV-TK-1]
4. Mô tả: UC bắt đầu khi Ban quản lý / Giám đốc có nhu cầu xem xét thống kê mới.

   4.1 Dòng cơ bản
   * Ban quản lý / Giám đốc chọn chức năng Gửi yêu cầu thống kê.
   * Chọn các kiểu thống kê số liệu theo mong muốn và ghi chú yêu cầu đặc biệt nếu có.
   * Chọn Gửi yêu cầu để thông báo công việc đến bộ phận Kế toán.

   4.2 Dòng thay thế

**Thống kê số liệu**

1. Tên Use Case: Thống kê số liệu
2. Mã số: UCCN-TK-2
3. Tham chiếu: [UCNV-TK-1] [HTUCNV-TK-1]
4. Mô tả: UC bắt đầu khi Nhân viên kế toán có nhu cầu thực hiện thống kê số liệu.

   4.1 Dòng cơ bản
   * Nhân viên kế toán chọn chức năng Thực hiện thống kê.
   * Chọn các kiểu thống kê số liệu theo yêu cầu mặc định.
   * Chọn Xử lý số liệu để tiến hành thống kê.
   * Chọn Lưu kết quả thống kê.

   4.2 Dòng thay thế
   * Trường hợp, nếu nhu cầu thực hiện thống kê này xuất phát từ nhu cầu riêng của Ban quản lý / Giám đốc thì giữ nguyên các kiểu thống kê theo mong muốn của họ và bỏ qua bước 2.
   * Trường hợp, nếu có tồn tại ghi chú xử lý đặc biệt từ Ban quản lý / Giám đốc thì xử lý thủ công và dán hình ảnh kết quả vào mục Ghi chú.

Xem yêu cầu thống kê

1. Tên Use Case: Xem yêu cầu thống kê
2. Mã số: UCCN-TK-3
3. Tham chiếu: [UCNV-TK-1] [HTUCNV-TK-1] [UCCN-TK-2]
4. Mô tả: UC bắt đầu khi Nhân viên kế toán muốn xem liệu có yêu cầu thống kê mới nào từ phía Ban quản lý / Giám đốc.

   4.1 Dòng cơ bản
   * Nhân viên kế toán chọn chức năng Xem yêu cầu thống kê.
   * Chọn một trong số các yêu cầu chưa được thực hiện thống kê.
   * Thực hiện Use case Thống kê số liệu.

   4.2 Dòng thay thế
   * Trường hợp, nếu không tồn tại bất kì một yêu cầu nào thì kết thúc.

**Xem lịch sử thống kê**

1. Tên Use Case: Xem lịch sử thống kê
2. Mã số: UCCN-TK-4
3. Tham chiếu: [UCNV-TK-1] [HTUCNV-TK-1] [UCCN-TK-5]
4. Mô tả: UC bắt đầu khi Ban quản lý / Giám đốc hay Nhân viên có nhu cầu xem lại các bản thống kê đã từng được thực hiện.

   4.1 Dòng cơ bản
   * Ban quản lý / Giám đốc hay Nhân viên chọn chức năng Xem lịch sử thống kê.
   * Chọn Bản thống kê mà mình cần xem.
   * Hiển thị kết quả thống kê từ hệ thống.

   4.2 Dòng thay thế
   * Trường hợp, nếu Ban quản lý / Giám đốc có nhu cầu loại bỏ bản thống kê vừa xem thì thực hiện chức năng Xóa thống kê.

**Xóa thống kê**

1. Tên Use Case: Xóa thống kê
2. Mã số: UCCN-TK-5
3. Tham chiếu: [UCNV-TK-1] [HTUCNV-TK-1]
4. Mô tả: UC bắt đầu khi Ban quản lý / Giám đốc có nhu cầu loại bỏ bản thống kê không hợp lý hoặc cần được thực hiện lại.

   4.1 Dòng cơ bản
   * Ban quản lý / Giám đốc chọn chức năng Loại bỏ thống kê.
   * Bản thống kê được loại bỏ sẽ được cập nhật sang trạng thái expired (không thể thay đổi lại trạng thái) và được ẩn khỏi khung nhìn của Nhân viên kế toán.

   4.1 Dòng thay thế
## PHÂN TÍCH DỮ LIỆU
![class-ql-thong-ke](https://github.com/AWAKENING-PTUDHTTTHD/He-Thong-Quan-Ly-Nha-Phan-Phoi/blob/master/Phan-Tich/Hinh-Anh/Phan-Tich-He-Thong/Phan-Tich-Du-Lieu/class_quanlythongke.jpg?raw=true)
### Mô tả chi tiết các lớp
**YeuCauThongKe**

1. Tên class: YeuCauThongKe
2. Mã số: CLS_YCTK
3. Tham chiếu: [UCCN-TK-1] [UCCN-TK-3]
4. Mô tả: Lưu trữ yêu cầu thống kê theo nhu cầu Ban quản lý / Giám đốc
5. Thuộc tính:
   * MaYeuCau: Mã được tạo nhằm xác định duy nhất và phân biệt các yêu cầu với nhau.
   * NgayYeuCau: Ngày đặt ra yêu cầu thống kê, theo ngày giờ hệ thống.
   * GhiChu: Các yêu cầu thống kê đặc biệt mà có thể phải thực hiện thủ công.
   * TinhTrang: Cho biết yêu cầu đã được hoàn thành hay chưa.
6. Phương thức: Không có
7. Quan hệ:
   * ChiTietYeuCau: YeuCauThongKe có quan hệ với ChiTietYeuCau. Một yêu cầu thống kê sẽ bao gồm một hoặc nhiều hình thức thực hiện thống kê. Một chi tiết về yêu cầu thống kê sẽ thuộc về một và chỉ một yêu cầu thống kê.

**ChiTietYeuCau**

1. Tên class: ChiTietYeuCau
2. Mã số: CLS_CTYC
3. Tham chiếu: [UCCN-TK-1] [UCCN-TK-3]
4. Mô tả: Lưu trữ chi tiết từng loại hình thống kê muốn thực hiện cho mỗi yêu cầu thống kê
5. Thuộc tính:
   * MaYeuCau: Cho biết chi tiết yêu cầu này thuộc về yêu cầu thống kê nào.
   * LoaiThongKe: Cho biết loại hình thống kê cần thực hiện xử lý số liệu, gồm:
       * ngày – ngày’
       * tuần – tuần’
       * tháng – tháng’
       * tháng/năm – tháng/năm’
       * quý – quý’
       * quý/năm – quý/năm’
       * năm – năm’
       * tháng
       * quý

   * ThoiGianA: Thời gian thứ nhất cần so sánh. Nếu loaiThongKe là tháng hay quý thì thoigianB là NULL.
   * ThoiGianB: Thời gian thứ hai cần so sánh. Nếu loaiThongKe là tháng hay quý thì thoigianB là NULL.
6. Phương thức: Không có
7. Quan hệ:
   * YeuCauThongKe: YeuCauThongKe có quan hệ với ChiTietYeuCau. Một yêu cầu thống kê sẽ bao gồm một hoặc nhiều hình thức thực hiện thống kê. Một chi tiết về yêu cầu thống kê sẽ thuộc về một và chỉ một yêu cầu thống kê.

**LichSuThongKe**

1. Tên class: LichSuThongKe
2. Mã số: CLS_LSTK
3. Tham chiếu: [UCCN-TK-4]
4. Mô tả: Lưu trữ các thống kê đã được thực hiện
5. Thuộc tính:
   * MaYeuCau: Mã được tạo nhằm xác định duy nhất và phân biệt các yêu cầu với nhau.
   * NgayThucHien: Ngày thực hiện thống kê, theo ngày giờ hệ thống.
   * TinhTrang: Cho biết thống kê còn hay hết hiệu lực.
6. Phương thức: Tên phương thức
7. Quan hệ:
   * DanhMucThongKe: LichSuThongKe có quan hệ với DanhMucThongKe. Một thống kê được thực hiện sẽ bao gồm một hay nhiều loại hình thực hiện thống kê. Một danh mục thống kê được thực hiện sẽ thuộc về một và chỉ một thống kê được thực hiện.

**DanhMucThongKe**

1. Tên class: DanhMucThongKe
2. Mã số: CLS_DMTK
3. Tham chiếu: [UCCN-TK-2]
4. Mô tả: Lưu trữ các danh mục cần thực hiện thống kê từ mỗi thống kê được thực hiện
5. Thuộc tính:
   * MaThongKe: Cho biết danh mục thống kê này thuộc về thống kê cần thực hiện nào.
   * STT: Cho biết thứ tự của danh mục thống kê trong thống kê cần thực hiện.
   * LoaiThongKe: Cho biết loại hình thống kê cần thực hiện xử lý số liệu, gồm:
       * ngày – ngày’
       * tuần – tuần’
       * tháng – tháng’
       * tháng/năm – tháng/năm’
       * quý – quý’
       * quý/năm – quý/năm’
       * năm – năm’
       * tháng
       * quý
6. Phương thức: Không có
7. Quan hệ:
   * LichSuThongKe: LichSuThongKe có quan hệ với DanhMucThongKe. Một thống kê được thực hiện sẽ bao gồm một hay nhiều loại hình thực hiện thống kê. Một danh mục thống kê được thực hiện sẽ thuộc về một và chỉ một thống kê được thực hiện.
   * ChiTietThongKe: DanhMucThongKe có quan hệ với ChiTietThongKe. Một danh mục thống kê cần thực hiện sẽ bao gồm hai hay nhiều chi tiết thống kê. Một chi tiết thống kê thuộc về một và chỉ một danh mục thống kê.

**ChiTietThongKe**

1. Tên class: ChiTietThongKe
2. Mã số: CLS_CTTK
3. Tham chiếu: [UCCN-TK-2]
4. Mô tả: Lưu trữ yêu cầu thống kê theo nhu cầu Ban quản lý / Giám đốc
5. Thuộc tính:
   * MaThongKe: Cho biết danh mục thống kê này thuộc về thống kê cần thực hiện nào.
   * STT: Cho biết thứ tự của danh mục thống kê trong thống kê cần thực hiện.
   * ThoiGian: Cho biết khoảng thời gian cần tính toán xử lý số liệu.
   * LoaiHangHoa: Cho biết mặt hàng cần thực hiện thống kê số liệu.
   * TongSoLuong: Tổng số lượng hàng hóa bán được.
   * tongTien: Tổng số tiền tương ứng kiếm được.
6. Phương thức: Không có
7. Quan hệ:
   * DanhMucThongKe: DanhMucThongKe có quan hệ với ChiTietThongKe. Một danh mục thống kê cần thực hiện sẽ bao gồm hai hay nhiều chi tiết thống kê. Một chi tiết thống kê thuộc về một và chỉ một danh mục thống kê.
   * LoaiHangHoa: LoaiHangHoa có quan hệ với ChiTietThongKe. Một chi tiết thì có nhiều loại và ngược lại.

**LoaiThongKe**

1. Tên class: LoaiThongKe
2. Mã số: CLS_LTK
3. Tham chiếu: [UCCN-TK-4]
4. Mô tả: Lưu trữ thông tin loại thống kê
5. Thuộc tính:
   * MaLoai: Mã duy nhất của mỗi loại thống kê, không thể thay đổi được.
   * TenLoai: Tên loại, có thể thay đổi được, bao gồm:
       * ngày – ngày’
       * tuần – tuần’
       * tháng – tháng’
       * tháng/năm – tháng/năm’
       * quý – quý’
       * quý/năm – quý/năm’
       * năm – năm’
       * tháng
       * quý
6. Phương thức: Không có
7. Quan hệ: Không có