# Technical PRD – Mobile-First Web + Native Platform

## 1. Overview

This document defines the technical architecture, constraints, and rules for building a mobile-first application with web and native clients, a secure serverless backend, and a scalable NoSQL datastore.

This PRD is written to be used by:
- AI coding tools (Cursor)
- Backend developers
- Frontend developers (partial view)
- Future maintainers

Primary goals:
- Fast development for a solo developer
- Strong security boundaries
- Low operational cost
- Scalability to ~100,000 MAU
- Clear migration path away from Firebase if needed

---

## 2. High-Level Architecture

Clients:
- Web: React (Vite)
- Mobile: Flutter (Android & iOS)

Backend:
- Firebase Cloud Functions (TypeScript)
- REST APIs (versioned)

Platform services:
- Authentication: Firebase Auth
- Database: Firestore (NoSQL)
- AI services: OpenRouter (via backend only)
- Notifications: Firebase Cloud Messaging
- Crash reporting: Firebase Crashlytics

Principle:
> Clients are thin. Backend owns all business logic.

---

## 3. Repository Strategy

### 3.1 Repositories

This project uses **two repositories**.

#### Backend (PRIVATE)
project-backend/

#### Frontend (PUBLIC / SHARED)
project-frontend/

Reasons:
- Security isolation
- Parallel development
- Easier hiring
- Cleaner migration in the future

Frontend developers must never have access to:
- Backend source code
- Firebase Admin SDK
- API keys or secrets

---

## 4. Backend Repository Structure

project-backend/
├── docs/
│   └── TECHNICAL_PRD.md
├── functions/
│   ├── src/
│   │   ├── api/
│   │   │   └── v1/
│   │   │       ├── auth/
│   │   │       ├── users/
│   │   │       ├── content/
│   │   │       ├── ai/
│   │   │       └── health/
│   │   ├── middleware/
│   │   ├── services/
│   │   ├── utils/
│   │   └── index.ts
│   ├── package.json
│   └── tsconfig.json
├── firestore.rules
├── firestore.indexes.json
└── README.md

Rules:
- All APIs must be under /api/v1
- No direct Firestore access from frontend for critical data
- All sensitive logic lives in backend

---

## 5. API Design Rules

- REST only (no GraphQL initially)
- JSON request/response
- Versioned APIs

Standard response format:
{
  "success": true,
  "data": {},
  "error": null
}

---

## 6. Authentication & Security

- Firebase Auth is the single identity provider
- JWT validated on every request
- No unauthenticated access except /health
- Firestore rules deny-all by default

---

## 7. Firestore Data Modeling Rules

General:
- No joins in client
- No unbounded arrays
- Max nesting depth: 2
- Denormalization allowed
- Reads optimized over writes

Example collections:
- users/{userId}
- content/{contentId}
- content_meta/{contentId}
- ai_requests/{requestId}

---

## 8. AI Integration Rules

