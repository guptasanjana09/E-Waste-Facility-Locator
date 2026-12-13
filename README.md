# E-Waste Facility Locator

A cross-platform Flutter application to help users find authorized e-waste recycling and collection centers using Google Maps and Firebase.

## Features
- **Interactive Map**: Visualize nearby recycling facilities with custom markers.
- **GPS Integration**: Automatically detects the user's current location.
- **Facility Details**: View facility addresses, contact information, and accepted e-waste categories.
- **One-Tap Navigation**: Open Google Maps directly for turn-by-turn directions.
- **Search & Filter**: Search facilities by city or center name.
- **Admin Panel**: Add, update, and manage e-waste collection centers in real time.
- **Modern UI**: Built with Material 3 design principles and smooth animations.

## Tech Stack
- **Frontend**: Flutter, Dart, Material Design 3
- **Backend & Database**: Firebase (Cloud Firestore)
- **APIs & Services**: Google Maps SDK (Android & iOS), GPS / Location Services

## Project Structure
```text
lib/
├── models/     # Data models for e-waste centers
├── services/   # Cloud Firestore and GPS location logic
├── screens/    # App screens (Splash, Home, Details, Admin)
├── utils/      # App themes, colors, and constants
└── widgets/    # Reusable UI components
