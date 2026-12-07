# HappyWAN auf Higgsfield

HappyWAN ist das Videomodell, mit dem alle Videos im Kit entstehen. Die Werte unten stammen aus der Doku vor dem Release. Wenn das Tool-Schema im MCP andere Grenzen angibt, gilt das Tool-Schema.

## Was das Modell kann

| Funktion | Wert | Wo im Kit |
|---|---|---|
| Länge | 2 bis 45 Sekunden in einer Generierung | Werbespot (45 s), Produktclips (8 bis 15 s), UGC (15 bis 30 s) |
| Referenzen | bis zu 70 pro Generierung: 50 Bilder, 10 Videoclips, 10 Audioclips | Produkt, Laden und Person bleiben in jedem Video gleich |
| Auflösung | 1080p, außerdem 720p und 480p | 1080p für alles Finale, 480p für günstige Tests |
| Formate | 9:16, 16:9, 1:1, 3:4, 4:3, 21:9 | 16:9 Werbespot, 9:16 UGC und Reels |
| Ton | Sprache, Musik und Geräusche entstehen mit dem Video | UGC und Werbespot |
| Sprachen | Dutzende Sprachen und Dialekte, für Sprache und Text im Bild | UGC auf Deutsch, eins im Dialekt |
| Bearbeiten per Prompt | Objekte, Stil, Licht und gesprochene Sätze in einem fertigen Video ändern, auch nur in einem Zeitabschnitt | Werbespot, wenn der Inhaber etwas anders will |
| Verlängern | ein Video nach vorn oder hinten weiterführen | Produktclip mit zu kurzem Ende |
| Start- und Endbild | erstes Bild, letztes Bild oder beides vorgeben | Produktclips: Start auf dem Produkt, Ende auf dem Logo |

## Grenzen

- Ein 45-Sekunden-Render in 1080p kann bis zu etwa 13 Minuten dauern.
- Das Modell lehnt Gesichter von Prominenten und bekannte Figuren als Referenz ab.
- Schrift im Bild gelingt besser als bei älteren Modellen, ist aber nicht fehlerfrei. Jeden Buchstaben prüfen.

## Prompt-Regeln

1. **Reihenfolge der Zeit.** Beschreib längere Videos in Zeitabschnitten („0 bis 5 s: ..., 5 bis 15 s: ...“).
2. **Referenzen benennen.** Sag, wofür jede Referenz da ist („das Produkt exakt wie auf den Referenzbildern“, „die Person aus dem Porträt“).
3. **Gesprochenes in Anführungszeichen.** Mit Sprache bzw. Dialekt und Tonfall davor.
4. **Ton ausdrücklich nennen.** Musikstimmung, Geräusche, ob gesprochen wird oder nicht.
5. **Kamera und Licht konkret.** „langsame Fahrt auf das Produkt zu, warmes Seitenlicht“ statt „cinematisch“.
6. **Was nicht passieren soll.** Zum Beispiel „keine Schrift im Bild außer dem Logo“, „Produkt bleibt unverändert“.
7. **Erst klein testen, wenn unsicher.** Eine kurze 480p-Probe ist billiger als ein misslungener 1080p-Render. Frag vorher, ob der Nutzer das will.
