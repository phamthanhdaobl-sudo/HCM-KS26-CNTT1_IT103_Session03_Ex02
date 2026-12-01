# HCM-KS26-CNTT1_IT103_Session03_Ex0Ẽ02
BÀI TẬP UX/UI: WIREFRAME MÀN HÌNH HỒ SƠ HỘI VIÊN VÀ XÁC THỰC HỌC SINH, SINH VIÊN

Họ và tên: Phạm Thành Đạo
Lớp: HCM-KS26-CNTT1
Môn học: UX/UI Design
Hình thức: Wireframe Desktop – Low Fidelity
Hạn nộp: 00:00 ngày 02/12/2026

⸻

I. MỤC TIÊU THIẾT KẾ

Thiết kế màn hình Hồ sơ hội viên cho hệ thống rạp chiếu phim, giúp người dùng:

* Quản lý thông tin cá nhân và thông tin hội viên.
* Gửi ảnh thẻ Học sinh, Sinh viên để xác thực đối tượng.
* Theo dõi trạng thái xử lý hồ sơ.
* Biết rõ lý do khi hồ sơ bị từ chối và cách khắc phục.
* Xem quyền lợi giảm giá sau khi xác thực thành công.
* Kiểm tra điều kiện độ tuổi trước khi xem phim T18.

Thiết kế áp dụng ba nguyên tắc Nielsen Heuristic:

1. Heuristic #1 – Visibility of System Status: Hiển thị rõ trạng thái xử lý hồ sơ.
2. Heuristic #5 – Error Prevention: Phòng ngừa lỗi khi người dùng tải ảnh thẻ.
3. Heuristic #9 – Help Users Recognize, Diagnose and Recover from Errors: Giúp người dùng nhận biết, hiểu nguyên nhân và khắc phục lỗi.

II. THÔNG SỐ THIẾT KẾ WIREFRAME

1. Kích thước khung Desktop

Thành phần	Thông số
Chiều rộng màn hình	1440px
Chiều cao khung tham chiếu	1000px
Lề trái và phải	80px
Tổng số cột	12 cột
Khoảng cách giữa các cột	24px
Chiều rộng vùng nội dung	1280px
Cột trái	4 cột
Cột phải	8 cột
Padding bên trong Card	24px
Khoảng cách giữa các trường nhập	16px
Khoảng cách giữa các khối lớn	48px
Chiều cao Input	48px
Chiều cao Button	48px

2. Hệ thống Typography

Cấp độ	Kích thước	Kiểu chữ	Công dụng
Heading 1	32px	Bold	Tiêu đề màn hình
Heading 2	24px	Bold	Tiêu đề từng khối
Body	16px	Regular	Nội dung chính
Caption	12px	Regular	Ghi chú và hướng dẫn

3. Bảng màu Grayscale

Thành phần	Mã màu	Công dụng
Background	#FFFFFF	Nền màn hình
Card Background	#F5F5F5	Nền các thẻ nội dung
Primary Text	#1A1A1A	Chữ chính
Secondary Text	#595959	Chữ phụ
Border	#757575	Viền Input và Button phụ
Primary Button	#404040	Nút hành động chính
Button Text	#FFFFFF	Chữ trên nút chính
Disabled Background	#E5E5E5	Thành phần không khả dụng

Nguyên tắc: Chỉ sử dụng thang màu xám. Các trạng thái phải được phân biệt bằng nội dung chữ và ký hiệu đi kèm, không phụ thuộc riêng vào màu sắc.

III. CẤU TRÚC MÀN HÌNH HỒ SƠ HỘI VIÊN

Màn hình được chia thành hai cột chính:

* Cột trái chiếm 4/12 lưới: Tóm tắt hồ sơ hội viên.
* Cột phải chiếm 8/12 lưới: Khối xác thực HSSV và khối quyền lợi.

1. Khối tóm tắt hồ sơ hội viên

Tiêu đề: Hồ sơ hội viên

Thông tin hiển thị:

