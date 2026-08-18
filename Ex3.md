# BÀI 3: Đọc hiểu & Dò lỗi - Lập trình phòng thủ chống ảo tưởng tham số

## 1. Phân tích các lỗi logic và điểm yếu của đoạn mã nguồn

Đoạn mã ban đầu của `BookingService` có chức năng kiểm tra tình trạng phòng trống dựa trên ngày nhận phòng, ngày trả phòng và loại phòng. Tuy nhiên, dưới góc nhìn **Defensive Programming**, phương thức này chưa có cơ chế bảo vệ đầy đủ trước dữ liệu đầu vào không đáng tin cậy từ người dùng hoặc LLM.

### 1.1. Sử dụng nhiều tham số `String` thô

Phương thức ban đầu sử dụng:

```java
public String getRoomAvailability(
    String checkIn,
    String checkOut,
    String roomType
)
```

Cách thiết kế này có một số điểm yếu:

* Không thể hiện rõ cấu trúc nghiệp vụ của request.
* Các tham số đều là `String` nên rất dễ truyền sai giá trị.
* JSON Schema mà AI sử dụng để gọi Tool không được mô tả chặt chẽ.
* Khi số lượng tham số tăng lên, việc quản lý và kiểm tra tính hợp lệ trở nên khó khăn.
* Dễ xảy ra tình trạng AI "ảo tưởng tham số", ví dụ truyền `null`, chuỗi rỗng hoặc ngày sai định dạng.

Giải pháp là đóng gói toàn bộ dữ liệu đầu vào vào một Java `Record`:

```java
public record RoomCheckRequest(
    String checkIn,
    String checkOut,
    String roomType
) {}
```

Cách này giúp biểu diễn rõ ràng cấu trúc request của Tool và thuận lợi hơn cho việc sinh JSON Schema.

---

### 1.2. Không kiểm tra `null` trước khi xử lý dữ liệu

Đoạn code:

```java
LocalDate start = LocalDate.parse(checkIn);
LocalDate end = LocalDate.parse(checkOut);
```

giả định rằng `checkIn` và `checkOut` luôn tồn tại.

Trong thực tế, LLM có thể gọi Tool với:

```text
checkIn = "2026-07-15"
checkOut = null
roomType = "Deluxe"
```

Khi đó:

```java
LocalDate.parse(null);
```

có thể phát sinh exception và làm luồng xử lý Tool bị gián đoạn.

Tương tự, nếu `roomType` là `null`, việc xử lý trực tiếp có thể gây lỗi nếu sử dụng phương thức theo hướng không an toàn.

Vì vậy, dữ liệu phải được kiểm tra trước khi thực hiện bất kỳ thao tác parse hoặc xử lý nghiệp vụ nào.

---

### 1.3. Không kiểm tra định dạng ngày trước khi `parse`

Code hiện tại sử dụng:

```java
LocalDate.parse(checkIn);
```

`LocalDate.parse()` mặc định kỳ vọng định dạng ISO-8601:

```text
yyyy-MM-dd
```

Ví dụ hợp lệ:

```text
2026-07-15
```

Nhưng LLM hoặc người dùng có thể truyền:

```text
15-07-2026
15/07/2026
2026/07/15
July 15, 2026
```

Những giá trị này có thể gây ra `DateTimeParseException`.

Trong lập trình phòng thủ, không nên trực tiếp đưa dữ liệu chưa được kiểm chứng vào API có khả năng phát sinh exception.

Do đó cần kiểm tra Regex trước:

```java
private static final Pattern ISO_DATE_PATTERN =
        Pattern.compile("^\\d{4}-\\d{2}-\\d{2}$");
```

Sau đó mới thực hiện:

```java
LocalDate.parse(value);
```

---

### 1.4. Regex đúng nhưng ngày lịch vẫn có thể không hợp lệ

Chỉ kiểm tra Regex vẫn chưa đủ.

Ví dụ:

```text
2026-02-31
```

chuỗi trên có đúng cấu trúc:

```text
yyyy-MM-dd
```

nhưng ngày `31/02/2026` không tồn tại.

Vì vậy cần thực hiện hai lớp kiểm tra:

1. Regex kiểm tra **định dạng chuỗi**.
2. `LocalDate.parse()` kiểm tra **tính hợp lệ của ngày lịch**.

Nếu quá trình parse không thành công, phương thức phải chuyển lỗi thành `RoomCheckResponse` thay vì để exception thoát ra ngoài.

