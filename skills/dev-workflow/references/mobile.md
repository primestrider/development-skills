# Mobile

Defaults for mobile app code. Written for React Native/Expo first; the principles hold for Flutter and native apps (a short Flutter section is at the end). The project's conventions override these. React rules from `frontend-react.md` also apply to React Native; security rules are in `security-quality.md` (OWASP Mobile Top 10); versions and build numbers in `versioning.md`; staged rollouts and OTA in `deployment.md`.

## Design

Hallmark and its `sloplint` render web pages only; for native screens, follow the project's design system and the platform conventions below, and keep the visual floor from `frontend.md` (tokens, no generic AI tells).

## Expo skills

For Expo projects, load only the `expo:*` skill that matches the task, when it is installed:

| Task | Skill |
| --- | --- |
| Routes, layouts, navigation | `expo:expo-router` |
| Native-feeling UI components | `expo:expo-ui`, `expo:expo-native-ui` |
| Data fetching and caching | `expo:expo-data-fetching` |
| Animations and gestures | `expo:expo-animation` |
| Project layout | `expo:expo-project-structure` |
| Builds, store submission, OTA | `expo:eas-workflows`, `expo:eas-app-stores`, `expo:eas-update` |
| SDK upgrade | `expo:expo-upgrade` |
| Custom native code | `expo:expo-module`, `expo:expo-dev-client` |

## Platform and layout

- Respect safe areas (notches, home indicator, status bar) with the project's safe-area utilities.
- Keep inputs visible above the keyboard (`KeyboardAvoidingView` or `react-native-keyboard-controller`), and let users dismiss it.
- Support the system font size (dynamic type) without clipping: no fixed heights on text containers.
- Follow each platform's conventions: Android back button and predictive back, iOS swipe-back, native date pickers and share sheets.
- Support light and dark mode through theme tokens.
- Check every changed screen on a small phone, a large phone, and both platforms.

## Navigation and deep links

- Typed routes; one place defines the route table.
- Treat deep links, universal/app links, and notification payloads as untrusted input: validate parameters before using them.
- Auth-gated routes redirect to sign-in and return to the original target afterwards.
- Navigating twice quickly must not stack duplicate screens.

## Data, offline, and sync

- Assume the network is slow, flaky, or absent. Every screen shows cached data first and refreshes in the background.
- Keep server state in the query cache (TanStack Query or the project's layer), persisted when the app must work offline.
- Offline-first flows store data locally (SQLite, WatermelonDB; MMKV for small key-value data), queue mutations, and retry them with idempotency keys when the network returns.
- Decide the conflict rule explicitly (last write wins, server wins, or merge) and document it; never let it happen by accident.
- Show the offline state, and pending/failed sync per item where it matters.
- Avoid refetch storms when the app returns to the foreground: refetch only stale queries.

## Storage and security

- Tokens and secrets go in the platform secure store (`expo-secure-store`, Keychain, Android Keystore), never `AsyncStorage` or plain preferences.
- Everything in the bundle is public, including `EXPO_PUBLIC_*` variables (see `security-quality.md` for the full mobile list).
- Release builds log no personal data or tokens.
- Hide sensitive screens from the app switcher and screenshots where the product requires it (`FLAG_SECURE`, a privacy overlay on iOS).

## Performance

- **Measure on a release build on a low-end Android device**; development builds are many times slower and hide or invent problems. Use the React Native DevTools profiler, the Perf Monitor, or Flashlight.
- **Startup**: do the minimum before the first screen renders, defer non-critical SDK initialisation, load screens lazily, and keep the splash screen up only until the first screen is ready.
- **Lists**: `FlashList` (or `FlatList` with `keyExtractor` and `getItemLayout` for fixed heights) for anything beyond a few dozen rows; memoised row components; no heavy work inside `renderItem`.
- **Images**: `expo-image` (or an equivalent with disk caching), sized for the slot, with placeholders.
- **Animations** run on the UI thread (Reanimated worklets, native driver); animate `transform` and `opacity`; target 60/120 fps.
- **JS thread**: keep it free during interactions; move heavy work off the render path, batch state updates, and avoid re-render cascades (the React rules in `frontend-react.md`).
- **Bundle and memory**: remove unused dependencies, and release listeners, timers, and subscriptions on unmount.

## Permissions

- Ask at the moment of need, after explaining why, never all at app start.
- Handle every answer: granted, limited (photos), denied, and "don't ask again" (offer a link to Settings).
- Request the minimum set, and declare usage descriptions in the app config (iOS `Info.plist` strings, Android permissions); missing strings get the build rejected.

## Push notifications

- Ask for permission after the user has seen the value of notifications.
- Register the device token per user and device, refresh it when it changes, and remove it on sign-out.
- Keep sensitive data out of payloads; fetch details after opening.
- Handle taps from foreground, background, and killed states, routing through the same validated deep-link handler.
- Use Android notification channels per notification type.

## App lifecycle

- Refresh stale data on returning to the foreground (`AppState`); pause work in the background.
- Save drafts and in-progress input so the OS killing the app loses nothing.
- Apply OTA updates at a safe moment (next launch or an idle screen), never in the middle of a flow.

## Accessibility

- Every touchable has `accessibilityRole`, an `accessibilityLabel` when it has no visible text, and `accessibilityState` (selected, disabled, checked).
- Touch targets at least 44×44 pt on iOS and 48×48 dp on Android.
- Support dynamic type, respect reduce motion, and meet contrast ratios.
- Test changed screens with VoiceOver and TalkBack: reading order, labels, and focus after navigation.

## Forms and input

- Set `keyboardType`, `returnKeyType`, `autoComplete`/`textContentType` (for autofill and password managers), and `secureTextEntry` where needed.
- Move focus to the next field on return, and scroll the focused field into view.
- Validate as on the web: inline errors next to the field, submit disabled while pending (see `frontend.md` Forms).

## Errors and observability

- Error boundaries per screen with a recovery action.
- Report crashes and errors to the project's tracker (Sentry or similar) with source maps and native debug symbols uploaded per release.
- Watch crash-free sessions and ANR rates per release; they gate staged rollouts (`deployment.md`).

## Testing

- Component tests with React Native Testing Library, querying by role, label, and text.
- Mock the network at the boundary (MSW or the project's fetch mock).
- End-to-end tests for critical flows with Maestro or Detox (the project's choice).
- Before a release: test the release build on real devices on both platforms, including a fresh install and an upgrade from the previous version.

## Store requirements

- Apps with account creation offer in-app account deletion (App Store requirement).
- Keep privacy declarations current: iOS privacy manifest and nutrition labels, Google Play Data safety form.
- Raise minimum OS versions deliberately, as a product decision.

## Flutter

The sections above apply. Flutter equivalents: `flutter_secure_storage` for tokens; `ListView.builder` / slivers for long lists; `const` constructors and small widgets to limit rebuilds; `RepaintBoundary` for expensive painting; `Semantics` widgets for accessibility; `integration_test` or Patrol for end-to-end tests; profile in profile mode, not debug.
