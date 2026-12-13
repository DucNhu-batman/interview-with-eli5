# Lộ Trình 30 Ngày Tinh Gọn (Value-First): Angular Senior v22 + Java Từ Số 0

> **Triết lý bản tinh gọn**: Không ôm đồm lý thuyết hàn lâm. Chỉ giữ **20% cốt lõi tạo ra 80% giá trị thực tế** cho sản phẩm và buổi phỏng vấn, với nhịp **30–45 phút/ngày** (có ngày đệm thực hành để không bị quá tải).

---

## Phần 1: Mind Map Tinh Gọn — Chỉ Giữ Thứ Tạo Ra Value

```mermaid
flowchart LR
    root["30 Ngày Tinh Gọn: Value-First"]

    root --> FE["Angular Senior v22 (3 Trụ Cốt)"]
    FE --> FE1["Nhanh hơn: OnPush mặc định, Signals, @defer"]
    FE --> FE2["Ít bug hơn: switchMap, exhaustMap, chống leak, httpResource"]
    FE --> FE3["Dễ bảo trì: Standalone, inject, tách State khỏi UI"]

    root --> BE["Java Backend Từ Số 0 (3 Trụ Cốt)"]
    BE --> BE1["OOP tối giản: Đóng gói, Interface, Đa hình và DI"]
    BE --> BE2["Code sạch 3 tầng: Controller - Service - Repository"]
    BE --> BE3["An toàn dữ liệu: Validate Server, Transaction, Chống âm kho & bấm đúp"]

    root --> FS["Phối Hợp FE - BE Tạo Sản Phẩm"]
    FS --> FS1["Phân trang, tránh query lặp và Format lỗi chuẩn"]
    FS --> FS2["Bảo mật gốc: Auth Token, CORS, Hash mật khẩu, SQL tham số hóa"]
```

---

## Phần 2: Kế Hoạch 30 Ngày (30–45 phút/ngày, Nhẹ Nhàng Mà Thực Chiến)

### Tuần 1 (Ngày 1–7): Giữ Chuẩn Angular v22 + Đúng 3 Ý OOP Cốt Lõi
| Ngày | Mảng | Chủ đề tinh gọn | Giá trị thực tế mang lại |
| :--- | :--- | :--- | :--- |
| **Ngày 1** | Angular | Angular v22 cốt lõi (`OnPush` mặc định, `Signals`) | Giảm số lần render thừa, app mượt hơn ngay. |
| **Ngày 2** | Angular | `computed()`, `linkedSignal()`, `effect()` | Phân biệt rõ dữ liệu tự tính với side effect để tránh vòng lặp lỗi. |
| **Ngày 3** | Java (OOP) | **Đóng gói** (`Class` + `private` + hàm kiểm tra) | Bảo vệ dữ liệu nghiệp vụ không bị chỗ khác gán sai (ví dụ số tiền âm). |
| **Ngày 4** | Java (OOP) | **Trừu tượng** (`Interface` làm hợp đồng) | Tách "cái cần làm" khỏi "cách làm", giống hệt `interface` ở TypeScript. |
| **Ngày 5** | Java (OOP) | **Đa hình & DI** (`@Service` + `Interface`) | Dễ đổi cổng thanh toán/dịch vụ mà không phải sửa code đang chạy. |
| **Ngày 6** | Java | Kiểu dữ liệu thực dụng (`List`, `Map`, `Record`/`DTO`) | Chọn đúng cấu trúc để gom và tra cứu dữ liệu gọn, không sai kiểu. |
| **Ngày 7** | Tổng kết | Thực hành + Hỏi đáp SA Tuần 1 | Tự đối chiếu code Angular Service đang viết với Service trong Java. |

### Tuần 2 (Ngày 8–14): Chống Bug Production Ở FE + Hiểu Luồng Request Ở BE
| Ngày | Mảng | Chủ đề tinh gọn | Giá trị thực tế mang lại |
| :--- | :--- | :--- | :--- |
| **Ngày 8** | Angular | RxJS chống race & double-click | Dùng đúng `switchMap` (tìm kiếm) và `exhaustMap` (thanh toán/lưu). |
| **Ngày 9** | Angular | `httpResource` (v22) & chống memory leak | Lấy API gọn bằng Signal hoặc dọn stream bằng `takeUntilDestroyed` / `refCount: true`. |
| **Ngày 10** | Backend | Vòng đời 1 HTTP Request & Status Code | Hiểu request từ Angular đi qua Server → DB và trả đúng mã `200/201/400/401/403/409/500`. |
| **Ngày 11** | Backend | Kiến trúc 3 tầng: Controller – Service – Repository | Tách rõ "lễ tân nhận request" khỏi "luật nghiệp vụ" và "đọc/ghi DB" để dễ sửa & dễ test. |
| **Ngày 12** | Backend | Validate dữ liệu đầu vào ở Server | Tại sao FE kiểm tra rồi BE vẫn phải kiểm tra lại (tránh bypass qua Postman/curl). |
| **Ngày 13** | Angular | `@for track`, `@defer` & Signal Forms (v22) | Giảm tải JS ban đầu, không giật DOM khi render danh sách dài. |
| **Ngày 14** | Tổng kết | Thực hành + Hỏi đáp SA Tuần 2 | Giải bài toán: User bấm nút Đặt hàng 3 lần lúc mạng yếu — FE và BE xử lý gì? |

