# Widget Master Privacy Policy

**Effective date:** May 18, 2026
**Last updated:** May 18, 2026

## The short version

Widget Master is designed to keep your personal data on your device. We don't run servers. We don't have analytics. We don't share anything with anyone. This policy explains what data the app touches, why, and where it goes.# Widget Master Privacy Policy

**Effective date:** May 18, 2026
**Last updated:** May 18, 2026

## The short version

Widget Master is designed to keep your personal data on your device. We don't run servers. We don't have analytics. We don't share anything with anyone. This policy explains what data the app touches, why, and where it goes.

---

## 1. Who we are

Widget Master ("the App") is developed and operated by Thomas Gray ("we", "us"). You can reach us at **thomas.gray@luminorecruit.com** for any privacy question.

## 2. What data we access

To display widgets on your Home Screen and Lock Screen, the App reads the following data **only on your device**:

### Apple Health
- Resting heart rate, HRV, VO₂ max, blood oxygen, walking heart rate, heart rate zones
- Sleep analysis (stages, duration, debt)
- Activity (steps, rings, workouts)
- Body measurements (weight, blood pressure, blood glucose, hydration, caffeine, menstrual cycle)

You must explicitly grant HealthKit permission, which Apple handles through its own consent sheet. You can revoke it at any time in **iOS Settings → Privacy & Security → Health → Widget Master**.

### Location
- Your approximate location is used by the air quality, UV index, sunrise/sunset, and weather-linked widgets to retrieve local weather data.
- Only "When In Use" permission is requested — the App never asks for background location.
- You can revoke in **iOS Settings → Privacy & Security → Location Services → Widget Master**.

### Device system data
- Battery level, charging state, thermal state (from `UIDevice`)
- Disk space (from `FileManager`)
- System uptime (from `ProcessInfo`)
- Network state — cellular carrier, VPN status, IP address

None of this data leaves your device.

## 3. What we do NOT do

- **No servers.** The App does not upload, sync, or transmit any of your Health, Location, or system data to us or any third party.
- **No analytics.** We do not use Firebase, Amplitude, Mixpanel, TelemetryDeck, or any other analytics SDK.
- **No advertising.** The App shows no ads and contains no advertising trackers.
- **No tracking.** We do not track you across apps or websites (`NSPrivacyTracking = false` in our Privacy Manifest).
- **No cookies.** The App contains no web views that set cookies.
- **No account required.** You don't create an account, log in, or provide any information to use the App.

## 4. Weather data

Air quality, UV index, and weather information is retrieved from **Apple WeatherKit**. Your approximate location is sent to Apple's WeatherKit servers to fetch the local forecast. This is an Apple service; their privacy policy applies to the data they receive: https://www.apple.com/legal/privacy/

## 5. Purchases

In-app purchases (e.g. "Widget Master Premium") are processed by Apple via StoreKit. Your Apple ID, billing, and receipt data are handled entirely by Apple. We receive only a verified purchase confirmation — never your payment details. See Apple's policy: https://www.apple.com/legal/privacy/

## 6. Where data is stored

All the data the App reads is cached in the iOS **App Group** UserDefaults between the main app and the widget extension, both stored on-device under iOS sandbox protections. If you delete the app, the cache is deleted with it.

## 7. Children

Widget Master is not directed at children under 13 and we do not knowingly collect information from them. Health data access is gated through Apple HealthKit, which has its own age-based protections.

## 8. Changes to this policy

If this policy changes materially, the "Last updated" date above will change and the App will surface a brief notice on first launch after the change.

## 9. Your rights

Because the App does not collect personal information, there is nothing for us to delete, export, or rectify on your behalf. You remain in full control:
- **Export**: use iOS's built-in Health data export in the Health app.
- **Delete**: uninstalling Widget Master wipes its on-device cache.
- **Revoke permissions**: any time in iOS Settings.

## 10. Contact

Questions, concerns, or requests: **thomas.gray@luminorecruit.com**
