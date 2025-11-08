# MCK Tour Landing Page

Trang đích front-end giới thiệu nghệ sĩ/rapper MCK, mô phỏng bố cục W3 Band, tập trung vào trải nghiệm đặt vé tour và kết nối người hâm mộ.

## Tính năng nổi bật
- Header cố định với menu đa cấp, nút tìm kiếm và biểu tượng menu dành cho di động.
- Hero slider toàn màn hình với thông điệp và ảnh nền nổi bật từ `assets/img/slider/`.
- Phần THE SINGER giới thiệu phong cách và discography cùng bộ sưu tập ảnh album.
- Mục TOUR DATES hiển thị trạng thái vé, các thẻ địa điểm và nút Buy Tickets kích hoạt modal thanh toán.
- Form liên hệ bắt mắt kèm thông tin liên lạc, bản đồ phủ nền và liên kết tới mạng xã hội.
- Modal đặt vé và điều hướng mobile thuần JavaScript giúp trải nghiệm xuyên suốt trên mọi thiết bị.
- Responsive CSS tách riêng (`style.css` + `responsive.css`) tối ưu cho breakpoint tablet/mobile.

## Công nghệ và tài nguyên
- HTML5 thuần, tổ chức nội dung bằng các section rõ ràng.
- CSS3 với hệ thống grid thủ công, hiệu ứng hover, sticky modal header/footer và hình nền cover.
- Vanilla JavaScript điều khiển modal, đóng/mở menu.
- Google Fonts (Montserrat) và bộ icon Themify (`assets/fonts/themify-icons`) để đồng bộ nhận diện.
- Ảnh tĩnh trong `assets/img` (album, địa điểm, slider, map) phục vụ cho nội dung minh họa.

## Cấu trúc thư mục
```text
.
├── index.html
└── assets
    ├── css
    │   ├── responsive.css
    │   └── style.css
    ├── fonts
    │   └── themify-icons/...
    └── img
        ├── album/
        ├── location/
        ├── slider/
        └── map*.{jpg,png}
```

## Định hướng mở rộng
- Tích hợp API bán vé thực tế hoặc form backend (Firebase/Formspree) cho phần liên hệ.
- Bổ sung lazy-loading cho ảnh, cải thiện điểm hiệu năng trên Lighthouse.
- Viết thêm các test UI thủ công (Playwright/Cypress) nếu triển khai ở môi trường production.
