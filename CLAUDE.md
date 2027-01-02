# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

- `npm run dev` — start Vite dev server on port **5175** (proxies `/api` to `https://bnpl-server.onrender.com`, see [vite.config.ts](vite.config.ts))
- `npm run build` — type-check (`tsc -b`) then Vite build
- `npm run lint` — ESLint over the repo
- `npm run preview` — serve the built bundle

There is no test runner configured.

## Architecture

Single-page React 19 + TypeScript + Vite app: the **internal admin dashboard** for the BNPL platform. Unlike the sibling merchant/buyer portal, this app serves a single `ADMIN` user class — there is no runtime role branching. What one admin can do is decided by a fine-grained **permission** map, not by their role.

### Auth ([src/App.tsx](src/App.tsx), [src/utils/apiFetch.ts](src/utils/apiFetch.ts))

The admin realm has its own cookies and verify/refresh endpoints, distinct from the BNPL realm (the backend separates the two — see the server's CLAUDE.md):

- Boot verifies **once on mount** via `GET /api/auth/verify/adminToken`, then hydrates `adminSlice` with `setAuthUser` or dispatches `logoutAdmin()`. It does *not* re-verify on route changes (the merchant/buyer app does — don't assume symmetry).
- `apiFetch` prepends `VITE_API_URL`, always sends `credentials: "include"`, and on a non-auth 401 refreshes once via `/api/auth/refresh/adminToken` (shared `refreshPromise` collapses concurrent refreshes) then retries. Route every backend call through it. Note its `isAuthCall` guard only excludes `/auth/refresh` and `/auth/login` (not logout) — keep that in mind when adding auth endpoints.

Because `apiFetch` uses the absolute `VITE_API_URL`, the Vite `/api` proxy only takes effect when `VITE_API_URL` is empty/relative.

### Permission system — the core pattern

Permissions, not roles, gate the UI. Three pieces work together:

1. **Permission keys** are defined in [src/constants/permissions.ts](src/constants/permissions.ts) as `PERMISSION_GROUPS` (e.g. `buyer.approve`, `products.create`, `roles.edit`). This list is the single source of truth and drives the role-editor checkboxes. Add new capabilities here.
2. **`accessRole`** on the auth user carries `roleName` and a `permissions` object (`{ [key]: boolean }`). The string **`"Super Admin"`** bypasses every check.
3. **Enforcement** happens two ways, both applying the same rule (`isSuperAdmin || permissions[key] === true`):
   - `PermissionRoute` in [src/App.tsx](src/App.tsx) wraps a route element; on failure it toasts and `navigate(-1)`, rendering nothing (no flash).
   - the `usePermission(key)` hook ([src/hooks/usePermission.ts](src/hooks/usePermission.ts)) for conditionally showing buttons/menu items inside a screen.

`/admin/dashboard` and `/admin/orders` are intentionally **not** permission-gated; most other routes are. When adding a gated screen, add its route under `PermissionRoute`, add the key to `PERMISSION_GROUPS`, and gate the entry-point buttons with `usePermission` so users don't reach a route they'll be bounced from.

> [src/components/ProtectedRoute.tsx](src/components/ProtectedRoute.tsx) is stale/unused — it hits a realm-less `/api/auth/verify` and redirects to a nonexistent `/login`. Auth gating lives in `App.tsx`; don't wire this component in.

### State ([src/store/](src/store/))

Redux Toolkit with **two** reducers: `admin` and `order`.

- [src/store/slices/adminSlice.ts](src/store/slices/adminSlice.ts) is a single large slice holding auth plus all admin entities (merchants, buyers, roles, users, payment plans) with their `createAsyncThunk` thunks and `select*` selectors. Orders are split into [src/store/slices/orderSlice.ts](src/store/slices/orderSlice.ts).
- Persisted with `redux-persist` under key `"admin"`, **whitelist `["authUser"]`** only, via an explicit `localStorage` adapter in [src/store/store.ts](src/store/store.ts). `FLUSH/REHYDRATE/PAUSE/PERSIST/PURGE/REGISTER` are excluded from the serializable-check middleware — leave them excluded.
- Use the typed hooks from [src/store/hooks.ts](src/store/hooks.ts) (`useAppDispatch`, `useAppSelector`).

### Screens, components, UI stack

Screens are grouped by entity under [src/screens/](src/screens/) (`Buyers`, `Merchants`, `Orders`, `PaymentPlan`, `Roles`, `Users`), each typically a Listing + Create/Edit/View set, all reached from [src/components/Sidebar.tsx](src/components/Sidebar.tsx). Shared primitives (`DataTable`, `Input`, `SelectField`, `FileInput`) live in [src/components/](src/components/).

**Order status transitions** are governed server-side by a state machine (`canTransition` / `ALLOWED_TRANSITIONS` in `bnpl-server`; see `../documentation/order-flow.txt`). The admin UI must mirror it: `Orders/EditOrderScreen.tsx` filters the status dropdown to the moves allowed from the current status and hides `ACTIVE` until `merchantConfirmed`. If the server map changes, update this duplicated map too (there is no shared contract). In the listing `DataTable`s, key cells are clickable links to the relevant view/edit screens — company registration no. and plan name go to the **view** pages, order id to the order, buyer/merchant to their view pages (styled blue + underline). Several listings build their columns via a small `makeColumns(navigate, canX)` factory so the cell can navigate and respect the same permission as the row action.

UI stack: MUI v9 + Emotion + Tailwind v4 (via `@tailwindcss/vite`), `recharts` for dashboard charts, `react-toastify` for notifications. `downloadFile` in [src/utils/downloadFile.ts](src/utils/downloadFile.ts) handles document/export downloads.
