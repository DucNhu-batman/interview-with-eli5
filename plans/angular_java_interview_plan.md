# Lộ Trình 30 Ngày: Angular Senior (v22) + Java Backend Từ Số 0

> **Định hướng thực tế theo xuất phát điểm**:
> - **Frontend — Angular Senior (v22.3.3)**: Đi sâu kiến trúc, reactivity (`Signals`, `OnPush` mặc định), RxJS, hiệu năng & trả lời chuẩn Senior.
> - **Backend — Java từ con số 0 (chưa biết OOP)**: Học từ gốc rễ **OOP → tư duy luồng Request/Database → Spring Boot vừa đủ dùng**, **tập trung câu hỏi tư duy giải quyết vấn đề** (tại sao thiết kế vậy, xử lý tình huống gì), không học vẹt cú pháp hay nhồi chi tiết nội bộ quá sâu.
> - **Nhịp học**: **45–60 phút/ngày trong 30 ngày** (chia đều giữa giữ phong độ Angular Senior và xây gốc Backend bằng tư duy).

---

## Phần 1: Mind Map Lộ Trình (Angular Senior + Backend Tư Duy Từ Gốc)

```mermaid
flowchart LR
    root["Lộ trình 30 ngày: Angular Senior + Java Từ Số 0"]

    root --> FE["Mũi nhọn 1: Angular Senior v22"]
    FE --> FE1["Reactivity: Signals, OnPush mặc định, Zoneless"]
    FE --> FE2["Async: httpResource, RxJS Mapping & Memory Leak"]
    FE --> FE3["Kiến trúc & Perf: DI Tree, @defer, SSR Hydration"]

    root --> BE0["Gốc rễ Backend: Bắt đầu từ số 0"]
    BE0 --> BE0a["OOP nền tảng: Class, Object & 4 tính chất"]
    BE0 --> BE0b["Đối chiếu TypeScript/Angular sang Java"]
    BE0 --> BE0c["Luồng Web: Browser -> API -> Service -> DB"]

    root --> BE1["Backend Thực Chiến (Spring Boot & Data)"]
    BE1 --> BE1a["REST API, JSON, Status Code & Validation"]
    BE1 --> BE1b["Database: Bảng, Quan hệ, Transaction, Index"]
    BE1 --> BE1c["Auth & Bảo mật: JWT, Cookie, CORS, SQLi"]

    root --> MIND["Tư duy Phỏng vấn Backend"]
    MIND --> M1["Tại sao tách 3 tầng Controller-Service-Repo?"]
    MIND --> M2["Chống double-click, sửa đè dữ liệu & lỗi mạng"]
    MIND --> M3["Phân chia trách nhiệm giữa Frontend vs Backend"]
```

---

## Phần 2: Kế Hoạch Chi Tiết 30 Ngày (Từ Gốc OOP Đến Tư Duy Hệ Thống)

### Tuần 1 (Ngày 1–7): Giữ Nhịp Angular v22 + Làm Quen OOP Từ Số 0
> **Mẹo bắc cầu**: Thực tế khi code `Service`, `Component`, `interface` trong Angular/TypeScript là bạn đã chạm vào OOP rồi — tuần này chỉ gọi đúng tên bản chất và viết lại bằng tư duy Java.

| Ngày | Mảng | Chủ đề | Tư duy cốt lõi cần nắm |
| :--- | :--- | :--- | :--- |
| **Ngày 1** | Angular | Bức tranh Angular v22 | `OnPush` mặc định vs `Eager`, `signal()`, `computed()`, `linkedSignal()`. |
| **Ngày 2** | Java (Số 0) | Tư duy Class & Object | Class là "bản thiết kế", Object là "căn nhà thật"; biến (state) + hàm (behavior); constructor là gì. |
| **Ngày 3** | Java (Số 0) | 4 tính chất OOP (Phần 1) | **Đóng gói** (`private` + getter/setter để bảo vệ dữ liệu khỏi sửa bậy) & **Kế thừa** (tái sử dụng có kiểm soát). |
| **Ngày 4** | Java (Số 0) | 4 tính chất OOP (Phần 2) | **Trừu tượng** (`interface` làm bản hợp đồng giữa các module) & **Đa hình** (cùng 1 lệnh gọi, nhiều cách xử lý — liên hệ trực tiếp `DI` của Angular!). |
| **Ngày 5** | Angular | Signal APIs & Zoneless | `input()`, `output()`, `model()`, cơ chế Change Detection không cần Zone.js. |
| **Ngày 6** | Java (Số 0) | Kiểu dữ liệu & Collections cơ bản | Tại sao Java ép kiểu chặt (`List`, `Map`, `Set`); khi nào dùng `List` (danh sách có thứ tự) vs `Map` (tra cứu nhanh theo key) vs `Set` (không trùng). |
| **Ngày 7** | Tổng kết | Hỏi đáp tư duy Tuần 1 | SA hỏi xoáy: *"Tại sao Angular/Java đều dùng Interface + Dependency Injection thay vì `new` trực tiếp mọi chỗ?"* |

