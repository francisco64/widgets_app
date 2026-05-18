# Widgets App

## Overview

Widgets App is a Flutter learning project that demonstrates common Material 3 UI widgets and navigation patterns. The app currently works as a small widget showcase: a home screen lists available examples, and each example opens as a separate screen through `go_router`.

The repository appears to be a work in progress. Several future screen files are scaffolded but not yet implemented or connected to the router.

## Key Features

- Home menu built with Flutter `ListView` and reusable menu item metadata.
- `go_router` navigation from the home screen to routed examples.
- Material 3 theme configuration using `ThemeData`, `ColorScheme` seeding, and a shared app theme class.
- Buttons demo screen covering elevated, filled, outlined, text, icon, disabled, and custom ink response buttons.
- Cards demo screen showing multiple Material card styles, elevations, outlines, filled surfaces, and image-backed cards.
- Multi-platform Flutter project scaffolding for Android, iOS, web, macOS, Linux, and Windows.

## Technical Approach

The app starts in `lib/main.dart` with `MaterialApp.router`, using the router configuration from `lib/config/router/app_router.dart`. The initial route is `/`, which renders `HomeScreen`.

Navigation options are defined in `lib/config/menu/menu_items.dart`. `HomeScreen` renders those items as `ListTile` rows and calls `context.push(menuItem.link)` when a user selects an example.

The shared app theme lives in `lib/config/theme/app_theme.dart`. It enables Material 3 and derives the color scheme from a seed color. The active routed examples are:

- `/buttons` -> `ButtonsScreen`
- `/cards` -> `CardsScreen`

Additional screen classes exist for animation, app tutorial, infinite scroll, progress, snackbar, and UI controls, but they currently return empty containers and are not registered in `app_router.dart`.

## Tech Stack

- Dart SDK `>=3.4.4 <4.0.0`
- Flutter
- Material 3
- `go_router` for routing
- `flutter_lints` for static analysis rules
- `flutter_test` from the Flutter SDK

## Techniques Used

- Flutter app development
- Declarative UI composition with stateless widgets
- Material 3 theming
- Route-based navigation with `go_router`
- Responsive wrapping layout with `Wrap`
- Scrollable content with `ListView.builder` and `SingleChildScrollView`
- Network images in cards using `Image.network`

## Repository Structure

```text
lib/
  main.dart                         # App entry point and MaterialApp.router setup
  config/
    menu/menu_items.dart            # Home menu metadata
    router/app_router.dart          # go_router route definitions
    theme/app_theme.dart            # Material 3 theme setup
  presentation/
    screens/
      home/home_screen.dart         # Main menu screen
      buttons/buttons_screen.dart   # Button examples
      cards/cards_screen.dart       # Card examples
      screens.dart                  # Screen exports
android/                            # Android runner project
ios/                                # iOS runner project
web/                                # Web runner assets and index
macos/ linux/ windows/              # Desktop runner projects
analysis_options.yaml               # Flutter lint configuration
pubspec.yaml                        # Flutter package metadata and dependencies
```

## Getting Started

### Prerequisites

- Flutter SDK installed and available on your `PATH`
- A supported device, emulator, simulator, browser, or desktop target configured through Flutter

Check your local Flutter setup:

```bash
flutter doctor
```

Install dependencies:

```bash
flutter pub get
```

Run the app:

```bash
flutter run
```

Run on a specific target, for example Chrome:

```bash
flutter run -d chrome
```

## Configuration

No environment variables, API keys, or local configuration files are required by the current codebase.

The cards demo loads placeholder images from `https://picsum.photos` at runtime, so that screen needs network access for image content to appear.

## Usage

1. Launch the app with `flutter run`.
2. Use the home screen menu to open the available widget examples.
3. Select "Botones" to review Material button variants.
4. Select "Tarjetas" to review Material card styles and elevations.

## Limitations

- This is a prototype or learning project rather than a production app.
- Only the Buttons and Cards examples are currently registered in the router.
- Several screen files are placeholders and do not yet render UI.
- There is no custom app state management, persistence layer, backend integration, or authentication flow in the current implementation.
- The project includes platform scaffolding, but platform-specific behavior has not been customized beyond the default Flutter runner files.
- No application tests are present in the repository at this time.

## Future Improvements

- Register and implement the placeholder screens for animation, tutorial, progress, snackbar, infinite scroll, and UI controls.
- Add focused widget tests for the home menu and routed demo screens.
- Align the folder layout with the intended project structure as the app grows.
- Add screenshots or short recordings once the UI examples are stable.
- Replace the default package description in `pubspec.yaml` when the project purpose is finalized.
