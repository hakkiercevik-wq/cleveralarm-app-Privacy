# Privacy Policy

**Last updated: 28 November 2026**

## CleverAlarm App

### Overview

CleverAlarm cares about your privacy. The app’s core alarm and task features (math, memory, sequence, steps, and similar tasks) work mostly offline. The app does **not** send your personal data to **our own servers**.

The app may use third-party services for some features (for example Google AdMob, Unity Ads and InMobi mediation, Firebase Analytics/Crashlytics/Remote Config, and Google Play purchases, updates, and reviews). Those services may process **technical data** (including device or other identifiers) under their own privacy policies and may share it with Google and advertising partners (described below).

### Data Collection and Local Storage

The app does not create a user account.

The data the app uses and stores **locally on your device** (settings the app needs in order to work) includes:

- ⏰ Your alarm settings (time, days, label)
- 🔔 Sound preferences (selected ringtone or system alarm sound, volume)
- 🧮 Math question settings (number of questions, difficulty)
- 🧠 Memory task settings (for example number of pairs or cards)
- 🔁 Sequence task settings (for example number of rounds, sequence length)
- 🚶 Step task settings (for example target step count)
- 🎨 Appearance preference (dark or light theme)
- ✅ Alarm on/off states
- 🛒 “Remove ads” purchase status (purchased or restored)
- 🖼️ Alarm screen wallpaper preference (file path of the selected wallpaper, or a built-in image)
- 🖼️ Object Hunt task (selected object list)
- 📷 QR / barcode task (saved code)
- 🛡️ Shutdown protection on/off preference

All of this information is stored only on your device (for example in SharedPreferences and local files inside the app).

**Wallpaper (alarm screen background):** If you choose, the app lets you pick an image from your device and crop it. The image you select may be copied into the app’s own local storage so the app can use it, and the path of that copy is stored on your device. The app does not upload the image to the internet and does not send it to our own servers.

Notes:
- Photo and gallery access goes through the system file picker and is limited to the file you select.
- When you uninstall the app, these images in app storage are deleted as well.

**Step data (Steps task):** The app uses step information from device sensors only for the alarm-dismiss task. Step data is processed inside the app and is not sent to our own servers.

**Ringtone / system alarm sounds:**
- If you choose a **custom ringtone**, only the audio file you select is used, and it may be copied into the app’s local storage when needed.
- When you view the **system alarm sounds** list, information such as the title and URI of alarm sounds in Android’s system ringtone list is shown inside the app.

The app does not upload these audio files to the internet.

### Internet Connection

⚠️ The app may use an internet connection in these cases:

- Loading ads (Google AdMob and mediation networks, for example Unity Ads and InMobi)
- Usage measurement (Google Analytics for Firebase)
- Crash and error reporting (Firebase Crashlytics)
- Remote configuration (Firebase Remote Config)
- Purchases and purchase restore (Google Play Billing)
- In-app update check (Google Play In-App Update)
- In-app review request (Google Play In-App Review)
- Showing the in-app “Privacy Policy” page from GitHub (WebView)

⚠️ The “Privacy Policy” page shows a document hosted on GitHub inside the app (WebView). When you open that page, hosting and infrastructure providers (for example GitHub) may process some technical data (for example IP address, device information, and request time) in ordinary web server logs.

✅ Your alarm settings do not need the internet and work offline.

✅ The app does not send personal data to our own servers.

### Third-Party Services

The app may use the following third-party services:

- ✅ **Google AdMob (google_mobile_ads) and ad mediation (Unity Ads, InMobi)**: Used to show ads in the app.
  - Measurements related to ad impressions and clicks may be made
  - Technical information such as device type, operating system, IP address, and approximate location (which can be derived from the IP address) may be processed
  - **Device or other identifiers** (for example the Android Advertising ID and an app instance ID) may be collected for advertising and measurement and **shared** with Google and advertising partners
  - You can limit personalized ads in your device settings; ads may still be shown, but they are less personalized
  - Google privacy policy: https://policies.google.com/privacy
  - Unity privacy policy: https://unity.com/legal/privacy-policy
  - InMobi privacy policy: https://www.inmobi.com/privacy-policy

- ✅ **Google Play Billing (in_app_purchase)**: Used to buy “Remove ads” and to restore that purchase.
  - Purchases are handled by Google Play
  - A simple purchase-status flag may be stored locally on your device
  - Google privacy policy: https://policies.google.com/privacy

- ✅ **Google Play In-App Update (in_app_update)**: Used to check for and offer app updates on Android.
  - This runs through Google Play services
  - Google privacy policy: https://policies.google.com/privacy

