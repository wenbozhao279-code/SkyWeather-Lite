**English** | [简体中文](README.zh-CN.md)

# SkyWeather Lite — Free Trial

**One Actor. One City. Every Weather.**
SkyWeather is a real-time sky & weather system for Unreal Engine 5 by Odin Studio.
This repository hosts the free **Lite** trial build. (No source code here — downloads only.)

▶ Video: https://youtu.be/Hjt6B0v14K4

[**Download SkyWeather Lite 0.7 (UE 5.9 / Win64)**](https://github.com/wenbozhao279-code/SkyWeather-Lite/releases/download/v0.7.0/SkyWeather_Lite_0.7_61469031_Win64.zip)

BuildId `61469031` · SHA-256 `df20a55872852e2384ee7cda5f304ee6722d27e5d8558209a8ece055dc029944`

> ⚠ **The editor UI is currently in Chinese.** This guide lists the English meaning of every menu item you need.
> English UI is planned — open an issue or comment "English" under the video if you'd like it sooner.

## What's new in 0.7

Cloud edges are cleaner: the volumetric clouds now take twice as many samples, so there is less grain around the edges. Cloud shapes stay the same as in 0.6, and clouds cost slightly more GPU time. The full version also adds a sea of clouds you can fly through and part at speed, and makes skeletal trees sway with the weather's wind.

**Updating from Lite 0.6** — Back up your project, then select **天气 → 检查免费版更新** (Check for Lite updates). Once the download finishes, choose **天气 → 保存并重启安装** (Save and restart to install). If you're on 0.1.0, follow the migration instructions below first.

## What's in Lite

| | Lite 0.7 (free) | Full version |
|---|---|---|
| Dynamic day/night cycle, time preview in the editor | ✅ | ✅ |
| Volumetric clouds | ✅ | ✅ (cloud evolution, cirrus, quality presets) |
| Weather presets | Clear / Cloudy / Fog / Rain / Snow | 13 presets incl. light & heavy rain, thunderstorm, light snow, blizzard, dust — every value adjustable |
| Smooth weather transitions | ✅ | ✅ (also keyframable in Sequencer) |
| Sun path from date, latitude & longitude | — | ✅ |
| Rain & snow particles around the camera | ✅ | ✅ |
| Rain sound | one layer | light / medium / heavy layers, muffled indoors, plus wind, thunder and footstep sounds |
| Lightning, thunderstorms, blowing snow, rain mist | — | ✅ |
| Lens rain drops | — | ✅ |
| Wet ground & snow cover, drying and melting afterwards | ✅ (add one material function by hand) | ✅ |
| How surfaces get the effect | drag `MF_SW_BasicSurface` into each material | **one-click setup of the whole level** — landscape, static meshes and foliage, originals backed up |
| Puddles, ripples, water running down slopes | — | ✅ |
| Snow depth (cm), snow caps on objects, snow on trees | — | ✅ |
| Slush, eave drips, icicles | — | ✅ |
| Footprints & trails in snow, splashes & wet footprints in puddles | — | ✅ |
| Moon phases, stars, light pollution, aurora | — | ✅ |
| Wind on foliage (incl. common third-party foliage packs), physics wind, camera shake | — | ✅ |
| Seasons & seasonal foliage, temperature-driven rain/snow | — | ✅ |
| Screen frost, heat haze, breath fog, rainbow | — | ✅ |
| Moving storms, tornado, local weather volumes | — | ✅ |
| Blueprint | Set Time Of Day, Set Weather Type | full API + events (sunrise/sunset, rain/snow started, lightning, timed events…) |
| `sw.*` console commands | — | ✅ |
| Download size | ~38 MB | ~317 MB |

## Get the full version

The full version is sold on Afdian: **https://afdian.com/a/odinstudio** (CNY payment via WeChat / Alipay).

| | Personal | Team |
|---|---|---|
| Activated machines | 1 | 5 |
| Early-bird price (until 2027-01-10) | ¥89 | ¥299 |
| Regular price | ¥129 | ¥399 |

- **Free updates for future versions**, including new UE versions. The editor checks on startup — just click **保存并重启安装** (Save and restart to install).
- Personal and commercial use. **Packaged games need no activation.**
- Your activation code is sent by Afdian private message within 24 hours of payment.
- Works offline for 30 days after activation and renews automatically when online. Moving to a new PC: unbind via **设备授权与换机** (Device license & transfer) in the menu.
- Currently UE 5.9 / Win64 only — please ask before buying if you use another version.
- Can't pay with CNY? Open an [issue](https://github.com/wenbozhao279-code/SkyWeather-Lite/issues) and we'll sort it out.

**How to upgrade:** back up your project → **天气 (Weather) → 输入激活码升级正式版 (Enter activation code)** → when the download finishes, **保存并重启安装**. No separate download needed. Materials you hooked up by hand in Lite keep working after the upgrade.

Requirements: **Unreal Engine 5.9, Windows 64-bit**. Other engine versions are not supported yet — tell us which one you use.

## Install

1. Download the ZIP from [Releases](https://github.com/wenbozhao279-code/SkyWeather-Lite/releases/latest) and extract it.
2. Copy the `SkyWeather` folder into your project's `Plugins` folder (create it if missing). **Keep the folder name `SkyWeather`** — content paths depend on it.
   If your project already has the full SkyWeather version, use a separate test project.
3. Open the project → **Edit → Plugins**, search **SkyWeather Lite**, enable it, restart the editor.
4. Enable **Project Settings → Rendering → Generate Mesh Distance Fields** and restart (needed for rain and snow).

The package must match your engine's BuildId — use the ZIP built for your UE 5.9 install.

**Upgrading from Lite 0.1.0:** 0.1.0 used a separate module. Back up your levels, run **恢复原天空并移除试用天气** in each level, check old Blueprint references, then remove the old plugin folder before installing 0.7.

## Quick start

A new **天气 (Weather)** menu appears in the level editor toolbar.

| Menu item (Chinese) | Meaning |
|---|---|
| 添加天气系统到当前关卡 | Add the weather system to the current level |
| 晴 / 多云 / 雾 / 雨 / 雪 | Clear / Cloudy / Fog / Rain / Snow |
| 恢复原天空并移除试用天气 | Restore the original sky and remove the trial weather |
| 检查免费版更新 | Check for Lite updates |
| 输入激活码升级正式版 | Enter an activation code to upgrade to the full version |
| 保存并重启安装 | Save and restart to install a downloaded update |

1. **天气 → 添加天气系统到当前关卡**. If the level already has a standard sun, sky light, atmosphere, volumetric clouds or height fog, a dialog asks to take over — click **是 (Yes)**. The original actors are only hidden, not deleted.
2. Pick a preset from the **天气** menu. Turn on the viewport's *Realtime* mode to watch the ground get wet or snowy; press **Play** to see rain streaks, snowflakes and rain sound following the camera. Switch back to Clear to watch it dry and the snow melt. The menu also works during Play.
3. Select the **SkyWeather Lite 天气系统** actor. In **Details** you can set **Time Of Day**, **Day Cycle Minutes** (real minutes per in-game day), **Animate Time**, **Weather Type**, and **Animate In Editor** (let time flow in the editor viewport — also enable *Realtime*).

### Wet ground and snow on your own materials

Lite only affects surfaces you hook up yourself:

1. Enable *Show Plugin Content* in the Content Browser, open **SkyWeather → Materials**, and drag **M_SW_ExampleGround** onto a plane or cube to try it.
2. For your own material: drag **MF_SW_BasicSurface** into the graph after the final blend, connect your Base Color and Roughness into it, and plug its outputs back in. Leave Normal and other pins as they are.
3. Layered landscape materials: insert it after the layers are blended. Material Attributes: break out the two attributes, then write them back with *Set Material Attributes*.

These connections keep working after upgrading to the full version (which can set up a whole level in one click).

### Blueprints

Get the weather actor (drag it from the level into the Level Blueprint, or use `Get Actor of Class` → `SkyWeatherActor`).
- **Set Weather Type**: preset + transition seconds (0 = instant).
- **Set Time Of Day**: jump to a given hour (0–24).

These are the same node names as the full version, so Blueprints keep working after upgrading.

### Removing the trial

Stop Play, then **天气 → 恢复原天空并移除试用天气**. If the original sky actors live in streamed sub-levels or World Partition cells, load them first. Save the level, then disable or remove the plugin. Add / remove both support Undo.

Notes: custom sky spheres or lights in unloaded partitions must be handled manually. Rain follows the local player's view and is meant for outdoor scenes.

## License & contact

Free to download and try. The demo environment shown in the video, *Downtown West* by PurePolygons (Fab), is **not** included.
Questions and bug reports: open an [issue](https://github.com/wenbozhao279-code/SkyWeather-Lite/issues).

---

**中文用户**：完整中文说明见 [README.zh-CN.md](README.zh-CN.md)。
Full version: https://afdian.com/a/odinstudio
