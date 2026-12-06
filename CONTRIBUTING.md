# Contributing to Food Runs

Food Runs is a UI-first Flutter project, so most contributions are screens, widgets, and small polish fixes. There is no backend to configure — everything you see runs from `lib/`.

## Getting it running

```bash
git clone https://github.com/abodjmal2004/food-runs-flutter-ui.git
cd food-runs-flutter-ui
flutter pub get
flutter run
```

Any recent stable Flutter SDK works. If you only want to look at the layout, an emulator is enough; a physical phone is better for judging spacing and touch targets.

## Where things live

```text
lib/
├── main.dart                   # App entry point
├── main_layout.dart            # Bottom navigation shell
├── onboarding_flow.dart        # Onboarding screens
├── auth_screen.dart            # Login / register
├── set_location_screen.dart    # Delivery location
├── home_screen.dart            # Home feed
├── meal_menu_screen.dart       # Category / menu listing
├── product_details_screen.dart # Item details
├── order_details.dart          # Cart summary
├── finish_order.dart           # Checkout
├── chat_screen.dart            # Chat UI
├── profile_screen.dart         # Profile
└── Imge/, fonts/               # Bundled artwork and typefaces
```

New screens should follow the same pattern: a `StatelessWidget` or `StatefulWidget` in its own file, wired up through `main_layout.dart` or the existing navigation flow.

## Guidelines

- **Match the existing design language.** Reuse the colours, radii, and spacing already in the screens rather than inventing a new style.
- **No hard-coded device sizes.** Use `MediaQuery`, `Expanded`, `Flexible`, and `LayoutBuilder` so the layout survives small and large phones.
- **Keep assets local.** Add images under `lib/Imge/` and fonts under `lib/fonts/`, and only use artwork you have the right to redistribute.
- **Run the analyzer before pushing.** `flutter analyze` should be clean for the files you touched.

## Pull requests

- [ ] The app builds and runs (`flutter run`)
- [ ] `flutter analyze` reports no new issues
- [ ] Screenshots (before/after) included for any visual change
- [ ] README updated if a screen or flow was added
- [ ] Commit messages follow [Conventional Commits](https://www.conventionalcommits.org/) (`feat:`, `fix:`, `style:`, `docs:`)

## Code of Conduct

By participating you agree to follow the [Code of Conduct](CODE_OF_CONDUCT.md).