---

### Tuần 2 (Ngày 8–14): Angular Async/RxJS + Tư Duy Cách Backend Vận Hành
| Ngày | Mảng | Chủ đề | Tư duy cốt lõi cần nắm |
| :--- | :--- | :--- | :--- |
| **Ngày 8** | Angular | Control Flow & Signal Forms | `@for` với `track`, `@switch`, Signal Forms (v22 stable) vs Reactive Forms. |
| **Ngày 9** | Backend (Gốc) | Một HTTP Request đi đâu về đâu? | Client (Angular) → DNS/HTTP → Server (Spring Boot) → Database → trả JSON & HTTP Status Code (200/201/400/401/403/404/409/500). |
| **Ngày 10** | Backend (Gốc) | Kiến trúc 3 tầng (Layered) | **Controller** (đón & validate đầu vào) → **Service** (nghiệp vụ) → **Repository** (nói chuyện DB). Tại sao không viết hết SQL trong Controller? |
| **Ngày 11** | Angular | RxJS Mapping & `httpResource` | `switchMap`, `exhaustMap`, `concatMap`, `mergeMap` và khi nào dùng `httpResource` (v22). |
| **Ngày 12** | Backend (Gốc) | Spring Boot cơ bản bằng tư duy DI | Spring IoC Container & Bean thực chất giống hệt hệ thống `@Injectable({ providedIn: 'root' })` của Angular! |
| **Ngày 13** | Backend (Gốc) | Thiết kế REST API chuẩn tư duy | Đặt tên resource, phân biệt `GET`/`POST`/`PUT`/`PATCH`/`DELETE`, thiết kế phân trang (pagination) và format lỗi trả về cho Angular dễ bắt. |
| **Ngày 14** | Tổng kết | Hỏi đáp tư duy Tuần 2 | SA hỏi: *"Khi user nhấn nút Lưu ở Angular, làm sao phân chia trách nhiệm validate giữa Angular và Backend?"* |

---

### Tuần 3 (Ngày 15–21): Angular Kiến Trúc + Database & Tư Duy Dữ Liệu
| Ngày | Mảng | Chủ đề | Tư duy cốt lõi cần nắm |
| :--- | :--- | :--- | :--- |
| **Ngày 15** | Angular | DI Hierarchy & Routing | `ElementInjector` vs `EnvironmentInjector`, `inject()`, Functional Guards (`CanActivateFn`, `CanMatchFn`). |
| **Ngày 16** | Database (Gốc) | Tư duy Database Quan hệ (SQL) | Bảng, Primary Key, Foreign Key, quan hệ 1-1 / 1-N / N-N; chuẩn hóa dữ liệu để không bị trùng lặp và lệch số liệu. |
| **Ngày 17** | Database (Gốc) | Index là gì theo tư duy thực tế? | Index giống "mục lục sách": giúp tìm `WHERE` nhanh, nhưng đánh quá nhiều index làm `INSERT/UPDATE` chậm đi — trade-off thế nào? |
| **Ngày 18** | Backend | **Transaction (ACID)** | Bài toán chuyển tiền A → B: trừ tiền A xong mất điện chưa cộng B thì sao? Tư duy `@Transactional` (làm trọn vẹn hoặc hoàn tác tất cả). |
| **Ngày 19** | Angular | `HttpInterceptorFn`, State & Leak | `shareReplay({ bufferSize: 1, refCount: true })`, refresh token interceptor, chọn Signals vs SignalStore vs NgRx. |
| **Ngày 20** | Backend | Vấn đề hay gặp khi gọi DB | Hiểu bằng tư duy bài toán **N+1 query** (vào 1 trang danh sách 50 đơn hàng mà bắn 51 câu SQL!) và cách gộp query. |
| **Ngày 21** | Tổng kết | Hỏi đáp tư duy Tuần 3 | SA hỏi: *"Hai người cùng bấm đặt mua chiếc áo cuối cùng trong kho lúc 12:00:00 — làm sao Backend không bán âm kho?"* |

---

