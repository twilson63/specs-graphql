# Code Review Report: specs.g8way.io

**Repository:** permaweb/specs.g8way.io  
**Reviewed:** 2026-02-18  
**Stack:** Preact, TypeScript, Tailwind/DaisyUI, Robot3, Crocks/Ramda, Arweave SDK

---

## Executive Summary

**Overall Grade: B-** (Good architecture, needs refactoring for production quality)

The codebase follows a clean architecture pattern with separation between presentation, business logic, and services. However, there are significant issues around type safety, dependency injection, and error handling that should be addressed before scaling.

**Key Strengths:**
- Clean architecture with layer separation
- Robot3 state machines for predictable UI state
- Functional programming patterns with Crocks/Ramda
- Zod runtime validation

**Key Weaknesses:**
- No dependency injection (testing nearly impossible)
- Inconsistent TypeScript usage (missing return types, `any` shortcuts)
- Poor error handling throughout
- Schema/type misalignment in DAL
- Hardcoded configuration values

---

## Detailed Findings by Layer

### 1. Business Logic (`src/lib/`) — Grade: B

| Aspect | Status | Notes |
|--------|--------|-------|
| Pure Functions | ⚠️ | Mostly pure, but inline transforms in `list()` |
| Type Safety | ❌ | Missing return types on all exported methods |
| Error Handling | ❌ | Raw strings, no structured errors, no context |
| FP Patterns | ✅ | Good Ramda/Crocks usage, monad chaining |

**Priority Fixes:**
1. Add return type annotations to `attrs.ts` and `index.ts`
2. Extract inline transforms to pure functions (parseSpecArrays)
3. Create `AppError` type with codes for structured errors
4. Fix `createTags` type: `([name, value]: [string, string])`

---

### 2. Services (`src/services/`) — Grade: C+

| Aspect | Status | Notes |
|--------|--------|-------|
| Dependency Injection | ❌ | None — all deps initialized at module level |
| Error Handling | ❌ | Mixed: some crash, some silent fail, some throw |
| Configuration | ❌ | Hardcoded process IDs and endpoints |
| Return Types | ❌ | Most functions missing return type annotations |
| Async Patterns | ⚠️ | Mixed promise chaining and async/await |

**Priority Fixes:**
1. Create `createServices()` factory function for DI
2. Add try/catch to `gql()` with meaningful error wrapping
3. Move `SPEC_PID`, `VOUCH_PID`, GraphQL endpoint to config
4. Standardize on async/await throughout
5. Add return types to all service functions

---

### 3. Components (`src/components/`) — Grade: B-

| Aspect | Status | Notes |
|--------|--------|-------|
| TypeScript | ⚠️ | 4/7 files missing prop interfaces |
| Consistency | ❌ | `class` vs `className` mixed |
| Code Quality | ⚠️ | Placeholder file (`foo.tsx`), commented blocks |
| Composition | ✅ | Good single responsibility, DaisyUI modals |

**Priority Fixes:**
1. Delete `foo.tsx` (test placeholder)
2. Standardize on `className` throughout
3. Add TypeScript interfaces to: `loading.tsx`, `sidebar.tsx`, `sidebar-related.tsx`
4. Extract duplicated SVG logo to shared component
5. Remove commented code from `item.tsx`

---

### 4. Pages (`src/pages/`) — Grade: B

| Aspect | Status | Notes |
|--------|--------|-------|
| State Machines | ✅ | Robot3 pattern, clean separation per page |
| Architecture | ✅ | index/service/types structure follows clean architecture |
| Presentation Logic | ⚠️ | Some business logic leaked into views |
| TypeScript | ⚠️ | Missing prop types on EditorComponent |
| Consistency | ❌ | `class` vs `className` mixed |

**Priority Fixes:**
1. Extract modal components from `home/index.tsx` (200+ lines)
2. Add props interface to EditorComponent
3. Standardize JSX attributes to `className`
4. Extract business logic from `form/index.tsx` to service

---

### 5. Data Access (`src/dal/`) — Grade: C

