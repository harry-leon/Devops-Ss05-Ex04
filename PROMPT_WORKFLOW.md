# 📘 MASTER PROMPT & QUY TRÌNH THỰC THI 6 BƯỚC CHUẨN HÓA DEVOPS / LINUX LAB
## BÀI TẬP: SESSION 05 - EXERCISE 04 (Ss05-Ex04)
### CHỦ ĐỀ: XÁC MINH HIBERNATE DDL-AUTO & ĐỒNG BỘ DỮ LIỆU ĐA MICROSERVICES

---

## 🎯 1. NGUYÊN TẮC CỐT LÕI (CORE PRINCIPLES)

1. **Autonomous Execution (Tự Động Hóa Tuyệt Đối):** Tự động đọc hiểu bài toán, tự xử lý cấu hình, tự tạo minh chứng, hoàn thiện end-to-end không dừng lại xin xác nhận trung gian.
2. **Idempotency (Tính Bất Biến Lặp):** Mọi script và câu lệnh triển khai (`docker compose up -d --build`, `setup-ddl.sh`) có thể chạy nhiều lần mà không gây lỗi xung đột dữ liệu hay container.
3. **Least Privilege & Isolation:** Mỗi microservice sở hữu một Database schema riêng biệt (`quickbite_user_db`, `quickbite_restaurant_db`, `quickbite_order_db`, `quickbite_delivery_db`), hoạt động trong mạng ảo Docker `quickbite-network`.
4. **Academic & Production Standard:** Báo cáo khoa học chi tiết, giải thích bản chất Hibernate ORM DDL-Auto, Schema Validation, HikariCP, và Best Practices trong môi trường Production.

---

## 🛠️ 2. QUY TRÌNH 6 BƯỚC CHUẨN HÓA (STANDARDIZED 6-STEP WORKFLOW)

```mermaid
flowchart TD
    A["Giai Đoạn 1: Phân Tích Yêu Cầu & Ràng Buộc"] --> B["Giai Đoạn 2: Xây Dựng Hệ Thống Docker & Config"]
    B --> C["Giai Đoạn 3: Khởi Chạy Cụm Container & Kiểm Thử"]
    C --> D["Giai Đoạn 4: Thu Thập Minh Chứng (Evidence Screenshot)"]
    D --> E["Giai Đoạn 5: Soạn Thảo Tài Liệu Academic (README.md)"]
    E --> F["Giai Đoạn 6: Tự Động Hóa Git & Xuất Bản GitHub"]
```

### BƯỚC 1: PHÂN TÍCH YÊU CẦU ĐỀ BÀI (REQUIREMENTS ANALYSIS)
- **Mục tiêu:** Hiểu cơ chế tự động tạo bảng của `spring.jpa.hibernate.ddl-auto=update` trong Spring Boot JPA.
- **Phạm vi áp dụng:** 4 ứng dụng Spring Boot Microservices thuộc hệ sinh thái QuickBite:
  1. `quickbite-user-service` kết nối `quickbite_user_db`
  2. `quickbite-restaurant-service` kết nối `quickbite_restaurant_db`
  3. `quickbite-order-service` kết nối `quickbite_order_db`
  4. `quickbite-delivery-service` kết nối `quickbite_delivery_db`
- **Lệnh kiểm thử bắt buộc:**
  ```bash
  docker exec -it quickbite-db psql -U postgres -d quickbite_user_db -c "\dt"
  ```
- **Kết quả mong đợi:** Danh sách 3 bảng cốt lõi: `users`, `user_addresses`, `user_wallets` được Hibernate tự sinh.
- **File minh chứng:** `table_generation.png` và `evidence.png`.

### BƯỚC 2: THỰC THI TRÊN MÔI TRƯỜNG DOCKER COMPOSE
- Soạn thảo `docker-compose.yml` tích hợp 5 services: `quickbite-db` (Postgres 15 Alpine) cùng 4 services Spring Boot backend.
- Cấu hình biến môi trường:
  ```yaml
  SPRING_JPA_HIBERNATE_DDL_AUTO: update
  SPRING_JPA_SHOW_SQL: "true"
  ```
- Viết script entrypoint `init-multiple-dbs.sh` để Postgres tự động khởi tạo 4 database độc lập ngay trong lần khởi động đầu tiên.

### BƯỚC 3: KIỂM THỬ TRUY VẤN VÀ GHI NHẬN CONSOLE OUTPUT
- Kiểm tra trạng thái container: `docker compose ps`
- Kiểm tra log sinh DDL: `docker logs quickbite-user-service | grep -i hibernate`
- Truy vấn PostgreSQL relation metadata: `docker exec -it quickbite-db psql -U postgres -d quickbite_user_db -c "\dt"`

### BƯỚC 4: THU THẬP MINH CHỨNG (EVIDENCE EXTRACTION)
- Tạo ảnh chụp terminal chất lượng cao hiển thị câu lệnh và kết quả 3 bảng.
- Lưu tại cả thư mục gốc (`table_generation.png`) và đường dẫn phụ vụ nộp bài theo đề bài (`homework/session_05/exercise_04/table_generation.png`).

### BƯỚC 5: SOẠN THẢO TÀI LIỆU HỌC TẬP (ACADEMIC README.MD)
- Soạn thảo tài liệu chuẩn Academic Lab Report đầy đủ 8 phần chuyên sâu:
  1. Thông tin học viên & mục tiêu lab
  2. Bối cảnh dự án & Phân tích cơ chế Hibernate DDL-Auto
  3. Bảng so sánh 5 chế độ DDL-Auto (`none`, `validate`, `update`, `create`, `create-drop`)
  4. Hướng dẫn thực hành từng bước
  5. Toàn văn mã nguồn cấu hình và script
  6. Bảng kết quả kiểm thử và ảnh minh chứng
  7. Cấu trúc thư mục repository
  8. Góc mở rộng & Câu hỏi phỏng vấn chuyên sâu DevOps/SRE

### BƯỚC 6: XUẤT BẢN LÊN GITHUB
- Khởi tạo Git repo nhánh `master`.
- Commit chuẩn Conventional Commits: `feat(ddl-auto): verify hibernate ddl auto schema generation across quickbite microservices`.
- Sử dụng GitHub CLI (`gh repo create`) đẩy lên `harry-leon/Devops-Ss05-Ex04` ở chế độ public.
