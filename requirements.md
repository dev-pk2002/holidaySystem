# Indian Holidays API

**Product Requirements & Technical Design Document (PRD + TDD)**

## 1. Purpose

Build a reliable REST API that provides:

* Indian public holidays (national + state-wise)
* Working day calculations for any date range
* Secure access via API keys
* Rate-limited plans for monetization

Target customers: HR software, payroll tools, fintech apps, logistics platforms, and developers.

## 2. Product Scope (MVP)

### Included

* Holiday lookup by state and year
* Working day calculation
* API key authentication
* Usage-based rate limiting
* JSON responses
* Basic logging
* Cloud deployment

### Excluded (Phase 2+)

* UI dashboard
* Automated data scraping
* Admin panel
* CSV export
* Multi-country support

## 3. Functional Requirements

### 3.1 Holiday Lookup

**Description**
Return all holidays for a given Indian state and year.

**Inputs**

* State code (e.g., TN, KA, MH)
* Year (YYYY)

**Outputs**

* List of holidays with:

  * Date
  * Name
  * Type (National / State / Bank)

**Rules**

* Must include national holidays for all states
* Must include state-specific holidays
* Must return empty list if no data found

### 3.2 Working Day Calculation

**Description**
Calculate working days between two dates for a given state.

**Inputs**

* Start date
* End date
* State code

**Outputs**

* Total working days
* Total holidays
* Total weekends

**Rules**

* Saturdays and Sundays are non-working
* Holidays override working days
* Date range is inclusive

### 3.3 API Authentication

**Mechanism**

* API key passed in request header

**Rules**

* Required for all endpoints except health check
* Invalid or missing key → reject request
* API key uniquely mapped to one user

### 3.4 Rate Limiting

Rate limits enforced per plan:

| Plan    | Limit            |
| ------- | ---------------- |
| Free    | 100 requests/day |
| Starter | 10,000/month     |
| Pro     | 100,000/month    |

**Rules**

* Exceeding limit returns HTTP 429
* Usage tracked daily/monthly
* Limits reset automatically

### 3.5 Error Handling

Standardized JSON error format:

| Scenario            | HTTP Code |
| ------------------- | --------- |
| Missing parameters  | 400       |
| Invalid state/year  | 400       |
| Missing API key     | 401       |
| Invalid API key     | 401       |
| Rate limit exceeded | 429       |
| Server error        | 500       |

## 4. API Endpoints (Logical Design)

### Holiday Lookup

```
GET /api/v1/holidays
```

Query:

* state
* year

### Working Days

```
GET /api/v1/working-days
```

Query:

* from
* to
* state

### Health Check

```
GET /health
```

## 5. Data Model (Conceptual)

### State

* id
* code
* name

### Holiday

* id
* date
* name
* type
* year
* state_id

### User

* id
* email
* api_key
* plan
* created_at

### API Usage

* id
* user_id
* date
* request_count

## 6. Data Management

### Initial Data

* National holidays
* 10 major states:

  * TN, KA, MH, DL, UP, GJ, RJ, WB, KL, TS

### Update Strategy (Later)

* Manual admin upload
* Government calendar import
* Versioned data updates

## 7. Non-Functional Requirements

| Category      | Requirement      |
| ------------- | ---------------- |
| Performance   | < 300ms response |
| Availability  | 99.9%            |
| Security      | HTTPS only       |
| Scalability   | Horizontal       |
| Observability | Request logging  |
| Compatibility | REST + JSON      |
| Caching       | Optional         |

## 8. System Architecture (High Level)

**Client → API Gateway → Auth Middleware → Business Logic → Database**

Components:

* REST API server
* PostgreSQL database
* API key store
* Rate limit store
* Logging service

## 9. Deployment Requirements

* Cloud hosting (Railway/Render/Fly.io)
* Environment variables for secrets
* Database migrations
* Production logging enabled
* CORS configuration

## 10. Operational Considerations

### Monitoring

* API uptime
* Error rate
* Request volume

### Backup

* Daily DB backup

### Security

* Rotate API keys
* Input validation
* SQL injection prevention

## 11. Monetization Model

| Plan    | Price   | Limits  |
| ------- | ------- | ------- |
| Free    | ₹0      | 100/day |
| Starter | ₹499/mo | 10k/mo  |
| Pro     | ₹999/mo | 100k/mo |

Future:

* Team plans
* Bundles with other services

## 12. Development Milestones

| Phase   | Deliverable       |
| ------- | ----------------- |
| Phase 1 | Core APIs         |
| Phase 2 | Auth + rate limit |
| Phase 3 | Deployment        |
| Phase 4 | Data expansion    |
| Phase 5 | Payments          |

## 13. Risks & Mitigation

| Risk               | Mitigation                 |
| ------------------ | -------------------------- |
| Wrong holiday data | Validation + manual review |
| Abuse              | Rate limiting              |
| Downtime           | Monitoring                 |
| Low adoption       | Free tier                  |

## 14. Success Metrics

* 100 API keys created
* 10 paying users
* < 1% error rate
* < 300ms avg latency