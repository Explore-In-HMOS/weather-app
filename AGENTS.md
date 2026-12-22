# Weather App

Smart wearable (HarmonyOS watch) weather app: a searchable list of airport weather stations loaded from a bundled JSON file, with favorites pinned first. Opening a city pushes a detail page that refreshes live data from Open-Meteo (geocoding, then current conditions and daily UV index) and shows it on a four-page `ArcSwiper` (temperature and condition, comfort, wind and rain, sun). Favorites, the Celsius/Fahrenheit unit and the last live result per city are stored in preferences and reused when the network is down. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, one `@Entry` page with `Navigation` |
| SDK | Compatible 5.0.0(12), no `targetSdkVersion` (`build-profile.json5`); project `modelVersion` 5.1.0 |
| Kits | ArkUI (`ArcSwiper`, `ArcDotIndicator`), ArkData (`preferences`), Network Kit (`http`), ArkTS (`util.TextDecoder`) |
| Permissions | `ohos.permission.INTERNET` |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Reads `rawfile/weatherData.json`, search filter, favorite stars, city list; hosts the `Navigation` stack |
| `entry/src/main/ets/pages/Temperature.ets` | Detail destination: live refresh, unit toggle, favorite toggle, `ArcSwiper` metric pages |
| `entry/src/main/ets/viewmodel/Service.ets` | Singleton: preferences (`weather_store`: `favorites`, `unit`, `weather_cache`), Open-Meteo requests, normalization, sorting |
| `entry/src/main/ets/view/SearchCity.ets` | `TextInput` search component |
| `entry/src/main/ets/model/Interface.ets` | `Weather` data class |
| `entry/src/main/resources/rawfile/weatherData.json` | Seed list: station name (`"<station>, <region>, <country>"`) and a static temperature |

## Before it runs

- Live data comes from `geocoding-api.open-meteo.com` and `api.open-meteo.com` (no API key). The watch needs internet access; without it the page falls back to the cached or seed temperature.
- The geocoding query is derived from the station name in `weatherData.json`; entries whose name does not geocode stay on seed data.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later and let it sync.
2. Signing: `signingConfigs` in `build-profile.json5` is empty. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on a watch or the emulator: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Keep network calls in `Service.ets`; destroy each `http` request after use (`getJson` does it in `finally`).
- `Service.sortWeather` and the country filter helpers support hot/cold sorting and country codes, but `Index.ets` only sorts by name.
- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
