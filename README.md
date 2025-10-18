# MySQL Docker Service

Service MySQL chạy trên Docker với cấu hình đơn giản.

## Cấu hình

1. Copy file `.env.example` thành `.env`:
```bash
cp .env.example .env
```

2. Chỉnh sửa các biến môi trường trong file `.env` theo nhu cầu:
- `MYSQL_ROOT_PASSWORD`: Mật khẩu root
- `MYSQL_DATABASE`: Tên database mặc định
- `MYSQL_USER`: Tên user
- `MYSQL_PASSWORD`: Mật khẩu user
- `MYSQL_PORT`: Port expose (mặc định 3306)

## Khởi động

```bash
docker-compose up -d
```

## Dừng service

```bash
docker-compose down
```

## Dừng và xóa data

```bash
docker-compose down -v
```

## Kết nối

Kết nối đến MySQL:
```bash
docker exec -it mysql-server mysql -u root -p
```

Hoặc từ host machine:
```bash
mysql -h 127.0.0.1 -P 3306 -u user -p
```

## SQL Scripts

Đặt các file SQL khởi tạo vào thư mục `init/`. Các file này sẽ được thực thi tự động khi container khởi động lần đầu.

## Kiểm tra logs

```bash
docker-compose logs -f mysql
```

## Kiểm tra health

```bash
docker-compose ps
```
