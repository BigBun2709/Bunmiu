# Hướng dẫn đưa "Bunmiu cứu Hoàng tử" lên App Store (iPhone)

Tài liệu này hướng dẫn từng bước, dành cho người chưa từng phát hành app.
Thời gian tổng cộng: khoảng **3–7 ngày** (phần lớn là chờ Apple duyệt).

---

## 0. Cần chuẩn bị gì?

| Thứ cần có | Ghi chú |
|---|---|
| **Apple ID** có bật xác minh 2 bước | Dùng Apple ID của anh trên iPhone |
| **Apple Developer Program** | **99 USD/năm** (khoảng 2,5 triệu đồng), thẻ Visa/Mastercard |
| **iPhone** | Để cài thử game qua TestFlight trước khi phát hành |
| **Máy Mac** | *Không bắt buộc* — nếu không có Mac, dùng **Codemagic** (máy Mac đám mây, miễn phí 500 phút/tháng) |

Thông tin đã cài sẵn trong dự án:

| Mục | Giá trị |
|---|---|
| Bundle ID (mã định danh app) | `com.bigbun2709.bunmiu` |
| Tên dưới biểu tượng | `Bunmiu` |
| Tên trên App Store | `Bunmiu cứu Hoàng tử` |
| Phiên bản | `1.0` |
| Thiết bị | iPhone (chạy được trên iPad ở chế độ phóng to), màn hình ngang |

---

## 1. Đăng ký Apple Developer Program (1–2 ngày)

**Cách nhanh nhất (trên iPhone):**
1. Tải app **Apple Developer** từ App Store.
2. Mở app → **Account** → đăng nhập Apple ID → **Enroll Now**.
3. Chọn **Individual / Cá nhân** (dùng tên thật của anh; tên này sẽ hiện là "nhà phát triển" trên App Store).
4. Chụp CCCD/hộ chiếu theo hướng dẫn, thanh toán 99 USD.
5. Chờ email xác nhận "Welcome to the Apple Developer Program" (thường vài giờ đến 2 ngày).

> Nếu muốn tên hiển thị là tên công ty thì chọn **Organization** — cần mã số D-U-N-S, lâu hơn (1–2 tuần).

---

## 2. Tạo mã định danh app (Bundle ID)

1. Vào **https://developer.apple.com/account** → **Certificates, IDs & Profiles** → **Identifiers** → nút **+**.
2. Chọn **App IDs** → **Continue** → **App** → **Continue**.
3. **Description:** `Bunmiu` — **Bundle ID:** chọn **Explicit**, gõ đúng: `com.bigbun2709.bunmiu`
4. Không cần tích thêm tính năng nào → **Continue** → **Register**.

---

## 3. Tạo app trên App Store Connect

1. Vào **https://appstoreconnect.apple.com** → **Apps (Ứng dụng)** → nút **+** → **New App**.
2. Điền:
   - **Platforms:** iOS
   - **Name:** `Bunmiu cứu Hoàng tử` (nếu bị trùng, thử `Bunmiu: Cứu Hoàng Tử`)
   - **Primary Language:** Vietnamese
   - **Bundle ID:** chọn `com.bigbun2709.bunmiu`
   - **SKU:** `bunmiu001`
   - **User Access:** Full Access
3. Bấm **Create**.

---

## 4. Build app và tải lên Apple

Chọn **một** trong hai cách:

### Cách A — KHÔNG có máy Mac: dùng Codemagic (khuyên dùng)

**4A.1. Tạo khoá API để Codemagic được phép tải app lên Apple**
1. App Store Connect → **Users and Access** → tab **Integrations** → **App Store Connect API** → **Team Keys**.
   (Lần đầu có thể phải bấm **Request Access** rồi đồng ý điều khoản.)
2. Bấm **+** → Name: `Codemagic` → Access: **App Manager** → **Generate**.
3. Ghi lại **Issuer ID** (dòng trên cùng) và **Key ID**.
4. Bấm **Download** để tải file `AuthKey_XXXX.p8` — **chỉ tải được 1 lần**, cất cẩn thận, không gửi cho ai.

**4A.2. Kết nối Codemagic**
1. Vào **https://codemagic.io** → **Sign up** → **Sign up with GitHub** (tài khoản BigBun2709).
2. **Add application** → **GitHub** → chọn kho **BigBun2709/Bunmiu** → loại dự án: **Ionic Capacitor App** (hoặc *Other*) → Codemagic sẽ tự đọc file `codemagic.yaml` có sẵn trong kho.
3. Vào **Team settings** (biểu tượng bánh răng) → **Integrations** → **Developer Portal** → **Manage keys** → **Add key**:
   - **App Store Connect API key name:** `Bunmiu ASC` ← *phải gõ đúng y hệt*
   - **Issuer ID**, **Key ID**: dán từ bước 4A.1
   - **API key:** tải lên file `.p8`
4. Vẫn trong Team settings → **Code signing identities**:
   - Tab **iOS certificates** → **Generate certificate** → chọn key `Bunmiu ASC` → loại **Apple Distribution** → **Create** → đặt tên tham chiếu `bunmiu_dist` → lưu.
   - Mở **https://developer.apple.com/account/resources/profiles/list** → **+** → **App Store Connect** (mục Distribution) → chọn App ID `com.bigbun2709.bunmiu` → chọn chứng chỉ vừa tạo → đặt tên `Bunmiu App Store` → **Generate**.
   - Quay lại Codemagic → tab **iOS provisioning profiles** → **Fetch profiles** → chọn `Bunmiu App Store` → **Download selected**.

**4A.3. Bấm build**
1. Mở app **Bunmiu** trong Codemagic → **Start new build** → chọn workflow **"Bunmiu iOS → App Store"** → **Start build**.
2. Chờ 10–20 phút. Thành công thì app tự được gửi lên **TestFlight**.
3. Nếu lỗi: bấm vào bước bị đỏ, chụp màn hình gửi cho Claude để sửa.

