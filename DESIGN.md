# DESIGN.md – Mindmap „Cyber-Angriffe“

Seite für den Tag der offenen Tür der BBS II Wolfsburg. Zielgruppe: Schülerinnen, Schüler und Eltern, am Infostand-Bildschirm und am eigenen Handy.

**Richtung:** schwarz, ruhig, mit Tiefe statt Deko. Der Hintergrund ist echtes Schwarz mit einem feinen 32-px-Raster und ganz leichtem Rauschen – sonst nichts. Die Karten sind Glasflächen, jede ganz leicht in der Farbe ihres Zweigs getönt, sodass die Farbe die Gliederung trägt und nicht ein einzelner Akzentton. Das Zentrum ist das einzige dauerhaft bewegte Element: eine schwarze Kugel mit einem dünnen Lichtbogen, der langsam am Rand entlangläuft. Jeder Zweig hat eine eigene Farbwelt: Phishing Cyan, Ransomware Rot-Pink, DDoS Gelb. Keine Emojis, keine Neonflächen.

Es gibt nur ein Thema (dunkel). Alle Tokens stehen als CSS-Variablen in `main.html` unter `:root`.

## Farbe

| Token | Wert | Rolle |
|---|---|---|
| `--bg` | `#000000` | Seitenhintergrund |
| `--grid` | Weiß 4,5 % | feines 32-px-Raster, zum Rand ausgeblendet |
| `--surface` | Weiß 4,5 % | Grundton der Glaskarten (durchsichtig) |
| `--surface-solid` | `#0A0C10` | Detail-Panel (deckend, damit nichts durchscheint) |
| `--border` | Weiß 11 % | Kartenrahmen, Trennlinien |
| `--text` | `#F2F4F8` | Text |
| `--muted` | `#8B94A5` | Nebentext |
| `--primary` | `#7FB2FF` | Fokusring, Linien vom Zentrum, Links |
| `--center-a` / `--center-b` | `#4C8DFF` / `#0A1020` | Lichtbogen und Kern des Zentrums, Text darauf weiß |
| `--phishing` | `#2DD4E6` | Zweig Phishing (Cyan) |
| `--ransomware` | `#FF5D7E` | Zweig Ransomware (Rot-Pink) |
| `--ddos` | `#FFC53D` | Zweig DDoS (Gelb) |

Jede Zweigfarbe hat vier Einsätze: Linie (voll), Kartenfläche (8 % getönt, bei Hover 16 %), Rahmen (20 %, bei Hover 62 %) und Icon (`--ink` = Zweigfarbe zu 78 % mit `--text` gemischt). Text bleibt immer `--text`, mindestens 4,5 : 1 auf Schwarz.

## Typografie

- Systemschrift (`system-ui`: Segoe UI unter Windows, San Francisco auf Apple-Geräten). Kein Laden von Google Fonts, weil dabei die IP-Adresse an Google geht (DSGVO).
- Skala: 13 · 15 · 16 · 18 · 22 · 26 px.
  - 22 px/700 Zentrum, 18 px/700 Zweige, 15 px/600 Unterpunkte
  - 16 px/400 Fließtext im Panel (Zeilenhöhe 1,55, höchstens 70 Zeichen), 26 px/700 Panel-Titel, 13–14 px Nebentext
- Satzschreibung, keine Versalien.

## Abstände

4-px-Raster: 4, 8, 12, 16, 20, 24, 32, 48. Innenabstand der Karten 10–16 px, Abstand zwischen Karten mindestens 12 px, Abstand zum Rand mindestens 20 px (Desktop) bzw. 16 px (Handy).

## Form und Tiefe

| Token | Wert | Rolle |
|---|---|---|
| `--r-card` | 12 px | alle Karten |
| `--r-badge` | 8 px | Icon-Kacheln |
| `--r-panel` | 16 px | Detail-Panel |
| `--shadow-1` | weich, 2 Ebenen | Karte in Ruhe |
| `--shadow-2` | weich, größer | Karte bei Hover, Panel |

Die Karten liegen als Glas (`backdrop-filter: blur(10px)`) über dem Raster. Bei Hover kommt zum Schatten ein Schein in der Zweigfarbe (22 %).

## Bewegung

| Token | Wert | Einsatz |
|---|---|---|
| `--dur-1` | 200 ms | Hover, Druck, Linien-Leuchten |
| `--dur-2` | 300 ms | Panel, Abdunkeln |
| `--dur-3` | 400 ms | Linien zeichnen, Karten erscheinen |
| Layout-Wechsel | 380 ms | Fokus auf einen Zweig, Aufklappen am Handy (in JS, gleiche Kurve) |
| Staffelung | 40 ms + 55 ms je Karte | die fünf Unterpunkte des geöffneten Zweigs laufen nacheinander ein – am Desktop wie am Handy |
| `--ease-out` | `cubic-bezier(.22,1,.36,1)` | alles, was erscheint oder sich bewegt |
| `--ease-in-out` | `cubic-bezier(.65,0,.35,1)` | Atmen des Zentrums (4,8 s) |
| Lichtbogen | 9 s linear, endlos | dünner Bogen am Rand des Zentrums |
| Datenpuls | 1,1 s linear, endlos | läuft auf den Linien des berührten Zweigs |
| Panel-Inhalt | 420 ms, 45 ms versetzt | Stichpunkte laufen beim Öffnen gestaffelt ein |