---

### 1.5. Kiểm tra nghiệp vụ ngày chưa đầy đủ

Code ban đầu chỉ kiểm tra:

```java
if (start.isAfter(end)) {
    throw new IllegalArgumentException(
        "Ngày nhận phòng không thể sau ngày trả phòng."
    );
}
```

Có hai vấn đề.

Thứ nhất, exception được ném trực tiếp ra ngoài Tool.

Thứ hai, điều kiện này vẫn cho phép:

```text
checkIn = 2026-07-15
checkOut = 2026-07-15
```

Trong nghiệp vụ đặt phòng khách sạn, ngày nhận phòng phải **trước** ngày trả phòng. Vì vậy nên kiểm tra:

```java
if (!start.isBefore(end))
```

Điều này loại bỏ cả trường hợp:

```text
checkIn > checkOut
```

và:

```text
checkIn == checkOut
```

---

### 1.6. Ném `IllegalArgumentException` làm gián đoạn Tool

Đây là điểm yếu quan trọng nhất của đoạn code.

Code ban đầu:

```java
throw new IllegalArgumentException(
    "Ngày nhận phòng không thể sau ngày trả phòng."
);
```

Với một Tool được gọi bởi AI Agent, lỗi nghiệp vụ không nhất thiết phải được xem là lỗi hệ thống.

Ví dụ người dùng nói:

> Tôi muốn đặt phòng từ 20/07 đến 15/07.

Đây là **dữ liệu đầu vào không hợp lệ**, không phải lỗi khiến ứng dụng phải crash.

Thay vì ném exception, Tool nên trả về dữ liệu có cấu trúc:

```text
isSuccess = false
isAvailable = false
pricePerNight = 0
message = "Ngày nhận phòng phải trước ngày trả phòng."
```

AI có thể đọc trường `message`, hiểu nguyên nhân và tiếp tục hội thoại để yêu cầu người dùng sửa lại thông tin.

---

### 1.7. Logic kiểm tra phòng hiện tại còn mang tính giả lập

Đoạn code:

```java
boolean isAvailable = "Deluxe".equalsIgnoreCase(roomType);
```

không thực sự kiểm tra database.

Điều này có nghĩa là:

* `Deluxe` luôn được xem là còn phòng.
* Các loại phòng khác luôn được xem là hết phòng.
* Không kiểm tra số lượng phòng.
* Không kiểm tra phòng đã được đặt trong khoảng thời gian yêu cầu.
* Không có giá phòng thực tế.

Trong phạm vi bài tập, có thể giữ logic giả lập để tập trung vào Defensive Programming. Tuy nhiên, trong hệ thống thực tế, phần này phải được thay thế bằng Repository/DAO hoặc Service truy vấn database.

---

## 2. Giải trình giải pháp Validation theo hướng Defensive Programming

Giải pháp refactor được xây dựng theo nguyên tắc:

> **Không tin tưởng dữ liệu đầu vào từ người dùng hoặc LLM. Mọi dữ liệu phải được kiểm tra trước khi xử lý nghiệp vụ.**

Quy trình validation được thực hiện theo thứ tự:

```text
LLM
 ↓
RoomCheckRequest
 ↓
Kiểm tra request null
 ↓
Kiểm tra từng field null/rỗng
 ↓
Kiểm tra Regex ngày
 ↓
Parse LocalDate
 ↓
Kiểm tra ngày nhận phòng < ngày trả phòng
 ↓
Kiểm tra roomType
 ↓
Thực hiện nghiệp vụ
 ↓
RoomCheckResponse
```

### 2.1. Đóng gói request bằng Java Record

Sử dụng:

```java
public record RoomCheckRequest(
    String checkIn,
    String checkOut,
    String roomType
) {}
```

Thay vì:

```java
getRoomAvailability(String checkIn, String checkOut, String roomType)
```

Tool sẽ nhận một object có cấu trúc rõ ràng.

Ví dụ JSON:

```json
{
  "checkIn": "2026-07-15",
  "checkOut": "2026-07-18",
  "roomType": "Deluxe"
}
```

Điều này phù hợp hơn với cơ chế Tool Calling của Spring AI và giúp AI hiểu rõ schema của dữ liệu đầu vào.

---

### 2.2. Đóng gói response bằng Java Record

Kết quả được chuẩn hóa:

```java
public record RoomCheckResponse(
    boolean isSuccess,
    boolean isAvailable,
    BigDecimal pricePerNight,
    String message
) {}
```

Ý nghĩa:

| Trường          | Ý nghĩa                                         |
| --------------- | ----------------------------------------------- |
| `isSuccess`     | Cho biết request có được xử lý hợp lệ hay không |
| `isAvailable`   | Cho biết phòng có còn trống hay không           |
| `pricePerNight` | Đơn giá phòng mỗi đêm                           |
| `message`       | Thông báo chi tiết cho AI/người dùng            |

Việc chuẩn hóa response giúp AI phân biệt rõ:

* **Lỗi dữ liệu đầu vào**
* **Request hợp lệ nhưng hết phòng**
* **Request hợp lệ và còn phòng**

---

### 2.3. Kiểm tra `null` và chuỗi rỗng

Trước khi parse ngày hoặc xử lý loại phòng, cần kiểm tra:

```java
if (request == null)
```

và:

```java
isBlank(request.checkIn())
```

Điều này giúp tránh việc dữ liệu không tồn tại được truyền trực tiếp xuống các API xử lý.

---

### 2.4. Kiểm tra Regex trước khi parse ngày

Sử dụng:

```java
private static final Pattern ISO_DATE_PATTERN =
        Pattern.compile("^\\d{4}-\\d{2}-\\d{2}$");
```

Sau đó:

```java
if (!ISO_DATE_PATTERN.matcher(value).matches()) {
    return null;
}
```

Mục đích là loại bỏ nhanh các chuỗi rõ ràng sai định dạng trước khi đưa vào `LocalDate.parse()`.

---

### 2.5. Bắt lỗi parse trong phạm vi an toàn

Mặc dù đã kiểm tra Regex, vẫn cần bảo vệ bước parse:

```java
try {
    return LocalDate.parse(value);
} catch (DateTimeParseException e) {
    return null;
}
```

Điều này đảm bảo những ngày không tồn tại như:

```text
2026-02-31
```

không làm Tool bị crash.

---

### 2.6. Không ném Exception đối với lỗi nghiệp vụ

Thay vì:

```java
throw new IllegalArgumentException(...);
```

sử dụng:

```java
return new RoomCheckResponse(
    false,
    false,
    BigDecimal.ZERO,
    "Ngày nhận phòng phải trước ngày trả phòng."
);
```

Đây là điểm quan trọng trong kiến trúc AI Agent.

Tool không nên coi mọi dữ liệu sai do người dùng/LLM là lỗi hệ thống. Tool nên trả về **structured result** để Agent có thể tiếp tục xử lý hội thoại.

---

## 3. Mã nguồn Java sau khi refactor