Thành phần	Nội dung
Ảnh đại diện	Ảnh cá nhân của hội viên
Họ và tên	Nguyễn Văn A
Mã hội viên	TV001258
Đối tượng	Học sinh / Sinh viên
Ngày sinh	15/03/2008

Mục đích:

* Giúp người dùng nhận biết tài khoản đang sử dụng.
* Tập trung thông tin cá nhân tại một vị trí.
* Giúp người dùng kiểm tra thông tin trước khi gửi hồ sơ xác thực.

2. Khối xác thực Học sinh, Sinh viên

Tiêu đề: Xác thực thẻ HSSV

Các thành phần bắt buộc:

Thành phần	Nội dung
Nhãn trạng thái	Chưa gửi
Trường ngày sinh	15/03/2008
Giải thích ngày sinh	Ngày sinh được sử dụng để kiểm tra điều kiện xem phim T18.
Vùng tải ảnh	Cho phép chọn hoặc kéo thả ảnh thẻ
Định dạng	JPG, PNG
Dung lượng	Dưới 5MB
Yêu cầu ảnh	Rõ ảnh, họ tên và đầy đủ bốn góc thẻ
Nút chính	Gửi hồ sơ xác thực
Nút phụ	Xem điều khoản xác thực

Nội dung hướng dẫn tại vùng tải ảnh:

Tải ảnh thẻ Học sinh, Sinh viên lên đây.
Chấp nhận định dạng JPG hoặc PNG, dung lượng dưới 5MB.
Ảnh phải rõ họ tên, thông tin cá nhân và không bị mất góc thẻ.

Nút hành động:

* GỬI HỒ SƠ XÁC THỰC.
* XEM ĐIỀU KHOẢN XÁC THỰC.

3. Khối quyền lợi hội viên

Tiêu đề: Quyền lợi hội viên

Quyền lợi	Nội dung
Ưu đãi vé ngày thường	Giảm 20% giá vé cơ bản từ Thứ Hai đến Thứ Sáu sau khi xác thực HSSV.
Phụ thu ghế VIP	Phụ thu 15.000đ/ghế VIP và không được áp dụng giảm giá.
Quy định phim T18	Người xem phải đủ 18 tuổi tại ngày xem phim. Rạp có thể yêu cầu giấy tờ tùy thân để xác minh.

IV. THIẾT KẾ BỐN TRẠNG THÁI XÁC THỰC

Đây là phần quan trọng nhất của thiết kế. Khối xác thực phải thể hiện đầy đủ bốn trạng thái khác nhau để người dùng luôn biết hồ sơ đang ở giai đoạn nào.

1. Trạng thái 1 – Chưa gửi

Nhãn trạng thái: ○ Chưa gửi

Thông báo:

Bạn chưa gửi hồ sơ xác thực HSSV. Vui lòng tải ảnh thẻ hợp lệ để bắt đầu quá trình xác thực.

Vùng tải ảnh:

* Hiển thị khung tải ảnh trống.
* Có biểu tượng tải lên.
* Có hướng dẫn định dạng JPG, PNG.
* Dung lượng ảnh dưới 5MB.
* Ảnh phải rõ họ tên và không mất góc thẻ.

Nút hành động:

* Nút chính: GỬI HỒ SƠ XÁC THỰC.
* Nút phụ: XEM ĐIỀU KHOẢN.

Trạng thái nút: Được mở khi người dùng đã cung cấp đầy đủ dữ liệu bắt buộc hợp lệ.

2. Trạng thái 2 – Chờ duyệt

Nhãn trạng thái: ◷ Chờ duyệt

Thông báo:

Hồ sơ của bạn đã được tiếp nhận và đang chờ nhân viên kiểm tra. Vui lòng quay lại sau để xem kết quả xác thực.

Thông tin hiển thị:

* Tên ảnh đã tải lên.
* Trạng thái tiếp nhận hồ sơ.
* Thông báo đang xử lý.

Nút hành động:

* Hiển thị trạng thái ĐANG CHỜ DUYỆT.
* Khóa hoặc ẩn nút gửi hồ sơ trong thời gian chờ.

Mục đích: Giúp người dùng biết hồ sơ đã được hệ thống tiếp nhận, tránh gửi trùng nhiều lần.

3. Trạng thái 3 – Đã xác thực

Nhãn trạng thái: ✓ Đã xác thực

Thông báo:

Thẻ HSSV của bạn đã được xác thực thành công. Bạn được hưởng ưu đãi giảm 20% giá vé cơ bản từ Thứ Hai đến Thứ Sáu.

Thông tin hiển thị:

* Đối tượng: Sinh viên.
* Trạng thái: Đã xác thực.
* Quyền lợi: Giảm 20% giá vé cơ bản ngày thường.

Nút hành động:

* Hiển thị thông báo HỒ SƠ ĐÃ XÁC THỰC.
* Không hiển thị nút gửi hồ sơ mới.

Mục đích: Xác nhận kết quả thành công và giúp người dùng hiểu rõ quyền lợi được mở khóa.

4. Trạng thái 4 – Cần bổ sung

Nhãn trạng thái: ! Cần bổ sung

Thông báo:

Ảnh thẻ bị mờ, không đọc rõ họ tên. Vui lòng tải ảnh JPG/PNG dưới 5MB, đủ bốn góc thẻ.

Lý do cần bổ sung:

Ảnh tải lên chưa đáp ứng yêu cầu xác thực do thông tin cá nhân không thể đọc rõ.

Hướng dẫn khắc phục:

1. Chuẩn bị lại thẻ HSSV.
2. Chụp ảnh ở nơi đủ ánh sáng.
3. Đặt thẻ ngay ngắn, không che khuất thông tin.
4. Đảm bảo ảnh rõ họ tên và đầy đủ bốn góc thẻ.
5. Tải ảnh mới lên hệ thống.

Nút hành động:

* TẢI LẠI ẢNH THẺ.

Mục đích: Giúp người dùng biết chính xác nguyên nhân bị từ chối và có thể chủ động sửa lỗi thay vì phải đoán.

V. KIỂM TRA ĐIỀU KIỆN NGÀY SINH VÀ PHIM T18

1. Quy tắc nghiệp vụ

Một người được xem phim T18 khi đã đủ 18 tuổi tại ngày xem phim.

Ngày sinh hợp lệ phải không muộn hơn ngày xem phim trừ 18 năm.

Giả sử ngày hiện tại là 20/11/2026.

2. Biến thể A – Đủ điều kiện

Thông tin	Giá trị
Hội viên	A
Ngày sinh	15/03/2008
Ngày kiểm tra	20/11/2026
Tuổi	18 tuổi 8 tháng
Kết quả	Đủ điều kiện xem T18

Microcopy hiển thị:

✓ Bạn đủ 18 tuổi – Đủ điều kiện xem phim T18.

3. Biến thể B – Chưa đủ điều kiện

Thông tin	Giá trị
Hội viên	B
Ngày sinh	02/12/2008
Ngày kiểm tra	20/11/2026
Tuổi	17 tuổi 11 tháng
Ngày đủ 18 tuổi	02/12/2026
Kết quả	Chưa đủ điều kiện xem T18

Microcopy hiển thị:

Bạn chưa đủ 18 tuổi. Bạn sẽ đủ tuổi vào ngày 02/12/2026.

Giải thích: Mặc dù hội viên B sinh năm 2008, tại thời điểm 20/11/2026 người này vẫn chưa đến sinh nhật lần thứ 18. Vì vậy, hệ thống không được chỉ dựa vào năm sinh để kết luận đủ tuổi.

VI. KIỂM TRA BẢN NHÁP MICROCOPY DO AI VIẾT

1. Nội dung bản nháp

Đồng nghiệp cung cấp hai nội dung:

Nhãn quyền lợi:

