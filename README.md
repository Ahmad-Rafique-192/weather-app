# 🌤️ Weather App

> A complete Flutter weather app — current weather and a 5-day forecast, powered by OpenWeatherMap.

![Flutter](https://img.shields.io/badge/Flutter-3.24+-02569B?logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-3.5+-0175C2?logo=dart&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?logo=android&logoColor=white)
![OpenWeatherMap](https://img.shields.io/badge/OpenWeatherMap-API-EB6E4B)

Built with **Flutter + Dart** for a Mobile App Development course project.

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

- **Flutter 3.24+** / **Dart 3.5+**
- **http** — OpenWeatherMap Current Weather & 5-Day Forecast APIs
- **google_fonts** — Poppins
- **intl** — weekday and date formatting
- **material_ui** — UI components

## 🚀 Getting Started

1. **Clone or download** this repo.
2. Open the project folder in Android Studio (the one with `pubspec.yaml`).
3. Run **`flutter pub get`** in the terminal — this downloads all packages (http, google_fonts, intl, material_ui).
4. Start an emulator or plug in a real phone with USB debugging.
5. Run **`flutter run`**. The app opens on Karachi weather.

> **API key:** get a free key at [openweathermap.org](https://openweathermap.org/api) and set it in `lib/main.dart`.

## 📁 Project Structure

```
weather_app/
├── lib/
│   └── main.dart            (whole app: HomeScreen + ForecastScreen)
├── pubspec.yaml             (dependencies: http, google_fonts, intl, material_ui)
└── analysis_options.yaml    (lint rules)
```

## 🔧 Troubleshooting

- **Hundreds of red errors in main.dart** — the packages aren't downloaded yet. Run `flutter pub get` and wait for it to finish; the errors disappear on their own.
- **"City not found"** — check the spelling (e.g. `Lahore`, `Islamabad`, `London`). The API is case-insensitive.
- **No internet on emulator** — the app needs internet for the API and weather icons. Check the emulator's Wi-Fi / mobile data.
- **Wrong device selected** — pick an Android emulator or a connected phone at the top of Android Studio before running `flutter run`.

---
Built for a Mobile App Development course project.
