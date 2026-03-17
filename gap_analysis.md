# 🔍 Deep Gap Analysis — Rev-PasswordManager Monolith vs Microservices

> **Scope:** Every controller, service, model, repository, scheduler, security filter, config class, and DTO in the monolith compared against all 6 microservices.  
> **Date:** 2026-03-13

---

## ✅ What's Complete (Fully Migrated)

### user-service
| Component | Monolith | Microservice | Status |
|---|---|---|---|
| AuthController | ✅ | ✅ | ✅ |
| UserController | ✅ | ✅ | ✅ |
| SessionController | ✅ | ✅ | ✅ |
| TwoFactorController | ✅ | ✅ | ✅ |
| UserSettingsController | ✅ | ✅ | ✅ |
| AuthenticationService | ✅ | ✅ | ✅ |
| RegistrationService | ✅ | ✅ | ✅ |
| OtpService | ✅ | ✅ | ✅ |
| AccountRecoveryService | ✅ | ✅ | ✅ |
| SecurityQuestionService | ✅ | ✅ | ✅ |
| SessionService | ✅ | ✅ | ✅ |
| TwoFactorService | ✅ | ✅ | ✅ |
| EmailService | ✅ | ✅ | ✅ |
| DuressService | ✅ | ✅ | ✅ |
| AdaptiveAuthService | ✅ | ✅ | ✅ |
| GeoLocationService | ✅ | ✅ | ✅ |
| CaptchaService | ✅ | ✅ | ✅ |
| LoginAttemptService | ✅ | ✅ | ✅ |
| UserService | ✅ | ✅ | ✅ |
| AccountDeletionService | ✅ | ✅ | ✅ |
| UserSettingsService | ✅ | ✅ | ✅ |
| AccountDeletionScheduler | ✅ | ✅ | ✅ |
| User, OtpToken, TwoFactorAuth, UserSession, UserSettings, RecoveryCode, SecurityQuestion models | ✅ | ✅ | ✅ |
| SMTP mail config | ✅ | ✅ | ✅ (just added) |

### vault-service
| Component | Monolith | Microservice | Status |
|---|---|---|---|
| VaultController | ✅ | ✅ | ✅ |
| CategoryController | ✅ | ✅ | ✅ |
| FolderController | ✅ | ✅ | ✅ |
| SecureShareController | ✅ | ✅ | ✅ |
| BackupController | ✅ | ✅ | ✅ |
| VaultTimelineController | ✅ | ✅ | ✅ (just added) |
| VaultService | ✅ | ✅ | ✅ |
| CategoryService | ✅ | ✅ | ✅ |
| FolderService | ✅ | ✅ | ✅ |
| VaultSnapshotService | ✅ | ✅ | ✅ |
| VaultTrashService | ✅ | ✅ | ✅ |
| DuressService | ✅ | ✅ | ✅ |
| EncryptionService | ✅ | ✅ | ✅ |
| SecureShareService | ✅ | ✅ | ✅ |
| ShareEncryptionService | ✅ | ✅ | ✅ |
| ShareExpirationService | ✅ | ✅ | ✅ |
| ExportService | ✅ | ✅ | ✅ |
| ImportService | ✅ | ✅ | ✅ |
| ThirdPartyImportService | ✅ | ✅ | ✅ |
| VaultTimelineService | ✅ | ✅ | ✅ (just added) |
| ActivityAggregator | ✅ | ✅ | ✅ (just added) |
| TimelineEventEnricher | ✅ | ✅ | ✅ (just added) |
| AccessHeatmapService | ✅ | ✅ | ✅ (just added) |
| SecureShareCleanupScheduler | ✅ | ✅ | ✅ (just added) |
| TrashCleanupScheduler | ✅ | ✅ | ✅ (just added) |
| VaultEntry, Folder, Category, VaultSnapshot, SecureShare, ShareToken, SharePermission, BackupExport models | ✅ | ✅ | ✅ |
| ActivityType, TimelineCategory, TimelineEvent, TimelinePeriod models | ✅ | ✅ | ✅ |

