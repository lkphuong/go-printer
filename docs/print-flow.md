# Luồng in: từ API đến khi in ra trên Windows

Tài liệu mô tả đường đi của một lệnh in, từ lúc phần mềm bán hàng gọi `POST /api/v1/printers/jobs` cho tới khi dữ liệu được Windows Print Spooler giao cho máy in.

## 1. Sơ đồ tổng quan

```
Client (POS)
   |  POST /api/v1/printers/jobs  (multipart: file, printer, copies; header API-Key)
   v
[Gin router :9099]
   |  CORS -> ValidateAPIKey
   v
PrintHandler.JobPrint            (internal/handlers/print.go)
   |  parse form, validate file + printer, copies mặc định "1"
   v
PrintService.JobPrint            (internal/services/print.go)
   |  kiểm tra SpoolerAvailable, lưu file vào uploads/
   v
PrintFileQueued -> printQueue    (chan 1000, internal/utils/print.go)
   |  trả HTTP 200 ngay (job mới chỉ được xếp hàng)
   v
Print worker (goroutine duy nhất, tuần tự từng job)
   |  processPrintRequest: retry nếu lỗi retryable
   v
printFile
   |  giải mã JPEG -> resize về tối đa 576 dot -> bitmap 1 bit -> lệnh ESC/POS
   v
printViaSpooler                  (internal/utils/print_spooler_windows.go)
   |  OpenPrinter -> ghép payload (+ feed + cut) -> dump .bin
   |  với mỗi bản: StartDocPrinter(RAW) -> StartPagePrinter -> WritePrinter
   v
Windows Print Spooler -> driver máy in -> máy in nhiệt
```

## 2. Chi tiết từng bước

### 2.1. Nhận request (HTTP)

- Server lắng nghe cổng `:9099` (`App.Run`).
- Route: `POST /api/v1/printers/jobs`, đăng ký trong `routers.SetupPrintRoutes`.
- Middleware `ValidateAPIKey` đọc header `API-Key`:
  - thiếu key: `401`, mã lỗi `api_key_failed`;
  - sai key: `403`, mã lỗi `api_key_failed`.

### 2.2. Handler: kiểm tra đầu vào

`PrintHandler.JobPrint` đọc multipart form với các trường:

| Trường    | Bắt buộc | Ghi chú                                              |
|-----------|----------|------------------------------------------------------|
| `file`    | Có       | Ảnh JPEG; chỉ file đầu tiên được dùng                |
| `printer` | Có       | Tên máy in đã cài trên Windows, đúng y hệt           |
| `copies`  | Không    | Số bản in, mặc định `1`                              |

Lỗi trả về `400`: `form_parse_failed`, `no_files_uploaded`, `no_printer`.

### 2.3. Service: lưu file và xếp hàng

`PrintService.JobPrint`:

1. Nếu build không phải Windows (`SpoolerAvailable() == false`) thì trả lỗi `print_not_found` ngay.
2. Lưu file vào `uploads/<yyyymmddhhmmss>_<8 byte hex ngẫu nhiên>_<tên file gốc>` (`newTempUploadPath`). Phần timestamp và hậu tố ngẫu nhiên giúp hai job không bao giờ trùng tên.
3. Gọi `PrintFileQueued`, đẩy `PrintRequest{Printer, FilePath, Copies}` vào `printQueue`.
   - Hàng đợi có sức chứa 1000 và đẩy không chặn (non-blocking). Hàng đợi đầy thì trả lỗi `queue_full`.
4. Ghi log `queued` và trả HTTP `200`.

Lưu ý: `200` chỉ có nghĩa là job đã vào hàng đợi, không có nghĩa là đã in xong. Kết quả in cuối cùng chỉ có trong log.

### 2.4. Worker: lấy job ra xử lý

- `startPrintWorker` chạy trong `init()` của package `utils`, tạo đúng một goroutine đọc `printQueue`, nên các job được in tuần tự theo thứ tự vào hàng đợi.
- Mỗi job được bọc `recover()`: panic ở một job được ghi log (`unknown_error`, `500`) và worker tiếp tục job kế tiếp.
- `processPrintRequest` gọi `printFile` và xử lý kết quả:

| Kết quả của `printFile`          | Hành vi                                                                              |
|----------------------------------|---------------------------------------------------------------------------------------|
| Thành công                       | Log `ok` (`200`)                                                                      |
| Lỗi thường (không retryable)     | Log lỗi (`500`), dừng, không thử lại                                                  |
| Lỗi `retryablePrintError`        | Chờ 30 giây rồi thử lại, tối đa 5 phút; hết hạn thì log `print_failed`, xoá file tạm |

