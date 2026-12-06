<div align="center">
✨ RenXUI Library ⁠v10.0⁠
Thư viện giao diện người dùng (UI Library) hiện đại, mượt mà với hiệu ứng Spring Physics, Aurora Ambient và hỗ trợ đầy đủ Mobile & PC.




</div>
🌟 Tính năng nổi bật
￼ 🎨 8 Bộ Theme Độc Quyền: ⁠Aurora⁠, ⁠Ember⁠, ⁠Nebula⁠, ⁠Matcha⁠, ⁠Obsidian⁠, ⁠Void⁠, ⁠Sakura⁠, ⁠Glacier⁠ hỗ trợ đổi màu trực tiếp (Real-time).
￼ 🌊 Chuyển động Vật lý (Spring Motor): Tích hợp bộ mô phỏng lò xo riêng biệt chạy trên một vòng lặp ⁠Heartbeat⁠ duy nhất, tối ưu hiệu năng tối đa.
￼ 📱 Tự động Tương thích (Responsive): Tự động nhận diện thiết bị cảm ứng (Mobile) hoặc màn hình nhỏ để thu gọn giao diện (⁠Compact Mode⁠).
￼ 🔍 Tìm kiếm Tức thì: Thanh tìm kiếm tích hợp sẵn giúp lọc nhanh các chức năng trong từng Tab.
￼ 💾 Quản lý Cấu hình & Giao diện: Tích hợp sẵn ⁠SaveManager⁠ (lưu/tải/xóa/autoload config) và ⁠InterfaceManager⁠.
￼ 🖼️ Hỗ trợ Lucide Icons: Tích hợp sẵn hàng trăm icon chuẩn Lucide, chỉ cần gọi bằng tên (ví dụ: ⁠"home"⁠, ⁠"settings"⁠, ⁠"sword"⁠).
🚀 Bắt đầu nhanh (Quick Start)
Dưới đây là đoạn mã mẫu đầy đủ để khởi tạo cửa sổ, tạo Tab, thêm các thành phần và thiết lập hệ thống lưu cấu hình:
📚 Tài liệu API Chi tiết
1. Window (Cửa sổ chính)
Khởi tạo cửa sổ chính của giao diện (chỉ được tạo 1 cửa sổ duy nhất tại một thời điểm).
Các phương thức của Window:
￼ ⁠Window:AddTab({ Title = "Tên Tab", Icon = "home" })⁠ — Thêm một tab mới vào thanh Dock bên trái.
￼ ⁠Window:SelectTab(tabOrIndex)⁠ — Chuyển sang tab chỉ định.
￼ ⁠Window:Toggle(bool)⁠ — Ẩn hoặc hiện giao diện.
￼ ⁠Window:Minimize(bool)⁠ — Thu gọn cửa sổ chỉ còn thanh tiêu đề.
￼ ⁠Window:Maximize(bool)⁠ — Phóng to toàn màn hình hoặc khôi phục kích thước.
￼ ⁠Window:SetTitle(text)⁠ / ⁠Window:SetSubTitle(text)⁠ — Cập nhật tiêu đề.
￼ ⁠Library:Destroy()⁠ — Hủy hoàn toàn UI, ngắt mọi kết nối tín hiệu và hiệu ứng Blur.
2. Cấu trúc Bố cục (Layout)
⁠Section⁠ (Nhóm chức năng)
⁠Paragraph⁠, ⁠Label⁠ & ⁠Divider⁠
3. Các Thành phần Tương tác (Elements)
🔘 Button (Nút bấm)
Hỗ trợ ⁠Style = "Primary"⁠ để tô màu Gradient nổi bật.
🔀 Toggle (Công tắc)
🎚️ Slider (Thanh trượt)
Hỗ trợ kéo thả mượt mà và nhập trực tiếp số vào ô bên phải.
⌨️ Input / Textbox (Ô nhập liệu)
📋 Dropdown (Danh sách chọn)
Tự động bật thanh tìm kiếm nếu danh sách có nhiều hơn 8 mục (hoặc ép buộc qua ⁠Search = true⁠).
🎹 Keybind (Phím tắt)
Hỗ trợ 3 chế độ hoạt động: ⁠Toggle⁠, ⁠Hold⁠, và ⁠Always⁠.
🎨 Colorpicker (Bảng chọn màu)
Hỗ trợ bảng màu HSV, thanh Hue, thanh độ trong suốt (Transparency), mã HEX, RGB và 12 màu mẫu có sẵn.
📊 ProgressBar (Thanh tiến trình)
4. Thông báo & Hộp thoại (Notifications & Dialogs)
🔔 Notify (Thông báo góc màn hình)
Các loại (⁠Type⁠): ⁠"Info"⁠, ⁠"Success"⁠, ⁠"Warning"⁠, ⁠"Error"⁠.
💬 Dialog (Hộp thoại xác nhận)
🎨 Danh sách Theme & Tùy biến
Bạn có thể thay đổi giao diện trực tiếp bằng code bất kỳ lúc nào:
Tên Theme
Phong cách màu sắc
Aurora
Xanh ngọc & Tím chàm trên nền tối sâu (Mặc định)
Ember
Cam rực & Hồng cánh sen ấm áp
Nebula
Tím tinh vân & Hồng Neon
Matcha
Xanh lá mạ & Ngọc bích dịu mắt
Obsidian
Vàng hổ phách & Cam trên nền đen tuyền
Void
Xanh Cyan & Xanh dương trên nền đen OLED
Sakura
Giao diện sáng (Light Mode) Hồng hoa anh đào
Glacier
Giao diện sáng (Light Mode) Xanh băng tuyết

🔗 Truy xuất giá trị thông qua ⁠Library.Options⁠
Mọi thành phần được gán ⁠Flag⁠ đều có thể đọc hoặc thay đổi giá trị từ bất kỳ đâu trong script:
