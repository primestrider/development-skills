# Frontend

Defaults for web UI code: components, state, data fetching, forms, accessibility, performance, rendering, and testing. The principles apply to any framework; React/Next.js and Vue/Nuxt specifics live in `frontend-react.md` and `frontend-vue.md`. The project's design system, conventions, and framework idioms override these. General code rules live in `code-standards.md`, security rules in `security-quality.md`.

## Visual design: intentional, never AI slop

Every new screen, page, or restyle must look designed for this product, not generated. Generic output ("AI slop") is a defect, the same as a bug.

- **Use `hallmark` as the design skill** (`hallmark:hallmark` when installed as a plugin; `sloplint` lives in its `scripts/` folder, and `--render` needs `puppeteer-core` and Chrome), and follow its Floor, flow, and gates; this section only sets the routing and a fallback floor:

  | Task | What to do |
  | --- | --- |
  | New web page or screen, or a new component with real visual design (not a small presentational piece) | Run `hallmark`: its full flow, then the `sloplint --render` sweep (in a framework project, `--url http://localhost:<port>/<route>` with the dev server running). Fix every FAIL; fix or waive every REFLEX. |
  | Change to an existing UI | Not a Hallmark run: work in the project's own system, as asked. Keep hallmark's Floor in the code you touch, and run `sloplint` on the changed files as a check, fixing Floor failures you introduced without restyling the rest. |
  | Redesign or audit of an existing UI | Only when the user asks: invoke `hallmark` with the arguments `redesign <path>` or `audit <path>`. |
  | `hallmark` not installed | Use `frontend-design:frontend-design` and the floor below, and say in the hand-off that hallmark was not available. |

  Report the sweep or sloplint result (FAIL / REFLEX counts, waivers) in the hand-off.
- **Precedence:** the user's words, then the project's `DESIGN.md`/design system, then hallmark's Floor, then this section. Inside an existing product, extend its tokens, components, and patterns; the distinctive choices happen within them, not against them. Changing the design system or UI library goes through "Stop and ask before" in `SKILL.md`.
- **Ground it in the subject.** Name the product, its audience, and the screen's primary job before choosing anything. Palette, type, imagery, and layout come from that subject's world, with real content instead of lorem ipsum.
- **Plan, check, then build.** Write a compact plan (4–6 named colours, typefaces and their roles, a layout sketch, two or three principles). Compare it with what you would produce for any similar app; revise every part that reads as a default, and say what changed.
- **Avoid the generic tells** unless the brief asks for them:
  - the SaaS card kit: everything in identical rounded cards with the same soft grey shadow and decorative gradient washes;
  - template chrome: ALL-CAPS eyebrow labels over every heading, one accented word in a headline, `A · B · C` meta strings, `→` on every link, numbered `01 / 02 / 03` markers on content that is not a sequence;
  - stock palettes reached for by default: warm cream with a terracotta accent, near-black with one acid accent, purple-to-blue gradients;
  - default type everywhere (one system or Inter-style sans for everything with no type scale);
  - fade-and-slide-up on every section and hover animation on every card; use one deliberate motion moment, plus motion that responds to user actions;
  - emoji as icons and decorative illustrations that say nothing about the product.
- **Restraint.** Spend boldness in one place, keep everything around it quiet, and remove one decoration before finishing.
- **Copy is design.** Plain, specific words from the user's point of view; buttons say what happens ("Save changes", not "Submit") and keep that name through the flow; errors explain what went wrong and how to fix it.
- **Look at it.** Take screenshots of the result at mobile and desktop widths (Playwright or the browser tool when available) and critique them against the plan before handing off.

## Components

- Reuse the project's design system and existing components before creating new ones; a new component that duplicates an existing one is a bug in waiting.
- One component per file, named after what it renders. Co-locate its styles, tests, and stories.
- Keep components presentational where possible: data loading, business rules, and side effects live in hooks/composables or services the component calls.
- Prefer composition (children, slots, render props) over a growing list of boolean props. More than a handful of props, or props that only make sense together, signals a component that wants splitting.
- Props are typed and minimal; pass the data a component needs, not whole objects "just in case".
- Lists render with a stable, unique `key` from the data (never the array index when items can reorder, insert, or delete).

## State

Classify each piece of state and keep it in the matching place:

| Kind | Examples | Where it lives |
| --- | --- | --- |
| Server state | lists, records, user profile | the data-fetching cache (TanStack Query, SWR, Nuxt `useFetch`, Apollo) |
| URL state | filters, search, sort, page, selected tab | the URL query/path, so it survives reload and can be shared |
| Form state | field values, touched, errors | the form library or local component state |
| Local UI state | open/closed, hover, current step | the component |
| Global client state | theme, auth session, cart | a small store (Context, Zustand, Pinia), only when several distant components need it |

- Derive, don't duplicate: compute values from props and state during render (`computed` in Vue, plain expressions or `useMemo` in React) instead of copying them into new state and syncing.
- Never copy server data into a global store by hand; the fetching cache is the store.
- Keep global state small; most "global" state is server state or URL state in disguise.

