<p align="center"><img src="Bilder/Titel-English.png" width="100%" alt="TeleFlow turns TV recordings into finished films"></p>

<p align="center"><a href="https://github.com/Spindizzy2000/TeleFlow-Download/raw/main/TeleFlow.exe"><img src="Bilder/Knopf-TeleFlow-English.png" width="238" alt="Download TeleFlow"></a></p>

<p align="center">Free download for Windows, in English and German<br>
<a href="#companion-programs">Companion programs</a> &nbsp;|&nbsp; <a href="#setup">Setup</a> &nbsp;|&nbsp; <a href="#user-guides">User guides</a> &nbsp;|&nbsp; <a href="README.md">Deutsch</a></p>

# TeleFlow, the main program

TeleFlow processes recordings from OnlineTVRecorder. New recordings appear in the list by themselves, and “Start” works through all the ticked ones.

| Decode | Cut | Carry on |
|---|---|---|
| Turns `.otrkey` and `.otr2` into a normal video. | Gets the matching cutlist from cutlist.at. TeleFlow cuts to the exact frame and only re-encodes the frames around each cut. | Open TeleCut and TeleMedia straight from TeleFlow. |

<p align="center"><img src="Bilder/TeleFlow-English.png" width="850" alt="The main window of TeleFlow with a list of recordings and their progress"></p>

# Companion programs

Both are optional. Put them next to `TeleFlow.exe` and TeleFlow shows the buttons for them.

<table>
<tr>
<td width="50%" valign="top">
<h3><img src="Bilder/TeleCut-Symbol.png" width="28" align="top" alt=""> TeleCut</h3>
<p>For recordings without a matching cutlist: set the cuts yourself, to the exact frame and with a single button. TeleFlow then cuts the film.</p>
<p><b>In TeleFlow:</b> “Cut it myself” next to the film</p>
<a href="Bilder/TeleCut-English.png"><img src="Bilder/TeleCut-English.png" alt="TeleCut with preview, sections and timeline"></a>
<p><a href="https://github.com/Spindizzy2000/TeleFlow-Download/raw/main/TeleCut.exe"><img src="Bilder/Knopf-TeleCut-English.png" width="174" alt="Download TeleCut"></a></p>
</td>
<td width="50%" valign="top">
<h3><img src="Bilder/TeleMedia-Symbol.png" width="28" align="top" alt=""> TeleMedia</h3>
<p>For the finished films: gives them proper names, puts each one in its own folder and adds the description and artwork.</p>
<p><b>In TeleFlow:</b> “TeleMedia” at the top of the window</p>
<a href="Bilder/TeleMedia-English.png"><img src="Bilder/TeleMedia-English.png" alt="TeleMedia with identified films and the artwork found"></a>
<p><a href="https://github.com/Spindizzy2000/TeleFlow-Download/raw/main/TeleMedia.exe"><img src="Bilder/Knopf-TeleMedia-English.png" width="193" alt="Download TeleMedia"></a></p>
</td>
</tr>
</table>

# Setup

1. Install the [.NET 10 Desktop Runtime (x64)](https://dotnet.microsoft.com/download/dotnet/10.0) from Microsoft.
2. Put `TeleFlow.exe` in a folder of its own, together with `TeleCut.exe` and `TeleMedia.exe` if you want to use them.
3. Put FFmpeg and the OTR decoder in the `Programme` folder. They come from other providers and are not included here.

```
TeleFlow\
|-- TeleFlow.exe            main program
|-- TeleCut.exe             optional
|-- TeleMedia.exe           optional
`-- Programme\
    |-- ffmpeg\             ffmpeg.exe, ffprobe.exe
    `-- OTR-Decoder\        otr_decoder.exe
```

4. Start TeleFlow and choose your folders under “Settings”.
5. For TeleMedia only: enter your own free key from [TMDB](https://www.themoviedb.org/settings/api) under “Settings” there. Clear art, disc art and banners also need a key from [fanart.tv](https://fanart.tv/get-an-api-key/).

**Updates:** the “Info” button tells you about new versions. TeleFlow updates itself and TeleCut there. TeleMedia updates itself in its own Info window.

# User guides

| Program | PDF |
|---|---|
| **TeleFlow** | [English](https://github.com/Spindizzy2000/TeleFlow-Download/raw/main/Anleitungen/TeleFlow-Guide-English.pdf), [Deutsch](https://github.com/Spindizzy2000/TeleFlow-Download/raw/main/Anleitungen/TeleFlow-Anleitung-Deutsch.pdf) |
| TeleCut | [English](https://github.com/Spindizzy2000/TeleFlow-Download/raw/main/Anleitungen/TeleCut-Guide-English.pdf), [Deutsch](https://github.com/Spindizzy2000/TeleFlow-Download/raw/main/Anleitungen/TeleCut-Anleitung-Deutsch.pdf) |
| TeleMedia | [English](https://github.com/Spindizzy2000/TeleFlow-Download/raw/main/Anleitungen/TeleMedia-Guide-English.pdf), [Deutsch](https://github.com/Spindizzy2000/TeleFlow-Download/raw/main/Anleitungen/TeleMedia-Anleitung-Deutsch.pdf) |

<sub>The pictures show sample data. This product uses the TMDB API but is not endorsed or certified by TMDB.</sub>
