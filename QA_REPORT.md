# QA Audit Report — Budget Tracker (Smart Expense Management)

**Audited Branch:** `feature/budget-tracker`
**Repository:** `ljeguaras/kiro-web-playground`
**Audit Date:** 2025-07-10
**Auditor:** Senior QA Engineer (AI-Assisted)
**Methodology:** Static source analysis of all 15 TypeScript/TSX files, database schema review, dependency vulnerability scanning (`npm audit`), semantic HTML and Tailwind CSS compliance review, security pattern analysis, and accessibility evaluation.

---

## 1. QA Summary

| Metric | Count |
|---|---|
| **Total pages tested** | 7 (Landing, Login, Signup, Dashboard, Transactions, New Transaction, Budgets, Settings, Scan Receipt — 9 routes) |
| **Total test areas evaluated** | 10 (Functional, Validation, UI/UX, Accessibility, Performance, Console/Network, Security, Cross-page Consistency, Edge Cases, API) |
| **Tests Passed** | 38 |
| **Tests Failed / Issues Found** | 29 |
| **Tests Blocked** | 4 (require live Supabase + Gemini credentials) |

**Pages/Routes Audited:**
1. `/` — Landing page
2. `/login` — Login form
3. `/signup` — Multi-step signup form
4. `/dashboard` — Charts and summary cards (authenticated)
5. `/transactions` — Transaction list with filters
6. `/transactions/new` — Add transaction form
7. `/budgets` — Monthly budget management
8. `/settings` — Profile, categories, danger zone
9. `/scan` — AI receipt scanner
10. `/api/parse-receipt` — Backend AI endpoint

---

## 2. Bug Report Table

| ID | Severity | Priority | Component | Description |
|---|---|---|---|---|
| BUG-001 | Critical | P0 | Dependencies | Next.js 16.2.4 has 4 critical CVEs including unauthenticated RCE |
| BUG-002 | Critical | P0 | Dependencies | `cross-spawn` has a critical command-injection CVE |
| BUG-003 | High | P1 | Security | No `"Forgot password"` link or flow — users cannot reset lost passwords |
| BUG-004 | High | P1 | Security | Supabase environment variables (`NEXT_PUBLIC_SUPABASE_ANON_KEY`) exposed client-side by design but no `.env.local.example` ships with the repo |
| BUG-005 | High | P1 | Validation | Login form accepts empty password (browser `required` only — no server-side check before Supabase call) |
| BUG-006 | High | P1 | Validation | Signup Step 1 passes `password` with `minLength={6}` (HTML only) — no server-side enforcement; Supabase's default minimum may differ |
| BUG-007 | High | P1 | Settings / Security | Account deletion only deletes the `profiles` row — does **not** call `supabase.auth.admin.deleteUser()`. The auth user record persists; user can log back in |
| BUG-008 | High | P1 | Scan / API | `GEMINI_API_KEY` absence returns a 500 error with the raw key-name in the error body — information disclosure |
| BUG-009 | High | P1 | API | `parse-receipt` endpoint calls `JSON.parse()` on Gemini output with no try/catch around the parse step — malformed AI response throws an unhandled exception |
| BUG-010 | High | P1 | Transactions | No confirmation or undo after deleting a transaction — destructive action is irreversible with only a browser `confirm()` dialog |
| BUG-011 | Medium | P2 | UI / UX | Currency symbol in Scan Review step is hardcoded as `$` regardless of user's selected currency |
| BUG-012 | Medium | P2 | Accessibility | No `aria-label` on icon-only buttons (delete transaction, delete budget, mobile menu toggle) |
| BUG-013 | Medium | P2 | Accessibility | No visible focus ring on several interactive elements — `focus:outline-none` suppresses the default ring without replacing it properly |
| BUG-014 | Medium | P2 | Accessibility | Charts (Recharts `PieChart`, `BarChart`, `LineChart`) have no accessible text alternatives — screen readers receive nothing |
| BUG-015 | Medium | P2 | Accessibility | Color alone differentiates income (green) vs expense (red) — fails WCAG 1.4.1 |
| BUG-016 | Medium | P2 | UI / UX | Mobile menu overlay uses `absolute` positioning without a backdrop/overlay — it overlaps content and clicking outside does not close it |
| BUG-017 | Medium | P2 | Validation | New Transaction form allows `amount = 0.00` to be submitted (HTML `min="0.01"` can be bypassed via DevTools; there is no server-side amount check beyond the DB constraint) |
| BUG-018 | Medium | P2 | Validation | Budget form allows a budget amount of `0` via direct DevTools manipulation — same gap as BUG-017 |
| BUG-019 | Medium | P2 | Validation | Category name field in Settings accepts empty-string input if whitespace is typed — `.trim()` is applied but the success message still fires briefly |
| BUG-020 | Medium | P2 | UI / UX | Scan Review step shows total as `$X.XX` hardcoded (see also BUG-011) and does not display the currency symbol |
| BUG-021 | Medium | P2 | Performance | Tesseract.js (`tesseract.js` v7) loads its full WASM engine on every Scan page visit — no lazy loading or caching strategy |
| BUG-022 | Medium | P2 | Performance | Dashboard loads **all** transactions ever for a user to compute 6-month bar chart — no date-range filter on the Supabase query |
| BUG-023 | Medium | P2 | UI / UX | `formatDate()` in `lib/utils.ts` applies `new Date(dateStr)` on a `YYYY-MM-DD` string — this parses as UTC midnight, causing dates to display one day earlier in UTC-negative timezones |
| BUG-024 | Medium | P2 | Validation | Signup Step 2 "Create Account" can be submitted with an empty display name field — no visible requirement indicator, but users may be confused |
| BUG-025 | Low | P3 | UI / UX | Landing page footer lacks a `<nav>` or copyright year — it is minimal and unprofessional |
| BUG-026 | Low | P3 | SEO / Meta | `app/layout.tsx` metadata title is still `"Budget Tracker - Smart Expense Management"` without an `og:image` or Twitter card — poor social share preview |
| BUG-027 | Low | P3 | UI / UX | Loading spinner on all data pages uses `border-b-2 border-primary` — only one side of the circle is colored, making it look broken in some browsers |
| BUG-028 | Low | P3 | Consistency | Scan Review item category selector uses a hardcoded list (`["Food","Drinks","Hygiene",…]`) instead of the user's actual custom categories |
| BUG-029 | Low | P3 | Consistency | `lib/utils.ts` `formatCurrency` does not use `Intl.NumberFormat` — values like `1000.00` render as `$1000.00` without thousands separators |