### Cách B — CÓ máy Mac

1. Cài **Xcode** từ Mac App Store, cài **Node.js 24** từ https://nodejs.org.
2. Mở Terminal:
   ```bash
   git clone https://github.com/BigBun2709/Bunmiu.git
   cd Bunmiu
   npm install
   npx cap sync ios
   npx cap open ios
   ```
3. Trong Xcode: chọn dự án **App** → tab **Signing & Capabilities** → tích **Automatically manage signing** → **Team:** chọn tài khoản Apple Developer của anh.
4. Thanh trên cùng chọn thiết bị **Any iOS Device (arm64)** → menu **Product → Archive**.
5. Cửa sổ Organizer hiện ra → **Distribute App** → **App Store Connect** → **Upload** → Next cho tới khi xong.

---

## 5. Chơi thử trên iPhone bằng TestFlight

1. Sau khi tải lên ~10–30 phút, App Store Connect → app Bunmiu → tab **TestFlight** sẽ thấy bản build.
2. Bấm vào bản build → mục **Export Compliance** đã được trả lời sẵn (app không dùng mã hoá đặc biệt).
3. **Internal Testing** → **+** → tạo nhóm "Gia đình" → thêm Apple ID của anh (và người thân có trong team).
4. Trên iPhone tải app **TestFlight** → mở lời mời trong email → **Install** → chơi thử.
5. Muốn cho bạn bè ngoài team thử (tối đa 10.000 người): **External Testing** → tạo nhóm → bật **Public Link** (Apple duyệt bản thử ~1 ngày).

---

## 6. Điền thông tin trang App Store

Nội dung điền sẵn (mô tả, từ khoá…) có trong file **`docs/APP-STORE-THONG-TIN.md`**.
Ảnh chụp màn hình có sẵn trong thư mục **`store/screenshots/`** (kích thước 2868×1320, đúng chuẩn iPhone 6,9 inch).

Trong App Store Connect → app Bunmiu:

1. **App Information**
   - Subtitle, Category (**Games → Adventure**, phụ: **Family**), Content Rights: *Không chứa nội dung bên thứ ba*.
   - **Age Rating** → bấm Edit, trả lời bảng câu hỏi: chỉ chọn **"Cartoon or Fantasy Violence: Infrequent/Mild"**, tất cả câu khác **None/No**. Apple sẽ tự tính độ tuổi (dự kiến 4+ hoặc 9+).
2. **Pricing and Availability** → **Free (Miễn phí)** → chọn tất cả quốc gia (hoặc chỉ Việt Nam).
3. **App Privacy**
   - **Privacy Policy URL:** link trang chính sách quyền riêng tư (xem mục 8).
   - **Data Collection** → **Get Started** → chọn **"No, we do not collect data from this app"** → Publish.
4. Trang phiên bản **1.0 Prepare for Submission**:
   - Tải 3–6 ảnh trong `store/screenshots/` (bản `vi-...` cho tiếng Việt).
     Thêm ngôn ngữ **English** (góc trên phải) rồi tải bản `en-...`.
   - Promotional Text, Description, Keywords, Support URL: dán từ `APP-STORE-THONG-TIN.md`.
   - **Build** → bấm **+** → chọn bản build đã tải lên ở bước 4.
   - **App Review Information:** điền tên, số điện thoại, email; **Sign-in required:** bỏ tích (game không cần đăng nhập).
   - **Version Release:** chọn **Manually release** (tự bấm phát hành sau khi được duyệt).

---

## 7. Gửi duyệt và phát hành

1. Bấm **Add for Review** → **Submit to App Review**.
2. Apple duyệt trong khoảng **1–3 ngày**, có email báo kết quả.
3. Khi trạng thái là **Pending Developer Release** → bấm **Release This Version**.
4. Sau vài giờ, mọi người tìm "Bunmiu" trên App Store là thấy và tải được. 🎉

### Nếu bị từ chối
Đọc lý do trong **Resolution Center**, chụp màn hình gửi Claude. Lý do hay gặp:
- Thiếu/sai link chính sách quyền riêng tư → kiểm tra link mở được công khai.
- Ảnh chụp không đúng nội dung game → dùng ảnh trong `store/screenshots/`.
- Thông tin liên hệ chưa đủ → điền email/số điện thoại ở App Review Information.

---

## 8. Chính sách quyền riêng tư & trang hỗ trợ

Apple bắt buộc có **link công khai** tới chính sách quyền riêng tư.

- Trang đã đăng: **https://claude.ai/artifact/JCXFvgVhkcDW93ZKiBi49P** (song ngữ Việt–Anh, email liên hệ: vinhnguyen.vaa@gmail.com)
- **Việc anh cần làm 1 lần:** mở link trên khi đã đăng nhập claude.ai → nút **Share/Chia sẻ** → bật chia sẻ **công khai (Public / Anyone with the link)**.
- Kiểm tra: mở link bằng trình duyệt ẩn danh (chưa đăng nhập) — thấy nội dung là được.
- Dán link này vào App Store Connect ở cả **Privacy Policy URL** và **Support URL**.
- Bản gốc của trang nằm trong `docs/privacy.html`.

---

## 9. Cập nhật phiên bản mới sau này

1. Nhờ Claude sửa game → code được lưu lên GitHub.
2. Tăng số phiên bản (ví dụ `1.1`) trong Xcode hoặc nhờ Claude sửa `MARKETING_VERSION`.
3. Codemagic → **Start new build** (số build tự tăng) → bản mới lên TestFlight.
4. App Store Connect → **+ Version** → chọn build mới → gửi duyệt.
