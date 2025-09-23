# 🍽️ Digisin - Restaurant Management System

Hệ thống quản lý nhà hàng số hoàn chỉnh với giao diện web responsive, được xây dựng bằng **HTML, CSS, JavaScript** và tích hợp **Firebase + payOS**.

---

## ✨ Điểm nổi bật

- **4 Dashboard chuyên biệt**: Waiter, Chef, Cashier, Manager với giao diện tối ưu  
- **Quản lý đơn hàng real-time**: Đồng bộ trạng thái đơn hàng theo thời gian thực  
- **Hệ thống thanh toán đa dạng**: Tiền mặt, payOS QR  
- **Firebase Integration**: Database real-time với Firestore  
- **Báo cáo và analytics**: Export Excel, PDF với visualization charts  
- **Quản lý nhân viên**: CRUD operations và phân quyền  
- **Kiểm soát kho**: Theo dõi nguyên liệu với cảnh báo tự động  
- **Tính thuế VAT**: Hệ thống tính thuế linh hoạt  
- **Performance Optimization**: Load balancing và caching  

---

## 🏗️ Cấu trúc dự án

```bash
Digisin/
├── index.html                      # Landing page chính
├── script.js                       # Main JavaScript logic
├── styles.css                      # Global styles
├── server.js                       # Node.js backend server
├── package.json                    # Node.js dependencies
├── vercel.json                     # Vercel deployment config
├── assets/                         # Static assets
│   ├── favicon.ico                 # Website icon
│   └── placeholder-food.jpg        # Default food image
├── dashboard/                      # Dashboard interfaces
│   ├── waiter-dashboard.html       # Waiter interface
│   ├── waiter-dashboard.js         # Waiter logic
│   ├── chef-dashboard.html         # Chef interface
│   ├── chef-dashboard.js           # Chef logic
│   ├── cashier-dashboard.html      # Cashier interface
│   ├── cashier-dashboard.js        # Cashier logic
│   ├── manager-dashboard.html      # Manager interface
│   └── manager-dashboard.js        # Manager logic
├── admin/                          # Admin initialization tools
│   ├── init-menu.html              # Menu initialization
│   ├── init-inventory.html         # Inventory setup
│   ├── init-finance.html           # Finance setup
│   └── initialize-firebase.html    # Firebase initialization
├── config/                         # Configuration files
│   ├── firebase-config.js          # Firebase configuration
│   ├── app-config.js               # Application settings
│   ├── payos-config.js             # payOS payment settings
│   └── firestore.rules             # Firestore security rules
├── api/                            # API endpoints
│   └── payos/                      # payOS webhook handlers
├── payos-render-server/            # payOS server deployment
├── docs/                           # Documentation
│   ├── payos-integration-guide.md  # payOS integration guide
│   ├── system-settings-guide.md    # System configuration
│   └── tax-settings-guide.md       # VAT settings guide
├── scripts/                        # Utility scripts
└── src/                            # Source components
    ├── components/                 # Reusable UI components
    └── utils/                      # Helper functions
```

---

## 🚀 Bắt đầu nhanh

### Yêu cầu hệ thống

- **Node.js (mới nhất)**: https://nodejs.org/en  
- **Web browser**: Chrome 90+, Firefox 88+, Safari 14+, Edge 90+  
- **Firebase Account**: để sử dụng Firestore database  
- **payOS Account** (tùy chọn): https://payos.vn/  
- **Python (mới nhất)**: https://www.python.org/  

### Cài đặt

**Fix lỗi PowerShell khi chạy `npm` hoặc `node` (lỗi như hình dưới):**

```powershell
Set-ExecutionPolicy RemoteSigned -Scope CurrentUser
```

Sau đó nhấn **A** và Enter.  

<img width="1018" height="171" alt="image" src="https://github.com/user-attachments/assets/bc12f4f8-afa2-4ade-9b3f-6b610d4f05d5" />

---

1. **Clone repository**  

