# CraftyBay

A simple Flutter e-commerce mobile application built with **Clean Architecture**, **BLoC / Cubit** state management, and centralized **GetIt** dependency injection.

---

## Overview

CraftyBay provides a clean, end-to-end shopping experience structured by feature with clear separation between `data`, `domain`, and `presentation` layers. Common UI components, theming, strings, assets, networking, and navigation are centralized under `lib/core/` to keep the codebase maintainable and easy to extend.

---
## Screenshots

| Craft Bay Complete Ui|
| <img src="screenshot/craftbay.jpg" alt="Splash Screen" /> |
---

## Features

- **Splash & Session Check** — Displays the brand logo and checks persisted auth state via `SharedPreferences` to route users to either the login flow or the main app.
- **Authentication** — Email & password login, user sign-up, 4-digit OTP verification with resend countdown timer, and profile completion form.
- **Home** — Branded app bar, search bar, promotional banner slider, horizontal category list, and product sections (Popular, Special, New).
- **Categories** — Full category grid with navigation to filtered category product listings.
- **Product Details & Reviews** — Image carousel, color/size selectors, quantity controls, product description, add-to-cart action bar, review listing, and review submission form.
- **Shopping Cart** — Cart item cards with quantity increment/decrement, item removal, and a live total price checkout bar.
- **Wishlist** — Saved product grid with quick wishlist add/remove actions.
- **Main Navigation** — Persistent 4-tab bottom navigation bar (`Home`, `Categories`, `Cart`, `Wishlist`) powered by `IndexedStack`.

---

## Architecture

The project follows a **feature-first Clean Architecture** layout guided by SOLID principles:

- **Presentation** (`bloc/`, `pages/`, `widgets/`) — UI screens, reusable widgets, and BLoC/Cubit state management.
- **Domain** (`entities/`, `repositories/`, `usecases/`) — Core business entities, abstract repository contracts, and single-responsibility use cases returning `Either<Failure, T>` via `fpdart`.
- **Data** (`datasources/`, `models/`, `repositories/`) — Remote API data sources, JSON models, and repository implementations using `ApiClient`.

### Project Structure

```text
lib/
├── core/
│   ├── common/
│   │   ├── cubits/        # Shared app user & bottom navigation state
│   │   ├── entities/      # Shared Product & Category entities
│   │   └── widgets/       # Reusable UI components (button, field, cards, app bar, stepper)
│   ├── constants/         # AppStrings, AppAssets, ApiUrls
│   ├── error/             # Exceptions and Failure classes
│   ├── network/           # HTTP ApiClient wrapper with token header injection
│   ├── route/             # Centralized AppRoutes & AppRouter
│   ├── secrets/           # App secrets configuration
│   ├── theme/             # AppColors (#07AEAF primary teal) & Material 3 AppTheme
│   ├── usecase/           # Base UseCase<SuccessType, Params> interface
│   └── utils/             # Form validators & snackbar helper
├── features/
│   ├── splash/            # Launch screen & auth check
│   ├── auth/              # Login, Sign Up, OTP verification & Complete Profile
│   ├── main_nav/          # Bottom navigation shell
│   ├── home/              # Home dashboard, banner slider & product sections
│   ├── category/          # Categories grid & category products
│   ├── product/           # Product details, reviews list & create review
│   ├── cart/              # Shopping cart & checkout bottom bar
│   └── wishlist/          # Saved products grid
├── init_dependencies.dart # GetIt service locator setup
└── main.dart              # App entry point & global MultiBlocProvider
```

---

## Tech Stack

| Category | Packages / Tools |
|---|---|
| Framework | Flutter (Dart SDK `^3.13.7`) |
| State Management | `flutter_bloc`, `equatable` |
| Dependency Injection | `get_it` |
| Networking | `http` (wrapped in `ApiClient`) |
| Local Storage | `shared_preferences` |
| Functional Error Handling | `fpdart` (`Either<Failure, T>`) |
| Media & UI | `flutter_svg`, `cached_network_image`, Material 3 |

---

## Getting Started

### Prerequisites

- Flutter SDK compatible with Dart `^3.13.7`
- Android Studio / VS Code with Flutter extensions
- An Android/iOS emulator or physical device

### Installation & Run

```bash
# 1. Clone the repository
git clone <repository-url>
cd ecommerceapp

# 2. Install dependencies
flutter pub get

# 3. Run the application
flutter run
```

### Static Analysis & Tests

```bash
flutter analyze
flutter test
```

---

## API Integration

All backend endpoints are centralized in [`lib/core/constants/api_urls.dart`](lib/core/constants/api_urls.dart) and accessed through [`lib/core/network/api_client.dart`](lib/core/network/api_client.dart). The client automatically attaches the saved `token` header from `SharedPreferences` to authenticated requests and maps error responses to typed exceptions/failures.

**Base URL:** `https://ecom-rs8e.onrender.com/api`

---

## App Navigation Flow

```text
Splash
 ├── Authenticated   → Main Navigation (Home | Categories | Cart | Wishlist)
 └── Unauthenticated → Login / Sign Up → OTP Verification → Complete Profile → Main Navigation

Main Navigation
 ├── Home / Categories → Category Products → Product Details → Reviews → Create Review
 ├── Cart
 └── Wishlist → Product Details
```