“Sinh viên được giảm 25% giá vé mọi ngày trong tuần.”

Thông báo từ chối:

“Lỗi 403: dữ liệu ảnh không hợp lệ.”

2. Phân tích lỗi

Nội dung	Lỗi phát hiện	Heuristic liên quan
Giảm 25% giá vé	Sai tỷ lệ ưu đãi. Quy định đúng là giảm 20%.	#1
Mọi ngày trong tuần	Gây hiểu nhầm ưu đãi áp dụng cả cuối tuần. Thực tế chỉ áp dụng từ Thứ Hai đến Thứ Sáu.	#1
Lỗi 403	Sử dụng mã lỗi kỹ thuật mà người dùng thông thường khó hiểu.	#9
Dữ liệu ảnh không hợp lệ	Không nêu rõ nguyên nhân ảnh không hợp lệ và không hướng dẫn cách khắc phục.	#9

Nhận xét:

Bản nháp AI chưa tuân thủ đúng quy tắc nghiệp vụ và chưa đáp ứng nguyên tắc UX Writing. Nội dung cần được viết lại ngắn gọn, dễ hiểu, chính xác và có hướng dẫn hành động cụ thể.

VII. XÂY DỰNG PROMPT THEO MÔ HÌNH C.R.A.F.T

1. Prompt hoàn chỉnh

C – Context (Bối cảnh)

Bạn đang tham gia thiết kế nội dung cho màn hình Hồ sơ hội viên của một chuỗi rạp chiếu phim.

Các quy tắc nghiệp vụ bắt buộc:

* Hội viên HSSV đã xác thực được giảm 20% giá vé cơ bản từ Thứ Hai đến Thứ Sáu.
* Không áp dụng ưu đãi vào cuối tuần.
* Phụ thu ghế VIP 15.000đ không được giảm.
* Ảnh thẻ hợp lệ phải có định dạng JPG hoặc PNG, dung lượng dưới 5MB, rõ ảnh và họ tên, không mất góc thẻ.
* Khi ảnh không hợp lệ, phải nêu rõ lý do và hướng dẫn người dùng sửa lỗi.

R – Role (Vai trò)

Bạn là một chuyên gia UX Writer có kinh nghiệm thiết kế microcopy cho ứng dụng dịch vụ và thương mại điện tử.

A – Action (Hành động)

1. Kiểm tra bản nháp microcopy hiện tại.
2. Đối chiếu nội dung với quy tắc nghiệp vụ.
3. Viết lại nhãn quyền lợi chính xác.
4. Viết lại thông báo từ chối hồ sơ thân thiện, dễ hiểu.
5. Đảm bảo thông báo từ chối nêu được lý do và cách khắc phục.

F – Format (Định dạng)

Trình bày kết quả dưới dạng bảng gồm:

* Loại nội dung.
* Nội dung microcopy mới.
* Số ký tự đã sử dụng.

Giới hạn ký tự:

* Nhãn quyền lợi: tối đa 70 ký tự.
* Thông báo từ chối: tối đa 100 ký tự.

T – Tone (Giọng văn)

* Ngắn gọn.
* Thân thiện.
* Rõ ràng.
* Chuyên nghiệp.
* Không đổ lỗi cho người dùng.
* Không sử dụng mã lỗi kỹ thuật.

E – Extras (Yêu cầu bổ sung)

* Không tự ý thay đổi số liệu nghiệp vụ.
* Không khẳng định ưu đãi áp dụng vào cuối tuần.
* Không bỏ qua thông tin phụ thu ghế VIP.
* Thông báo từ chối phải có nguyên nhân và hướng dẫn khắc phục.
* Kiểm tra số ký tự trước khi trả kết quả.

2. Kết quả microcopy sau khi kiểm tra

Loại nội dung	Nội dung mới	Số ký tự
Nhãn quyền lợi	Giảm 20% giá vé cơ bản ngày thường.	37
Thông báo từ chối	Ảnh bị mờ, chưa đọc rõ họ tên. Vui lòng tải ảnh JPG/PNG dưới 5MB, đủ bốn góc thẻ.	83