- Cách 1:  
```bash
git clone https://github.com/hieuthanh1209/Digisin.git
```

- Cách 2: Tải file `.zip` về máy và giải nén  

<img width="841" height="409" alt="image" src="https://github.com/user-attachments/assets/600e090e-862a-42f2-b443-d195e14a106b" />

2. **Cài đặt dependencies**  

```bash
npm install
```

3. **Cấu hình Firebase**  

- Tạo project mới trên [Firebase Console](https://console.firebase.google.com)  
- Copy config vào `config/firebase-config.js`  
- Import rules từ `config/firestore.rules`  

4. **Cấu hình payOS**  

⚠️ **Không thêm tài khoản ngân hàng chính vào payOS**.  
- Đăng ký tài khoản tại [payOS.vn](https://payos.vn)  
- Thêm **Client ID, API Keys, Checksum ID** vào `payos-simple-server.js`  

> **Bonus**: có thể ủng hộ bằng mã mời khi mở tài khoản ngân hàng  
> - KienLongBank: `RH1K5A`  
> - MBBank: `0969864739`  
> 감사합니다 😙  

5. **Khởi động ứng dụng**

```bash
node payos-simple-server.js
npm start
```

6. **Truy cập ứng dụng**  
- Main app: `http://localhost:(port)`

---

## 📱 Dashboard Interfaces & Features

### 👨‍💼 Waiter Dashboard
- Quản lý bàn (sơ đồ, trạng thái, tách/ghép bàn)  
- Quản lý order (tạo, xác nhận, tìm kiếm, lọc)  

### 👨‍🍳 Chef Dashboard
Workflow 4 giai đoạn:  
1. Chờ xử lý  
2. Đang chế biến  
3. Sẵn sàng  
4. Đã phục vụ  

### 💰 Cashier Dashboard
- Nhiều hình thức thanh toán (tiền mặt, QR payOS)  
- Áp dụng mã giảm giá  
- In hóa đơn  
- Xem lịch sử  

### 📊 Manager Dashboard
- Quản lý nhân viên  
- Quản lý thu chi  
- Quản lý thực đơn  
- Quản lý kho  
- Báo cáo & thống kê  

---

## 💳 payOS Integration

### 🔗 QR Payment System

Tích hợp **payOS** để thanh toán QR code nhanh chóng.  

**Tính năng chính:**
- QR Code Payment  
- Real-time Status  
- VietQR Support  
- Webhook Integration  
- Security (mã hóa, xác thực)  

**Cấu hình `payos-simple-server.js`:**

```javascript
const PAYOS_CONFIG = {
    CLIENT_ID: "your-client-id",
    API_KEY: "your-api-key", 
    CHECKSUM_KEY: "your-checksum-key",
    SANDBOX: true // false for production
};
```

---

## 🛠️ Tech Stack

**Frontend**: HTML5, CSS3, JS ES6+, Bootstrap 5.3, FontAwesome, Chart.js  
**Backend**: Node.js, Firebase (Firestore, Auth)  
**Payment**: payOS SDK 2.0, Webhook  
**Dev Tools**: ESLint, Prettier, Webpack, Vercel  
**Libraries**: Axios, QRCode.js, jsPDF, SheetJS, Moment.js, SweetAlert2, DataTables  

---

## 📝 License

This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file.

✅ Commercial use  
✅ Modification  
✅ Distribution  
✅ Private use  
❌ Warranty  
❌ Liability  

---

## 🆘 Support & Contact

**Developer**: @hieuthanh1209  
**Email**: thanhhieu5100@gmail.com  
**Repository**: https://github.com/hieuthanh1209/Digisin  

### Báo cáo bảo mật
1. **KHÔNG** tạo public issue  
2. Gửi email trực tiếp: `thanhhieu5100@gmail.com`  
3. Cung cấp chi tiết vulnerability  
4. Chờ phản hồi trước khi công bố  

---

⭐ **Star** repo nếu bạn thấy hữu ích    
📢 **Share** cho bạn bè
