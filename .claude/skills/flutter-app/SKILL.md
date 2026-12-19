---
name: flutter-app
description: Rules for building the Flutter client of a FastAPI backend - feature-first architecture (UI, then state, then repository, then API client), Riverpod 3 state, go_router navigation and auth redirects, one dio client with a token-refresh interceptor, freezed/json models kept in sync with the API, loading/empty/error/success states, offline basics, Arabic RTL, localization and accessibility, plus UI/UX - turning the design identity from the spec (colors, fonts, mood) into one Material 3 theme and design tokens, visual hierarchy and spacing, and attractive, smooth animations and micro-interactions that respect reduced motion. Use this whenever you create or change Flutter screens, widgets, themes, navigation, state, API calls, models, animations or app setup, or the user asks to make the app look better, more modern, animated or attractive.
---

# Flutter app

When you use this skill, first write one line: `Using skill: flutter-app`.

Read `docs/spec.md` first: the screens, the permissions and especially the **Design identity** section. If the design identity is missing, ask for it (project-spec) before building screens; don't invent a brand.

If the `flutter` plugin skills are installed in this environment, they hold detailed house rules (architecture, state, routing, theming, motion, testing). Follow them where they are more specific; this skill must not contradict them. Use the latest stable Flutter/Dart and package versions from pub.dev and read each package's changelog before using an API you're unsure of.

## Architecture (feature-first, layered)

```
lib/
  main.dart / main_staging.dart / main_production.dart   # flavors: API URL, app name, Sentry env
  app.dart                      # MaterialApp.router, theme, localization
  core/                         # env config, Result/Failure types, utils
  data/api/                     # one Dio client + interceptors, generated/handwritten API client
  routing/                      # app_router.dart (one GoRouter)
  theme/                        # tokens.dart, app_theme.dart, motion.dart
  l10n/                         # app_en.arb, app_ar.arb
  features/<feature>/
    data/                       # <feature>_repository.dart, DTOs
    domain/                     # models (freezed), pure logic
    presentation/               # screens, widgets, notifiers (view models)
```