- OpenRouter keys backend-only
- AI calls via /v1/ai/*
- Rate limiting mandatory
- Usage logged per user

---

## 9. Cost Guardrails

Firestore:
- No collection scans
- Always indexed queries
- Pagination required
- Avoid realtime listeners

Cloud Functions:
- Timeout <= 10s
- Memory <= 256MB
- Avoid loops with DB calls

Monitoring:
- Budget alerts enabled
- Track DB reads/writes per API

---

## 10. Frontend Rules

- Frontend talks only to backend APIs
- No secrets in frontend
- API client abstraction mandatory

---

## 11. Migration & Anti-Lock-in

- Backend abstracts Firestore
- No Firebase-specific UI logic
- External integrations isolated

Future migrations supported:
- Firestore → MongoDB / PostgreSQL
- Cloud Functions → Cloud Run
- Firebase Auth → Supabase/Auth0

---

## 12. Non-Functional Requirements

- Target: 100k MAU
- P95 latency < 500ms
- Zero-trust model
- Full logging & observability

---

## 13. Architectural Principles

- Backend is authoritative
- Clients are disposable
- Version everything
- Prefer boring tech
- Optimize for change

---


## 14. Technical Requirements

### Database Schema (Firestore Collections)

**General Schema Principles:**
- Collections follow pattern: `{resource}/{resourceId}`
- All documents include: `createdAt`, `updatedAt` timestamps
- User ownership tracked via `userId` field
- Denormalization preferred over joins
- Max nesting depth: 2 levels

**Example Collections (to be defined per feature):**
- `users/{userId}` - User profiles and preferences
- `content/{contentId}` - User-generated content
- `content_meta/{contentId}` - Metadata and analytics
- `ai_requests/{requestId}` - AI API usage tracking

**Firestore Indexes:**
- Composite indexes defined in `firestore.indexes.json`
- Indexes required for all multi-field queries
- Single-field indexes created automatically

### API Endpoints

**General API Patterns:**
- All endpoints under `/api/v1/*`
- Standard response format: `{ success: boolean, data: any, error: null | { code, message, details } }`
- Authentication required except `/api/v1/health`
- Pagination required for list endpoints
- Versioned APIs for breaking changes

**Endpoint Categories:**
- `/api/v1/auth/*` - Authentication and token verification
- `/api/v1/users/*` - User profile management
- `/api/v1/content/*` - Content CRUD operations
- `/api/v1/ai/*` - AI service integration
- `/api/v1/health` - Health check endpoint

**Specific endpoints to be defined per feature implementation.**

---

## 15. Implementation Phases

### Phase 1: Foundation Setup - ⏳ PLANNED
**Objective**: Set up project structure, authentication, and basic infrastructure

### Phase 2: Core Features - ⏳ PLANNED
**Objective**: Implement core business features (to be defined per feature)

### Phase 3: AI Integration - ⏳ PLANNED
**Objective**: Integrate AI services with rate limiting and usage tracking

### Phase 4: Optimization & Scale - ⏳ PLANNED
**Objective**: Optimize performance, add monitoring, and prepare for scale

**Note**: Detailed tasks and deliverables to be defined per feature implementation.

---

## 16. Technical Implementation Details

### Implementation Patterns

**API Response Pattern:**
```typescript
// Standard response format
interface ApiResponse<T> {
  success: boolean;
  data: T | null;
  error: {
    code: string;
    message: string;
    details?: any;
  } | null;
}

// Success response
return {
  success: true,
  data: result,
  error: null
};

// Error response
return {
  success: false,
  data: null,
  error: {
    code: 'VALIDATION_ERROR',
    message: 'Invalid input',
    details: validationErrors
  }
};
```

**Authentication Middleware Pattern:**
```typescript
import { Request, Response, NextFunction } from 'express';
import * as admin from 'firebase-admin';

export async function authenticate(
  req: Request,
  res: Response,
  next: NextFunction
) {
  const token = req.headers.authorization?.split('Bearer ')[1];
  if (!token) {
    return res.status(401).json({
      success: false,
      error: { code: 'UNAUTHORIZED', message: 'No token provided' }
    });
  }
  
  try {
    const decoded = await admin.auth().verifyIdToken(token);
    req.user = decoded;
    next();
  } catch (error) {
    return res.status(401).json({
      success: false,
      error: { code: 'UNAUTHORIZED', message: 'Invalid token' }
    });
  }
}
```

**Firestore Query Pattern:**
```typescript
// Always use indexed queries with pagination
async function getContent(userId: string, status: string, page: number = 1) {
  const limit = 20;
  const offset = (page - 1) * limit;
  
  let query = db.collection('content')
    .where('userId', '==', userId)
    .where('status', '==', status)
    .orderBy('createdAt', 'desc')
    .limit(limit);
  
  if (offset > 0) {
    const offsetDoc = await getOffsetDocument(userId, status, offset);
    query = query.startAfter(offsetDoc);
  }
  
  const snapshot = await query.get();
  return snapshot.docs.map(doc => ({ id: doc.id, ...doc.data() }));
}
```

**Rate Limiting Pattern:**
```typescript
// Track requests per user in Firestore
async function checkRateLimit(userId: string, endpoint: string): Promise<boolean> {
  const today = new Date().toISOString().split('T')[0];
  const key = `${userId}:${endpoint}:${today}`;
  
  const doc = await db.collection('rate_limits').doc(key).get();
  const count = doc.exists ? doc.data()?.count || 0 : 0;
  const limit = getLimitForEndpoint(endpoint);
  
  if (count >= limit) {
    return false;
  }
  
  await db.collection('rate_limits').doc(key).set({
    count: count + 1,
    updatedAt: admin.firestore.FieldValue.serverTimestamp()
  }, { merge: true });
  
  return true;
}
```

### Important Notes

- **Firestore Limits**: Be aware of Firestore read/write limits. Use pagination and avoid collection scans.
- **Security Rules**: Always test Firestore security rules thoroughly. Rules are deny-all by default.
- **Indexes**: Composite indexes must be created before queries can run. Use `firestore.indexes.json` for version control.
- **Error Handling**: Always return consistent error format. Log errors server-side but don't expose internals to clients.
- **Cost Monitoring**: Set up Firebase budget alerts early. Monitor Firestore reads/writes and Cloud Function invocations.
- **Migration Path**: Keep Firestore abstraction layer thin but complete. This enables future migration to other databases.

---

## 17. Success Criteria

- [ ] Authentication flow working end-to-end
- [ ] All API endpoints require authentication (except `/health`)
- [ ] Firestore security rules prevent unauthorized access
- [ ] Frontend never directly accesses Firestore (all via APIs)
- [ ] Error handling is consistent across all endpoints
- [ ] API response times meet P95 < 500ms target
- [ ] Budget alerts are configured and working
- [ ] Monitoring and logging are comprehensive

**Note**: Feature-specific success criteria to be added per feature implementation.

---


## 18. Future Enhancements

- Real-time updates using Firestore listeners (with cost considerations)
- GraphQL API layer for more flexible queries
- Advanced search with Algolia or Elasticsearch integration
- File uploads and media management (Firebase Storage)
- Push notifications (Firebase Cloud Messaging)
- Analytics dashboard for content and AI usage
- Multi-tenancy support for organizations
- Content versioning and revision history
- Collaborative editing features
- Export functionality (PDF, Markdown, etc.)
- API webhooks for external integrations
- Advanced AI features (fine-tuning, custom models)

---

## 19. Dependencies

### External Dependencies
- **Firebase Auth** - User authentication and identity management
- **Firestore** - NoSQL database for data storage
- **Firebase Cloud Functions** - Serverless backend functions
- **OpenRouter API** - AI model access and generation
- **Firebase Storage** - File and media storage (future)
- **Firebase Cloud Messaging** - Push notifications (future)
- **Firebase Crashlytics** - Crash reporting and monitoring

### Internal Dependencies
- **Backend Repository** - Required for all frontend functionality
- **Firestore Security Rules** - Required for data access
- **Firestore Indexes** - Required for query performance
- **Authentication Middleware** - Required for all protected endpoints
- **Rate Limiting Service** - Required for AI endpoints

### Environment Variables

**Backend (`.env` or Firebase config):**
- `OPENROUTER_API_KEY` - OpenRouter API key (secret)
- `FIREBASE_PROJECT_ID` - Firebase project ID
- `FIREBASE_ADMIN_SDK_KEY` - Admin SDK credentials (secret)

**Frontend (`.env`):**
- `VITE_FIREBASE_API_KEY` - Firebase web API key
- `VITE_FIREBASE_AUTH_DOMAIN` - Firebase auth domain
- `VITE_FIREBASE_PROJECT_ID` - Firebase project ID
- `VITE_API_BASE_URL` - Backend API base URL

---

## 20. Risks and Mitigation

### Technical Risks

**Risk**: Firestore costs scale unpredictably with usage
**Mitigation**: 
- Implement strict pagination on all queries
- Monitor read/write counts per API endpoint
- Set up budget alerts with automatic notifications
- Use caching to reduce reads where appropriate

**Risk**: Cloud Functions cold starts affect user experience
**Mitigation**:
- Optimize function dependencies (minimize imports)
- Consider Cloud Run for better performance
- Implement request queuing for non-critical operations
- Monitor and alert on cold start frequency

**Risk**: OpenRouter API rate limits or downtime
**Mitigation**:
- Implement request queuing and retry logic
- Cache common AI responses where possible
- Have fallback models configured
- Monitor API health and alert on failures

**Risk**: Security vulnerabilities in Firestore rules
**Mitigation**:
- Default deny-all rules
- Comprehensive security rule testing
- Regular security audits
- Principle of least privilege for all rules

### User Experience Risks

**Risk**: Slow API responses degrade user experience
**Mitigation**:
- Set performance targets (P95 < 500ms)
- Implement loading states and optimistic updates
- Use pagination to reduce initial load time
- Monitor and optimize slow queries

**Risk**: Rate limits frustrate power users
**Mitigation**:
- Clear rate limit messaging in UI
- Implement tiered rate limits (free vs paid)
- Show usage statistics to users
- Provide upgrade path for higher limits

**Risk**: Data loss from accidental deletion
**Mitigation**:
- Implement soft delete (status: 'archived') before hard delete
- Add confirmation dialogs for destructive actions
- Consider Firestore backup/export strategy
- Implement audit logging for critical operations

---

## 21. Notes for AI Agents

When updating this PRD:
1. Update phase status markers (⏳ PLANNED → 🚧 IN PROGRESS → ✅ COMPLETED) as work progresses
2. Add implementation details under "Technical Implementation Details" as code is written
3. Mark success criteria checkboxes as complete when features work
4. Add troubleshooting entries when bugs are found and fixed
5. Keep all sections current - remove outdated information
6. Use code references format: `filepath:line-number` when citing code
7. Update "Current Status" section regularly
8. When adding new API endpoints, follow the standard response format
9. When adding new Firestore collections, update both schema and indexes sections
10. Document any deviations from architectural principles with rationale

---

## 22. Current Status

**Last Updated**: [Date to be updated]
**Current Phase**: Phase 1 - Foundation Setup
**Status**: ⏳ PLANNED
**Next Steps**: 
- Initialize Firebase project
- Set up backend repository structure
- Configure authentication providers
- Create initial Cloud Functions setup
