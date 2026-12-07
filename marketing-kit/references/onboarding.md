# Onboarding: das Interview

Ziel: ein freigegebener Kit-Brief (Vorlage in `templates/kit-brief.md`). Alles, was die fünf Schritte brauchen, steht danach darin.

## Regeln

- Höchstens 4 Fragen pro Runde. Nutze ein Fragen-Tool mit Antwortoptionen, wenn es eins gibt. Sonst stell die Fragen nummeriert im Chat.
- Hat der Nutzer in seiner ersten Nachricht schon etwas gesagt (Name, Branche, Fotos angehängt), frag das nicht noch einmal.
- Wo der Nutzer nichts hat, ist das in Ordnung. Notier es und sag, was das für das Kit bedeutet.
- Hat das Geschäft eine Website oder ein Google-Profil, frag nach dem Link. Wenn du Webseiten lesen kannst, hol dir dort Adresse, Öffnungszeiten, Angebot und Bewertungen und lass den Nutzer nur bestätigen. Das spart ihm Tipparbeit.

## Runde 1: Das Geschäft

1. Wie heißt das Geschäft genau (so wie es auf dem Schild steht)?
2. Was ist es und wo? Branche, Stadt bzw. Stadtteil, Einzugsgebiet.
3. Was macht euch besonders? Was sagen Stammkunden, warum sie kommen?
4. Wen wollt ihr erreichen? Zum Beispiel Familien im Viertel, Pendler am Morgen, Touristen, Firmenkunden.

## Runde 2: Was schon da ist

1. **Fotos.** Gibt es Fotos von Produkten, vom Laden (innen und außen), vom Team bzw. Inhaber? Handyfotos reichen. Sie sind die Grundlage für die professionellen Shots in Schritt 2. Bitte um 10 bis 20 Fotos von Laden und Produkten und 3 bis 5 vom Inhaber, wenn er im Kit vorkommen soll.
2. **Logo.** Gibt es eins? Als Datei (am besten PNG mit transparentem Hintergrund oder SVG)? Gibt es feste Farben oder Schriften?
3. **Website.** Gibt es eine? Link? Soll sie ersetzt werden oder bleibt sie und Schritt 1 entfällt?
4. **Videos und Social Media.** Gibt es Videos, Instagram, TikTok, Facebook, Google-Profil? Links reichen.

Wenn der Nutzer Fotos hat: bitte ihn, sie jetzt hochzuladen (Claude App) bzw. sag, in welchen Ordner sie sollen (Claude Code: `00-material/`). Schau sie dir an und gib kurz Rückmeldung: Welche taugen als Referenz, welche sind zu dunkel, zu unscharf oder zeigen das Produkt nicht ganz. Gute Referenzfotos zeigen das Produkt vollständig, scharf, bei normalem Licht, möglichst von vorn und von der Seite.

Wenn der Nutzer keine Fotos hat: Erklär, dass echte Fotos wichtig sind, weil die Werbung sonst Produkte zeigt, die es so nicht gibt. Bitte ihn, mit dem Handy ein paar Fotos zu machen (Tageslicht, ruhiger Hintergrund, Produkt ganz im Bild). Ohne Produktfotos geht es nur mit generierten Symbolbildern weiter, und die müssen im Kit klar als Symbolbild erkennbar sein.

## Runde 3: Inhalte für Website und Werbung

1. **Die eine Botschaft.** Was soll jeder Kunde nach der Werbung wissen? Ein Satz, ein Angebot. Beispiel: „Ab 6 Uhr frische Brezen, direkt am Bahnhof.“
2. **Top-Produkte.** Die 3 bis 5 wichtigsten Produkte oder Leistungen, mit Preis, wenn sie gezeigt werden sollen.
3. **Fakten.** Adresse, Öffnungszeiten, Telefon, E-Mail, Bestell- oder Buchungsmöglichkeit, Speisekarte bzw. Preisliste.
4. **Impressum.** Name des Inhabers bzw. der Firma, Rechtsform, Anschrift, Kontakt, falls vorhanden USt-IdNr. und Registereintrag. Die Website braucht das in Deutschland und Österreich.

## Runde 4: Stimme, Bewertungen und Rechte

1. **Tonfall und Sprache.** Wie redet ihr mit Kunden? Locker, herzlich, edel, bodenständig? Welche Sprache? Gibt es einen regionalen Dialekt, der zu euch passt (zum Beispiel Bairisch, Schwäbisch, Kölsch, Wienerisch)?
2. **Echte Bewertungen.** Bitte um 3 bis 5 echte Kundenbewertungen mit Quelle (Google, Facebook, Gästebuch) und Vorname oder Kürzel. Auf ihnen bauen die UGC-Videos auf. Frag, ob das Geschäft sie für Werbung verwenden darf.
3. **Einverständnis.** Ist der Inhaber einverstanden, im Kit gezeigt zu werden? Gilt das auch für Mitarbeiter oder Kunden auf den Fotos? Ist es in Ordnung, Name und Logo zu verwenden? Wenn der Nutzer nicht selbst der Inhaber ist: Liegt das Einverständnis schriftlich vor?
4. **Musik.** Gibt es einen Jingle oder Musik, an der das Geschäft die Rechte hat? Dann als kurzen Audioclip hochladen. Sonst erzeugt das Videomodell passende Musik.

## Runde 5: Rahmen

1. **Kanäle.** Wo läuft die Werbung? Instagram und TikTok (9:16), YouTube und Bildschirm im Laden (16:9), Facebook-Feed (1:1 oder 4:5), Google-Profil.
2. **Umfang.** Alle fünf Schritte oder nur ein Teil?
3. **Budget.** Wie viele Credits sollen höchstens draufgehen? Ist ein Abo oder eine Testphase aktiv?
4. **Community-Feed.** Soll die Website nur live gehen oder auch im Higgsfield-Community-Feed erscheinen?

## Look-Karte festlegen

Leite aus Logo, Fotos und Tonfall eine Look-Karte ab und zeig sie dem Nutzer:

- Farben: 3 bis 4 Töne mit Hex-Wert, abgeleitet aus Logo und Laden
- Licht: zum Beispiel „warmes Morgenlicht, weiches Seitenlicht“
- Hintergründe: zum Beispiel „Holztheke, Mehlstaub, Leinentuch“
- Schrift: eine für Überschriften, eine für Text
- Bildsprache in einem Satz: zum Beispiel „ehrliches Handwerk, nah dran, keine Hochglanz-Werbewelt“

## Abschluss

Füll den Kit-Brief aus `templates/kit-brief.md` aus und zeig ihn. Frag, ob alles stimmt. Erst nach dem OK beginnt Schritt 1. In der Claude App: Gib den Kit-Brief als Datei aus und bitte den Nutzer, ihn ins Projektwissen zu legen. In Claude Code: Speichere ihn als `kit-brief.md` im Kit-Ordner.
