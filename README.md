# SkyWeather Lite — Free Trial

**One Actor. One City. Every Weather.**
SkyWeather is a real-time sky & weather system for Unreal Engine 5 by Odin Studio.
This repository hosts the free **Lite** trial build. (No source code here — downloads only.)

▶ Video: https://youtu.be/Hjt6B0v14K4

[**Download SkyWeather Lite 0.1.0 (UE 5.9 / Win64)**](https://github.com/wenbozhao279-code/SkyWeather-Lite/releases/latest)

> ⚠ **The editor UI is currently in Chinese.** This guide lists the English meaning of every menu item you need.
> English UI is planned — open an issue or comment "English" under the video if you'd like it sooner.

## What's in Lite

| | Lite 0.1 (free) | Full version |
|---|---|---|
| Dynamic day/night cycle | ✅ | ✅ |
| Volumetric clouds | ✅ | ✅ |
| Clear / Cloudy / Fog / Rain | ✅ | ✅ |
| Heavy rain, thunderstorm, snow, blizzard, dust | — | ✅ |
| Moon phases, stars, aurora | — | ✅ |
| Wet surfaces, puddles, drips, snow cover, icicles, footprints | — | ✅ |
| Moving storms, tornado, local weather volumes | — | ✅ |
| Seasonal foliage, one-click level setup | — | ✅ |

Requirements: **Unreal Engine 5.9, Windows 64-bit**. Other engine versions are not supported yet — tell us which one you use.

## Install

1. Download the ZIP from [Releases](https://github.com/wenbozhao279-code/SkyWeather-Lite/releases/latest) and extract it.
2. Copy the `SkyWeather` folder into your project's `Plugins` folder (create it if missing). **Keep the folder name `SkyWeather`** — content paths depend on it.
   If your project already has the full SkyWeather version, use a separate test project.
3. Open the project → **Edit → Plugins**, search **SkyWeather Lite**, enable it, restart the editor.

## Quick start

A new **天气 (Weather)** menu appears in the level editor toolbar.

| Menu item (Chinese) | Meaning |
|---|---|
| 添加天气系统到当前关卡 | Add the weather system to the current level |
| 晴 / 多云 / 雾 / 雨 | Clear / Cloudy / Fog / Rain |
| 恢复原天空并移除试用天气 | Restore the original sky and remove the trial weather |

1. **天气 → 添加天气系统到当前关卡**. If the level already has a standard sun, sky light, atmosphere, volumetric clouds or height fog, a dialog asks to take over — click **是 (Yes)**. The original actors are only hidden, not deleted.
2. Pick a preset from the **天气** menu. Press **Play** to see the day/night cycle and rain. During PIE the menu still works (5-second transition by default).
3. Select the `SkyWeather Lite` actor; in **Details → SkyWeather Lite** you can set the time of day and how many real minutes one day lasts. To preview time passing in the editor, enable *editor time preview* and the viewport's *Realtime* mode.

### Blueprints

Get the `SkyWeather Lite` actor (drag it from the level into the Level Blueprint, or use `Get Actor of Class`).
- **设置试用版天气** (Set Trial Weather): preset + transition seconds (0 = instant).
- **设置试用版时间** (Set Trial Time): jump to a given hour.

### Removing the trial

Stop Play, then **天气 → 恢复原天空并移除试用天气**. If the original sky actors live in streamed sub-levels or World Partition cells, load them first. Save the level, then disable or remove the plugin. Add / remove both support Undo.

Notes: custom sky spheres or lights in unloaded partitions must be handled manually. Rain follows the local player's view and is meant for outdoor scenes.

## License & contact

Free to download and try. The demo environment shown in the video, *Downtown West* by PurePolygons (Fab), is **not** included.
Questions and bug reports: open an [issue](https://github.com/wenbozhao279-code/SkyWeather-Lite/issues).

---

## 中文说明

SkyWeather Lite 免费试用版（UE 5.9 / Win64）：动态昼夜、体积云，晴 / 多云 / 雾 / 雨。
到 [Releases](https://github.com/wenbozhao279-code/SkyWeather-Lite/releases/latest) 下载 ZIP，解压后把 `SkyWeather` 文件夹放进工程的 `Plugins` 目录，详细步骤见压缩包里的「试用指南」。
国内用户也可以从 B 站视频置顶评论里的夸克 / 百度网盘下载。完整版：https://afdian.com/a/odinstudio
