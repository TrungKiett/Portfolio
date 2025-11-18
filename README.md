# Portfolio Website - Luke Coleman

Một trang portfolio hiện đại và responsive được thiết kế với dark theme, tương tự như thiết kế trong hình mẫu.

## 🚀 Tính năng

### ✨ Giao diện
- **Dark Theme**: Thiết kế tối với màu xanh lá (#00ff88) làm điểm nhấn
- **Responsive Design**: Tương thích với mọi thiết bị (desktop, tablet, mobile)
- **Modern UI**: Giao diện hiện đại với animations và transitions mượt mà

### 🎯 Các Section chính
1. **Header**: Logo, navigation menu, và nút "Hire me"
2. **Hero Section**: Giới thiệu cá nhân với ảnh profile và thông tin
3. **Statistics**: Hiển thị số liệu thống kê với animation đếm số
4. **Services**: Danh sách các dịch vụ cung cấp
5. **Resume**: Thông tin về học vấn và kinh nghiệm
6. **Work**: Portfolio các dự án đã thực hiện
7. **Contact**: Form liên hệ và thông tin liên lạc

### 🔧 Chức năng tương tác
- **Smooth Scrolling**: Cuộn mượt giữa các section
- **Active Navigation**: Highlight section hiện tại trong menu
- **Mobile Menu**: Menu responsive cho thiết bị di động
- **Form Validation**: Kiểm tra form liên hệ
- **Download CV**: Tải CV mẫu
- **Statistics Animation**: Hiệu ứng đếm số thống kê
- **Scroll to Top**: Nút cuộn lên đầu trang
- **Notifications**: Hệ thống thông báo

## 🛠️ Công nghệ sử dụng

- **HTML5**: Cấu trúc semantic
- **CSS3**: Styling với Grid, Flexbox, Animations
- **JavaScript (ES6+)**: Tương tác và animations
- **Font Awesome**: Icons
- **Google Fonts**: Typography (Inter font family)

## 📁 Cấu trúc dự án

```
portfolio/
├── index.html          # File HTML chính
├── styles.css          # File CSS styling
├── script.js           # File JavaScript
└── README.md           # Hướng dẫn sử dụng
```

## 🚀 Cách sử dụng

### 1. Chạy trực tiếp
- Mở file `index.html` trong trình duyệt web
- Hoặc sử dụng live server extension trong VS Code

### 2. Sử dụng XAMPP
- Copy toàn bộ thư mục vào `htdocs`
- Truy cập `http://localhost/portfolio/`

### 3. Deploy lên hosting
- Upload tất cả file lên hosting
- Đảm bảo hosting hỗ trợ HTML/CSS/JS

## 🎨 Tùy chỉnh

### Thay đổi thông tin cá nhân
1. **Tên và thông tin**: Chỉnh sửa trong `index.html`
2. **Ảnh profile**: Thay đổi URL trong thẻ `<img>` của hero section
3. **Màu sắc**: Chỉnh sửa biến CSS trong `styles.css`
4. **Nội dung**: Cập nhật text trong các section

### Thay đổi màu sắc chính
```css
/* Màu chủ đạo */
--primary-color: #00ff88;     /* Màu xanh lá */
--secondary-color: #00cc6a;   /* Màu xanh lá đậm */
--background-dark: #0a0a0a;   /* Màu nền tối */
--background-light: #111111;  /* Màu nền sáng hơn */
```

### Thêm section mới
1. Thêm HTML structure vào `index.html`
2. Thêm CSS styling vào `styles.css`
3. Thêm JavaScript functionality nếu cần

## 📱 Responsive Breakpoints

- **Desktop**: > 768px
- **Tablet**: ≤ 768px
- **Mobile**: ≤ 480px

## 🌟 Hiệu ứng đặc biệt

### Animations
- **Typing Effect**: Hiệu ứng gõ chữ cho tên
- **Counter Animation**: Đếm số thống kê
- **Parallax**: Hiệu ứng cuộn cho profile border
- **Hover Effects**: Hiệu ứng hover cho buttons và cards
- **Loading Animation**: Hiệu ứng load trang

### Transitions
- Smooth scrolling giữa các section
- Hover effects cho buttons và social icons
- Mobile menu animations
- Form input focus effects

## 🔧 Tùy chỉnh nâng cao

### Thêm backend
```javascript
// Trong script.js, thay thế form submission
contactForm.addEventListener('submit', async (e) => {
    e.preventDefault();
    
    try {
        const response = await fetch('/api/contact', {
            method: 'POST',
            headers: {
                'Content-Type': 'application/json',
            },
            body: JSON.stringify({
                name: formData.get('name'),
                email: formData.get('email'),
                message: formData.get('message')
            })
        });
        
        if (response.ok) {
            showNotification('Message sent successfully!', 'success');
        }
    } catch (error) {
        showNotification('Error sending message', 'error');
    }
});
```

### Thêm dark/light mode toggle
```javascript
// Thêm button toggle theme
const themeToggle = document.createElement('button');
themeToggle.innerHTML = '<i class="fas fa-moon"></i>';
themeToggle.addEventListener('click', () => {
    document.body.classList.toggle('light-theme');
});
```

## 📊 Performance

- **Lazy Loading**: Images được load khi cần thiết
- **CSS Grid/Flexbox**: Layout hiệu quả
- **Minified CSS/JS**: Giảm kích thước file
- **Optimized Images**: Sử dụng Unsplash với kích thước tối ưu

## 🌐 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers

## 📝 License

Dự án này được tạo ra cho mục đích học tập và sử dụng cá nhân.

## 🤝 Đóng góp

Nếu bạn muốn đóng góp hoặc cải thiện dự án:
1. Fork repository
2. Tạo feature branch
3. Commit changes
4. Push to branch
5. Tạo Pull Request

## 📞 Liên hệ

Nếu có câu hỏi hoặc cần hỗ trợ, vui lòng tạo issue trong repository.

---

**Lưu ý**: Đây là template portfolio mẫu. Hãy thay đổi thông tin cá nhân, ảnh, và nội dung để phù hợp với nhu cầu của bạn. 