# Tích Phước Cực Lạc

Website tĩnh tiếng Việt ghi nhận việc thiện, nhắc nhở những việc cần tránh và theo dõi điểm Phước theo từng hồ sơ cá nhân.

## Tính năng

- Ghi nhận 111 việc thiện và cộng điểm Phước.
- Ghi nhận việc cần tránh và trừ điểm theo mức độ.
- Theo dõi cấp bậc và các cột mốc điểm Phước.
- Điểm Phước và tiến độ việc thiện được quản lý riêng theo từng hồ sơ.
- Bảng xếp hạng điểm cao nhất của các hồ sơ trên cùng trình duyệt.
- Theo dõi điều kiện xét phẩm vị mô phỏng theo điểm Phước và số việc thiện.
- Điểm Phước tối đa: **100.000.000.000 (100 tỷ) cho mỗi hồ sơ**.
- Nhật ký hoạt động, vật phẩm, quà tặng hằng ngày.
- Sao lưu và khôi phục dữ liệu JSON.

## Điều kiện xét phẩm vị trong ứng dụng

- Cần đạt ít nhất 100 Phước.
- Dưới 10 tỷ điểm: cần ghi nhận ít nhất 56/111 việc thiện.
- Từ 10 tỷ điểm trở lên: cần ghi nhận đủ 111/111 việc thiện.

Đây là quy tắc mô phỏng nội bộ, không xác nhận hoặc dự đoán kết quả tôn giáo ngoài đời thực.

## Cấu trúc repository

```text
.
├── index.html
├── README.md
└── .github/
    └── workflows/
        └── deploy.yml
```

Đổi tên file website HTML đã tải thành `index.html` và đặt tại thư mục gốc repository.

## Triển khai GitHub Pages

1. Tạo repository trên GitHub.
2. Thêm `index.html` và `README.md` vào thư mục gốc.
3. Đặt workflow vào `.github/workflows/deploy.yml`.
4. Push các thay đổi lên nhánh `main`.
5. Vào **Settings → Pages → Build and deployment**, chọn **GitHub Actions**.
6. Theo dõi tab **Actions**. Khi workflow thành công, GitHub Pages sẽ cung cấp địa chỉ website.

## Lưu trữ dữ liệu

Dữ liệu được lưu trong `localStorage` của trình duyệt và thiết bị hiện tại; không tự đồng bộ giữa các thiết bị. Hãy sao lưu JSON định kỳ.

Bảng xếp hạng chỉ tổng hợp hồ sơ có trong cùng dữ liệu trình duyệt, không phải bảng xếp hạng trực tuyến dùng chung giữa nhiều người.

Ứng dụng phục vụ mục đích giải trí và tự nhắc nhở sống tích cực. Điểm số, cấp bậc và vật phẩm không đại diện cho công đức, nghi lễ hay kết quả tôn giáo ngoài đời thực.
