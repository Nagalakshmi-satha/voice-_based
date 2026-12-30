# VoiceBite 🎙️🍔

An AI-powered voice-based food ordering Android application built with Kotlin, Jetpack Compose, Room Database, and Android SpeechRecognizer.

## Features

- **Voice Ordering**: Order food using natural language voice commands
- **Manual Ordering**: Browse and add items via touch
- **Smart Cart**: Persistent cart backed by Room Database
- **Checkout**: Full checkout flow with field validation
- **Order History**: View and cancel previous orders
- **Offline Support**: All data stored locally in Room Database

## Tech Stack

| Component | Technology |
|---|---|
| Language | Kotlin |
| UI | Jetpack Compose + Material 3 |
| Architecture | MVVM + Clean Architecture |
| Database | Room (SQLite) |
| Async | Coroutines + StateFlow |
| DI | Hilt |
| Navigation | Navigation Compose |
| Voice | Android SpeechRecognizer + TextToSpeech |
| Images | Coil |

## Voice Commands Supported

| Command | Example |
|---|---|
| Add item | "Add two pizzas to my cart" |
| Remove item | "Remove one burger" |
| Update quantity | "Increase pizza quantity to four" |
| Show cart | "Show my cart" |
| Get total | "What is my total?" |
| Clear cart | "Clear my cart" |
| Place order | "Place my order" |
| Cancel order | "Cancel my order" |
| Show menu | "Show menu" |

## Setup Instructions

### Prerequisites

1. Android Studio Hedgehog (2023.1.1) or later
2. Android SDK 35 (API level 35)
3. Java 21 (bundled with Android Studio)
4. Android device or emulator running API 26+

### Opening the Project

1. Clone or download the project
2. Open Android Studio
3. Click **File → Open** and select the `VoiceBite` folder
4. Wait for Gradle sync to complete (first sync downloads ~500 MB of dependencies)
5. Click **Run → Run 'app'** or press `Shift+F10`

### SDK Location

If you see "SDK location not found" error:
1. Open `local.properties`
2. Update `sdk.dir` to your Android SDK path
   - Windows default: `C\:\\Users\\YourUsername\\AppData\\Local\\Android\\Sdk`
   - macOS default: `/Users/YourUsername/Library/Android/sdk`

### Permissions

The app requires:
- `RECORD_AUDIO` — for voice ordering (requested at runtime)
- `INTERNET` — for loading food images from Unsplash CDN

### Building a Debug APK

```bash
# Windows
gradlew.bat assembleDebug

# macOS / Linux
./gradlew assembleDebug
```

The APK is generated at:
```
app/build/outputs/apk/debug/app-debug.apk
```

## Project Structure

```
app/src/main/java/com/voicebite/app/
├── data/
│   ├── database/       # Room DAOs and AppDatabase
│   ├── entity/         # Room @Entity classes
│   └── repository/     # Repository pattern implementations
├── domain/
│   ├── model/          # Domain data classes
│   ├── voice/          # Voice command parser and processor
│   └── usecase/        # (reserved for future use cases)
├── presentation/
│   ├── screens/        # Compose UI screens
│   ├── viewmodel/      # Hilt ViewModels
│   ├── components/     # Reusable Compose components
│   └── theme/          # Material 3 theme and colors
├── navigation/         # NavHost + route definitions
├── di/                 # Hilt modules
└── utils/              # Helpers: validation, pricing, constants, sample data
```

## Running Tests

```bash
# Unit tests
gradlew.bat test

# Instrumented tests (requires connected device or emulator)
gradlew.bat connectedAndroidTest
```

## Database Schema

- **foods** — menu items (foodId, foodName, category, price, imageUrl, isAvailable, rating)
- **cart** — active cart (cartId, foodId FK, quantity, subtotal) — unique per food item
- **orders** — placed orders (orderId, customerName, phoneNumber, totalAmount, orderStatus)
- **order_items** — line items per order (FK → orders)
- **voice_commands** — log of voice interactions

## Edge Cases Handled

- Microphone permission denied / permanently denied
- Empty speech / recognition timeout
- Unavailable food items
- Duplicate cart entries (upsert behaviour)
- Empty cart checkout prevention
- Quantity validation (1–50)
- Double-click order prevention (Mutex lock)
- Database transaction rollback on failure
- Order ID collision detection

## APK Build Instructions

1. In Android Studio: **Build → Build Bundle(s) / APK(s) → Build APK(s)**
2. The signed debug APK location is shown in the event log
3. Click **locate** to find `app-debug.apk`
4. Transfer to device via USB and install with **Allow from unknown sources** enabled

---

Built with ❤️ using Kotlin + Jetpack Compose