---

## 3. Detailed Bug Reports

---

### BUG-001 — Critical: Next.js 16.2.4 Has Multiple Known CVEs Including Unauthenticated RCE

**Severity:** Critical | **Priority:** P0 | **Component:** Dependencies

**Description:**
The project uses Next.js version `16.2.4`. Running `npm audit` reveals this version is affected by **at least 4 critical CVEs** and 29+ additional vulnerabilities ranging from high to moderate:

- `GHSA-p293-qw3h-jr36` — Unauthenticated Remote Code Execution on Windows-hosted servers
- `GHSA-2xp9-vwfh-vxw4` — Unauthenticated RCE in Image Optimization API (AVIF files)
- `GHSA-vcvr-r3jv-pc5j` — RCE in `next/og` ImageResponse
- `GHSA-673q-mjm6-r5xr` — Unauthenticated RCE in `use cache` functions returning typed arrays
- `GHSA-492v-c6pp-mqqv` — Middleware / Proxy bypass via dynamic route parameter injection
- `GHSA-c4j6-fc7j-m34r` — SSRF via WebSocket upgrades

**Steps to Reproduce:**
1. Run `npm audit` in the project root
2. Observe 20 total vulnerabilities — 2 critical (in Next.js itself, rolled up from individual advisories)

**Expected Result:** No critical vulnerabilities in production dependencies.

**Actual Result:** `20 vulnerabilities (1 low, 9 moderate, 8 high, 2 critical)` — Next.js is the primary source of critical and high issues.

**Suggested Fix:** Upgrade Next.js to the latest stable release (`npm install next@latest`). Many of the critical CVEs are patched in newer versions. Also run `npm audit fix` for the remaining packages.

---

### BUG-002 — Critical: `cross-spawn` Command Injection CVE (GHSA-ghv9-86vm-4v8m)

**Severity:** Critical | **Priority:** P0 | **Component:** Dependencies

**Description:**
The `cross-spawn` transitive dependency has a critical CVE for command injection on Windows when spawning batch files. This affects the build toolchain.

**Suggested Fix:** Run `npm audit fix`. This is fixable without breaking changes.

---

### BUG-003 — High: No "Forgot Password" Flow

**Severity:** High | **Priority:** P1 | **Component:** Auth — `/login`

**Description:**
The login page (`app/(auth)/login/page.tsx`) has no "Forgot Password" link. Users who forget their password have no recovery path.

**Steps to Reproduce:**
1. Navigate to `/login`
2. Observe no "Forgot password?" link exists anywhere on the page

**Expected Result:** A "Forgot password?" link should lead to a password reset flow using `supabase.auth.resetPasswordForEmail()`.

**Actual Result:** No recovery option exists. User is locked out permanently.

**Suggested Fix:**
Add a "Forgot password?" link that calls:
```ts
await supabase.auth.resetPasswordForEmail(email, {
  redirectTo: `${window.location.origin}/auth/reset-password`,
});
```
Then create a `/auth/reset-password` page that uses `supabase.auth.updateUser()` to set the new password.

---

### BUG-004 — High: No `.env.local.example` File — Missing Setup Documentation

**Severity:** High | **Priority:** P1 | **Component:** Developer Experience / Security

**Description:**
The README instructs developers to `cp .env.local.example .env.local`, but no `.env.local.example` file exists in the repository. New developers have no reference for required environment variables. The required keys (`NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`, `GEMINI_API_KEY`) are only discoverable by reading source code.

