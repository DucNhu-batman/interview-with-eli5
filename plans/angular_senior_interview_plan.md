# Lộ Trình Ôn Phỏng Vấn Angular Senior 30 Ngày & Mind Map (Angular v22)

> **Mốc phiên bản**: Theo [angular.dev](https://angular.dev), bản Active mới nhất hiện tại là **Angular v22 (v22.3.3)** (Active đến 06/2027, LTS đến 06/2028); **v21** là LTS; từ **v20** trở về trước đã hết hỗ trợ.

---

## Phần 1: Mind Map Kiến Thức Angular Senior (v22)

```mermaid
flowchart LR
    root["Angular Senior v22"]

    root --> B1["1. Reactivity & Core"]
    B1 --> B1a["Signals: signal, computed, linkedSignal, effect"]
    B1 --> B1b["Signal APIs: input, output, model, viewChild"]
    B1 --> B1c["OnPush mặc định từ v22 vs Eager"]
    B1 --> B1d["Zoneless & Change Detection Cycle"]

    root --> B2["2. Async & RxJS Interop"]
    B2 --> B2a["resource & httpResource - v22 Stable"]
    B2 --> B2b["toSignal & toObservable Interop"]
    B2 --> B2c["switchMap, exhaustMap, concatMap, mergeMap"]
    B2 --> B2d["catchError, retry, shareReplay & Leak"]

    root --> B3["3. Kiến trúc, DI & Routing"]
    B3 --> B3a["ElementInjector vs EnvironmentInjector"]
    B3 --> B3b["inject, InjectionToken & Multi-providers"]
    B3 --> B3c["Standalone, Lazy Routes & Functional Guards"]
    B3 --> B3d["HttpInterceptorFn & NgRx SignalStore"]

    root --> B4["4. Forms, Template & A11y"]
    B4 --> B4a["Signal Forms - v22 Stable vs Reactive Forms"]
    B4 --> B4b["ControlValueAccessor & Custom Validators"]
    B4 --> B4c["Control Flow: @if, @for track, @switch"]
    B4 --> B4d["Angular Aria - v22 Stable & i18n"]

    root --> B5["5. Performance & SSR"]
    B5 --> B5a["@defer Views & Bundle Budgeting"]
    B5 --> B5b["Virtual Scroll, NgOptimizedImage, Core Web Vitals"]
    B5 --> B5c["Non-destructive & Incremental Hydration"]
    B5 --> B5d["Event Replay & Tránh Hydration Mismatch"]

    root --> B6["6. Quality, Security & Design"]
    B6 --> B6a["Testing Signals, HttpTestingController"]
    B6 --> B6b["XSS, DomSanitizer, CSP & Error Handling"]
    B6 --> B6c["Nx Monorepo & Microfrontends"]
    B6 --> B6d["Chiến lược Migrate Legacy lên v22"]
```

---

## Phần 2: Kế Hoạch Ôn Tập Chi Tiết 30 Ngày (1–2 giờ/ngày)

### Tuần 1 (Ngày 1–7): Core Reactivity, Signals & Change Detection v22
| Ngày | Chủ đề trọng tâm | Mục tiêu & Thực hành |
| :--- | :--- | :--- |
| **Ngày 1** | Toàn cảnh Angular v22 | Nắm vòng đời phiên bản (v22 Active, v21 LTS), điểm mới v22 (`OnPush` default, Signal Forms, `resource`/`httpResource`, Angular Aria, Build with AI). |
| **Ngày 2** | `signal` & `computed` | Hiểu đồ thị phụ thuộc (dependency graph), cơ chế lazy evaluation và memoization của `computed`. |
| **Ngày 3** | `linkedSignal` & `effect` | Phân biệt state dẫn xuất (ưu tiên `computed`/`linkedSignal`) với side effect (`effect`); tránh vòng lặp vô hạn và đồng bộ state bằng `effect`. |
| **Ngày 4** | Signal Component APIs | Thành thạo `input()`, `input.required()`, `output()`, `model()`, `viewChild()`, `contentChild()` và chuyển đổi từ `@Input`/`@ViewChild`. |
| **Ngày 5** | Change Detection & Zoneless | So sánh Zone.js (`Eager`) vs `OnPush` mặc định (v22) vs Zoneless; nắm 4 điều kiện kích hoạt check trên `OnPush`. |
| **Ngày 6** | Template Control Flow | Làm chủ `@if`, `@for (...; track ...)`, `@switch` (multi-case), `@let`; giải thích tác động hiệu năng của `track`. |
| **Ngày 7** | Tổng kết & Lab Tuần 1 | Tự tay chuyển một feature nhỏ từ `NgModule` + `Eager` sang Standalone + Signals + `OnPush`/Zoneless. |

### Tuần 2 (Ngày 8–14): RxJS Chuyên Sâu, Async Reactivity & Interop
| Ngày | Chủ đề trọng tâm | Mục tiêu & Thực hành |
| :--- | :--- | :--- |
| **Ngày 8** | Signals vs RxJS | Vẽ ranh giới rõ ràng: Synchronous/UI State dùng Signals; Event Stream theo thời gian dùng RxJS; Cold vs Hot Observables, Subjects. |
| **Ngày 9** | Higher-order Mapping | Giải thích bằng 4 case UI: `switchMap` (search typeahead), `exhaustMap` (submit/login), `concatMap` (queue tuần tự), `mergeMap` (song song). |
| **Ngày 10** | Error & Lifecycle RxJS | Đặt `catchError` trong inner vs outer Observable; `retry` với backoff; `takeUntilDestroyed()` và `DestroyRef`. |
| **Ngày 11** | Multicasting & Memory Leak | Phân biệt `shareReplay(1)` với `shareReplay({ bufferSize: 1, refCount: true })`; tìm và diệt subscription leak. |
| **Ngày 12** | `resource` & `httpResource` | Thực hành API bất đồng bộ thuần Signal (v22 stable): tự quản lý `value`, `isLoading`, `error`, `reload` và hủy request cũ. |
| **Ngày 13** | RxJS <-> Signals Interop | Hiểu `toSignal()` (initialValue, requireSync, injection context) và `toObservable()` (tại sao không phát mọi giá trị đồng bộ liên tiếp). |
| **Ngày 14** | Tổng kết & Drill Tuần 2 | Tự giải 5 bài toán race condition / debounce / caching bằng cả RxJS lẫn `httpResource`. |

### Tuần 3 (Ngày 15–21): Kiến Trúc, DI, Routing, Forms & State
| Ngày | Chủ đề trọng tâm | Mục tiêu & Thực hành |
| :--- | :--- | :--- |
| **Ngày 15** | DI Hierarchy | Vẽ cây `ElementInjector` và `EnvironmentInjector`; hiểu `providers` vs `viewProviders`, resolution modifiers (`optional`, `self`, `skipSelf`, `host`). |
| **Ngày 16** | `inject()` & Tokens | Ưu điểm của `inject()` so với constructor injection (composition functions); `InjectionToken`, `multi: true`. |
| **Ngày 17** | Standalone & Routing | `loadComponent`, `loadChildren`, functional guards (`CanActivateFn`, `CanMatchFn`), route-level providers, trade-off của Resolver. |
| **Ngày 18** | HTTP & Interceptors | Functional `HttpInterceptorFn`: luồng auth refresh token (dùng `BehaviorSubject` + `filter` + `take` tránh gọi refresh nhiều lần), retry, caching. |
| **Ngày 19** | **Signal Forms (v22)** | Nắm kiến trúc Signal Forms (v22 stable), schema validation, `FieldState`, tương thích ngược với form cũ qua `SignalFormControl`. |
| **Ngày 20** | Reactive Forms & CVA | Custom `ControlValueAccessor`, `NG_VALUE_ACCESSOR`, cross-field & async validators trong codebase thực tế. |
| **Ngày 21** | State Management | So sánh trade-off giữa Service + Signals, `NgRx SignalStore`, và `NgRx Store` (Redux) theo quy mô dự án & team. |

### Tuần 4 (Ngày 22–30): Hiệu Năng, SSR/Hydration, Testing, Security & System Design
| Ngày | Chủ đề trọng tâm | Mục tiêu & Thực hành |
| :--- | :--- | :--- |
| **Ngày 22** | Deferrable Views (`@defer`) | Tối ưu initial bundle với `@defer` (`on viewport`, `on interaction`, `on idle`, `when`), `@placeholder`, `@loading`, `@error`. |
| **Ngày 23** | Performance & Web Vitals | Tối ưu LCP, INP, CLS; `NgOptimizedImage`, `@angular/cdk/scrolling` (Virtual Scroll), bundle budget & tree-shaking. |
| **Ngày 24** | SSR & Hydration | Non-destructive Hydration, Incremental Hydration, Event Replay; xử lý lỗi hydration mismatch (`afterNextRender`, DOM APIs). |
| **Ngày 25** | A11y (`Angular Aria`), i18n & Security | Dùng `Angular Aria` (v22 stable), bảo vệ XSS (`DomSanitizer`, tránh `bypassSecurityTrust*`), CSRF, unhandled errors. |
| **Ngày 26** | Testing Chuyên Sâu | Unit test Signals & `computed`, test HTTP bằng `HttpTestingController`, test functional guards/interceptors, `TestBed.flushEffects()`. |
| **Ngày 27** | Monorepo & Microfrontends | Tổ chức workspace Nx (feature/ui/data-access/util libs), module boundary rules, Compiler ABI stability & chia sẻ runtime. |
| **Ngày 28** | Migration Strategy lên v22 | Lên kế hoạch từng bước nâng app Angular v15–v18 (`NgModule` + Zone.js + Default CD) lên v22 (`ng update`, `Eager` -> `OnPush`, Standalone, Signals). |
| **Ngày 29** | Mock Interview Toàn Diện | Trả lời trọn bộ 10 câu hỏi Senior (bấm giờ 2 phút/câu) + luyện 1 bài System Design kiến trúc dashboard/enterprise. |
| **Ngày 30** | Chốt Mind Map & Behavioral | Rà lại Mind Map toàn bộ 6 nhánh, chuẩn bị 3 câu chuyện dự án theo STAR (tối ưu hiệu năng, xử lý bug khó, dẫn dắt kiến trúc). |

---

## Phần 3: Bộ 10 Câu Hỏi Mock Interview Trọng Tâm (Format 4 Bước Senior)

Khi trả lời mỗi câu, đi theo khung **1. Định nghĩa ngắn -> 2. Cơ chế bên dưới -> 3. Trade-off -> 4. Kinh nghiệm thực chiến**:

1. Vì sao Angular v22 chuyển `OnPush` làm mặc định và cần chú ý bẫy gì khi nâng cấp codebase cũ?
2. Khi nào dùng `computed()`, `linkedSignal()`, và khi nào mới thực sự cần `effect()`?
3. `httpResource` / `resource` giải quyết điểm yếu gì của pattern `HttpClient` + `switchMap` + `toSignal`?
4. So sánh `switchMap`, `mergeMap`, `concatMap`, `exhaustMap` qua 4 tình huống giao diện thực tế.
5. `shareReplay(1)` thiếu `refCount: true` có thể gây memory leak hoặc stale state thế nào?
6. Mô tả thứ tự phân giải dependency giữa `ElementInjector` và `EnvironmentInjector`.
7. `@defer` khác gì lazy loading ở cấp Router và phối hợp với Incremental Hydration ra sao?
8. Những nguyên nhân gây Hydration Mismatch phổ biến khi triển khai SSR và cách phòng tránh?
9. Tiêu chí nào để bạn chọn `Service + Signals`, `NgRx SignalStore` hay `NgRx Store` cho dự án mới?
10. Thiết kế lộ trình migrate an toàn một ứng dụng Angular lớn đang dùng `NgModule` + `Zone.js` lên kiến trúc Angular v22 cho team 8–10 người.
