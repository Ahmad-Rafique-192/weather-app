# Weather App — Native Android (Kotlin + Jetpack Compose)

Native Android Studio remake of the Flutter project in
`weather_app_flutter.zip` (`lib/main.dart`). Same app, same behaviour —
rebuilt in Kotlin so it opens and runs as a normal Android project.
**Do NOT open the Flutter zip in Android Studio as a Flutter project —
open this folder instead.**

## How to run it (Android Studio)

1. Unzip `WeatherApp-AndroidStudio.zip` anywhere, e.g. `C:\Users\Ahmad\AndroidStudioProjects\`
2. Android Studio → **File → Open** → select the **`WeatherApp`** folder
   (the one containing `settings.gradle.kts`). Wait for Gradle Sync to finish.
   First sync downloads Gradle 8.7 + dependencies — needs internet, 2–5 min.
3. **Tools → Device Manager** → create/start an emulator (Pixel, API 34),
   or plug in a real phone with USB debugging.
4. Press **Run ▶** (or Shift+F10). The app opens on **Karachi** weather.
5. If Gradle asks for an SDK, install **Android 14 (API 34)** from SDK Manager.

> No Flutter SDK needed. No Dart. Just Android Studio + JDK 17 (bundled).

## What it does — exactly like the Flutter app

| Flutter (`lib/main.dart`) | This Android app |
|---|---|
| `HomeScreen`, default city `Karachi` | `ui/HomeScreen.kt`, `DEFAULT_CITY = "Karachi"` |
| `ForecastScreen` (5-day) | `ui/ForecastScreen.kt` |
| OpenWeatherMap `/weather` + `/forecast`, `units=metric`, same API key `815ec0…43f1` | `data/WeatherApi.kt` (Retrofit) + `data/Models.kt` |
| `gradientFor()` — Clear orange `#FF7E5F→#FEB47B`, Rain dark blue, Snow, Clouds grey, Mist/Haze default | `gradientFor()` in `data/WeatherApi.kt` — same hex codes |
| `GlassCard` — white 15%, border white 25%, 20dp radius | `ui/GlassCard.kt` — same values |
| Poppins via `google_fonts` | Poppins `.ttf` files in `res/font/`, `ui/theme/Theme.kt` |
| Search bar: hint “Search city…”, search + send icons | Same, in `HomeScreen.kt` |
| Big temp 84sp, icon `@4x` 150dp, description, “Feels like” | Same sizes in `HomeScreen.kt` |
| Info grid 2×2, 112dp cards: Humidity %, Wind km/h (`m/s × 3.6`, 1 decimal), Feels Like, Pressure hPa | Same, in `HomeScreen.kt` |
| White “See 5-Day Forecast” button → forecast screen | Same, navigates to `forecast/{city}` |
| Forecast: group 3-hourly entries by day, first 5 days, min/max, midday icon, weekday + `MMM d`, max° / min° | `ForecastResponse.toForecastDays()` in `data/Models.kt` — same logic |
| Error: 404 → “City not found…”, other → “Could not load weather…”, Try again button | Same strings in `HomeScreen.kt` / `ForecastScreen.kt` |
| Forecast background `#1F2937 → #111827`, transparent AppBar | `FORECAST_GRADIENT` in `data/WeatherApi.kt` |

## Project structure

```
WeatherApp/
├── settings.gradle.kts / build.gradle.kts / gradle.properties
├── gradle/wrapper/gradle-wrapper.properties   (Gradle 8.7)
├── gradlew / gradlew.bat
└── app/
    ├── build.gradle.kts        (AGP 8.5.2, Kotlin 2.0.20, Compose BOM 2024.09.00,
    │                            Retrofit 2.11, Gson, Coil 2.7, Navigation-Compose)
    └── src/main/
        ├── AndroidManifest.xml (INTERNET permission, MainActivity launcher)
        ├── java/com/example/weatherapp/
        │   ├── MainActivity.kt          (entry point, NavHost: home → forecast/{city})
        │   ├── data/
        │   │   ├── Models.kt            (CurrentWeather, ForecastDay + Gson DTOs)
        │   │   └── WeatherApi.kt        (Retrofit, API key, gradients, iconUrl)
        │   └── ui/
        │       ├── HomeScreen.kt        (Screen 1)
        │       ├── ForecastScreen.kt    (Screen 2)
        │       ├── GlassCard.kt         (frosted-glass card)
        │       └── theme/Theme.kt       (Poppins + dark Material 3 theme)
        └── res/
            ├── font/poppins_*.ttf
            ├── mipmap-*/ic_launcher.png (from the Flutter project)
            └── values/strings.xml, themes.xml
```

## Files to copy if your teacher wants them one-by-one

If you already have an Android Studio project and only need the code,
copy these files into the same paths (package `com.example.weatherapp`):

- `app/src/main/java/com/example/weatherapp/MainActivity.kt`
- `app/src/main/java/com/example/weatherapp/data/Models.kt`
- `app/src/main/java/com/example/weatherapp/data/WeatherApi.kt`
- `app/src/main/java/com/example/weatherapp/ui/HomeScreen.kt`
- `app/src/main/java/com/example/weatherapp/ui/ForecastScreen.kt`
- `app/src/main/java/com/example/weatherapp/ui/GlassCard.kt`
- `app/src/main/java/com/example/weatherapp/ui/theme/Theme.kt`
- `app/src/main/res/font/poppins_*.ttf` (4 files)
- `app/src/main/AndroidManifest.xml` (add the INTERNET permission)
- Dependencies in `app/build.gradle.kts` (Retrofit, Gson, Coil, Navigation)

## Notes for viva / teacher

- API: OpenWeatherMap Current Weather + 5-Day Forecast, metric units.
  Same key as the Flutter app, so the same cities work.
- Wind is converted `m/s × 3.6` to km/h, shown with 1 decimal — as in Flutter.
- Forecast grouping uses the city's timezone offset (`city.timezone`),
  exactly like the Dart code.
- One deliberate difference: Flutter's `BackdropFilter` blur behind the
  glass cards has no direct Compose equivalent, so the cards use the same
  translucent white fill + border on the gradient. The look is the same.

## Troubleshooting

- **Gradle sync fails / SDK not found:** SDK Manager → install Android 14
  (API 34), and set JDK 17 in File → Settings → Build Tools → Gradle.
- **No internet on emulator:** the app needs internet for the API and the
  weather icons. Check the emulator's Wi-Fi / mobile data.
- **“City not found”:** check the spelling — e.g. `Lahore`, `Islamabad`,
  `London`. The API is case-insensitive.
<img width="1080" height="2400" alt="Screenshot_20261204_120624" src="https://github.com/user-attachments/assets/3f5b2994-e26b-47b4-89c5-5b299d81e491" />
<img width="1080" height="2400" alt="Screenshot_20261204_120656" src="https://github.com/user-attachments/assets/5b8ee5df-a7a8-4cd3-a2ae-c12b01adf94e" />
