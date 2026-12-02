# Bài làm DevOps – ShopLite

Họ tên: Lê Phú Toàn
Mã sinh viên:
Lớp: CNTT1
Repository: https://github.com/letoan0902/CNTT1_DevOps1_DanhGiaNangLuc

## Pha 1 (không dùng AI) – tự đánh dấu phần đã push trước mốc 1

- [x] 4.1.1 Git  - [x] 4.1.2 Nginx  - [x] 4.1.3 PostgreSQL
- [x] 4.2.1 Dockerfile  - [x] 4.2.2 docker-compose  - [x] 4.2.3 CI

## Pha 2 (được dùng AI)

### Báo cáo sự cố hệ thống junior/

| # | Hiện tượng (lỗi gì, xem ở đâu) | Nguyên nhân | Cách sửa | Kiểm chứng bằng lệnh nào |
|---|---|---|---|---|
| 1 | docker compose up lỗi: service "web" depends on "api" nhưng không có service tên api | Sai tên service trong depends_on của web, ghi api thay vì shop | Sửa depends_on của web thành shop | docker compose -f junior/docker-compose.yml up -d --build, docker compose -f junior/docker-compose.yml ps thấy cả 3 service |
| 2 | Nginx báo lỗi mount: gắn thư mục ./nginx vào đường dẫn file default.conf | Volume mount sai: gắn cả thư mục ./nginx thay vì file ./nginx/default.conf | Sửa volume thành ./nginx/default.conf:/etc/nginx/conf.d/default.conf:ro | curl http://localhost:8085/api/products trả 200 |
| 3 | Nginx proxy trả 502 Bad Gateway khi gọi API qua cổng 8085 | Nginx proxy_pass đến shop:8080 nhưng shop chạy ở cổng 9090 (SERVER_PORT=9090) | Sửa proxy_pass trong nginx/default.conf thành http://shop:9090 | curl http://localhost:8085/actuator/health trả UP |
| 4 | App khởi động lỗi kết nối DB: database "shoplite" does not exist | POSTGRES_DB trong db là "shop" nhưng app kết nối với DB_NAME "shoplite" | Sửa POSTGRES_DB thành shoplite cho khớp với DB_NAME | curl http://localhost:8085/actuator/health có db UP |

### Pipeline phát hành (release.yml): lỗi đã sửa

1. Trigger sai: dùng `release: published` thay vì `push tags phat-hanh-*` → sửa trigger thành push tags
2. Thiếu permission `packages: write` → thêm vào
3. `gradlew` thiếu `./` trước và thiếu `chmod +x` → sửa thành `chmod +x gradlew && ./gradlew test`
4. `push: false` → sửa thành `push: true`
5. Thiếu `distribution: temurin` trong setup-java → thêm vào
6. Thêm tag latest và build-arg APP_VERSION để /api/version trả đúng tên tag

### Nhật ký dùng AI

| # | Bạn hỏi AI điều gì | AI gợi ý gì | Bạn giữ / sửa / bỏ, vì sao |
|---|---|---|---|
| 1 | Hỏi cách debug lỗi docker compose up không lên: web depends_on api nhưng không có service api | AI chỉ ra depends_on phải trỏ đúng tên service là shop | Giữ, vì đúng tên service trong file là shop không phải api |
| 2 | Hỏi tại sao nginx trả 502 khi shop đã chạy | AI gợi ý kiểm tra port: proxy_pass shop:8080 nhưng SERVER_PORT=9090 | Giữ, sửa proxy_pass thành shop:9090. Kiểm chứng bằng curl trả 200 |
| 3 | Hỏi cách sửa release.yml để push image lên GHCR khi push tag | AI gợi ý trigger on push tags, thêm packages:write, push:true, thêm distribution | Giữ, pipeline chạy xanh khi push tag phat-hanh-1 |
