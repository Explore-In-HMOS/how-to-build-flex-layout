# How To Build Flex Layout

HarmonyOS smart watch codelab for the ArkUI `Flex` container. A `Swiper` (no loop, native indicator hidden) holds three full-screen pages, each isolating one part of Flex: AxisPage splits leftover main-axis space with `flexGrow` over `flexBasis(0)` and flips order with `FlexDirection.RowReverse` (tap a tile to make it the hero); AdaptPage squeezes a metric strip with a slider so tiles shrink by `flexShrink` weight, stop at a `constraintSize` floor and then drop by `displayPriority` (tap to pin, `alignSelf` stretch); WrapPage reflows activity chips with `FlexWrap.Wrap`, `alignContent` and `space.main`/`space.cross`, with +/- chip count and a density toggle. All data is fixed mock health data. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, one `@Entry` page hosting three `@Component` pages in a `Swiper` |
| SDK | Target 6.1.1(24), compatible 6.0.0(20) (`build-profile.json5`); `modelVersion` 6.1.1 |
| Kits | ArkUI only (`LengthMetrics` for `space`) |
| Permissions | None |
| Bundle | `com.hmosdemos.wearable.how_to_build_flex_layout` |
| Tested on | Huawei Watch 5, HarmonyOS wearable emulator |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | `Swiper` host for the three pages |
| `entry/src/main/ets/view/AxisPage.ets` | `flexGrow` ratios (2:1, 1:1:1), `flexBasis(0)`, `RowReverse`, hero promotion |
| `entry/src/main/ets/view/AdaptPage.ets` | Width slider, `flexShrink` per metric, `constraintSize({ minWidth })`, `displayPriority`, pinning with `alignSelf`, justify mode switch |
| `entry/src/main/ets/view/WrapPage.ets` | Chip pool, `FlexWrap.Wrap`, `alignContent`, compact gap toggle |
| `entry/src/main/ets/view/MetricCommon.ets` | Global `@Builder` functions (`metricValue`, `progressBar`, `pageCrumbs`) and per-metric accent/progress |
| `entry/src/main/ets/model/HealthData.ets` | `Metric` interface and `HealthStore` mock values |
| `entry/src/main/ets/model/Theme.ets` | Color and radius tokens |

## Layout gotchas

- Use `flexBasis(0)` with `flexGrow`; otherwise the ratio only applies to space left after each tile's natural width.
- `displayPriority` only takes effect after shrinking stops, which is why AdaptPage sets a `constraintSize` minimum width.
- Global `@Builder` parameters are passed as one object literal (`$$` form) so the builder re-runs on state change; call them without `this.`.
- `flexShrink` defaults to 1 under `Flex` but 0 under `Row`/`Column`; swapping containers changes the layout.
- Page crumbs are drawn by hand because the round bezel clips the native `Swiper` indicator.

## Build and run

1. Open the repository root in DevEco Studio 6.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the wearable emulator; check AdaptPage on a real watch too. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
