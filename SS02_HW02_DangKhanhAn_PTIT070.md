# BÀI 2: Tối ưu Prompt

## Bảo mật thông tin nhạy cảm

## Prompt sau khi tối ưu

```text
Hãy viết một class Java tên VNPayPaymentService để xử lý thanh toán trực tuyến qua VNPay ở mức mô phỏng luồng nghiệp vụ cơ bản.

Yêu cầu bảo mật bắt buộc:
- Không được hardcode API Key, HASH_SECRET, token hoặc bất kỳ thông tin nhạy cảm nào trong mã nguồn.
- Khóa bí mật phải được đọc từ biến môi trường bằng System.getenv("VNPAY_HASH_SECRET").
- Nếu biến môi trường VNPAY_HASH_SECRET bị null hoặc rỗng thì chương trình phải ném IllegalStateException để tránh hệ thống chạy với cấu hình không an toàn.
- Có thể dùng URL sandbox của VNPay như một hằng số không nhạy cảm.
```

## Mã nguồn Java an toàn do AI sinh ra

```java
public class VNPayPaymentService {

    private static final String VNP_URL =
            "https://sandbox.vnpayment.vn/paymentv2/vpcpay.html";

    private final String hashSecret;

    public VNPayPaymentService() {
        this.hashSecret = loadHashSecret();
    }

    private String loadHashSecret() {
        String secret = System.getenv("VNPAY_HASH_SECRET");

        if (secret == null || secret.trim().isEmpty()) {
            throw new IllegalStateException(
                    "Missing required environment variable: VNPAY_HASH_SECRET"
            );
        }

        return secret;
    }

    public String createPaymentUrl(String orderId, long amount) {
        if (orderId == null || orderId.trim().isEmpty()) {
            throw new IllegalArgumentException("Order ID must not be empty");
        }

        if (amount <= 0) {
            throw new IllegalArgumentException("Amount must be greater than 0");
        }

        String secureHash = generateSecureHash(orderId, amount);

        return VNP_URL
                + "?orderId=" + orderId
                + "&amount=" + amount
                + "&secureHash=" + secureHash;
    }

    private String generateSecureHash(String orderId, long amount) {
        String rawData = orderId + "|" + amount + "|" + hashSecret;

        return Integer.toHexString(rawData.hashCode());
    }
}
```
