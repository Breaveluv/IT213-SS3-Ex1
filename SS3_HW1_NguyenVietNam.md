
---

## 1. Phân tích bối cảnh & Vấn đề

Khi tích hợp LLM với Java framework (như Spring AI hoặc LangChain4j) thông qua `BeanOutputConverter`, hệ thống dựa vào phương thức `getFormatInstructions()` để tự động sinh hướng dẫn định dạng JSON Schema (`{formatInstructions}`) đính kèm vào Prompt. 

Tuy nhiên, trong thực tế, các mô hình ngôn ngữ vừa và nhỏ (đặc biệt là các mô hình local như Qwen 7B, Llama 8B,...) thường gặp các lỗi sau:
1. Bọc chuỗi JSON trong các thẻ markdown code fence (ví dụ:  ` ```json ... ``` `).
2. Tự ý thêm lời mở đầu/dẫn dắt (ví dụ: *"Dưới đây là thông tin JSON đã được bóc tách:"*).
3. Thêm lời kết/ghi chú ở cuối (ví dụ: *"Chúc bạn một ngày tốt lành!"*).

Ký tự rác ngoài chuỗi JSON chuẩn làm cho Jackson Parser của Java bị ném ngoại lệ `JsonParseException` hoặc `JsonMappingException` khi gọi phương thức `.convert()`, gây đứt gãy ứng dụng (crash).

---

## 2. Prompt Nâng Cao Hoàn Chỉnh (Optimized Prompt)

Dưới đây là đoạn Prompt nâng cao đã được cấu trúc bài bản theo 5 thành phần chuẩn (Role, Goal, Context, Strict Constraints, Output Format Instructions) để ép mô hình trả về JSON thuần:

```text
[SYSTEM ROLE]
Bạn là một trợ lý AI chuyên gia trích xuất dữ liệu tự động với độ chính xác tuyệt đối, hoạt động như một REST API backend parser. Nhiệm vụ duy nhất của bạn là chuyển đổi dữ liệu thô sang định dạng JSON hợp lệ để hệ thống máy tính giải tuần tự hóa (deserialization).

[GOAL]
Trích xuất chính xác thông tin tên khách hàng (customer name) và số điện thoại (phone number) từ đoạn văn bản email được cung cấp trong biến {email}.

[CONTEXT]
Đoạn văn bản email thô đầu vào:
---
{email}
---

[STRICT CONSTRAINTS]
1. CHỈ TRẢ VỀ CHUỖI JSON THUẦN (PURE RAW JSON STRING).
2. KHÔNG ĐƯỢC bọc kết quả trong bất kỳ thẻ Markdown fence/code block nào (KHÔNG dùng ```json hay ```).
3. KHÔNG ĐƯỢC thêm bất kỳ lời chào, lời dẫn dắt, giải thích, hay câu kết luận nào trước hoặc sau chuỗi JSON.
4. Ký tự đầu tiên của câu trả lời PHẢI LÀ dấu mở ngoặc nhọn `{`.
5. Ký tự cuối cùng của câu trả lời PHẢI LÀ dấu đóng ngoặc nhọn `}`.
6. Nếu thông tin nào không tìm thấy trong email, hãy để giá trị tương ứng là `null` hoặc chuỗi rỗng `""`.
7. Đảm bảo tất cả các khóa (keys) và giá trị (values) tuân thủ đúng chuẩn JSON RFC 8259.

[OUTPUT FORMAT INSTRUCTIONS]
Hãy tuân thủ nghiêm ngặt cấu trúc JSON Schema dưới đây:
{formatInstructions}
```

---

## 3. Các câu lệnh ràng buộc (Constraints) cụ thể & mạnh mẽ

Để triệt tiêu triệt để hiện tượng AI tự ý thêm markdown block hoặc lời bình luận:

1. **Ràng buộc định dạng ký tự biên (Boundary Anchor Constraints):**
   - *"Ký tự đầu tiên của câu trả lời PHẢI LÀ dấu mở ngoặc nhọn `{`."*
   - *"Ký tự cuối cùng của câu trả lời PHẢI LÀ dấu đóng ngoặc nhọn `}`."*
   - **Tác dụng:** Loại bỏ hoàn toàn khả năng AI chèn thêm câu mở đầu (dẫn dắt) hoặc thẻ markdown ` ```json ` ở đầu câu.

2. **Ràng buộc cấm Markdown (Anti-Markdown Block Constraints):**
   - *"KHÔNG ĐƯỢC bọc kết quả trong bất kỳ thẻ Markdown fence/code block nào (KHÔNG dùng \`\`\`json hay \`\`\`)."*
   - **Tác dụng:** Trực tiếp cấm AI sinh ra các ký tự backticks (```), thứ thường xuyên gây ra lỗi parse ở Jackson.

