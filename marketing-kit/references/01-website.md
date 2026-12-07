# Schritt 1: Website

Ergebnis: Eine Website für das Geschäft, gebaut und gehostet auf Higgsfield. Mobil zuerst, weil die meisten Kunden sie auf dem Handy öffnen, oft direkt vor dem Laden.

## Der Weg über den Higgsfield-Website-Builder

1. Ruf **vor allem anderen** `get_website_creation_instructions` im Higgsfield MCP auf und folg dem Ablauf, den es vorgibt. Diese Anleitung ist aktueller als dieser Skill und geht bei Widersprüchen vor.
2. Lade die Anleitung schon vor der Kostenfreigabe, damit alle Pflicht-Assets (Referenzboards, Icons, Cover, OG-Bild) im Plan stehen. Kein „nur noch ein paar Bilder“ hinterher.
3. Produkttyp ist `website`, nicht `app`. Besucher sollen hier nichts generieren.
4. Subdomain aus dem Firmennamen ableiten, kurz und ohne Sonderzeichen (zum Beispiel `baeckerei-huber`). Dem Nutzer vor dem Anlegen zeigen.
5. Ob die Seite zusätzlich im Community-Feed erscheint, steht im Kit-Brief. `publish_website` nur aufrufen, wenn der Nutzer das will. Live geht die Seite über `deploy_website`.

Gibt es die Website-Tools im MCP nicht, sag das dem Nutzer und frag, wie es weitergehen soll (zum Beispiel eine statische Seite in Claude Code bauen und woanders hosten). Wechsle nicht ungefragt.

## Inhalt

Eine Seite, die ein Kunde in 20 Sekunden versteht. Abschnitte, angepasst an die Branche:

1. **Oben:** Firmenname, die eine Botschaft aus dem Kit-Brief, ein starkes Bild, ein klarer Knopf (Anrufen, Route, Bestellen, Termin buchen).
2. **Angebot:** die Top-Produkte bzw. Leistungen mit Bild und, falls freigegeben, Preis.
3. **Über uns:** 2 bis 4 Sätze über das Geschäft, ein Foto vom Inhaber, wenn er einverstanden ist.
4. **Stimmen:** 2 bis 3 der echten Bewertungen mit Quelle.
5. **Besuch:** Adresse, Karte bzw. Routenlink, Öffnungszeiten, Telefon.
6. **Fußzeile:** Impressum, Datenschutz, Social-Links.

Die Texte schreibst du im Ton des Geschäfts, kurz und konkret. Keine Werbefloskeln wie „mit Liebe gemacht“ oder „Qualität, die man schmeckt“, wenn das Geschäft nicht selbst so redet. Lieber ein echtes Detail aus dem Onboarding („Sauerteig seit 1987, jeden Morgen ab 3 Uhr“).

## Bilder in diesem Schritt

Die professionellen Produktfotos entstehen erst in Schritt 2. Für die Website nimmst du jetzt:

- die besten Handyfotos des Nutzers, wo sie reichen,
- generierte Stimmungsbilder für Hintergrund und Hero, passend zur Look-Karte, ohne echte Produkte vorzutäuschen.

Sag dem Nutzer, dass die Produktbilder in Schritt 2 durch die neuen Shots ersetzt werden. Plane die Bildplätze so, dass der Austausch einfach ist.

## Prüfen, bevor du fragst

- Folg dem Prüf- und Deploy-Ablauf aus den Website-Instructions.
- Stimmen Name, Adresse, Öffnungszeiten, Telefon und Preise exakt mit dem Kit-Brief überein? Lies es Zeichen für Zeichen nach. Ein falsches Öffnungszeiten-Detail kostet das Geschäft echte Kunden.
- Funktioniert der Knopf (Telefonlink `tel:`, Routenlink)?
- Ist die Seite auf dem Handy gut lesbar?
- Gibt es Impressum und Datenschutz?

## Zeigen

Gib dem Nutzer den Live-Link und, wenn möglich, Screenshots von Handy und Desktop. Frag: Passt das? Änderungen setzt du um und deployst neu, bis die Seite freigegeben ist.