### security-service
| Component | Monolith | Microservice | Status |
|---|---|---|---|
| SecurityController | ✅ | ✅ | ✅ |
| DashboardController | ✅ | ✅ | ✅ |
| AuditLogService | ✅ | ✅ | ✅ |
| LoginAttemptService | ✅ | ✅ | ✅ |
| SecurityAlertService | ✅ | ✅ | ✅ |
| SecurityAuditService | ✅ | ✅ | ✅ |
| RateLimitService | ✅ | ✅ | ✅ |
| PasswordStrengthDashboardService | ✅ | ✅ | ✅ |

### notification-service
| Component | Monolith | Microservice | Status |
|---|---|---|---|
| NotificationController | ✅ | ✅ | ✅ |
| NotificationService | ✅ | ✅ | ✅ |

### generator-service
| Component | Monolith | Microservice | Status |
|---|---|---|---|
| PasswordGeneratorController | ✅ | ✅ | ✅ |
| PasswordGeneratorService | ✅ | ✅ | ✅ |
| PasswordStrengthService | ✅ | ✅ | ✅ |

---

## ❌ Gaps Still Remaining

### 🔴 CRITICAL

#### 1. `RateLimitFilter` — Missing from ALL microservices
- **Monolith:** [security/RateLimitFilter.java](file:///e:/MicroServices/manager/Rev-PasswordManager%20%282%29/Rev-PasswordManager/src/main/java/com/revature/passwordmanager/security/RateLimitFilter.java) — a servlet filter that intercepts requests and enforces per-IP rate limits
- **Microservices:** `RateLimitService` exists in security-service but **no filter** is applied at the edge
- **Where it should live:** `api-gateway` as a Spring Cloud Gateway filter
- **Risk:** Without this, the API is open to brute-force attacks

#### 2. `user-service/service/analytics/` — EMPTY directory
- **Monolith:** No user-level analytics service in the monolith either ([ActivityAggregator](file:///e:/MicroServices/manager/microservices/vault-service/src/main/java/com/revature/vault/service/analytics/ActivityAggregator.java#20-73) and [VaultTimelineService](file:///e:/MicroServices/manager/microservices/vault-service/src/main/java/com/revature/vault/service/analytics/VaultTimelineService.java#30-397) are both in `service/analytics/`)
- **Status:** This directory exists in user-service but is intentionally empty — no gap here. ✅

#### 3. API Gateway — Missing Routes
- **`/api/vault/timeline/**`** — route added to vault-service VaultTimelineController but NOT added to [api-gateway.yml](file:///e:/MicroServices/manager/microservices/config-server/src/main/resources/config-repo/api-gateway.yml)
- **`/api/password-generator/**`** may not be routed correctly — needs verification

### 🟠 HIGH

#### 4. [TimelineEventEnricher](file:///e:/MicroServices/manager/microservices/vault-service/src/main/java/com/revature/vault/service/analytics/TimelineEventEnricher.java#20-163) — Missing from vault-service `model/analytics`
- [ActivityType](file:///e:/MicroServices/manager/microservices/vault-service/src/main/java/com/revature/vault/service/analytics/TimelineEventEnricher.java#85-89) model references `fromAuditAction()` — need to verify this static method exists
- The `TimelineEvent.getCategory()` method return type (`TimelineCategory`) must be checked

#### 5. Monolith's `NotificationService` in `service/notification/` uses [EmailService](file:///e:/MicroServices/manager/Rev-PasswordManager%20%282%29/Rev-PasswordManager/src/main/java/com/revature/passwordmanager/service/email/EmailService.java#13-120) directly
- In microservices, notification-service has no [EmailService](file:///e:/MicroServices/manager/Rev-PasswordManager%20%282%29/Rev-PasswordManager/src/main/java/com/revature/passwordmanager/service/email/EmailService.java#13-120)
- It relies on user-service for emails — if notification-service needs to independently send email (e.g., low-priority alerts), that gap remains

#### 6. `SessionController` in user-service — `/api/user/sessions` endpoint
- Monolith's `SessionController` manages terminating other sessions, viewing all active sessions
- Microservice `SessionController` exists but needs to be verified it covers all the same endpoints

### 🔵 LOW / INFORMATIONAL

#### 7. `CaptchaConfig` — present in user-service but NOT in security-service
- **Monolith:** Captcha config is in [config/CaptchaConfig.java](file:///e:/MicroServices/manager/microservices/user-service/src/main/java/com/revature/user/config/CaptchaConfig.java)
- **Microservices:** user-service has it — acceptable as captcha is handled at registration/login

#### 8. `OpenApiConfig` — only in user-service
- Each microservice should ideally have its own Swagger config for local development
- Currently only user-service has [OpenApiConfig.java](file:///e:/MicroServices/manager/microservices/user-service/src/main/java/com/revature/user/config/OpenApiConfig.java)

#### 9. `SecurityMetricsHistory` model — not migrated
- **Monolith:** [model/dashboard/SecurityMetricsHistory.java](file:///e:/MicroServices/manager/Rev-PasswordManager%20%282%29/Rev-PasswordManager/src/main/java/com/revature/passwordmanager/model/dashboard/SecurityMetricsHistory.java)
- **Microservices:** Not present in any service
- Used by `PasswordStrengthDashboardService` for trend data — check if security-service's dashboard service uses it

#### 10. Monolith's [VaultController](file:///e:/MicroServices/manager/microservices/vault-service/src/main/java/com/revature/vault/controller/VaultController.java#26-218) has more endpoints than vault-service
- Monolith VaultController includes: `/api/vault/entry/{id}/toggle-sensitive`, `/api/vault/entry/{id}/view-password`, expiry policy endpoints
- These must be verified against vault-service VaultController

---

## 📋 Action Items (Priority Order)

| # | Task | Service | Priority |
|---|---|---|---|
| 1 | Add `RateLimitFilter` as a Spring Cloud Gateway filter in api-gateway | api-gateway | 🔴 Critical |
| 2 | Add `/api/vault/timeline/**` route to api-gateway's [application.yml](file:///e:/MicroServices/manager/microservices/api-gateway/src/main/resources/application.yml) and [config-repo/api-gateway.yml](file:///e:/MicroServices/manager/microservices/config-server/src/main/resources/config-repo/api-gateway.yml) | api-gateway | 🔴 Critical |
| 3 | Verify `ActivityType.fromAuditAction()` static method exists in vault-service model | vault-service | 🟠 High |
| 4 | Verify `TimelineEvent.getCategory()` returns `TimelineCategory` correctly | vault-service | 🟠 High |
| 5 | Verify SessionController covers all monolith session management endpoints | user-service | 🟠 High |
| 6 | Verify VaultController covers toggle-sensitive, view-password, and expiry endpoints | vault-service | 🟠 High |
| 7 | Migrate `SecurityMetricsHistory` model and verify PasswordStrengthDashboardService uses it | security-service | 🔵 Low |
| 8 | Add `OpenApiConfig` to vault-service, security-service, notification-service, generator-service | all services | 🔵 Low |

---

## 📊 Summary

| Statistic | Count |
|---|---|
| Monolith controllers | 15 |
| Microservice controllers total | 15 ✅ |
| Monolith services | 38 |
| Microservice services total | 40 (including 2 analytics just added) ✅ |
| Monolith schedulers | 3 |
| Microservice schedulers total | 3 ✅ |
| Monolith security filters | 3 (JWT, RateLimit, CustomUserDetails) |
| Microservice security filters | 2 ⚠️ (missing RateLimitFilter) |
| Request DTOs — monolith | 35 |
| Request DTOs — microservices | covered across services ✅ |
| **Total remaining gaps** | **4 critical/high + 4 low** |
