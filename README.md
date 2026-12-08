# Titan.DS Screensaver
🚀 Version 2026.12.02 • [**Download for Windows**](https://github.com/meWho3000/Titan.DS-Screensaver/releases/download/win-2026.12.02/TitanDS-v2026.12.02-win-x64.zip)
> A standalone offline Windows 10/11 screensaver based on my interactive [Titan.DS website](https://www.mewho.com/titan), with customizable settings and multi-monitor support. 
<p align="center">
  <img src="preview.jpg" alt="Titan.DS Screensaver" width="640">
</p>




- **Single-file portable `.scr`:** No installer wizard, no VC++ Redistributable, and no .NET runtime required
- **Customizable settings:** Adjust audio/visual preferences directly from Windows Screen Saver Settings
- **Multi-monitor support:**
  - Independent animations per display
  - Mirror one animation across all displays (better performance)
  - Run on a selected display only (others stay black)
  - Play audio from all displays or a selected display only
- **System Requirements:**
  - Windows 11 or 64-bit (x64) Windows 10 (1703+)
  - Microsoft Edge WebView2 Runtime (already on Win 11 & most Win 10 systems)
- ***Note:** The **APOD module** available on the Titan.DS website is omitted from the screensaver version because it relies on large remote assets and requires an active internet connection.*
<br/>  


## 📦 Download, Installation & Configuration

1. Download the latest `.zip` from the [**Releases**](../../releases) page and extract it to a **permanent folder** (for example, `Documents\Screensavers\Titan.DS\`).
   > **Important:** Windows does **not** copy `.scr` files when you click **Install**. It links to the file's current location instead. It's ideal to move `Titan.DS.scr` to a permanent folder *before* installing (do not install directly from `Downloads` if you plan to clean out `Downloads` later).
   >
   > *(Optional)* Advanced users can copy `TitanDS.scr` into `C:\Windows\System32\` (requires Administrator permission) so it remains listed in Windows' Screen Saver dropdown even if you temporarily switch screensavers.
2. **Right-click `TitanDS.scr` &rarr; Install**.
   - **Windows 11 tip:** Right-click &rarr; **Show more options** (or hold `Shift` + right-click) to see **Install**, **Configure**, and **Test**.
3. Windows **Screen Saver Settings** will open:
   - Set your preferred **Wait** time.
   - Click **Settings...** to customize visuals, monitor mode, and audio.
   - Click **OK** to save.
4. The Settings window can be opened at anytime in two ways:
   - Open Windows **Screen Saver Settings** and click **Settings...**
   - **Right-click `TitanDS.scr` &rarr; Configure** *(on Windows 11: Show more options &rarr; Configure)*


## ⚠️ Windows SmartScreen Notice
Because this is a small solo project, the `.scr` executable is NOT code-signed. Windows Defender SmartScreen may display a one-time **"Windows protected your PC"** prompt the first time you run or test it. Click **More info &rarr; Run anyway** to proceed.


## ⛑️ Security & VirusTotal Verification

Unsigned `.scr` screensaver executables with embedded compressed assets can occasionally trigger **1–2 generic heuristic false positives** from minor antivirus engines on VirusTotal (due to `.scr` being a sensitive Windows extension). Major engines (Microsoft Defender, Malwarebytes, Bitdefender, Kaspersky, ESET, etc.) detect it as clean. Requests have been submitted to those engine vendors to get the flags cleared up.

You can verify the integrity of the downloaded files using SHA-256:
- **Zip archive:** `a0f8643e3eba6143570a59d82490c8d03fc303a1cb3c06c3558da2dd703b50c2`
- **TitanDS.scr:** `069c97021fed022c1facf2e0a98207afe0475e0d2630f6d24587c67bad44e94c`
- **VirusTotal Scan:** [View Scan Report](https://www.virustotal.com/gui/file/069c97021fed022c1facf2e0a98207afe0475e0d2630f6d24587c67bad44e94c?nocache=1)
- *To check the SHA-256 hash on Windows, run this in PowerShell:*<br>
`Get-FileHash .\TitanDS.scr -Algorithm SHA256`


## 🗑️ Uninstallation

1. Open Windows **Screen Saver Settings**, change the Screen saver dropdown to **(None)** (or another screensaver), and click **OK**.
2. Delete `TitanDS.scr` from the folder where you placed it (or from `C:\Windows\System32\` if you copied it there).
3. *(Optional)* To also remove saved preferences and WebView2 data:
   - Delete folder: `%LOCALAPPDATA%\meWho\Titan.DS Screensaver`
   - Delete Registry key: `HKEY_CURRENT_USER\Software\meWho\Titan.DS Screensaver`


## ✍️ License & Disclaimer

* *This screensaver is released as **freeware** for personal, non-commercial use only. You may download, install, and share the unmodified executable for free, but you may not sell, decompile, reverse-engineer, or redistribute modified versions of this software.*
* *All STAR TREK trademarks & logos are owned by CBS Studios Inc. Not endorsed, sponsored or affiliated with CBS Studios Inc. or the Star Trek franchise.*

<br/>

  
## <p align="center">❤️ Support My Work</p>

If you enjoy the free projects I make and would like to support my work, please consider the following. <b><i>Thanks!</i></b><br />

- ⭐ Become a paid member of [my Patreon community](https://www.patreon.com/mewho)
- ☕️ Buy me a coffee or Raktajino via [PayPal.me](https://paypal.me/meWhoRob) or the [Ko-Fi platform](https://ko-fi.com/system47)
- ▶️ Watch/like/share/subscribe to [my YouTube channel](https://youtube.com/@system47) videos

<br />

<p align="center">  
Cheers ~ Built with 🧡<br />
meWho•Rob 🖖 www.mewho.com
</p>
