# TÍCH PHƯỚC CỰC LẠC

Website tĩnh ghi nhận việc tốt, theo dõi điểm Phước trong ứng dụng, quản lý hồ sơ cá nhân, vật phẩm và các cột mốc hành trình.

## Nội dung phiên bản

- Giao diện **HÀNH TRÌNH SỐNG LÀNH · ULTIMATE EDITION**.
- Tiêu đề **TÍCH PHƯỚC CỰC LẠC**.
- Ghi nhận việc tốt và việc cần tránh.
- Hồ sơ cá nhân và tiến trình điểm Phước.
- Shop vật phẩm: đổi vật phẩm bằng điểm Phước cá nhân.
- Hành trình cấp bậc từ 1.000 đến 100.000.000.000 Phước.
- Thông báo LED về cuộc thi 150 ngày, 119 việc thiện và mức tối thiểu 56 việc.

> Lưu ý: Điểm Phước, cấp bậc và vật phẩm là cơ chế ghi nhận trong ứng dụng, không phải sự xác nhận hay đo lường công đức hoặc kết quả tôn giáo ngoài đời thực.

## Cấu trúc GitHub

```text
/
├── index.html
├── README.md
└── .github/
    └── workflows/
        └── deploy.yml
```

## Triển khai lên GitHub Pages

1. Tạo một repository trên GitHub.
2. Tải `index.html` lên thư mục gốc của repository.
3. Tải `README.md` lên thư mục gốc.
4. Tạo thư mục `.github/workflows/` và đặt `deploy.yml` vào đó.
5. Vào **Settings → Pages** và chọn **GitHub Actions** làm nguồn triển khai.
6. Push các tệp lên nhánh `main`. Workflow sẽ tự động triển khai website.

## Dữ liệu

Ứng dụng lưu dữ liệu trên trình duyệt bằng `localStorage`. Dữ liệu không tự đồng bộ giữa các thiết bị hoặc trình duyệt. Hãy sử dụng chức năng sao lưu trong ứng dụng để lưu bản dự phòng khi cần.