### Tuần 3 (Ngày 15–21): Kiến Trúc Dễ Bảo Trì + Giữ Dữ Liệu Database Luôn Đúng
| Ngày | Mảng | Chủ đề tinh gọn | Giá trị thực tế mang lại |
| :--- | :--- | :--- | :--- |
| **Ngày 15** | Angular | `Standalone`, `inject()`, Functional Guards | Tổ chức feature gọn nhẹ, chặn quyền truy cập đúng lúc trước khi tải module. |
| **Ngày 16** | Database | Thiết kế bảng & quan hệ (1-N, N-N, Khóa ngoại) | Lưu dữ liệu sạch ngay từ đầu, tránh trùng lặp và lệch số liệu báo cáo. |
| **Ngày 17** | Database | **Transaction** (làm trọn vẹn hoặc hoàn tác) | Tránh lỗi "trừ tiền xong chưa cộng điểm thì server sập". |
| **Ngày 18** | Database | Chống bán âm kho / sửa đè dữ liệu | Tư duy xử lý khi 2 người bấm mua cùng 1 sản phẩm cuối cùng ở cùng thời điểm. |
| **Ngày 19** | Database | Phân trang, Index cơ bản & tránh query trong vòng lặp | Giúp API danh sách chạy vài chục ms thay vì treo 5 giây (tránh lỗi N+1). |
| **Ngày 20** | Angular | Quản lý State thực dụng (Signals vs SignalStore) | Không lạm dụng Redux/NgRx nặng nề khi chỉ cần Service + Signals là đủ. |
| **Ngày 21** | Tổng kết | Thực hành + Hỏi đáp SA Tuần 3 | Thiết kế nhanh DB + API cho một màn hình giỏ hàng/đơn hàng thật. |

### Tuần 4 (Ngày 22–30): Bảo Mật Thực Tế, Hiệu Năng & Luyện Phỏng Vấn SA
| Ngày | Mảng | Chủ đề tinh gọn | Giá trị thực tế mang lại |
| :--- | :--- | :--- | :--- |
| **Ngày 22** | Bảo mật | Auth Flow: Token, Refresh Interceptor & Cookie | Phối hợp Angular `HttpInterceptorFn` với Backend khi token hết hạn giữa chừng. |
| **Ngày 23** | Bảo mật | CORS, XSS (`DomSanitizer`), SQL Injection, Hash mật khẩu | Hiểu để không tạo lỗ hổng chết người và biết sửa lỗi CORS đúng bản chất. |
| **Ngày 24** | Angular | Hiệu năng thực chiến & SSR Hydration cơ bản | Tối ưu ảnh (`NgOptimizedImage`), tránh Hydration Mismatch (`afterNextRender`). |
| **Ngày 25** | Backend | Tách việc nặng chạy nền & Cache đơn giản | Đẩy gửi mail/xuất file ra nền để user không phải quay vòng chờ API. |
| **Ngày 26** | Testing | Test chỗ đáng tiền nhất | Test logic nghiệp vụ ở `Service` (BE) và state/API mock ở Angular (FE). |
| **Ngày 27** | Ghép nối | Luồng hoàn chỉnh 1 tính năng Fullstack | Đi từ giao diện Angular → REST API → Service/Transaction → DB → trả lỗi chuẩn. |
| **Ngày 28** | Mock 1 | Phỏng vấn thử Angular Senior (30 phút) | Tập trung giải thích trade-off, hiệu năng và bug thực tế. |
| **Ngày 29** | Mock 2 | Phỏng vấn thử Tư duy Backend (30 phút) | Tập trung tư duy dữ liệu, tách tầng, an toàn API (không đố cú pháp). |
| **Ngày 30** | Chốt hạ | Rà lại Mind Map & 3 câu chuyện dự án | Chuẩn bị cách trả lời tự tin, thực tế và trung thực về phần Backend đang học. |

---

## Phần 3: 6 Câu Hỏi Tạo Value Hay Gặp Nhất

1. **OOP thực dụng**: Vì sao trong Backend nên giấu field `private` và giao tiếp qua `Interface` thay vì truy cập thẳng dữ liệu?
2. **An toàn dữ liệu**: Tại sao FE validate rồi mà BE vẫn phải validate, và làm sao chống trừ tiền/tồn kho bị âm khi nhiều người bấm cùng lúc?
3. **Hiệu năng API**: Một màn hình Angular tải danh sách chậm 5 giây — bạn kiểm tra những điểm nào ở cả FE lẫn BE?
4. **Phối hợp FE–BE**: Xử lý nút Thanh toán bị bấm đúp và Access Token hết hạn giữa 4 request song song như thế nào?
5. **Transaction**: Thao tác tạo đơn + trừ kho + gửi email nên đặt Transaction ở đâu và tách phần nào ra chạy nền?
6. **Angular v22**: `OnPush` mặc định + Signals mang lại giá trị cụ thể gì cho tốc độ app và số lượng bug UI?
