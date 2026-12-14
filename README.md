# Physik-Trainer

Lern-App für **s-t- und v-t-Diagramme** (geradlinige Bewegung, Klasse 8/9).
Eine einzige HTML-Datei - ohne Installation, ohne Framework, ohne externe Abhängigkeiten.
Einfach im Browser öffnen und loslernen.

## Schnellstart

**Am Computer:**
1. Datei [`physik-bewegung.html`](physik-bewegung.html) öffnen (anklicken, dann *Raw* oder direkt herunterladen)
2. Doppelklick - die App läuft in jedem Browser, auch offline

**Auf dem iPhone (empfohlen über GitHub Pages):**
1. Im Repo: *Settings* → *Pages* → Branch `main`, Ordner `/ (root)` → *Save*
2. In Safari öffnen: `https://sillygoose3424.github.io/Physik-Trainer-/physik-bewegung.html`
3. Über *Teilen → Zum Home-Bildschirm* startet die App wie eine echte App im Vollbild

## Was die App kann

| Tab | Inhalt |
|---|---|
| **Experimente** | 3 Alltagsszenarien (Stadtverkehr und Ampel, 100-m-Sprint, Hin und Zurück): erst Vorhersagen, dann synchronisierte Live-Animation mit Meterskala, live s(t), v(t) und v̅, beide Diagramme in Echtzeit - inklusive Zeitregler zum Vor- und Zurückspulen und wechselnden Erklärungen |
| **Zeichnen** | s-t per Fingertipp zeichnen und automatisch in ein v-t-Stufendiagramm umwandeln (mit Rechenweg); Weg über Flächen berechnen; Aufgaben-Modus mit konkreten Korrekturen und Snap-Hilfe |
| **Karten** | 6 Umdrehkarten mit Spaced Repetition, Statistik „X von 6 sicher“, Übersicht der 3 Geschwindigkeiten und ein 2-Abschnitts-Rechner mit Kommafehler-Warnung |
| **Detektiv** | 5 typische Klassenarbeits-Fehler mit Sofortbegründung, Fehlertyp-Analyse und gezieltem Übungstipp |
| **Klassenarbeit** | Bonus-Modus: 5 gemischte Aufgaben, 10 Minuten Countdown, Punktebewertung am Ende |

## Besonderheiten

- **Fortschritt wird gespeichert:** Karten, Quiz-Ergebnisse und gelöste Aufgaben bleiben im Browser (`localStorage`) erhalten
- **Hell- und Dunkelmodus:** folgt automatisch der Systemeinstellung, mit Umschalter oben rechts
- **Für Handys gebaut:** Mobile First, alle Tippflächen mindestens 44 px, bedienbar ab 360 px Bildschirmbreite
- **Saubere Diagramme:** alle Kurven werden direkt mit Canvas 2D gezeichnet, mit beschrifteten Achsen und Einheiten - auch im negativen Bereich des v-t-Diagramms

## Dateien

| Datei | Bedeutung |
|---|---|
| `physik-bewegung.html` | die komplette App (HTML + CSS + JavaScript in einer Datei) |

## Selbst anpassen

Die Datei ist in klar kommentierte Abschnitte gegliedert:

1. **Speicher-Logik** - `localStorage`-Zugriff
2. **Diagramm-Renderer** - Achsen, Raster, Kurven
3. **Szenarien-Datenmodell** - die 3 Experimente (Zeit-Geschwindigkeits-Stützpunkte)
4. **Animations-Engine** - Live-Animation, Spulen, Schrittmodus
5. **Prüfungs-Logik** - Zeichnen, Karten, Detektiv, Klassenarbeit

Zum Ändern eines Szenarios reicht es, im Abschnitt `SCENARIOS` die Stützpunkte
`keys: [[Zeit in s, Geschwindigkeit in m/s], ...]` anzupassen - Ort-Kurve, Achsen und
Skala rechnet die App selbst aus.
