# Ch04 — EF Core, PostgreSQL và Full API: EduHub Database

Bài tập Chương 04: Xây dựng hệ thống **EduHub API** theo Clean Architecture 4 lớp kết hợp EF Core 10, PostgreSQL, Dapper cho truy vấn báo cáo, RFC 9457 ProblemDetails và Serilog.

---

## 1. Cấu trúc dự án

```text
EduHub.Domain/          Entities (Member, Club, Event, Registration), Abstractions (IClubRepository, IEventRepository, IRegistrationRepository, IUnitOfWork)
EduHub.Application/     Services & CQRS Handlers (ClubService, EventService, GetEventsQuery, RegisterForEventCommand, RegistrationQueries), DTOs, PagedResult, AppExceptions
EduHub.Infrastructure/  EduHubDbContext (Fluent API + SeedAsync), Migrations (Init), EF Repositories, EfUnitOfWork, DapperEventReportQuery
EduHub.API/             Controllers (Clubs, Events, Registrations, Reports), Requests (Validation), GlobalExceptionHandler (ProblemDetails), Serilog, Dockerfile
EduHub.Tests/           Unit Tests (xUnit + Moq) và Integration Tests (SQLite in-memory)
```

---

## 2. Các nhiệm vụ đã hoàn thành

- **Nhiệm vụ 1 — EF Core, PostgreSQL, Migration & Seeding**: Cấu hình Fluent API trong `EduHubDbContext.OnModelCreating`, thiết lập `SeedAsync` (3 CLB, 2 sự kiện, 3 thành viên mẫu), cấu hình `AddDbContext` với Npgsql, tự động migrate + seed khi khởi động, và tạo migration `Init`.
- **Nhiệm vụ 2 — Repository & Unit of Work**: Cài đặt `EfClubRepository`, `EfEventRepository`, `EfRegistrationRepository`, `EfUnitOfWork` và đăng ký DI trong `Program.cs`.
- **Nhiệm vụ 3 — CRUD, DTO, Validation & Phân trang**: Hoàn thiện `SearchAsync` (lọc, sắp xếp, `Skip`/`Take`), `ClubService`, `EventService`, `GetEventsQueryHandler` cùng validation (`Requests.cs`, `FutureDateAttribute`).
- **Nhiệm vụ 4 — Registration API**: Triển khai đăng ký sự kiện (`POST`), hủy đăng ký (`DELETE`), lấy danh sách đăng ký kèm thông tin thành viên (`GET`) và kiểm tra trùng lặp / giới hạn sức chứa (`409 Conflict`, `400 Bad Request`), kèm unit test Moq.
- **Nhiệm vụ 5 — Dapper cho báo cáo**: Cài đặt `DapperEventReportQuery` với câu SQL `LEFT JOIN` / `GROUP BY` / `HAVING` trả về số lượt đăng ký từng sự kiện.
- **Nhiệm vụ 6 — ProblemDetails & Serilog**: Cài đặt `GlobalExceptionHandler` chuẩn RFC 9457 (`application/problem+json` kèm `traceId`), `AddProblemDetails`, và cấu hình structured logging với Serilog.

---

## 3. Ghi chú thiết kế

### 1. Vì sao dự án này có `IEventRepository` nhưng không tạo `IMemberRepository` hay generic `IRepository<T>`?
- Mỗi repository đại diện cho một aggregate hoặc nhóm truy vấn nghiệp vụ đặc thù (ví dụ `IEventRepository` có `SearchAsync` lọc theo CLB, từ khóa và phân trang; `IRegistrationRepository` kiểm tra đăng ký trùng và đếm số lượng theo sự kiện).
- Trong phạm vi Chương 04, `Member` chỉ được đọc để kiểm tra sự tồn tại khi đăng ký sự kiện (đã được đặt trong `IRegistrationRepository`), nên tạo riêng `IMemberRepository` là dư thừa.
- Việc tránh generic `IRepository<T>` giúp không tạo ra lớp bọc rỗng trên `DbSet<T>` vốn không mang lại giá trị nghiệp vụ mới và dễ làm lộ chi tiết `IQueryable` của EF Core ra tầng Application.

### 2. `IUnitOfWork` có cần thiết không khi `DbContext` đã là Unit of Work?
- **Lý do nên giữ `IUnitOfWork`:** Tầng `EduHub.Application` không phụ thuộc trực tiếp vào `EntityFrameworkCore`, giúp dễ dàng mock `IUnitOfWork` khi viết unit test bằng Moq và kiểm soát việc gọi `SaveChangesAsync` một lần duy nhất cho toàn bộ use case trong một transaction.
- **Lý do có thể bỏ `IUnitOfWork`:** Bản thân `DbContext` của EF Core đã hiện thực sẵn pattern Unit of Work (và mỗi `DbSet<T>` đóng vai trò Repository). Với các ứng dụng CRUD đơn giản, việc inject thẳng `DbContext` hoặc để repository tự quản lý giúp giảm boilerplate code và bớt một tầng abstraction.

---

## 4. Hướng dẫn chạy và kiểm thử

### Build và chạy Test (không cần Docker/PostgreSQL)
```bash
dotnet build EduHub.sln
dotnet test EduHub.sln
```

### Chạy ứng dụng kèm PostgreSQL (Docker)
```bash
docker compose up -d --build
# Swagger UI: http://localhost:8080/swagger
```

Hoặc chỉ chạy PostgreSQL bằng Docker và chạy API trực tiếp:
```bash
docker compose up -d postgres
dotnet run --project EduHub.API --urls http://localhost:5000
# Swagger UI: http://localhost:5000/swagger
```

---

## 5. Danh sách Endpoint chính

| Method | Route | Kết quả |
|---|---|---|
| GET | `/api/clubs?search=&page=&pageSize=` | `200 OK` (phân trang) |
| GET, PUT, DELETE | `/api/clubs/{id}` | `200` / `404`, `204` |
| POST | `/api/clubs` | `201 Created` / `400 Bad Request` |
| GET | `/api/events?clubId=&search=&page=&pageSize=` | `200 OK` (phân trang) |
| GET, PUT, DELETE | `/api/events/{id}` | `200` / `400` / `404`, `204` |
| POST | `/api/events` | `201 Created` / `400 Bad Request` |
| POST | `/api/events/{eventId}/registrations` | `201` / `400` / `404` / `409` |
| GET | `/api/events/{eventId}/registrations` | `200 OK` / `404 Not Found` |
| DELETE | `/api/events/{eventId}/registrations/{registrationId}` | `204 No Content` / `404 Not Found` |
| GET | `/api/reports/events?minRegistered=` | `200 OK` (Dapper report) |
