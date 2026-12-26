# Tích Phước Cực Lạc

Website tĩnh ghi nhận hành trình sống lành, việc thiện, việc cần tránh và nhật ký điểm cá nhân.

## Tính năng

- Danh sách việc thiện và việc cần tránh.
- Hồ sơ cá nhân, tiến trình và nhật ký ghi nhận.
- Cửa hàng vật phẩm sử dụng điểm Phước theo quy tắc trong website.
- Cơ chế điểm Phước có thể chuyển sang số âm khi mức phạt vượt quá số dư.
- Điểm cộng từ những lần ghi nhận tiếp theo sẽ bù vào số dư âm trước.
- Dữ liệu được lưu cục bộ trong trình duyệt bằng `localStorage`.

## Lưu ý

Dữ liệu điểm và vật phẩm là dữ liệu nội bộ của website. Website không thể xác minh hành vi ngoài đời thực hoặc đo lường công đức/tội nghiệp; các con số hiển thị không phải sự xác nhận hay bảo đảm kết quả tâm linh.

## Triển khai GitHub Pages

1. Tạo repository GitHub.
2. Đưa `index.html` của website vào thư mục gốc repository.
3. Đưa file `deploy.yml` vào đúng đường dẫn `.github/workflows/deploy.yml`.
4. Push các thay đổi lên nhánh `main`.
5. Mở **Settings → Pages** và chọn **GitHub Actions** nếu GitHub yêu cầu cấu hình nguồn triển khai.
6. Mở tab **Actions** để theo dõi quy trình deploy.

Workflow sẽ tự chạy khi có push lên nhánh `main`, hoặc có thể chạy thủ công bằng **Run workflow**.

## Cấu trúc repository

```text
.
├── index.html
├── README.md
└── .github/
    └── workflows/
        └── deploy.yml
```
