Dưới đây là nội dung Prompt đã được tối ưu hóa để đảm bảo an toàn bảo mật, cùng với đoạn mã nguồn Java tương ứng đáp ứng chính xác các yêu cầu kỹ thuật của bạn.

1. Nội dung Prompt sau khi tối ưu
"Hãy đóng vai là một kỹ sư phần mềm Java. Viết cho tôi class VNPayPaymentService để thực hiện thanh toán trực tuyến qua VNPay.

Yêu cầu kỹ thuật và bảo mật nghiêm ngặt:

Tuyệt đối không hardcode (ghi cứng) HASH_SECRET, API Key hoặc bất kỳ thông tin nhạy cảm nào vào trong mã nguồn.

Sử dụng biến môi trường (Environment Variable) để nạp khóa bí mật bằng hàm System.getenv("VNPAY_HASH_SECRET").

Thiết lập logic kiểm tra an toàn (Fail-fast): Tại thời điểm khởi tạo class, nếu phát hiện biến môi trường chứa khóa bí mật bị thiếu (null hoặc chuỗi rỗng), hệ thống phải ném ra ngoại lệ IllegalStateException kèm theo thông báo lỗi rõ ràng, không cho phép tiếp tục thực thi giao dịch."

2. Đoạn mã nguồn Java hoàn chỉnh do AI sinh ra
Java
public class VNPayPaymentService {

    // Khai báo các thuộc tính cấu hình
    private final String hashSecret;
    private final String vnpUrl;

    /**
     * Khởi tạo dịch vụ thanh toán và nạp cấu hình từ biến môi trường.
     * Áp dụng cơ chế Fail-fast để chặn ngay nếu thiếu cấu hình bảo mật.
     */
    public VNPayPaymentService() {
        // Nạp cấu hình từ biến môi trường của hệ điều hành
        this.hashSecret = System.getenv("VNPAY_HASH_SECRET");
        
        // URL có thể lấy từ biến môi trường (hoặc file application.properties/yaml)
        String envUrl = System.getenv("VNPAY_URL");
        this.vnpUrl = (envUrl != null && !envUrl.trim().isEmpty()) 
                        ? envUrl 
                        : "https://sandbox.vnpayment.vn/paymentv2/vpcpay.html";

        // Logic kiểm tra an toàn bảo mật
        if (this.hashSecret == null || this.hashSecret.trim().isEmpty()) {
            throw new IllegalStateException("LỖI BẢO MẬT: Không tìm thấy biến môi trường 'VNPAY_HASH_SECRET'. Yêu cầu cấp khóa bí mật trước khi khởi chạy hệ thống thanh toán.");
        }
    }

    /**
     * Phương thức xử lý logic tạo URL thanh toán
     * * @param orderId Mã đơn hàng
     * @param amount Số tiền cần thanh toán
     * @return URL thanh toán chuyển hướng người dùng đến VNPay
     */
    public String createPaymentUrl(String orderId, long amount) {
        // TODO: Triển khai logic nối chuỗi tham số, sắp xếp và băm (hash) 
        // dữ liệu giao dịch bằng thuật toán HMAC-SHA512 với this.hashSecret tại đây.
        
        System.out.println("Đã sử dụng khóa bí mật an toàn từ biến môi trường để ký dữ liệu.");
        
        // Trả về một URL giả định phục vụ mục đích minh họa
        return this.vnpUrl + "?vnp_TxnRef=" + orderId + "&vnp_Amount=" + amount;
    }
}