## Data fetching

- Use the project's data-fetching layer; do not mix raw `fetch` in components with a query library.
- Type responses from the API contract (generated types or a shared schema), and parse untrusted responses at the boundary.
- Every request has the full set of UI states (below). Cancel in-flight requests when the component unmounts or inputs change (`AbortController`, the library's built-in cancellation).
- Avoid request waterfalls: start independent requests in parallel, and load route data at the route level (loaders, server components, `useAsyncData`) rather than in deeply nested components.
- After a mutation, invalidate or update the affected queries. Optimistic updates roll back on error and show what happened.
- Set cache lifetimes deliberately (`staleTime`, revalidation); the defaults often refetch more than needed.
- Debounce search-as-you-type and other rapid inputs; ignore stale responses that arrive out of order.

## UI states

Every screen and component that loads or submits data designs all of these:

- **Loading**: skeletons that match the final layout (no layout shift); spinners only for short, local actions.
- **Empty**: explains why it is empty and offers the next action.
- **Error**: a human message, a retry action, and input preserved. Never a blank screen or raw error text.
- **Success**: confirms the result (toast, inline message, navigation).
- **Disabled / pending**: buttons that submit are disabled while pending, preventing double submits.
- **Partial and offline**: some data failed, or the network dropped; show what is available and what is not.

Navigation while loading, a stale view after an error, and a late response overwriting newer input are bugs: handle them.

## Forms

- Every input has a visible `<label>` (placeholder text is not a label), the right `type`, `inputmode`, and `autocomplete` attributes.
- Validate on the client for fast feedback with the same schema the server uses when the stack allows (e.g. Zod, Valibot); the server's validation stays authoritative.
- Show field errors next to the field, linked with `aria-describedby`, and move focus to the first invalid field on submit. Map server-side field errors onto the same fields.
- Keep user input on failure (submit stays disabled while pending, as in UI states).
- Validate on blur or submit, not on every keystroke before the user has finished typing.

## Accessibility (WCAG 2.2 AA)

- Semantic HTML first: `<button>` for actions, `<a href>` for navigation, `<nav>`, `<main>`, headings in order, lists as lists, tables for tabular data. ARIA only when no native element fits, and then the full pattern from the WAI-ARIA Authoring Practices.
- Everything works with the keyboard alone, in a logical order, with a visible focus indicator that is never hidden behind sticky headers or overlays.
- Dialogs and menus trap focus while open, close on `Escape`, and return focus to the element that opened them. On client-side route changes, move focus to the new page's heading or main region.
- Text contrast at least 4.5:1 (3:1 for large text and UI components); never convey information by colour alone.
- Click and touch targets at least 24×24 CSS pixels.
- Images have meaningful `alt` text, or `alt=""` when decorative. Icon-only buttons have an accessible name.
- Announce async results (form errors, toasts, loading done) through a live region (`role="status"` / `aria-live`).
- Respect `prefers-reduced-motion`; nothing flashes more than three times per second.
- Set `lang` on the document. Support zoom to 200 % and narrow viewports without loss of content.
- Check with the linter (`eslint-plugin-jsx-a11y`, `eslint-plugin-vuejs-accessibility`), automated axe checks in tests, and one keyboard-only pass on changed screens.

## Performance

Targets: Core Web Vitals at the 75th percentile of real users — LCP ≤ 2.5 s, INP ≤ 200 ms, CLS ≤ 0.1.

### Measure first

- Profile before optimising (Lighthouse, the browser Performance panel, React Profiler, Vue DevTools), fix the measured bottleneck, then measure again.
- Collect field data from real users with the `web-vitals` library or the project's RUM; lab scores alone miss slow devices and networks.
- Guard regressions in CI when the project has a pipeline: bundle-size limits (`size-limit` or the bundler's budget) and Lighthouse CI budgets on key pages.

### Loading

- Split code by route; lazy-load heavy components that sit below the fold or behind an interaction (dialogs, editors, charts, maps).
- Keep the JavaScript budget in check: run the bundle analyser when adding a dependency, prefer small tree-shakeable libraries, import only what you use, and mark side-effect-free packages with `"sideEffects": false`.
- Target modern browsers through the project's `browserslist` so the build ships no unneeded polyfills or transpiled syntax.
- Resource hints, sparingly: `preconnect` to the one or two critical third-party origins, `preload` only for the LCP image and critical font, `fetchpriority="high"` on the LCP image. Over-hinting delays everything else.
- Load third-party scripts `async`/`defer`, after interaction, or off the main thread (Partytown); question each one, since tags are the most common cause of poor INP.
- Serve assets from a CDN with compression (brotli), HTTP/2 or HTTP/3, fingerprinted filenames, and long cache lifetimes; see `deployment.md`.

### Images and fonts

- Use the framework's image component or `srcset`/`sizes` with modern formats (AVIF/WebP) through an image CDN or build step; never ship a 3000 px image into a 300 px slot.
- Give every image `width`/`height` or `aspect-ratio`; `loading="lazy"` below the fold, never on the LCP image.
- Self-host fonts or use the framework's font tooling, subset them, use `font-display: swap` with a metric-matched fallback (`size-adjust`), and limit the number of weights.

### Layout stability

- Reserve space for images, embeds, ads, and async content (skeletons with the final dimensions).
- Never insert content above what the user is reading; place banners and toasts in overlays or reserved slots.
- Animate only `transform` and `opacity`; layout-property animations cause shifts and jank.

### Interaction and rendering

- Keep tasks on the main thread under 50 ms: break up long work (`scheduler.yield()` or `setTimeout` chunks), move heavy computation to a Web Worker, and give the user visible feedback before slow work starts.
- Batch DOM reads before writes; never alternate measuring and mutating layout in a loop (layout thrashing). Use `requestAnimationFrame` for visual updates.
- Use passive listeners for scroll and touch, and throttle or debounce expensive handlers.
- Virtualise lists and tables beyond a few hundred rows; apply `content-visibility: auto` with `contain-intrinsic-size` to long off-screen sections.
- Re-renders: fix measured problems with better state placement first (state as low as possible, split large contexts or stores, select only the slice a component needs); memoise only where profiling shows a need.
- `will-change` only on elements about to animate, removed afterwards.

### Navigation

- Prefetch likely next routes when their links enter the viewport or on hover (the framework's `Link`/`NuxtLink` does this; Speculation Rules for multi-page sites).
- Keep pages eligible for the back/forward cache: no `unload` handlers, no `Cache-Control: no-store` on pages that do not need it.
- Show the next screen's skeleton immediately on navigation rather than freezing on the old one.

### Memory

- Every subscription, listener, interval, observer, and socket opened by a component is closed on unmount.
- Bound client-side caches and stores; long-lived single-page sessions must not grow without limit. Check the heap after repeating a flow when a screen feels slower over time.

## Rendering strategy

- Static generation (SSG/ISR) for content that is the same for everyone; server rendering for personalised pages that need SEO or fast first paint; client rendering for app screens behind login.
- Avoid hydration mismatches: no `Date.now()`, random values, `window`, or locale-dependent formatting during server render; move browser-only code into effects/`onMounted` or client-only wrappers.
- Server-side module-level variables are shared across all requests and users; keep per-request state in request-scoped context.

## Styling

- Use the project's styling approach (Tailwind, CSS Modules, CSS-in-JS, UI library) and its design tokens for colour, spacing, typography, radius, and shadows; no hard-coded one-off values.
- Mobile-first responsive layouts with the project's breakpoints; container queries for components that live in different widths.
- Dark mode and theming through tokens, not duplicated styles.
- Avoid `!important` and deep selector overrides of library internals; prefer the library's theming API.
- Use logical properties (`margin-inline-start`) when the product supports right-to-left languages.

## Internationalisation

- When the project has i18n, every user-facing string goes through it, including `alt`, `aria-label`, and error messages.
- Format dates, numbers, and currency with `Intl` (or the i18n library) in the user's locale and timezone.
- Use the library's pluralisation, never string concatenation; leave room for text that grows 30–50 % in translation.

## Security in the browser

The browser is hostile territory; everything in the bundle is public. Full rules are in `security-quality.md`; frontend specifics:

- Public env prefixes (`NEXT_PUBLIC_`, `VITE_`, `NUXT_PUBLIC_`, `runtimeConfig.public`) ship to every user: never put secrets behind them.
- Prefer `HttpOnly`, `Secure`, `SameSite` cookies for session tokens over `localStorage`, which any XSS can read.
- Avoid raw HTML sinks (`dangerouslySetInnerHTML`, `v-html`) unless the content is sanitised with DOMPurify.
- Client-side route guards and hidden buttons are UX only; the server enforces every permission.
- Validate redirect targets (`?next=`) against an allowlist of internal paths.

## Errors and observability

- Wrap each route and independent section in an error boundary with a useful fallback, so one failing widget does not blank the page.
- Report unexpected errors to the project's error tracker (Sentry or similar) with release, environment, and uploaded source maps; never ship source maps publicly unless the project intends to.
- Track Core Web Vitals from real users when the project has RUM or analytics.

## Testing

- Component tests with Testing Library: query by role, label, and text the way users find elements; interact with `user-event`. Avoid querying by class names or test IDs when a role or label exists.
- Mock the network at the boundary with MSW rather than mocking fetch hooks or modules.
- Cover each UI state (loading, empty, error, success) and the main interaction, not implementation details such as internal state or hook calls.
- End-to-end tests (Playwright or the project's tool) for critical user flows: sign-in, the main create/edit path, checkout.
- Include automated accessibility checks (axe) in component or e2e tests.
- Keep snapshot tests small and intentional; large DOM snapshots break on every change and catch little.

## Framework specifics

Read the one that matches the project: `frontend-react.md` (React, Next.js) or `frontend-vue.md` (Vue, Nuxt).
