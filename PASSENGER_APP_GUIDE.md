# Passenger App Development Guide (macOS)

This guide provides a step-by-step process for setting up and developing the "Kumbh Path" Passenger application on a macOS system.

## 1. System Setup
Before starting, ensure your macOS is updated and has the necessary development tools.

1.  **Install Xcode**: 
    *   Download from the Mac App Store.
    *   Open Xcode and install additional components when prompted.
    *   Run in terminal: `sudo xcode-select --install`
2.  **Install Flutter SDK**:
    *   Download the Flutter macOS bundle from [flutter.dev](https://docs.flutter.dev/get-started/install/macos).
    *   Extract it to a folder (e.g., `~/development/flutter`).
    *   Add to PATH: `export PATH="$PATH:`pwd`/flutter/bin"` in your `.zshrc` or `.bash_profile`.
3.  **Install CocoaPods**:
    *   Required for iOS/macOS plugins.
    *   Run: `sudo gem install cocoapods`
4.  **Flutter Doctor**:
    *   Run `flutter doctor` and fix any missing dependencies.

## 2. Antigravity Setup (AI Assistant)
To continue using Antigravity for agentic coding on your Mac:

1.  **Download & Install**: Download the Antigravity installer for macOS from your organization/provider's portal.
2.  **Permissions**:
    *   When prompted, grant **Full Disk Access** and **Accessibility** permissions in System Settings. This is required for the agent to read your codebase and interact with your terminal.
3.  **IDE Integration**:
    *   Open VS Code on your Mac.
    *   Install the **Antigravity Extension**.
    *   Log in using your credentials to sync with this project.
4.  **CLI Check**:
    *   Open your terminal and type `antigravity --version` to ensure the core agent is responsive.

## 2. Project Migration
Since you are switching systems, you need to transfer the code.

1.  **Clone/Copy Repository**:
    *   If using Git: `git clone <your-repo-url>`
    *   Otherwise, copy the project folder to your Mac via AirDrop or external drive.
2.  **Fetch Dependencies**:
    *   Navigate to the project directory in Terminal.
    *   Run: `flutter pub get`

## 3. Firebase Configuration (iOS)
While Android is already configured, iOS requires its own setup.

1.  **Firebase Console**:
    *   Go to your project in [Firebase Console](https://console.firebase.google.com/).
    *   Click "Add App" and select **iOS**.
    *   Enter the iOS Bundle ID (found in `ios/Runner.xcodeproj`).
2.  **Download Config**:
    *   Download `GoogleService-Info.plist`.
    *   Open `ios/Runner.xcworkspace` in Xcode.
    *   Drag the `.plist` file into the `Runner` folder in the Xcode project navigator.
3.  **Initialize**:
    *   The Firebase SDK is already in the `pubspec.yaml`, but verify the `ios/Podfile` has `platform :ios, '13.0'` (or higher).

## 4. Passenger Side Development Steps

### Step 1: Create the Entry Point
The Passenger app should likely be a separate Flutter project or a separate mode within this project. If shared:
- Create `lib/passenger_home_screen.dart`.
- Update `main.dart` or `role_selection_screen.dart` to navigate to the Passenger UI.

### Step 2: Implement Live Bus Search
*   Query the `routes` collection to list available paths.
*   Query the `buses` collection where `status == 'in_progress'` to show live buses.

### Step 3: Google Maps Integration (iOS)
*   The API Key in `AndroidManifest.xml` only works for Android.
*   Update `ios/Runner/AppDelegate.swift`:
    ```swift
    import GoogleMaps
    GMSServices.provideAPIKey("YOUR_API_KEY")
    ```
*   Update `ios/Runner/Info.plist` with required location permissions (`NSLocationWhenInUseUsageDescription`).

### Step 4: Live Tracking (Subscription)
*   Use `StreamBuilder` and `FirebaseService().getBusesStream()` (to be created) to listen for `currentLocation` updates from the Driver app.
*   Calculate ETA based on distance between Passenger location and Bus location.

### Step 5: Virtual Ticket Booking
*   Implement a "Buy Ticket" screen.
*   Generate a QR code or Transaction ID and save it to the `tickets` collection with the passenger's phone number as the key.

## 5. Running the App
1.  **iOS Simulator**: `open -a Simulator` then `flutter run`
2.  **Physical Device**: Connect Mac to iPhone, select it in Xcode/VSCode, and run.

---
**Next Goal**: Start with `lib/passenger_home_screen.dart` and implement the "Search Route" functionality.
