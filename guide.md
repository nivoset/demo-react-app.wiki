# 🎨 React + TypeScript Architecture & Best Practices Guide

> A practical guide for building scalable, maintainable, and testable React applications with TypeScript, Vite/Webpack, and modern patterns.

---

## 📘 Introduction

### Purpose & Audience

This guide is for **TypeScript React developers** who need a clean, scalable architecture, consistent code quality, and a reliable design‑to‑code workflow.

### Tools Assumed

* **Build**: Vite (preferred) or Webpack
* **Design**: Figma (or equivalent) as the source of truth
* **Runtime**: Node.js (LTS), npm/pnpm

---

## 🧩 Design‑to‑Component Workflow

### 1) Read Figma with a Builder’s Eye

✅ Identify atomic/reusable UI pieces (buttons, badges, inputs, tables, cards)
✅ Separate layout containers (grid/stack) from leaf components (form fields, cells)
✅ Note interaction states (loading/empty/error/disabled/focus)

💡 **Tip**: Treat Figma like a domain model. Names you choose here will become file/component names later.

### 2) Mark Logic vs. Pure UI

* **Pure UI (presentational)** → props in, events out; no data fetching
* **Page/View orchestration** → fetch, transform, derive, route, decide
* **Domain rules** → pure functions/classes in `logic/` (no React)
* **Global config/state** → `state/` (feature flags, user prefs, cross‑view data)

⚠️ **Warning**: Avoid sprinkling fetch/derive logic into leaf components. That causes tight coupling and test pain.

### 3) Map UI → Code

* Draft a tree: **View → Feature components → Global components**
* Assign names that match the design (e.g., `KycDecisionBadge`, `TransactionsTable`)
* Decide ownership boundaries per feature; colocate feature components with the view
* Define prop contracts and emitted events before coding

---

## 🗂 Project Structure & Architecture

```
src/
├─ api/              # API clients (fetchers, adapters, DTO mapping)
├─ components/       # Global reusable UI (pure/presentational)
├─ logic/            # Pure business rules (no React)
├─ state/            # Global stores (e.g., Zustand), feature flags, persistence
├─ views/            # Page-level composition, side effects, routing glue
│  └─ <feature>/     # Feature-specific components colocated with the view
└─ legacy/           # Wrappers for legacy/micro-frontend integrations
```

### Separation of Concerns

* **UI** = presentational components (props in, callbacks out)
* **Logic** = rules & transforms (framework-agnostic, pure)
* **Services/API** = side-effects, I/O (fetch, cache, storage)
* **Views** = orchestration & composition (where things come together)

### Naming & Organization

✅ Feature components live under `views/<feature>/components`
✅ Truly shared components live under `components/`
✅ Pure logic is framework-free under `logic/`
✅ Cross-cutting state in `state/` (e.g., feature flags)

💡 **Tip**: If you can unit test it without React, it probably belongs in `logic/`.

---

## ⚛️ React + TypeScript Best Practices

### Components & Props

```ts
// types.ts
export type KycStatus = 'approved' | 'manual_review' | 'denied'

export interface CustomerDetailsProps {
  customer: { id: string; name: string }
  status: KycStatus
  onApprove: () => void
  onHold: () => void
}

// CustomerDetailsPanel.tsx
export function CustomerDetailsPanel({ customer, status, onApprove, onHold }: CustomerDetailsProps) {
  return (
    <section aria-labelledby="customer-heading">
      <h2 id="customer-heading">{customer.name}</h2>
      <KycDecisionBadge status={status} />
      <div>
        <button onClick={onApprove}>Approve</button>
        <button onClick={onHold}>Hold</button>
      </div>
    </section>
  )
}
```

✅ Strongly type props & events
✅ Prefer union/string literal types for finite states
✅ Keep leaf components **pure**

### Smart vs Dumb (Container/Presenter)

* **Presenter**: renders UI, accepts props, emits events
* **Container/View**: fetches/derives data, invokes services, applies rules

💡 **Rule of Thumb**: If it uses React Query/Zustand/router, it’s not a pure presenter.

### Custom Hooks

```ts
// logic/kycRules.v1.ts
export function kycV1(input: { riskScore: number; country: string }) {
  if (input.riskScore >= 80) return 'denied' as const
  if (input.riskScore >= 50) return 'manual_review' as const
  return 'approved' as const
}

// logic/useKycEngine.ts
import { useFeatureFlags } from '../state/featureFlags'
import { kycV1 } from './kycRules.v1'
import { kycV2 } from './kycRules.v2'

export function useKycEngine() {
  const { kycVersion } = useFeatureFlags()
  return kycVersion === 'v2' ? kycV2 : kycV1
}
```

✅ Encapsulate rules behind hooks for ergonomic usage in views
✅ Keep the rules pure and independently testable

---

## 🧼 Code Style & Quality

### Linting & Formatting (Flat ESLint + Prettier)

```ts
// eslint.config.js
import js from '@eslint/js'
import globals from 'globals'
import reactHooks from 'eslint-plugin-react-hooks'
import reactRefresh from 'eslint-plugin-react-refresh'
import tseslint from 'typescript-eslint'
import { defineConfig, globalIgnores } from 'eslint/config'

export default defineConfig([
  globalIgnores(['dist']),
  {
    files: ['**/*.{ts,tsx}'],
    extends: [
      js.configs.recommended,
      tseslint.configs.recommended,
      reactHooks.configs['recommended-latest'],
      reactRefresh.configs.vite,
    ],
    languageOptions: {
      ecmaVersion: 2020,
      globals: globals.browser,
    },
  },
])
```