**Ablauf beim Laden:** Zuerst erscheint das Zentrum. Dann wächst ein Zweig nach dem anderen: Die Linie zeichnet sich, die Karte erscheint, danach folgen ihre fünf Unterpunkte gestaffelt.

Bei `prefers-reduced-motion` entfallen der Lade-Ablauf und das Pulsieren, Layout-Wechsel passieren sofort.

## Startbild

Vor der Mindmap läuft ein Startbild auf Schwarz: drei Zahlen aus dem Jahr 2025, eine nach der anderen. Absteigend sortiert — 47,1 Mio. DDoS, 3,8 Mio. Phishing, 8.146 Ransomware-Opfer. Die Zahl schrumpft, während die Schwere wächst; das ist die Aussage des Bildes.

- **Die Zahl ist das Design:** `clamp(44px, 9.5vw, 168px)`, 700, Laufweite −0,035 em, zwingend `font-variant-numeric: tabular-nums` — ohne Tabellenziffern zappeln die Stellen beim Hochzählen.
- **Struktur:** 2 px Strich links in der Farbe des Zweigs, zu dem die Zahl gehört. Das ist die einzige Farbe im Startbild und verbindet es mit der Mindmap dahinter. Alles linksbündig, Block mittig, höchstens 1200 px breit.
- **Keine Überschrift.** Jeder Satz nennt Zahl, Quelle und Jahr selbst.
- **Im Querformat** (Höhe unter 520 px) stehen die drei Zahlen nebeneinander statt untereinander, sonst liefe die erste oben aus dem Bild. Zur Sicherheit ist das Startbild außerdem scrollbar.
- **Ablauf:** Zeile fliegt ein (460 ms), zählt dann 1700 ms von 0 hoch (`1 − (1 − t)^2,4`, bremst weich aus). Erst wenn sie fertig ist, folgt nach 150 ms die nächste. Danach zählt jede Zahl mit ihrer echten Rate weiter: DDoS sichtbar, Phishing alle 8 s, Ransomware praktisch stillstehend. Das Ganze dauert 8,4 s.
- **Überspringen:** Klick, Tipp oder Taste. In den ersten 800 ms absichtlich wirkungslos, damit ein Fingerabdruck vom vorigen Besucher das Startbild nicht sofort wegklickt.
- **Bei `prefers-reduced-motion`** stehen die Endzahlen sofort, nach 2,5 s folgt die Mindmap.
- **Mindmap ist währenddessen `visibility: hidden`** (`.splashing`). Sonst zeichnet der Browser hinter dem Startbild weiter 19 Karten mit Blur und Schlagschatten, und die Zahlen laufen ruckelig — auf 2560 × 1440 war die Einblendung dadurch sechsmal zu langsam.

Zahlen und Quellen: Cloudflare (DDoS 2025), APWG (Phishing 2025), ransomware.live (Leak-Seiten-Opfer 2025).

## Erklär-Szenen

Tippt man auf einen Zweig, läuft vor dem Aufklappen eine kurze Szene, die zeigt, wie der Angriff funktioniert. Danach öffnet sich der Zweig wie gewohnt.

- **Aufbau:** volle schwarze Fläche, darauf eine SVG-Zeichnung (360 × 200) in der Farbe des Zweigs, darunter der Name des Zweigs und ein Satz, der die Szene erklärt. Höchstens 520 px breit, die Zeichnung höchstens 46 % der Bildhöhe, damit sie auch quer aufs Handy passt.
- **Die Szenen**, jede in drei Takten:
  - **DDoS** (2,5 s): Punkte von überall schießen auf einen Server, er füllt sich, das Licht blinkt, er wackelt. Ein weißer Punkt – ein echter Besucher – bleibt vor dem Server mit einem ✕ stehen. Weiß ist hier die einzige zweite Farbe und steht für den Menschen.
  - **Phishing** (3,25 s): Mail fliegt ein und wird angetippt, eine falsche Login-Seite erscheint, das Passwort füllt sich Punkt für Punkt, ein Schlüssel fliegt zum Angelhaken und wird aus dem Bild gezogen.
  - **Ransomware** (2,9 s): sechs Dateien werden nacheinander gesperrt, dann erscheint die Forderung mit €-Münze und ablaufendem Countdown-Balken.
