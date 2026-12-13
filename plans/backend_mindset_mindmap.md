# Mind Map Tinh Gọn: Tư Duy Code Backend & Ví Dụ OOP Từ Angular Sang Java

> **Nguyên tắc**: Chỉ học đúng **3 ý OOP cốt lõi** (Đóng gói, Interface, Đa hình/DI) và tư duy bảo vệ dữ liệu để code được Backend sạch, tạo ra giá trị thật.

```mermaid
flowchart LR
    root["Backend Mindset Tinh Gọn"]

    root --> OOP["1. OOP Vừa Đủ (3 Ý)"]
    OOP --> O1["Đóng gói: private + hàm có kiểm tra luật"]
    OOP --> O2["Interface: Hợp đồng giống TypeScript"]
    OOP --> O3["Đa hình + DI: Đổi cách xử lý không sửa code cũ"]

    root --> FLOW["2. Tách 3 Tầng Rõ Ràng"]
    FLOW --> F1["Controller: Nhận request, validate input"]
    FLOW --> F2["Service: Chứa luật nghiệp vụ & Transaction"]
    FLOW --> F3["Repository: Chỉ đọc/ghi Database"]

    root --> SAFE["3. Tạo Value & Chống Bug Thật"]
    SAFE --> S1["Luôn validate lại ở Server"]
    SAFE --> S2["Transaction + Lock chống âm kho, bấm đúp"]
    SAFE --> S3["Phân trang, tránh query trong vòng lặp for"]
```

---

## Ví Dụ So Sánh Trực Tiếp: 3 Ý OOP Từ Angular Sang Java

Giả sử bạn làm tính năng **Thanh toán đơn hàng**. Nếu viết ngây thơ, bất kỳ chỗ nào cũng có thể gán `wallet.balance = -500` hoặc gọi cứng MoMo nên sau này thêm VNPay phải sửa khắp nơi.

### 1. Đóng gói (Encapsulation) — Bảo vệ dữ liệu không bị sửa bậy

**Bên TypeScript / Angular** (tư duy giống nhau):
```ts
export class Wallet {
  // Để private để component ngoài không thể gán wallet.balance = -100
  constructor(private balance: number) {}

  withdraw(amount: number): void {
    if (amount <= 0 || amount > this.balance) {
      throw new Error('Số dư không hợp lệ');
    }
    this.balance -= amount;
  }

  getBalance(): number {
    return this.balance;
  }
}
```

**Bên Java** (y hệt về tư duy, chỉ khác cú pháp khai báo kiểu):
```java
public class Wallet {
    private long balance; // Khóa lại, bên ngoài không sửa trực tiếp được

    public Wallet(long balance) {
        this.balance = balance;
    }

    public void withdraw(long amount) {
        if (amount <= 0 || amount > this.balance) {
            throw new IllegalArgumentException("Số dư không hợp lệ");
        }
        this.balance -= amount;
    }

    public long getBalance() {
        return balance;
    }
}
```
> **Value thực tế**: Dù 10 API khác nhau cùng trừ tiền, luật "không được âm số dư" chỉ nằm ở **1 chỗ duy nhất** là `withdraw()`.

---

### 2. Trừu tượng (`Interface`) — Tạo bản hợp đồng giao tiếp

**Bên TypeScript / Angular**:
```ts
export interface PaymentGateway {
  pay(orderId: string, amount: number): void;
}
```

**Bên Java**:
```java
public interface PaymentGateway {
    void pay(String orderId, long amount);
}
```
> **Value thực tế**: Tầng `OrderService` chỉ cần biết gọi `paymentGateway.pay(orderId, amount)`, không cần quan tâm bên dưới thanh toán qua MoMo, VNPay hay Stripe.

---

### 3. Đa hình + Dependency Injection (DI) — Đổi module không cần sửa code cũ

**Bên Angular (`@Injectable`)**:
```ts
@Injectable({ providedIn: 'root' })
export class MomoGateway implements PaymentGateway {
  pay(orderId: string, amount: number) { /* gọi API MoMo */ }
}

@Injectable({ providedIn: 'root' })
export class OrderService {
  private gateway = inject(MomoGateway); // Hoặc inject qua InjectionToken

  checkout(orderId: string, amount: number) {
    this.gateway.pay(orderId, amount);
  }
}
```

**Bên Java Spring Boot (`@Service`)**:
```java
@Service
public class MomoGateway implements PaymentGateway {
    @Override
    public void pay(String orderId, long amount) {
        // gọi API MoMo
    }
}

@Service
public class OrderService {
    private final PaymentGateway gateway; // Chỉ phụ thuộc Interface

    // Spring tự tiêm (inject) MomoGateway vào đây giống Angular inject()
    public OrderService(PaymentGateway gateway) {
        this.gateway = gateway;
    }

    public void checkout(String orderId, long amount) {
        gateway.pay(orderId, amount);
    }
}
```
> **Value thực tế**: Tuần sau sếp đổi sang VNPay hoặc khi viết unit test bạn muốn giả lập cổng thanh toán? Bạn chỉ tạo `VnpayGateway implements PaymentGateway` — file `OrderService` **không cần sửa một dòng nào**.
