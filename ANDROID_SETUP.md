# How to Run on Android (Windows)

Since the `flutter` command is not automatically working, you first need to locate or install Flutter.

## 1. Install/Locate Flutter

If you haven't installed Flutter yet:
1.  Download the **Flutter SDK** from [flutter.dev](https://docs.flutter.dev/get-started/install/windows).
2.  Extract the zip file to a location like `C:\src\flutter`.
3.  **Add to PATH**:
    *   Search for "Environment Variables" in Windows Search.
    *   Edit "System Environment Variables".
    *   Environment Variables -> Path -> Edit -> New.
    *   Add the path to `flutter\bin` (e.g., `C:\src\flutter\bin`).

## 2. Prepare Your Android Phone

1.  **Enable Developer Options**:
    *   Go to **Settings > About Phone**.
    *   Tap **Build Number** 7 times until it says "You are a developer".
2.  **Enable USB Debugging**:
    *   Go to **Settings > System > Developer Options**.
    *   Turn on **USB Debugging**.
3.  **Connect via USB**:
    *   Plug your phone into your PC.
    *   Allow the debugging authorization popup on your phone.

## 3. Run the App

Once Flutter is working in your terminal (restart your terminal if you just added it to PATH):

1.  Open this folder in VS Code or Terminal.
2.  Check for devices:
    ```bash
    flutter devices
    ```
    You should see your phone listed.
3.  Run the app (using the path I found):
    ```bash
    C:\flutter\bin\flutter run
    ```

    *Tip: To fix the "command not found" error permanently, add `C:\flutter\bin` to your System Path (see Step 1).*
