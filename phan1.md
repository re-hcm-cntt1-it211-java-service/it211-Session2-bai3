Phần 1 - Phân tích logic 
1. Vai trò của HTTP Status Codes trong REST API

HTTP Status Code giống “đèn tín hiệu giao thông” giữa:

client
server

Nó giúp client biết:

Status	Ý nghĩa
200 OK	thành công
201 Created	tạo mới thành công
204 No Content	xóa thành công
404 Not Found	không tìm thấy
400 Bad Request	dữ liệu request sai
500 Internal Server Error	lỗi server
Vì sao Status Code quan trọng?

Giả sử client gọi:

GET /api/items/100
Nếu API trả đúng:
404 Not Found

Frontend biết ngay:

"Item không tồn tại"

và có thể:

hiện popup lỗi
redirect
disable button
Nhưng nếu trả null

Ví dụ:

null

hoặc:

{}

Client sẽ mơ hồ:

- Item không tồn tại?
- Server lỗi?
- JSON parse lỗi?
- Database rỗng?

=> rất khó xử lý logic.

REST API mạnh ở “semantic” 📡

Không chỉ trả data.

Nó còn trả:

trạng thái
ý nghĩa
kết quả thao tác

thông qua HTTP Status.

Vì sao ResponseEntity quan trọng? ⚙️

ResponseEntity cho phép kiểm soát:

body
status code
header

Ví dụ:

return ResponseEntity.notFound().build();

Spring sẽ trả:

404 Not Found
2. Content Negotiation là gì?

Là cơ chế:

Client chọn định dạng dữ liệu muốn nhận.

Ví dụ client gửi header:

Accept: application/json

=> server trả JSON.

Hoặc:

Accept: application/xml

=> server trả XML.

JSON response
{
"id":1,
"name":"Milk"
}
XML response
<Item>
<id>1</id>
<name>Milk</name>
</Item>
Vì sao cần Jackson Dataformat XML?

Mặc định Spring Boot chỉ có:

Jackson JSON

để convert:

Java Object ↔ JSON

Muốn hỗ trợ XML phải thêm:

jackson-dataformat-xml

Nó giống việc “cài thêm bộ phiên dịch XML”

Nếu không có dependency XML

Client gửi:

Accept: application/xml

=> Spring không biết convert sang XML.

Có thể lỗi:

406 Not Acceptable