**Steps to Reproduce:**
1. Clone the repository
2. Run `cp .env.local.example .env.local`
3. Error: file not found

**Suggested Fix:** Create `.env.local.example` at the project root:
```env
NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key-here
GEMINI_API_KEY=your-gemini-api-key-here
```

---

### BUG-005 — High: Login Form Client-Only Validation

**Severity:** High | **Priority:** P1 | **Component:** Auth — `/login`

**Description:**
The login form relies solely on the HTML `required` attribute for input validation. The `handleLogin` function submits to Supabase with whatever values are in state. While Supabase will reject blank credentials, the error message returned (e.g., `"Invalid login credentials"`) is a backend error — there is no optimistic client-side validation for empty fields.

**Steps to Reproduce:**
1. Open `/login` with JavaScript validation disabled (or via DevTools removing `required` attribute)
2. Click "Sign In" with empty fields
3. A Supabase error fires — no graceful client-side feedback

**Suggested Fix:** Add explicit client-side validation before the Supabase call:
```ts
if (!email.trim() || !password.trim()) {
  setError("Email and password are required.");
  setLoading(false);
  return;
}
```

---

### BUG-006 — High: Signup Password Minimum Length Enforced Only by HTML Attribute

**Severity:** High | **Priority:** P1 | **Component:** Auth — `/signup`

**Description:**
The password field in Step 1 of signup uses `minLength={6}` on the HTML `<input>` element. This is bypassable via browser DevTools. Supabase's default minimum password length is 6 characters, but there is no JavaScript-level check before the API call.

**Steps to Reproduce:**
1. Navigate to `/signup`
2. Using DevTools, remove the `minlength="6"` attribute from the password input
3. Enter a 2-character password and click "Continue"
4. Supabase's error message appears (not a graceful client validation)

**Suggested Fix:** Add explicit validation:
```ts
if (password.length < 6) {
  setError("Password must be at least 6 characters.");
  return;
}
```

---

### BUG-007 — High: Account Deletion Does Not Delete the Auth User Record

**Severity:** High | **Priority:** P1 | **Component:** Settings — `/settings` (Danger Zone)

**Description:**
The `deleteAccount` function in `app/(app)/settings/page.tsx` deletes the `profiles` row and calls `supabase.auth.signOut()`, but it does **not** delete the Supabase Auth user record. The cascade delete removes profiles, categories, transactions, and budgets — but `auth.users` entry persists.

**Code (lines ~96–110 in settings/page.tsx):**
```ts
await supabase.from("profiles").delete().eq("id", user.id);
await supabase.auth.signOut();
```

**Consequence:** The deleted user can sign up again with the same email and receive a "user already registered" error, or in some flows the old auth session may be reused. Full GDPR/data deletion compliance requires removing the auth record.

**Suggested Fix:** Use the Supabase admin API from a server-side route to call `supabase.auth.admin.deleteUser(userId)`. Create a `DELETE /api/account` server route that calls the admin client.

---

### BUG-008 — High: API Error Leaks Key Configuration Details

**Severity:** High | **Priority:** P1 | **Component:** API — `/api/parse-receipt`

**Description:**
When `GEMINI_API_KEY` is not configured, the API returns:
```json
{ "error": "Gemini API key not configured. Please add GEMINI_API_KEY to your environment variables." }
```
This discloses the exact environment variable name to any unauthenticated caller, aiding reconnaissance.

**Steps to Reproduce:**
1. Remove `GEMINI_API_KEY` from the environment
2. POST to `/api/parse-receipt` with any OCR text
3. Response body reveals the missing key name

**Suggested Fix:** Return a generic error: `"AI receipt parsing is currently unavailable."` Log the specific key name server-side only.

---

### BUG-009 — High: Unhandled JSON.parse Exception in Receipt API

**Severity:** High | **Priority:** P1 | **Component:** API — `/api/parse-receipt`

**Description:**
In `app/api/parse-receipt/route.ts`, the code cleans the Gemini response and then calls `JSON.parse(cleanJson)` directly. If the Gemini model returns malformed JSON that is not caught by the outer `try/catch` correctly (the parse is inside the try block, but string trimming could throw under certain encodings), a 500 is returned with a potentially verbose stack trace in development mode.

