# UET Handbook Chatbot

Dự án nhóm thử nghiệm chatbot hỏi đáp tiếng Việt về Sổ tay sinh viên Trường Đại học Công nghệ (UET). Chatbot dùng n8n để tìm các đoạn liên quan rồi trả lời dựa trên nội dung truy xuất, kèm Chương/Điều khi tài liệu có ghi. Đây không phải chatbot chính thức của trường.

**Phần Lộc thực hiện:** hai workflow n8n cho nạp tài liệu và hỏi đáp. Dữ liệu, đánh giá và demo là công sức của cả nhóm.

## Workflow

| Tệp | Vai trò |
| --- | --- |
| [01-ingest-handbook.json](workflows/01-ingest-handbook.json) | Nhận tệp qua n8n Form, chia đoạn và tạo embedding bằng Cohere, rồi nạp vào Simple Vector Store. |
| [02-chatbot-rag.json](workflows/02-chatbot-rag.json) | Dùng Gemini để trả lời dựa trên các đoạn truy xuất từ kho dữ liệu. |

## Chạy thử trong n8n

1. [Import](https://docs.n8n.io/workflows/export-import/) hai tệp JSON vào cùng một instance n8n. Thêm credentials Cohere và Google Gemini trong n8n rồi gán cho các node tương ứng. Nếu model Gemini lưu trong workflow không có trên tài khoản của bạn, chọn model có sẵn trong node Gemini.
2. Hai workflow phải dùng cùng một memory key và model embedding. Nếu dùng chung instance với dự án khác, đặt một key thử riêng ở **cả hai workflow**: workflow nạp được cấu hình để xóa dữ liệu cũ của key đó trước khi nạp lại.
3. Chạy thử workflow nạp, mở form ở chế độ thử và tải lên tệp TXT do bạn chuẩn bị. Bản công khai không chứa bộ dữ liệu của nhóm. Nguồn tham khảo: [Sổ tay sinh viên UET](https://handbook.uet.vnu.edu.vn/).
4. Mở Chat của workflow hỏi đáp trong n8n và hỏi một câu có đáp án trong tệp. Đối chiếu phần trả lời và trích dẫn; với câu ngoài nội dung tệp, bot nên nói không đủ thông tin.

Workflow được để ở trạng thái chưa kích hoạt và không bật chat công khai. [Simple Vector Store](https://docs.n8n.io/integrations/builtin/cluster-nodes/root-nodes/n8n-nodes-langchain.vectorstoreinmemory/) lưu trong bộ nhớ, nên cần nạp lại dữ liệu sau khi n8n khởi động lại.

Repo này chỉ chia sẻ workflow và hướng dẫn, không chứa dữ liệu sổ tay, API key hay bản triển khai đang chạy.
