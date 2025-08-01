# 🎯 Hệ Thống Tính Lương Linh Hoạt - Minimalist Theme

Một ứng dụng web hiện đại để tính lương cho nhân viên với giao diện tối giản trắng đen và tính năng đầy đủ.

## ✨ Tính Năng Chính

### 📋 **Thông Tin Nhân Viên**
- ✅ Nhập mã CL (mã công nhân) - bắt buộc
- ✅ Nhập số điện thoại - tùy chọn
- ✅ Validation tự động cho cả hai trường

### 📅 **Quản Lý Lịch Làm Việc**
- ✅ Chọn khoảng thời gian tính lương
- ✅ Tự động tính tăng ca (1h/ngày làm)
- ✅ Thêm tăng ca thủ công (2h/ngày)
- ✅ Quản lý ngày làm nửa buổi
- ✅ Quản lý ngày nghỉ không lương
- ✅ Quản lý Chủ Nhật nghỉ

### 💰 **Tính Lương Thông Minh**
- ✅ Lương ngày thường & ngày lễ
- ✅ Lương tăng ca
- ✅ Lương Chủ Nhật
- ✅ Tiền cơm theo chuyên cần
- ✅ Thưởng chuyên cần
- ✅ Thưởng làm Chủ Nhật (4 mức)
- ✅ Phụ cấp cố định
- ✅ Thưởng & phụ cấp thêm

### 🎨 **Giao Diện Hiện Đại**
- ✅ **Responsive Design** - Tương thích mọi thiết bị
- ✅ **Gradient Colors** - Màu sắc đẹp mắt
- ✅ **Smooth Animations** - Hiệu ứng mượt mà
- ✅ **Tab System** - Tổ chức thông tin rõ ràng
- ✅ **Calendar View** - Xem lịch làm việc trực quan
- ✅ **Notification System** - Thông báo thân thiện

### 📸 **Tính Năng Nâng Cao**
- ✅ **Lưu ảnh lịch làm việc** - Xuất lịch thành file PNG
- ✅ **Chế độ chỉnh sửa** - Tùy chỉnh thông số lương
- ✅ **Tự động lưu cấu hình** - Lưu giá trị chỉnh sửa vào localStorage
- ✅ **Tự động nhảy tháng** - Lịch hiển thị đúng tháng được chọn
- ✅ **Validation thông minh** - Kiểm tra dữ liệu đầu vào
- ✅ **Minimalist Theme** - Giao diện tối giản trắng đen hiện đại

## 🚀 Cách Sử Dụng

### 1. **Nhập Thông Tin Cơ Bản**
```
- Mã CL: Nhập mã công nhân (3-10 ký tự)
- Số điện thoại: Nhập số điện thoại (10-11 số)
- Ngày bắt đầu: Chọn ngày bắt đầu tính lương
- Ngày kết thúc: Chọn ngày kết thúc tính lương
```

### 2. **Quản Lý Lịch Làm Việc**
```
- Tab "Nửa buổi": Thêm ngày làm nửa buổi (sáng/chiều)
- Tab "Nghỉ không lương": Thêm ngày nghỉ không lương
- Tab "Chủ Nhật nghỉ": Chọn Chủ Nhật được nghỉ
```

### 3. **Quản Lý Thưởng & Phụ Cấp**
```
- Tab "Lương thưởng": Thêm các khoản thưởng
- Tab "Phụ cấp thêm": Thêm các khoản phụ cấp
```

### 4. **Cấu Hình Lương (Tùy chọn)**
```
- Bật "Chế độ chỉnh sửa" để tùy chỉnh:
  + Lương giờ ngày thường
  + Lương giờ tăng ca
  + Lương giờ Chủ Nhật
  + Phụ cấp cố định
  + Tiền cơm mỗi phần
  + Thưởng chuyên cần
  + Thưởng Chủ Nhật các mức
- Nhấn "Lưu Cấu Hình" hoặc tự động lưu khi thay đổi
- Cấu hình được lưu tự động và khôi phục khi vào lại web
```

### 5. **Xem Lịch & Tính Lương**
```
- Lịch làm việc hiển thị trực quan với màu sắc phân biệt
- Nút "Lưu Ảnh" để xuất lịch thành file PNG
- Nút "Tính Lương" để xem kết quả chi tiết
```

## 🎨 Màu Sắc Lịch Làm Việc - Minimalist Theme

| Màu | Ý Nghĩa |
|-----|---------|
| ⚫ **Đen** | Ngày làm việc bình thường |
| ⚪ **Xám** | Làm nửa buổi |
| 🔴 **Đỏ** | Nghỉ không lương |
| ⚫ **Đen** | Chủ Nhật làm việc |
| ⚫ **Đen** | Có tăng ca thêm |
| ⚫ **Đen** | Ngày lễ (hưởng lương) |

## 📱 Responsive Design

- **Desktop**: Layout grid với nhiều cột
- **Tablet**: Layout thích ứng
- **Mobile**: Stack layout, buttons lớn hơn, touch-friendly

## 🛠️ Công Nghệ Sử Dụng

- **HTML5** - Cấu trúc semantic
- **CSS3** - Styling hiện đại với CSS Variables
- **JavaScript ES6+** - Logic tương tác
- **Font Awesome** - Icons đẹp
- **Inter Font** - Typography hiện đại
- **html2canvas** - Xuất ảnh lịch làm việc

## 📁 Cấu Trúc File

```
Demo/
├── index.html          # File HTML chính
├── styles.css          # File CSS styling
├── script.js           # File JavaScript logic
└── README.md           # Hướng dẫn sử dụng
```

## 🎯 Tính Năng Đặc Biệt

### 🔄 **Tự Động Tính Toán**
- Tự động tính tăng ca dựa trên ngày làm việc
- Tự động tính tiền cơm theo chuyên cần
- Tự động tính thưởng Chủ Nhật theo số lượng

### 📊 **Hiển Thị Chi Tiết**
- Phân tích từng khoản lương
- Tổng hợp giờ làm việc
- Thống kê ngày làm việc thực tế

### 🎨 **Giao Diện Người Dùng**
- Animations mượt mà
- Hover effects đẹp mắt
- Color coding trực quan
- Responsive trên mọi thiết bị

## 🚀 Khởi Chạy

1. **Mở file `index.html`** trong trình duyệt web
2. **Hoặc sử dụng Live Server** (VS Code extension)
3. **Bắt đầu nhập thông tin** và tính lương!

## 📞 Hỗ Trợ

Nếu có vấn đề hoặc cần hỗ trợ, vui lòng:
- Kiểm tra console để xem lỗi
- Đảm bảo trình duyệt hỗ trợ ES6+
- Kiểm tra kết nối internet (cho fonts và icons)

---

**🎉 Chúc bạn sử dụng hiệu quả hệ thống tính lương!** 