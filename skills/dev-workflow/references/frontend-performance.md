# Frontend Performance

Detail for the Performance section of `frontend.md`.

Targets: Core Web Vitals at the 75th percentile of real users — LCP ≤ 2.5 s, INP ≤ 200 ms, CLS ≤ 0.1.

## Measure first

- Profile before optimising (Lighthouse, the browser Performance panel, React Profiler, Vue DevTools), fix the measured bottleneck, then measure again.
- Collect field data from real users with the `web-vitals` library or the project's RUM; lab scores alone miss slow devices and networks.
- Guard regressions in CI when the project has a pipeline: bundle-size limits (`size-limit` or the bundler's budget) and Lighthouse CI budgets on key pages.

## Loading

- Split code by route; lazy-load heavy components that sit below the fold or behind an interaction (dialogs, editors, charts, maps).
- Keep the JavaScript budget in check: run the bundle analyser when adding a dependency, prefer small tree-shakeable libraries, import only what you use, and mark side-effect-free packages with `"sideEffects": false`.
- Target modern browsers through the project's `browserslist` so the build ships no unneeded polyfills or transpiled syntax.
- Resource hints, sparingly: `preconnect` to the one or two critical third-party origins, `preload` only for the LCP image and critical font, `fetchpriority="high"` on the LCP image. Over-hinting delays everything else.
- Load third-party scripts `async`/`defer`, after interaction, or off the main thread (Partytown); question each one, since tags are the most common cause of poor INP.
- Serve assets from a CDN with compression (brotli), HTTP/2 or HTTP/3, fingerprinted filenames, and long cache lifetimes; see `deployment.md`.

## Images and fonts

- Use the framework's image component or `srcset`/`sizes` with modern formats (AVIF/WebP) through an image CDN or build step; never ship a 3000 px image into a 300 px slot.
- Give every image `width`/`height` or `aspect-ratio`; `loading="lazy"` below the fold, never on the LCP image.
- Self-host fonts or use the framework's font tooling, subset them, use `font-display: swap` with a metric-matched fallback (`size-adjust`), and limit the number of weights.

## Layout stability

- Reserve space for images, embeds, ads, and async content (skeletons with the final dimensions).
- Never insert content above what the user is reading; place banners and toasts in overlays or reserved slots.
- Animate only `transform` and `opacity`; layout-property animations cause shifts and jank.

## Interaction and rendering

- Keep tasks on the main thread under 50 ms: break up long work (`scheduler.yield()` or `setTimeout` chunks), move heavy computation to a Web Worker, and give the user visible feedback before slow work starts.
- Batch DOM reads before writes; never alternate measuring and mutating layout in a loop (layout thrashing). Use `requestAnimationFrame` for visual updates.
- Use passive listeners for scroll and touch, and throttle or debounce expensive handlers.
- Virtualise lists and tables beyond a few hundred rows; apply `content-visibility: auto` with `contain-intrinsic-size` to long off-screen sections.
- Re-renders: fix measured problems with better state placement first (state as low as possible, split large contexts or stores, select only the slice a component needs); memoise only where profiling shows a need.
- `will-change` only on elements about to animate, removed afterwards.

## Navigation

- Prefetch likely next routes when their links enter the viewport or on hover (the framework's `Link`/`NuxtLink` does this; Speculation Rules for multi-page sites).
- Keep pages eligible for the back/forward cache: no `unload` handlers, no `Cache-Control: no-store` on pages that do not need it.
- Show the next screen's skeleton immediately on navigation rather than freezing on the old one.

## Memory

- Every subscription, listener, interval, observer, and socket opened by a component is closed on unmount.
- Bound client-side caches and stores; long-lived single-page sessions must not grow without limit. Check the heap after repeating a flow when a screen feels slower over time.