✅ Keep formatting opinionated and automatic
✅ Enable React Hooks lint rules
✅ Type-check in CI (`tsc --noEmit`)

### Types

* Prefer `type`/`interface` for public shapes
* Use discriminated unions for workflow states
* Avoid `any`; prefer `unknown` + narrowing
* Model “nullable/optional” explicitly

### Clean, Concise Code

* Derive values with `useMemo` **only** when expensive or identity affects memoized children
* Wrap handlers with `useCallback` **only** if passed to memoized children
* Extract subcomponents instead of nesting large JSX blocks

⚠️ **Warning**: Premature memoization adds noise. Measure before optimizing.

---

## ⚡️ Performance Tips

### Rendering

```ts
import { memo } from 'react'

const TransactionsTable = memo(function TransactionsTable(props: Props) {
  // renders based on props only
  return /* ... */
})
```

✅ `React.memo` to skip re-renders when props are referentially equal
✅ `useMemo` for expensive derived data; `useCallback` for stable handlers passed to memoized children

### Lazy Loading & Code Splitting

**Vite/Webpack (dynamic import)**

```ts
import { lazy, Suspense } from 'react'
const Dashboard = lazy(() => import('./views/dashboard/Dashboard'))

export function App() {
  return (
    <Suspense fallback={<Spinner/>}>
      <Dashboard />
    </Suspense>
  )
}
```

### Data Fetching & Caching (TanStack Query)

* Cache by **stable keys**
* Use **optimistic updates** with rollback on error
* Invalidate precisely on mutation settle

```ts
const queryClient = useQueryClient()

const mutation = useMutation({
  mutationFn: approveTransaction,
  onMutate: async (txId: string) => {
    await queryClient.cancelQueries({ queryKey: ['transactions'] })
    const previous = queryClient.getQueryData(['transactions'])
    queryClient.setQueryData(['transactions'], (old: Transaction[]) =>
      old?.map((t) => (t.id === txId ? { ...t, status: 'completed' } : t))
    )
    return { previous } // for rollback
  },
  onError: (_err, _vars, ctx) => {
    if (ctx?.previous) queryClient.setQueryData(['transactions'], ctx.previous)
  },
  onSettled: () => queryClient.invalidateQueries({ queryKey: ['transactions'] }),
})
```

---

## 🧪 Testing

### Recommended Stack

* **Unit**: Vitest or Jest
* **Components/Hooks**: React Testing Library
* **API**: MSW for HTTP mocking
* **Schemas**: Zod for runtime validation (mirror TS types)

### Type‑Safe, Maintainable Tests

* Test **behaviors & contracts**, not implementation details
* Favor **pure functions** in `logic/` with dense unit tests
* Use **RTL** for components: assert on screen text/roles/labels

```ts
// logic/kycRules.v1.test.ts
import { describe, expect, it } from 'vitest'
import { kycV1 } from './kycRules.v1'

describe('kycV1', () => {
  it('denies high risk', () => {
    expect(kycV1({ riskScore: 90, country: 'US' })).toBe('denied')
  })
})
```

---

## 🧰 Tooling & Deployment

### Vite Config (React + TS)

```ts
// vite.config.ts
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [react()],
  build: {
    sourcemap: true,
    target: 'es2022',
  },
})
```

### Webpack Snippet (Dynamic Import)

```js
// Code splitting via dynamic import()
const Page = React.lazy(() => import('./Page'))
```

### CI/CD Checklist

✅ `pnpm install --frozen-lockfile` (or npm ci)
✅ `tsc --noEmit` (type check)
✅ `eslint .` (lint)
✅ `vitest run --coverage` (tests)
✅ Build (`vite build` / `webpack -p`)

### Type Checking, ESLint, Prettier

* Run all three in CI
* Enforce on pre‑push via a lightweight lint-staged/husky setup (optional)

---

## 🧭 Appendix – Architectural Decision Patterns

### Put It in `logic/` When…

* It’s **pure** and deterministic (e.g., rule engines, transforms)
* You can test it without rendering React
* You might share it across views or ship versions (v1/v2)

### Put It in a `view/` When…

* It orchestrates multiple components
* It contains side-effects (querying, routing, analytics)
* It applies feature‑flag branching

### Legacy/Micro‑Frontend Integration

Wrap legacy widgets with adaptors that translate events to React callbacks:

```ts
useEffect(() => {
  const handler = (e: CustomEvent) => onCustomerSelect(e.detail)
  root.addEventListener('customer:select', handler)
  return () => root.removeEventListener('customer:select', handler)
}, [onCustomerSelect])
```

---

## ✅ Quick Reference (Cheat Sheet)

* **UI purity**: props in, events out
* **Rules**: pure functions in `logic/`
* **State**: colocate by feature; promote to global only when shared
* **Data**: TanStack Query for cache/sync; use optimistic updates w/ rollback
* **Perf**: lazy routes/components; memoize intentionally
* **DX**: strict TS, lint, format, type‑check in CI
* **Design**: name components from Figma; keep prop contracts crisp

---

## 📎 Optional Add‑Ons

* GitHub Wiki/GitBook export
* Instructor slides + live‑coding script
* Printable PDF handout (1–2 pages)
* Figma annotation template (components vs logic)
