# DESIGN.md – Mindmap „Cyber-Angriffe“

Seite für den Tag der offenen Tür der BBS II Wolfsburg. Zielgruppe: Schülerinnen, Schüler und Eltern, am Infostand-Bildschirm und am eigenen Handy.

**Richtung:** ruhig und seriös, mit Tiefe statt flacher Fläche. Der Hintergrund hat ein sanftes Licht in der Mitte, ein feines Raster und leichtes Rauschen. Das Zentrum ist der einzige leuchtende Punkt. Jeder Zweig hat eine eigene Farbwelt: Phishing Cyan, Ransomware Rot-Pink, DDoS Gelb. Keine Emojis, keine Neonflächen.

Alle Tokens stehen als CSS-Variablen in `main.html` (`:root` hell, `prefers-color-scheme: dark` dunkel).

## Farbe

| Token | Hell | Dunkel | Rolle |
|---|---|---|---|
| `--bg` | `#EEF2F7` | `#0B1018` | Seitenhintergrund am Rand |
| `--bg-glow` | `#FFFFFF` | `#17243B` | Lichtfleck in der Mitte (radialer Verlauf) |
| `--grid` | Primär 7 % | Primär 6 % | feines 32-px-Raster, zum Rand ausgeblendet |
| `--surface` | `#FFFFFF` | `#141C28` | Karten, Detail-Panel |
| `--border` | `#D9E0EA` | `#273345` | Kartenrahmen, Trennlinien |
| `--text` | `#121A26` | `#E8EDF4` | Text |
| `--muted` | `#556274` | `#9BA8BA` | Nebentext |
| `--primary` | `#2563C9` | `#6EA8FF` | Fokusring, Linien vom Zentrum, Links |
| `--center-a` / `--center-b` | `#2E6BD6` / `#1A3A85` | gleich | Verlauf des Zentrumsknotens, Text darauf weiß |
| `--phishing` | `#0891B2` | `#22D3EE` | Zweig Phishing (Cyan) |
| `--ransomware` | `#E11D48` | `#FB7185` | Zweig Ransomware (Rot-Pink) |
| `--ddos` | `#C58A00` | `#FACC15` | Zweig DDoS (Gelb) |

Jede Zweigfarbe hat drei Einsätze: Linie (voll), Icon-Kachel (14 % getönte Fläche) und Icon (`--ink` = Zweigfarbe zu 78 % mit `--text` gemischt, damit Gelb auch auf Weiß lesbar ist). Text bleibt immer `--text`, mindestens 4,5 : 1.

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

Im Dunkelmodus sind die Schatten dunkler und tiefer statt grau.

## Bewegung

| Token | Wert | Einsatz |
|---|---|---|
| `--dur-1` | 200 ms | Hover, Druck, Linien-Leuchten |
| `--dur-2` | 300 ms | Panel, Abdunkeln |
| `--dur-3` | 400 ms | Linien zeichnen, Karten erscheinen |
| Layout-Wechsel | 380 ms | Fokus auf einen Zweig, Aufklappen am Handy (in JS, gleiche Kurve) |
| `--ease-out` | `cubic-bezier(.22,1,.36,1)` | alles, was erscheint oder sich bewegt |
| `--ease-in-out` | `cubic-bezier(.65,0,.35,1)` | Pulsieren des Zentrums (3,2 s) |

**Ablauf beim Laden:** Zuerst erscheint das Zentrum. Dann wächst ein Zweig nach dem anderen: Die Linie zeichnet sich, die Karte erscheint, danach folgen ihre fünf Unterpunkte gestaffelt.

Bei `prefers-reduced-motion` entfallen der Lade-Ablauf und das Pulsieren, Layout-Wechsel passieren sofort.

## Komponenten

- **Zentrum:** Kreis 176 px (Handy 120 px), Verlauf `--center-a` zu `--center-b`, weißer Text, weicher Ring und Glow, langsames Pulsieren.
- **Zweig-Karte:** 18 px/700, Icon-Kachel 40 px, Rahmen leicht in der Zweigfarbe getönt.
- **Unterpunkt-Karte:** 15 px/600, Icon-Kachel 32 px.
- **Verbindungen:** kubische Bézier-Kurven, 2 px. Verlauf vom Zentrum (`--primary`) zur Zweigfarbe bzw. von voller zu 55 % Zweigfarbe. Am Handy laufen sie über eine Schiene links.
- **Zustände:**
  - Hover/Fokus: Karte skaliert auf 1,04 mit `--shadow-2`, die angeschlossenen Linien werden dicker und leuchten in der Zweigfarbe.
  - Druck: 0,98.
  - Tastaturfokus: 2 px Ring in `--primary`, 3 px Abstand.
  - Aktiv (Panel offen): Rahmen in der Zweigfarbe.
- **Fokus-Ansicht (Desktop):** Ein Klick auf einen Zweig schiebt das Zentrum nach links. Die anderen Zweige schrumpfen (0,85) und dimmen (55 %), ihre Unterpunkte klappen ein. Die fünf Unterpunkte des gewählten Zweigs stehen im Bogen rechts daneben. Zurück geht es mit „Zur Übersicht“, über das Zentrum oder mit Esc.
- **Handy:** Akkordeon. Immer nur ein Zweig ist offen, alle Flächen sind mindestens 44 px hoch.
- **Detail-Panel:** Desktop als Schublade von rechts (max. 480 px), Handy als Sheet von unten. Schließen mit X, Klick daneben oder Esc. Unten „Zurück: …“ und „Weiter: …“.
- **Buttons:** sekundär mit Rahmen, ruhig nur mit Text.

## Symbole

Eigene Linien-Icons als Inline-SVG (24-px-Raster, 1,75 px Strich, `currentColor`): Netzwerk, Angelhaken, Schloss, Wellen, Zielscheibe, Lupe, Warndreieck, Schild, Zeitung.
