# Vue and Nuxt

Framework-specific rules on top of `frontend.md`. The project's Vue/Nuxt version and conventions win.

- `<script setup lang="ts">` with the Composition API; typed `defineProps`, `defineEmits`, and `defineModel` for `v-model`.
- Reusable logic goes in composables (`useXxx`) that return refs and functions.
- Reactivity: `ref` for values, `computed` for anything derived, `watch`/`watchEffect` only for side effects, with cleanup (`onWatcherCleanup` or the cleanup callback). Destructuring a `reactive` object or a store loses reactivity: use `toRefs` / `storeToRefs`.
- Never put `v-if` and `v-for` on the same element; filter in a `computed` instead. Always bind `:key` in `v-for`.
- Pinia setup stores for shared client state; keep server data in the fetching layer.
- Performance in Vue: `shallowRef`/`shallowReactive` for large data that is replaced rather than mutated deeply; `v-memo` for expensive list rows and `v-once` for static content; `defineAsyncComponent` for heavy components; `<KeepAlive>` with `max` for tabs that are expensive to rebuild.
- Nuxt:
  - Load page data with `useFetch` / `useAsyncData` (with a unique key) so it runs once on the server and is reused on hydration. Calling `$fetch` directly in `setup` fetches twice; use `$fetch` in event handlers.
  - Server routes in `server/api` validate input (`readValidatedBody`, `getValidatedQuery` with a schema) and check authorisation.
  - `runtimeConfig` keeps secrets server-only; only `runtimeConfig.public` reaches the browser.
  - Share SSR-safe state with `useState` or Pinia, never module-level `ref`s, which leak between requests.
  - Wrap browser-only components in `<ClientOnly>`; use `NuxtImg`, `NuxtLink`, `useSeoMeta`, and `NuxtErrorBoundary`.
  - Route middleware is for UX redirects; the server enforces access.
  - Performance: prefix heavy components with `Lazy` (`<LazyChart />`) so they load on use; pass `lazy: true` to `useFetch` for data that should not block navigation; set per-route rendering and caching with `routeRules` (`prerender`, `swr`, `isr`, `ssr: false`).
