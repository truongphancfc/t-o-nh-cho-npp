# Cò Bay · Trình tạo ảnh so sánh cho Nhà phân phối

Web app tĩnh (1 file `index.html`) giúp nhà phân phối tạo ảnh so sánh **trước/sau khi dùng Cò Bay** để đăng Facebook/Zalo. Có 2 chế độ: **Tạo đơn lẻ** và **Tạo hàng loạt** (import CSV + ảnh). Chạy 100% trên trình duyệt, không cần backend, không gửi dữ liệu đi đâu.

## Deploy lên Vercel

Thư mục này đã sẵn sàng deploy — không cần build.

### Cách 1 — Kéo & thả (nhanh nhất, không cần cài gì)
1. Vào https://vercel.com → đăng nhập.
2. Bấm **Add New… → Project → Deploy** (hoặc trang https://vercel.com/new).
3. Kéo **cả thư mục `cobay-npp-app`** này thả vào ô upload.
4. Vercel tự nhận là static site → bấm **Deploy**. Xong, có link `https://...vercel.app`.

### Cách 2 — Vercel CLI
```bash
npm i -g vercel          # cài 1 lần
cd "cobay-npp-app"       # vào đúng thư mục này
vercel                   # deploy bản xem thử (preview)
vercel --prod            # deploy bản chính thức
```
Lần đầu CLI sẽ hỏi đăng nhập và vài câu hỏi — cứ Enter chọn mặc định.

### Cách 3 — Qua GitHub (để cập nhật tự động)
1. Đưa thư mục này lên 1 repo GitHub.
2. Vercel → **Add New → Project → Import** repo đó → **Deploy**.
3. Sau này mỗi lần `git push` là Vercel tự deploy lại.

## Cập nhật nội dung sau này
Chỉ cần sửa `index.html` rồi deploy lại (kéo-thả lại, hoặc `vercel --prod`, hoặc `git push`).

## Ghi chú
- `vercel.json` đặt `Cache-Control: must-revalidate` để bản mới hiện ngay sau khi deploy.
- App dùng font Google (Montserrat, Be Vietnam Pro) khi có mạng; offline tự chuyển font hệ thống.
- Logo Cò Bay đã nhúng sẵn trong `index.html` (base64), không phụ thuộc file ngoài.
