# Bài 4: Liên minh Docker Compose (Prometheus + App)

## 1. Mục tiêu

Đóng gói **Backend E-commerce (Spring Boot)** và **Prometheus** vào cùng một cụm Docker Compose:
- Hai service giao tiếp qua **mạng nội bộ Docker** bằng tên service.
- Cổng `8080` của backend **không lộ** ra Host hay Internet; chỉ mở `9090` để Dev xem dashboard.
- File `prometheus.yml` nằm trên Host, được nạp vào container bằng **bind mount**.

## 2. Cấu trúc thư mục

```
docker-compose-monitoring/
├── docker-compose.yml
├── prometheus.yml
└── README.md
```

## 3. File `docker-compose.yml`

```yaml
services:
  ecommerce-api:
    image: my-ecommerce-api:latest          # image Spring Boot của bạn
    container_name: ecommerce-api
    restart: unless-stopped
    expose:
      - "8080"                              # chỉ mở trong mạng Docker, KHÔNG publish ra Host/Internet
    environment:
      - MANAGEMENT_ENDPOINTS_WEB_EXPOSURE_INCLUDE=health,info,prometheus

  prometheus:
    image: prom/prometheus:latest
    container_name: prometheus
    restart: unless-stopped
    ports:
      - "9090:9090"                         # Dev xem dashboard tại http://<host>:9090
    volumes:
      # Bind mount: nạp file cấu hình từ Host vào container (chỉ đọc)
      - ./prometheus.yml:/etc/prometheus/prometheus.yml:ro
      # Named volume: giữ dữ liệu metrics khi container bị xóa/tạo lại
      - prometheus_data:/prometheus
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
      - '--storage.tsdb.path=/prometheus'
      - '--web.enable-lifecycle'            # bật API POST /-/reload để nạp lại cấu hình
    depends_on:
      - ecommerce-api

volumes:
  prometheus_data:
```

### Giải thích

| Thành phần | Ý nghĩa |
|---|---|
| `expose: "8080"` | Cổng chỉ có tác dụng **trong mạng Docker**. Không có `ports` nên không publish ra Host, Internet không truy cập được. (`expose` chủ yếu mang tính tài liệu; các container cùng mạng vẫn gọi được nhau dù không khai báo.) |
| `ports: "9090:9090"` | Publish dashboard Prometheus ra Host cho Dev |
| `./prometheus.yml:/etc/prometheus/prometheus.yml:ro` | **Bind mount** file cấu hình từ Host vào đúng vị trí Prometheus đọc. `:ro` = read-only, container không sửa được file gốc |
| `prometheus_data:/prometheus` | Named volume lưu dữ liệu time-series, không mất khi `docker compose down` |
| `--web.enable-lifecycle` | Bật API `/-/reload` (và `/-/quit`). **Mặc định tắt** |
| `--config.file`, `--storage.tsdb.path` | Khi ghi đè `command`, các tham số mặc định của image bị mất, nên phải khai báo lại |

## 4. Docker Network mặc định và tên service

Khi chạy `docker compose up`, Compose tự tạo một mạng bridge tên **`<tên-thư-mục>_default`** và gắn cả hai service vào. Mạng này có **DNS nội bộ**: mỗi tên service phân giải thành IP của container tương ứng.

```
┌──────────── Mạng docker-compose-monitoring_default ─────────────┐
│                                                                   │
│   prometheus ──── GET http://ecommerce-api:8080/actuator/prometheus ──► ecommerce-api
│      :9090                                                         :8080 (nội bộ)
└──────┬────────────────────────────────────────────────────────────┘
       │ ports 9090:9090
   Dev / trình duyệt                    Internet ──► :8080  ✗ không có cổng publish
```

So với bài trước (Prometheus trong Docker, backend trên Host), giờ **không cần** `host.docker.internal` hay IP: chỉ cần **tên service**.

## 5. File `prometheus.yml`

```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  # Prometheus tự giám sát chính nó
  - job_name: 'prometheus'
    static_configs:
      - targets: ['localhost:9090']

  # Backend E-commerce: gọi thẳng bằng TÊN SERVICE trong mạng Docker
  - job_name: 'ecommerce-api'
    metrics_path: '/actuator/prometheus'
    static_configs:
      - targets: ['ecommerce-api:8080']
```

- `ecommerce-api:8080`: tên service + cổng **bên trong container** (không phải cổng publish trên Host).
- `localhost:9090` ở job đầu tiên đúng, vì Prometheus đang tự gọi chính nó trong container của nó.
- `metrics_path: /actuator/prometheus`: endpoint của Spring Boot (cần `micrometer-registry-prometheus`, xem Bài 2).

## 6. Lệnh chạy và nạp `prometheus.yml` từ Host

### Bằng Docker Compose (khuyến nghị)

Bind mount đã khai báo trong `volumes`, chỉ cần:

```bash
cd docker-compose-monitoring
docker compose up -d
docker compose ps
```

### Bằng `docker run` (tương đương, để hiểu cơ chế)

```bash
docker network create monitoring

docker run -d --name ecommerce-api --network monitoring my-ecommerce-api:latest

docker run -d --name prometheus --network monitoring -p 9090:9090 \
  -v "$(pwd)/prometheus.yml:/etc/prometheus/prometheus.yml:ro" \
  -v prometheus_data:/prometheus \
  prom/prometheus \
  --config.file=/etc/prometheus/prometheus.yml \
  --storage.tsdb.path=/prometheus \
  --web.enable-lifecycle
```

Tham số `-v <đường-dẫn-host>:<đường-dẫn-container>:ro` chính là bind mount. Đường dẫn Host phải là **đường dẫn tuyệt đối**, nên dùng `$(pwd)`.

## 7. Bẫy: Sửa `prometheus.yml` trên Host, Prometheus có tự nhận không?

### Không. Prometheus **chỉ đọc cấu hình một lần lúc khởi động**.

Nhờ bind mount, file **bên trong container thay đổi ngay** khi sửa trên Host. Nhưng tiến trình Prometheus đã nạp cấu hình vào bộ nhớ từ trước, nên vẫn tiếp tục chạy với **cấu hình cũ** cho tới khi được yêu cầu nạp lại.

### Cách 1 (đáp án): Gọi API HTTP POST `/-/reload` (không cần restart)

```bash
curl -X POST http://localhost:9090/-/reload
```

- Yêu cầu Prometheus đọc lại file cấu hình **trong khi vẫn chạy**: không mất dữ liệu, không gián đoạn việc thu thập.
- **Bắt buộc** khởi động Prometheus với cờ `--web.enable-lifecycle`. Nếu thiếu, API trả về: `Lifecycle API is not enabled.` (HTTP 403).
- Nếu file mới **có lỗi**, Prometheus từ chối nạp, **giữ nguyên cấu hình cũ** và báo lỗi (HTTP 500). Hệ thống vẫn an toàn.

### Cách 2: Gửi tín hiệu `SIGHUP` (không cần `--web.enable-lifecycle`)

```bash
docker compose kill -s SIGHUP prometheus
# hoặc: docker kill --signal=SIGHUP prometheus
```

### Cách 3: Restart container (cách "thô", không khuyến khích)

```bash
docker compose restart prometheus
```

Có gián đoạn: mất vài chu kỳ thu thập, dashboard tạm thời không truy cập được. Nếu cấu hình lỗi, Prometheus **không khởi động lại được**.

### Quy trình an toàn

```bash
# 1. Sửa file trên Host
nano prometheus.yml

# 2. Kiểm tra cú pháp trước khi nạp (promtool có sẵn trong image)
docker compose exec prometheus promtool check config /etc/prometheus/prometheus.yml

# 3. Nạp lại cấu hình
curl -X POST http://localhost:9090/-/reload

# 4. Xác nhận
docker compose logs --tail=20 prometheus | grep -i "reload\|config"
# ... msg="Completed loading of configuration file" filename=/etc/prometheus/prometheus.yml
```

### Lưu ý ẩn: bind mount **một file** và trình soạn thảo

Một số trình soạn thảo (`vim`, `sed -i`, nhiều IDE) không ghi đè file mà **tạo file mới rồi đổi tên** (file mới có inode khác). Bind mount một file gắn với **inode cũ**, nên container vẫn thấy **nội dung cũ** và `/-/reload` không có tác dụng.

Cách xử lý:
- Dùng `nano` hoặc ghi đè trực tiếp nội dung (`cat new.yml > prometheus.yml`), **hoặc**
- Mount **cả thư mục** thay vì một file:

```yaml
    volumes:
      - ./prometheus:/etc/prometheus:ro     # thư mục ./prometheus chứa prometheus.yml
```

- Hoặc kiểm tra trong container: `docker compose exec prometheus cat /etc/prometheus/prometheus.yml`. Nếu vẫn là nội dung cũ thì cần `docker compose up -d --force-recreate prometheus`.

### Bảo mật

`--web.enable-lifecycle` cho phép **bất kỳ ai** truy cập được cổng 9090 gọi `/-/reload` và cả `/-/quit` (tắt Prometheus). Trên server thật nên:
- Chỉ publish cho máy chủ: `"127.0.0.1:9090:9090"`, rồi truy cập qua SSH tunnel hoặc Nginx có xác thực, **hoặc**
- Chặn cổng 9090 bằng firewall, chỉ cho phép IP của Dev.

## 8. Kiểm chứng

```bash
# Cả hai container đang chạy, chỉ prometheus có cổng publish
docker compose ps

# Từ Prometheus gọi được backend bằng tên service
docker compose exec prometheus wget -qO- http://ecommerce-api:8080/actuator/prometheus | head -5

# Từ Host / Internet KHÔNG gọi được 8080
curl -I --connect-timeout 3 http://localhost:8080
# curl: (7) Failed to connect ... Connection refused

# Trạng thái target
curl -s http://localhost:9090/api/v1/targets | grep -o '"health":"[a-z]*"'
# "health":"up"
```

Mở `http://localhost:9090/targets`: job `ecommerce-api` phải ở trạng thái **UP**.

## 9. Tóm tắt

| Yêu cầu | Lời giải |
|---|---|
| 2 services | `ecommerce-api` (chỉ `expose 8080`) + `prometheus` (`ports 9090:9090`) |
| Giao tiếp nội bộ | Mạng mặc định của Compose, target `ecommerce-api:8080` |
| Nạp cấu hình từ Host | `volumes: - ./prometheus.yml:/etc/prometheus/prometheus.yml:ro` |
| Sửa file có tự nhận? | **Không**, Prometheus chỉ đọc lúc khởi động |
| Nạp lại không restart | `curl -X POST http://localhost:9090/-/reload` (cần `--web.enable-lifecycle`) |
