# Tích Phước Cực Lạc

Website tĩnh tiếng Việt ghi nhận việc thiện, nhắc nhở những việc cần tránh và theo dõi điểm Phước theo từng hồ sơ cá nhân.

## Tính năng

- Danh sách việc thiện và việc cần tránh, ghi nhận điểm cộng/trừ.
- Theo dõi cấp bậc và các cột mốc tu tập.
- Quản lý hồ sơ riêng, điểm Phước và tiến độ việc thiện theo từng hồ sơ trên trình duyệt.
- Bảng xếp hạng điểm Phước cao nhất giữa các hồ sơ được lưu trên cùng trình duyệt.
- Theo dõi điều kiện xét phẩm vị mô phỏng theo điểm Phước và số việc thiện.
- Điểm Phước tối đa: **100.000.000.000 (100 tỷ) cho mỗi hồ sơ**.
- Nhật ký hoạt động, vật phẩm và sao lưu/khôi phục JSON.
- **Vòng quay may mắn Nhân Phẩm:** tối đa 5 lượt mỗi ngày.
  - Thưởng nền: 1–50 Phước.
  - Cơ hội nâng thưởng 60 Phước: 50%.
  - Cơ hội nâng thưởng 90 Phước: 20%.
  - Cơ hội nâng thưởng 100 Phước: 5%.
  - Các cơ hội nâng thưởng được kiểm tra độc lập; nếu trúng nhiều mức, nhận mức cao nhất.

## Cấu trúc repository

```text
.
├── index.html
├── README.md
└── .github/
    └── workflows/
        └── deploy.yml
```

Đặt file website đã tải tại thư mục gốc repository và đặt tên chính xác là `index.html`.

## Triển khai GitHub Pages

1. Tạo repository trên GitHub.
2. Thêm `index.html` và `README.md` vào thư mục gốc.
3. Tạo `.github/workflows/deploy.yml` và chép nội dung từ file workflow đi kèm.
4. Push các thay đổi lên nhánh `main`.
5. Vào **Settings → Pages → Build and deployment**, chọn **GitHub Actions**.
6. Theo dõi tab **Actions**. Khi workflow thành công, GitHub Pages sẽ cung cấp địa chỉ website.

Workflow triển khai tự động khi có push lên nhánh `main`, đồng thời hỗ trợ chạy thủ công bằng `workflow_dispatch`.

## Lưu trữ dữ liệu và giới hạn

- Dữ liệu được lưu trong `localStorage` của trình duyệt và thiết bị hiện tại; không tự đồng bộ giữa các thiết bị.
- Hồ sơ và bảng xếp hạng chỉ hoạt động trên dữ liệu trình duyệt hiện có, không phải hệ thống tài khoản/bảng xếp hạng trực tuyến dùng chung.
- Bộ đếm 5 lượt quay/ngày được lưu trên trình duyệt. Việc xóa dữ liệu trình duyệt hoặc dùng thiết bị/trình duyệt khác có thể làm mất trạng thái này.
- Hãy sao lưu JSON định kỳ trước khi đổi máy hoặc xóa dữ liệu trình duyệt.

## Lưu ý

Ứng dụng phục vụ mục đích giải trí và tự nhắc nhở sống tích cực. Điểm số, cấp bậc, vòng quay và phẩm vị mô phỏng không đại diện cho công đức, nghi lễ hay kết quả tôn giáo ngoài đời thực.
