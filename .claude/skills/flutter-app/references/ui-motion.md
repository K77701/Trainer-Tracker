# UI, theme and motion code

Values below are placeholders. Take colors, fonts, radii and motion level from the spec's Design identity.

## Tokens as a ThemeExtension

```dart
@immutable
class AppTokens extends ThemeExtension<AppTokens> {
  const AppTokens({
    this.space4 = 4, this.space8 = 8, this.space12 = 12, this.space16 = 16,
    this.space24 = 24, this.space32 = 32, this.space48 = 48,
    this.radiusS = 8, this.radiusM = 12, this.radiusL = 20, this.radiusXL = 28,
    this.durShort = const Duration(milliseconds: 150),
    this.durMedium = const Duration(milliseconds: 300),
    this.durLong = const Duration(milliseconds: 450),
    this.brandGradient = const LinearGradient(colors: [Color(0xFF3A5BFF), Color(0xFF8A4DFF)]),
  });

  final double space4, space8, space12, space16, space24, space32, space48;
  final double radiusS, radiusM, radiusL, radiusXL;
  final Duration durShort, durMedium, durLong;
  final Gradient brandGradient;   // brand values live ONLY here and in app_theme.dart

  @override
  AppTokens copyWith({Duration? durShort, Duration? durMedium, Duration? durLong}) => AppTokens(
        durShort: durShort ?? this.durShort,
        durMedium: durMedium ?? this.durMedium,
        durLong: durLong ?? this.durLong,
        brandGradient: brandGradient,
      );

  @override
  AppTokens lerp(AppTokens? other, double t) => this;   // tokens don't animate between themes
}

extension AppTokensX on BuildContext {
  AppTokens get tokens => Theme.of(this).extension<AppTokens>()!;
  ColorScheme get colors => Theme.of(this).colorScheme;
  TextTheme get text => Theme.of(this).textTheme;
}
```

## Theme from the spec

```dart
const _brand = Color(0xFF3A5BFF);           // from spec: primary
const _latinFont = 'Inter';                 // bundled in pubspec fonts:
const _arabicFont = 'IBMPlexSansArabic';

ThemeData buildTheme(Brightness brightness, {required bool arabic}) {
  final scheme = ColorScheme.fromSeed(
    seedColor: _brand,
    brightness: brightness,
    dynamicSchemeVariant: DynamicSchemeVariant.fidelity,   // stay close to the brand hue
  );
  final base = ThemeData(useMaterial3: true, colorScheme: scheme, brightness: brightness);
  final textTheme = base.textTheme.apply(
    fontFamily: arabic ? _arabicFont : _latinFont,
    fontFamilyFallback: [_arabicFont, _latinFont],
    bodyColor: scheme.onSurface,
    displayColor: scheme.onSurface,
  );
  const tokens = AppTokens();

  return base.copyWith(
    textTheme: textTheme,
    extensions: const [tokens],
    pageTransitionsTheme: const PageTransitionsTheme(builders: {
      TargetPlatform.android: FadeForwardsPageTransitionsBuilder(),   // or the animations package builders
      TargetPlatform.iOS: CupertinoPageTransitionsBuilder(),
    }),
    filledButtonTheme: FilledButtonThemeData(
      style: FilledButton.styleFrom(
        minimumSize: const Size(64, 48),
        shape: RoundedRectangleBorder(borderRadius: BorderRadius.circular(tokens.radiusM)),
        textStyle: textTheme.labelLarge,
      ),
    ),
    cardTheme: CardThemeData(
      elevation: 0,
      color: scheme.surfaceContainerLow,
      shape: RoundedRectangleBorder(borderRadius: BorderRadius.circular(tokens.radiusL)),
    ),
    inputDecorationTheme: InputDecorationTheme(
      filled: true,
      fillColor: scheme.surfaceContainerHighest.withValues(alpha: 0.5),
      border: OutlineInputBorder(borderRadius: BorderRadius.circular(tokens.radiusM), borderSide: BorderSide.none),
    ),
  );
}
```

Check the exact names (`CardThemeData`, `FadeForwardsPageTransitionsBuilder`) against the installed Flutter version; they are recent additions. If unavailable, use `CardTheme` / `ZoomPageTransitionsBuilder`.

## Reduced motion helper

```dart
extension MotionX on BuildContext {
  bool get reduceMotion => MediaQuery.disableAnimationsOf(this);
  Duration motion(Duration d) => reduceMotion ? Duration.zero : d;
}
```