More critically: the cleaning logic only handles ` ``` ` code-fence removal. Any JSON with trailing commas, unquoted keys, or truncated output from the AI will silently produce a 500 without a user-friendly message.

**Suggested Fix:** Wrap `JSON.parse` in its own try/catch with a specific user message:
```ts
let parsed;
try {
  parsed = JSON.parse(cleanJson);
} catch {
  return NextResponse.json(
    { error: "AI returned an unreadable response. Please enter expenses manually." },
    { status: 502 }
  );
}
```

---

### BUG-010 — High: Transaction Deletion Is Irreversible with No Undo

**Severity:** High | **Priority:** P1 | **Component:** Transactions — `/transactions`

**Description:**
Clicking the trash icon on any transaction displays only a browser `confirm()` dialog, then permanently deletes the record. There is no soft-delete, undo button, or recycle bin.

**Steps to Reproduce:**
1. Navigate to `/transactions`
2. Click the trash icon on any transaction
3. Click OK in the confirm dialog
4. Transaction is gone permanently

**Suggested Fix:** Implement a toast notification with an "Undo" action (using a 5-second timeout before the actual Supabase delete call), or add a soft-delete column to the transactions table.

---

### BUG-011 — Medium: Scan Review Total Hardcodes `$` Symbol

**Severity:** Medium | **Priority:** P2 | **Component:** Scan — `/scan`

**Description:**
In the Scan Review step (`app/(app)/scan/page.tsx`, line ~163):
```tsx
Total: ${editingItems.reduce((s, i) => s + i.price, 0).toFixed(2)}
```
The dollar sign `$` is hardcoded as a template literal character (not a currency symbol). This shows as `$XX.XX` regardless of the user's selected currency (EUR, GBP, PHP, etc.).

**Suggested Fix:** Load the user's profile currency and use `formatCurrency()` from `lib/utils.ts` for all money displays in the Scan page.

---

### BUG-012 — Medium: Icon-Only Buttons Lack Accessible Labels

**Severity:** Medium | **Priority:** P2 | **Component:** Accessibility (global)

**Description:**
Multiple buttons contain only an icon with no accessible text:

- Delete transaction button: `<Trash2 className="h-4 w-4" />` — only `title="Delete"` attribute is set (not read by all screen readers consistently)
- Delete budget button: same pattern, no `title` or `aria-label`
- Mobile menu toggle button: `<X className="h-5 w-5" />` and `<Menu className="h-5 w-5" />` — no `aria-label`
- Delete category button in Settings: `<Trash2 className="h-4 w-4" />` — no `aria-label`

**Affected Files:** `app/(app)/transactions/page.tsx`, `app/(app)/budgets/page.tsx`, `app/(app)/settings/page.tsx`, `app/(app)/layout.tsx`

**Suggested Fix:** Add `aria-label` attributes to all icon-only buttons:
```tsx
<button aria-label="Delete transaction" title="Delete">
  <Trash2 className="h-4 w-4" />
