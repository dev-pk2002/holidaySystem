# Indian Holidays API - TODO

## Phase 1: Core APIs
- [ ] Set up project (Node.js/Express or framework of choice)
- [ ] Set up PostgreSQL database connection
- [ ] Create database models: State, Holiday, User, API Usage
- [ ] Run database migrations
- [ ] Seed initial data: national holidays + 10 major states (TN, KA, MH, DL, UP, GJ, RJ, WB, KL, TS)
- [ ] Implement `GET /api/v1/holidays` endpoint (query by state, year)
- [ ] Implement `GET /api/v1/working-days` endpoint (query by from, to, state)
- [ ] Implement `GET /health` endpoint
- [ ] Implement standardized JSON error responses (400, 401, 429, 500)
- [ ] Add input validation for state codes, year, and date parameters

## Phase 2: Auth + Rate Limiting
- [ ] Implement API key authentication middleware
- [ ] Enforce API key on all endpoints except `/health`
- [ ] Map API keys to users with plan info
- [ ] Implement rate limiting per plan (Free: 100/day, Starter: 10k/month, Pro: 100k/month)
- [ ] Track usage per user (daily/monthly)
- [ ] Return HTTP 429 when limits exceeded
- [ ] Implement automatic limit resets

## Phase 3: Deployment
- [ ] Configure environment variables for secrets
- [ ] Set up CORS configuration
- [ ] Enable HTTPS only
- [ ] Set up production logging (request logging, error logging)
- [ ] Deploy to cloud hosting (Railway/Render/Fly.io)
- [ ] Run database migrations in production

## Phase 4: Data Expansion
- [ ] Add holiday data for additional states
- [ ] Set up manual data upload process
- [ ] Implement versioned data updates

## Phase 5: Payments / Monetization
- [ ] Implement plan management (Free, Starter ₹499/mo, Pro ₹999/mo)
- [ ] Integrate payment gateway

## Non-Functional
- [ ] Ensure response times < 300ms
- [ ] Set up API uptime monitoring
- [ ] Set up error rate monitoring
- [ ] Set up request volume tracking
- [ ] Configure daily database backups
- [ ] Implement SQL injection prevention
- [ ] Add API key rotation support
- [ ] Optional: add response caching
