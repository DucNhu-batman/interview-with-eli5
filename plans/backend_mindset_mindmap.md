# Mind Map: Tư Duy Để Code Được Backend (Từ Số 0 Cho Dev Angular)

> **Cầu nối nhanh**: Khi viết Angular, bạn tập trung vào *màn hình đang hiện gì cho 1 người dùng*. Khi viết Backend, bạn chuyển sang *bảo vệ dữ liệu đúng, an toàn và chịu tải cho hàng nghìn người dùng gọi lên cùng lúc*.

```mermaid
flowchart LR
    root["Mindset Code Backend (Từ Số 0)"]

    root --> P1["1. Khác biệt cốt lõi FE vs BE"]
    P1 --> P1a["FE phục vụ 1 user mỗi tab; BE phục vụ hàng nghìn user cùng lúc"]
    P1 --> P1b["FE lỗi chỉ reload; BE lỗi là sai tiền và hỏng dữ liệu thật"]
    P1 --> P1c["Không bao giờ tin dữ liệu từ Browser hay Postman gửi lên"]
    P1 --> P1d["Server nên Stateless; trạng thái lưu ở Database hoặc Redis"]

    root --> P2["2. Tư duy OOP để tổ chức code"]
    P2 --> P2a["Class là bản thiết kế; Object là thực thể chứa dữ liệu và hàm"]
    P2 --> P2b["Đóng gói: giữ field private, chỉ sửa qua hàm có kiểm tra"]
    P2 --> P2c["Interface là bản hợp đồng giống hệt TypeScript interface"]
    P2 --> P2d["DI trong Spring giống hệt cơ chế @Injectable của Angular"]

    root --> P3["3. Luồng 1 Request qua 3 tầng code"]
    P3 --> P3a["Controller: nhận HTTP, validate input, trả Status Code"]
    P3 --> P3b["Service: chứa toàn bộ logic nghiệp vụ và Transaction"]
    P3 --> P3c["Repository: chỉ làm nhiệm vụ đọc và ghi Database"]
    P3 --> P3d["Dùng DTO tách khỏi Entity để không lộ dữ liệu nhạy cảm"]

    root --> P4["4. Tư duy Dữ liệu & Database"]
    P4 --> P4a["Thiết kế bảng trước khi viết API: 1-N, N-N, Khóa ngoại"]
    P4 --> P4b["Transaction: làm trọn vẹn cả cụm hoặc Rollback toàn bộ"]
    P4 --> P4c["Index tăng tốc đọc nhưng làm chậm ghi nên đánh có chọn lọc"]
    P4 --> P4d["Tránh N+1 query: không gọi Database bên trong vòng lặp for"]

    root --> P5["5. Tư duy Phòng thủ & Concurrency"]
    P5 --> P5a["Nhiều người mua cùng lúc: dùng Lock hoặc Update điều kiện"]
    P5 --> P5b["Chống bấm thanh toán lặp: dùng Idempotency Key"]
    P5 --> P5c["Bảo mật gốc: Hash mật khẩu, SQL tham số hóa, Check quyền từng API"]
    P5 --> P5d["Bắt lỗi tập trung: Global Exception Handler và Log có ngữ cảnh"]

    root --> P6["6. Tư duy Hiệu năng & Mở rộng"]
    P6 --> P6a["Việc nặng như gửi mail hay xuất file đẩy ra Queue chạy nền"]
    P6 --> P6b["Dữ liệu đọc nhiều ít đổi đưa vào Cache Redis kèm TTL"]
    P6 --> P6c["Danh sách dài luôn phân trang, tuyệt đối không trả cả bảng"]
    P6 --> P6d["Logging gắn Request ID để truy vết lỗi nhanh trên Production"]
```

---

## Tóm Tắt 5 Nguyên Tắc Vàng Khi Bắt Tay Vào Code Backend Đầu Tiên

1. **Thiết kế dữ liệu trước, viết API sau**: Xác định xem hệ thống lưu những bảng/thực thể nào và quan hệ giữa chúng ra sao trước khi nghĩ tới Controller.
2. **Đừng nhét nghiệp vụ vào Controller hay SQL**: Controller chỉ làm "lễ tân" kiểm tra đầu vào; toàn bộ luật chơi nằm gọn ở Service để dễ test và tái sử dụng.
3. **Luôn nghĩ tới kịch bản xấu nhất (Edge Case)**: Mạng rớt giữa chừng, người dùng bấm 2 lần liên tiếp, 2 người cùng sửa 1 dòng dữ liệu, hoặc hacker gửi JSON sai kiểu/thiếu quyền.
4. **Liên hệ thẳng từ Angular sang Java/Spring**:
   - `Angular Component / Service` $\leftrightarrow$ `Spring Controller / Service`
   - `@Injectable({ providedIn: 'root' })` $\leftrightarrow$ `@Service` / Spring Bean (IoC Container)
   - `HttpInterceptorFn` $\leftrightarrow$ `Spring Security Filter` / Interceptor
   - `DTO / Interface` $\leftrightarrow$ Java `record` / `class` + Bean Validation (`@NotBlank`, `@Positive`)
5. **Tách việc nặng khỏi luồng chính**: API chỉ nên làm phần việc cần kết quả ngay để trả HTTP response nhanh; gửi email, xử lý ảnh, tạo báo cáo lớn đẩy sang background job/queue.
