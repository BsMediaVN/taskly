# Biến môi trường

| Biến | Ý nghĩa | Lấy ở đâu |
|---|---|---|
| DATABASE_URL | Chuỗi kết nối PostgreSQL | docker-compose local / DB production |
| REDIS_URL | Chuỗi kết nối Redis cho BullMQ | docker-compose local / Redis production |
| JWT_ACCESS_SECRET | Khoá ký access token (bí mật, ≥ 32 byte ngẫu nhiên) | `openssl rand -base64 48` |
| JWT_ACCESS_TTL | Thời gian sống access token, mặc định `15m` | |
| JWT_REFRESH_TTL | Thời gian sống refresh token, mặc định `7d` | |
| API_PORT | Cổng api, mặc định `4000` | |
