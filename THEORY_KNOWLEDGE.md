# 🧠 CHUYÊN ĐỀ LÝ THUYẾT CHUYÊN SÂU: HIBERNATE ORM DDL-AUTO, DATA PERSISTENCE & DATABASE MIGRATION STRATEGIES
## TÀI LIỆU NGHIÊN CỨU DÀNH CHO KỸ SƯ DEVOPS & BACKEND ARCHITECT

---

## 📑 MỤC LỤC
1. [Bản Chất Của Hibernate ORM & Java Persistence API (JPA)](#1-bản-chất-của-hibernate-orm--java-persistence-api-jpa)
2. [Cơ Chế Hoạt Động Của Hibernate DDL-Auto](#2-cơ-chế-hoạt-động-của-hibernate-ddl-auto)
3. [Bảng Phân Tích Chi Tiết 5 Chế Độ DDL-Auto](#3-bảng-phân-tích-chi-tiết-5-chế-độ-ddl-auto)
4. [Mối Quan Hệ Giữa Spring Boot Auto-Configuration & Hibernate](#4-mối-quan-hệ-giữa-spring-boot-auto-configuration--hibernate)
5. [Rủi Ro Của `ddl-auto=update` Trong Môi Trường Production](#5-rủi-ro-của-ddl-autoupdate-trong-môi-trường-production)
6. [Giải Pháp Chuẩn Doanh Nghiệp: Flyway & Liquibase Migration](#6-giải-pháp-chuẩn-doanh-nghiệp-flyway--liquibase-migration)
7. [Mô Hình Database-per-Service Trong Kiến Trúc Microservices](#7-mô-hình-database-per-service-trong-kiến-trúc-microservices)

---

## 1. Bản Chất Của Hibernate ORM & Java Persistence API (JPA)

### 1.1. Khái niệm ORM (Object-Relational Mapping)
Trong phát triển ứng dụng doanh nghiệp, mô hình dữ liệu trong mã nguồn Java được biểu diễn dưới dạng **Đối tượng (Objects)** thông qua mô hình Hướng đối tượng (OOP: Encapsulation, Inheritance, Polymorphism). Ngược lại, cơ sở dữ liệu quan hệ (RDBMS) như PostgreSQL, MySQL lại quản lý dữ liệu dưới dạng **Bảng (Tables)**, hàng (rows) và khóa ngoại (Foreign Keys). Sự bất tương thích này được gọi là hiện tượng **Object-Relational Impedance Mismatch**.

**Hibernate ORM** đóng vai trò là một tầng trừu tượng (Abstraction Layer) trung gian, tự động chuyển đổi giữa các thực thể Java (Entities) và các bảng trong cơ sở dữ liệu, loại bỏ nhu cầu phải viết các truy vấn SQL thuần thủ công (JDBC Boilerplate Code).

```
┌────────────────────────────────────────────────────────┐
│             Java Application Layer                     │
│  @Entity User { Long id; String name; Set addresses; } │
└──────────────────────────┬─────────────────────────────┘
                           │
                           ▼
┌────────────────────────────────────────────────────────┐
│             Hibernate ORM Engine                       │
│  - Entity Metadata Parser (Annotation / XML)          │
│  - Schema Management Tool (DDL Generation)             │
│  - SessionFactory & Entity Manager Persistence         │
└──────────────────────────┬─────────────────────────────┘
                           │ JDBC Driver (HikariCP)
                           ▼
┌────────────────────────────────────────────────────────┐
│             PostgreSQL Database Engine                 │
│  CREATE TABLE users (id BIGSERIAL PRIMARY KEY, ...);   │
└────────────────────────────────────────────────────────┘
```

---

## 2. Cơ Chế Hoạt Động Của Hibernate DDL-Auto

Hibernate cung cấp tính năng **Schema Management Tool** (`SchemaExport`, `SchemaUpdate`, `SchemaValidator`). Khi ứng dụng Spring Boot khởi động, tiến trình diễn ra như sau:

1. **Quét Metadata Thực Thể (Entity Discovery):**
   Hibernate quét toàn bộ classpath để tìm các lớp được đánh dấu bằng `@Entity`, `@Table`, `@Column`, `@OneToMany`, `@ManyToOne`, `@JoinColumn`.
2. **Khởi tạo Database Connection:**
   Thông qua HikariCP Connection Pool, Hibernate kết nối tới database chỉ định (ví dụ: `quickbite_user_db`).
3. **Truy vấn Database Metadata (Catalog Inspection):**
   Hibernate thực hiện các lệnh nội bộ lấy thông tin các bảng hiện có, cột, kiểu dữ liệu, index và constraints qua JDBC `DatabaseMetaData`.
4. **So khớp Schema (Schema Comparison):**
   Hibernate so sánh cấu trúc metadata từ code Java với cấu trúc vật lý thực tế trong database.
5. **Thực thi DDL Statements:**
   Tùy theo cấu hình `hibernate.hbm2ddl.auto` (hoặc `spring.jpa.hibernate.ddl-auto`), Hibernate sẽ sinh và thực thi các câu lệnh DDL tương ứng.

---

## 3. Bảng Phân Tích Chi Tiết 5 Chế Độ DDL-Auto

| Chế độ | Hành động khi khởi động (Startup) | Hành động khi tắt (Shutdown) | Trường hợp sử dụng lý tưởng | Mức độ rủi ro Data Loss |
| :--- | :--- | :--- | :--- | :---: |
| **`none`** | Không thực hiện bất kỳ thao tác nào với DB schema. | Không | Môi trường **Production**. Bắt buộc dùng kèm Flyway/Liquibase. | **An toàn tuyệt đối (0%)** |
| **`validate`** | Kiểm tra xem schema hiện tại có khớp 100% với Entity Java không. Nếu lệch, ném ngoại lệ `SchemaManagementException` và dừng ứng dụng. | Không | Môi trường **Staging / Pre-production**. Đảm bảo code và DB đồng bộ. | **An toàn tuyệt đối (0%)** |
| **`update`** | So sánh và tự động thêm mới các bảng (`CREATE TABLE`), thêm cột mới (`ALTER TABLE ADD COLUMN`), thêm khóa ngoại nếu chưa tồn tại. **Không bao giờ xóa cột/bảng cũ**. | Không | Môi trường **Development / Local Sandbox**. Giúp dev thêm tính năng nhanh. | **Thấp - Trung bình** (Rác DB) |
| **`create`** | Xóa toàn bộ các bảng hiện có (`DROP TABLE IF EXISTS`) và tạo mới lại schema từ đầu theo Entity Java. | Không | Chạy Unit Test / Integration Test tự động. | **Rất cao (100% mất dữ liệu cũ)** |
| **`create-drop`** | Xóa và tạo mới khi khởi động, sau đó **xóa sạch toàn bộ schema khi SessionFactory đóng lại** (ứng dụng tắt). | Xóa sạch bảng | In-memory Database (H2, SQLite) cho Integration Test tự hủy. | **Tuyệt đối (Mất dữ liệu khi tắt)** |

---

## 4. Mối Quan Hệ Giữa Spring Boot Auto-Configuration & Hibernate

Trong Spring Boot, có hai thuộc tính cấu hình dễ gây nhầm lẫn:
1. `spring.jpa.hibernate.ddl-auto`: Thuộc tính trực tiếp cấu hình cho Hibernate ORM.
2. `spring.jpa.generate-ddl`: Cờ boolean kích hoạt tính năng sinh DDL của JPA Provider.

### Quy tắc ngầm định (Default Behavior) của Spring Boot:
- Nếu ứng dụng sử dụng **In-memory Database** (H2, HSQL, Derby): Spring Boot mặc định chọn `create-drop`.
- Nếu ứng dụng sử dụng **External Database** (PostgreSQL, MySQL, Oracle): Spring Boot mặc định chọn `none`.
- Do đó, khi muốn Hibernate tự tạo bảng trong container PostgreSQL độc lập, kỹ sư DevOps **bắt buộc phải khai báo tường minh**:
  ```yaml
  spring:
    jpa:
      hibernate:
        ddl-auto: update
  ```

---

## 5. Rủi Ro Của `ddl-auto=update` Trong Môi Trường Production

Mặc dù `update` rất tiện lợi trong quá trình phát triển (Local Development), việc để thuộc tính này lọt vào môi trường Production là một **lỗi nghiêm trọng (Anti-pattern)** vì các lý do sau:

1. **Không hỗ trợ đổi tên cột (Rename Column):**  
   Nếu dev đổi tên trường từ `user_name` sang `full_name`, Hibernate sẽ thực hiện `ALTER TABLE ADD full_name ...`. Kết quả là bảng tồn tại cả hai cột, dữ liệu cũ nằm ở `user_name` trong khi ứng dụng đọc `full_name` dẫn đến mất tính nhất quán (NULL value).
2. **Không tự động xóa cột cũ (No Drop Columns):**  
   Khi xóa một trường trong Entity, Hibernate không xóa cột tương ứng trong database để tránh mất dữ liệu ngoài ý muốn. Qua nhiều chu kỳ release, cơ sở dữ liệu sẽ chứa đầy các "cột rác" (Ghost Columns).
3. **Nguy cơ Deadlock khi nhiều Pods khởi động cùng lúc:**  
   Trong cụm Kubernetes / Docker Swarm, khi scale 10 Pods cùng lúc, cả 10 tiến trình đều cố gắng gửi lệnh `ALTER TABLE` đến cùng một database, gây khóa bảng (Table Lock), dẫn đến `DeadlockException` hoặc làm crash database.
4. **Không thể Rollback:**  
   Khi triển khai phiên bản lỗi, việc rollback mã nguồn không thể tự động phục hồi cấu trúc DB về trạng thái trước đó.

---

## 6. Giải Pháp Chuẩn Doanh Nghiệp: Flyway & Liquibase Migration

Trong quy trình CI/CD chuẩn hóa của các công ty công nghệ lớn, toàn bộ việc thay đổi cấu trúc DB được quản lý bằng **Database Version Control (Migration Tools)**:

```
src/main/resources/db/migration/
├── V1__create_users_table.sql
├── V2__create_user_addresses_table.sql
├── V3__create_user_wallets_table.sql
└── V4__add_index_on_user_email.sql
```

- **Quy trình hoạt động:**
  - `spring.jpa.hibernate.ddl-auto` được đặt là `validate` hoặc `none`.
  - Khi ứng dụng khởi động, Flyway kiểm tra bảng lịch sử `flyway_schema_history`.
  - Các script SQL chưa chạy sẽ được thực thi tuần tự trong một Transaction an toàn.
  - Đảm bảo tính nhất quán 100% giữa các môi trường Dev -> Staging -> Production.

---

## 7. Mô Hình Database-per-Service Trong Kiến Trúc Microservices

Bài lab `Devops-Ss05-Ex04` minh họa trực quan mô hình **Database-per-Service**:
- Mỗi microservice quản lý một Database riêng biệt:
  - `user-service` -> `quickbite_user_db`
  - `restaurant-service` -> `quickbite_restaurant_db`
  - `order-service` -> `quickbite_order_db`
  - `delivery-service` -> `quickbite_delivery_db`
- **Lợi ích:**
  - **Decoupling:** Thay đổi schema của `user-service` không ảnh hưởng tới `order-service`.
  - **Autonomous Scaling:** Tách biệt tài nguyên và tải truy vấn.
  - **Security & Least Privilege:** Service này không thể truy cập trái phép bảng của service khác.
