# Quy trình quản lý
## Văn bản đến
* Bước 1: Bộ phận văn thư tiếp nhận công văn đến, scan đưa vào hệ thống, nhập các thông tin cần thiết cho công văn. Tiếp đó văn thư chuyển công văn đến Lãnh đạo cơ quan (Trưởng phòng, giám đốc, hiệu trưởng …)
* Bước 2: Lãnh đạo cơ quan nhận được công văn sẽ xem xét và phân cho Lãnh đạo đơn vị (Trưởng phòng ban, bộ phận) xử lí kèm theo ý kiến chỉ đạo, yêu cầu phản hồi kết quả và thời gian xử lí công văn. Lãnh đạo cơ quan sẽ theo dõi quá trình xử lí công văn của cấp dưới.
* Bước 3: Lãnh đạo đơn vị nhận được công văn có thể trực tiếp xử lí công văn hoặc chuyển cho chuyên viên xử lí và theo dõi kết quả.
* Bước 4: Xử lí công văn: Người xử lí công văn (chuyên viên được giao nhiệm vụ hoặc lãnh đạo đơn vị) có trách nhiệm xử lí công văn đó, phản hồi lại kết quả cho Lãnh đạo theo dõi biết. Chuyển công văn về trạng thái _Đã được xử lí_ khi đã hoàn thành công việc xử lí.
Trường hợp công văn đã trễ hạn xử lí trên hệ thống, người xử lí công văn cần có giải trình lí do trễ hạn cho Lãnh đạo.

## Văn bản đi
* Bước 1: Chuyên viên (người được giao nhiệm vụ) sẽ soạn thảo công văn, nhập các thông tin của công văn lên hệ thống. Tiếp đến chuyển cho lãnh đạo cơ quan phê duyệt.
* Bước 2: Sau khi công văn được lãnh đạo cơ quan duyệt (kí duyệt) được gửi đến bộ phận văn thư.
* Bước 3: Bộ phận văn thư tùy loại công văn mà gửi đến một hoặc nhiều đơn vị khác
(Công văn đi có 3 dạng:
1. Công khai : tất cả mọi người trong đơn vị đều có quyền xem,công khai trên hệ thống
1. Bình thường : lựa chọn người có quyền xem
1. Mật : chỉ lưu trên hệ thống (không gửi).
)
Công văn gửi đi cũng có hai hình thức là yêu cầu phản hồi và chỉ gửi đi không cần phản hồi. Văn thư chuyển công văn về trạng thái **Đã được gửi**.
Đối với công văn yêu cầu phản hồi từ nơi nhận thì bộ phận nhận được công văn đó sẽ tiến hành phản hồi lại trên hệ thống. Kết quả phản hồi được lãnh đạo cơ quan theo dõi.

# Cơ sở dữ liệu
### Quản lý loại phòng ban
* Id
* Tên loại phòng ban
* Sắp xếp

### Quản lý phòng ban
* Id
* ID loại phòng ban
* Tên phòng ban
* Sắp xếp

### Quản lý tài khoản.
* Iduser (Lấy từ phần quản lý tài khoản mặc định)
* ID phòng ban
* Chức vụ: 1: Trưởng bộ phận, 2: Văn Thư, 3: Nhân viên
(Iduser, ID phòng ban là khóa)

### Bảng lĩnh vực
* 	Id
* 	Tên lĩnh vực

### Bảng công văn
* Id
* Số công văn
* Kí hiệu
* Lĩnh vực
* Loại công văn (type 1: công văn đi; 2:công văn đến)
* Nơi gửi (có thể gửi được nhiều nơi: list các id nơi gửi)
* Nơi nhận
* Người ký
* Ngày ký
* Ngày đến
* Ngày có hiệu lực
* Tiêu đề
* Trích yếu
* Mức độ quan trọng
* Cần phản hồi (Yes/No)
* Ghi chú
* File đính kèm
* Trạng thái
* Link liên kết

### Bảng phân công chỉ đạo
* Id
* IdCV
* Đơn vị thực hiện
* Ngày giao
* Thời gian hoàn thành
* Người chỉ đạo
* Người theo dõi
* Người thực hiện
* Nội dung công việc

### Bảng theo dõi công văn (Mỗi id tương ứng với một nơi nhận công văn)
* Id
* IdCV
* Nơi nhận
* Người nhận(có thể gửi cho nhiều người vd:1,2,3 chính là id người đó)
* Thời gian xem
* Hạn xem
* Lịch sử xem (lưu lại xem những ai đã xem)

### Bảng xử lý công văn
* Id
* IdCV
* Nơi nhận
* Người xử lý
* Thời gian xử lý
* Hạn xử lý
* Kết quả (Giải trình kết quả xử lý công văn)

## Các chức năng nâng cao
### Khởi tạo các phòng ban, và tài khoản cho nhân viên:
* Tạo 1 file excel mẫu để hệ thống đọc và import vào phần mềm.
* Tab đầu tiên cần có là danh sách các phòng ban
* Các Tab tiếp theo là danh sách các nhân viên của mỗi phòng ban.
* Khi import các phòng ban, chưa có thì khởi tạo, có rồi thì bỏ qua, Tương tự với nhân viên.
