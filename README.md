# Cyber-Angriffe – Mindmap

Eine interaktive Mindmap zum Thema Cyber-Angriffe, gebaut für den **Tag der offenen Tür der BBS II Wolfsburg**.

Sie läuft auf dem Bildschirm am Infostand genauso wie auf dem Handy der Besucherinnen und Besucher. In der Mitte steht das Thema, darum herum die drei Zweige **Phishing**, **Ransomware** und **DDoS-Angriffe**. Jeder Zweig hat fünf Unterpunkte: Arten von Angriffen, Ursachen, Folgen, Schutzmaßnahmen und bekannte Beispiele. Ein Klick öffnet die Details.

**[→ Mindmap öffnen](https://devdanny21.github.io/Tag_offener_Tuer/)**

## Was drin steckt

- **Ein Startbild mit drei Zahlen**, die nacheinander von 0 hochzählen und danach mit ihrer echten Rate weiterlaufen: 47.100.000 DDoS-Angriffe (Cloudflare), 3.800.000 Phishing-Angriffe (APWG) und 8.146 Ransomware-Opfer auf Leak-Seiten — alle aus dem Jahr 2025. Ein Tipp überspringt es.
- **Eine kurze Erklär-Animation pro Angriff**: Wer auf einen Zweig tippt, sieht zuerst in zwei bis drei Sekunden, wie der Angriff abläuft – Server unter Dauerbeschuss, ein Passwort am Angelhaken, Dateien, die nacheinander gesperrt werden.
- **Drei Zweige, 15 Unterpunkte**, alle auf Deutsch und für Schülerinnen, Schüler und Eltern geschrieben – ohne Fachjargon.
- **Aktuelle Zahlen und Fälle**: 1.041 angezeigte Ransomware-Fälle des BKA für 2025, 4,25 Mio. € Durchschnittskosten eines Datenlecks (IBM, 2026), der Angriff auf Jaguar Land Rover und auf die Check-in-Systeme der Flughäfen Berlin, Brüssel, Dublin und Heathrow (2025) sowie der Schlag gegen die Erpressergruppe „Akira" (2026).
- **Zwei Ansichten**: Am Desktop ordnen sich die Karten im Kreis an und ein Klick auf einen Zweig schiebt ihn in den Fokus. Am Handy wird daraus ein Akkordeon.
- **Vollbild-Knopf** für den Bildschirm am Infostand.

## Bedienung

| Eingabe | Was passiert |
|---|---|
| Klick auf einen Zweig | Kurze Animation, wie der Angriff abläuft – danach rückt der Zweig in den Fokus und seine Unterpunkte klappen auf. Ein Tipp überspringt die Animation, `Esc` bricht ab |
| Klick auf einen Unterpunkt | Das Detail-Panel öffnet sich |
| `←` / `→` | Voriger / nächster Punkt im Panel |
| `Esc` | Panel schließen, danach zurück zur Übersicht |
| Tab | Durch alle Karten, mit sichtbarem Fokusring |

## Technik

[![Skills](https://skillicons.dev/icons?i=html,css,js,git,github,vscode&theme=dark)](https://skillicons.dev)

Eine einzige Datei, `main.html`, ohne Build-Schritt und ohne Framework:

- **Kein Framework, keine Abhängigkeiten.** Reines HTML, CSS und JavaScript.
- **Keine Google Fonts.** Die Seite nutzt die Systemschrift, damit beim Laden keine IP-Adressen an Dritte gehen (DSGVO).
- **Eigenes Layout in JavaScript**: Die Karten werden gemessen, im Kreis platziert und anschließend auseinandergeschoben, bis sich nichts mehr überlappt und alles im Bild bleibt. Passt es nicht, schaltet die Seite selbst auf die Handy-Ansicht um.
- **Verbindungen als SVG-Bézierkurven** mit Farbverlauf vom Zentrum zur Zweigfarbe.
- **Icons als Inline-SVG**, selbst gezeichnet auf einem 24-px-Raster.
- **Barrierefrei**: Tastaturbedienung, sichtbarer Fokusring, Kontrast mindestens 4,5 : 1, und bei `prefers-reduced-motion` stehen die Animationen still.

Das Schullogo wird von der Seite der BBS II geladen, nicht aus diesem Repo. Ist es nicht erreichbar, zeigt die Kopfzeile stattdessen den Schriftzug.

Wie die Seite aussehen soll – Farben, Schrift, Abstände, Bewegung – steht in **[DESIGN.md](DESIGN.md)**.

## Starten

Die Datei braucht keinen Server. Repo klonen oder herunterladen und `main.html` im Browser öffnen:

```bash
git clone https://github.com/devdanny21/Tag_offener_Tuer.git
cd Tag_offener_Tuer
```

Inhalte ändern: Alle Texte stehen oben im `<script>`-Block in `main.html` in den Objekten `CENTER` und `TOPICS`. Dort reicht es, die Zeichenketten zu bearbeiten – am Layout muss nichts angepasst werden.

## Team

Konzept, Inhalte und Code von **Danny**, **Finn** und **Luca**.

## Lizenz

Apache-Lizenz 2.0 – siehe [LICENSE](LICENSE).

© 2027 Danny, Luca und Finn
