<p align="center"><img src="Bilder/Titel-Deutsch.png" width="100%" alt="TeleFlow: Aus der TV-Aufnahme wird ein fertiger Film"></p>

<p align="center"><a href="https://github.com/Spindizzy2000/TeleFlow-Download/raw/main/TeleFlow.exe"><img src="Bilder/Knopf-TeleFlow-Deutsch.png" width="278" alt="TeleFlow herunterladen"></a></p>

<p align="center">Kostenloser Download für Windows, auf Deutsch und Englisch<br>
<a href="#zusatzprogramme">Zusatzprogramme</a> &nbsp;|&nbsp; <a href="#einrichten">Einrichten</a> &nbsp;|&nbsp; <a href="#anleitungen">Anleitungen</a> &nbsp;|&nbsp; <a href="README.en.md">English</a></p>

# TeleFlow, das Hauptprogramm

TeleFlow verarbeitet Aufnahmen von OnlineTVRecorder. Neue Aufnahmen erscheinen von selbst in der Liste, und „Starten“ bearbeitet alle angehakten nacheinander.

| Dekodieren | Schneiden | Weitermachen |
|---|---|---|
| Aus `.otrkey` und `.otr2` wird ein normales Video. | Die passende Schnittliste kommt von cutlist.at. TeleFlow schneidet bildgenau und berechnet nur die Bilder an den Schnittstellen neu. | Von TeleFlow aus öffnest du auch TeleCut und TeleMedia. |

<p align="center"><img src="Bilder/TeleFlow-Deutsch.png" width="850" alt="Das Hauptfenster von TeleFlow mit einer Liste von Aufnahmen und ihrem Fortschritt"></p>

# Zusatzprogramme

Beide sind freiwillig. Liegen sie neben `TeleFlow.exe`, erscheinen in TeleFlow die Knöpfe dafür.

<table>
<tr>
<td width="50%" valign="top">
<h3><img src="Bilder/TeleCut-Symbol.png" width="28" align="top" alt=""> TeleCut</h3>
<p>Für Aufnahmen ohne passende Schnittliste: Setze die Schnitte selbst, bildgenau und mit nur einem Knopf. TeleFlow schneidet danach den Film.</p>
<p><b>In TeleFlow:</b> „Selbst schneiden“ beim Film</p>
<a href="Bilder/TeleCut-Deutsch.png"><img src="Bilder/TeleCut-Deutsch.png" alt="TeleCut mit Vorschaubild, Abschnitten und Zeitleiste"></a>
<p><a href="https://github.com/Spindizzy2000/TeleFlow-Download/raw/main/TeleCut.exe"><img src="Bilder/Knopf-TeleCut-Deutsch.png" width="207" alt="TeleCut herunterladen"></a></p>
</td>
<td width="50%" valign="top">
<h3><img src="Bilder/TeleMedia-Symbol.png" width="28" align="top" alt=""> TeleMedia</h3>
<p>Für die fertigen Filme: Gibt ihnen ordentliche Namen, legt jeden in seinen Ordner und holt Beschreibung und Bilder dazu.</p>
<p><b>In TeleFlow:</b> „TeleMedia“ oben im Fenster</p>
<a href="Bilder/TeleMedia-Deutsch.png"><img src="Bilder/TeleMedia-Deutsch.png" alt="TeleMedia mit erkannten Filmen und den gefundenen Bildern"></a>
<p><a href="https://github.com/Spindizzy2000/TeleFlow-Download/raw/main/TeleMedia.exe"><img src="Bilder/Knopf-TeleMedia-Deutsch.png" width="225" alt="TeleMedia herunterladen"></a></p>
</td>
</tr>
</table>

# Einrichten

1. Installiere die [.NET 10 Desktop Runtime (x64)](https://dotnet.microsoft.com/download/dotnet/10.0) von Microsoft.
2. Lege `TeleFlow.exe` in einen eigenen Ordner, dazu `TeleCut.exe` und `TeleMedia.exe`, wenn du sie nutzen möchtest.
3. Lege FFmpeg und den OTR-Decoder in den Ordner `Programme`. Sie stammen von anderen Anbietern und sind hier nicht enthalten.

```
TeleFlow\
|-- TeleFlow.exe            Hauptprogramm
|-- TeleCut.exe             freiwillig
|-- TeleMedia.exe           freiwillig
`-- Programme\
    |-- ffmpeg\             ffmpeg.exe, ffprobe.exe
    `-- OTR-Decoder\        otr_decoder.exe
```

4. Starte TeleFlow und wähle unter „Einstellungen“ deine Ordner.
5. Nur für TeleMedia: Trage dort unter „Einstellungen“ einen kostenlosen eigenen Schlüssel von [TMDB](https://www.themoviedb.org/settings/api) ein. Für Clear Art, Disc und Banner brauchst du zusätzlich einen Schlüssel von [fanart.tv](https://fanart.tv/get-an-api-key/).

**Updates:** Neue Versionen meldet der Knopf „Info“. TeleFlow aktualisiert dort sich selbst und TeleCut. TeleMedia aktualisiert sich in seinem eigenen Info-Fenster.

# Anleitungen

| Programm | PDF |
|---|---|
| **TeleFlow** | [Deutsch](https://github.com/Spindizzy2000/TeleFlow-Download/raw/main/Anleitungen/TeleFlow-Anleitung-Deutsch.pdf), [English](https://github.com/Spindizzy2000/TeleFlow-Download/raw/main/Anleitungen/TeleFlow-Guide-English.pdf) |
| TeleCut | [Deutsch](https://github.com/Spindizzy2000/TeleFlow-Download/raw/main/Anleitungen/TeleCut-Anleitung-Deutsch.pdf), [English](https://github.com/Spindizzy2000/TeleFlow-Download/raw/main/Anleitungen/TeleCut-Guide-English.pdf) |
| TeleMedia | [Deutsch](https://github.com/Spindizzy2000/TeleFlow-Download/raw/main/Anleitungen/TeleMedia-Anleitung-Deutsch.pdf), [English](https://github.com/Spindizzy2000/TeleFlow-Download/raw/main/Anleitungen/TeleMedia-Guide-English.pdf) |

<sub>Die Bilder zeigen Beispieldaten. This product uses the TMDB API but is not endorsed or certified by TMDB.</sub>
