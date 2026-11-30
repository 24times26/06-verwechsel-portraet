# 🧩 Verwechsel-Porträt

**Tür 6** im App-Adventskalender [24times26](https://github.com/24times26/mng-overview) · Sonntag, 6. Dezember 2026 · Art

> Dein Kamerabild als Schiebepuzzle mit vertauschten Augen und Mund.

## MVP / PoC

- [x] Webcam-Standbild aufnehmen
- [x] In 3×3 Kacheln teilen und mischen
- [x] Tippen tauscht zwei Kacheln
- [x] Gelöst → kleine Animation, Zeit und Züge

**Fertig, wenn** Ich kann mein Gesicht zurücksortieren.

## Optionale Ziel-Funktionen

- [ ] Live-Modus: Kacheln bleiben Kamerabild
- [ ] Mit Face-Landmarks nur Augen und Mund vertauschen
- [ ] 4×4-Modus
- [ ] Verwechseltes Porträt als Kunstbild speichern

## Rahmen

- Eine einzelne `index.html`, kein Build-Schritt, läuft im Handy-Browser
- Daten nur lokal (localStorage oder URL), kein Login, kein eigener Server
- Max. 2h aktives Prompting · geschätzt 1h
- Technik: cam · Risiko: Kamera-Freigabe
- Ähnlichster bekannter Titel: 40% Snapchat-Gesichtsfilter

## Bauen

Den Inhalt von [`PROMPT.md`](PROMPT.md) in Claude, ChatGPT oder ein anderes Modell geben und das Ergebnis als `index.html` speichern.

## Log

- Modell(e): Vibe Code (mistral-large-4-0), umgesetzt auf Basis von PROMPT.md
- Aktive Prompting-Zeit: 1 Session
- Von Hand korrigiert: nein
- Bester Prompt: PROMPT.md unverändert
- Link: https://24times26.github.io/06-verwechsel-portraet/
