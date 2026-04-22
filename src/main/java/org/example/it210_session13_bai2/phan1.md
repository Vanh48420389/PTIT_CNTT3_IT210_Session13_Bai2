1. Tại sao Hibernate bắt buộc phải có @Id?
   Hibernate quản lý các đối tượng Java trong một vùng nhớ gọi là Persistence Context. Để làm được điều này, nó cần một cơ chế để phân biệt các đối tượng với nhau:

Định danh duy nhất: @Id đánh dấu trường dữ liệu đóng vai trò là Khóa chính trong Database.

Quản lý trạng thái: Khi bạn gọi lệnh save() hay update(), Hibernate dựa vào ID để biết nên tạo câu lệnh INSERT (nếu ID trống) hay UPDATE (nếu ID đã tồn tại).

Tra cứu: Các hàm như session.get(Medicine.class, id) sẽ không thể hoạt động nếu không biết cột nào là cột định danh.

2. Cách cấu hình tên bảng khác với tên Class
   Mặc định, Hibernate sẽ dùng chiến lược đặt tên (Naming Strategy) để biến tên Class thành tên bảng (ví dụ: Medicine -> medicine). Để thay đổi theo yêu cầu của bệnh viện là medicines (số nhiều, viết thường), chúng ta sử dụng Annotation: