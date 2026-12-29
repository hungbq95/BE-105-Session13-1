# Bài 1 – Khắc phục lỗi Scrape Metrics

Khi Prometheus chạy trong Docker, localhost trỏ tới container Prometheus.
Backend chạy trên máy Host có thể được truy cập qua host.docker.internal.

File prometheus.yml đặt metrics_path thành /actuator/prometheus,
là endpoint của Spring Boot Actuator khi tích hợp Micrometer Prometheus.

Backend cần spring-boot-starter-actuator và micrometer-registry-prometheus.
Trong application.yml, bật endpoint bằng cấu hình sau.

```yaml
management:
  endpoints:
    web:
      exposure:
        include: prometheus
```

Trên Docker Engine Linux, có thể cần thêm
`--add-host=host.docker.internal:host-gateway` khi chạy container.
Nếu dùng VPS, thay target bằng địa chỉ IP của VPS và cổng 8080.

Sau khi nạp lại cấu hình Prometheus, xem http://localhost:9090/targets.
Kết quả mong đợi là job backend có trạng thái UP nếu endpoint truy cập được.
