# BÀI 1: Phân tích & Lựa chọn Prompt

## 1. Đáp án lựa chọn
**Phương án tối ưu nhất là: Phương án B.**

## 2. Phân tích chi tiết tại sao Phương án B tối ưu nhất
Phương án B tuân thủ chặt chẽ các nguyên tắc thiết kế Prompt nâng cao, đặc biệt cung cấp cấu trúc 4 cấu phần kỹ thuật rõ ràng và sử dụng kỹ thuật Chain-of-Thought (CoT):

*   **Vai trò (Persona) & Ngôn ngữ (Language):** Prompt đóng vai trò "Java Tech Lead" và chỉ định rõ ngôn ngữ/phiên bản "Java 17". Điều này giúp AI thiết lập bối cảnh chuyên gia và sử dụng các tính năng mới của Java 17 (như `record`).
*   **Đầu vào (Input):** Mô tả rất chi tiết định dạng dữ liệu thô (chuỗi XML chứa danh sách giao dịch gồm `<id>`, `<amount>`, `<status>`).
*   **Đầu ra (Output):** Yêu cầu cụ thể trả về `List<TransactionDTO>` và định nghĩa rõ `TransactionDTO` là một Java `record` với các trường kiểu dữ liệu tương ứng.
*   **Logic xử lý & Ràng buộc (Processing):**
    *   Chỉ định thư viện cụ thể (DOM/SAX Parser tích hợp sẵn của Java, tránh AI tự ý import thư viện bên ngoài như Jackson XML nếu không có trong project).
    *   Đưa ra các rule kiểm duyệt biên rành mạch (`amount > 0`, `id` không rỗng) và định danh rõ ngoại lệ cần ném ra (`InvalidTransactionException`).
    *   Yêu cầu bắt các lỗi phân tích cú pháp XML an toàn.
*   **Kỹ thuật Dry-run CoT (Chain-of-Thought):** Đây là điểm "ăn tiền" nhất của Prompt B. Bằng cách yêu cầu AI không viết code ngay mà phải phác thảo mã giả, sau đó chạy thử bằng tay (Dry-run) với một ca kiểm thử hỏng (thiếu thẻ đóng `</id>`), Prompt B ép AI phải suy nghĩ về luồng xử lý lỗi trước khi sinh code. Điều này giảm thiểu tối đa hiện tượng AI sinh ra code "chạy được ở điều kiện lý tưởng" nhưng lại crash khi gặp dữ liệu thực tế bị hỏng.

## 3. Phân tích lý do loại trừ các phương án còn lại
*   **Phương án A (Quá sơ sài):**
    *   **Nhược điểm:** Thiếu toàn bộ các yếu tố cấu thành một prompt kỹ thuật tốt (không rõ Input cấu trúc thế nào, Output ra sao, không có ràng buộc).
    *   **Nguy cơ lỗi:** AI sẽ phải "tự bịa" (hallucinate) ra cấu trúc của file XML, cấu trúc của `TransactionDTO`, và tự nghĩ ra các loại ngoại lệ không đồng nhất với hệ thống. Code sinh ra gần như chắc chắn sẽ phải sửa lại toàn bộ để khớp với dự án thật.
*   **Phương án C (Over-engineering & Lệch yêu cầu):**
    *   **Nhược điểm:** Đưa ra các yêu cầu công nghệ đao to búa lớn một cách không cần thiết (Parallel Stream, Spring XML Reader) và tự ý thêm logic "lưu thẳng vào database" - điều không hề được nhắc đến trong bối cảnh ban đầu.
    *   **Nguy cơ lỗi:** Sử dụng Parallel Stream cho XML Parsing không cẩn thận dễ gây lỗi thread-safety. Thêm nữa, prompt này yêu cầu "bỏ qua các dòng lỗi", đi ngược lại hoàn toàn với yêu cầu hệ thống là phải ném ra ngoại lệ `InvalidTransactionException`. Nó tạo ra một đoạn code chạy sai logic nghiệp vụ và vi phạm nguyên lý Single Responsibility.

## 4. Thực thi Prompt B: Các bước Dry-run và Mã nguồn Java hoàn chỉnh

### 4.1. Phác thảo thuật toán phân tích cú pháp XML (Pseudocode)
```text
1. Khởi tạo DocumentBuilderFactory và cấu hình an toàn để tránh XXE Injection.
2. Khởi tạo DocumentBuilder.
3. Parse chuỗi XML đầu vào thành đối tượng Document.
4. Lấy danh sách tất cả các Node có tên "transaction" (hoặc từ thẻ root chứa các nút con).
5. Khởi tạo một List<TransactionDTO> rỗng.
6. Duyệt qua từng Node trong danh sách:
    a. Trích xuất text content của <id>, <amount>, <status>.
    b. Validate: 
       - Nếu id null hoặc rỗng -> ném InvalidTransactionException.
       - Nếu amount <= 0 -> ném InvalidTransactionException.
    c. Khởi tạo đối tượng TransactionDTO record và thêm vào List.
7. Trả về List<TransactionDTO>.
8. Bắt các ngoại lệ XMLStreamException/ParserConfigurationException/SAXException và chuyển đổi/xử lý phù hợp.
```