## Implicit animation examples

```dart
// Content swap (loading -> data -> error) with a fade + slight slide
AnimatedSwitcher(
  duration: context.motion(context.tokens.durMedium),
  switchInCurve: Easing.emphasizedDecelerate,
  switchOutCurve: Easing.emphasizedAccelerate,
  transitionBuilder: (child, anim) => FadeTransition(
    opacity: anim,
    child: SlideTransition(position: Tween(begin: const Offset(0, 0.03), end: Offset.zero).animate(anim), child: child),
  ),
  child: switch (state) {
    AsyncData(:final value) when value.isEmpty => const EmptyView(key: ValueKey('empty')),
    AsyncData(:final value) => CourseList(key: const ValueKey('list'), items: value),
    AsyncError(:final error) => ErrorView(key: const ValueKey('error'), error: error),
    _ => const CourseListSkeleton(key: ValueKey('loading')),
  },
);

// Press feedback for any tappable card
class PressableScale extends StatefulWidget {
  const PressableScale({super.key, required this.child, required this.onTap});
  final Widget child;
  final VoidCallback onTap;
  @override
  State<PressableScale> createState() => _PressableScaleState();
}

class _PressableScaleState extends State<PressableScale> {
  bool _down = false;
  @override
  Widget build(BuildContext context) => GestureDetector(
        onTapDown: (_) => setState(() => _down = true),
        onTapCancel: () => setState(() => _down = false),
        onTapUp: (_) => setState(() => _down = false),
        onTap: widget.onTap,
        child: AnimatedScale(
          scale: _down && !context.reduceMotion ? 0.97 : 1,
          duration: context.tokens.durShort,
          curve: Easing.standard,
          child: widget.child,
        ),
      );
}
```

Wrap with `Semantics(button: true)` or use `InkWell` so it stays accessible.

## Staggered entrance (first screenful only)

```dart
class FadeSlideIn extends StatelessWidget {
  const FadeSlideIn({super.key, required this.index, required this.child});
  final int index;
  final Widget child;
  @override
  Widget build(BuildContext context) {
    if (context.reduceMotion || index > 8) return child;   // don't animate deep in the list
    return TweenAnimationBuilder<double>(
      tween: Tween(begin: 0, end: 1),
      duration: context.tokens.durMedium + Duration(milliseconds: 40 * index),
      curve: Easing.emphasizedDecelerate,
      builder: (_, t, c) => Opacity(opacity: t, child: Transform.translate(offset: Offset(0, 16 * (1 - t)), child: c)),
      child: child,
    );
  }
}
```

## Page transitions with go_router

```dart
GoRoute(
  path: '/courses/:id',
  pageBuilder: (context, state) => CustomTransitionPage(
    key: state.pageKey,
    child: CourseDetailScreen(id: state.pathParameters['id']!),
    transitionDuration: MediaQuery.disableAnimationsOf(context) ? Duration.zero : const Duration(milliseconds: 350),
    transitionsBuilder: (context, animation, secondary, child) =>
        SharedAxisTransition(animation: animation, secondaryAnimation: secondary,
            transitionType: SharedAxisTransitionType.horizontal, child: child),   // package:animations
  ),
),
```

## Motion catalog (pick per spec's motion level)

| Moment | Pattern | Duration |
|---|---|---|
| Tap on card/button | scale 0.97 + ripple | 100-150 ms |
| Toggle / checkbox / favorite | animated icon + small pop (scale 1 -> 1.2 -> 1) + selection haptic | 150-250 ms |
| Loading -> content | skeleton shimmer, then fade-through | 250-300 ms |
| List first load | staggered fade + 16 px slide, max ~8 items | 300 ms + 40 ms/item |
| Insert / remove item | AnimatedList size + fade | 250 ms |
| Card -> detail | OpenContainer (container transform) or Hero | 350-450 ms |
| Tab switch | fade-through | 250-300 ms |
| Step-by-step flow | shared axis horizontal (mirrors in RTL automatically) | 300-350 ms |
| Success after submit | check animation or Lottie, then navigate | 400-700 ms |
| Error on form | short horizontal shake of the field + message | 300 ms |

Rules: one primary motion per moment; don't animate everything at once; nothing loops forever on screen except loading indicators; all of it turns off with reduce motion.