Thực tế hiện nay `printViaSpooler` cố ý không bọc lỗi thành retryable: khi đã giao lệnh cho Spooler thì lỗi sau đó thuộc về Windows/driver, service không tự lặp lại.

### 2.5. Chuyển ảnh thành lệnh in (`printFile`)

1. Chuẩn hóa `copies`: nếu rỗng, không phải số, hoặc nhỏ hơn 1 thì dùng `1`.
2. Từ chối nếu thiếu tên máy in.
3. Mở file trong `uploads/` và giải mã bằng `image.Decode` (chỉ đăng ký decoder JPEG).
4. `printImageCommand` dựng lệnh ESC/POS `GS v 0`:
   - Nếu chiều rộng lớn hơn `576` dot (`MaxPrinterDots`), resize theo tỉ lệ bằng nearest-neighbor.
   - Mỗi pixel đổi sang thang xám (`0.299R + 0.587G + 0.114B`); nhỏ hơn ngưỡng `32768` thì là điểm đen.
   - Gói 8 pixel vào 1 byte (bit cao là pixel bên trái), header gồm `1D 76 30 00 xL xH yL yH`.
5. Gọi `printViaSpooler`.

### 2.6. Gửi qua Windows Print Spooler

`printViaSpooler` (chỉ có trong build Windows, qua `winspool.drv`):

1. `OpenPrinterW` bằng tên máy in. Windows tự tìm máy in và driver, không cần IP hay socket TCP.
2. Ghép payload: lệnh ảnh + `0A 0A 0A 0A` (feed giấy) + `1D 56 00` (cắt giấy).
3. `dumpPrinterPayload` lưu nguyên payload vào `uploads/spool-dumps/<tên file>.bin` để đối chiếu với file `.SPL` của Spooler. Lỗi lưu dump chỉ được log, không làm hỏng job.
4. Với mỗi bản (`numCopies`), `writeSpoolerDocument` thực hiện:
   - `StartDocPrinterW` với datatype `RAW`, tên document `go-printer copy i/n`;
   - `StartPagePrinter`;
   - `WritePrinter`, kiểm tra số byte ghi bằng đúng độ dài payload;
   - `EndPagePrinter`, `EndDocPrinter` (qua `defer`).
5. Nghỉ 500 ms giữa hai bản.
6. `ClosePrinter` (qua `defer`).

Sau bước `EndDocPrinter`, Spooler xếp job vào hàng đợi của Windows, driver chờ máy in rảnh và truyền dữ liệu RAW tới thiết bị. Từ đây việc chờ, offline, hết giấy do Windows và máy in xử lý.

## 3. Các mã lỗi theo giai đoạn

| Giai đoạn          | Mã                                              | Nơi nhận biết           |
|--------------------|-------------------------------------------------|-------------------------|
| Xác thực           | `api_key_failed`                                | Response `401` / `403`  |
| Validate request   | `form_parse_failed`, `no_files_uploaded`, `no_printer` | Response `400`   |
| Lưu file / xếp hàng| `save_file_failed`, `read_file_failed`, `queue_full`, `print_not_found` | Response `400` |
| Xử lý ảnh          | `read_file_failed`, `print_failed`              | Log (sau khi đã trả 200)|
| Spooler            | `print_failed` (OpenPrinter / StartDoc / WritePrinter) | Log               |

## 4. Dọn dẹp

- File trong `uploads/` (kể cả `spool-dumps/`) bị xoá hàng loạt bởi `cleanupFolder`, chạy mỗi giờ nhưng chỉ thực thi trong khung 5:00 đến 6:59.
- Log file quá 14 ngày bị xoá cùng lượt dọn dẹp.
- File tạm của job hết hạn retry bị xoá ngay trong `processPrintRequest`.

## 5. Gỡ lỗi nhanh khi in sai

1. Kiểm tra log (`logs/app.log`) xem job có tới bước `ok` hay `print_failed`.
2. So sánh `uploads/spool-dumps/<job>.bin` với file `.SPL` trong thư mục spooler của Windows (`fc /b`): giống nhau nghĩa là service đã gửi đúng, lỗi nằm ở driver hoặc máy in.
3. Xem ảnh gốc cùng tên trong `uploads/` để loại trừ lỗi ảnh đầu vào.
