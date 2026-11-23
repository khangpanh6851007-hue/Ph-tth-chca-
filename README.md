# Sổ Tích Phước Cực Lạc & Shop Phép Phật — Mega Ultra 2026

Phiên bản website nâng cấp Mega Ultra 2026, tối ưu giao diện responsive cho máy tính và điện thoại.

## Tính năng chính

- Giữ các nhóm dữ liệu gốc: 20 việc thiện, 20 việc ác và 20 vật phẩm cửa hàng.
- Hệ thống điểm Phước dùng `BigInt` để xử lý số lớn.
- Lưu tiến trình trên trình duyệt bằng `localStorage`.
- Hồ sơ người chơi, lịch sử hoạt động, nhiệm vụ, cấp bậc và bảng thành tích.
- Rương kho báu, vòng quay may mắn, quà hằng ngày, huy hiệu và bản đồ cảnh giới.
- Danh mục kho báu mở rộng, hệ thống cấp bậc và nhiệm vụ dài hạn.
- Sao lưu/khôi phục dữ liệu người chơi.
- Có phần tích hợp Supabase để đăng nhập và đồng bộ hồ sơ (cần tự cấu hình).

## Chạy thử

1. Đặt file trang web chính ở thư mục gốc repository và đặt tên `index.html`.
2. Mở `index.html` bằng trình duyệt để dùng các tính năng chạy cục bộ.
3. Để triển khai website, đẩy repository lên GitHub và bật GitHub Pages theo hướng dẫn bên dưới.

## Cấu hình Supabase (tùy chọn)

Các tính năng đăng nhập/đồng bộ đám mây cần một dự án Supabase riêng:

1. Tạo dự án tại https://supabase.com/.
2. Mở SQL Editor và chạy nội dung file `supabase_setup.sql` đi kèm gói dự án.
3. Trong phần cấu hình Supabase của website, nhập Project URL và anon/public key.
4. Không đưa `service_role` key vào mã HTML hoặc repository công khai.

**Lưu ý bảo mật:** điểm số được tính ở phía trình duyệt có thể bị chỉnh sửa. Nếu triển khai bảng xếp hạng công khai hoặc phần thưởng có giá trị, cần chuyển logic xác thực điểm sang backend/Edge Function hoặc RPC có kiểm tra quyền. Không xem dữ liệu điểm từ trình duyệt là dữ liệu chống gian lận.

## Triển khai GitHub Pages

Workflow tại `.github/workflows/deploy.yml` sẽ tự động build và triển khai nội dung repository lên GitHub Pages khi:

- Có push lên nhánh `main`; hoặc
- Chạy thủ công trong tab **Actions**.

Các bước:

1. Tạo repository GitHub và đưa `index.html` cùng các file cần thiết vào nhánh `main`.
2. Vào **Settings → Pages**.
3. Trong **Build and deployment**, chọn **Source: GitHub Actions**.
4. Push thay đổi lên `main` hoặc chạy workflow thủ công tại **Actions**.
5. Sau khi workflow hoàn tất, mở URL GitHub Pages hiển thị trong phần **Settings → Pages**.

## Cấu trúc repository gợi ý

```text
.
├── index.html
├── README.md
├── supabase_setup.sql       # chỉ cần nếu bật Supabase
└── .github/
    └── workflows/
        └── deploy.yml
```

## Ghi chú

- Nếu chỉ dùng tính năng cục bộ, không cần Supabase.
- Dữ liệu `localStorage` nằm trên trình duyệt/thiết bị đang sử dụng; xóa dữ liệu trình duyệt có thể làm mất tiến trình nếu chưa sao lưu.
- Đây là ứng dụng web tĩnh; workflow GitHub Pages không cần bước cài dependency hay build framework.