```java
package com.rhotels.booking.service;

import org.springframework.ai.tool.annotation.Tool;
import org.springframework.stereotype.Service;

import java.math.BigDecimal;
import java.time.LocalDate;
import java.time.format.DateTimeParseException;
import java.util.regex.Pattern;

@Service
public class BookingService {

    private static final Pattern ISO_DATE_PATTERN =
            Pattern.compile("^\\d{4}-\\d{2}-\\d{2}$");

    private static final BigDecimal DELUXE_PRICE =
            new BigDecimal("1500000");

    /**
     * Request đầu vào cho Tool kiểm tra phòng.
     * Spring AI có thể sử dụng cấu trúc Record này
     * để xây dựng schema cho Tool Calling.
     */
    public record RoomCheckRequest(
            String checkIn,
            String checkOut,
            String roomType
    ) {
    }

    /**
     * Response chuẩn hóa trả về cho AI Agent.
     */
    public record RoomCheckResponse(
            boolean isSuccess,
            boolean isAvailable,
            BigDecimal pricePerNight,
            String message
    ) {
    }

    @Tool(description = "Kiểm tra phòng trống khách sạn dựa trên ngày nhận phòng, ngày trả phòng và loại phòng")
    public RoomCheckResponse getRoomAvailability(RoomCheckRequest request) {

        // 1. Kiểm tra request tổng thể
        if (request == null) {
            return failureResponse(
                    "Dữ liệu yêu cầu không được để trống. "
                            + "Vui lòng cung cấp ngày nhận phòng, ngày trả phòng "
                            + "và loại phòng."
            );
        }

        // 2. Kiểm tra checkIn
        if (isBlank(request.checkIn())) {
            return failureResponse(
                    "Thiếu ngày nhận phòng (checkIn). "
                            + "Vui lòng cung cấp ngày nhận phòng theo định dạng yyyy-MM-dd."
            );
        }

        // 3. Kiểm tra checkOut
        if (isBlank(request.checkOut())) {
            return failureResponse(
                    "Thiếu ngày trả phòng (checkOut). "
                            + "Vui lòng cung cấp ngày trả phòng theo định dạng yyyy-MM-dd."
            );
        }

        // 4. Kiểm tra roomType
        if (isBlank(request.roomType())) {
            return failureResponse(
                    "Thiếu loại phòng (roomType). "
                            + "Vui lòng cung cấp loại phòng cần kiểm tra."
            );
        }

        // 5. Kiểm tra định dạng ngày bằng Regex
        if (!isValidDateFormat(request.checkIn())) {
            return failureResponse(
                    "Ngày nhận phòng không đúng định dạng. "
                            + "Định dạng hợp lệ là yyyy-MM-dd, ví dụ: 2026-07-15."
            );
        }

        if (!isValidDateFormat(request.checkOut())) {
            return failureResponse(
                    "Ngày trả phòng không đúng định dạng. "
                            + "Định dạng hợp lệ là yyyy-MM-dd, ví dụ: 2026-07-18."
            );
        }

        // 6. Parse ngày một cách an toàn
        LocalDate start = parseDateSafely(request.checkIn());

        if (start == null) {
            return failureResponse(
                    "Ngày nhận phòng không hợp lệ: "
                            + request.checkIn()
                            + ". Vui lòng kiểm tra lại ngày tháng."
            );
        }

        LocalDate end = parseDateSafely(request.checkOut());

        if (end == null) {
            return failureResponse(
                    "Ngày trả phòng không hợp lệ: "
                            + request.checkOut()
                            + ". Vui lòng kiểm tra lại ngày tháng."
            );
        }

        // 7. Kiểm tra nghiệp vụ:
        // Ngày nhận phòng phải trước ngày trả phòng
        if (!start.isBefore(end)) {
            return failureResponse(
                    "Ngày nhận phòng phải trước ngày trả phòng. "
                            + "Vui lòng kiểm tra lại khoảng thời gian đặt phòng."
            );
        }

        // 8. Chuẩn hóa loại phòng
        String normalizedRoomType = request.roomType().trim();

        // 9. Logic giả lập kiểm tra phòng
        boolean isAvailable =
                "Deluxe".equalsIgnoreCase(normalizedRoomType);

        if (!isAvailable) {
            return new RoomCheckResponse(
                    true,
                    false,
                    BigDecimal.ZERO,
                    "Loại phòng "
                            + normalizedRoomType
                            + " hiện không còn phòng trống."
            );
        }

        // 10. Phòng hợp lệ và còn phòng
        return new RoomCheckResponse(
                true,
                true,
                DELUXE_PRICE,
                "Phòng Deluxe còn phòng trống từ "
                        + start
                        + " đến "
                        + end
                        + "."
        );
    }

    /**
     * Kiểm tra chuỗi có null hoặc chỉ chứa khoảng trắng hay không.
     */
    private boolean isBlank(String value) {
        return value == null || value.isBlank();
    }

    /**
     * Kiểm tra định dạng ngày ISO yyyy-MM-dd bằng Regex.
     */
    private boolean isValidDateFormat(String value) {
        return ISO_DATE_PATTERN.matcher(value).matches();
    }

    /**
     * Parse LocalDate một cách an toàn.
     *
     * Không để DateTimeParseException thoát ra ngoài Tool.
     */
    private LocalDate parseDateSafely(String value) {
        try {
            return LocalDate.parse(value);
        } catch (DateTimeParseException ex) {
            return null;
        }
    }

    /**
     * Tạo response lỗi chuẩn hóa.
     *
     * Không throw exception để tránh làm gián đoạn
     * luồng hội thoại của AI Agent.
     */
    private RoomCheckResponse failureResponse(String message) {
        return new RoomCheckResponse(
                false,
                false,
                BigDecimal.ZERO,
                message
        );
    }
}
```

## 4. Một số trường hợp xử lý sau khi refactor

### Trường hợp 1: Thiếu `checkOut`

Request:

```json
{
  "checkIn": "2026-07-15",
  "checkOut": null,
  "roomType": "Deluxe"
}
```

