# Dev Log Day 4 - Auth RBAC and Admin Analytics Service

**Date:** December 17, 2026
**Project:** PulseCart v2 (`week51_ecommerce_v2`)
**Phase:** Phase 3 - Week 51 (Production E-Commerce v2)

## Objectives
- Implement `AuthService` with HS256 JWT token issuance/verification, user registration/login, and Flask `require_auth` RBAC decorator (`customer` / `admin` roles).
- Implement `AnalyticsService` for admin revenue KPIs, order status breakdown, top-selling SKUs, promo utilization, and low-stock alerts.
- Export all Day 4 symbols from `app.services`.
- Add unit tests in `tests/test_auth_and_analytics.py` and pass all 5 quality gates.

## Implemented Components

### 1. HS256 JWT Auth & RBAC (`backend/app/services/auth_service.py`)
- `create_access_token` / `decode_access_token`: Standard-library HMAC-SHA256 JWT signing and verification with constant-time signature checks (`hmac.compare_digest`), algorithm enforcement (`HS256`), and expiration validation.
- `AuthService.register_user`: Validates username, email, password length, and role (`customer` / `admin`), enforces uniqueness (HTTP 409 on duplicates), creates the user via `UserDAO`, and issues a JWT.
- `AuthService.authenticate_user`: Authenticates by username or email against PBKDF2-HMAC-SHA256 hashes, returning public user metadata and a JWT.
- `require_auth(roles=...)`: Flask route decorator validating `Authorization: Bearer <token>`, enforcing RBAC roles (401/403 responses), and populating `flask.g.current_user`.

### 2. Admin Analytics Service (`backend/app/services/analytics_service.py`)
- `AnalyticsService.get_revenue_kpis`: Computes `gross_revenue`, `refunded_amount`, `net_revenue`, `active_orders`, and `average_order_value`.
- `AnalyticsService.get_order_status_breakdown`: Groups order counts across all 7 fulfillment states plus `total_orders`.
- `AnalyticsService.get_top_skus`: Aggregates `units_sold` and `revenue` across non-canceled/non-refunded orders.
- `AnalyticsService.get_promo_usage`: Reports promo code `used_count`, `max_uses`, and active status.
- `AnalyticsService.get_dashboard_summary`: Combines KPIs, status breakdown, top SKUs, promo usage, and `InventoryService.list_low_stock(conn)`.

### 3. Service Package Exports (`backend/app/services/__init__.py`)
- Exported `AnalyticsService`, `AuthError`, `AuthService`, `create_access_token`, `decode_access_token`, and `require_auth`.

### 4. Unit Tests (`backend/tests/test_auth_and_analytics.py`)
- `test_register_login_and_jwt_validation`
- `test_require_auth_decorator_rbac`
- `test_analytics_revenue_top_skus_and_low_stock`

## Quality Gates & Verification
Executed in `week51_ecommerce_v2/backend`:
- `python -m isort --check --profile black app tests`: Passed
- `python -m black --check app tests`: Passed (32 files unchanged)
- `python -m flake8 --config=.flake8 app tests`: Passed (0 errors)
- `python -m bandit -r app`: Passed (0 issues identified across 1707 lines of code)
- `python -m pytest -v --cov=app --cov-report=term-missing`: 18 passed in 1.49s, 94% total coverage (`analytics_service.py`: 100%, `auth_service.py`: 98%, `services/__init__.py`: 100%)

## Commits (`PROJECT52-PHASE3`)
- `5b6a56b`: `feat(week51): implement hs256 jwt auth and rbac guard`
- `733eb5c`: `feat(week51): implement admin revenue analytics and low-stock service`
- `87bdf10`: `feat(week51): export auth and analytics services from package`
- `edc4658`: `test(week51): add unit tests for jwt auth, rbac guard, and analytics`
