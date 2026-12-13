# Go Meta Ads Pro

Nền tảng quản lý Meta Ads dành cho đội vận hành quảng cáo. Theo dõi chi phí, doanh thu và hiệu quả chiến dịch trong cùng một dashboard.

[**Mở ứng dụng trên Vercel**](https://gomedia-ads.vercel.app/) · [**Xem video demo**](https://www.youtube.com/watch?v=jo_3DWQtVag)

## Tính năng

| Nhóm | Chức năng |
| --- | --- |
| Báo cáo | Theo dõi CPA theo sản phẩm, so sánh doanh thu với chi tiêu, xem báo cáo lãi/lỗ |
| Vận hành | Quản lý chiến dịch Meta Ads, cấu hình AutoCare và AutoSet, nhận cảnh báo khi CPA vượt ngưỡng |
| Phân tích | Trao đổi với trợ lý AI để phân tích chiến dịch và đọc báo cáo |
| Quản trị | Quản lý người dùng, gói dịch vụ, yêu cầu hỗ trợ và chương trình giới thiệu |
| Ngôn ngữ | Tiếng Việt và tiếng Anh |

Ứng dụng dùng Next.js 14 và React 18, Supabase (PostgreSQL) cho dữ liệu, JWT và OTP email cho xác thực, cùng PayOS cho thanh toán. Các tác vụ định kỳ được cấu hình trong [`vercel.json`](vercel.json).

## Chạy trên máy

```bash
git clone https://github.com/gomediait/go-meta-ads-web.git
cd go-meta-ads-web
npm ci
```

Tạo `.env.local` và điền các biến bắt buộc được kiểm tra khi build:

```dotenv
NEXT_PUBLIC_SUPABASE_URL=
SUPABASE_SERVICE_KEY=
JWT_SECRET=
FACEBOOK_APP_ID=
FACEBOOK_APP_SECRET=
TOKEN_ENCRYPTION_KEY=
CRON_SECRET=
```

- `TOKEN_ENCRYPTION_KEY` là chuỗi hex 64 ký tự dùng để mã hóa token Meta. Tạo giá trị bằng `node -e "console.log(require('node:crypto').randomBytes(32).toString('hex'))"`.
- `JWT_SECRET` cần tối thiểu 20 ký tự. `CRON_SECRET` cần tối thiểu 16 ký tự.
- Bật thanh toán bằng `PAYOS_CLIENT_ID`, `PAYOS_API_KEY` và `PAYOS_CHECKSUM_KEY`. Cấu hình `ANTHROPIC_API_KEY`, `UPANH_API_KEY` và `TELEGRAM_BOT_TOKEN` khi dùng các tích hợp tương ứng.

```bash
npm run dev
```

Mở [localhost:3000](http://localhost:3000). Để kiểm tra bản production, chạy `npm run build` rồi `npm start`.

## Cấu trúc repo

| Đường dẫn | Nội dung |
| --- | --- |
| [`pages/dashboard/`](pages/dashboard/) | Dashboard, báo cáo, AutoCare, AutoSet và thông báo |
| [`pages/admin/`](pages/admin/) | Giao diện quản trị |
| [`pages/api/`](pages/api/) | Xác thực, Meta Ads, AI, thanh toán và quản trị |
| [`components/`](components/) | Thành phần giao diện dùng chung |
| [`lib/`](lib/) | Supabase, xác thực, Meta API và tiện ích |
| [`supabase/`](supabase/) | Thiết lập và migration cơ sở dữ liệu |

## Triển khai

Import repo vào Vercel, chọn framework Next.js và thêm biến môi trường trong **Settings → Environment Variables**. Xem [`lib/envCheck.js`](lib/envCheck.js) để đối chiếu các biến bắt buộc trước khi build.
