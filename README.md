<div align="center">
RENXUI ⁠v10.0⁠
Modern Roblox UI Library powered by shared Heartbeat Spring Physics, dynamic Aurora ambient lighting, and built-in Config & Interface managers.
⁠v10.0⁠ · ⁠PC & Mobile Responsive⁠ · ⁠8 Exclusive Themes⁠ · ⁠Built-in Lucide Icons⁠
Bắt đầu nhanh • Kiến trúc & Điểm mạnh • Tài liệu API • Save & Interface Manager • Lưu ý thực tế
</div>
🚀 Bắt đầu nhanh
⚡ Kiến trúc & Điểm mạnh
Tính năng
Chi tiết triển khai trong RenXUI
Shared Spring Motor
Tất cả hiệu ứng lò xo chạy chung qua một kết nối RunService.Heartbeat duy nhất và tự ngắt khi rảnh, giảm áp lực vòng lặp.
Single-Window Guard
Tự động hủy instance cũ nếu tồn tại trên getgenv().RenXUI hoặc ScreenGui cũ để tránh chồng giao diện khi re-execute.
Mobile & Viewport Adapt
Tự động nhận diện TouchEnabled hoặc màn hình hẹp (< 760px) để bật chế độ gọn (Compact) và điều chỉnh kích thước phù hợp.
Live Search & Overlay Lock
Lọc trực tiếp các phần tử trong tab hiện tại; tự đóng dropdown/tooltip khi cuộn trang, kéo hoặc resize cửa sổ.
Error-Safe Callbacks
Mọi callback đều đi qua SafeCallback (pcall), tự động gửi Notify loại Error nếu có lỗi runtime thay vì làm đứng script.

📖 Tài liệu API
1. Window
Thuộc tính / Phương thức
Kiểu
Mô tả
Window:AddTab(cfg)
string | table
Tạo tab mới ({ Title, Icon }). Tab đầu tiên được tự động chọn.
Window:SelectTab(tabOrIndex)
Tab | number
Chuyển sang tab theo index hoặc object tab.
Window:Toggle(state?)
boolean?
Ẩn/hiện toàn bộ Root và đồng bộ BlurEffect.
Window:Minimize(state?)
boolean?
Thu gọn cửa sổ về chiều cao thanh header.
Window:Maximize(state?)
boolean?
Phóng to toàn màn hình hoặc trả về kích thước cũ.
Window:SetTitle(text)
string
Đổi tiêu đề cửa sổ.
Window:SetSubTitle(text)
string
Đổi phụ đề cửa sổ (truyền "" để ẩn).
Window:Dialog(cfg)
table
Mở modal dialog { Title, Content, Width, Buttons }.
Library:Destroy()
function
Dọn dẹp GUI, Blur, signals, motors và giải phóng getgenv().RenXUI.
Library:OnUnload(fn)
function
Đăng ký callback chạy ngay khi Library:Destroy() được gọi.

2. Layout & Bố cục
3. Elements
Hầu hết element hỗ trợ gọi theo 2 cách:
￼ Có Flag (để lưu config & truy cập ⁠Library.Options[flag]⁠): ⁠Section:AddToggle("FlagName", { ... })⁠
￼ Không Flag: ⁠Section:AddToggle({ ... })⁠
Button
Toggle
Slider
Input (alias: ⁠AddTextbox⁠)
Dropdown (alias: ⁠AddMultiDropdown⁠)
Keybind
Colorpicker (alias: ⁠AddColorPicker⁠)
ProgressBar
4. Notifications & Theme API
8 Theme có sẵn: ⁠Aurora⁠, ⁠Ember⁠, ⁠Nebula⁠, ⁠Matcha⁠, ⁠Obsidian⁠, ⁠Void⁠, ⁠Sakura⁠, ⁠Glacier⁠.
💾 SaveManager & InterfaceManager
Cả hai manager đều yêu cầu executor có hỗ trợ file system (⁠writefile⁠, ⁠readfile⁠, ⁠isfile⁠, ⁠isfolder⁠, ⁠makefolder⁠, ⁠listfiles⁠, ⁠delfile⁠).
⚠️ Lưu ý thực tế
￼ Đặt ⁠Flag⁠ cho element cần lưu config: Các element không có ⁠Flag⁠ sẽ không được ⁠SaveManager⁠ ghi vào ⁠.json⁠.
￼ Chế độ ⁠Always⁠ của ⁠Keybind⁠: ⁠Key:GetState()⁠ luôn trả về ⁠true⁠, trong khi nhấn đúng phím gán sẽ vẫn gọi ⁠Callback(true)⁠.
￼ Khi executor thiếu file system: ⁠InterfaceManager⁠ và ⁠SaveManager⁠ vẫn dựng giao diện bình thường nhưng sẽ bỏ qua việc đọc/ghi file trên đĩa.