- **Nur CSS-Animationen** auf den SVG-Teilen, kein JavaScript-Bildtakt. Die Szene schließt ein Timer 600 ms nach ihrem Ende – auch wenn der Browser Animationen drosselt, öffnet sich der Zweig immer.
- **Bedienung:** Tipp oder beliebige Taste überspringt und öffnet den Zweig. Esc bricht ab, der Zweig bleibt zu. Die Szene läuft nur beim direkten Tipp auf einen Zweig in der Mindmap, nicht bei „Weiter" im Panel und nicht beim zweiten Tipp, der das Panel öffnet.
- **Bei `prefers-reduced-motion`** entfällt die Szene, der Zweig öffnet sofort.
- Die Fläche ist bewusst deckend statt durchscheinend: die durchscheinende Mindmap kollidierte mit der Zeichnung, und so muss der Browser die Karten dahinter nicht mitzeichnen.

## Tippflächen

Auf Touch-Bildschirmen (`pointer: coarse`) und unter 760 px Breite sind alle Knöpfe mindestens 44 px hoch, der GitHub-Link hat eine unsichtbar vergrößerte Tippfläche. An die Touch-Erkennung gekoppelt statt nur an die Breite, weil ein Handy quer über 760 px breit ist.

## Komponenten

- **Zentrum:** Kreis 176 px (Handy 120 px), schwarzer Kern mit Verlauf zu `--center-b`, weißer Text, Haarlinie am Rand und ein dünner Lichtbogen, der in 9 s einmal herumläuft. Dazu ein sehr langsames Atmen des Scheins.
- **Zweig-Karte:** 18 px/700, Icon-Kachel 40 px, Rahmen leicht in der Zweigfarbe getönt.
- **Unterpunkt-Karte:** 15 px/600, Icon-Kachel 32 px.
- **Verbindungen:** kubische Bézier-Kurven, 2 px. Verlauf vom Zentrum (`--primary`) zur Zweigfarbe bzw. von voller zu 55 % Zweigfarbe. Am Handy laufen sie über eine Schiene links.
- **Zustände:**
  - Hover/Fokus: Karte skaliert auf 1,04 mit `--shadow-2` und einem Schein in der Zweigfarbe, die angeschlossenen Linien werden dicker, leuchten und ein Puls läuft auf ihnen entlang.
  - Druck: 0,98.
  - Tastaturfokus: 2 px Ring in `--primary`, 3 px Abstand.
  - Aktiv (Panel offen): Rahmen in der Zweigfarbe.
- **Fokus-Ansicht (Desktop):** Ein Klick auf einen Zweig schiebt das Zentrum nach links. Die anderen Zweige schrumpfen (0,85) und dimmen (55 %), ihre Unterpunkte klappen ein. Die fünf Unterpunkte des gewählten Zweigs stehen im Bogen rechts daneben. Zurück geht es mit „Zur Übersicht“, über das Zentrum oder mit Esc.
- **Handy:** Akkordeon. Immer nur ein Zweig ist offen, alle Flächen sind mindestens 44 px hoch. In der Kopfzeile entfallen der Untertitel, der Strich und der Hinweistext, das Logo wird kleiner.
- **Detail-Panel:** Desktop als Schublade von rechts (max. 480 px), Handy als Sheet von unten. Schließen mit X, Klick daneben oder Esc. Unten „Zurück: …“ und „Weiter: …“.
- **Kopfzeile:** bleibt beim Scrollen oben stehen, mit Haarlinie nach unten und leicht durchsichtigem Hintergrund. Links das Schullogo, dann ein senkrechter Strich, dann der Titel der Veranstaltung.
- **Schullogo:** wird von der Schulseite geladen (`https://bbs2-wolfsburg.de/iserv/logo/logo.77336581.jpg`), nicht aus dem Ordner. Weil es ein JPEG mit weißer Fläche ist, liegt es auf einem hellen Schild. Gezeigt wird nur die Wortmarke: das Bild ist 2059 × 961 px, die Wortmarke „BBS II / Wolfsburg“ belegt davon 1492 × 747 px, der Rest wird abgeschnitten (`overflow: hidden`, Bildbreite 110 px, Ausschnitt 80 × 40 px). Lädt das Bild nicht, zeigt die Kopfzeile stattdessen den Schriftzug „BBS II Wolfsburg“ (`.brand.failed`).
- **Zahlen im Übersichts-Panel:** drei aktuelle Kennzahlen, Zahl 26 px/700 mit Tabellenziffern über einer Zeile Fließtext, getrennt durch Haarlinien. Keine Kacheln, keine Farbflächen.
- **Buttons:** sekundär mit Rahmen, ruhig nur mit Text.

## Symbole

Eigene Linien-Icons als Inline-SVG (24-px-Raster, 1,75 px Strich, `currentColor`): Netzwerk, Angelhaken, Schloss, Wellen, Zielscheibe, Lupe, Warndreieck, Schild, Zeitung.
