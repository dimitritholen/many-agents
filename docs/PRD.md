# Product Requirements Document: DocuDigest MVP

## Overview

**Product Name:** DocuDigest
**Version:** 1.0 (MVP)
**Last Updated:** 2025-10-19
**Document Owner:** Solo Developer
**Development Approach:** YAGNI (You Aren't Gonna Need It)

## Problem Statement

45% of business processes remain paper-based, particularly in healthcare, legal, and local services. These organizations need a dead-simple way to digitize paper forms without complex software or technical expertise.

**Core Pain Point:** Converting paper forms to digital format is time-consuming, error-prone, and requires manual data entry.

## Product Vision

Enable anyone to snap a photo of a paper form and instantly extract structured data using AI.

**MVP Goal:** Validate that AI can accurately extract form fields from photos with minimal user intervention.

## Target Users

**Primary:** Small business owners, administrative staff in healthcare/legal offices, local service providers who currently use paper forms.

**User Story:** *"As an office manager, I want to photograph intake forms and automatically extract patient information so I can eliminate manual data entry."*

## Success Metrics

### Phase 1 (MVP Validation)
- **P0:** AI extraction accuracy >80% on common form types (name, date, checkbox, text fields)
- **P0:** User can upload image and see extracted data within 10 seconds
- **P0:** Basic functional workflow: Upload → Process → Display results

### Phase 2 (User Adoption)
- Users save at least 3 forms to their account
- 50% of users return within 7 days

### Phase 3 (Product Viability)
- 10 paying users at $19/month tier
- Average 20 forms processed per user per month

## Feature Prioritization

### [P0] Must Have - MVP (Phase 1)
These features are **absolutely required** for the MVP to function:

1. **Image Upload Interface**
   - Single page web interface
   - Accept JPG/PNG up to 10MB
   - Mobile-responsive (most users will use phones)

2. **AI Field Extraction**
   - Send image to Claude Vision API
   - Extract: text fields, checkboxes, dates, signatures
   - Return structured JSON

3. **Results Display**
   - Show extracted fields in readable format
   - Display confidence scores per field
   - Allow user to see original image alongside results

### [P1] Should Have - Phase 2
Defer until MVP is validated:

4. **User Authentication**
   - Simple email/password (no OAuth initially)
   - JWT-based sessions

5. **Form Storage**
   - Save extracted forms to database
   - List view of saved forms
   - Basic search by date

6. **Form Templates**
   - Reuse extraction for similar form types
   - Save field mappings

### [P2] Nice to Have - Phase 3+
**Do NOT build until there's clear user demand:**

7. ~~Workflow routing (submit → review → approve)~~
8. ~~CSV export~~
9. ~~Email notifications~~
10. ~~HIPAA compliance mode~~
11. ~~Multi-user organizations~~
12. ~~API access~~

## Technical Architecture

### Development Stack (Local Docker)

```
├── docker-compose.yml
├── app/                    # Next.js 14 (App Router)
│   ├── Dockerfile
│   └── src/
├── db/                     # PostgreSQL 16
│   └── init.sql
└── .env.local
```

**Core Technologies:**
- **Frontend/Backend:** Next.js 14 (App Router) - unified stack
- **Database:** PostgreSQL 16 (Docker container)
- **AI:** Claude 3.5 Sonnet Vision API (pay-per-use, ~$3/1K images)
- **Storage:** Local filesystem for MVP, MinIO (Phase 2)
- **Auth:** Simple JWT (Phase 2)

**Why This Stack:**
- ✅ Single codebase (Next.js full-stack)
- ✅ Zero hosting cost during development
- ✅ Docker ensures reproducible environment
- ✅ PostgreSQL free and proven
- ✅ Easy migration to Vercel free tier for production

### Docker Compose Services

**Phase 1:**
```yaml
services:
  app:
    # Next.js dev server
  db:
    # PostgreSQL (unused in Phase 1, ready for Phase 2)
```

**Phase 2:** Add MinIO for file storage

### API Design (Phase 1)

```
POST /api/extract
  Body: { image: File }
  Returns: {
    fields: [
      { name: string, value: string, confidence: number, type: string }
    ],
    processingTime: number
  }
```

### Data Model (Phase 2 - when persistence needed)

```sql
-- Defer until Phase 2
CREATE TABLE forms (
  id UUID PRIMARY KEY,
  user_id UUID,
  image_url TEXT,
  extracted_data JSONB,
  created_at TIMESTAMP
);
```

## Out of Scope (MVP)

These will **NOT** be built initially per YAGNI principle:

❌ User accounts and authentication
❌ Persistent storage
❌ Workflow automation
❌ Notifications (email/SMS)
❌ Integrations (Zapier, webhooks)
❌ HIPAA compliance
❌ Multi-language support
❌ Batch processing
❌ Mobile native apps
❌ Analytics dashboard
❌ Admin panel

**Rationale:** These add complexity without validating core value. Build only if users explicitly request after MVP.

## Development Phases

### Phase 1: Core Validation (2 weeks)
**Goal:** Prove AI extraction works

**Deliverables:**
- [ ] Docker environment with Next.js + PostgreSQL
- [ ] Single page: upload image
- [ ] Claude Vision API integration
- [ ] Display extracted fields with confidence scores
- [ ] Works on mobile browsers

**Success Criteria:**
- Can process a sample intake form with >80% accuracy
- Total page load + processing < 10 seconds
- No crashes on 10MB images

### Phase 2: Basic Persistence (1 week)
**Goal:** Let users save and retrieve forms

**Deliverables:**
- [ ] JWT authentication (email/password)
- [ ] Save forms to PostgreSQL
- [ ] List view of saved forms
- [ ] View saved form details

**Success Criteria:**
- User can create account, save 3 forms, log out, log back in
- No data loss

### Phase 3: Template Reuse (1 week)
**Goal:** Speed up repeat form processing

**Deliverables:**
- [ ] Detect similar forms
- [ ] Apply saved field mappings
- [ ] Manual field mapping editor

**Success Criteria:**
- Processing the same form type twice is 50% faster

## Non-Functional Requirements

### Performance
- **P0:** Image processing < 10 seconds (95th percentile)
- **P1:** Page load < 2 seconds on 4G connection

### Security
- **P0:** HTTPS only in production
- **P0:** Sanitize all file uploads (validate MIME types)
- **P1:** Rate limiting (10 requests/minute per IP)
- **P2:** Encryption at rest (defer until HIPAA needed)

### Scalability
- **Phase 1:** Handle 1 concurrent user (solo developer testing)
- **Phase 2:** Handle 10 concurrent users
- **Phase 3:** Design for 100 users (but don't over-engineer)

## Risks & Mitigations

| Risk | Impact | Mitigation |
|------|--------|-----------|
| Claude API costs too high | High | Set monthly budget alert at $50, implement request caching |
| Extraction accuracy too low | Critical | Test on 20 sample forms before building UI, pivot if <70% |
| Forms too varied to handle | High | Start with single form type (medical intake), expand slowly |
| No market demand | Medium | Ship Phase 1 in 2 weeks, get 10 users to test for free |

## Monetization (Phase 3)

**Deferred until product validation**

Proposed pricing (from original idea):
- $19/month: 100 form submissions
- $49/month: 500 submissions
- $99/month: Unlimited

**YAGNI Note:** Don't build payment integration until 10 users request it.

## Development Checklist

**Before Starting:**
- [ ] Set up Docker Compose environment
- [ ] Get Claude API key (free tier for testing)
- [ ] Test Claude Vision on 5 sample forms manually
- [ ] Confirm >70% extraction accuracy

**Phase 1 Exit Criteria:**
- [ ] Can upload image from phone
- [ ] Extraction works on at least 3 different form types
- [ ] Results display clearly
- [ ] Total development time < 2 weeks

**Decision Point:** If Phase 1 fails accuracy test, consider alternative AI providers or pivot product direction.

## Appendix: Technology Justifications

### Why Next.js over separate frontend/backend?
- Single developer can work faster in one codebase
- API routes eliminate CORS complexity
- Easy deployment to Vercel free tier later

### Why PostgreSQL over MongoDB/Firebase?
- Structured form data fits relational model
- Free forever (self-hosted)
- Docker container for local dev

### Why defer auth to Phase 2?
- MVP doesn't need user accounts
- Stateless API is simpler to build and debug
- Can validate extraction quality without auth complexity

### Why Claude Vision over Google/AWS?
- Anthropic API is simpler (fewer config options)
- Strong performance on document extraction
- Pay-as-you-go with no minimum spend

---

**Document Status:** Draft
**Next Review:** After Phase 1 completion
**Feedback:** Adjust priorities based on user testing
