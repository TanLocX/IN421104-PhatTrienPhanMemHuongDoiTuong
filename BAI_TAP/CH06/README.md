# Ch06 — Testing, Docker và CI/CD: EduHub Production-Ready

![CI](https://github.com/TanLocX/IN421104-PhatTrienPhanMemHuongDoiTuong/actions/workflows/ci.yml/badge.svg)

Bài tập Chương 06: Hoàn thiện hệ thống **EduHub API** (kế thừa JWT, Argon2id, Identity và QR check-in từ Chương 05) ở mức Production-Ready với Unit Tests, Integration Tests, Docker Multi-Stage, Docker Compose healthchecks và GitHub Actions CI/CD.

---

## 1. Cấu trúc dự án

```text
EduHub.Domain/          Entities (Club, Event, Registration, CheckIn, RefreshToken) và Interfaces
EduHub.Application/     Handlers cho Club, Event, Registration, Auth và CheckIn
EduHub.Infrastructure/  EF Core (Npgsql hoặc InMemory), Identity, Repositories, JWT, Argon2id, QR
EduHub.API/             Controllers, /healthz endpoint, Swagger, Multi-stage Dockerfile (Alpine)
EduHub.Tests/           Unit Tests (xUnit + Moq + FluentAssertions) và Integration Tests (WebApplicationFactory)
docker-compose.yml      Orchestration cho api và postgres (đọc biến từ .env, có healthcheck)
.github/workflows/      Workflow CI/CD (build-test và push-image lên ghcr.io)
```

---

## 2. Các nhiệm vụ đã hoàn thành

- **Nhiệm vụ 1 — Unit Tests (xUnit + Moq + FluentAssertions)**:
  - `Clubs/CreateClubCommandTests.cs`
  - `Events/CreateEventCommandTests.cs`
  - `Events/CheckInTests.cs`
  - `Registrations/RegisterForEventTests.cs`
- **Nhiệm vụ 2 — Integration Tests (`WebApplicationFactory`)**:
  - `Integration/ClubsApiTests.cs`: kiểm thử `GET /api/clubs` (`200`/`401`), `POST /api/clubs` (`201`/`403`/`400`), `GET /api/clubs/{id}` (`404`), và `GET /healthz` (`200`).
- **Nhiệm vụ 3 — Dockerfile Multi-Stage**:
  - Tối ưu `EduHub.API/Dockerfile` với 2 stage (`mcr.microsoft.com/dotnet/sdk:10.0-alpine` để build/publish và `mcr.microsoft.com/dotnet/aspnet:10.0-alpine` để chạy runtime).
- **Nhiệm vụ 4 — Docker Compose**:
  - Cấu hình `docker-compose.yml` đọc `DB_PASSWORD` và `JwtSettings__Secret` từ `.env`, bổ sung `healthcheck` cho cả `api` (`/healthz`) và `postgres` (`pg_isready`), dùng `condition: service_healthy`.
- **Nhiệm vụ 5 — GitHub Actions CI/CD & Huy hiệu CI**:
  - Thiết lập workflow `.github/workflows/ci.yml`: job `build-test` (restore, build Release, test + XPlat Code Coverage artifact) và job `push-image` (build & push Docker image lên `ghcr.io` khi push vào `main`).

---

## 3. Hướng dẫn chạy và kiểm thử

### Chạy Test và đo Code Coverage
```bash
dotnet build EduHub.sln -c Release
dotnet test EduHub.sln --no-build -c Release --collect:"XPlat Code Coverage" --results-directory ./coverage
```

### Chạy bằng Docker Compose
```bash
cp .env.example .env
docker compose up -d --build
curl http://localhost:8080/healthz
# Swagger UI: http://localhost:8080/swagger
```

### Tài khoản mẫu (`DbSeeder`)
- `admin@eduhub.local` / `Admin@123` (`Admin`)
- `member@eduhub.local` / `Member@123` (`Member`)
- `organizer@eduhub.local` / `Organizer@123` (`Member` + claim `permission = qr.issue`)
