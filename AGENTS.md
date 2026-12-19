# Flowear

HarmonyOS smart watch health app for women: mark the period start on a calendar and get a reminder before the next one, answer a short mood and symptoms survey, follow meditation, breathing and stretch suggestions, read body health tips, and see heart rate and body temperature (latest hour and weekly history) from the Huawei Health Kit cloud REST API plus a weekly sleep chart. Login is with HUAWEI ID (Account Kit) or a manual OAuth page in a `Web` view. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model; `Navigation` with a `navDestination` builder in `Index.ets` (no route map file) |
| SDK | Compatible HarmonyOS 5.1.0(18); no `targetSdkVersion` set (`build-profile.json5`) |
| Kits | Account Kit (`authentication`), Health Service Kit (`healthStore` authorization), Network Kit (`http`), ArkWeb, Background Tasks Kit (`reminderAgentManager`), Notification Kit, Calendar Kit (`services/EventService.ets`, not called), ArkData preferences, `taskpool` |
| OHPM packages | `dayjs`, `@iakii/icons`, `@ibestservices/ucharts`, `@mui/dayjs` (root `oh-package.json5`; `@mui/dayjs` is not imported) |
| Permissions | `ohos.permission.INTERNET`, `ohos.permission.READ_HEALTH_DATA`, `ohos.permission.PUBLISH_AGENT_REMINDER` |
| Bundle | `com.hmosdemos.wearable.flowear` |
| Tested on | Huawei Watch 5, DevEco Studio emulator |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | `Navigation` host; a `Swiper` of `LoginPage`, `CalendarView`, `HomePage`; maps `RouteConstants` names to pages |
| `entry/src/main/ets/pages/LoginPage.ets` | HUAWEI ID login, `healthStore.init` and `requestAuthorizations`, then token exchange (`viewmodel/LoginViewModel.ets`) |
| `entry/src/main/ets/pages/ManualLoginPage.ets`, `viewmodel/ManualLoginViewModel.ets` | OAuth in a `Web` view on `APIConstants.AUTH_URL` |
| `entry/src/main/ets/pages/CalendarView.ets`, `YearMonthSelector.ets`, `services/CycleManager.ets` | Period start date (preferences key `cycle_base_date`) and next-period reminder (`components/NotificationComponent.ets`) |
| `entry/src/main/ets/pages/HomePage.ets` | Menu to the feature pages |
| `entry/src/main/ets/pages/SymptomsMoodPage.ets`, `datasource/SymptomsMoodQuestions.ets` | Survey |
| `entry/src/main/ets/pages/MeditationPage.ets`, `components/BreatheExercise.ets`, `StretchExercise.ets` | Suggested activities |
| `entry/src/main/ets/pages/HealthDataPage.ets`, `HistoryPage.ets` | Heart rate and body temperature via `viewmodel/HeartRateViewModel.ets`, `BodyTempViewModel.ets` |
| `entry/src/main/ets/services/BaseHealthService.ets` | POST to the `sampleSet` polymerize URL with the bearer token, maps sample points |
| `entry/src/main/ets/pages/SleepChartPage.ets` | uCharts line chart with fixed sample values |
| `entry/src/main/ets/services/Storage.ets` | Preferences file `flowear` (token, cycle date) |
| `entry/src/main/ets/common/APIConstants.ets`, `RCPConstants.ets`, `lib/Constants.ets` | OAuth and endpoint constants |

## Before it runs

| Placeholder | File | Value |
|---|---|---|
| `client_id` metadata `********` | `entry/src/main/module.json5` (currently inside the `EntryBackupAbility` metadata) | App ID client ID from AppGallery Connect; Account Kit reads it from the module-level `metadata` |
| `AUTH_URL`, `CLIENT_ID`, `CLIENT_SECRET`, `REDIRECT_URL` = `--` | `common/APIConstants.ets` | OAuth authorize URL and client of your app with Health Kit enabled |
| `sampleSet`, `BASE_URL`, `url`, `AUTH_URL` = `--` | `common/RCPConstants.ets` | Health Kit `sampleSet:polymerize` endpoint (`sampleSet` is the one in use) |

- The bundle name must match the AppGallery Connect app, with Account Kit and Health Kit enabled and a signing certificate fingerprint registered.
- The token endpoint `https://oauth-login.cloud.huawei.com/oauth2/v3/token` is fixed in `lib/Constants.ets`.
- `HealthDataPage.ets` passes `Date.now()` as start and one hour earlier as end to `getLatestHeartRate`/`getLatestBodyTemp`.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later; the first sync runs `ohpm install` for the packages above.
2. Signing: `signingConfigs` in `build-profile.json5` is empty. HUAWEI ID login needs a manual signing profile whose certificate is registered in AppGallery Connect.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on a watch. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Keep the placeholders; never commit a real client ID, client secret or token.
- New pages: add a name to `common/RouteConstants.ets` and a branch in `Index._pagesMap`.
- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS". The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
