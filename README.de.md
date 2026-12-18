# Perlustro

[English](README.md) · [简体中文](README.zh-CN.md) · Deutsch

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/media/menubar-dark.png">
  <img alt="Perlustro in der Menüleiste: CPU- und GPU-Last, Lüfterdrehzahlen, Speicher, Netzwerkgeschwindigkeit und Batterie" src="docs/media/menubar-light.png" width="600">
</picture>

Perlustro Pro ist ein Systemmonitor für die Menüleiste von macOS. Er zeigt dort CPU- und GPU-Last,
Lüfterdrehzahlen, Speicher, Netzwerkgeschwindigkeit und Batterieladung. Ein Klick auf ein Symbol
öffnet eine Karte mit Diagrammen der letzten zehn Minuten, dem Weg der Energie und den Prozessen,
die am meisten verbrauchen.

**[Neueste Version laden](https://github.com/CosmosRim/perlustro/releases/latest)** · macOS 14 oder neuer, Apple Chip

## Die Karte

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/media/card-de-dark.png">
  <img alt="Die Karte für Batterie und Energie: Energie fließt vom Netzteil zum System, ihr Verlauf und die Batterie" src="docs/media/card-de-light.png" width="460">
</picture>

Jedes Symbol in der Menüleiste öffnet eine Karte. Der Energiefluss zeigt, wie viele Watt vom
Netzteil oder der Batterie kommen und wohin sie gehen: zum Chip, zum Display, zu angeschlossenen
Geräten und zum Rest. Die Batteriekarte zeigt Zustand, Ladezyklen, die Leistung des Netzteils und
die Ladung über den Tag.

## Kompakt oder ausführlich

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/media/card-expand-de-dark.gif">
  <img alt="Ein Klick auf die Energiefluss-Karte wechselt zwischen kompakt und ausführlich" src="docs/media/card-expand-de-light.gif" width="460">
</picture>

Klicke auf eine Karte oder den Pfeil unten darauf, um zwischen kompakt und ausführlich zu wechseln.
Ausführliche Karten ergänzen den Energiefluss um eine dritte Spalte, ein Diagramm mit Skala und die
Prozesse, die am meisten verbrauchen. Der Doppelpfeil ganz unten klappt alle Karten auf oder zu.

## Die Menüleiste anordnen

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/media/guide-arrange-de-dark.gif">
  <img alt="Netzwerk wird neben CPU und Speicher gezogen, und ihre beiden Karten werden zu einer" src="docs/media/guide-arrange-de-light.gif" width="640">
</picture>

Halte ⌘ gedrückt und ziehe ein Symbol an eine beliebige Stelle der Menüleiste. Symbole direkt
nebeneinander öffnen gemeinsam eine Karte; lass eine Lücke, damit ihre Karten getrennt bleiben.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/media/guide-reorder-de-dark.gif">
  <img alt="Eine Karte wird in der Menüleisten-Karte von unten nach oben gezogen" src="docs/media/guide-reorder-de-light.gif" width="640">
</picture>

Ziehe eine Karte nach oben oder unten, um die Reihenfolge zu ändern. Die Reihenfolge lässt sich
auch auf der Seite „Layout“ festlegen.

## Das Hauptfenster

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/media/window-energy-de-dark.png">
  <img alt="Die Seite „Energie & Batterie“ im Hauptfenster" src="docs/media/window-energy-de-light.png" width="700">
</picture>

Jeder Messwert hat eine eigene Seite, angepasst an die Fenstergröße, mit einer längeren
Prozessliste.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/media/window-cpu-de-dark.png">
  <img alt="Die CPU-Seite: Frequenz, Temperatur und Last, zehn Minuten Auslastung und die Apps, die am meisten verbrauchen" src="docs/media/window-cpu-de-light.png" width="700">
</picture>

Die Seiten für CPU, GPU, Speicher und Netzwerk listen die Apps, die am meisten verbrauchen, mit den
Prozessen jeder App darunter; jeder davon lässt sich dort beenden. Auf der Seite „Layout“ wählst du,
welche Symbole in der Menüleiste erscheinen und in welcher Reihenfolge die Karten stehen; unter
„Allgemein“ findest du Sprache, Erscheinungsbild, Aktualisierungsintervall und Updates.

## Installieren

1. Lade das Image (.dmg) der [neuesten Version](https://github.com/CosmosRim/perlustro/releases/latest) und
   öffne es. Ziehe Perlustro Pro in seinem Fenster auf den Ordner „Programme“.
2. Beim ersten Öffnen meldet macOS eventuell, dass der Entwickler nicht überprüft werden kann. Öffne
   Systemeinstellungen › Datenschutz & Sicherheit, klicke unten auf „Trotzdem öffnen“ und bestätige.
   Danach öffnet sich die App ganz normal.

Perlustro sucht einmal am Tag nach neuen Versionen und installiert sie, wenn du auf „Installieren
und neu starten“ klickst. Jedes Update ist signiert, und die App installiert nur eines mit gültiger
Signatur.

## Testphase und Aktivierung

Pro ist ab dem ersten Start 7 Tage kostenlos. Vorerst gibt es Pro nur auf Einladung: Gib deinen
Code unter Allgemein › Lizenz › Aktivieren… ein. Ein Code aktiviert bis zu 3 Macs, und ein Mac lässt
sich deaktivieren, um seinen Platz freizugeben.

## Sprachen

English, 简体中文, 繁體中文, 日本語, 한국어, Deutsch, Français, Español.

## Support

support@perlustro.app
