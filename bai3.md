BÀI 3: Đọc hiểu & Dò lỗi – Lập trình phòng thủ chống ảo tưởng tham số
1. Phân tích các lỗi logic và điểm yếu

Đoạn code ban đầu có một số điểm yếu nghiêm trọng khi được sử dụng làm Tool cho AI Agent.

Lỗi 1: Sử dụng tham số String đơn lẻ

Phương thức ban đầu nhận trực tiếp:

public String getRoomAvailability(
String checkIn,
String checkOut,
String roomType)

Cách thiết kế này khiến cấu trúc dữ liệu đầu vào không được mô tả rõ ràng. LLM có thể truyền thiếu, sai tên hoặc sai định dạng tham số.

Giải pháp là đóng gói toàn bộ dữ liệu đầu vào bằng Java Record:

RoomCheckRequest

Spring AI có thể dựa vào cấu trúc Record để tạo JSON Schema rõ ràng hơn cho Function Calling.

Lỗi 2: Không kiểm tra null

Code hiện tại thực hiện ngay:

LocalDate.parse(checkIn);
LocalDate.parse(checkOut);

Nếu AI truyền:

checkIn = null

hoặc:

checkOut = null

thì việc parse sẽ gây exception.

Ngoài ra, roomType cũng có thể bị null, gây lỗi khi thực hiện logic xử lý.

Vì vậy cần kiểm tra tất cả dữ liệu đầu vào trước khi xử lý.

Lỗi 3: Không kiểm tra định dạng ngày trước khi parse

LocalDate.parse() mặc định mong muốn định dạng ISO:

yyyy-MM-dd

Ví dụ hợp lệ:

2026-07-15

Nhưng AI có thể truyền:

15-07-2026

Khi đó LocalDate.parse() có thể phát sinh DateTimeParseException.

Lập trình phòng thủ yêu cầu kiểm tra Regex trước:

^\d{4}-\d{2}-\d{2}$

Sau khi vượt qua bước Regex mới thực hiện LocalDate.parse().

Lỗi 4: Kiểm tra ngày chưa đầy đủ

Code hiện tại chỉ kiểm tra:

if (start.isAfter(end))

Điều này cho phép:

checkIn = 2026-07-15
checkOut = 2026-07-15

tức ngày nhận phòng và trả phòng giống nhau.

Trong nghiệp vụ đặt phòng, nên yêu cầu:

checkInDate < checkOutDate

Do đó cần kiểm tra:

if (!start.isBefore(end))
Lỗi 5: Ném Exception trực tiếp từ Tool

Code hiện tại:

throw new IllegalArgumentException(
"Ngày nhận phòng không thể sau ngày trả phòng."
);

Đây là điểm yếu quan trọng khi Tool được gọi bởi AI Agent.

Thay vì trả thông tin lỗi để AI có thể tiếp tục hội thoại, Exception có thể làm gián đoạn chuỗi Function Calling và dẫn đến HTTP 500 nếu không được xử lý ở tầng trên.

Với Tool dành cho AI Agent, dữ liệu đầu vào không hợp lệ nên được chuyển thành kết quả có cấu trúc, để AI có thể đọc và yêu cầu người dùng sửa thông tin.

2. Giải trình giải pháp Validate dữ liệu phòng thủ

Giải pháp được xây dựng theo nhiều lớp validation:

Bước 1: Kiểm tra Request

Kiểm tra toàn bộ object:

if (request == null)

Nếu request null thì trả về:

isSuccess = false
Bước 2: Kiểm tra từng trường

Kiểm tra:

request.checkInDate()
request.checkOutDate()
request.roomType()

Không được để giá trị null hoặc rỗng đi vào tầng xử lý.

Bước 3: Kiểm tra Regex

Ngày phải tuân theo:

yyyy-MM-dd

Regex:

"^\\d{4}-\\d{2}-\\d{2}$"

Điều này giúp phát hiện sớm các dữ liệu như:

15-07-2026
2026/07/15
15/07/2026
Bước 4: Parse ngày an toàn

Sau khi vượt qua Regex mới thực hiện:

LocalDate.parse(...)

Ngoài ra, vẫn cần bắt DateTimeParseException vì Regex chỉ kiểm tra hình thức, không đảm bảo ngày thực tế hợp lệ.

Ví dụ:

2026-02-31

đúng cấu trúc Regex nhưng không phải ngày hợp lệ.

Bước 5: Kiểm tra logic nghiệp vụ

Sau khi parse thành công:

if (!start.isBefore(end))

Nếu ngày nhận phòng không trước ngày trả phòng thì trả về thông báo lỗi thay vì throw Exception.

Bước 6: Trả về Response có cấu trúc

Thay vì:

throw new IllegalArgumentException(...)

Tool trả về:

new RoomCheckResponse(
false,
false,
0,
"Ngày nhận phòng phải trước ngày trả phòng."
)

AI có thể đọc message và phản hồi người dùng:

"Ngày nhận phòng phải trước ngày trả phòng. Bạn vui lòng cung cấp lại ngày nhận và ngày trả phòng."

Như vậy Tool không làm gián đoạn hội thoại.

3. Mã nguồn Java sau khi refactor
   package com.example.booking.service;
   String dateRegex = "^\\d{4}-\\d{2}-\\d{2}$";


        if (!checkIn.matches(dateRegex)) {
            return new RoomCheckResponse(
                    false,
                    false,
                    0,
                    "Ngày nhận phòng không đúng định dạng. " +
                    "Vui lòng sử dụng định dạng yyyy-MM-dd."
            );
        }


        if (!checkOut.matches(dateRegex)) {
            return new RoomCheckResponse(
                    false,
                    false,
                    0,
                    "Ngày trả phòng không đúng định dạng. " +
                    "Vui lòng sử dụng định dạng yyyy-MM-dd."
            );
        }


        // 6. Parse ngày an toàn
        LocalDate start;
        LocalDate end;


        try {
            start = LocalDate.parse(checkIn);
            end = LocalDate.parse(checkOut);


        } catch (DateTimeParseException e) {


            return new RoomCheckResponse(
                    false,
                    false,
                    0,
                    "Ngày nhận phòng hoặc ngày trả phòng không hợp lệ. " +
                    "Vui lòng kiểm tra lại ngày tháng."
            );
        }


        // 7. Kiểm tra logic nghiệp vụ
        if (!start.isBefore(end)) {


            return new RoomCheckResponse(
                    false,
                    false,
                    0,
                    "Ngày nhận phòng phải trước ngày trả phòng."
            );
        }


        // 8. Logic kiểm tra phòng giả lập
        boolean isAvailable =
                "Deluxe".equalsIgnoreCase(roomType);


        // 9. Xác định đơn giá phòng
        double pricePerNight = isAvailable ? 1_500_000 : 0;


        // 10. Trả về kết quả thành công
        if (isAvailable) {


            return new RoomCheckResponse(
                    true,
                    true,
                    pricePerNight,
                    "Phòng " + roomType +
                    " còn phòng trống từ " +
                    start + " đến " + end + "."
            );
        }


        return new RoomCheckResponse(
                true,
                false,
                0,
                "Hiện tại không còn phòng " +
                roomType + " trong khoảng thời gian yêu cầu."
        );
    }
}
4. Kết luận

Phiên bản refactor áp dụng nguyên tắc Defensive Programming bằng cách không tin tưởng tuyệt đối dữ liệu do LLM truyền vào.

Luồng xử lý được thiết kế theo thứ tự:

LLM
↓
RoomCheckRequest
↓
Kiểm tra request null
↓
Kiểm tra null / empty
↓
Kiểm tra Regex
↓
Parse LocalDate
↓
Kiểm tra logic ngày
↓
Kiểm tra nghiệp vụ
↓
RoomCheckResponse