### Tuần 4 (Ngày 22–30): Bảo Mật, Hiệu Năng, Fullstack Mindset & Mock Interview
| Ngày | Mảng | Chủ đề | Tư duy cốt lõi cần nắm |
| :--- | :--- | :--- | :--- |
| **Ngày 22** | Angular | Performance & `@defer` | Giảm bundle với `@defer`, Virtual Scroll, `NgOptimizedImage`, tối ưu LCP/INP/CLS. |
| **Ngày 23** | Angular | SSR, Hydration & `Angular Aria` | Incremental Hydration, Event Replay, tránh Hydration Mismatch (`afterNextRender`). |
| **Ngày 24** | Bảo mật | Xác thực & Phân quyền (AuthN vs AuthZ) | Session/Cookie vs JWT Token, tại sao không lưu mật khẩu dạng plain text (Hashing/Salt), CORS là gì (tại sao Postman gọi được mà Angular bị chặn?). |
| **Ngày 25** | Tư duy BE | Bảo vệ API & Chống lỗi sản phẩm | SQL Injection (tại sao nối chuỗi SQL bị hack), Rate Limiting, Idempotency (bấm thanh toán 2 lần không bị trừ tiền 2 lần). |
| **Ngày 26** | Tư duy BE | Caching & Bất đồng bộ (Queue) | Khi nào dữ liệu đọc nhiều ít đổi nên cache (Redis)? Khi nào việc nặng (gửi email, xuất PDF) nên đẩy ra chạy nền thay vì bắt Angular chờ? |
| **Ngày 27** | Testing | Tư duy kiểm thử Fullstack | Angular test UI/Signals/HTTP mock; Backend tách unit test nghiệp vụ (Service) khỏi test DB/API; hiểu kim tự tháp test. |
| **Ngày 28** | Ghép bức tranh | System Design Fullstack Cơ Bản | Thiết kế luồng hoàn chỉnh 1 tính năng thực tế (ví dụ: Hệ thống đặt lịch / quản lý đơn hàng) từ màn hình Angular → API Backend → Database. |
| **Ngày 29** | Mock Test | Phỏng vấn thử với SA (2 phần) | Phần 1: Hỏi xoáy Angular Senior. Phần 2: Hỏi tư duy Backend & Fullstack (không đố mẹo cú pháp Java). |
| **Ngày 30** | Chốt lại | Tổng duyệt Mind Map & Cách trả lời | Cách ứng xử thông minh khi gặp câu Backend chưa biết sâu: nói đúng phần tư duy/nguyên lý + liên hệ kinh nghiệm phối hợp với team Backend. |

---

## Phần 3: Bộ 10 Câu Hỏi Tư Duy Phỏng Vấn (Angular Senior + Backend Gốc Rễ)

> **Nguyên tắc trả lời cho câu hỏi Backend khi mới học**: Luôn đi từ **bài toán người dùng/dữ liệu → rủi ro nếu làm ngây thơ → giải pháp tư duy → trade-off**, không cần thuộc lòng tên class phức tạp.

1. **Tư duy OOP**: OOP giải quyết vấn đề gì trong dự án lớn? Hãy ví dụ một `interface` + `DI` mà bạn đã dùng trong Angular và giải thích nó giống nguyên lý nào trong OOP.
2. **Tư duy phân lớp**: Vì sao Backend chia thành Controller – Service – Repository thay vì viết tất cả vào 1 file cho nhanh?
3. **Validation FE vs BE**: Angular đã validate form kỹ rồi, tại sao Backend vẫn bắt buộc phải validate lại lần nữa?
4. **Concurrency & Kho hàng**: Có 1 sản phẩm tồn kho, 2 request từ 2 trình duyệt Angular bắn lên cùng mili-giây để mua — làm sao tránh bán thành `-1`?
5. **Double Submit**: Người dùng mạng chập chờn bấm nút "Thanh toán" 3 lần — phía Angular xử lý gì và phía Backend xử lý gì để không thu tiền 3 lần?
6. **Transaction**: Một thao tác tạo đơn hàng cần: (1) lưu đơn, (2) trừ tồn kho, (3) gửi email xác nhận. Bước nào nên nằm trong Database Transaction, bước nào nên tách ra chạy nền, tại sao?
7. **Hiệu năng API chậm**: Trang danh sách của Angular gọi 1 API Backend mất 5 giây mới trả về — bạn nghĩ tới những nguyên nhân gì từ góc nhìn Fullstack (Network, Query N+1, thiếu Index, payload quá nặng, thiếu phân trang)?
8. **CORS & Security**: Vì sao gọi API từ Postman thì chạy ngon nhưng gọi từ Angular trên trình duyệt lại báo lỗi CORS? Lỗi đó là lỗi ở trình duyệt hay ở Server?
9. **Auth Token**: Khi Access Token hết hạn đúng lúc trang Angular đang gọi song song 4 API, điều gì xảy ra nếu không xử lý khéo và bạn phối hợp FE–BE thế nào?
10. **Angular Senior v22**: Vì sao Angular v22 đổi mặc định sang `OnPush`, và bạn sẽ giải thích lợi ích của Signals + Zoneless cho một bạn Backend như thế nào?
