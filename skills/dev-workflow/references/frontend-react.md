# React and Next.js

Framework-specific rules on top of `frontend.md`. The project's React/Next.js version and conventions win.

- Follow the Rules of Hooks; enable `eslint-plugin-react-hooks` and fix its warnings rather than silencing them.
- Effects are for synchronising with external systems (subscriptions, timers, browser APIs, non-React widgets). Derived values, event responses, and data fetching do not belong in `useEffect` ("You Might Not Need an Effect"). Every effect that subscribes or starts something returns a cleanup.
- Use React 19 primitives where the project's version has them: `useActionState` and `useFormStatus` for forms, `useOptimistic` for optimistic UI. When the React Compiler is enabled, do not add manual `useMemo`/`useCallback`/`memo`.
- TanStack Query: define query keys through a key factory per feature, and set `staleTime` deliberately.
- Next.js App Router:
  - Components are Server Components by default. Add `'use client'` only at the leaves that need state, effects, or browser APIs; pass serialisable props across the boundary.
  - Fetch data in Server Components or route loaders, close to where it is used, and in parallel (`Promise.all`) when independent.
  - Server Actions and Route Handlers are public HTTP endpoints: validate their input with a schema and check authentication and authorisation inside each one.
  - Mark server-only modules with `import 'server-only'` so secrets and DB clients cannot be imported into client code.
  - Make caching explicit for the project's Next.js version (`revalidate`, `cache`/`no-store`, `use cache`, `revalidatePath`/`revalidateTag`); do not rely on remembered defaults, which changed between versions.
  - Use `loading.tsx` and `error.tsx` per route segment, `next/image`, `next/font`, `next/link`, and the Metadata API.
  - Stream slow parts of a page behind `<Suspense>` boundaries so the shell renders first; load heavy client-only components with `next/dynamic`; load third-party scripts with `next/script` and the lightest workable `strategy` (`lazyOnload` or `afterInteractive`).
- Performance in React: wrap non-urgent updates (filtering a large list, switching tabs with heavy content) in `useTransition`, or render from `useDeferredValue`, to keep typing and clicks responsive. Split a context whose value changes often from one that rarely changes, or use a store with selectors, so one update does not re-render the whole tree.
