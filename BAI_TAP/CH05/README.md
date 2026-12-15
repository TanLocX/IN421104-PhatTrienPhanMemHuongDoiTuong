# Ch05 — Authentication và Security: JWT + QR Check-in

Bài tập Chương 05: Triển khai xác thực và bảo mật cho **EduHub API** với Argon2id, JWT access token + rotating refresh token, ASP.NET Core Identity, authorization policies, QR check-in ký bằng HMAC-SHA256, CORS, HTTPS và rate limiting.

---

## 1. Cấu trúc dự án

```text
EduHub.Domain/          Entities (Club, Event, Registration, CheckIn, RefreshToken), Roles
EduHub.Application/     Auth commands (LoginCommand, RefreshCommand), CheckInService, Abstractions
EduHub.Infrastructure/  Argon2PasswordHasher, IdentityArgon2Hasher, JwtTokenService, QrTokenService, EduHubDbContext, DbSeeder, Repositories
EduHub.API/             AuthController, ClubsController, EventsController, Policies, Rate Limiting, Program.cs
EduHub.Tests/           Unit Tests (xUnit) cho Login, Refresh Token Rotation, QrTokenService, CheckInService
```

---

## 2. Các nhiệm vụ đã hoàn thành

- **Nhiệm vụ 1 — Argon2id Password Hashing**: Cài đặt `Argon2PasswordHasher` (64 MB memory, 4 iterations, parallelism 2, 16-byte random salt) và tích hợp với ASP.NET Core Identity thông qua `IdentityArgon2Hasher`.
- **Nhiệm vụ 2 — JWT Access Token & Refresh Token Rotation**:
  - `JwtTokenService`: tạo access token (HS256) chứa claim `sub`, `email`, `role`, `permission` cùng `MapInboundClaims = false`, `RoleClaimType = "role"`.
  - `LoginCommand` & `RefreshCommand`: phát hành cặp token, lưu SHA-256 của refresh token vào DB, xoay vòng refresh token mỗi lần làm mới và thu hồi toàn bộ token của user nếu phát hiện reuse token đã thu hồi.
  - `AuthController`: `POST /api/auth/register`, `/login`, `/refresh`, `/logout`, `GET /api/auth/me`.
- **Nhiệm vụ 3 — Identity, Roles, Claims & Policies**:
  - Policy `AdminOnly` và `CanIssueQr` (Admin hoặc claim `permission = qr.issue`).
  - Bảo vệ các endpoint trên `ClubsController` và `EventsController`.
- **Nhiệm vụ 4 — QR Check-in (HMAC-SHA256)**:
  - `QrTokenService`: tạo và xác thực payload `base64url(json{eventId,issuedAt}).base64url(HMAC-SHA256)` với thời hạn 15 phút (dùng `TimeProvider`).
  - `CheckInService`: kiểm tra chữ ký, thời hạn, khớp `eventId`, đã đăng ký sự kiện (`403`) và chống check-in trùng (`409`).
- **Nhiệm vụ 5 — CORS, HTTPS, Secret & Rate Limiting**:
  - Đọc secret JWT từ `user-secrets` / biến môi trường `JwtSettings__Secret` (tối thiểu 32 byte).
  - Cấu hình CORS theo `Cors:AllowedOrigins`, HTTPS redirection + HSTS ngoài môi trường Development, rate limiting cho nhóm auth (10 req/phút) và check-in (20 req/phút).
- **Nhiệm vụ 6 — Unit Tests**: Hoàn thiện toàn bộ unit test cho `LoginCommandTests`, `RefreshTokenTests`, `QrTokenServiceTests`, `CheckInServiceTests`.

---

## 3. Hướng dẫn chạy và kiểm thử

### Chạy Unit Tests
```bash
dotnet build EduHub.sln
dotnet test EduHub.sln
```

### Chạy API với PostgreSQL
```bash
docker compose up -d postgres
dotnet user-secrets set "JwtSettings:Secret" "chuoi-ngau-nhien-it-nhat-32-ky-tu-abcdef" --project EduHub.API
dotnet run --project EduHub.API
```
> Không commit file `.env` hay secret thật lên Git. Sử dụng `.env.example` làm mẫu cấu hình biến môi trường.

Tài khoản mẫu được seed khi khởi động:
- `admin@eduhub.local` / `Admin@123` (Role: `Admin`)
- `member@eduhub.local` / `Member@123` (Role: `Member`)
- `organizer@eduhub.local` / `Organizer@123` (Role: `Member`, claim `permission = qr.issue`)

---

## 4. Danh sách Endpoint chính

| Method | Route | Phân quyền |
|---|---|---|
| POST | `/api/auth/register` | Công khai |
| POST | `/api/auth/login` | Công khai (Rate limited) |
| POST | `/api/auth/refresh` | Công khai (Refresh token rotation) |
| POST | `/api/auth/logout` | Thu hồi refresh token (`204`) |
| GET | `/api/auth/me` | Đã đăng nhập |
| GET | `/api/clubs`, `/api/events` | Đã đăng nhập (`401` nếu thiếu token) |
| POST / DELETE | `/api/clubs`, `DELETE /api/events/{id}` | Policy `AdminOnly` (`403` nếu là Member) |
| POST | `/api/events/{id}/register` | Đã đăng nhập |
| POST | `/api/events/{id}/generate-qr` | Policy `CanIssueQr` |
| POST | `/api/events/{id}/checkin` | Đã đăng nhập (Rate limited) |