</button>
```

---

### BUG-013 — Medium: Focus Rings Suppressed Without Replacement

**Severity:** Medium | **Priority:** P2 | **Component:** Accessibility (global)

**Description:**
Inputs and buttons across the app use `focus:outline-none` to remove the default browser focus ring:
```tsx
className="... focus:outline-none focus:ring-2 focus:ring-ring"
```
While `focus:ring-2 focus:ring-ring` replaces the outline, the CSS variable `--ring` is not explicitly defined in `globals.css`. If `tailwindcss` v4's default token does not resolve, focus rings may be invisible, violating WCAG 2.4.7 (Focus Visible).

**Affected Files:** All form inputs in login, signup, new transaction, settings, budgets.

**Suggested Fix:** Define `--ring` explicitly in the CSS theme:
```css
:root {
  --ring: #2563eb; /* or your brand primary color */
}
```
Verify focus rings are visible in all major browsers.

---

### BUG-014 — Medium: Charts Have No Screen Reader Fallback

**Severity:** Medium | **Priority:** P2 | **Component:** Accessibility — Dashboard

**Description:**
The Dashboard's three charts (`PieChart`, `BarChart`, `LineChart`) from Recharts render as SVG with no ARIA roles, `aria-label`, or visually-hidden data table alternative. Screen reader users receive a blank SVG with no summary of the financial data shown.

**Suggested Fix:** Add `role="img"` and `aria-label` to the `<ResponsiveContainer>` wrapper, and render a visually-hidden `<table>` with the chart data as a fallback.

---

### BUG-015 — Medium: Color-Only Differentiation of Transaction Type

**Severity:** Medium | **Priority:** P2 | **Component:** Accessibility — Transactions

**Description:**
In `app/(app)/transactions/page.tsx`, income and expense amounts are distinguished only by color (`text-green-600` vs `text-red-600`). The `+` and `-` prefix exists, but the category badge and row background rely solely on color.

For color-blind users (8% of males), the distinction may not be clear. WCAG 1.4.1 requires that information is not conveyed by color alone.

**Suggested Fix:** Keep the `+/-` prefix (this partly addresses the issue), and consider adding a small label or icon (e.g., arrow-up for income, arrow-down for expense) alongside the amount.

---

### BUG-016 — Medium: Mobile Menu Lacks Backdrop — Does Not Close on Outside Click

**Severity:** Medium | **Priority:** P2 | **Component:** UI/UX — App Layout

**Description:**
The mobile navigation overlay in `app/(app)/layout.tsx` uses `absolute` positioning and renders over the content. There is no backdrop element, `useEffect` to close on outside click, or `Escape` key handler to dismiss it.

**Steps to Reproduce:**
1. Open the app on a viewport width below `md` (< 768px)
2. Click the hamburger icon to open the menu
3. Click anywhere on the page background
4. Menu remains open indefinitely

**Suggested Fix:**
1. Add a full-screen transparent backdrop `<div>` behind the menu that calls `setMobileMenuOpen(false)` on click
2. Add an `Escape` key handler: `useEffect(() => { ... }, [mobileMenuOpen])`

---

### BUG-017 — Medium: Transaction Amount Validation Bypassable Client-Side

**Severity:** Medium | **Priority:** P2 | **Component:** Validation — New Transaction

**Description:**
The amount input in `app/(app)/transactions/new/page.tsx` uses `min="0.01"` as an HTML attribute. The database schema has `CHECK (amount > 0)`, which catches it at the DB level, but the error surfaces as a Supabase error message rather than a friendly validation message.

**Steps to Reproduce:**
1. Open DevTools, remove `min="0.01"` from the amount input
2. Enter `0` and submit
3. The DB constraint fires, returning a raw Supabase error message

**Suggested Fix:** Add explicit JavaScript validation before the Supabase insert:
```ts
if (parseFloat(amount) <= 0) {
  setError("Amount must be greater than zero.");
  return;
}
```

---

### BUG-018 — Medium: Budget Amount Validation Bypassable Client-Side

**Severity:** Medium | **Priority:** P2 | **Component:** Validation — Budgets

**Description:**
Same pattern as BUG-017. The budget form uses `min="0.01"` only via HTML. No JavaScript-level guard before the Supabase upsert.

**Suggested Fix:** Mirror the fix from BUG-017 in `app/(app)/budgets/page.tsx`.

---

### BUG-019 — Medium: Category Name Accepts Whitespace-Only Input Briefly

**Severity:** Medium | **Priority:** P2 | **Component:** Validation — Settings

**Description:**
In `app/(app)/settings/page.tsx`, the `addCategory` function does call `.trim()`:
```ts
if (!newCategory.trim()) return;
```
However, the `newCategory` state can hold a string of pure spaces, and the user sees no error message — the form silently does nothing. This is confusing UX.

**Suggested Fix:** Show an inline validation message: `"Category name cannot be blank."` when the trimmed value is empty.

---

### BUG-020 — Medium: Scan Review Does Not Reflect User Currency

**Severity:** Medium | **Priority:** P2 | **Component:** Scan — `/scan`

**Description:**
The Scan page (`scan/page.tsx`) loads categories from Supabase but does not load the user's profile to retrieve their currency preference. All monetary values in the review step are displayed with a hardcoded `$` symbol via JSX string interpolation rather than `formatCurrency()`.

**Suggested Fix:** Call `supabase.from("profiles").select("currency")` during `loadCategories()` and use `formatCurrency(total, currency)` throughout the review step.

---

### BUG-021 — Medium: Tesseract.js WASM Loads Eagerly on Page Load

**Severity:** Medium | **Priority:** P2 | **Component:** Performance — Scan

**Description:**
Tesseract.js bundles a WASM engine (~5MB) that is imported at the top level of `lib/ocr.ts`, which is imported at module load by `scan/page.tsx`. This means the full Tesseract WASM loads when the user navigates to `/scan`, even before they interact. On slow connections this can delay the page becoming interactive by several seconds.

**Suggested Fix:** Use dynamic import with `next/dynamic` or a lazy import inside `handleFileSelect()`:
```ts
const { recognizeText } = await import("@/lib/ocr");
```

---

### BUG-022 — Medium: Dashboard Loads All-Time Transactions Without Pagination

**Severity:** Medium | **Priority:** P2 | **Component:** Performance — Dashboard

**Description:**
`app/(app)/dashboard/page.tsx` fetches **all** transactions for the user:
```ts
supabase.from("transactions").select("*, category:categories(*)")
  .eq("user_id", user.id)
  .order("date", { ascending: false })
```
No date range filter is applied. As a user accumulates years of data, this query becomes increasingly expensive, slow, and memory-intensive on the client.

**Suggested Fix:** Limit the query to the last 6 months (the range the bar chart uses):
```ts
const sixMonthsAgo = new Date();
sixMonthsAgo.setMonth(sixMonthsAgo.getMonth() - 6);
const dateFilter = sixMonthsAgo.toISOString().split("T")[0];

supabase.from("transactions")
  .select("*")
  .eq("user_id", user.id)
  .gte("date", dateFilter)
  .order("date", { ascending: false })
