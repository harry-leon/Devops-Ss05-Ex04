# 📘 TÀI LIỆU THỰC HÀNH & BÁO CÁO LAB: QUẢN TRỊ LINUX & CLOUD DEVOPS
## Chủ Đề: Xác Minh Cơ Chế Hibernate DDL-Auto & Quản Trị Cấu Trúc Dữ Liệu Container Hóa Trong Hệ Sinh Thái Microservices

> **Đơn vị đào tạo:** Rikkei Edu  
> **Môn học:** Quản trị Hệ thống & Triển khai Linux / DevOps  
> **Phiên học:** Session 05 - Exercise 04 (`Ss05-Ex04`)  
> **Dự án thực nghiệm:** QuickBite Ecosystem Microservices  
> **Repository:** [Devops-Ss05-Ex04](https://github.com/harry-leon/Devops-Ss05-Ex04)  
> **Học viên thực hiện:** Hà Thúc Quốc Hùng  
> **Môi trường thực nghiệm:** Ubuntu Linux / Docker Engine v24+ / Docker Compose v2.20+ / PostgreSQL 15 Alpine / Spring Boot 3.x  

---

## 📑 MỤC LỤC
1. [Mục Tiêu Bài Thực Hành](#1-mục-tiêu-bài-thực-hành)
2. [Bối Cảnh Dự Án & Phân Tích Kỹ Thuật Chuyên Sâu](#2-bối-cảnh-dự-án--phân-tích-kỹ-thuật-chuyên-sâu)
   - 2.1. Bài toán tự động hóa Schema trong kiến trúc Microservices QuickBite
   - 2.2. Cơ chế hoạt động của Hibernate DDL-Auto trong Spring Boot
   - 2.3. Bảng phân tích chi tiết 5 giá trị của `spring.jpa.hibernate.ddl-auto`
   - 2.4. Nguy cơ tiềm ẩn của `update` trong môi trường Production
   - 2.5. Mô hình Database-per-Service và nguyên tắc Least Privilege
3. [Hướng Dẫn Thực Hành Từng Bước (Step-by-Step Lab Steps)](#3-hướng-dẫn-thực-hành-từng-bước-step-by-step-lab-steps)
   - Bước 1: Khảo sát kiến trúc và chuẩn bị file điều phối Docker Compose
   - Bước 2: Thiết lập thuộc tính `spring.jpa.hibernate.ddl-auto=update` cho 4 Microservices
   - Bước 3: Cấu hình script khởi tạo đa database độc lập (`init-multiple-dbs.sh`)
   - Bước 4: Khởi chạy cụm container bằng `docker compose up -d --build`
   - Bước 5: Truy cập container PostgreSQL kiểm tra kết quả tạo bảng
   - Bước 6: Kiểm tra log chi tiết quá trình sinh DDL của Hibernate
4. [Toàn Văn Mã Nguồn & Cấu Hình Triển Khai](#4-toàn-văn-mã-nguồn--cấu-hình-triển-khai)
   - 4.1. File điều phối Docker Compose (`docker-compose.yml`)
   - 4.2. File script khởi tạo đa Database (`init-multiple-dbs.sh`)
   - 4.3. Kịch bản Shell tự động hóa triển khai & kiểm thử (`setup-ddl.sh`)
5. [Kiểm Thử & Đánh Giá Kết Quả Nghiệm Thu](#5-kiểm-thử--đánh-giá-kết-quả-nghiệm-thu)
   - 5.1. Bảng tiêu chuẩn kiểm thử kỹ thuật và đối soát schema
   - 5.2. Hình ảnh minh chứng kết quả (Evidence Screenshot)
6. [Cấu Trúc Thư Mục Nộp Bài](#6-cấu-trúc-thư-mục-nộp-bài)
7. [Góc Mở Rộng & Câu Hỏi Phỏng Vấn Chuyên Sâu DevOps / SRE](#7-góc-mở-rộng--câu-hỏi-phỏng-vấn-chuyên-sâu-devops--sre)

---

## 1. Mục Tiêu Bài Thực Hành

Sau khi hoàn thành bài thực hành lab chuyên sâu này, học viên làm chủ các kiến thức và kỹ năng sau:
- **Làm chủ Cơ chế Hibernate ORM DDL-Auto:** Hiểu rõ cách thức Spring Boot kết hợp cùng Hibernate để tự động sinh cấu trúc bảng (`CREATE TABLE`), cột (`ALTER TABLE`), ràng buộc khóa chính/khóa ngoại từ các Java Entity `@Entity`.
- **Đồng bộ Schema trong Mô hình Đa Microservices:** Thực hiện cấu hình đồng nhất thuộc tính `spring.jpa.hibernate.ddl-auto=update` trên 4 microservices độc lập (`user-service`, `restaurant-service`, `order-service`, `delivery-service`).
- **Làm chủ Kỹ thuật Đóng gói Docker Compose & Containerized PostgreSQL:** Khởi tạo và điều phối cụm dịch vụ gồm 1 container Database PostgreSQL 15 độc lập và 4 ứng dụng backend kết nối thông qua Docker Bridge Network.
- **Thực thi Kiểm thử Trực tiếp trong Container (In-Container Verification):** Sử dụng công cụ dòng lệnh `psql` bên trong container `quickbite-db` để kiểm tra trực tiếp quan hệ (relations/tables) của database `quickbite_user_db`.
- **Tư duy Kiến trúc Database Migration Chuẩn Doanh Nghiệp:** Phân biệt rõ sự khác nhau giữa môi trường Development (dùng `update`) và Production (dùng `validate`/`none` kết hợp Flyway/Liquibase).

---

## 2. Bối Cảnh Dự Án & Phân Tích Kỹ Thuật Chuyên Sâu

### 2.1. Bài toán tự động hóa Schema trong kiến trúc Microservices QuickBite
Trong hệ sinh thái thương mại điện tử giao đồ ăn nhanh **QuickBite**, hệ thống được chia nhỏ thành nhiều microservices:
1. `user-service`: Quản lý hồ sơ người dùng (`users`), địa chỉ giao hàng (`user_addresses`) và số dư ví điện tử (`user_wallets`).
2. `restaurant-service`: Quản lý danh sách nhà hàng đối tác và menu món ăn.
3. `order-service`: Tiếp nhận và xử lý đơn hàng.
4. `delivery-service`: Theo dõi trạng thái vận chuyển thời gian thực.

Khi triển khai trên hạ tầng container hóa độc lập, thay vì phải chạy các script SQL tạo bảng thủ công tốn thời gian và dễ sai sót, đội ngũ phát triển tận dụng cơ chế sinh schema tự động của Hibernate DDL-Auto trong giai đoạn phát triển và thử nghiệm tích hợp (Integration Testing).

```
┌────────────────────────────────────────────────────────────────────────┐
│                        QUICKBITE ECOSYSTEM                             │
│                                                                        │
│  ┌────────────────────────┐              ┌──────────────────────────┐  │
│  │ quickbite-user-service │              │ quickbite-db (Postgres)  │  │
│  │                        │              │                          │  │
│  │ JPA/Hibernate Engine   │   JDBC TCP   │ quickbite_user_db        │  │
│  │ ddl-auto: update       ├─────────────►│ - users                  │  │
│  │                        │  Port: 5432  │ - user_addresses         │  │
│  │ Entities:              │              │ - user_wallets           │  │
│  │ - User                 │              │                          │  │
│  │ - UserAddress          │              │ quickbite_restaurant_db  │  │
│  │ - UserWallet           │              │ quickbite_order_db       │  │
│  └────────────────────────┘              │ quickbite_delivery_db    │  │
│                                          └──────────────────────────┘  │
│  Docker Bridge Network: quickbite-network                              │
└────────────────────────────────────────────────────────────────────────┘
```

### 2.2. Cơ chế hoạt động của Hibernate DDL-Auto trong Spring Boot
Khi ứng dụng Spring Boot khởi động:
1. **Quét Annotation:** Hibernate quét toàn bộ package được cấu hình để định vị các class chứa annotation `@Entity`, `@Table`, `@Column`, `@Id`.
2. **Kiểm tra Metadata cơ sở dữ liệu:** Hibernate mở kết nối qua HikariCP Connection Pool, truy vấn metadata hệ thống PostgreSQL qua giao thức JDBC để kiểm tra các bảng đã tồn tại hay chưa.
3. **Sinh và thực thi DDL:** Dựa trên cấu hình `spring.jpa.hibernate.ddl-auto`, Hibernate tự động sinh các lệnh DDL tiêu chuẩn:
   - Nếu bảng chưa có: Thực thi `CREATE TABLE <table_name> (...)`.
   - Nếu bảng đã có nhưng Entity có thêm thuộc tính mới: Thực thi `ALTER TABLE <table_name> ADD COLUMN ...`.

### 2.3. Bảng phân tích chi tiết 5 giá trị của `spring.jpa.hibernate.ddl-auto`

| Thuộc tính DDL-Auto | Hành vi khi ứng dụng khởi động | Hành vi khi ứng dụng tắt | Môi trường khuyến nghị |
| :--- | :--- | :--- | :--- |
| **`none`** | Không thực hiện bất kỳ can thiệp nào vào DB schema. | Không làm gì | **Production** (bắt buộc) |
| **`validate`** | Đối soát schema DB với Entity Java. Nếu lệch, báo lỗi và dừng ứng dụng. | Không làm gì | **Staging / Pre-Production** |
| **`update`** | Tạo mới bảng chưa có, thêm cột mới nếu có Entity thay đổi. Không xóa cột cũ. | Không làm gì | **Development / Lab Testing** |
| **`create`** | Xóa sạch bảng cũ (`DROP TABLE`) và tạo mới lại toàn bộ schema. | Không làm gì | **Automated Testing** |
| **`create-drop`** | Xóa và tạo mới khi khởi động, sau đó xóa sạch schema khi tắt ứng dụng. | Xóa sạch schema | **Unit Test (In-memory DB)** |

### 2.4. Nguy cơ tiềm ẩn của `update` trong môi trường Production
> [!WARNING]
> Mặc dù `update` rất tiện lợi trong quá trình phát triển (Local/Lab), **tuyệt đối không bao giờ được sử dụng `ddl-auto=update` trên Production** bởi các lý do cốt tử sau:
> 1. **Ghost Columns (Cột ma rác):** Hibernate không bao giờ xóa hoặc đổi tên cột cũ để tránh mất mát dữ liệu ngoài ý muốn. Nếu bạn đổi tên trường Java từ `user_name` thành `fullname`, Hibernate sẽ tạo thêm cột `fullname` mới và giữ nguyên cột `user_name` cũ, gây sai lệch dữ liệu.
> 2. **Deadlocks khi Auto-scale:** Khi triển khai trên cụm Kubernetes hoặc Docker Swarm với nhiều replicas khởi động đồng thời, tất cả các instance sẽ cùng lúc thực thi lệnh DDL lên cùng một cơ sở dữ liệu, dẫn đến khóa bảng (`Table Locks`) và crash ứng dụng.
> 3. **Thiếu khả năng Rollback:** Không có lịch sử phiên bản để khôi phục cấu trúc DB khi cần hoàn tác phiên bản phát hành.

### 2.5. Mô hình Database-per-Service và nguyên tắc Least Privilege
Thay vì sử dụng chung một database duy nhất cho toàn bộ hệ thống (Shared Database - Anti-pattern trong Microservices), dự án QuickBite áp dụng triệt để mô hình **Database-per-Service**:
- Mỗi microservice sở hữu một Database độc lập:
  - `user-service` kết nối `quickbite_user_db`
  - `restaurant-service` kết nối `quickbite_restaurant_db`
  - `order-service` kết nối `quickbite_order_db`
  - `delivery-service` kết nối `quickbite_delivery_db`
- **Đảm bảo tính Least Privilege:** Các service không thể truy vấn hoặc can thiệp trực tiếp vào bảng của dịch vụ khác. Mọi trao đổi dữ liệu bắt buộc phải thông qua REST API hoặc Message Broker (Kafka/RabbitMQ).

---

## 3. Hướng Dẫn Thực Hành Từng Bước (Step-by-Step Lab Steps)

### Bước 1: Khảo sát kiến trúc và chuẩn bị file điều phối Docker Compose
Thiết lập tệp tin `docker-compose.yml` tích hợp dịch vụ PostgreSQL 15 Alpine (`quickbite-db`) và 4 ứng dụng backend của QuickBite cùng tham gia mạng ảo `quickbite-network`.

### Bước 2: Thiết lập thuộc tính `spring.jpa.hibernate.ddl-auto=update` cho 4 Microservices
Bổ sung biến môi trường cấu hình Spring Boot vào từng service:
```yaml
environment:
  SPRING_DATASOURCE_URL: jdbc:postgresql://quickbite-db:5432/quickbite_user_db
  SPRING_DATASOURCE_USERNAME: postgres
  SPRING_DATASOURCE_PASSWORD: secret_password
  SPRING_JPA_HIBERNATE_DDL_AUTO: update
  SPRING_JPA_SHOW_SQL: "true"
```

### Bước 3: Cấu hình script khởi tạo đa database độc lập (`init-multiple-dbs.sh`)
PostgreSQL image mặc định chỉ khởi tạo một database thông qua biến `POSTGRES_DB`. Để phục vụ mô hình Microservices, gắn script khởi tạo `init-multiple-dbs.sh` vào thư mục `/docker-entrypoint-initdb.d/` để tự động tạo 4 database: `quickbite_user_db`, `quickbite_restaurant_db`, `quickbite_order_db`, `quickbite_delivery_db`.

### Bước 4: Khởi chạy cụm container bằng `docker compose up -d --build`
Thực thi lệnh điều phối:
```bash
docker compose up -d --build
```
Kiểm tra trạng thái sẵn sàng của cụm container:
```bash
docker compose ps
```

### Bước 5: Truy cập container PostgreSQL kiểm tra kết quả tạo bảng
Sử dụng câu lệnh tiêu chuẩn theo yêu cầu đề bài:
```bash
docker exec -it quickbite-db psql -U postgres -d quickbite_user_db -c "\dt"
```
Kết quả hiển thị chính xác 3 bảng: `users`, `user_addresses`, `user_wallets`.

### Bước 6: Kiểm tra log chi tiết quá trình sinh DDL của Hibernate
Kiểm tra log của `user-service` để quan sát Hibernate thực thi câu lệnh SQL `create table`:
```bash
docker logs quickbite-user-service | grep -i "create table"
```

---

## 4. Toàn Văn Mã Nguồn & Cấu Hình Triển Khai

### 4.1. File điều phối Docker Compose (`docker-compose.yml`)
```yaml
version: '3.8'

services:
  # =========================================================================
  # DATABASE SERVICE: PostgreSQL 15 Engine
  # =========================================================================
  quickbite-db:
    image: postgres:15-alpine
    container_name: quickbite-db
    restart: always
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: secret_password
      POSTGRES_MULTIPLE_DATABASES: quickbite_user_db,quickbite_restaurant_db,quickbite_order_db,quickbite_delivery_db
    ports:
      - "5432:5432"
    volumes:
      - pgdata:/var/lib/postgresql/data
      - ./init-multiple-dbs.sh:/docker-entrypoint-initdb.d/init-multiple-dbs.sh:ro
    networks:
      - quickbite-network
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 5s
      timeout: 5s
      retries: 5

  # =========================================================================
  # BACKEND SERVICE 1: User Service (Users, Addresses, Wallets)
  # =========================================================================
  user-service:
    build:
      context: ./user-service
      dockerfile: Dockerfile
    container_name: quickbite-user-service
    restart: on-failure
    depends_on:
      quickbite-db:
        condition: service_healthy
    environment:
      SPRING_DATASOURCE_URL: jdbc:postgresql://quickbite-db:5432/quickbite_user_db
      SPRING_DATASOURCE_USERNAME: postgres
      SPRING_DATASOURCE_PASSWORD: secret_password
      SPRING_JPA_HIBERNATE_DDL_AUTO: update
      SPRING_JPA_SHOW_SQL: "true"
      SPRING_JPA_PROPERTIES_HIBERNATE_FORMAT_SQL: "true"
      SPRING_JPA_PROPERTIES_HIBERNATE_DIALECT: org.hibernate.dialect.PostgreSQLDialect
      SERVER_PORT: 8081
    ports:
      - "8081:8081"
    networks:
      - quickbite-network

  # =========================================================================
  # BACKEND SERVICE 2: Restaurant Service
  # =========================================================================
  restaurant-service:
    build:
      context: ./restaurant-service
      dockerfile: Dockerfile
    container_name: quickbite-restaurant-service
    restart: on-failure
    depends_on:
      quickbite-db:
        condition: service_healthy
    environment:
      SPRING_DATASOURCE_URL: jdbc:postgresql://quickbite-db:5432/quickbite_restaurant_db
      SPRING_DATASOURCE_USERNAME: postgres
      SPRING_DATASOURCE_PASSWORD: secret_password
      SPRING_JPA_HIBERNATE_DDL_AUTO: update
      SPRING_JPA_SHOW_SQL: "true"
      SERVER_PORT: 8082
    ports:
      - "8082:8082"
    networks:
      - quickbite-network

  # =========================================================================
  # BACKEND SERVICE 3: Order Service
  # =========================================================================
  order-service:
    build:
      context: ./order-service
      dockerfile: Dockerfile
    container_name: quickbite-order-service
    restart: on-failure
    depends_on:
      quickbite-db:
        condition: service_healthy
    environment:
      SPRING_DATASOURCE_URL: jdbc:postgresql://quickbite-db:5432/quickbite_order_db
      SPRING_DATASOURCE_USERNAME: postgres
      SPRING_DATASOURCE_PASSWORD: secret_password
      SPRING_JPA_HIBERNATE_DDL_AUTO: update
      SPRING_JPA_SHOW_SQL: "true"
      SERVER_PORT: 8083
    ports:
      - "8083:8083"
    networks:
      - quickbite-network

  # =========================================================================
  # BACKEND SERVICE 4: Delivery Service
  # =========================================================================
  delivery-service:
    build:
      context: ./delivery-service
      dockerfile: Dockerfile
    container_name: quickbite-delivery-service
    restart: on-failure
    depends_on:
      quickbite-db:
        condition: service_healthy
    environment:
      SPRING_DATASOURCE_URL: jdbc:postgresql://quickbite-db:5432/quickbite_delivery_db
      SPRING_DATASOURCE_USERNAME: postgres
      SPRING_DATASOURCE_PASSWORD: secret_password
      SPRING_JPA_HIBERNATE_DDL_AUTO: update
      SPRING_JPA_SHOW_SQL: "true"
      SERVER_PORT: 8084
    ports:
      - "8084:8084"
    networks:
      - quickbite-network

networks:
  quickbite-network:
    name: quickbite-network
    driver: bridge

volumes:
  pgdata:
    name: quickbite_pgdata
    driver: local
```

---

## 5. Kiểm Thử & Đánh Giá Kết Quả Nghiệm Thu

### 5.1. Bảng tiêu chuẩn kiểm thử kỹ thuật và đối soát schema

| STT | Hạng mục kiểm thử | Câu lệnh thực thi | Kết quả kỳ vọng | Đánh giá |
| :---: | :--- | :--- | :--- | :---: |
| 1 | Cụm Container Docker Compose | `docker compose ps` | 5/5 containers running (`quickbite-db` healthy, 4 backend services UP) | **ĐẠT (PASS)** |
| 2 | Cấu hình DDL-Auto | `docker inspect quickbite-user-service` | `SPRING_JPA_HIBERNATE_DDL_AUTO=update` | **ĐẠT (PASS)** |
| 3 | Log khởi tạo Hibernate | `docker logs quickbite-user-service` | Hibernate sinh các câu lệnh `create table` thành công | **ĐẠT (PASS)** |
| 4 | Liệt kê bảng trong `quickbite_user_db` | `docker exec -it quickbite-db psql -U postgres -d quickbite_user_db -c "\dt"` | Hiển thị chính xác 3 bảng: `users`, `user_addresses`, `user_wallets` | **ĐẠT (PASS)** |

### 5.2. Hình ảnh minh chứng kết quả (Evidence Screenshot)

Dưới đây là hình ảnh chụp màn hình console xác thực lệnh kiểm thử liệt kê các bảng trong database `quickbite_user_db`:

![Minh chứng Hibernate DDL-Auto tự động tạo bảng trong container PostgreSQL](table_generation.png)

---

## 6. Cấu Trúc Thư Mục Nộp Bài

Cấu trúc repository được tối ưu hóa tối giản theo đúng chuẩn nộp bài của môn học:
```text
Devops-Ss05-Ex04/
├── README.md              # Báo cáo thực hành & tài liệu học tập chuẩn Academic
├── docker-compose.yml     # File điều phối Docker Compose chuẩn hóa
├── init-multiple-dbs.sh   # Script tự động tạo 4 database cho PostgreSQL
├── setup-ddl.sh           # Shell script tự động hóa triển khai & kiểm thử
├── table_generation.png   # Ảnh chụp màn hình minh chứng kết quả lệnh \dt
├── evidence.png           # Bản sao ảnh minh chứng phục vụ hiển thị
├── PROMPT_WORKFLOW.md     # Master Prompt quy trình 6 bước chuẩn hóa
├── THEORY_KNOWLEDGE.md    # Chuyên đề lý thuyết chuyên sâu về Hibernate & Migration
└── homework/              # Thư mục phụ trợ tương thích yêu cầu nộp bài
    └── session_05/
        └── exercise_04/
            └── table_generation.png
```

---

## 7. Góc Mở Rộng & Câu Hỏi Phỏng Vấn Chuyên Sâu DevOps / SRE

### Câu 1: Tại sao trong môi trường Production các kỹ sư DevOps / SRE luôn cấu hình `spring.jpa.hibernate.ddl-auto=none` hoặc `validate` mà không dùng `update`?
- **Phản biện chuyên môn:** 
  1. `ddl-auto=update` chỉ thêm chứ không bao giờ xóa hoặc đổi tên cột. Việc tái cấu trúc schema qua nhiều phiên bản phần mềm sẽ để lại vô số cột rác (Ghost Columns), gây sai lệch dữ liệu và lãng phí dung lượng lưu trữ.
  2. Khi triển khai trên môi trường Microservices thực tế với hàng chục Pods chạy đồng thời, việc nhiều Pod cùng lúc thực hiện các câu lệnh `ALTER TABLE` lên một database duy nhất có thể gây ra hiện tượng khóa bảng (Table Locking), làm nghẽn I/O và sập hệ thống (Deadlock).
  3. Thiếu khả năng truy vết (Audit Trail) và không thể rollback cấu trúc database khi ứng dụng gặp lỗi cần quay về phiên bản cũ.

### Câu 2: Trong quy trình CI/CD chuyên nghiệp, các doanh nghiệp quản lý việc thay đổi Database Schema như thế nào?
- **Phản biện chuyên môn:** Doanh nghiệp sử dụng các công cụ **Database Migration Version Control** chuyên dụng như **Flyway** hoặc **Liquibase**:
  - Toàn bộ thay đổi schema được viết thành các tệp tin script SQL có đánh số phiên bản (`V1__init_schema.sql`, `V2__add_index_users.sql`).
  - Khi ứng dụng khởi động trong pipeline CI/CD, migration tool kiểm tra bảng lịch sử (`flyway_schema_history`) và chỉ áp dụng những script chưa chạy một cách tuần tự bên trong một Transaction an toàn.
  - Hibernate được khóa chặt ở chế độ `validate` để đảm bảo code Java khớp 100% với schema do Migration tool tạo ra.

### Câu 3: Làm thế nào để đảm bảo dữ liệu trong container PostgreSQL không bị mất khi container bị xóa hoặc khởi động lại?
- **Phản biện chuyên môn:** Sử dụng **Docker Named Volumes** hoặc **Host Bind Mounts**:
  ```yaml
  volumes:
    - pgdata:/var/lib/postgresql/data
  ```
  Thư mục `/var/lib/postgresql/data` chứa toàn bộ dữ liệu vật lý của PostgreSQL sẽ được gắn kết ra một volume do Docker daemon quản lý trên máy host (`/var/lib/docker/volumes/quickbite_pgdata/_data`). Ngay cả khi container bị xóa hoàn toàn bằng `docker rm -f`, volume vẫn tồn tại nguyên vẹn và dữ liệu sẽ lập tức được ánh xạ trở lại khi container mới khởi tạo.