- **Direction of calls:** Widget -> Notifier (state) -> Repository -> API client. Widgets never call dio, never parse JSON, never hold business logic. Mirrors router -> service -> repository on the backend.
- Features don't import each other's internals; share through `core/` or a repository interface.
- Repositories convert `DioException`s into typed failures (sealed classes with a stable code from the API's `code` field) so the UI can show a localized message. Never show raw exception text.

## State (Riverpod 3)

- Use `Notifier` / `AsyncNotifier` (with `riverpod_generator` `@riverpod` if the project uses codegen). `StateProvider`, `StateNotifierProvider` and `ChangeNotifierProvider` are legacy in Riverpod 3; don't use them in new code.
- `ref.watch` in `build` to rebuild; `ref.read` inside callbacks. Use `select` to limit rebuilds.
- Expose async data as `AsyncValue` and render it with an exhaustive `switch` (loading / error / data), not boolean flags.
- After every `await` in a notifier, check `ref.mounted` before touching state; in widgets check `context.mounted` before using `context`.
- Riverpod 3 retries failed providers automatically; disable or configure `retry` for providers where retrying makes no sense (e.g. 401/403/validation errors).
- Repositories and the Dio client are provided through providers so tests can override them.

## Navigation (go_router)

- One `GoRouter` in `lib/routing/`, wired with `MaterialApp.router`. Path params for identity (`/courses/:id`), never pass objects through `extra` for anything that must survive a deep link or restart.
- Auth redirect: a pure `redirect` function reading auth state (exposed via a `refreshListenable`); unauthenticated -> `/login?from=...`, authenticated on `/login` -> home.
- `context.go` to switch sections, `context.push` to drill down and come back. Bottom navigation with `StatefulShellRoute` to keep each tab's stack.
- Deep links from notifications go to a route, and the screen loads its own data by id.

## Networking (dio)

- **One** `Dio` instance (provider) with `baseUrl` from the flavor, `connectTimeout`/`receiveTimeout` (e.g. 10 s / 20 s), JSON headers, `Accept-Language` from the current locale.
- Auth interceptor (`QueuedInterceptor` so parallel 401s trigger a single refresh): attach the access token; on 401, refresh once using the refresh token, retry the original request, and if refresh fails clear tokens and route to login. Never retry the refresh call itself through the same interceptor (avoid loops).
- Send an `Idempotency-Key` header on create/payment POSTs; reuse it on retry.
- Logging interceptor only in debug builds, never logging `Authorization` or bodies with passwords.
- Map errors once: timeout / no connection -> "offline" failure with retry; 401 -> session expired; 403 -> not allowed; 404 -> not found; 409 -> conflict (reload); 422 -> field errors shown on the form; 5xx -> generic error with retry.
- Tokens in `flutter_secure_storage` (see api-security).

See `references/networking.md` for the Dio client and refresh interceptor.

## Models and the API contract

- Immutable models with `freezed` + `json_serializable` (freezed 3 requires `abstract class` or `sealed class` with the generated mixin), or the project's established approach.
- Field names match the API JSON (`@JsonKey(name: 'created_at')` or `fieldRename: FieldRename.snake` in `build.yaml`). Dates parsed as UTC and shown in local time.
- Keep Dart models in sync with FastAPI schemas: prefer generating the client from the backend's OpenAPI spec, or at least update both in the same change and add a contract test. Unknown enum values must not crash the app (use a fallback value).
- Run `dart run build_runner build --delete-conflicting-outputs` after model changes; never hand-edit generated files.

## Screens: every state, every time

Every screen that loads data handles: **loading** (skeleton shaped like the content, shown after a short delay to avoid flashes), **empty** (friendly message + main action), **error** (localized message + retry), **success**, and for lists also **loading more** and **end of list**. Mutations show progress on the button, disable double submit, and confirm success (snackbar/inline) or show the error.

- Lists: `ListView.builder` / slivers, pagination wired to the API (load next page near the end), pull-to-refresh.
- Forms: `Form` + validators with localized messages, correct keyboard types and `textInputAction`, server 422 errors mapped back to fields, dispose controllers.
- Offline: show cached data if available with an "offline" banner; queue nothing silently unless the spec requires offline writes (then design sync and conflicts explicitly).

## Localization, RTL, accessibility

- All user-facing strings in ARB files via `gen-l10n` (`AppLocalizations`), Arabic and English at minimum if the spec says so. No hard-coded strings in widgets.
- RTL-safe layout: `EdgeInsetsDirectional`, `AlignmentDirectional`, `PositionedDirectional`, `start`/`end` (never `left`/`right` for layout). Directional icons (back arrows, chevrons) must mirror; non-directional ones (play, check) must not.
- Test every screen in Arabic RTL, with the largest text scale, and in dark mode. No fixed heights on text containers; let text wrap.
- Touch targets at least 48x48 dp; `Semantics` labels on icon-only buttons and images; contrast at least 4.5:1 for body text; never convey meaning by color alone.

## UI/UX and design identity

The spec's Design identity is the single source of the look. Turn it into code once, then use only tokens.

1. **Tokens first** (`lib/theme/tokens.dart`): brand colors, spacing scale (4/8-point: 4, 8, 12, 16, 24, 32, 48), radii (e.g. 8/12/20/28), elevation levels, durations and curves, from the spec.
2. **One theme** (`lib/theme/app_theme.dart`): `ThemeData(useMaterial3: true, colorScheme: ..., textTheme: ...)` for light and dark. Build the `ColorScheme` from the brand primary with `ColorScheme.fromSeed(seedColor: brand, brightness: ..., dynamicSchemeVariant: DynamicSchemeVariant.fidelity)` (fidelity keeps the hue close to the brand) and override `primary`/`secondary` only if the brand requires exact values and contrast still passes. Custom tokens go in a `ThemeExtension` read via `Theme.of(context).extension<AppTokens>()!`.
3. **Typography:** fonts from the spec, bundled as assets (works offline, includes Arabic glyphs), mapped onto Material 3 text roles (display/headline/title/body/label). Use few sizes with clear roles; Arabic usually needs a slightly larger size and line height (about 1.4-1.6) to stay readable.
4. **Component themes** (buttons, cards, inputs, chips, navigation bar, dialogs, snack bars) are set once in the theme so screens stay consistent.
5. **Never hard-code** colors, font sizes, radii or durations in widgets. `Color(0xFF...)`, `Colors.blue`, `TextStyle(fontSize: 17)` inside a screen are bugs. Use `Theme.of(context).colorScheme.primary`, `textTheme.titleMedium`, `tokens.space16`. For transparency use `color.withValues(alpha: ...)` (`withOpacity` is deprecated).

Layout and hierarchy
- Each screen has one clear primary action and one most important piece of information; size, weight, color and position make it obvious within 2 seconds.
- Consistent spacing from the scale; group related items (proximity), align to a grid, generous whitespace.
- Use Material 3 surface containers (`surfaceContainerLow` ... `High`) for depth rather than heavy shadows.
- Responsive: `LayoutBuilder`/`MediaQuery.sizeOf` with window size classes (compact < 600, medium < 840, expanded >= 840); bottom navigation on phones, `NavigationRail` on wide screens; constrain reading width on tablets/desktop.
- Apply Nielsen's heuristics: visible system status, clear exits/undo, consistent patterns, error prevention (confirm destructive actions, disable invalid submits), helpful error messages in plain language.

## Motion: animated, attractive, never in the way

Motion should explain what happened (where something came from, what changed) and make the app feel alive. Match the spec's motion level.

- **Durations and curves from tokens:** micro-interactions 100-200 ms, component changes 200-300 ms, page transitions 300-450 ms. Use Material 3 easing (`Easing.emphasizedDecelerate` for entering, `Easing.emphasizedAccelerate` for exiting, `Easing.standard` otherwise) or `Curves.easeOutCubic`.
- **Prefer implicit animations:** `AnimatedContainer`, `AnimatedOpacity`, `AnimatedSlide`, `AnimatedScale`, `AnimatedSwitcher` (with a `ValueKey`), `AnimatedCrossFade`, `TweenAnimationBuilder`, `AnimatedSize`. Use explicit `AnimationController` only for choreographed or repeating animations, and always dispose it.
- **Page transitions:** consistent across the app, set in `PageTransitionsTheme` or go_router `CustomTransitionPage`; use the `animations` package patterns (shared axis for sibling steps, fade-through for tab switches, container transform `OpenContainer` for card -> detail). `Hero` for shared images/avatars.
- **Lists:** staggered fade+slide-in for the first screenful only (not every scroll), `AnimatedList`/`SliverAnimatedList` for insert/remove, swipe actions with clear feedback.
- **Micro-interactions:** button press scale (0.97) or ripple, animated checkmarks/toggles, like/favorite pop, animated counters, skeleton shimmer while loading, success/error animations after mutations, pull-to-refresh. Add light haptics (`HapticFeedback.selectionClick`) for important confirmations on mobile.
- **Empty/success states** can use a small illustration or Lottie/Rive animation from the brand assets; keep files small.
- **Motion is decoration, not state.** The end state must be correct and reachable even with animations disabled; never wait for an animation to finish before saving data.
- **Respect reduced motion:** when `MediaQuery.disableAnimationsOf(context)` is true, use zero or near-zero durations and replace slides/scales with simple fades.
- **Performance:** animate `opacity`/`transform` rather than layout where possible, keep animated subtrees small (`RepaintBoundary` around heavy animated parts), use `const` widgets, avoid animating blur/shadows on long lists, and check for jank in profile mode (DevTools frame chart) on a mid-range Android device.

See `references/ui-motion.md` for theme, tokens and animation code.

## Release basics

- Flavors (local/staging/production) with different API URL, app name and icon so testers never hit production.
- Crash reporting (Sentry or Crashlytics) with environment and release version; scrub personal data.
- Version in `pubspec.yaml` (`x.y.z+build`), build number always increasing.

## Before you finish a Flutter change

- [ ] Widgets don't call the API; notifier -> repository -> dio
- [ ] Loading, empty, error, success (and paging) states implemented
- [ ] No hard-coded colors, sizes, strings or durations; theme + tokens + ARB used
- [ ] Works in Arabic RTL, dark mode and large text without overflow
- [ ] Animations smooth, purposeful, disabled/reduced with reduce-motion
- [ ] Token refresh, offline and 401/403/422 paths handled
- [ ] Models match the API; build_runner run
- [ ] Widget/unit tests for the notifier and key screen states (testing-quality)
