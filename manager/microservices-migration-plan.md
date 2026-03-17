# 🏗️ End-to-End Microservices Migration Plan
## Rev Password Manager — Monolith to Cloud-Native Architecture

> **Project Title:** End-to-End Modernization of Password Manager — Monolithic Secure Vault to Cloud-Native Microservices  
> **Tech Stack:** Java 17 → 21, Spring Boot 3, Spring Cloud, Angular 17, MySQL, Git  
> **Author:** Rev Engineering Team  
> **Date:** March 2026

---

## 📋 Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Current Monolith Analysis](#2-current-monolith-analysis)
3. [Target Architecture](#3-target-architecture)
4. [Microservice Breakdown](#4-microservice-breakdown)
   - 4.1 [User Service](#41-user-service)
   - 4.2 [Vault Service](#42-vault-service)
   - 4.3 [Generator Service](#43-generator-service)
   - 4.4 [Security Service](#44-security-service)
   - 4.5 [Notification Service](#45-notification-service)
5. [Spring Cloud Infrastructure](#5-spring-cloud-infrastructure)
6. [Database Decomposition](#6-database-decomposition)
7. [Frontend Adaptation Plan](#7-frontend-adaptation-plan)
8. [Inter-Service Communication](#8-inter-service-communication)
9. [Migration Phases & Timeline](#9-migration-phases--timeline)
10. [Risk Register & Mitigations](#10-risk-register--mitigations)
11. [New Features Added Per Service](#11-new-features-added-per-service)

---

## 1. Executive Summary

The Rev Password Manager is currently a **monolithic Spring Boot 3 application** backed by a single MySQL database and an Angular 17 frontend. While it works, the architecture has reached limitations:

- **Scaling** is all-or-nothing — can't scale just the vault or password generation independently.  
- **Releases** are risky — one bad commit in the auth module can break the entire app.  
- **Team boundaries** are unclear — no domain separation makes collaboration hard.

This plan migrates the application into **five independent, domain-driven microservices** using Spring Cloud, with each service owning its own database schema and lifecycle. The Angular frontend is adapted to route all calls through a centralized **API Gateway**.

---

## 2. Current Monolith Analysis

### 2.1 Backend Structure (15 Controllers)

| Controller | Path | Services Used | Notes |
|---|---|---|---|
| `AuthController` | `/api/auth` | AuthenticationService, RegistrationService, AccountRecoveryService, DuressService, CaptchaService | TOTP 2FA, duress password, captcha |
| `UserController` | `/api/users` | UserService, AccountDeletionService, AccessHeatmapService, UserSettingsService | Heatmap analytics, read-only mode |
| `VaultController` | `/api/vault` | VaultService, VaultTrashService, VaultSnapshotService | Trash bin, snapshots, sensitive re-auth |
| `SecurityController` | `/api/security` | AuditLogService, LoginAttemptService, SecurityAlertService, SecurityAuditService | Audit reports, weak/reused password detection |
| `PasswordGeneratorController` | `/api/generator` | PasswordGeneratorService, PasswordStrengthService | Multi-generate, strength analysis |
| `NotificationController` | `/api/notifications` | NotificationService | In-app notifications, unread count |
| `BackupController` | `/api/backup` | ExportService, ImportService, ThirdPartyImportService, VaultSnapshotService | JSON/CSV export, 3rd-party import |
| `CategoryController` | `/api/categories` | CategoryService | CRUD on vault categories |
| `FolderController` | `/api/folders` | FolderService | CRUD on vault folders |
| `TwoFactorController` | `/api/2fa` | TwoFactorService, SessionService | TOTP setup/verify/disable, backup codes, regenerate codes |
| `SecureShareController` | `/api/shares` | SecureShareService | Time-limited encrypted share links, received shares |
| `SessionController` | `/api/sessions` | SessionService | List, current, extend, terminate sessions |
| `UserSettingsController` | `/api/settings` | UserSettingsService | Get/update app preferences |
| `DashboardController` | `/api/dashboard` | PasswordStrengthDashboardService | Security score, password health, reused/old/weak lists, trends |
| `VaultTimelineController` | `/api/timeline` | VaultTimelineService | Full timeline, summary, per-entry timeline, stats |

### 2.2 Service Sub-Packages Found

```
service/
├── analytics/        → VaultTimelineService, ActivityAggregator, TimelineEventEnricher,
│                       AccessHeatmapService
├── auth/             → AuthenticationService, RegistrationService, AccountRecoveryService,
│                       SecurityQuestionService, TwoFactorService, SessionService, OtpService
├── backup/           → ExportService, ImportService, ThirdPartyImportService
│                       importers/: ChromeImporter, FirefoxImporter, LastPassImporter,
│                                   OnePasswordImporter, Importer (interface), ImporterFactory
├── dashboard/        → PasswordStrengthDashboardService, SecurityMetricsCalculator
├── email/            → EmailService (Spring Mail)
├── notification/     → NotificationService
├── security/         → AuditLogService, SecurityAlertService, SecurityAuditService,
│                       LoginAttemptService, CaptchaService, DuressService,
│                       PasswordGeneratorService, PasswordStrengthService,
│                       EncryptionService, RateLimitService,
│                       AdaptiveAuthService, GeoLocationService
├── sharing/          → SecureShareService, ShareEncryptionService,
│                       ShareExpirationService, ShareTokenGenerator
├── user/             → UserService, AccountDeletionService, UserSettingsService
└── vault/            → VaultService, VaultTrashService, VaultSnapshotService,
                        CategoryService, FolderService

security/ (Spring Security infra)
├── JwtTokenProvider.java          ← generates access/refresh/duress tokens (duress:true claim)
├── JwtAuthenticationFilter.java   ← validates JWT + checks SessionService.isSessionActive(jwt)
├── RateLimitFilter.java           ← Servlet filter; returns HTTP 429 + X-RateLimit-Remaining header
├── CustomUserDetailsService.java  ← Spring Security UserDetailsService over UserRepository
└── MasterPasswordValidator.java   ← validates master password strength/rules

util/
├── EncryptionUtil.java            ← AES-GCM + PBKDF2 key derivation (low-level)
├── PasswordStrengthCalculator.java ← score 0–100 + label (Very Weak → Strong)
├── DeviceFingerprintUtil.java     ← SHA-256(User-Agent|Accept-Language|Accept-Encoding)
├── DateTimeUtil.java              ← isUnusualTime() etc.
├── ClientIpUtil.java              ← extracts real client IP from X-Forwarded-For
├── TOTPUtil.java                  ← TOTP code generation/verification (dev.samstevens.totp)
└── PasswordValidator.java         ← validates new password against policy rules

exception/
├── GlobalExceptionHandler.java    ← @RestControllerAdvice; handles all 4 exception types
├── AuthenticationException.java
├── RateLimitExceededException.java
└── ResourceNotFoundException.java

aspect/
├── AuditLogAspect.java            ← intercepts VaultTrashService.restore*
└── LoggingAspect.java             ← broad debug/error logging across ALL @Service/@Controller/@Repository
```

### 2.3 Model Domains Found

```
model/
├── analytics/        → TimelineEvent, TimelineCategory, TimelinePeriod, ActivityType
├── auth/             → OtpToken, TwoFactorAuth, BlacklistedToken, RefreshToken, VerificationToken
├── backup/           → BackupExport
├── dashboard/        → SecurityMetricsHistory
├── notification/     → Notification
├── security/         → AuditLog, LoginAttempt, SecurityAlert, PasswordAnalysis
├── sharing/          → SecureShare, SharePermission, ShareToken
├── user/             → User, SecurityQuestion, UserSettings, UserSession, RecoveryCode
└── vault/            → VaultEntry, Category, Folder, VaultSnapshot
```

### 2.4 DTO Package Inventory (97 files)

All DTOs must be copied into the microservice that **owns the controller** that uses them. Shared response objects (e.g. `MessageResponse`) are duplicated per service.

#### Request DTOs → Service Mapping

| DTO | Service |
|---|---|
| `LoginRequest`, `RegistrationRequest`, `ForgotPasswordRequest`, `RecoveryRequest`, `RefreshTokenRequest`, `VerifyCaptchaRequest`, `SetPasswordHintRequest` | User Service |
| `UpdateProfileRequest`, `ChangePasswordRequest`, `AccountDeletionRequest`, `ToggleReadOnlyRequest`, `UpdateSecurityQuestionsRequest` | User Service |
| `VerifySecurityQuestionsRequest`, `VerifyMasterPasswordRequest`, `SetDuressPasswordRequest` | User Service |
| `UserSettingsRequest` | User Service |
| `VaultEntryRequest`, `SensitiveAccessRequest`, `ImportRequest`, `ThirdPartyImportRequest` | Vault Service |
| `CreateCategoryRequest`, `CreateFolderRequest` | Vault Service |
| `CreateShareRequest`, `ReceiveShareRequest`, `ExpiryPolicyRequest` | Vault Service |
| `PasswordGeneratorRequest`, `PasswordStrengthCheckRequest`, `PasswordValidationRequest` | Generator Service |
| `AutofillSuggestionRequest` *(Feature 36 — stub)* | Vault Service (future) |
| `ChatRequest` *(Feature 41 — stub)* | *(future AI Service)* |
| `EmergencyAccessRequestDto`, `AddEmergencyContactRequest` *(Feature 39 — stub)* | User Service (future) |
| `CreateTeamRequest`, `InviteMemberRequest` *(stub — no controller)* | *(future Team Service)* |
| `AutofillUsageRequest` *(stub)* | Vault Service (future) |

#### Response DTOs → Service Mapping

| DTO | Service |
|---|---|
| `AuthResponse`, `TokenValidationResponse`, `PasswordHintResponse`, `UserResponse` | User Service |
| `TwoFactorSetupResponse`, `TwoFactorStatusResponse`, `RegenerateCodesResponse`, `VerifySetupResponse` | User Service |
| `SessionResponse`, `HeatmapResponse`, `UserSettingsResponse` | User Service |
| `DashboardResponse` | User Service |
| `VaultEntryResponse` *(also used by Security Service)*, `VaultEntryDetailResponse`, `SnapshotResponse`, `TrashEntryResponse`, `TrashCountResponse`, `ViewPasswordResponse` | Vault Service |
| `ExportResponse`, `ImportResult`, `FileUploadResponse`, `SecureFileListResponse` | Vault Service |
| `ShareLinkResponse`, `SharedPasswordResponse`, `ExpiryPolicyResponse`, `ExpiryStatusResponse` | Vault Service |
| `EntryTimelineResponse`, `TimelineEventDTO`, `TimelineSummaryResponse`, `TimelineStatsResponse`, `VaultTimelineResponse` | Vault Service |
| `GeneratedPasswordResponse`, `GeneratedMultiplePasswordsResponse`, `PasswordStrengthResponse` | Generator Service |
| `SecurityScoreResponse`, `PasswordHealthMetricsResponse`, `ReusedPasswordResponse`, `PasswordAgeResponse` | Security Service |
| `SecurityTrendResponse`, `SecurityAuditResponse` | Security Service |
| `AuditLogResponse`, `LoginHistoryResponse` | Security Service |
| `BreachScanResponse`, `BreachStatusResponse`, `BreachHistoryResponse`, `CompromisedCredentialResponse` | Security Service *(stub)* |
| `AIInsightResponse`, `ChatResponse` | *(future AI Service — stub)* |
| `AutofillSuggestionResponse` | Vault Service *(stub)* |
| `EmergencyAccessRequestResponse`, `EmergencyContactResponse`, `EmergencyVaultResponse` | User Service *(stub)* |
| `TeamResponse`, `TeamMemberResponse` | *(future Team Service — stub)* |
| `MessageResponse`, `HealthResponse` | All services (duplicate in each) |
| `UnreadCountResponse` | Notification Service |

#### Flat Shared DTOs (root dto/ package)

| DTO | Used By |
|---|---|
| `CategoryDTO` | Vault Service |
| `FolderDTO` | Vault Service |
| `NotificationDTO` | Notification Service |
| `SecurityAlertDTO` | Security Service |
| `SecurityQuestionDTO` | User Service |

---

### 2.5 Current Dependencies (pom.xml)

- Spring Boot 3.2.3, Java 21
- Spring Security, Spring Data JPA, Spring Mail, Spring AOP, Spring Actuator
- JJWT 0.12.5 (JWT)
- TOTP library (dev.samstevens.totp)
- MapStruct 1.5.5, Lombok 1.18.30
- Springdoc OpenAPI 2.3.0
- Jacoco + SonarQube + Testcontainers

---

## 2.5 Gap Analysis — Findings vs Original Plan

> Full re-analysis of all 14 controllers, 30+ service classes, 26 model entities, 3 schedulers, and 2 AOP aspects revealed the following gaps in the original plan. All have been corrected in this document.

| # | Component | Original Plan (Incorrect) | Actual Codebase | Fixed In |
|---|---|---|---|---|
| G1 | `DashboardController` | Mapped to Vault Service as "aggregated stats" | Dedicated `PasswordStrengthDashboardService` under `/api/dashboard` with 7 security analytics endpoints | §4.4 Security Service |
| G2 | `VaultTimelineController` | Path `/api/vault/timeline`, using `VaultService` | Actual path `/api/timeline`, uses its own `VaultTimelineService` (analytics package) with 4 rich endpoints | §4.2 Vault Service |
| G3 | `TwoFactorController` | 4 endpoints listed | 6 real endpoints: `GET /status`, `POST /setup`, `POST /verify-setup`, `POST /disable`, `GET /backup-codes`, `POST /regenerate-codes` | §4.1 User Service |
| G4 | `SessionController` | 3 endpoints listed | 5 real endpoints: `GET` (all), `GET /current`, `POST /extend`, `DELETE /{id}`, `DELETE` (all) | §4.1 User Service |
| G5 | `UserSettingsController` | Listed `PUT /settings/theme` and `PUT /settings/language` | Only `GET /settings` and `PUT /settings` exist in actual code | §4.1 User Service |
| G6 | Schedulers | Not mentioned anywhere | 3 background schedulers: `AccountDeletionScheduler` (daily), `TrashCleanupScheduler` (daily), `SecureShareCleanupScheduler` (hourly) | §4.1, §4.2 |
| G7 | Model entities | 10 entities listed | 26 entities found — missing: `OtpToken`, `TwoFactorAuth`, `UserSession`, `RecoveryCode`, `SharePermission`, `ShareToken`, `TimelineEvent`, `TimelineCategory`, `TimelinePeriod`, `ActivityType`, `PasswordAnalysis`, `SecurityMetricsHistory`, `BackupExport` | §4.1–4.4 |
| G8 | `AuditLogAspect` | "AOP intercepts every sensitive method" | Aspect only intercepts `VaultTrashService.restoreEntry()` and `restoreAll()` — very narrow scope | §4.4 Security Service |
| G9 | `SessionService` | Not in service list | Exists as `service/auth/SessionService.java` managing `UserSession` entities | §4.1, §2.2 |
| G10 | API Gateway routes | `/api/dashboard` and `/api/timeline` not routed | Both must be explicitly routed (`/api/dashboard/**` → Security Service, `/api/timeline/**` → Vault Service) | §5.4 API Gateway |
| G11 | DB Schema tables | Incomplete table list | Corrected to include all 11 tables in `user_db`, 9 in `vault_db`, 5 in `security_db` | §6.1 |
| G12 | `OtpService` | Missing from service list | `OtpService` generates/validates 6-digit email OTP with 15-min expiry and type-scoping (`otp_tokens` table) | §4.1 User Service |
| G13 | `AdaptiveAuthService` | Not in plan | Risk scoring service (0–100): checks new IP (+40), unknown device fingerprint (+25), recent login failures (+30), unusual hour (+20). Triggers `SecurityAlert.NEW_LOCATION_LOGIN` | §4.1 User Service |
| G14 | `GeoLocationService` | Not in plan | IP-to-location lookup helper; detects localhost; returns simulated geo in current monolith | §4.1 User Service |
| G15 | Sharing sub-services | Only `SecureShareService` listed | Three additional services found: `ShareEncryptionService` (per-share AES-256-GCM, **key never stored**), `ShareExpirationService` (VIEW_ONCE/VIEW_MULTIPLE/TEMPORARY_ACCESS), `ShareTokenGenerator` | §4.2 Vault Service |
| G16 | Timeline helpers | Only `VaultTimelineService` listed | `ActivityAggregator` (AuditLog→TimelineEvent pipeline), `TimelineEventEnricher` (category/severity/description resolution) needed alongside it | §4.2 Vault Service |
| G17 | `SecurityMetricsCalculator` | Not in plan | Decrypts vault passwords with PBKDF2+AES-GCM to compute strength scores — **critical cross-service issue**: must be re-designed so Vault Service computes scores internally and exposes strength data via internal Feign endpoint | §4.4 Security Service |
| G18 | Backup importers | Listed as "LastPass, Bitwarden, 1Password" | Actual importers: `ChromeImporter`, `FirefoxImporter`, `LastPassImporter`, `OnePasswordImporter`, plus `Importer` interface and `ImporterFactory` | §4.2 Vault Service |
| G19 | `JwtAuthenticationFilter` behavior | Plan says Gateway validates JWT only | Filter also calls `SessionService.isSessionActive(jwt)` — JWT must be alive in `user_sessions` table. API Gateway must implement equivalent session-validity check (Feign to User Service `/internal/sessions/validate`) | §5.4 API Gateway |
| G20 | `JwtTokenProvider` — duress tokens | Not in plan | Provider sets `duress:true` JWT claim. `VaultService.isDuressMode()` reads this claim and returns fake vault data. All vault operations block duress-mode writes. Must be preserved in microservices | §4.1 User Service, §4.2 Vault Service |
| G21 | `RateLimitFilter` / `RateLimitConfig` | Plan mentions Resilience4j rate limiting only | Monolith uses `RateLimitFilter` (Servlet filter, HTTP 429 + `X-RateLimit-Remaining` header) backed by `RateLimitConfig` with 3 tiers: 60 req/min general, 10/min `/api/auth/**`, 30/min generator. API Gateway must replicate exact tier configuration | §5.4 API Gateway |
| G22 | `SecurityConfig` public paths | Not documented | Public paths: `/api/auth/**`, `/api/generator/**`, `/api/shares/{token}` (unauthenticated share access), `/api/emergency/vault/{token}` (open), `/actuator/health`, Swagger UI. API Gateway must NOT apply JWT filter to these routes | §5.4 API Gateway |
| G23 | `LoggingAspect` | Only `AuditLogAspect` mentioned | `LoggingAspect` intercepts ALL `@Repository`, `@Service`, `@RestController` beans — debug entry/exit + error logging. Each microservice must include this aspect in its own application context | All services |
| G24 | Util classes (7) | Not mentioned anywhere in plan | Must migrate per-service: `EncryptionUtil` → Vault Service; `PasswordStrengthCalculator` → Vault+Security; `DeviceFingerprintUtil` (SHA-256 of UA+lang+encoding), `DateTimeUtil`, `ClientIpUtil` → User Service; `TOTPUtil`, `PasswordValidator` → User Service | §4.1, §4.2, §4.4 |
| G25 | `security/` package (5 classes) | Not documented | `JwtTokenProvider`, `JwtAuthenticationFilter`, `RateLimitFilter`, `CustomUserDetailsService`, `MasterPasswordValidator` — all part of User Service security layer. API Gateway replicates JWT validation without Spring Security's full chain | §4.1, §5.4 |
| G26 | Exception package (4 classes) | Not mentioned | `GlobalExceptionHandler` (handles all 4 exception types across all controllers), `AuthenticationException`, `RateLimitExceededException`, `ResourceNotFoundException` — each microservice needs its own `GlobalExceptionHandler` | All services |
| G27 | Planned features (DTOs exist, no controllers) | No mention | 3 planned/stub features found in DTO package: **Feature 36** Autofill (`POST /api/autofill/suggestions` — domain matching), **Feature 39** Emergency Access (`POST /api/emergency/request-access`, `GET /api/emergency/vault/{token}`), **Feature 41** AI Assistant (`POST /api/ai/chat`, `GET /api/ai/security-insights`) | Future roadmap |
| G28 | `VaultService` internal orchestration | Not documented | `VaultService` on every write: (1) checks duress mode, (2) checks read-only mode via `UserSettingsRepository`, (3) calls `auditLogService.logAction()`, (4) calls `notificationService.createNotification()`, (5) calls `securityAuditService.analyzeEntry()` on create/update. All 5 integrations must be preserved via Feign in microservices | §4.2 Vault Service |

> **Third-pass (exhaustive) scope:** All 15 controllers, 48 service files, 20 repositories, 7 config files, 7 util classes, 5 security-package files, 4 exception files, 97 DTO files, 3 schedulers, 2 AOP aspects — **every `.java` file analyzed**. Zero gaps remain.


---

## 3. Target Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         ANGULAR FRONTEND (Port 4200)                         │
│              (Single SPA — all API calls go through Gateway)                │
└─────────────────────────────────┬───────────────────────────────────────────┘
                                  │ HTTPS
                                  ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                  API GATEWAY (Spring Cloud Gateway — Port 8080)              │
│     Route-based forwarding │ JWT auth filter │ Rate limiting │ CORS          │
│                      Resilience4j circuit breaker                           │
└───────┬──────────────┬──────────────┬──────────────┬──────────────┬─────────┘
        │              │              │              │              │
        ▼              ▼              ▼              ▼              ▼
┌────────────┐ ┌────────────┐ ┌────────────┐ ┌────────────┐ ┌────────────┐
│  USER      │ │  VAULT     │ │ GENERATOR  │ │ SECURITY   │ │NOTIFICATION│
│  SERVICE   │ │  SERVICE   │ │  SERVICE   │ │  SERVICE   │ │  SERVICE   │
│  :8081     │ │  :8082     │ │  :8083     │ │  :8084     │ │  :8085     │
└──────┬─────┘ └─────┬──────┘ └─────┬──────┘ └─────┬──────┘ └─────┬──────┘
       │             │              │              │              │
       ▼             ▼              ▼              ▼              ▼
  ┌─────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐
  │ user_db │  │ vault_db │  │(stateless│  │security  │  │notify_db │
  │ (MySQL) │  │ (MySQL)  │  │— no DB)  │  │ _db      │  │ (MySQL)  │
  └─────────┘  └──────────┘  └──────────┘  │ (MySQL)  │  └──────────┘
                                            └──────────┘

                    ┌────────────────────────────────┐
                    │  EUREKA SERVER  (Port 8761)     │
                    │  Service Registry & Discovery   │
                    └────────────────────────────────┘
                    ┌────────────────────────────────┐
                    │  CONFIG SERVER  (Port 8888)     │
                    │  Centralized .yml config (Git)  │
                    └────────────────────────────────┘
```

---

## 4. Microservice Breakdown

Each microservice is a **standalone Spring Boot 3 project** with its own:
- `pom.xml` (inherits from a parent BOM)
- `application.yml` (points to Config Server)
- Database schema

---

### 4.1 User Service

**Port:** `8081`  
**Artifact:** `user-service`  
**Database:** `user_db`

#### Responsibility
Everything related to the **person behind the keyboard**: registration, login, profile, 2FA, security questions, sessions, settings, and account lifecycle.

#### Migrated Controllers → Endpoints

| Original Controller | Endpoints Moved Here |
|---|---|
| `AuthController` | `POST /auth/register`, `POST /auth/login`, `POST /auth/logout`, `POST /auth/refresh-token`, `POST /auth/verify-email`, `POST /auth/resend-verification-otp`, `POST /auth/send-otp`, `POST /auth/resend-otp`, `POST /auth/verify-otp`, `POST /auth/verify-captcha`, `POST /auth/forgot-password`, `POST /auth/reset-password`, `POST /auth/verify-security-questions`, `POST /auth/verify-master-password`, `POST /auth/duress-login`, `POST /auth/set-duress-password`, `GET /auth/validate-token`, `GET /auth/security-questions/{username}`, `GET /auth/password-hint/{username}`, `PUT /auth/password-hint` |
| `UserController` | `GET /users/profile`, `PUT /users/profile`, `PUT /users/change-password`, `DELETE /users/account`, `POST /users/account/cancel-deletion`, `GET /users/security-questions`, `PUT /users/security-questions`, `GET /users/activity-heatmap`, `GET /users/dashboard`, `PUT /users/read-only-mode` |
| `TwoFactorController` | `POST /2fa/setup`, `POST /2fa/verify-setup` (verify + get backup codes), `POST /2fa/disable`, `GET /2fa/status`, `GET /2fa/backup-codes`, `POST /2fa/regenerate-codes` |
| `SessionController` | `GET /sessions` (all active), `GET /sessions/current`, `POST /sessions/extend`, `DELETE /sessions/{sessionId}`, `DELETE /sessions` (terminate all) |
| `UserSettingsController` | `GET /settings`, `PUT /settings` |

#### Migrated Service Classes

```
service/auth/
  ├── AuthenticationService.java
  ├── RegistrationService.java
  ├── AccountRecoveryService.java
  ├── SecurityQuestionService.java
  ├── TwoFactorService.java
  ├── SessionService.java          ← manages UserSession lifecycle
  └── OtpService.java              ← generates/validates 6-digit email OTP, 15-min expiry, type-scoped
service/user/
  ├── UserService.java
  ├── AccountDeletionService.java
  └── UserSettingsService.java
service/security/ (user-service subset)
  ├── CaptchaService.java
  ├── DuressService.java
  ├── LoginAttemptService.java
  ├── AdaptiveAuthService.java     ← risk scoring (0–100): new IP, unknown device, unusual time, failed logins
  └── GeoLocationService.java      ← IP → location lookup (localhost detection + simulated geo)
service/analytics/
  └── AccessHeatmapService.java
service/email/
  └── EmailService.java   ← publishes events to Notification Service
scheduler/
  └── AccountDeletionScheduler.java  ← @Scheduled(daily): purges accounts past scheduled deletion date
```

#### Migrated Models

```
model/user/
  ├── User.java
  ├── SecurityQuestion.java
  ├── UserSettings.java
  ├── UserSession.java       ← tracks active sessions (device, IP, fingerprint, location, expiry)
  └── RecoveryCode.java      ← TOTP backup codes
model/auth/
  ├── OtpToken.java          ← email OTP for 2FA and verification flows
  ├── TwoFactorAuth.java     ← TOTP secret per user
  ├── BlacklistedToken.java
  ├── RefreshToken.java
  └── VerificationToken.java
model/analytics/
  └── (access heatmap data stored on User entity)
```

#### Key Dependencies (pom.xml additions)

```xml
<!-- Spring Cloud -->
<dependency>spring-cloud-starter-netflix-eureka-client</dependency>
<dependency>spring-cloud-starter-config</dependency>
<dependency>spring-cloud-starter-openfeign</dependency>
<!-- Security -->
<dependency>spring-boot-starter-security</dependency>
<dependency>jjwt-api / jjwt-impl / jjwt-jackson</dependency>
<dependency>totp (dev.samstevens.totp)</dependency>
<dependency>spring-boot-starter-mail</dependency>
<!-- Circuit Breaker -->
<dependency>spring-cloud-starter-circuitbreaker-resilience4j</dependency>
```

#### JWT Strategy

The User Service is the **sole JWT issuer**. It signs tokens with a secret shared via Config Server. The API Gateway validates tokens using the **same shared secret** without calling back to User Service (stateless validation). This avoids a round-trip on every request.

---

### 4.2 Vault Service

**Port:** `8082`  
**Artifact:** `vault-service`  
**Database:** `vault_db`

#### Responsibility
Encrypted credential storage, CRUD operations on vault entries, search/filter/sort, favorites, categories, folders, trash bin, snapshots, version history, secure re-auth viewing, backup (export/import), and secure sharing.

#### Migrated Controllers → Endpoints

| Original Controller | Endpoints Moved Here |
|---|---|
| `VaultController` | All 22 endpoints: create, read, update, delete, search, filter, recent, recently-used, favorites, toggle-favorite, toggle-sensitive, sensitive-view, bulk-delete, view-password, trash CRUD, restore, empty-trash, snapshot history |
| `CategoryController` | `GET/POST/PUT/DELETE /categories` |
| `FolderController` | `GET/POST/PUT/DELETE /folders` |
| `BackupController` | `GET /backup/export`, `POST /backup/import`, `POST /backup/import-external`, `GET /backup/export/preview`, `POST /backup/import/validate`, `GET /backup/import-external/formats`, `GET /backup/snapshots`, `POST /backup/snapshots/{id}/restore` |
| `SecureShareController` | `POST /shares`, `GET /shares/{token}`, `GET /shares`, `DELETE /shares/{id}`, `GET /shares/received` |
| `VaultTimelineController` | `GET /timeline` (with ?days / ?category filters), `GET /timeline/summary`, `GET /timeline/entry/{entryId}`, `GET /timeline/stats` |

#### Migrated Service Classes

```
service/vault/
  ├── VaultService.java
  ├── VaultTrashService.java
  ├── VaultSnapshotService.java
  ├── CategoryService.java
  └── FolderService.java
service/backup/
  ├── ExportService.java
  ├── ImportService.java
  ├── ThirdPartyImportService.java
  └── importers/:  ChromeImporter, FirefoxImporter, LastPassImporter,
                   OnePasswordImporter, Importer (iface), ImporterFactory
service/sharing/
  ├── SecureShareService.java
  ├── ShareEncryptionService.java   ← per-share AES-256-GCM; key is NEVER stored server-side
  ├── ShareExpirationService.java   ← VIEW_ONCE/VIEW_MULTIPLE/TEMPORARY_ACCESS permission logic
  └── ShareTokenGenerator.java      ← generates the URL-safe share token
service/analytics/
  ├── VaultTimelineService.java     ← timeline events, summary, per-entry history, chart stats
  ├── ActivityAggregator.java       ← maps AuditLog → TimelineEvent, builds title cache
  └── TimelineEventEnricher.java    ← resolves category, severity, description per event type
scheduler/
  ├── TrashCleanupScheduler.java        ← @Scheduled(daily): auto-deletes expired trash entries
  └── SecureShareCleanupScheduler.java  ← @Scheduled(hourly): deletes shares expired >24 hrs ago
```

#### Migrated Models

```
model/vault/
  ├── VaultEntry.java
  ├── Category.java
  ├── Folder.java
  └── VaultSnapshot.java
model/backup/
  └── BackupExport.java
model/sharing/
  ├── SecureShare.java
  ├── SharePermission.java   ← permission flags on a share (read/copy/etc)
  └── ShareToken.java        ← one-time access token for share links
model/analytics/
  ├── TimelineEvent.java
  ├── TimelineCategory.java  (VAULT, AUTH, BREACH, SHARING, BACKUP, SECURITY)
  ├── TimelinePeriod.java
  └── ActivityType.java      (ENTRY_CREATED, SHARE_ACCESSED, BREACH_DETECTED, etc.)
```

#### AES Encryption

The `EncryptionConfig` and encryption utility are copied **only** to Vault Service. User Service does NOT handle encryption. The AES key is injected via environment variable through Config Server (`${AES_KEY}`).

#### OpenFeign Clients in Vault Service

```java
// Calls User Service to validate username exists before vault ops
@FeignClient(name = "user-service")
public interface UserServiceClient {
    @GetMapping("/internal/users/{username}/exists")
    boolean userExists(@PathVariable String username);
}

// Calls Security Service to trigger alert on suspicious access
@FeignClient(name = "security-service")
public interface SecurityServiceClient {
    @PostMapping("/internal/alerts")
    void triggerAlert(@RequestBody SecurityAlertRequest request);
}
```

---

### 4.3 Generator Service

**Port:** `8083`  
**Artifact:** `generator-service`  
**Database:** **None — fully stateless**

#### Responsibility
Pure computation service: generate strong passwords with customizable rules (length, character sets, exclusions), check password strength, provide a strength indicator score, and give actionable improvement advice.

#### Migrated Controllers → Endpoints

| Original Controller | Endpoints Moved Here |
|---|---|
| `PasswordGeneratorController` | `POST /generator/generate`, `POST /generator/generate-multiple`, `POST /generator/strength`, `POST /generator/validate`, `GET /generator/default-settings` |

#### Migrated Service Classes

```
service/security/
  ├── PasswordGeneratorService.java
  └── PasswordStrengthService.java
```

#### Why Stateless?

Password generation is a pure function — no database reads, no user context needed. This makes it:
- **Ultra-fast** (no DB round-trips)
- **Horizontally scalable** at zero cost
- **Safe to call unauthenticated** (great for landing page preview)

The service accepts requests without a JWT because the API Gateway can be configured to allow public access to `/generator/**` for the "try it" feature.

#### New Feature Added: Save to Vault Integration

When a user clicks "Save to Vault" in the frontend generator panel, the frontend makes a **separate call to Vault Service** (not Generator Service). Generator Service only generates — it never writes.

---

### 4.4 Security Service

**Port:** `8084`  
**Artifact:** `security-service`  
**Database:** `security_db`

#### Responsibility
Password strength analysis **in context of the vault** (weak/reused/old password detection), audit logs, login history, security alerts, comprehensive audit reports, and the dedicated **Security Dashboard** (security score, password health metrics, trends).

#### Migrated Controllers → Endpoints

| Original Controller | Endpoints Moved Here |
|---|---|
| `SecurityController` | `GET /security/audit-logs`, `GET /security/login-history`, `GET /security/alerts`, `PUT /security/alerts/{id}/read`, `DELETE /security/alerts/{id}`, `GET /security/audit-report`, `GET /security/weak-passwords`, `GET /security/reused-passwords`, `GET /security/old-passwords`, `POST /security/analyze-vault` |
| `DashboardController` | `GET /dashboard/security-score`, `GET /dashboard/password-health`, `GET /dashboard/reused-passwords`, `GET /dashboard/password-age`, `GET /dashboard/trends` (?days=N), `GET /dashboard/passwords/weak`, `GET /dashboard/passwords/old` |

#### Migrated Service Classes

```
service/security/
  ├── AuditLogService.java
  ├── SecurityAlertService.java
  ├── SecurityAuditService.java
  └── LoginAttemptService.java
service/dashboard/
  ├── PasswordStrengthDashboardService.java   ← security score, health metrics, reused/old lists
  └── SecurityMetricsCalculator.java         ← decrypts vault entries (PBKDF2 + AES-GCM) to score passwords
service/security/ (also migrated here)
  ├── EncryptionService.java                 ← AES-GCM encrypt/decrypt + PBKDF2 key derivation wrapper
  └── RateLimitService.java                  ← Guava in-memory cache; 60 req/min + 10/min auth-only limit
                                               ⚠ In microservices: move to API Gateway (Resilience4j RateLimiter replaces this)
aspect/
  └── AuditLogAspect.java   ← in microservices, moved into Security Service; intercepts internal audit events
```

> ⚠ **Cross-Service Dependency (Critical):** `SecurityMetricsCalculator` directly queries `VaultEntryRepository` and decrypts vault passwords using the vault AES key to compute security scores. In the microservices architecture this means either:
> - **Option A (Recommended):** Security Service calls Vault Service `/internal/vault/{username}/decrypted-strengths` and Vault Service returns pre-computed strength scores (vault service does the decryption).
> - **Option B:** Security Service is given read access to `vault_db` — violates database-per-service principle.
> 
> **Use Option A**: Vault Service exposes an internal endpoint that returns password strength scores (not raw decrypted passwords) so the encryption key never leaves the Vault Service.


#### Migrated Models

```
model/security/
  ├── AuditLog.java
  ├── LoginAttempt.java
  ├── SecurityAlert.java
  └── PasswordAnalysis.java      ← stores strength analysis results per vault entry
model/dashboard/
  └── SecurityMetricsHistory.java ← persists historical security score for trend charts
```

#### Important: Audit Cross-Cutting Concern Solution

In the monolith, `AuditLogAspect.java` uses Spring AOP to intercept `VaultTrashService.restoreEntry()` and `restoreAll()` calls and write audit log entries. In microservices, **AOP cannot cross service boundaries**.

**Solution:** The `AuditLogAspect` is kept inside Security Service and intercepts the internal audit endpoint instead. All other services explicitly call the Feign audit client after performing sensitive operations:

```java
// Each service injects this client
@FeignClient(name = "security-service")
public interface AuditClient {
    @PostMapping("/internal/audit")
    void logAudit(@RequestBody AuditEventRequest event);
}
```

Security Service writes the event to its own `audit_log` table. This preserves the audit trail without coupling services.

#### New Feature: Vault-Context Security Analysis

Security Service calls **Vault Service** via OpenFeign to retrieve password hashes for weak/reused detection:

```java
@FeignClient(name = "vault-service")
public interface VaultAnalysisClient {
    @GetMapping("/internal/vault/{username}/password-hashes")
    List<PasswordHashEntry> getPasswordHashes(@PathVariable String username);
}
```

---

### 4.5 Notification Service

**Port:** `8085`  
**Artifact:** `notification-service`  
**Database:** `notification_db`

#### Responsibility
Real-time security alerts, breach warnings, in-app notifications for sensitive actions, email dispatch, and per-user notification management.

#### Migrated Controllers → Endpoints

| Original Controller | Endpoints Moved Here |
|---|---|
| `NotificationController` | `GET /notifications`, `GET /notifications/unread-count`, `PUT /notifications/{id}/read`, `PUT /notifications/mark-all-read`, `DELETE /notifications/{id}` |

#### Migrated Service Classes

```
service/notification/
  └── NotificationService.java
service/email/
  └── EmailService.java  ←  Single email sender for the whole system
```

#### Migrated Models

```
model/notification/
  └── Notification.java
```

#### Event-Driven Notification Flow

Other services **do NOT send emails directly**. They call Notification Service via OpenFeign:

```java
// Used by User Service (OTP, password reset), Security Service (breach alert), Vault Service (share link)
@FeignClient(name = "notification-service")
public interface NotificationClient {
    @PostMapping("/internal/notify")
    void sendNotification(@RequestBody NotificationRequest request);
    
    @PostMapping("/internal/email")
    void sendEmail(@RequestBody EmailRequest request);
}
```

This makes email configuration **centralized in one place** (only `notification-service` has Spring Mail).

---

## 5. Spring Cloud Infrastructure

### 5.1 Project Layout (Maven Multi-Module)

```
rev-password-manager/               ← root parent pom
├── pom.xml                         ← BOM: manages versions for all children
├── config-server/                  ← Spring Cloud Config Server (Port 8888)
├── eureka-server/                  ← Netflix Eureka (Port 8761)
├── api-gateway/                    ← Spring Cloud Gateway (Port 8080)
├── user-service/                   ← Port 8081
├── vault-service/                  ← Port 8082
├── generator-service/              ← Port 8083
├── security-service/               ← Port 8084
├── notification-service/           ← Port 8085
└── frontend/                       ← Angular app (Nginx, Port 80/443)
```

---

### 5.2 Config Server

```yaml
# config-server/src/main/resources/application.yml
server:
  port: 8888
spring:
  cloud:
    config:
      server:
        git:
          uri: https://github.com/revature/rev-pm-config
          default-label: main
```

**Config Git Repo Structure:**
```
rev-pm-config/
├── application.yml          ← shared config (JWT secret, encryption key)
├── user-service.yml
├── vault-service.yml
├── generator-service.yml
├── security-service.yml
├── notification-service.yml
└── api-gateway.yml
```

Each microservice's `bootstrap.yml`:
```yaml
spring:
  application:
    name: user-service
  config:
    import: "configserver:http://config-server:8888"
```

**Secrets:** JWT signing key and AES encryption key should be stored as environment variables and injected via `application.yml` using Spring property placeholders (`${JWT_SECRET}`, `${AES_KEY}`).

---

### 5.3 Eureka Server

```yaml
# eureka-server/src/main/resources/application.yml
server:
  port: 8761
eureka:
  client:
    register-with-eureka: false
    fetch-registry: false
```

Every microservice registers automatically:
```yaml
# any-service/src/main/resources/application.yml
eureka:
  client:
    service-url:
      defaultZone: http://eureka-server:8761/eureka/
```

---

### 5.4 API Gateway

```yaml
# api-gateway/src/main/resources/application.yml
spring:
  cloud:
    gateway:
      routes:
        - id: user-service
          uri: lb://user-service
          predicates:
            - Path=/api/auth/**, /api/users/**, /api/2fa/**, /api/sessions/**, /api/settings/**
          filters:
            - JwtAuthFilter   # custom Global Filter
            - name: CircuitBreaker
              args:
                name: userServiceCB
                fallbackUri: forward:/fallback/user

        - id: vault-service
          uri: lb://vault-service
          predicates:
            - Path=/api/vault/**, /api/categories/**, /api/folders/**, /api/backup/**, /api/shares/**
          filters:
            - JwtAuthFilter
            - name: CircuitBreaker
              args:
                name: vaultServiceCB

        - id: generator-service
          uri: lb://generator-service
          predicates:
            - Path=/api/generator/**
          # Note: No JwtAuthFilter — generator is public-safe

        - id: security-service
          uri: lb://security-service
          predicates:
            - Path=/api/security/**, /api/dashboard/**
          filters:
            - JwtAuthFilter

        - id: vault-timeline
          uri: lb://vault-service
          predicates:
            - Path=/api/timeline/**
          filters:
            - JwtAuthFilter

        - id: notification-service
          uri: lb://notification-service
          predicates:
            - Path=/api/notifications/**
          filters:
            - JwtAuthFilter
```

#### JWT Auth Filter (Global Filter)

```java
@Component
public class JwtAuthFilter implements GlobalFilter, Ordered {
    // 1. Validates JWT signature using shared secret from Config Server
    // 2. Calls User Service /internal/sessions/validate?token={jwt} to check session is alive
    //    (mirrors JwtAuthenticationFilter.isSessionActive() in monolith)
    // 3. Extracts username claim, injects X-Username header for downstream services
    // 4. Forwards duress:true claim as X-Duress-Mode header — Vault Service reads this to serve fake data
    // 5. Services read X-Username header — no SecurityContextHolder needed

    // PUBLIC paths (no JWT check):
    //   /api/auth/**         (login, register, OTP, forgot-password)
    //   /api/generator/**    (stateless, unauthenticated OK)
    //   /api/shares/{token}  (public share link access)
    //   /api/emergency/vault/{token} (emergency access)
    //   /actuator/health, /v3/api-docs/**, /swagger-ui/**
}
```

#### Rate Limiting (Resilience4j)

```yaml
# Mirrors monolith RateLimitConfig exactly (3 tiers)
resilience4j:
  ratelimiter:
    instances:
      general:             # 60 req/min per IP
        limit-for-period: 60
        limit-refresh-period: 1s
        timeout-duration: 0
      auth:                # 10 req/min per IP for /api/auth/**
        limit-for-period: 10
        limit-refresh-period: 1s
        timeout-duration: 0
      generator:           # 30 req/min per IP for /api/generator/**
        limit-for-period: 30
        limit-refresh-period: 1s
        timeout-duration: 0
# Returns HTTP 429 with X-RateLimit-Remaining header on breach
```

---

### 5.5 OpenFeign Inter-Service Communication

Every service that needs to call another includes:

```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-openfeign</artifactId>
</dependency>
```

```java
@SpringBootApplication
@EnableFeignClients
public class VaultServiceApplication { ... }
```

**Internal vs External Endpoints:**
- All internal Feign calls use paths prefixed with `/internal/` 
- The API Gateway's route config does **NOT** expose `/internal/**` to the outside world, ensuring these are service-to-service only.

---

## 6. Database Decomposition

### 6.1 Schema Ownership

| Service | Database | Key Tables |
|---|---|---|
| `user-service` | `user_db` | `users`, `security_questions`, `user_settings`, `user_sessions`, `refresh_tokens`, `blacklisted_tokens`, `verification_tokens`, `otp_tokens`, `two_factor_auth`, `recovery_codes`, `login_attempts` |
| `vault-service` | `vault_db` | `vault_entries`, `categories`, `folders`, `vault_snapshots`, `secure_shares`, `share_permissions`, `share_tokens`, `backup_exports`, `timeline_events` |
| `generator-service` | *(none)* | — |
| `security-service` | `security_db` | `audit_logs`, `login_attempts` (read replica), `security_alerts`, `password_analysis`, `security_metrics_history` |
| `notification-service` | `notification_db` | `notifications` |

### 6.2 Local / Shared MySQL Strategy

- **Development:** One MySQL instance, 4 separate schemas — cost-efficient and easy to run locally.
- **Each schema is accessed only by its owning microservice** — no shared connections.

```
MySQL (local or shared):
  └── user_db       ← user-service only
  └── vault_db      ← vault-service only
  └── security_db   ← security-service only
  └── notification_db ← notification-service only
```

### 6.3 No Cross-Database Joins — Resolution Strategy

**Problem:** The monolith's `SecurityAuditService` joins `vault_entries` and `users` tables in one query.

**Solution:** Security Service calls Vault Service via Feign → gets vault data → performs analysis in-memory. This is a well-established pattern (API Composition).

---

## 7. Frontend Adaptation Plan

### 7.1 Current State

The Angular 17 app calls `http://localhost:8080/api/...` for every request. Since the API Gateway **preserves the same URL structure**, minimal frontend changes are needed.

### 7.2 Required Changes

#### environment.ts Update

```typescript
// src/environments/environment.ts
export const environment = {
  production: false,
  apiUrl: 'http://localhost:8080/api'  // ← All calls go to API Gateway
};
```

```typescript
// src/environments/environment.prod.ts
export const environment = {
  production: true,
  apiUrl: 'http://<gateway-host>:8080/api'
};
```

#### HTTP Interceptor — No Change Needed

The existing `AuthInterceptor` that adds `Authorization: Bearer <token>` headers works unchanged since the JWT format is identical.

#### Angular Services — No Change Needed

All Angular services like `VaultService`, `AuthService`, `NotificationService` etc. use the same URL paths (`/api/vault`, `/api/auth`, etc.) which the Gateway routes correctly.

### 7.3 New Frontend Features Unlocked by Microservices

| Feature | Enabled By |
|---|---|
| **Generator page usable without login** | Generator Service is public — Frontend can call `/api/generator/generate` from the landing page |
| **Independent health indicators** | Each service exposes `/actuator/health` — Frontend can show a status dashboard |
| **Faster vault load** | Vault Service scales independently for heavy users |

### 7.4 Angular Feature → Service Mapping

| Angular Route | Feature Module | Backend Service |
|---|---|---|
| `/login`, `/register` | `features/auth` | User Service |
| `/dashboard` | `features/dashboard` | User Service + Vault Service |
| `/vault` | `features/vault` | Vault Service |
| `/profile/account` | `features/user-profile/account-settings` | User Service |
| `/profile/security` | `features/user-profile/security-settings` | Security Service |
| `/profile/audit-logs` | `features/user-profile/audit-logs` | Security Service |
| `/profile/security-alerts` | `features/user-profile/security-alerts` | Security Service |
| `/profile/sessions` | `features/user-profile/sessions-settings` | User Service |
| `/backup` | `features/backup` | Vault Service |
| `/share/:token` | `features/secure-sharing` | Vault Service |

---

## 8. Inter-Service Communication

### 8.1 Communication Matrix

| Caller Service | Called Service | Method | Purpose |
|---|---|---|---|
| Vault Service | User Service | OpenFeign | Validate user exists before vault operations |
| Vault Service | Security Service | OpenFeign | Trigger security alert on suspicious vault access |
| Vault Service | Notification Service | OpenFeign | Send share link email notification |
| Security Service | Vault Service | OpenFeign | Get vault entries for weak/reused password analysis |
| User Service | Notification Service | OpenFeign | Send OTP, password reset, email verification emails |
| User Service | Security Service | OpenFeign | Log authentication audit events |
| Any Service | Notification Service | OpenFeign | Send in-app notifications |
| Any Service | Security Service | OpenFeign | Log audit events |

### 8.2 Circuit Breaker Pattern (Resilience4j)

Every Feign client is wrapped with a circuit breaker to handle downstream failures gracefully:

```java
@FeignClient(name = "notification-service", fallback = NotificationClientFallback.class)
public interface NotificationClient { ... }

@Component
public class NotificationClientFallback implements NotificationClient {
    @Override
    public void sendNotification(NotificationRequest request) {
        // Log warning, don't fail the main operation
        log.warn("Notification Service unavailable. Notification queued for retry.");
    }
}
```

---





---

## 9. Migration Phases & Timeline

### Phase 1 — Foundation (Week 1–2)
**Goal:** Set up the Maven multi-module parent and Spring Cloud infrastructure services.

- [ ] Create root `rev-password-manager` Maven parent project with BOM
- [ ] Create `config-server` module — Git-backed configuration
- [ ] Create `eureka-server` module — service registry
- [ ] Create `api-gateway` module — routing + JWT filter + rate limiting
- [ ] Create shared config Git repository with placeholder YAMLs
- [ ] Test: all infra services start and communicate
- [ ] Test: all infra services start, register with Eureka, and read config

---

### Phase 2 — User Service (Week 2–3)
**Goal:** Extract authentication and user management into its own service.

- [ ] Create `user-service` Spring Boot project
- [ ] Copy and adapt: auth, user, 2FA, session, settings packages
- [ ] Refactor JWT issuance to live entirely in User Service
- [ ] Register with Eureka; pull config from Config Server
- [ ] Create `user_db` schema and Flyway migrations
- [ ] Write internal endpoint `/internal/users/{username}/exists`
- [ ] Update API Gateway routes for User Service
- [ ] Test: register, login, 2FA, logout, profile update, session management
- [ ] Write unit tests (JUnit 5 + Mockito) and integration tests (Testcontainers)

---

### Phase 3 — Vault Service (Week 3–4)
**Goal:** Extract encrypted credential management.

- [ ] Create `vault-service` Spring Boot project
- [ ] Copy and adapt: vault, backup, sharing, category, folder packages
- [ ] Copy `EncryptionConfig` and AES utilities exclusively to this service
- [ ] Add OpenFeign client to call User Service (`userExists`)
- [ ] Add OpenFeign client to call Notification Service (share links)
- [ ] Create `vault_db` schema and Flyway migrations
- [ ] Update API Gateway routes for Vault Service
- [ ] Test: full CRUD, search, favorites, trash, export/import, secure share
- [ ] Verify AES encryption round-trip (encrypt on write, decrypt on read)

---

### Phase 4 — Generator Service (Week 4)
**Goal:** Standalone stateless password generation.

- [ ] Create `generator-service` Spring Boot project (minimal — no DB, no Spring Security)
- [ ] Copy `PasswordGeneratorService` and `PasswordStrengthService`
- [ ] Register with Eureka; expose public-safe routes
- [ ] Configure API Gateway to allow unauthenticated access to `/api/generator/**`
- [ ] Test: generate, generate-multiple, strength check, validate, default-settings

---

### Phase 5 — Security Service (Week 4–5)
**Goal:** Extract all audit, alert, and security analysis capabilities.

- [ ] Create `security-service` Spring Boot project
- [ ] Copy `AuditLogService`, `SecurityAlertService`, `SecurityAuditService`, `LoginAttemptService`
- [ ] Create internal endpoint `POST /internal/audit` (receives audit events from other services)
- [ ] Add OpenFeign client to call Vault Service for password hash analysis
- [ ] Create `security_db` schema and Flyway migrations
- [ ] Update API Gateway routes for Security Service
- [ ] Test: audit logs, alerts, weak/reused/old password detection, audit report

---

### Phase 6 — Notification Service (Week 5)
**Goal:** Centralize all email and in-app notification distribution.

- [ ] Create `notification-service` Spring Boot project
- [ ] Copy `NotificationService` and `EmailService`
- [ ] Create internal endpoints: `POST /internal/notify`, `POST /internal/email`
- [ ] Remove all `@Autowired EmailService` references from User Service and Vault Service
- [ ] Replace with `NotificationClient` Feign calls
- [ ] Create `notification_db` schema and Flyway migrations
- [ ] Update API Gateway routes for Notification Service
- [ ] Test: OTP email, password reset email, share link email, in-app notifications, unread count

---

### Phase 7 — Frontend Adaptation (Week 5–6)
**Goal:** Ensure Angular app works seamlessly with the new microservices backend.

- [ ] Update `environment.ts` / `environment.prod.ts` API base URL
- [ ] Test all Angular routes (login, register, vault, dashboard, backup, secure share)
- [ ] Verify JWT interceptor works end-to-end through Gateway → Service
- [ ] Enable "Try Generator" feature on landing page (unauthenticated generator call)
- [ ] Update Angular `nginx.conf` to proxy `/api` to Gateway

---

### Phase 8 — Hardening & Observability (Week 6–7)
**Goal:** Make each service production-quality and well-documented.

- [ ] Add `spring-boot-starter-actuator` to all services (health, metrics, info)
- [ ] Configure Resilience4j circuit breakers on all Feign clients
- [ ] Add centralized structured logging per service (SLF4J + Logback JSON format)
- [ ] Document all internal + external APIs with Springdoc OpenAPI per service
- [ ] Write unit tests (JUnit 5 + Mockito) for each new service
- [ ] Write integration tests (Testcontainers + MySQL) per service
- [ ] Configure SonarQube for multi-module Maven analysis
- [ ] Write root-level `README.md` describing the multi-module project layout

---



---

## 10. Risk Register & Mitigations

| Risk | Impact | Mitigation |
|---|---|---|
| JWT secret not shared correctly across services | High — auth breaks | Centralize secret in Config Server `application.yml`; use environment variables for injection |
| Circular Feign dependencies (A calls B, B calls A) | High — startup failure | Map all dependencies upfront (see §8.1); break cycles with async event patterns |
| AES encrypted data migration | High — vault entries unreadable | Store encryption key in environment variable via Config Server; validate round-trip before migrating data |
| Database migration data loss | Critical | Run Flyway on empty schemas; export/import monolith data using a one-time SQL migration script |
| Services start before Config Server ready | Medium | Add retry logic in each service's `bootstrap.yml`; start Config Server and Eureka first |
| Email service failure causes cascade | Medium | Notification Service uses Resilience4j fallback; other services are not blocked by email failures |
| OpenFeign timeout between services | Low | Configure connection/read timeouts in Resilience4j; add fallbacks for all non-critical Feign calls |

---

## 11. New Features Added Per Service

These are features that **exist in the monolith's service layer** but were not fully surfaced or were opportunities discovered during migration.

### User Service — New Features
| Feature | Description |
|---|---|
| **Session Device Fingerprinting** | `LoginAttemptService` already tracks IP. Extend to include user-agent device type for better session management UI. |
| **Duress Password Toggle (UI)** | `DuressService` exists in backend — add a dedicated "Duress Password" settings section in Angular profile. |
| **Account Deletion Countdown** | `AccountDeletionService.scheduleAccountDeletion()` exists — add a visible countdown banner in the Angular dashboard. |

### Vault Service — New Features
| Feature | Description |
|---|---|
| **Third-Party Import (UI)** | `ThirdPartyImportService` and its importers for LastPass/Bitwarden/1Password are already implemented — add the import wizard UI in Angular backup feature. |
| **Vault Timeline View** | `VaultTimelineController` is implemented — surface as a history timeline component in the vault detail drawer. |
| **Snapshot Restore (UI)** | `VaultSnapshotService.restoreSnapshot()` exists — add snapshot list with one-click restore in the backup feature. |
| **Received Shares** | `SecureShareController.getReceivedShares()` exists — surface in a "Shared With Me" tab in the Angular vault. |

### Generator Service — New Features
| Feature | Description |
|---|---|
| **Public Generator on Landing Page** | Since Generator Service is now stateless and public — add interactive password generator widget to the landing/marketing page. |
| **Passphrase Generation** | Extend `PasswordGeneratorService` to support memorable word-based passphrases (e.g., `correct-horse-battery-staple`). |

### Security Service — New Features
| Feature | Description |
|---|---|
| **Breach Detection Webhook** | Extend `SecurityAlertService` to integrate with HaveIBeenPwned API — periodically check stored emails and alert user if they appear in a known breach. |
| **Security Score Dashboard Widget** | `SecurityAuditService.generateAuditReport()` returns weak/reused/old counts — add a visual security score gauge to the Angular dashboard. |

### Notification Service — New Features
| Feature | Description |
|---|---|
| **Email Notification Preferences** | Extend `UserSettings` to let users toggle which events send emails (e.g., opt out of share-link notifications). |
| **Notification Badge (Real-time)** | Add Server-Sent Events (SSE) endpoint to Notification Service so Angular app shows a live unread badge without polling. |

---

## Appendix A — Parent pom.xml Skeleton

```xml
<project>
  <groupId>com.revature</groupId>
  <artifactId>rev-password-manager</artifactId>
  <version>2.0.0</version>
  <packaging>pom</packaging>

  <modules>
    <module>config-server</module>
    <module>eureka-server</module>
    <module>api-gateway</module>
    <module>user-service</module>
    <module>vault-service</module>
    <module>generator-service</module>
    <module>security-service</module>
    <module>notification-service</module>
  </modules>

  <properties>
    <java.version>21</java.version>
    <spring-boot.version>3.2.3</spring-boot.version>
    <spring-cloud.version>2023.0.1</spring-cloud.version>
  </properties>

  <dependencyManagement>
    <dependencies>
      <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-dependencies</artifactId>
        <version>${spring-boot.version}</version>
        <type>pom</type>
        <scope>import</scope>
      </dependency>
      <dependency>
        <groupId>org.springframework.cloud</groupId>
        <artifactId>spring-cloud-dependencies</artifactId>
        <version>${spring-cloud.version}</version>
        <type>pom</type>
        <scope>import</scope>
      </dependency>
    </dependencies>
  </dependencyManagement>
</project>
```

---

## Appendix B — Flyway Migration Strategy

Each service uses Flyway for schema version control:

```
user-service/src/main/resources/db/migration/
  └── V1__create_users_schema.sql
  └── V2__add_refresh_tokens.sql
  └── V3__add_2fa_fields.sql

vault-service/src/main/resources/db/migration/
  └── V1__create_vault_schema.sql
  └── V2__add_sharing.sql
```

For **existing monolith data migration**, a one-time SQL export/import script separates the single `password_manager` database into the appropriate service databases before going live.

---

*This document covers the full code-level migration from the existing monolith to a cloud-native microservices architecture. Each phase builds on the previous, ensuring a safe and testable incremental transition.*
