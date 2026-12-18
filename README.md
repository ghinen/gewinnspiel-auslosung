# Gewinnspiel-Auslosung

Ziehungsanimation für Gewinnspiele: Excel-Datei laden → Lostrommel dreht sich → Gewinner*in mit Kommentar und Profilbild.

## Benutzung
1. `index.html` öffnen (lokal per Doppelklick oder über GitHub Pages).
2. Excel-Datei auf die Fläche ziehen. Sie wird **nur im Browser** gelesen, nichts wird hochgeladen.
3. „Weiter zur Auslosung" → „Ziehung starten" (oder Leertaste). „⛶ Vollbild" für Bildschirm/Beamer.
4. Profilbild: nach der Ziehung einen Screenshot des Profilbilds auf den runden Kreis ziehen (oder draufklicken).

## Am Handy aufnehmen
- Seite im Hochformat öffnen. Ohne Browserleiste geht es so: in Safari „Teilen → Zum Home-Bildschirm“, in Chrome „⋮ → Zum Startbildschirm hinzufügen“, dann über das neue Symbol starten.
- Bildschirmaufnahme starten → „Ziehung starten“ antippen. Die Lostrommel dreht sich, danach füllt die Gewinnerkarte den Bildschirm. Die Knöpfe erscheinen erst nach ein paar Sekunden.
- Ton: Beim iPhone muss der Stummschalter aus sein, sonst gibt es keine Tick-Geräusche.

## Aufbau der Tabelle
Gelesen wird das Blatt „Comments" (sonst das erste passende Blatt). Erkannte Spalten:

| Spalte | Pflicht | Hinweis |
|---|---|---|
| `Losnummer` | ja | Zeilen ohne Losnummer kommen nicht in den Lostopf |
| `username` (oder `Name`) | ja* | *mindestens Name oder Kommentar |
| `comment` (oder `Kommentar`) | ja* | |
| `platform` (oder `Plattform`) | nein | `instagram` / `facebook` – steuert Farbe/Badge |
| `Profilbild` | nein | Bild-URL, wird dann direkt angezeigt |

Facebook-Kommentare einfach unten anhängen: Name, Kommentar, Plattform `facebook`, nächste Losnummer.

## Zufall
Die Ziehung nutzt `crypto.getRandomValues` (kryptografischer Zufall, gleichverteilt). Die Animation läuft auf das vorher gezogene Los zu.

Excel-Bibliothek: SheetJS Community Edition (Apache-2.0), `xlsx.full.min.js`.

## GitHub Pages
Settings → Pages → „Deploy from a branch" → Branch `main`, Ordner `/ (root)`. Danach ist die Seite unter `https://ghinen.github.io/gewinnspiel-auslosung/` erreichbar.
Optional eigener Titel per URL: `?titel=Adventsgewinnspiel&untertitel=Gutschein`.

**Wichtig:** Keine Excel-Dateien mit Teilnehmerdaten in dieses Repository legen – die Datei wird nur im Browser geladen.
