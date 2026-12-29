# TeleFlow und TeleCut

Zwei kostenlose Windows-Programme für Aufnahmen von OnlineTVRecorder, von Spindizzy.

- **TeleFlow** dekodiert Aufnahmen (`.otrkey`, `.otr2`), holt die Schnittliste von cutlist.at und schneidet bildgenau.
- **TeleCut** ist der Editor für eigene Schnittlisten. TeleFlow öffnet ihn über „Selbst schneiden“.

Beide Programme gibt es auf Deutsch und Englisch. *Both programs are available in German and English.*

## Einrichten

1. Die [.NET 10 Desktop Runtime (x64)](https://dotnet.microsoft.com/download/dotnet/10.0) installieren.
2. `TeleFlow.exe` und `TeleCut.exe` in einen eigenen Ordner legen.
3. FFmpeg und den OTR-Decoder dazulegen. Sie stammen von anderen Anbietern und sind hier nicht enthalten:

```
TeleFlow\
|-- TeleFlow.exe
|-- TeleCut.exe
`-- Programme\
    |-- ffmpeg\         ffmpeg.exe, ffprobe.exe
    `-- OTR-Decoder\    otr_decoder.exe
```

Neue Versionen zeigt TeleFlow unter „Info“ an und installiert sie dort auf Knopfdruck.

# TeleMedia

Ein eigenes, kostenloses Windows-Programm für die fertigen Filme, auf Deutsch und Englisch. Es benennt sie um, legt jeden in seinen Ordner und holt Beschreibung (`.nfo`) und Bilder dazu. In der Liste sieht man sofort, bei welchem Film noch etwas fehlt.

*TeleMedia renames finished films, puts each one in its own folder and adds details (`.nfo`) and artwork. Available in German and English.*

1. Die [.NET 10 Desktop Runtime (x64)](https://dotnet.microsoft.com/download/dotnet/10.0) installieren, falls noch nicht vorhanden.
2. [`TeleMedia.exe`](https://github.com/Spindizzy2000/TeleFlow-Download/raw/main/TeleMedia.exe) in einen eigenen Ordner oder neben `TeleFlow.exe` legen. Neben TeleFlow findet es auch dessen FFmpeg und liest damit Länge, Bild und Ton der Filme.
3. Unter „Einstellungen“ die Ordner wählen und einen kostenlosen eigenen Schlüssel von [TMDB](https://www.themoviedb.org/settings/api) eintragen. Für Clear Art, Disc und Banner geht zusätzlich ein Schlüssel von [fanart.tv](https://fanart.tv/get-an-api-key/).

Neue Versionen zeigt TeleMedia unter „Info“ an und installiert sie dort auf Knopfdruck.

This product uses the TMDB API but is not endorsed or certified by TMDB.
