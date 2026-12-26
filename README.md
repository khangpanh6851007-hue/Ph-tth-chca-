# TÍCH PHƯỚC CỰC LẠC

Website tĩnh tiếng Việt **Tích Phước Cực Lạc · Ultimate Edition** dùng để tự ghi nhật ký việc thiện, việc cần tránh, theo dõi điểm mô phỏng, hồ sơ cá nhân, nhật ký và các tính năng khác được triển khai trong `index.html`.

## Triển khai lên GitHub Pages

1. Tạo một repository trên GitHub.
2. Đưa `index.html` vào thư mục gốc của repository.
3. Đưa thư mục `.github/workflows/` (chứa `deploy.yml`) và file `README.md` vào repository.
4. Mở **Settings → Pages** và chọn **GitHub Actions** làm nguồn triển khai nếu GitHub yêu cầu.
5. Push lên nhánh `main`. Workflow sẽ tự động build và deploy website lên GitHub Pages mỗi khi có thay đổi.

## Cấu trúc repository

```text
.
├── index.html
├── README.md
└── .github/
    └── workflows/
        └── deploy.yml
```

## Lưu ý

- `index.html` phải nằm ở thư mục gốc để workflow triển khai đúng nội dung website.
- Dữ liệu được lưu trong trình duyệt của thiết bị. Hãy sử dụng chức năng sao lưu của website định kỳ; dữ liệu trình duyệt không tự đồng bộ giữa các thiết bị.
- Website là công cụ tự ghi nhật ký và mô phỏng điểm số, không xác minh hành động ngoài đời thực hoặc xác nhận kết quả tâm linh.
- Không đưa mật khẩu, khóa bí mật hoặc thông tin cá nhân nhạy cảm vào repository công khai.
