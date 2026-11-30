<p align="center">
  <img src="assets/icon.png" width="128" alt="Tony Ford's Free File Converter icon">
</p>

<h1 align="center">Tony Ford's Free File Converter</h1>

<p align="center">
  <b>Convert audio and video between 35 formats at the highest quality. Free.</b><br>
  <i>Because The Best Things In Life Are Free.</i>
</p>

<p align="center">
  <a href="../../releases/latest"><img src="https://img.shields.io/badge/Download-Latest_Release-3daee9?style=for-the-badge&labelColor=31363b" alt="Download"></a>
  <img src="https://img.shields.io/badge/Windows_%7C_Linux-Portable-3daee9?style=for-the-badge&labelColor=31363b" alt="Windows and Linux">
  <a href="https://tonyford.us"><img src="https://img.shields.io/badge/Forums-TonyFord.us-3daee9?style=for-the-badge&labelColor=31363b" alt="TonyFord.us forums"></a>
</p>

<p align="center">
  <img src="screenshots/convert.png" alt="The Convert tab" width="100%">
</p>

## What it does

Drop in your music or videos, pick a format, and press **Convert all**. The app converts between all the common audio formats (MP3, WAV, FLAC, OGG, WMA and more) and video formats (MP4, MKV, AVI, WMV, FLV and more), with **no audible or visible loss** at the default "Best quality" setting.

When a file's streams already fit the new format, **Smart copy** moves them over bit for bit. There's no quality loss at all, and it's very fast. For example, MP4 to MKV takes seconds.

There are no ads, no accounts, and no catch.

## 📥 Download

Get it from the **[Releases page](../../releases/latest)**.

| System | File | Notes |
|---|---|---|
| **Windows** | `TonyFordFreeFileConverter.exe` | One portable file with FFmpeg built in. No install needed: just run it. |
| **Linux** | `TonyFordFreeFileConverter` | One portable file. Run `chmod +x TonyFordFreeFileConverter` first, and install FFmpeg (`sudo apt install ffmpeg`). |

Settings are saved next to the app, so you can carry it on a USB stick.

## 🎵 Formats

**Convert to audio (18):** MP3, WAV, FLAC, ALAC, M4A/AAC, AAC, OGG, Opus, WMA, AIFF, WavPack, AC3, MP2, MKA, M4R (iPhone ringtone), TTA, CAF, AU

**Convert to video (17):** MP4, MKV, MOV, AVI, WMV, FLV, WebM, MPG, VOB, TS, M2TS, M4V, 3GP, OGV, ASF, animated GIF, animated WebP

**Opens about 90 file types**, plus more that FFmpeg understands.

## 🛠️ Tools and features

**Quality**
- **Five quality levels**, from Lossless to Smallest. The default, "Best quality", is visually or audibly lossless.
- **Smart copy** skips re-encoding when it isn't needed. That means no loss and very fast results.
- Lossless formats (WAV, FLAC, ALAC, AIFF, WavPack, TTA) match the source's bit depth automatically (16 or 24 bit).

**Batch work**
- Drag and drop files or whole folders, and keep the sub-folders.
- Convert several files at once, and see progress, speed and time left for each file and for the whole list.
- Stop at any time, open the folder when done, or have it beep when finished.

**20 built-in presets**
- Phone, YouTube, web, smart TV, old DVD player, WMV, GIF, ringtone, podcast, lossless archive, ProRes for editing and more.
- Save your own presets too.

**Edit each file**
- **Trim** the start and end.
- **Tags:** title, artist, album, year, genre, track and comment. You can also add new album art.
- Choose the output name.

**Video options**
- Codec: H.264, H.265, AV1, VP9, Xvid, ProRes, FFV1 or MPEG-2.
- Size from 4K down to 240p (it never makes the picture bigger than the original).
- Frame rate, rotate or flip, deinterlace (fixes comb lines from old TV or DVD video), and remove sound.
- Keep all audio tracks (languages) and keep subtitles.
- **GPU encoding** on NVIDIA, Intel or AMD graphics cards. If the GPU encoder fails, the file is redone on the CPU automatically.

**Audio options**
- Bitrate, sample rate, mono, stereo or 5.1, and bit depth.
- Loudness normalizing (EBU R128) and volume change.
- "Keep only the first N seconds."

**Handy extras**
- **Preview 10 s:** converts 10 seconds with your settings and plays the result.
- **Media info** shows the full details of any file, and **Play** opens it.
- **Keeps your tags and album art.** A privacy option can strip all tags and hidden info instead.
- **Safe saving:** it writes to a temporary file first, so a failed conversion never damages an existing file. If a name is taken, it can add a number, skip the file or replace it.
- **Automatic retries:** if one method fails, it tries a safer one, and the **Log** tab shows exactly what ran.
- Dark gray theme, remembered settings, and a command line mode for scripts (`--cli FILES --to mp3`).

## 📸 Screenshots

| My Recommendations | Terms | About |
|---|---|---|
| <img src="screenshots/recommendations.png" alt="My Recommendations tab"> | <img src="screenshots/terms.png" alt="Terms tab"> | <img src="screenshots/about.png" alt="About tab"> |

## 📜 Terms

This app is **free to use**, but it is **not open source**. The full terms are in [TERMS.txt](TERMS.txt) and on the app's Terms tab. In short:

- ✅ Use it free, as often as you like.
- ✅ Share the original, unchanged app with others, for free.
- ❌ Don't change, modify, patch, decompile or re-brand it.
- ❌ Don't bundle it with installers, toolbars, adware or other software.
- ❌ Don't sell it, charge for it, or use it to make money or gain compensation of any kind.

The app is provided "as is", with no warranty. Always keep a backup of files that matter to you.

Please only download it from this page or [TonyFord.us](https://tonyford.us), so you know you have the real, safe version.

## Third-party parts

This app uses **[FFmpeg](https://ffmpeg.org)**, unchanged, as a separate program to do the conversions, and **Qt for Python / PySide6** ([qt.io](https://www.qt.io)) for its window. These parts are **not** covered by the terms above. They keep their own open source licenses (FFmpeg: GPL/LGPL, PySide6: LGPL v3). See [THIRD-PARTY.md](THIRD-PARTY.md) for their licenses and where to get their source code.

## 💬 Help and ideas

My forums open the **first week of December 2026** at **[TonyFord.us](https://tonyford.us)**. Come by with questions, problems or ideas for the next version.

---

<p align="center"><sub>© 2026 Anthony W. Ford, Jr. (Tony Ford) · <a href="https://github.com/AWFordJr">More free apps</a> · <a href="https://tonyford.us">TonyFord.us</a></sub></p>
