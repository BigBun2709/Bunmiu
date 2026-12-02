# Bunmiu cứu Hoàng tử (Bunmiu Saves the Prince)

Game đi cảnh 2D kiểu cổ điển cho điện thoại (iOS/Android), viết bằng HTML5 Canvas thuần — không dùng thư viện ngoài.
Toàn bộ hình ảnh, nhạc và âm thanh được tạo bằng code (không dùng tài nguyên có bản quyền).

- `www/index.html` — toàn bộ game (một file).
- Điều khiển: ◀ ▶ chạy, NHẢY (chạm nhanh ~3 ô, giữ lâu ~4,5 ô), BẮN (sau khi ăn Ớt). Bàn phím: ← → / SPACE / X / P.
- 15 màn khó dần, mỗi màn một cơ chế riêng (gió, lò xo, bục rơi, bục di chuyển, súng, gai, trời tối, băng trơn, trọng lực nhẹ, thanh lửa).
- Cứ 3 màn có 1 trận đánh TRÙM (Vua Nhớt, Phù Thủy Bóng Tối, Người Đá Khổng Lồ, Ong Chúa, Rồng Lửa) rồi cứu 1 hoàng tử — tổng 5 hoàng tử.
- Hệ thống MÁU 100 HP; quái yếu 3 lần, quái vừa 2 lần, quái mạnh 1 lần là thua.
- Mỗi màn đúng 1 Táo, 1 Ớt, 1 Sao, 1 Tim; 50 xu ₿ = +1 mạng. Song ngữ Việt – Anh.

## App iOS (Giai đoạn 3)

- Đóng gói bằng **Capacitor 9** (Swift Package Manager) — thư mục `ios/`. Bundle ID: `com.bigbun2709.bunmiu`.
- Chỉ màn hình ngang, toàn màn hình, iPhone (iPad chạy chế độ phóng to). Biểu tượng & màn chờ: `assets/` → `npm run assets`.
- Build trên máy Mac đám mây: `codemagic.yaml` (tự gửi lên TestFlight).
- Hướng dẫn phát hành từng bước: **[docs/HUONG-DAN-DUA-LEN-APP-STORE.md](docs/HUONG-DAN-DUA-LEN-APP-STORE.md)**
- Nội dung điền sẵn cho App Store: [docs/APP-STORE-THONG-TIN.md](docs/APP-STORE-THONG-TIN.md) · Ảnh chụp: `store/screenshots/` · Chính sách quyền riêng tư: `docs/privacy.html`

Sau khi sửa game trong `www/`: chạy `npx cap sync ios` (cần Node 24).