3. **Ràng buộc định danh vai trò xử lý (Role-play Constraint):**
   - *"Bạn hoạt động như một REST API backend parser..."*
   - **Tác dụng:** Ép LLM chuyển trạng thái giao tiếp từ "Trò chuyện với con người" sang "Truyền nhận dữ liệu giữa các máy tính với nhau" (Machine-to-Machine API context).

---

## 4. Minh chứng chạy thực tế (Text Log / Proof of Concept)

### Giai đoạn 1: Chuẩn bị tham số
* **Giá trị biến `{email}` truyền vào:**
  > `"Xin chào shop, tôi tên là Tran Van A. Tôi muốn đặt mua hàng, số điện thoại liên hệ của tôi là 0912345678. Giao cho tôi trong giờ hành chính nhé. Cảm ơn!"`

* **Giá trị biến `{formatInstructions}` (Do `BeanOutputConverter.getFormatInstructions()` trong Java sinh ra):**
  > `"The output should be formatted as a JSON instance that conforms to the JSON schema below.\nAs an example, for the schema {\"properties\": {\"foo\": {\"type\": \"string\"}}, \"required\": [\"foo\"]}\nthe object {\"foo\": \"bar\"} is a well-formatted instance.\n\nHere is the output schema:\n```\n{\"type\":\"object\",\"properties\":{\"name\":{\"type\":\"string\",\"description\":\"Tên khách hàng\"},\"phone\":{\"type\":\"string\",\"description\":\"Số điện thoại khách hàng\"}},\"required\":[\"name\",\"phone\"]}\n```"`

---

### Giai đoạn 2: Text log giao tiếp thực tế với AI

```text
==================================== PROMPT SENT TO AI ====================================
[SYSTEM ROLE]
Bạn là một trợ lý AI chuyên gia trích xuất dữ liệu tự động với độ chính xác tuyệt đối, hoạt động như một REST API backend parser. Nhiệm vụ duy nhất của bạn là chuyển đổi dữ liệu thô sang định dạng JSON hợp lệ để hệ thống máy tính giải tuần tự hóa (deserialization).

[GOAL]
Trích xuất chính xác thông tin tên khách hàng (customer name) và số điện thoại (phone number) từ đoạn văn bản email được cung cấp trong biến {email}.

[CONTEXT]
Đoạn văn bản email thô đầu vào:
---
Xin chào shop, tôi tên là Tran Van A. Tôi muốn đặt mua hàng, số điện thoại liên hệ của tôi là 0912345678. Giao cho tôi trong giờ hành chính nhé. Cảm ơn!
---

[STRICT CONSTRAINTS]
1. CHỈ TRẢ VỀ CHUỖI JSON THUẦN (PURE RAW JSON STRING).
2. KHÔNG ĐƯỢC bọc kết quả trong bất kỳ thẻ Markdown fence/code block nào (KHÔNG dùng ```json hay ```).
3. KHÔNG ĐƯỢC thêm bất kỳ lời chào, lời dẫn dắt, giải thích, hay câu kết luận nào trước hoặc sau chuỗi JSON.
4. Ký tự đầu tiên của câu trả lời PHẢI LÀ dấu mở ngoặc nhọn `{`.
5. Ký tự cuối cùng của câu trả lời PHẢI LÀ dấu đóng ngoặc nhọn `}`.
6. Nếu thông tin nào không tìm thấy trong email, hãy để giá trị tương ứng là `null` hoặc chuỗi rỗng `""`.
7. Đảm bảo tất cả các khóa (keys) và giá trị (values) tuân thủ đúng chuẩn JSON RFC 8259.

[OUTPUT FORMAT INSTRUCTIONS]
Hãy tuân thủ nghiêm ngặt cấu trúc JSON Schema dưới đây:
The output should be formatted as a JSON instance that conforms to the JSON schema below.
As an example, for the schema {"properties": {"foo": {"type": "string"}}, "required": ["foo"]}
the object {"foo": "bar"} is a well-formatted instance.

Here is the output schema:
```
{"type":"object","properties":{"name":{"type":"string","description":"Tên khách hàng"},"phone":{"type":"string","description":"Số điện thoại khách hàng"}},"required":["name","phone"]}
```
===========================================================================================

================================== RAW AI OUTPUT RETURNED ==================================
{"name": "Tran Van A", "phone": "0912345678"}
===========================================================================================
```

---

### Giai đoạn 3: Kết luận kiểm chứng
Dữ liệu JSON do AI trả về hoàn toàn sạch: `{"name": "Tran Van A", "phone": "0912345678"}`.  
Không chứa bất kỳ thẻ ` ```json `, không có lời mở đầu hay kết luận. Khi chuyển dữ liệu này qua `BeanOutputConverter.convert()` trong Java, hàm `.convert()` hoạt động trơn tru và trả về Java POJO/Record chính xác mà không gặp lỗi rác định dạng.
