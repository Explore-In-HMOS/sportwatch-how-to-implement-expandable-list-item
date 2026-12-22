# How To Implement Expandable List Item

SportWatch codelab for a list whose items open and close on tap. One page shows three rule titles; tapping a title shows or hides its detail text. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | SportWatch, `deviceType: ["liteWearable"]` in `entry/src/main/config.json` |
| Language | JavaScript with HML and CSS (lite JS framework, FA model). Not ArkTS: there is no `.ets` code and no `module.json5` |
| SDK | HarmonyOS 6.0.1(21) target, 4.0.0(10) compatible (`build-profile.json5`) |
| System modules | None; only the built-in `list` and `list-item` components |
| Permissions | None |
| Devices | Listed as supported in the README: Huawei Watch GT 4/5/6, GT 4/5 Pro, Watch Fit 3/4, Watch D2, Watch Ultimate |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/config.json` | Bundle name, device type, ability, page list |
| `entry/src/main/js/MainAbility/pages/index/index.hml` | `list` with a title item and a conditional detail item per rule |
| `entry/src/main/js/MainAbility/pages/index/index.js` | `expanded` flags, sample text, `toggleMenu(index)` |
| `entry/src/main/js/MainAbility/pages/index/index.css` | Sizes and colors of title, detail and spacer items |

## How expanding works

- `expanded` holds one boolean per rule. `toggleMenu(index)` flips it, and `if="{{ expanded[n] }}"` adds or removes the detail `list-item`.
- The detail is a separate `list-item` after the title, not a child of it.
- To add a rule: add a flag to `expanded`, then a title and a detail item in `index.hml` with the same index.
- The empty items at the top and bottom (`empty_item`) are spacers; keep them first and last.
- Titles are written in the HML and all details share `longText`.

## Build and run

1. Open the repository root in DevEco Studio 6.0.1 or later and let it sync.
2. Signing: `signingConfigs` in `build-profile.json5` is empty. Set it up under File > Project Structure > Signing Configs before installing on a watch.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. No sensors or services needed: Previewer, emulator or SportWatch. Setup: [Previewer and emulator](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#4-previewer-and-emulator), [Run on a SportWatch](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#6-run-on-a-sportwatch).

## Conventions

- Lite JS only: `@system.*` modules and HML components, no `@kit.*` imports, no ArkUI components.
- Write "SportWatch" in this repo, not "Lite Wearable". Keep `liteWearable` in `config.json` and `lite_wearable` in the bundle name: they are identifiers.
- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS".
- The first line of text in `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
