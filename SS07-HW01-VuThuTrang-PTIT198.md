# **Đáp án lựa chọn: B**

Phương án **B** là prompt tối ưu nhất vì nó cung cấp đầy đủ ngữ cảnh kỹ thuật, ràng buộc nghiệp vụ, định nghĩa dữ liệu, yêu cầu xử lý lỗi và cơ chế kiểm chứng (Dry-run CoT) trước khi sinh code.

---

# **1\. Phân tích theo mô hình 4 cấu phần kỹ thuật**

## **1\. Input (Đầu vào)**

### **Phương án B**

Xác định rõ:

* Chuỗi XML là đầu vào  
* Cấu trúc XML gồm:

\<transaction\>  
    \<id\>TX001\</id\>  
    \<amount\>1000\</amount\>  
    \<status\>SUCCESS\</status\>  
\</transaction\>

AI biết chính xác:

* dữ liệu nhận là XML  
* các field cần map  
* kiểu dữ liệu tương ứng

\=\> giảm đáng kể nguy cơ AI suy diễn sai cấu trúc.

---

### **Phương án A**

Chỉ nói:

đọc chuỗi XML giao dịch

Không mô tả:

* XML có cấu trúc gì  
* gồm field nào  
* có bao nhiêu node

AI phải tự đoán.

---

### **Phương án C**

Thêm nhiều chi tiết không liên quan:

* Parallel Stream  
* Spring XML Reader  
* Database

làm lệch trọng tâm khỏi yêu cầu bài toán.

---

## **2\. Processing (Xử lý)**

### **Phương án B**

Mô tả cực kỳ rõ:

amount \> 0  
id \!= null && \!id.isBlank()

Nếu vi phạm:

throw new InvalidTransactionException(...)

Ngoài ra còn yêu cầu:

Bắt lỗi XML Parsing

Ví dụ:

ParserConfigurationException  
SAXException  
XMLStreamException  
IOException

AI biết chính xác cần xử lý các nhánh lỗi nào.

---

### **Phương án A**

Chỉ ghi:

Hãy bắt các lỗi dữ liệu

Vấn đề:

* lỗi nào?  
* amount âm?  
* id rỗng?  
* XML lỗi cú pháp?

Không rõ.

---

### **Phương án C**

Ghi:

bỏ qua các dòng lỗi

Trong khi đề bài yêu cầu:

throw InvalidTransactionException

\=\> trái nghiệp vụ.

---

## **3\. Output (Đầu ra)**

### **Phương án B**

Xác định rõ:

List\<TransactionDTO\>

và

record TransactionDTO(  
    String id,  
    double amount,  
    String status  
)

AI không cần suy đoán.

---

### **Phương án A**

Không mô tả DTO.

AI có thể sinh:

class Transaction

hoặc

Map\<String,Object\>

\=\> sai yêu cầu.

---

### **Phương án C**

Không tập trung vào output.

Lại hướng tới:

Lưu database

\=\> lệch mục tiêu.

---

## **4\. Language / Context**

### **Phương án B**

Rất mạnh ở phần ngôn ngữ điều khiển AI:

Đóng vai Java Tech Lead

và

Java 17

và

DOM hoặc SAX Parser

\=\> AI có bối cảnh chuyên môn rõ ràng.

---

### **Phương án A**

Ngôn ngữ quá chung chung.

---

### **Phương án C**

Ép:

Parallel Stream  
Spring XML Reader

Không cần thiết cho parsing XML đơn thuần.

Thậm chí làm code phức tạp hơn.

---

# **2\. Vai trò của Dry-run CoT**

Đây là điểm khiến B vượt trội.

Prompt B yêu cầu:

1\. Pseudocode

2\. Dry-run

3\. Sinh code

Ví dụ XML lỗi:

\<transaction\>  
    \<id\>TX001  
    \<amount\>1000\</amount\>  
\</transaction\>

Thiếu:

\</id\>

Khi dry-run:

Parser đọc XML  
↓  
XML không well-formed  
↓  
SAXException phát sinh  
↓  
Catch  
↓  
Ném InvalidTransactionException

AI được buộc phải kiểm chứng logic trước khi code.

Kết quả:

* ít bug hơn  
* ít bỏ sót case hơn  
* nhất quán hơn

---

# **3\. Loại trừ các phương án còn lại**

## **Loại A**

Prompt:

Viết hộ tôi một hàm Java đọc chuỗi XML giao dịch...

### **Nhược điểm**

Thiếu:

* Input schema  
* DTO definition  
* Validation rules  
* Exception contract  
* Java version  
* XML library

Nguy cơ AI sinh:

if(amount \>= 0\)

thay vì:

if(amount \> 0\)