| Aspect | Status | Notes |
|--------|--------|-------|
| Schema Accuracy | ❌ | `AoSpecSchema` types don't match TypeScript interfaces |
| Completion | ❌ | Stamp schemas incomplete (TODO comments) |
| Type Safety | ❌ | `z.any()` shortcuts lose type safety |
| Integration | ✅ | Good `z.function().implement()` pattern |

**Priority Fixes:**
1. Align `AoSpecSchema` with TypeScript interfaces:
   - `Authors: string[]` (not `z.string()`)
   - `Topics: string[]` (not `z.string()`)
   - `BlockHeight: number` (not `z.string()`)
   - `Timestamp: number` (not `z.string()`)
2. Complete `stampCountsSchema`, `stampSchema`, `stampCountSchema`
3. Replace `z.any()` with proper return types

---

## Architecture Diagram

```
┌─────────────────────────────────────────────────────────────┐
│                     PRESENTATION LAYER                      │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐ │
│  │   pages/    │  │ components/ │  │      App.tsx        │ │
│  │  (views)    │  │    (UI)      │  │   (router/Tinro)    │ │
│  └──────┬──────┘  └─────────────┘  └─────────────────────┘ │
│         │ Robot3 state machines                               │
├─────────┼───────────────────────────────────────────────────┤
│         ▼        APPLICATION LAYER                           │
│  ┌─────────────┐                                            │
│  │    lib/     │  ← Business logic (pure functions)         │
│  │  (logic)    │  ← Crocks/Ramda, hyper-async               │
│  └──────┬──────┘                                            │
│         │ init(services) - dependency injection             │
├─────────┼───────────────────────────────────────────────────┤
│         ▼        SERVICES LAYER                              │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐ │
│  │  arweave.ts │  │   ao.ts     │  │  stamps.ts/wallet.ts│ │
│  │ (graphql)   │  │ (process)   │  │  (integrations)     │ │
│  └──────┬──────┘  └──────┬──────┘  └──────────┬──────────┘ │
│         │                │                    │            │
├─────────┼────────────────┼────────────────────┼─────────────┤
│         ▼                ▼                    ▼             │
│        DAL LAYER          EXTERNAL            EXTERNAL      │
│  ┌─────────────┐        SERVICES             APIS          │
│  │   dal/      │  ← Zod schemas                             │
│  │  (schemas)  │  ← Type definitions                         │
│  └─────────────┘                                            │
└─────────────────────────────────────────────────────────────┘
```

---

## Recommended Refactoring Priority

### Phase 1: Critical (Security/Correctness)
1. Add error handling to `gql()` — currently crashes on network failure
2. Fix DAL schema/type misalignment — causes runtime bugs
3. Complete stamp schemas — incomplete Zod schemas

### Phase 2: High (Maintainability)
4. Implement dependency injection for services
5. Add TypeScript return types throughout
6. Create structured error types (AppError with codes)
7. Move hardcoded config to environment/config

### Phase 3: Medium (Code Quality)
8. Delete `foo.tsx` test placeholder
9. Standardize JSX attributes (`className`)
10. Add missing prop interfaces to components
11. Extract duplicated SVG logo
12. Extract modal components from pages

### Phase 4: Low (Polish)
13. Remove commented code blocks
14. Add JSDoc documentation
15. Consider splitting `ao.ts` into focused modules

---

## Files Requiring Immediate Attention

| File | Issues | Priority |
|------|--------|----------|
| `services/arweave.ts` | No error handling, missing types, hardcoded endpoint | HIGH |
| `services/ao.ts` | Hardcoded PIDs, missing types, complex vouch logic | HIGH |
| `dal/index.ts` | Schema/type mismatch, incomplete schemas | HIGH |
| `lib/index.ts` | Missing return types, inline transforms | MEDIUM |
| `pages/home/index.tsx` | Large file, inline logic, missing types | MEDIUM |
| `components/loading.tsx` | `class` attr, missing event type | LOW |
| `components/foo.tsx` | Test placeholder, should be deleted | LOW |

---

## Stats

- **Files Reviewed:** 23 files across 5 layers
- **Critical Issues:** 4
- **High Priority Issues:** 8
- **Medium Priority Issues:** 12
- **Low Priority Issues:** 6

---

*Report compiled by ribby 🐟*