Đáp án

Chọn phương án B

Giải thích
Vì sao chọn B?

Phương án B mô tả đầy đủ:

Input: chuỗi XML gồm id, amount, status.
Processing: kiểm tra amount > 0, id không rỗng, xử lý lỗi XML.
Output: trả về List<TransactionDTO>.
Language: Java 17, dùng DOM/SAX.

Ngoài ra còn yêu cầu Pseudocode + Dry-run trước khi sinh code nên AI dễ viết đúng logic hơn.

Vì sao không chọn A?

Quá chung chung.

AI không biết rõ cấu trúc XML, cách xử lý lỗi hay điều kiện kiểm tra dữ liệu nên dễ sinh code thiếu.

Vì sao không chọn C?

Sai yêu cầu bài toán.

Đề yêu cầu gặp dữ liệu lỗi phải ném Exception nhưng phương án C lại bỏ qua lỗi và lưu database luôn.

Mã nguồn Java
public record TransactionDTO(
        String id,
        double amount,
        String status
) {}

public class InvalidTransactionException extends RuntimeException {
    public InvalidTransactionException(String message) {
        super(message);
    }
}
public List<TransactionDTO> parseTransactions(String xml) {
    // Đọc XML
    // Kiểm tra id không rỗng
    // Kiểm tra amount > 0
    // Nếu sai ném InvalidTransactionException
    // Trả về List<TransactionDTO>
    return new ArrayList<>();
}
Kết luận

Phương án B là tốt nhất vì mô tả rõ Input, Processing, Output, Language và có thêm Dry-run giúp AI giảm lỗi logic khi sinh code.