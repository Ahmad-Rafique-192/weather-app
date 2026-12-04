# 🌤️ Weather App

> A clean, modern weather app for Android — current conditions and a 5-day forecast, powered by OpenWeatherMap.

![Kotlin](https://img.shields.io/badge/Kotlin-2.0.20-7F52FF?logo=kotlin&logoColor=white)
![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-2024.09.00-4285F4?logo=android&logoColor=white)
![Android](https://img.shields.io/badge/Android-14%20(API%2034)-3DDC84?logo=android&logoColor=white)
![Gradle](https://img.shields.io/badge/Gradle-8.7-02303A?logo=gradle&logoColor=white)
![OpenWeatherMap](https://img.shields.io/badge/OpenWeatherMap-API-EB6E4B)

Native Android app built with **Kotlin + Jetpack Compose** — a faithful rebuild of the original Flutter app, with the same screens, the same values and the same look.

## 📸 Screenshots

| Home | 5-Day Forecast |
| :--: | :--: |
| <img src="https://github.com/user-attachments/assets/3f5b2994-e26b-47b4-89c5-5b299d81e491" width="270" alt="Home screen — current weather for Lahore"> | <img src="https://github.com/user-attachments/assets/5b8ee5df-a7a8-4cd3-a2ae-c12b01adf94e" width="270" alt="5-day forecast screen"> |

## ✨ Features

- 🔍 **Search any city** — opens on Karachi by default
- 🌡️ **Current weather** — big temperature, condition, feels-like, humidity, wind speed (km/h), pressure
- 📅 **5-day forecast** — daily min/max, condition and weekday, grouped from 3-hourly data
- 🎨 **Weather-based gradients** — Clear (orange), Rain (dark blue), Snow, Clouds (grey), Mist/Haze
- 🧊 **Frosted-glass cards** with Poppins typography
- 📏 **Metric units** throughout

## 🛠️ Built With

- **Kotlin 2.0.20** + **Jetpack Compose** (Material 3, BOM 2024.09.00)
- **Retrofit + Gson** — OpenWeatherMap Current Weather & 5-Day Forecast APIs
- **Coil** — weather icons
- **Navigation Compose** — Home → Forecast
- **Gradle 8.7**, Android Gradle Plugin 8.5.2

## 🚀 Getting Started

1. **Clone or download** this repo.
2. Open the **`WeatherApp`** folder in Android Studio (the one containing `settings.gradle.kts`).
3. Wait for **Gradle Sync** to finish — the first sync downloads Gradle 8.7 and all dependencies (needs internet, 2–5 min).
4. Start an emulator (**Pixel, API 34**) or plug in a real phone with USB debugging.
5. Press **Run ▶** (Shift+F10). The app opens on Karachi weather.

> **API key:** get a free key at [openweathermap.org](https://openweathermap.org/api) and set it in `data/WeatherApi.kt`.
>
> No Flutter SDK needed — just Android Studio + JDK 17 (bundled).

## 📁 Project Structure

```
WeatherApp/
├── settings.gradle.kts / build.gradle.kts / gradle.properties
├── gradlew / gradlew.bat
└── app/
    └── src/main/
        ├── AndroidManifest.xml          (INTERNET permission)
        ├── java/com/example/weatherapp/
        │   ├── MainActivity.kt          (NavHost: home → forecast/{city})
        │   ├── data/
        │   │   ├── Models.kt            (weather + forecast data models)
        │   │   └── WeatherApi.kt        (Retrofit client, API key, gradients)
        │   └── ui/
        │       ├── HomeScreen.kt        (current weather)
        │       ├── ForecastScreen.kt    (5-day forecast)
        │       ├── GlassCard.kt         (frosted-glass card)
        │       └── theme/Theme.kt       (Poppins + dark Material 3 theme)
        └── res/font/poppins_*.ttf
```

## 📝 About This Project

This is the native Android rebuild of the original Flutter weather app (`lib/main.dart`) — same screens, same behaviour, same values (wind converted m/s × 3.6 to km/h, forecast grouped by the city's timezone). One deliberate difference: Flutter's `BackdropFilter` blur has no direct Compose equivalent, so the glass cards use the same translucent fill + border on the gradient instead.

## 🔧 Troubleshooting

- **Gradle sync fails / SDK not found** — install **Android 14 (API 34)** from SDK Manager, and set JDK 17 in File → Settings → Build Tools → Gradle.
- **No internet on emulator** — the app needs internet for the API and weather icons. Check the emulator's Wi-Fi / mobile data.
- **"City not found"** — check the spelling (e.g. `Lahore`, `Islamabad`, `London`). The API is case-insensitive.

---
Built for a Mobile App Development course project.
