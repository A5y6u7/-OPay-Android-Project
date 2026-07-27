# OPay - Local Android Notification App

This is a complete native Android Studio project written in **Kotlin** with **Jetpack Compose** that sends real Android system notifications directly from the app.

---

## 📱 Features Included
1. **White Minimal Background**: Clean interface with title "OPay" at top.
2. **Title & Message Fields**: Outlined text input fields with placeholders.
3. **Rounded Purple Button**: "Send notification" button centered on screen.
4. **REAL Android System Notification**:
   - Triggers native OS notification via `NotificationManagerCompat`.
   - Appears directly in Android's status bar and pull-down notification panel.
   - Displays application icon, app name ("OPay"), title, message, and auto-assigned timestamp.
   - Supports **Expandable Notification (`BigTextStyle`)**.
   - Sound alert and vibration patterns enabled.
   - Works in foreground and background/minimized.
   - Requests `POST_NOTIFICATIONS` permission on Android 13+ (API 33+).
   - Creates notification channel `opay_notifications` (`IMPORTANCE_HIGH`).
   - Tapping notification re-opens the app (`PendingIntent` to `MainActivity`).
   - Generates unique notification ID each time so multiple notifications stack separately.

---

## 🛠️ How to Build APK in Android Studio

1. **Extract Zip**: Unzip this folder onto your computer.
2. **Open in Android Studio**:
   - Launch Android Studio (2024.1+ recommended).
   - Click **Open** and select the unzipped project directory.
   - Wait for Gradle sync to complete (ensure internet connection for dependencies).
3. **Build the APK**:
   - In top menu bar, click **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
   - Android Studio will compile Kotlin files and output `app-debug.apk`.
   - Click **locate** in the popup (located at `app/build/outputs/apk/debug/app-debug.apk`).
4. **Install on Your Phone**:
   - Transfer `app-debug.apk` to your Android phone via USB cable, Google Drive, or Bluetooth.
   - Open File Manager on your phone, tap `app-debug.apk`.
   - If prompted, toggle **"Allow installation from this source"**.
   - Tap **Install** and open **OPay**!

---

## 🎨 How to Customize App Name & Icon
- **App Name**: Open `app/src/main/res/values/strings.xml` and edit `<string name="app_name">OPay</string>`.
- **App Icon**: Replace image files inside `app/src/main/res/mipmap-hdpi/ic_launcher.png`, etc., or right click `res > New > Image Asset` in Android Studio to generate new icons easily.