- ✅ **Google Play In-App Review (in_app_review)**: Used to request an in-app rating or review.
  - This runs through Google Play services
  - Google privacy policy: https://policies.google.com/privacy

  
- ✅ **Google Analytics for Firebase**
  Used to measure app performance, understand which screens are used, and see whether ads are working technically.

  Name, email, and phone number are not collected. What is processed are usage events (screen, tap, session) and technical measurements such as ad requests and impressions. These measurements may be associated with **device or other identifiers** (for example an app instance ID or an advertising ID) and sent to Google.

  Purpose: analytics and ads/measurement. We do not sell your data. Google may process this technical data under its own privacy policy.

  - Google privacy policy: https://policies.google.com/privacy

- ✅ **Firebase Crashlytics**: Used in production (release) builds to report crashes and critical errors (off by default in debug/test builds).
  - Diagnostic information such as crash logs, device model, operating system version, and app version may be sent
  - Technical identifiers similar to an installation or device ID may be used
  - Google privacy policy: https://policies.google.com/privacy

- ✅ **Firebase Remote Config**: Used to update app settings remotely (for example ad or flow flags). A technical app identifier may be sent to Google.

Other services (inside the app itself):
- ✅ **WebView (webview_flutter)**: Used to show the privacy policy page inside the app
- ✅ **Opening URLs (url_launcher)**: Used to open apps such as the browser or email
- ✅ **Sharing (share_plus)**: Used to open the device’s system share sheet (including sending diagnostic logs to support)
- ✅ **Local diagnostic log**: A technical log file kept temporarily on the device for troubleshooting; it is shared only if you use “Send diagnostic logs”

Other services are **NOT USED**:

- ❌ Social media integrations
- ❌ User tracking tools (other than ads and analytics)

### Permissions

The app uses the following Android permissions depending on its features (some vary by Android version):

1. **RECEIVE_BOOT_COMPLETED**: To reschedule alarms after the device restarts
2. **WAKE_LOCK**: To wake the device when an alarm is due
3. **VIBRATE**: To run alarm vibration
4. **USE_FULL_SCREEN_INTENT**: To show the full-screen alarm interface while an alarm is ringing
5. **POST_NOTIFICATIONS**: To show alarm notifications
6. **ACTIVITY_RECOGNITION**: To read the step count when the “Steps” task is selected
7. **FOREGROUND_SERVICE / FOREGROUND_SERVICE_MEDIA_PLAYBACK**: To keep alarm audio playing reliably in the background
8. **USE_EXACT_ALARM / SCHEDULE_EXACT_ALARM**: To schedule alarms at the exact time
9. **INTERNET / ACCESS_NETWORK_STATE**: For ads, analytics, crash reports, remote configuration, purchases, updates/reviews, and the privacy policy page
10. **MODIFY_AUDIO_SETTINGS**: To manage alarm sound and playback settings
11. **SYSTEM_ALERT_WINDOW**: On some devices, to show the alarm interface above other apps (can be managed in system settings)
12. **CAMERA**: For QR / barcode scanning and Object Hunt (object recognition) tasks. The camera image is processed on the device during these tasks and is not uploaded to our own servers
13. **Accessibility service (optional)**: Only if “Shutdown protection” is on, and only during an alarm, wake task, or wake check, to close the power menu. It does not run when there is no alarm. This service does not collect, store, or share personal data with third parties

File and media access:
- When you select a custom ringtone or wallpaper, the **system file picker** is used; the app can access only the file you select.

### Control and Choices

- You can limit personalized ads in Android settings (advertising ID and personalization settings).
- To clear the app’s local data, you can use “Clear storage” on Android or iOS.

### Data Security

App data is stored locally on your device. Data security depends on your device’s security settings. When you uninstall the app, data in app storage is deleted automatically.

### Children’s Privacy

The app does not send personal data to our own servers. The app may show ads (Google AdMob), and Google may process some technical data under its own policies while serving ads. For more information, see the Google privacy policy: https://policies.google.com/privacy

### Changes

This privacy policy may be updated when needed. When it changes, the update date is shown on this page.

### Contact

If you have questions about this privacy policy, you can contact us.

Support email: cleveralarmdestek@gmail.com

---

**In short:**
- ✅ Personal data (name, email, alarm content) is not sent to our own servers
- ✅ Alarm and task settings stay on your device
- ✅ Wallpapers, camera images, and audio files you select are not uploaded to the internet
- ⚠️ For ads, analytics, and crash reports, Google (AdMob, Analytics, Crashlytics) and ad mediation may process and share a device identifier
- ⚠️ Purchase, update, and review flows run through Google Play services

**You can use the app with confidence.**