Kiểm tra kết quả:

* Nhãn quyền lợi không vượt quá 70 ký tự.
* Thông báo từ chối không vượt quá 100 ký tự.
* Tỷ lệ giảm giá đúng 20%.
* Không gây hiểu nhầm về thời gian áp dụng ưu đãi.
* Thông báo lỗi có nguyên nhân và cách khắc phục.

Lưu ý: Số ký tự được tính theo từng ký tự hiển thị, bao gồm khoảng trắng và dấu câu, không tính dấu ngoặc kép.

VIII. GHI CHÚ THIẾT KẾ THEO NIELSEN HEURISTIC

Heuristic #1 – Visibility of System Status

Vị trí áp dụng: Khối xác thực HSSV.

Cách áp dụng:

Thiết kế bốn trạng thái rõ ràng:

* ○ Chưa gửi.
* ◷ Chờ duyệt.
* ✓ Đã xác thực.
* ! Cần bổ sung.

Mỗi trạng thái đi kèm nội dung thông báo và hành động tương ứng.

Lợi ích: Người dùng biết chính xác hồ sơ đang ở giai đoạn nào, giảm cảm giác không chắc chắn sau khi gửi ảnh.

Heuristic #5 – Error Prevention

Vị trí áp dụng: Vùng tải ảnh thẻ HSSV.

Cách áp dụng:

Hiển thị trực tiếp các điều kiện tải ảnh:

* Định dạng JPG hoặc PNG.
* Dung lượng dưới 5MB.
* Ảnh rõ họ tên.
* Không mất góc thẻ.

Lợi ích: Người dùng biết yêu cầu trước khi chọn ảnh, hạn chế việc gửi sai định dạng, ảnh quá dung lượng hoặc ảnh không đạt chất lượng.

Heuristic #9 – Help Users Recognize, Diagnose and Recover from Errors

Vị trí áp dụng: Trạng thái Cần bổ sung.

Cách áp dụng:

Không hiển thị thông báo lỗi kỹ thuật như “Lỗi 403”.

Thay vào đó, thông báo rõ:

* Nguyên nhân: Ảnh bị mờ, không đọc được họ tên.
* Cách khắc phục: Chụp lại ảnh ở nơi đủ sáng, đảm bảo rõ thông tin và đủ bốn góc thẻ.
* Hành động: Tải lại ảnh thẻ.

Lợi ích: Người dùng hiểu vấn đề và biết chính xác cần làm gì để hoàn thành xác thực.

IX. TỔNG KẾT

Thông qua bài tập thiết kế Wireframe màn hình Hồ sơ hội viên và xác thực Học sinh, Sinh viên, em đã hiểu rõ hơn cách tổ chức thông tin trên giao diện Desktop và cách xây dựng biểu mẫu có nhiều trạng thái.

Các kiến thức chính đã áp dụng:

1. Sử dụng hệ thống lưới 12 cột để phân chia bố cục.
2. Áp dụng quy tắc 8pt để duy trì khoảng cách đồng nhất.
3. Sử dụng Typography và thang màu grayscale để phân cấp thông tin.
4. Thiết kế bốn trạng thái xác thực nhằm giúp người dùng theo dõi tiến trình xử lý.
5. Áp dụng Heuristic #1, #5 và #9 để cải thiện trải nghiệm sử dụng.
6. Sử dụng mô hình C.R.A.F.T để xây dựng prompt và kiểm soát nội dung do AI tạo ra.
7. Kiểm tra điều kiện tuổi T18 dựa trên ngày, tháng, năm sinh thay vì chỉ dựa vào năm sinh.

Kết luận: Một giao diện tốt không chỉ cần trình bày thông tin rõ ràng mà còn phải giúp người dùng hiểu trạng thái hiện tại, hạn chế lỗi trước khi xảy ra và biết cách xử lý khi gặp sự cố.
