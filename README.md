<p align="center"><img src="assets/banner-public.svg" alt="TTMod252 Banner" width="100%"></p>

<p align="center">
  <a href="https://dotnet.microsoft.com/"><img alt=".NET 8" src="https://img.shields.io/badge/.NET-8-512BD4?style=for-the-badge"></a>
  <a href="https://unity.com/"><img alt="Unity 6 IL2CPP" src="https://img.shields.io/badge/Unity-6%20IL2CPP-000000?style=for-the-badge"></a>
  <a href="https://docs.bepinex.dev/"><img alt="BepInEx 6" src="https://img.shields.io/badge/BepInEx-6-7C3AED?style=for-the-badge"></a>
  <a href="https://github.com/LeThaiToan2k4/TTMOD252_WinformDashboard"><img alt="NRO v2.5.2" src="https://img.shields.io/badge/NRO-v2.5.2-20A36A?style=for-the-badge"></a>
  <a href="README_SOURCE.md"><strong>Tài liệu nguồn & kiến trúc →</strong></a>
</p>

# Hướng dẫn người dùng

**TTMod252** là dashboard companion cạnh game **Ngọc Rồng Online v2.5.2** (`Dragonboy252.exe`) qua **QLTK**. Cổng bridge chạy ngầm; giao diện 100% offline, không thêm HUD che game và không phụ thuộc CDN.

## Giao diện & trải nghiệm

- **Gaming Glassmorphism:** theme **Dark** (Obsidian Neon-Emerald Glass) và **Light** (Warm Cream Glass) có viền Neon Green đặc trưng.
- **Dọc:** bố cục side-docked gọn, mặc định `465 x 860 px`.
- **Tablet:** bố cục rộng mặc định `880 x 753 px`, gồm 2 hàng full 5 ô trong Túi Đồ.
- Nút **Ghim** bật/tắt Always-on-Top; titlebar DWM đồng bộ với theme hiện tại.
- Thu nhỏ cửa sổ Dashboard sẽ suspend WebView2 và tạm dừng đẩy UI, trong khi automation Bridge trong game vẫn chạy.
- Có thể chuyển tài khoản QLTK ngay trong sidebar; global settings dùng chung, phần setting của từng nhân vật keyed theo tên nhân vật.

<!-- Screenshot: Dark - Dọc. Thêm ảnh thật vào assets/. -->
<!-- Screenshot: Light - Trắng Kem. Thêm ảnh thật vào assets/. -->
<!-- Screenshot: Tablet - Túi Đồ. Thêm ảnh thật vào assets/. -->

## Tính năng theo 5 tab

### 1. Up Đệ

Header hiển thị HP/KI, map/khu, tọa độ `X-Y`, tên nhân vật và huy hiệu hệ `TĐ`/`NM`/`XD`. Tab theo dõi `SM`, `SM/giờ`, `TN`, `TL`, `HP`, `KI`, `SĐ`, `Giáp`.

Các công tắc độc lập theo nhân vật:
- **Đánh phụ Skill 2:** hỗ trợ standing Skill 2 ở mọi khoảng cách.
- **Tự ăn đậu thần:** khi đệ phát tín hiệu đói/yếu máu.
- **Tự bật Khiên (19):** kích hoạt ngay khi hồi chiêu.
- **Tự TTNL (8 - Xayda):** có guard tránh gồng chồng nhau.
- **Tự Hồi Sinh (7 - Namếc):** kích hoạt ngay khi hồi chiêu.

### 2. Boss

- Nhật ký spawn Boss im lặng, tối đa 5 mục mới nhất; hiển thị tên, map, thời gian trôi qua và khu phát hiện.
- Bảng Boss/người chơi có hệ, clan, cờ, tên và HP.
- **Chọn:** đường dẫn vàng `0xFFD60A` và đánh dấu ô chọn.
- **Focus:** đường đỏ `0xFF2E4C` + khung đỏ; không teleport hay di chuyển nhân vật.
- **Giữ khóa Boss:** tự khóa Boss sống và tự dừng khi mục tiêu biến mất hoặc người dùng chuyển sang người chơi thường.

