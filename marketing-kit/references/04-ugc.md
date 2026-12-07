# Schritt 4: UGC-Videos

Ergebnis: 3 Videos im Stil von Creator-Clips (UGC = „user generated content“, also Videos, die aussehen wie von echten Nutzern mit dem Handy gedreht). Jedes basiert auf einer echten Kundenbewertung. Eine KI-Person spricht in allen drei Videos, eins davon im regionalen Dialekt. Alle mit HappyWAN, Format 9:16.

Lies vorher `references/recht.md`, Abschnitt „Bewertungen und UGC“.

## Teil A: Die KI-Person festlegen

1. Schlag eine Person vor, die zur Zielgruppe passt (Alter, Stil, Kleidung). Keine echte, bekannte oder prominente Person.
2. Generier 2 bis 3 Porträts zur Auswahl (9:16, natürliches Handy-Licht, kein Studio-Look).
3. Der Nutzer wählt eins. Dieses Bild ist die Referenz für alle drei Videos, damit es immer dieselbe Person ist.

## Teil B: Bewertungen auswählen

Wähl mit dem Nutzer 3 der echten Bewertungen aus dem Kit-Brief. Gut sind Bewertungen, die ein konkretes Produkt oder Erlebnis nennen („die Zimtschnecken am Samstag sind der Wahnsinn“). Allgemeine Bewertungen („super Laden“) geben wenig her.

Mach aus jeder Bewertung ein kurzes Skript (15 bis 30 Sekunden, etwa 40 bis 70 Wörter):

- Die Person stellt die Bewertung vor oder zitiert sie erkennbar. Beispiel: „Sabine schreibt auf Google über die Bäckerei Huber: ‚Die Zimtschnecken am Samstag sind der Wahnsinn.‘ Und ehrlich, ich versteh's ...“
- Der Inhalt bleibt bei dem, was in der Bewertung steht. Keine neuen Behauptungen über Produkt, Preis oder Qualität.
- Am Ende ein Hinweis, wo man das Geschäft findet (Name, Stadtteil).

Zeig die drei Skripte nebeneinander mit der Original-Bewertung daneben. Erst nach Freigabe der Skripte wird generiert.

## Teil C: Dialekt

Ein Video spricht im Dialekt aus dem Kit-Brief. Schreib das Skript dafür direkt im Dialekt (so wie man es spricht) und gib im Prompt den Dialekt ausdrücklich an. Sag dem Nutzer vorher ehrlich: Dialekte gelingen KI-Modellen unterschiedlich gut. Wenn das Ergebnis nicht echt klingt, sag das klar. Der Nutzer (oder der Inhaber) kann am besten beurteilen, ob es passt.

## Prompt bauen

```
[Dauer]-Sekunden-Video, 9:16, Handy-Selfie-Stil, wie ein echter Creator-Clip.
Person: exakt die Person aus dem Referenzbild.
Ort: [vor bzw. in dem Laden, Lifestyle-Umgebung passend zum Geschäft].
Die Person hält [Produkt, exakt wie auf den Produkt-Referenzbildern] in die Kamera.
Sie spricht auf [Deutsch bzw. Dialekt], [Tonfall], natürlich, mit kleinen Pausen:
"[Skript]"
Leichte Handkamera-Bewegung, natürliches Licht, Umgebungsgeräusche, keine Musik
oder leise Musik im Hintergrund. Keine Schrift im Bild.
```

Referenzen: Porträt der KI-Person, die freigegebenen Bilder des genannten Produkts, Laden-Bild.

## Prüfen

Ein Video fällt durch, wenn:

- die Person sich zwischen den Videos unterscheidet,
- die Lippen nicht zum Ton passen,
- Wörter falsch, verschluckt oder erfunden sind (hör dir jedes Wort an bzw. lies das Transkript, wenn das MCP eins liefert),
- das Produkt anders aussieht als auf den Fotos,
- die Person etwas sagt, das nicht im Skript steht.

## Kennzeichnung

Jedes UGC-Video zeigt unten zwei Hinweise: die Quelle der Bewertung (zum Beispiel „Echte Google-Bewertung von Sabine K.“) und „KI-generiert“. Kann das Modell das nicht sauber ins Bild schreiben, gib dem Nutzer den Text für die Einblendung im Schnitt mit und erinnere ihn an den KI-Schalter der Plattform.

## Zeigen

Zeig die drei Videos mit Skript, Original-Bewertung und ehrlicher Einschätzung, beim Dialekt-Video ausdrücklich mit deiner Einschätzung, wie echt es klingt. Frag pro Video: Passt das?