Hoặc:

return Collections.emptyList();

khi XML lỗi.

\=\> sai nghiệp vụ.

---

## **Loại C**

Prompt:

Java Stream API song song  
Spring XML Reader  
Hiệu năng cực cao  
Bỏ qua dòng lỗi  
Lưu database

### **Nhược điểm**

#### **Sai yêu cầu**

Đề bài yêu cầu:

throw InvalidTransactionException

Prompt lại yêu cầu:

bỏ qua lỗi

---

#### **Over-engineering**

Parsing XML:

DOM Parser

là đủ.

Không cần:

Parallel Stream

---

#### **Tăng rủi ro**

Có thể AI sinh:

try {  
}  
catch(Exception e){  
}

rồi bỏ qua transaction lỗi.

\=\> mất dữ liệu.

---

# **4\. Mã nguồn Java hoàn chỉnh (sinh theo Prompt B)**

import org.w3c.dom.\*;  
import org.xml.sax.SAXException;

import javax.xml.parsers.DocumentBuilder;  
import javax.xml.parsers.DocumentBuilderFactory;  
import javax.xml.parsers.ParserConfigurationException;

import java.io.ByteArrayInputStream;  
import java.io.IOException;  
import java.nio.charset.StandardCharsets;  
import java.util.ArrayList;  
import java.util.List;

public class TransactionXmlParser {

    public static List\<TransactionDTO\> parseTransactions(String xml)  
            throws InvalidTransactionException {

        try {  
            DocumentBuilderFactory factory \= DocumentBuilderFactory.newInstance();

            // Security hardening  
            factory.setFeature(  
                    "http://apache.org/xml/features/disallow-doctype-decl",  
                    true  
            );

            DocumentBuilder builder \= factory.newDocumentBuilder();

            Document document \= builder.parse(  
                    new ByteArrayInputStream(  
                            xml.getBytes(StandardCharsets.UTF\_8)  
                    )  
            );

            NodeList transactionNodes \=  
                    document.getElementsByTagName("transaction");

            List\<TransactionDTO\> transactions \= new ArrayList\<\>();

            for (int i \= 0; i \< transactionNodes.getLength(); i++) {

                Element transaction \=  
                        (Element) transactionNodes.item(i);

                String id \= getTagValue(transaction, "id");  
                String amountText \= getTagValue(transaction, "amount");  
                String status \= getTagValue(transaction, "status");

                if (id \== null || id.isBlank()) {  
                    throw new InvalidTransactionException(  
                            "Transaction id must not be empty"  
                    );  
                }

                double amount;

                try {  
                    amount \= Double.parseDouble(amountText);  
                } catch (NumberFormatException ex) {  
                    throw new InvalidTransactionException(  
                            "Invalid amount: " \+ amountText  
                    );  
                }

                if (amount \<= 0\) {  
                    throw new InvalidTransactionException(  
                            "Amount must be greater than 0"  
                    );  
                }

                transactions.add(  
                        new TransactionDTO(  
                                id,  
                                amount,  
                                status  
                        )  
                );  
            }

            return transactions;

        } catch (ParserConfigurationException |  
                 SAXException |  
                 IOException ex) {

            throw new InvalidTransactionException(  
                    "Invalid XML format",  
                    ex  
            );  
        }  
    }

    private static String getTagValue(  
            Element parent,  
            String tagName  
    ) {  
        NodeList nodes \= parent.getElementsByTagName(tagName);

        if (nodes.getLength() \== 0\) {  
            return null;  
        }

        Node node \= nodes.item(0);

        return node.getTextContent();  
    }  
}

public record TransactionDTO(  
        String id,  
        double amount,  
        String status  
) {  
}

public class InvalidTransactionException extends Exception {

    public InvalidTransactionException(String message) {  
        super(message);  
    }

    public InvalidTransactionException(  
            String message,  
            Throwable cause  
    ) {  
        super(message, cause);  
    }  
}

### **Ví dụ XML hợp lệ**

\<transactions\>  
    \<transaction\>  
        \<id\>TX001\</id\>  
        \<amount\>1000\</amount\>  
        \<status\>SUCCESS\</status\>  
    \</transaction\>

    \<transaction\>  
        \<id\>TX002\</id\>  
        \<amount\>2500\</amount\>  
        \<status\>PENDING\</status\>  
    \</transaction\>  
\</transactions\>

Code trên đáp ứng đầy đủ yêu cầu:

* Java 17  
* XML → `List<TransactionDTO>`  
* Kiểm tra `amount > 0`  
* Kiểm tra `id` không rỗng  
* Bắt lỗi XML Parsing  
* Ném `InvalidTransactionException` khi dữ liệu hoặc XML không hợp lệ.

