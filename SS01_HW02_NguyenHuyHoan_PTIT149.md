1. Nội dung Prompt sau khi tối ưu
   Prompt: "Bạn là một Backend Developer, giải thích ngắn gọn logic rẽ nhánh của hàm checkLevel dưới đây, chỉ rõ điều kiện để khách hàng đạt hạng 'VIP' và trường hợp nào họ sẽ nhận hạng 'Standard'."

2. Đoạn phản hồi nhận được từ AI (Mẫu câu trả lời)
   Chào bạn, dưới đây là giải thích logic của hàm checkLevel dưới góc nhìn của một Backend Developer:

Phân tích Logic rẽ nhánh:
Hàm này sử dụng cấu trúc điều kiện if để phân loại hạng thành viên dựa trên tham số đầu vào là số điểm tích lũy (points). Logic được chia thành 2 nhánh rõ rệt:

Nhánh 1 (Hạng VIP): Nếu số điểm của khách hàng lớn hơn hoặc bằng 1000 (points >= 1000), hệ thống sẽ lập tức trả về chuỗi "VIP" và kết thúc hàm.

Nhánh 2 (Hạng Standard): Nếu số điểm nhỏ hơn 1000 (tất cả các trường hợp còn lại, bao gồm cả điểm số âm nếu không có ràng buộc dữ liệu đầu vào), câu lệnh if không được thỏa mãn. Luồng xử lý sẽ đi xuống dòng lệnh cuối cùng và trả về chuỗi "Standard".

Góp ý từ Backend (Optional):
Trong thực tế, bạn nên bổ sung thêm bước kiểm tra dữ liệu đầu vào (Validation) để đảm bảo points không bị âm (points < 0), tránh trường hợp dữ liệu lỗi hệ thống vẫn ghi nhận là hạng "Standard".
