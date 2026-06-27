# BÀI 1: PHÂN TÍCH & LỰA CHỌN PROMPT

## 1. Đáp án lựa chọn

**Chọn phương án B.**

Phương án B là prompt tối ưu nhất vì mô tả rõ vai trò, yêu cầu kỹ thuật, đầu vào, đầu ra, logic xử lý, ngôn ngữ lập trình và yêu cầu kiểm tra bằng dry-run trước khi sinh mã nguồn.

---

## 2. Phân tích vì sao phương án B tối ưu

Phương án B đáp ứng đầy đủ 4 cấu phần kỹ thuật quan trọng khi viết prompt yêu cầu AI sinh code:

| Cấu phần       | Phân tích                                                                                                                                                                            |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Input**      | Xác định rõ đầu vào là một chuỗi XML chứa danh sách giao dịch. Mỗi giao dịch gồm các thẻ `<id>`, `<amount>`, `<status>`.                                                             |
| **Processing** | Nêu rõ cách xử lý: parse XML bằng thư viện tích hợp của Java, kiểm tra `amount > 0`, `id` không được null hoặc rỗng. Nếu dữ liệu không hợp lệ thì ném `InvalidTransactionException`. |
| **Output**     | Quy định rõ đầu ra là `List<TransactionDTO>`. Đồng thời định nghĩa `TransactionDTO` là Java record gồm `String id`, `double amount`, `String status`.                                |
| **Language**   | Chỉ định rõ sử dụng Java 17, giúp AI sinh code đúng cú pháp hiện đại như `record`, `List`, exception handling.                                                                       |

Ngoài ra, phương án B còn yêu cầu kỹ thuật **Dry-run CoT**, tức là AI phải phân tích trước khi viết code. Cụ thể:

1. Phác thảo thuật toán bằng pseudocode.
2. Chạy thử bằng tay với XML bị lỗi, ví dụ thiếu thẻ đóng `</id>`.
3. Sau đó mới sinh mã Java hoàn chỉnh.

Điều này giúp giảm nguy cơ AI viết code thiếu kiểm tra lỗi parsing hoặc bỏ sót điều kiện biên.

---

## 3. Lý do loại phương án A

Phương án A:

> "Viết hộ tôi một hàm Java đọc chuỗi XML giao dịch và trả về danh sách TransactionDTO. Hãy bắt các lỗi dữ liệu."

Phương án này quá chung chung và thiếu nhiều thông tin quan trọng.

Nhược điểm:

* Không nêu rõ sử dụng Java phiên bản nào.
* Không định nghĩa cấu trúc `TransactionDTO`.
* Không nói rõ XML gồm những thẻ nào.
* Không chỉ rõ điều kiện hợp lệ của `id` và `amount`.
* Không yêu cầu xử lý lỗi XML bị sai định dạng.
* Không yêu cầu dry-run nên AI có thể viết code ngay mà chưa kiểm tra logic.

Vì vậy, nếu dùng prompt A, AI dễ sinh ra code thiếu kiểm tra dữ liệu biên, thiếu exception riêng hoặc xử lý lỗi XML chưa đầy đủ.

---

## 4. Lý do loại phương án C

Phương án C:

> "Hãy viết một class Java sử dụng Java Stream API song song và Spring XML Reader để đọc chuỗi XML giao dịch với hiệu năng cực cao, bỏ qua các dòng lỗi và lưu thẳng vào database."

Phương án này không phù hợp với đề bài.

Nhược điểm:

* Dùng Spring XML Reader, trong khi đề bài yêu cầu viết hàm Java 17 và có thể dùng thư viện XML tích hợp sẵn.
* Yêu cầu lưu thẳng vào database, vượt phạm vi đề bài.
* Yêu cầu bỏ qua lỗi, trái với yêu cầu của đề là phải ném `InvalidTransactionException`.
* Java Stream song song không phù hợp với việc parse XML dạng chuỗi tuần tự.
* Tập trung sai vào hiệu năng, trong khi bài yêu cầu chính là tính đúng, xử lý lỗi parsing và dữ liệu biên.

Do đó, phương án C có nguy cơ khiến AI sinh code sai nghiệp vụ và sai phạm vi yêu cầu.

---

## 5. Mã nguồn Java hoàn chỉnh

```java
import org.w3c.dom.Document;
import org.w3c.dom.Element;
import org.w3c.dom.Node;
import org.w3c.dom.NodeList;
import org.xml.sax.InputSource;
import org.xml.sax.SAXException;

import javax.xml.XMLConstants;
import javax.xml.parsers.DocumentBuilder;
import javax.xml.parsers.DocumentBuilderFactory;
import javax.xml.parsers.ParserConfigurationException;
import java.io.IOException;
import java.io.StringReader;
import java.util.ArrayList;
import java.util.List;

public class QuickPayTransactionParser {

    public static List<TransactionDTO> parseTransactions(String xml)
            throws InvalidTransactionException {

        if (xml == null || xml.isBlank()) {
            throw new InvalidTransactionException("XML input must not be null or blank.");
        }

        try {
            DocumentBuilderFactory factory = DocumentBuilderFactory.newInstance();

            // Bật chế độ xử lý XML an toàn
            factory.setFeature(XMLConstants.FEATURE_SECURE_PROCESSING, true);

            // Chặn DOCTYPE để hạn chế rủi ro XXE
            factory.setFeature("http://apache.org/xml/features/disallow-doctype-decl", true);

            factory.setExpandEntityReferences(false);

            DocumentBuilder builder = factory.newDocumentBuilder();

            Document document = builder.parse(
                    new InputSource(new StringReader(xml))
            );

            document.getDocumentElement().normalize();

            NodeList transactionNodes = document.getElementsByTagName("transaction");

            List<TransactionDTO> transactions = new ArrayList<>();

            for (int i = 0; i < transactionNodes.getLength(); i++) {
                Node node = transactionNodes.item(i);

                if (node.getNodeType() == Node.ELEMENT_NODE) {
                    Element transactionElement = (Element) node;

                    String id = getRequiredText(transactionElement, "id");
                    String amountText = getRequiredText(transactionElement, "amount");
                    String status = getRequiredText(transactionElement, "status");

                    if (id.isBlank()) {
                        throw new InvalidTransactionException(
                                "Transaction id must not be blank."
                        );
                    }

                    double amount;

                    try {
                        amount = Double.parseDouble(amountText);
                    } catch (NumberFormatException e) {
                        throw new InvalidTransactionException(
                                "Invalid amount format for transaction id: " + id,
                                e
                        );
                    }

                    if (amount <= 0) {
                        throw new InvalidTransactionException(
                                "Amount must be greater than 0 for transaction id: " + id
                        );
                    }

                    TransactionDTO dto = new TransactionDTO(id, amount, status);
                    transactions.add(dto);
                }
            }

            return transactions;

        } catch (ParserConfigurationException | SAXException | IOException e) {
            throw new InvalidTransactionException("Invalid XML format.", e);
        }
    }

    private static String getRequiredText(Element parent, String tagName)
            throws InvalidTransactionException {

        NodeList nodes = parent.getElementsByTagName(tagName);

        if (nodes.getLength() == 0) {
            throw new InvalidTransactionException(
                    "Missing required tag: " + tagName
            );
        }

        String value = nodes.item(0).getTextContent();

        if (value == null) {
            throw new InvalidTransactionException(
                    "Empty required tag: " + tagName
            );
        }

        return value.trim();
    }
}

record TransactionDTO(String id, double amount, String status) {
}

class InvalidTransactionException extends Exception {

    public InvalidTransactionException(String message) {
        super(message);
    }

    public InvalidTransactionException(String message, Throwable cause) {
        super(message, cause);
    }
}
```

---

## 6. Kết luận

Phương án B là lựa chọn đúng nhất vì prompt có cấu trúc đầy đủ, rõ ràng và đúng trọng tâm kỹ thuật. Prompt này xác định rõ đầu vào, đầu ra, logic xử lý, ngôn ngữ lập trình, điều kiện kiểm tra dữ liệu biên và cách xử lý lỗi XML parsing. Ngoài ra, yêu cầu dry-run giúp AI kiểm tra logic trước khi sinh code, từ đó giảm nguy cơ tạo ra mã nguồn sai hoặc thiếu xử lý ngoại lệ.
