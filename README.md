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