### 3. Túi Đồ

**Đang mặc** và **Hành trang** hỗ trợ xem danh sách, lưới, chi tiết vật phẩm và sprite thật trong game:
- Hiển thị `[ID]`, Sao Pha Lê, HSD, Vàng/Ngọc xanh/Hồng ngọc và option.
- Nút **Thêm #ID vào ID vứt** thêm template ID vào danh sách dùng chung một chạm.

#### Sub-tab Auto Nhặt
- Bật/tắt theo từng nhân vật, bán kính `50-400 px`, mặc định `150 px`.
- Theo dõi Vàng đã nhặt, ước tính Vàng/giờ, thời gian phiên và toàn bộ item đã nhặt.
- Gom item theo `TemplateId` kèm sprite và số lượng; nút **Đặt lại** reset phiên loot.
- **ID Chặn Nhặt & Tự Vứt** dùng chung mọi account và hoạt động kể cả khi bật Bùa Thu Hút.

### 4. Tiện Ích

- **Ve Chai (x/200):** Dashboard hoặc chat `vechai`; tự mua/bán 200 vòng bằng vàng, chỉ nhận item có giá Vàng dương và không có giá Ngọc/Hồng ngọc. Tự dừng ở thiếu vàng, đầy túi, đóng shop hoặc timeout.
- **Auto Bay:** Dashboard hoặc chat `autobay`; bay cao, tránh portal/waypoint và đảo chiều trong segment an toàn.

### 5. Cài Đặt

- Theme, layout Dọc/Tablet, Ghim, chế độ suspend WebView2 và reset/mở thư mục cấu hình.
- Cấu hình lưu tại `%LocalAppData%\TTMod252_Dashboard\config.json`.
- Global: theme, layout, Ghim, suspend, bán kính nhặt, danh sách ID chặn/vứt, Focus/Lock Boss.
- Per-character: 5 công tắc đệ tử và `Auto Pickup`.

## Đổi khu và phím tắt

- Nút **M Bảng Khu** và phím `M` trong game mở native zone UI.
- Nhập khu `0-99` rồi nhấn **Vào** để gọi `requestChangeZone`.
- `M` không hoạt động khi chat, dialog hoặc panel đang mở.

| Thao tác | Cách dùng | Hành vi |
|---|---|---|
| `M` | Phím trong game | Mở bảng khu an toàn |
| `vechai` | Chat trong game | Bật/dừng Ve Chai |
| `autobay` | Chat trong game | Bật/dừng Auto Bay |
| `--self-check` | CLI Dashboard | Chạy kiểm tra nội bộ, exit `0` khi pass |

## Cài đặt nhanh

Yêu cầu: Windows 10/11 x64, NRO v2.5.2, BepInEx 6 IL2CPP, .NET 8 Desktop Runtime và Microsoft Edge WebView2 Runtime.

1. Chạy game ít nhất một lần để sinh `BepInEx\interop`.
2. Copy `TTMod252.Bridge.dll` và `TTMod252.Shared.dll` vào `BepInEx\plugins\`.
3. Mở game qua QLTK.
4. Chạy `TTMod252.Dashboard.exe`.
5. Chọn account trong sidebar; kết nối Named Pipe `\\.\pipe\TTMod252_Hub` tự động.

## Log và khắc phục

- Bridge: `BepInEx\LogOutput.log`.
- Dashboard startup/shutdown: `%LocalAppData%\TTMod252_Dashboard\startup-error.log`.
- Cấu hình: `%LocalAppData%\TTMod252_Dashboard\config.json`; file không đọc được được sao lưu thành `config.json.bad`.
- Sprite vật phẩm: `%LocalAppData%\TTMod252_Dashboard\ItemIcons\`.
- Xóa `config.json` để reset cấu hình; xóa `ItemIcons` để tái tạo cache sprite.

## Phạm vi cố ý không thực hiện

TTMod252 không can thiệp vanilla Auto Train/Auto Item, không tích hợp Xmap/Goback/Teleport.


