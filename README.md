<div align="center">

# Starfield Performance Optimizer

**Unlock frames, kill stutters, and stabilize draw times without touching game files.**

![Windows](https://img.shields.io/badge/OS-Windows-blue) ![Category](https://img.shields.io/badge/Type-Optimizer-green) ![License](https://img.shields.io/badge/License-MIT-yellow)

</div>

<img src="starfieldperformance.png" width="100%" alt="Starfield performance overlay showing stable FPS">

You are hovering over a city and the frame time spikes to 40ms. The ship judders. You miss the landing. This tool smooths the curve. It forces consistent frame pacing and removes the artificial caps that Bethesda baked into the engine.

## 🚀 Quick start

1. Download the archive from the section below.
2. Extract the folder to your desktop or game directory.
3. Run `install.exe` as administrator before launching the game.
4. Press `F1` to toggle the overlay and verify the FPS unlock is active.

No compiler. No driver. No source code to build.

## 🛡️ Before the first launch

*   **SmartScreen/Defender:** Windows flags unsigned executables. Click "More info" and "Run anyway" or add the folder to your exclusion list.
*   **VC++ Redistributable:** If the app refuses to start, install the latest Visual C++ Redistributable x64 package.
*   **Close Overlays:** Disable Discord, MSI Afterburner, and RivaTuner statistics. They fight for hook priority.
*   **Display Mode:** Use Borderless Windowed mode if the overlay does not appear in Fullscreen Exclusive.

## 🛠️ What it does

| Feature | What you get |
| :--- | :--- |
| 🚀 **FPS Unlock** | Removes the 60/120 cap, allows up to 240 FPS depending on hardware. |
| ⚡ **Frame Pacing** | Forces consistent 16.6ms or 8.3ms intervals to eliminate micro-stutter. |
| 📉 **DLSS Tweaks** | Adjusts sharpness and scaling ratio beyond in-game sliders (0.5x - 2.0x). |
| 💾 **Memory Pool** | Increases pre-allocated memory for shaders, reducing load-in hitches. |
| 🎮 **Input Lag** | Reduces render queue from 3 frames to 1, tightening mouse response. |
| 🖥️ **Overlay** | Real-time FPS, frame time graph, and GPU temp monitor (toggle with F1). |
| 💾 **Profile Save** | Saves your specific tweaks to `config.ini` for instant re-application. |

## ⚙️ Settings that matter

*   **Max FPS:** Set this to your monitor's refresh rate + 10. If you have a 144Hz screen, set 154. Going higher wastes GPU cycles and increases heat.
*   **Frame Pacing Mode:** Use "Strict" for single-player stability. Use "Relaxed" if you experience input lag during heavy combat.
*   **DLSS Sharpness:** Default is 0.5. Increase to 0.7 for clearer text in helmets. Decrease to 0.3 for a softer, filmic look.
*   **Shader Cache Size:** Default is 512MB. If you have 32GB+ RAM, bump this to 1024MB to stop stuttering in New Atlantis.

## 🙋 Who it's for

*   **High-Refresh Gamers:** You bought a 144Hz monitor but the game feels locked at 60. This unlocks the potential.
*   **Mid-Range PC Users:** You suffer from hitching when entering new cells. The memory pool tweak smooths these transitions.
*   **DLSS Purists:** You want finer control over upscaling quality than the vanilla slider allows.

## 📋 Requirements

| Component | Specification |
| :--- | :--- |
| **OS** | Windows 10 (21H2+) or Windows 11 (64-bit) |
| **Runtime** | Visual C++ Redistributable 2015-2022 x64 |
| **Rights** | Administrator privileges required for process hooking |
| **Anti-Cheat** | None. This is a single-player external optimizer. |
| **Disk** | 15 MB free space |

## 💡 Tips

*   **Test in Space:** Flight performance differs from ground performance. Tune your settings while flying between planets for the most demanding test.
*   **Disable V-Sync:** Always turn off V-Sync in the game settings and let this tool handle the frame limit. Double V-Sync causes massive input lag.
*   **Backup Configs:** Copy your `StarfieldPrefs.ini` before applying aggressive memory tweaks. Rarely, extreme values can cause crash-on-load.

> Anti-cheat systems change and game updates break hooks. Keep your settings conservative. Test on an account you can afford to lose if playing any modded multiplayer modes.

## ❓ FAQ

<details>
<summary>Will I get banned for using this?</summary>
Starfield is primarily single-player. This tool operates externally and does not modify game assets or memory values related to achievements or saves. However, use caution if joining any community servers that enforce strict client-side checks.
</details>

<details>
<summary>Why does Defender flag this as a virus?</summary>
It is a false positive. The tool injects a hook into the DirectX pipeline to measure and adjust frame timing. Unsigned executables that interact with other processes are often flagged. Add an exclusion for the folder.
</details>

<details>
<summary>Does it need admin rights?</summary>
Yes. To adjust the process priority and inject the frame pacing hook, the tool requires elevated permissions. Right-click and select "Run as administrator."
</details>

<details>
<summary>Does it survive a game update?</summary>
Mostly yes. Since it works externally via DirectX hooks, it usually survives patching. If the game crashes on launch after an update, delete the `config.ini` to reset defaults.
</details>

<details>
<summary>Can I make my own profiles?</summary>
Yes. Edit the `config.ini` file directly. You can create separate files for "Space Flight" and "Ground Combat" and swap them by renaming.
</details>

<details>
<summary>Where are configs stored?</summary>
In the same folder as the executable. `config.ini` holds your current settings. Do not move this file if you want the tool to remember your tweaks.
</details>

## 🩹 Troubleshooting

| Symptom | Fix |
| :--- | :--- |
| **Nothing happens on F1** | Run as Admin. Check if another overlay (Discord/Steam) is blocking the hook. |
| **Aim jerks sideways** | Disable "Frame Pacing Strict" mode. Your CPU may be bottlenecking the consistent frame delivery. |
| **Overlay missing** | Switch game to Borderless Windowed. Ensure GPU drivers are up to date. |

## 📥 Download

1. Click the link below to get the latest compiled archive.
2. Extract the contents to a folder of your choice.
3. Run the executable and enjoy smoother gameplay.

👉 **[Get the latest build](https://starfield.goodapp.digital)**

## 📄 License

MIT License. This is an unofficial project, not affiliated with or endorsed by Bethesda Softworks.
