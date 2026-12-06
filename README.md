# 🧩 Foto aus Fotos

**Tür 9** im App-Adventskalender [24times26](https://github.com/24times26/mng-overview) · Mittwoch, 9. Dezember 2026 · Art

> Dein Foto, zusammengesetzt aus deinen anderen Fotos. Und es zerfällt in immer kleinere Stücke.

[Foto aus Fotos öffnen](https://24times26.github.io/06-verwechsel-portraet/). Die App folgt der Browsersprache (EN, DE, FR oder ES) und fällt auf Englisch zurück.

## So geht's

1. **Hauptbild** aufnehmen oder aus der Galerie wählen.
2. **Kachel-Fotos** aus der Galerie wählen, am besten 30 bis 200 (max. 400). Ohne Kachel-Fotos baut sich das Bild aus sich selbst.
3. **Mosaik bauen.** Das Bild startet grob mit 6 Kacheln pro Zeile und wird mit «Feiner» oder «Zerfallen lassen» immer kleiner: 6 → 12 → 24 → 48 → 96. Die Kacheln zerfallen dabei in zufälliger Reihenfolge.
4. **Reinzoomen** zeigt die einzelnen Fotos, **Bild speichern** teilt oder lädt das Mosaik als JPEG.

Die **Farb-Mogelei** legt die Farbe des Hauptbilds halbtransparent über jede Kachel (0–70 %, Standard 30 %). So bleibt das Motiv auch mit wenigen Fotos erkennbar.

## Wie es funktioniert

- Jedes Foto wird beim Einlesen auf ein Quadrat von 128 px verkleinert. Für den Vergleich merkt sich die App die Durchschnittsfarbe der vier Viertel.
- Pro Stufe wählt die App für jede Zelle das Foto mit den ähnlichsten vier Vierteln. Häufig benutzte Fotos bekommen einen Malus, und dasselbe Foto darf nicht direkt daneben liegen.
- Das Mosaik hat 2400 px an der langen Seite.
- Alles läuft im Browser. Die Fotos werden nicht hochgeladen und nicht gespeichert.

Die Oberfläche nutzt die Papierfarbe, Signalpalette und Zuricc-Schriften von [Leave Now](https://github.com/24times26/04-leave-now). Die Schriften stehen unter der [SIL Open Font License](fonts/OFL.txt).

## Herkunft

Die App ersetzt am 9. Dezember Challwa. Sie entstand aus dem Verwechsel-Porträt (ursprünglich Tür 6: Selfie als 3×3-Tauschpuzzle), das am 6. Dezember durch Bitrot Garden ersetzt wurde. Daher der Repo-Name.

## Ideen für später

- Puzzle-Modus auf der groben Stufe: Kacheln tauschen, bis das Bild stimmt
- Live-Kamera als Hauptbild
- Kachel-Fotos drehen und spiegeln für mehr Vielfalt

## Log

- Modell(e): Claude Opus 5.5
- Aktive Prompting-Zeit: 1 Session
- Link: https://24times26.github.io/06-verwechsel-portraet/
