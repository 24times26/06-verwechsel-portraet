Baue die Web-App «Foto aus Fotos» als `index.html` plus `copy.js` (Texte EN/DE/FR/ES) im Common Design von Leave Now / Clean Now (Papier, Kobalt, Messing, Zinnober, Zuricc-Schriften).

Idee: Ein Hauptbild wird als Mosaik aus den eigenen Galerie-Fotos zusammengesetzt und zerfällt in immer kleinere Stücke.

Muss (MVP):
- Hauptbild aufnehmen oder wählen, 30–400 Kachel-Fotos aus der Galerie wählen (verkleinert auf 128 px)
- Ohne Kachel-Fotos: Bild aus sich selbst
- Stufen 6 → 12 → 24 → 48 → 96 Kacheln pro Zeile, «Feiner», «Gröber», «Zerfallen lassen» mit Zerfall-Animation
- Farbvergleich über vier Viertel pro Foto, Malus für Wiederholungen, keine gleichen Nachbarn
- Farb-Mogelei-Regler, Reinzoomen, Bild speichern (Teilen oder Download)
- Sprüche pro Stufe

Rahmen:
- Mobile-first, iPhone (Safari) und Android (Chrome), grosse Touch-Flächen
- Kein Build-Schritt, kein Server, keine Uploads; alles bleibt auf dem Gerät
- Klare Meldung, wenn ein Bild nicht lesbar ist oder der Speicher nicht reicht