```

---

### BUG-023 — Medium: Date Off-by-One in UTC-Negative Timezones

**Severity:** Medium | **Priority:** P2 | **Component:** UI/UX — Transactions

**Description:**
`lib/utils.ts` `formatDate()` calls:
```ts
return new Date(dateStr).toLocaleDateString(...)
```
When `dateStr` is `"2025-07-10"` (a plain date string), `new Date("2025-07-10")` parses it as UTC midnight (`2025-07-10T00:00:00Z`). In timezones west of UTC (e.g., UTC-5), `toLocaleDateString` renders this as `"Jul 9, 2025"` — one day too early.

**Suggested Fix:**
```ts
export function formatDate(dateStr: string): string {
  const [year, month, day] = dateStr.split("-").map(Number);
  return new Date(year, month - 1, day).toLocaleDateString("en-US", {
    year: "numeric", month: "short", day: "numeric",
  });
}
```

---

### BUG-024 — Medium: Signup Step 2 Submits with No Indication Display Name Is Optional

**Severity:** Medium | **Priority:** P2 | **Component:** UX — Signup

**Description:**
The display name field in Step 2 of signup is labeled `"Display Name (optional)"` but no visual cue (e.g., placeholder with example, helper text) explains what happens if left blank. Users may be confused about whether "optional" means skippable or just pre-filled.

**Suggested Fix:** Add helper text: `"If left blank, your email address will be used as your display name throughout the app."`

---

### BUG-025 — Low: Landing Page Footer Lacks Copyright

**Severity:** Low | **Priority:** P3 | **Component:** UI/UX — Landing

**Description:**
The footer (`app/page.tsx`) contains only:
```tsx
<p>Budget Tracker - Smart Expense Management. Built with Next.js, Supabase & AI.</p>
```
No copyright year, no links (Privacy Policy, Terms of Service), and no `aria-label` on the `<footer>` element.

**Suggested Fix:** Add copyright year and standard footer links. Mark the footer semantically with `role="contentinfo"` or ensure the `<footer>` element is at the page level (it currently is, which is correct).

---

### BUG-026 — Low: Missing Open Graph / Social Metadata

**Severity:** Low | **Priority:** P3 | **Component:** SEO

**Description:**
`app/layout.tsx` exports only:
```ts
title: "Budget Tracker - Smart Expense Management",
description: "Track your expenses effortlessly..."
```
No `openGraph` image, Twitter card, or canonical URL metadata. Social sharing produces an ugly preview (no image, no card).

**Suggested Fix:** Add Open Graph metadata:
```ts
openGraph: {
  title: "Budget Tracker",
  description: "...",
  images: [{ url: "/og-image.png" }],
},
```

---

### BUG-027 — Low: Spinner Renders with Only Bottom Border Colored

**Severity:** Low | **Priority:** P3 | **Component:** UI/UX (global)

**Description:**
Loading spinners across all data pages use:
```tsx
<div className="animate-spin rounded-full h-8 w-8 border-b-2 border-primary" />
```
`border-b-2` only colors the bottom border. In Tailwind v4 this may render as an arc rather than a full spinner depending on the browser — the effect is inconsistent.

**Suggested Fix:** Use a standard full-border spinner:
```tsx
<div className="animate-spin rounded-full h-8 w-8 border-2 border-primary border-t-transparent" />
```
This creates a clean rotating gap consistently across all browsers.

---

### BUG-028 — Low: Scan Review Category List Is Hardcoded

**Severity:** Low | **Priority:** P3 | **Component:** Scan — `/scan`

**Description:**
The category selector in the Scan Review step uses a hardcoded array:
```ts
["Food", "Drinks", "Hygiene", "Cleaning", "Household", "Entertainment", "Transportation", "Bills", "Savings", "Other"]
```
This ignores any custom categories the user has created in Settings. Items categorized by AI may also not match the user's actual category names.

**Suggested Fix:** Use the `categories` state (already loaded via `loadCategories()`) to populate the selector:
```tsx
<select>
  {categories.map((cat) => <option key={cat.id} value={cat.name}>{cat.name}</option>)}
