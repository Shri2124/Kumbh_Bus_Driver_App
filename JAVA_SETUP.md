# Install Java (Required for Android)

Your computer is missing Java (JDK), which is required to build Android apps.

## 1. Download JDK 17
Flutter works best with JDK 17.

1.  **Download this installer**: [Microsoft Build of OpenJDK 17 (msi)](https://aka.ms/download-jdk/microsoft-jdk-17-windows-x64.msi)
    *   *Alternative link if above fails*: [Adoptium Eclipse Temurin 17](https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.9%2B9/OpenJDK17U-jdk_x64_windows_hotspot_17.0.9_9.msi)

## 2. Install
1.  Run the downloaded `.msi` file.
2.  **Important**: On the "Custom Setup" screen, make sure to select **"Set JAVA_HOME variable"** (click the red 'X' icon and choose "Will be installed on local hard drive").
    *   *If you don't see this option, just click Next/Install, it often does it by default now.*

## 3. Verify
1.  Restart your terminal (close and open VS Code).
2.  Run:
    ```bash
    java -version
    ```
    You should see version 17.
3.  Then try running the app again:
    ```bash
    C:\flutter\bin\flutter run
    ```
