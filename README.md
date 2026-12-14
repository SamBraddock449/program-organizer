# Program Organizer

Verschiebt portable Programme und Ordner von einem Laufwerk auf ein anderes, zum Beispiel von C: nach D:, wenn die Systemplatte voll wird. Vorher gibt es immer eine Vorschau, und nach dem Umzug kannst du ihn zurückholen.

Windows 10/11, Oberfläche auf Deutsch. Keine Installation, keine Adminrechte.

## Starten

1. Unter **Releases** die Datei `Program-Organizer-<Version>.zip` herunterladen und entpacken.
2. `Program-Organizer-<Version>.exe` doppelklicken. Das war's. Python brauchst du dafür nicht.

Die EXE ist nicht signiert. Windows SmartScreen kann deshalb warnen ("Der Computer wurde durch Windows geschützt"). Dann auf "Weitere Informationen" und "Trotzdem ausführen". Du vertraust damit dem Konto dieses Projekts: Vergleiche die SHA-256-Prüfsumme der EXE (nicht der ZIP), sie steht bei jedem Release.

## So benutzt du es

1. **Suchen.** Tippe den Namen eines Programms ins Suchfeld. Gesucht wird auf allen Laufwerken, nur lesend. Oder "Platz schaffen" öffnen und sagen, wie viel Platz du brauchst.
2. **Prüfen.** Wähle, was umziehen soll, und ein Ziel. "Verschieben" zeigt zuerst eine Vorschau: was kopiert wird, wie viel Platz es braucht, was gesperrt ist und warum.
3. **Umziehen.** Erst wenn du bestätigst, wird kopiert. Jede Datei wird per SHA-256 mit dem Original verglichen. Nur wenn alles stimmt, wird das Original entfernt. Unter "Zurück" machst du den Umzug rückgängig.

Beim ersten Start steht "Trockenübung" an: Es wird nichts verändert, bis du "Echt verschieben" einschaltest und das Wort `ECHT` tippst. Das gilt nur, bis du das Programm schließt.

## Was geschützt ist

- Windows, `Program Files`, `ProgramData`, Laufwerkswurzeln, dein Benutzerprofil, AppData, Netzwerkpfade und Obsidian-Ordner werden nie verschoben.
- Verknüpfungen, Cloud-Platzhalter (zum Beispiel OneDrive) und verschlüsselte Dateien werden nicht angefasst.
- Dateien, die gerade ein Programm benutzt, blockieren die Vorschau. Das Programm beendet nie einen Prozess.
- Bleibt die Quelle gesperrt, bleiben Quelle und Kopie erhalten.
- Jeder Umzug schreibt ein Protokoll nach `%USERPROFILE%\.program-organizer\runs`. Daraus entstehen Verlauf, Zettel und Rückgängig.
- Außer der Update-Anfrage an GitHub (nur wenn du sie einschaltest) wird nichts gesendet. Der Fehlerbericht bleibt auf deinem Rechner und enthält keine Pfade.

## Updates

Auf Wunsch fragt das Programm beim Start einmal bei GitHub, ob es eine neue Version gibt (Standard: aus; im Menü einschaltbar), und zeigt dann nur einen Hinweis mit dem Link zur Release-Seite. Es lädt nichts herunter und installiert nichts selbst. Neue Versionen holst du dir von dort von Hand. Die SHA-256-Prüfsumme der EXE steht bei jedem Release; vergleiche sie vor dem ersten Start.

Gesendet wird nur diese Anfrage an GitHub (und nur, wenn eingeschaltet), keine Pfade, Namen oder Rechnerdaten.

## Was noch nicht getestet ist

Die Selbsttests und die automatischen Tests laufen mit nachgestellten Daten in Temp-Ordnern. Noch nicht an echter Hardware ausprobiert: zwei echte Laufwerke, USB-Stick abziehen und wieder anstecken, FAT32/exFAT, Netzlaufwerke, ein wirklich volles Laufwerk. Mach vor dem ersten großen Umzug eine Sicherung.

## Probleme melden

Bitte als [Issue](../../issues) mit:

- Was du gemacht hast und was passiert ist
- Ein Screenshot der Meldung
- Der Code aus der Meldung, falls einer da ist (zum Beispiel `PO-104`)
- Windows-Version und ob das Laufwerk intern, USB oder Netz ist

Bitte keine Pfade oder Namen posten, die du nicht zeigen willst.

## Lizenz

Alle Rechte vorbehalten.
