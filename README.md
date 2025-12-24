# 📘 Next.js Frontend Assignment — Multi-Page Insight App

**Duration:** 2–3 days  
**Difficulty:** Intermediate → Advanced  
**Goal:** Evaluate **Next.js fundamentals, architecture thinking, and performance awareness**  
**Framework:** Next.js (Pages Router)

---

## 🧠 Assignment Overview

Build a **multi-page Insight Application** that mimics a real-world analytics product.

The app allows users to:

- Browse available metrics
- Drill into a metric on a **dedicated page**
- View multiple insights (trend, contributors, summary)
- Share and navigate via URLs
- Handle data fetching, loading states, and optimisations properly

This assignment is designed so that **using AI alone is not enough** — you must show **intentional architecture and optimisation decisions**.

---

## 🗺️ Pages to Build

### 1️⃣ `/metrics` — Metrics List Page

A page that shows all available metrics.

**Example:**
```
Revenue
Orders
Active Users
Conversion Rate
```

Each item should:

- Be clickable
- Navigate to a metric detail page

**Example URL:**
```
/metrics/revenue
```

<img width="400" alt="Screenshot 2025-12-24 at 12 48 49 PM" src="https://github.com/user-attachments/assets/1f09c57e-6bcd-45c3-aed3-d3b4d546c713" />


---

### 2️⃣ `/metrics/[metric]` — Metric Insight Page (Core Page)

This is the **main evaluation page**.

#### URL Shape (Required)

Use URL-driven state:

```
/metrics/revenue?grain=weekly&range=30
```

**Parameters:**

- `metric` → route param
- `grain` → daily | weekly | monthly
- `range` → number of days

This page should **fully rehydrate from the URL**.

---

## 🧩 Metric Insight Page — What It Contains

### 🔹 A. Insight Controls

Controls must:

- Update URL using router
- Trigger data refresh
- Be bookmark/share friendly

**Controls:**

- Time Grain selector
- Date range selector

---

### 🔹 B. Trend Insight (Chart)

Displays:

- Metric value over time
- Based on selected grain & range

Must handle:

- Loading
- Empty data
- Error state

⚠️ **Focus is not chart visuals**, but:

- Data flow
- Memoisation
- Avoiding unnecessary re-renders

---

### 🔹 C. Contributors Insight

Show top contributors for the metric.

**Examples:**

- Revenue → by country / product
- Orders → by platform
- Users → by region

**Format:**

- Stacked bar chart (your choice)

<img width="400" alt="Screenshot 2025-12-24 at 12 52 59 PM" src="https://github.com/user-attachments/assets/d5e91718-84f9-4ad8-9668-968ba95dde06" />


---

## 📦 Data Layer Requirements (Very Important)

### ❌ No Real APIs

### ✅ Mock Data with Realistic Structure

You must create a **data resolver layer**, for example:

```typescript
getMetricTrend(metric, grain, from, to)
getMetricContributors(metric, grain, from, to)
getAvailableMetrics()
```

**Rules:**

- Simulate latency (`setTimeout`)
- Simulate errors (occasionally)
- Centralise data logic

This helps us evaluate:

- Separation of concerns
- Testability
- Caching opportunities

---

## 🏗️ Architectural Expectations

You should **intentionally use App Router concepts**.

**Expected usage** (not mandatory, but encouraged):

- `layout.tsx`
- `loading.tsx`
- `error.tsx`
- Server vs Client Components (thoughtful choice)
- `searchParams` and `params`
- Memoisation (`useMemo`, `cache`, or equivalent)

---

## ⚙️ Technical Requirements

- Next.js (latest, App Router)
- TypeScript
- Functional components only
- Clean, readable code
- Styling: minimal (Tailwind / CSS / anything fine)

---

## 🚀 Optimisation Expectations (Key Signal)

You should **think about performance**, even with mock data.

**We'll evaluate:**

- Avoiding duplicate data fetching
- Smart state placement
- URL as source of truth
- Memoisation where appropriate
- Component re-render control

**You must be able to explain:**

- Why something is a Server Component vs Client Component
- Why data is fetched where it is

---

## 🤖 AI Usage Policy

You **may use AI tools**, but:

**You must be able to:**

- Explain every file
- Justify architectural decisions
- Modify flows live if asked

If the solution looks correct but has **no rationale**, it will be rejected.

---

## 📝 README Requirements (Mandatory)

Your README must include:

1. How to run the project
2. High-level architecture explanation
3. Routing & URL design explanation
4. Data flow explanation
5. Performance considerations
6. Trade-offs you made
7. What you would improve with more time

---

## 🎯 Evaluation Criteria

| Area                 | What We Evaluate         |
| -------------------- | ------------------------ |
| Next.js Fundamentals | Routing, layouts, params |
| Architecture         | Separation, scalability  |
| Performance Thinking | Memoisation, data reuse  |
| UX Thinking          | States, clarity          |
| Reasoning            | Decisions > code         |

---

## 🌟 Bonus (Optional)

- Prefetching with `<Link />`
- Simple in-memory cache
- Unit test for data resolvers
- Skeleton loaders instead of spinners

---

## 📦 Submission Instructions

- Push to GitHub
- Include complete README
- Loom walkthrough (3–4 minutes)

---

## 🧠 Final Note

This assignment is intentionally **product-like**, not tutorial-like.

**We're testing:**

> Can you design, not just code?

There is no perfect solution —  
but strong engineers make their **thinking visible**.