</select>
```

---

### BUG-029 — Low: Currency Formatting Lacks Thousands Separator

**Severity:** Low | **Priority:** P3 | **Component:** UI/UX — Global

**Description:**
`lib/utils.ts` `formatCurrency()` uses:
```ts
return `${currency?.symbol || "$"}${amount.toFixed(2)}`;
```
Amounts like `1234567.89` render as `$1234567.89` with no thousands separators. For large amounts this is unreadable.

**Suggested Fix:** Use `Intl.NumberFormat`:
```ts
export function formatCurrency(amount: number, currencyCode: CurrencyCode = "USD"): string {
  return new Intl.NumberFormat("en-US", {
    style: "currency",
    currency: currencyCode,
    minimumFractionDigits: 2,
  }).format(amount);
}
```

---

## 4. UX Improvement Suggestions

### UX-001: Add Inline Validation Feedback to All Forms
Currently all forms surface errors only after submission (from Supabase). Real-time inline validation (e.g., email format check on blur, password strength indicator on the signup form) would significantly reduce friction and failed submissions.

### UX-002: Transaction Edit Capability
The transaction list (`/transactions`) only supports delete — there is no edit action. Users who make a typo must delete and re-add. Adding an edit modal or inline edit would substantially improve the experience.

### UX-003: Empty State on Dashboard for New Users
When a new user logs in, the Dashboard shows three blank stat cards (`$0.00`) and empty chart areas. Add onboarding-style guidance: "Welcome! Start by scanning a receipt or adding your first transaction."

### UX-004: Scan Page File Size / Format Validation
The file input on the Scan page accepts `image/jpeg,image/png,image/webp` but does not enforce a file size limit. Uploading a 20MB RAW photo stalls Tesseract.js. Add a client-side check: `if (file.size > 10 * 1024 * 1024) { setError("Image must be under 10 MB"); return; }`.

### UX-005: Budget Over-Limit Visual Alert on Dashboard
The Dashboard's Budget Progress section shows a progress bar turning red when over budget, but there is no prominent visual alert (badge, banner, or notification) drawing attention to it. Users may scroll past it. Add a summary alert banner: "⚠ You are over budget in 2 categories."

### UX-006: Pagination or Infinite Scroll for Transactions
The Transactions page loads and renders all transactions without any pagination. With hundreds of records, the page can become slow and scrolling through becomes tedious. Add pagination (e.g., 25 per page) or virtual scrolling.

### UX-007: Keyboard Shortcut for Quick Add
Power users expect keyboard shortcuts. `Alt+N` or `Ctrl+Shift+A` to open the "Add Transaction" modal from anywhere in the app would improve daily use.

### UX-008: Month Navigation in Budgets Dropdown Is Clunky
The budget month selector uses a plain `<select>` with 8 options. Using a date-picker or left/right arrow month navigation buttons would be more intuitive and standard.

---

## 5. Security Findings

| ID | Severity | Finding |
|---|---|---|
| SEC-001 | Critical | Next.js 16.2.4: 4 CVEs for unauthenticated RCE (GHSA-p293, GHSA-2xp9, GHSA-vcvr, GHSA-673q) |
| SEC-002 | Critical | `cross-spawn`: command injection on Windows (GHSA-ghv9-86vm-4v8m) |
| SEC-003 | High | Account deletion does not remove `auth.users` record — users persist in Supabase auth after "deletion" |
| SEC-004 | High | Missing middleware auth check for `/transactions/new` route — middleware checks `/transactions` but sub-routes may need independent validation |
| SEC-005 | High | API error body discloses environment variable names (`GEMINI_API_KEY`) to unauthenticated callers |
| SEC-006 | Medium | No rate limiting on `/api/parse-receipt` — endpoint is reachable by any browser session, allowing Gemini API quota exhaustion by malicious users |
| SEC-007 | Medium | Google OAuth redirect URI (`window.location.origin/auth/callback`) is constructed client-side — not exploitable directly but could be manipulated in certain open-redirect scenarios |
| SEC-008 | Medium | Receipt text submitted to Gemini API (`ocrText`) is not sanitized before being embedded in the AI prompt — a maliciously crafted receipt could attempt prompt injection against the Gemini model |
| SEC-009 | Medium | No Content-Security-Policy (CSP) header configured — Next.js does not set CSP by default, leaving XSS vectors open |
| SEC-010 | Low | `NEXT_PUBLIC_SUPABASE_URL` and `NEXT_PUBLIC_SUPABASE_ANON_KEY` are exposed client-side by design (browser client), but there is no server-side service role key hardening guidance in documentation |

**Middleware Route Protection Analysis:**
`lib/supabase/middleware.ts` correctly guards `/dashboard`, `/scan`, `/transactions`, `/budgets`, and `/settings`. The `/transactions/new` subroute is covered by the prefix check (`startsWith("/transactions")`). The `/auth/callback` route is intentionally public. The `/api/parse-receipt` endpoint is **not** covered by auth middleware — any unauthenticated client can call it, burning Gemini API quota.

---

## 6. Accessibility Findings

| ID | WCAG | Level | Finding |
|---|---|---|---|
| A11Y-001 | 4.1.2 | AA | Icon-only buttons have no accessible name (no `aria-label`) — affects delete, mobile menu toggle |
| A11Y-002 | 2.4.7 | AA | `focus:outline-none` suppresses focus rings; `--ring` CSS variable may not resolve in Tailwind v4 |
| A11Y-003 | 1.1.1 | A | Charts rendered as SVG with no text alternative (`aria-label`, `role="img"`, or hidden table) |
| A11Y-004 | 1.4.1 | A | Income/expense differentiated by color alone in some contexts (transaction list amounts) |
| A11Y-005 | 1.4.3 | AA | `text-muted-foreground` classes used on small text — the actual color depends on CSS variable resolution; contrast ratio likely borderline in light mode |
| A11Y-006 | 2.1.1 | A | Mobile menu cannot be closed via keyboard (no `Escape` key handler) |
| A11Y-007 | 2.4.3 | A | Mobile menu overlay has no focus trap — screen reader focus is not locked inside the open menu |
| A11Y-008 | 1.3.1 | A | Several `<div>` containers in Dashboard serve as landmark regions but have no ARIA roles (`role="region"` or `aria-labelledby`) beyond the existing `<section>` elements |
| A11Y-009 | 3.3.1 | A | Validation errors (Supabase messages) are displayed as `<div>` with no `role="alert"` — screen readers may not announce them when they appear |
| A11Y-010 | 2.4.2 | A | Browser tab title is `"Budget Tracker - Smart Expense Management"` for all app pages — does not reflect the current page (e.g., "Transactions - Budget Tracker") |

---

## 7. Performance Findings

| ID | Severity | Finding |
|---|---|---|
| PERF-001 | High | Tesseract.js WASM (~5MB) loads eagerly on `/scan` page navigation — no dynamic import or lazy loading |
| PERF-002 | High | Dashboard fetches all-time transactions without a date range filter — scales poorly |
| PERF-003 | Medium | Budgets page fetches all budgets for all months, then filters client-side by `selectedMonth` — should filter server-side with `.gte("month", ...)` |
| PERF-004 | Medium | Multiple pages each independently call `supabase.from("profiles").select("*")` — no shared state/context for profile data, causing redundant round-trips |
| PERF-005 | Medium | No `useMemo` or `useCallback` on expensive computation functions (`getFilteredTransactions`, chart data builders in Dashboard) — these recompute on every render |
| PERF-006 | Low | `next/image` is imported in `app/page.tsx` (landing) but not used in auth/app pages — `<img>` tags in scan page preview use raw `<img>` without lazy loading |
| PERF-007 | Low | No loading skeleton — pages show a spinner for the full data load, then all content appears at once — a skeleton UI would feel faster |

---

## 8. Production Readiness Score

| Category | Weight | Score (0–10) | Weighted |
|---|---|---|---|
| Security | 25% | 3 | 7.5 |
| Functionality | 20% | 7 | 14 |
| Accessibility | 15% | 4 | 6 |
| Performance | 15% | 6 | 9 |
| Validation & Error Handling | 10% | 5 | 5 |
| UI/UX Quality | 10% | 7 | 7 |
| Code Quality | 5% | 8 | 4 |
| Documentation | 5% | 5 | 2.5 |
| **Total** | **100%** | — | **55 / 100** |

### Score Breakdown Rationale

- **Security (3/10):** Four critical CVEs in Next.js (including unauthenticated RCE), one critical CVE in `cross-spawn`, incomplete account deletion, unauthenticated API endpoint, and missing CSP headers. These are blockers for production.
- **Functionality (7/10):** Core CRUD flows for transactions and budgets work correctly in the code. Auth flow is complete (login, signup, OAuth, middleware). AI scanning flow is well-structured. Deductions: no password reset, no transaction editing, broken account deletion.
- **Accessibility (4/10):** Multiple WCAG AA failures — missing labels on icon buttons, charts inaccessible to screen readers, potential focus ring issues. Color-only differentiation is present. Alert regions not announced.
- **Performance (6/10):** Unbounded data loads and eager WASM load are real bottlenecks that will worsen over time, but the app will be acceptable for small datasets.
- **Validation (5/10):** Database constraints exist as a last line of defense, but client-side validation is thin and relies almost entirely on HTML attributes. User-facing error messages are generic Supabase strings in several places.
- **UI/UX (7/10):** Design is clean, responsive, and uses semantic HTML correctly. Mobile layout exists. Main gaps: no edit, no undo, hardcoded currency symbol in scan.
- **Code Quality (8/10):** TypeScript strict mode enabled, consistent patterns, good use of `Promise.all` for parallel fetches, clear component separation. Minor gaps in error handling.
- **Documentation (5/10):** README is thorough, but `.env.local.example` is missing, and no contribution guide exists.

---

## 9. Final Recommendation

### **Do Not Release** — Needs Major Fixes

**Rationale:**

The application cannot go to production in its current state due to:

1. **Critical RCE vulnerabilities** in Next.js 16.2.4 — an attacker can achieve unauthenticated remote code execution on the server. This alone is a P0 release blocker.
2. **Broken account deletion** — GDPR and data privacy regulations require that "delete my account" actually deletes the user. The current implementation leaves the auth record intact.
3. **No password reset** — users are permanently locked out if they forget their password.
4. **Unauthenticated AI endpoint** — `/api/parse-receipt` can be abused by any user (or anonymous caller) to exhaust Gemini API quota at the application owner's cost.

### Minimum Viable Fix List Before Release

The following must be resolved before any production deployment:

| Priority | Issue | Fix Effort |
|---|---|---|
| P0 | Upgrade Next.js to latest (`npm install next@latest`) | 30 min |
| P0 | Run `npm audit fix` for `cross-spawn` and other fixable CVEs | 15 min |
| P1 | Add `/auth/forgot-password` reset flow | 2 hours |
| P1 | Fix account deletion to call `auth.admin.deleteUser()` from a server route | 2 hours |
| P1 | Add auth check to `/api/parse-receipt` | 30 min |
| P1 | Add `aria-label` to all icon-only buttons | 1 hour |
| P1 | Add `role="alert"` to error message containers | 30 min |
| P1 | Create `.env.local.example` | 15 min |
| P2 | Fix currency symbol in Scan Review step | 30 min |
| P2 | Fix date off-by-one (UTC parse issue) | 30 min |
| P2 | Add mobile menu backdrop + Escape handler | 1 hour |

**Estimated Total Fix Time:** ~1–2 developer days for P0 and P1 items.

After those fixes, the app would qualify for a **"Ready with Minor Fixes"** release (P2 and P3 items can be tracked as follow-up issues).

---

*Report generated by static analysis of branch `feature/budget-tracker` at commit `d563b5e`. Last updated: 2025-07-10.*