Response:

```json
{
  "isSuccess": false,
  "isAvailable": false,
  "pricePerNight": 0,
  "message": "Thiếu ngày trả phòng (checkOut). Vui lòng cung cấp ngày trả phòng theo định dạng yyyy-MM-dd."
}
```

AI có thể dựa vào `message` để hỏi lại:

> Bạn chưa cung cấp ngày trả phòng. Vui lòng cho tôi biết ngày checkout theo định dạng yyyy-MM-dd.

---

### Trường hợp 2: Sai định dạng ngày

Request:

```json
{
  "checkIn": "15-07-2026",
  "checkOut": "18-07-2026",
  "roomType": "Deluxe"
}
```

Response:

```json
{
  "isSuccess": false,
  "isAvailable": false,
  "pricePerNight": 0,
  "message": "Ngày nhận phòng không đúng định dạng. Định dạng hợp lệ là yyyy-MM-dd, ví dụ: 2026-07-15."
}
```

Tool không bị crash và AI có thể yêu cầu người dùng nhập lại ngày.

---

### Trường hợp 3: Ngày không tồn tại

Request:

```json
{
  "checkIn": "2026-02-31",
  "checkOut": "2026-03-05",
  "roomType": "Deluxe"
}
```

Regex vẫn có thể xác nhận chuỗi có cấu trúc `yyyy-MM-dd`, nhưng `LocalDate.parse()` phát hiện ngày không tồn tại.

Response:

```json
{
  "isSuccess": false,
  "isAvailable": false,
  "pricePerNight": 0,
  "message": "Ngày nhận phòng không hợp lệ: 2026-02-31. Vui lòng kiểm tra lại ngày tháng."
}
```

---

### Trường hợp 4: Ngày nhận phòng sau ngày trả phòng

Request:

```json
{
  "checkIn": "2026-07-20",
  "checkOut": "2026-07-15",
  "roomType": "Deluxe"
}
```

Response:

```json
{
  "isSuccess": false,
  "isAvailable": false,
  "pricePerNight": 0,
  "message": "Ngày nhận phòng phải trước ngày trả phòng. Vui lòng kiểm tra lại khoảng thời gian đặt phòng."
}
```

Không có `IllegalArgumentException` được ném ra.

---

### Trường hợp 5: Dữ liệu hợp lệ và còn phòng

Request:

```json
{
  "checkIn": "2026-07-15",
  "checkOut": "2026-07-18",
  "roomType": "Deluxe"
}
```

Response:

```json
{
  "isSuccess": true,
  "isAvailable": true,
  "pricePerNight": 1500000,
  "message": "Phòng Deluxe còn phòng trống từ 2026-07-15 đến 2026-07-18."
}
```

---

## 5. Kết luận

Đoạn code ban đầu có vấn đề chính là **tin tưởng quá mức vào dữ liệu đầu vào từ LLM và sử dụng Exception như cơ chế xử lý lỗi nghiệp vụ**.

Bản refactor áp dụng Defensive Programming theo các nguyên tắc:

1. **Đóng gói input bằng `RoomCheckRequest Record`** thay cho nhiều tham số `String` rời rạc.
2. **Đóng gói output bằng `RoomCheckResponse Record`** để AI nhận được kết quả có cấu trúc.
3. **Kiểm tra `null` và blank** trước khi xử lý dữ liệu.
4. **Kiểm tra Regex** để xác nhận định dạng ngày `yyyy-MM-dd`.
5. **Parse ngày an toàn**, không để `DateTimeParseException` thoát khỏi Tool.
6. **Kiểm tra nghiệp vụ** bằng điều kiện `checkIn < checkOut`.
7. **Không ném Exception đối với dữ liệu đầu vào không hợp lệ**.
8. **Luôn trả về structured response** với `isSuccess`, `isAvailable`, `pricePerNight` và `message`.
9. Cho phép **AI đọc thông báo lỗi và tiếp tục hội thoại**, yêu cầu người dùng bổ sung hoặc sửa thông tin thay vì làm gián đoạn toàn bộ luồng xử lý.

Như vậy, Tool sau khi refactor không chỉ an toàn hơn trước dữ liệu "ảo tưởng" của LLM mà còn phù hợp hơn với kiến trúc **AI Agent + Tool Calling**, trong đó lỗi dữ liệu đầu vào được xem là một **business validation result** thay vì một **system exception**.