### 4.2. Dry-run với ca dữ liệu mẫu thiếu thẻ đóng `</id>`
**Dữ liệu mẫu bị lỗi:**
```xml
<transactions>
    <transaction>
        <id>TXN001
        <amount>150.5</amount>
        <status>SUCCESS</status>
    </transaction>
</transactions>
```
**Phân tích Dry-run:**
Khi `DocumentBuilder.parse()` đọc đến dòng `<id>TXN001`, nó mong đợi tìm thấy thẻ đóng `</id>`. Do thẻ đóng bị thiếu và trực tiếp gặp thẻ `<amount>`, trình phân tích cú pháp XML (SAX/DOM Parser) sẽ phát hiện XML bị định dạng sai (malformed). Quá trình parse sẽ bị gián đoạn và trình phân tích ném ra ngoại lệ `org.xml.sax.SAXParseException`.
Trong mã nguồn, khối `try-catch` bao quanh hàm `parse()` sẽ bắt được `SAXParseException` (là class con của `SAXException`). Tại khối catch này, hàm sẽ ném ra ngoại lệ `InvalidTransactionException` báo hiệu quá trình phân tích thất bại, tránh việc hệ thống bị sập (crash) đột ngột.

### 4.3. Mã nguồn Java hoàn chỉnh (Sinh từ Prompt B)

```java
import org.w3c.dom.Document;
import org.w3c.dom.Element;
import org.w3c.dom.Node;
import org.w3c.dom.NodeList;
import org.xml.sax.InputSource;
import org.xml.sax.SAXException;

import javax.xml.parsers.DocumentBuilder;
import javax.xml.parsers.DocumentBuilderFactory;
import javax.xml.parsers.ParserConfigurationException;
import java.io.IOException;
import java.io.StringReader;
import java.util.ArrayList;
import java.util.List;

// Định nghĩa Record TransactionDTO (Java 14+)
record TransactionDTO(String id, double amount, String status) {}

// Định nghĩa Custom Exception
class InvalidTransactionException extends RuntimeException {
    public InvalidTransactionException(String message) {
        super(message);
    }
    
    public InvalidTransactionException(String message, Throwable cause) {
        super(message, cause);
    }
}

public class TransactionXmlParser {

    /**
     * Chuyển đổi chuỗi XML giao dịch thành danh sách đối tượng TransactionDTO.
     * 
     * @param xml Chuỗi dữ liệu XML cần phân tích
     * @return Danh sách TransactionDTO
     * @throws InvalidTransactionException Nếu dữ liệu vi phạm nghiệp vụ hoặc XML lỗi
     */
    public List<TransactionDTO> parseTransactions(String xml) {
        if (xml == null || xml.isBlank()) {
            return new ArrayList<>();
        }

        List<TransactionDTO> dtoList = new ArrayList<>();

        try {
            // Khởi tạo và cấu hình DocumentBuilderFactory an toàn
            DocumentBuilderFactory factory = DocumentBuilderFactory.newInstance();
            // Khuyến nghị bảo mật: Vô hiệu hóa truy cập entity bên ngoài (tránh XXE)
            factory.setFeature("http://apache.org/xml/features/disallow-doctype-decl", true);

            DocumentBuilder builder = factory.newDocumentBuilder();
            Document document = builder.parse(new InputSource(new StringReader(xml)));
            
            // Chuẩn hóa Document
            document.getDocumentElement().normalize();

            // Lấy tất cả các nodes con (giả định các transaction nằm trong một root node)
            Node root = document.getDocumentElement();
            NodeList transactionNodes = root.getChildNodes();

            for (int i = 0; i < transactionNodes.getLength(); i++) {
                Node node = transactionNodes.item(i);
                
                // Bỏ qua các text node (khoảng trắng/xuống dòng)
                if (node.getNodeType() == Node.ELEMENT_NODE) {
                    Element element = (Element) node;
                    
                    String id = getTagValue("id", element);
                    String amountStr = getTagValue("amount", element);
                    String status = getTagValue("status", element);

                    // 1. Kiểm duyệt dữ liệu biên: id không được null hoặc rỗng
                    if (id == null || id.trim().isEmpty()) {
                        throw new InvalidTransactionException("Transaction ID must not be null or empty.");
                    }

                    // 2. Kiểm duyệt dữ liệu biên: amount > 0
                    double amount;
                    try {
                        amount = Double.parseDouble(amountStr);
                    } catch (NumberFormatException | NullPointerException e) {
                        throw new InvalidTransactionException("Invalid amount format for transaction ID: " + id, e);
                    }

                    if (amount <= 0) {
                        throw new InvalidTransactionException("Transaction amount must be greater than 0 for ID: " + id);
                    }

                    dtoList.add(new TransactionDTO(id, amount, status));
                }
            }
        } catch (ParserConfigurationException | SAXException | IOException e) {
            // Bắt và xử lý ngoại lệ an toàn nếu XML bị lỗi định dạng
            throw new InvalidTransactionException("Failed to parse transaction XML. The XML might be malformed.", e);
        }

        return dtoList;
    }

    // Hàm tiện ích để lấy giá trị text của một tag con
    private String getTagValue(String tag, Element element) {
        NodeList nodeList = element.getElementsByTagName(tag);
        if (nodeList != null && nodeList.getLength() > 0) {
            Node node = nodeList.item(0);
            if (node != null && node.getTextContent() != null) {
                return node.getTextContent().trim();
            }
        }
        return null;
    }
}
```
