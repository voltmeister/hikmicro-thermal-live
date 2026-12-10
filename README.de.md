# Thermal Live für HIKMICRO

[English](README.md) · **Deutsch**

**Livebild, Schnappschüsse, Videoaufnahme und Zeitraffer** von HIKMICRO-Wärmebildkameras per USB – im Browser, unter macOS, Windows und Linux. Die Streaming-Software von HIKMICRO, die nur unter Windows läuft, wird nicht gebraucht. Eine einzige HTML-Datei: keine Installation, kein Server, kein Konto. Das Kamerabild verlässt deinen Computer nicht.

**[▶ App öffnen](https://voltmeister.github.io/hikmicro-thermal-live/)** · oder [HTML-Datei herunterladen](https://github.com/voltmeister/hikmicro-thermal-live/releases/latest) und lokal öffnen

![Screenshot](docs/screenshot-de.png)

> **Inoffizielles Tool – nicht mit HIKMICRO verbunden.**

## Getestet mit

**HIKMICRO B10** (Firmware V5.5.62) unter macOS mit Chrome.

Andere HIKMICRO-Handkameras mit *USB Cast Screen* (z. B. **B20**) melden sich ebenfalls als normale USB-Kamera (UVC) an und sollten funktionieren, sind aber ungetestet. Sieht das Bild verwürfelt oder falsch aus, die *Block-Korrektur* ausschalten – und bitte das Modell als Issue melden.

## Erste Schritte

1. Kamera per USB anschließen.
2. An der Kamera als USB-Modus **USB Cast Screen** wählen (bei älterer Firmware: *More Settings → USB Cast Screen*).
3. App öffnen, **Kamera starten** klicken und den Kamerazugriff erlauben.

Über `https://` (z. B. der Link oben) merkt sich der Browser die Freigabe, und die Kamera startet beim nächsten Mal automatisch. Speicherordner und Installation als App funktionieren nur in Chrome/Edge.

| Browser | Status |
|---|---|
| Chrome, Edge (Desktop) | ✅ mit Chrome getestet; Aufnahme als MP4 |
| Safari, Firefox | sollte funktionieren, ungetestet (Firefox nimmt WebM auf; kein Speicherordner) |

## Funktionen

- **Livebild** mit *Block-Korrektur*: Die B10 sendet ihr Hochkant-Display bei 320 × 240 in vertauschten 16×16-Blöcken – das Tool sortiert sie zurück.
- **Schnappschuss** (PNG), **Videoaufnahme** (MP4 oder WebM), **Intervallbilder und Zeitraffer-Video**.
- **Einblendung** unter dem Bild: Datum, Uhrzeit und eine Notiz (zwei Zeilen) – in Schnappschüssen, Videos und Zeitraffer enthalten.
- **Bildansicht**: blendet alle Bedienelemente aus, z. B. für Bildschirmaufnahmen oder Präsentationen.
- Drehen, Spiegeln, Glätten, **Speicherordner** (Dateien landen direkt dort statt im Download-Ordner).
- Findet die HIKMICRO-Kamera automatisch (USB-Kennung `2bdf`), auch wenn der Rechner eine eingebaute Kamera hat; verbindet sich nach dem Abstecken wieder.
- **Deutsch und Englisch**, Hell-/Dunkelmodus.
- Tastatur: `S` Schnappschuss, `Leertaste` Aufnahme, `F` Vollbild, `B` Bildansicht, `Esc` zurück.

## Gut zu wissen

- Per USB überträgt die Kamera nur **ihr Display als komprimiertes Video** – mit allen Einblendungen, aber **ohne Temperaturdaten**. Für Auswertungen die auf der Kamera gespeicherten Fotos verwenden, z. B. mit dem [Thermal Analyzer für HIKMICRO](https://github.com/voltmeister/hikmicro-thermal-analyzer).
- Das Bild ist wegen der Kompression (MJPEG) etwas unschärfer als auf dem Kameradisplay. Leichte Linien an den Blockgrenzen stammen aus der Kompression der Kamera und lassen sich nicht ganz entfernen.
- **Livebild in anderen Programmen** (Zoom, Teams …): das Browserfenster in [OBS Studio](https://obsproject.com) als Fensteraufnahme einbinden (am besten in der *Bildansicht*) und die virtuelle Kamera von OBS starten.
- Warum QuickTime und andere Programme kein Bild zeigen: Sie fordern meist 640 × 480 an, und dabei liefert die Kamera nur ein leeres (grünes) Bild. Es funktioniert nur bei 320 × 240 – das Tool fordert genau das an.

## Daten und Datenschutz

Das Kamerabild wird ausschließlich lokal im Browser verarbeitet und nirgendwohin übertragen. Das Tool lädt keine externen Inhalte, setzt keine Cookies und nutzt kein Tracking. Gespeichert werden nur Einstellungen im Browser (`localStorage`, Schlüssel `hmlive.settings`).

## Entwicklung

Alles steckt in [`index.html`](index.html) (HTML, CSS, JavaScript, kein Build-Schritt, keine Abhängigkeiten). [`manifest.webmanifest`](manifest.webmanifest), [`sw.js`](sw.js) und [`icons/`](icons) machen daraus eine installierbare, offline nutzbare App, wenn sie über https ausgeliefert wird.

Block-Korrektur in Kürze: Die Kamera liefert ein 240 × 320 Hochkantbild als 320 × 240 Frame. Die 300 Blöcke à 16 × 16 Pixel kommen in Lesereihenfolge des Hochkantbilds (15 pro Zeile), liegen aber mit 20 pro Zeile im Frame. Das Tool liest den Frame pixelgenau über ein Canvas und kopiert jeden Block an seinen Platz zurück.

Fehlermeldungen und Pull Requests sind willkommen – bitte Kameramodell und Firmware-Version angeben.

## Siehe auch

- [Thermal Analyzer für HIKMICRO](https://github.com/voltmeister/hikmicro-thermal-analyzer) – die radiometrischen Fotos der Kamera auswerten: Temperatur je Pixel, Messungen, Berichte.

## Lizenz

[MIT](LICENSE) © 2026 Daniel Ettenhuber ([voltmeister.de](https://voltmeister.de/))

„HIKMICRO“ ist eine Marke des jeweiligen Inhabers. Dieses Projekt ist nicht mit HIKMICRO verbunden und wird nicht von HIKMICRO unterstützt.
