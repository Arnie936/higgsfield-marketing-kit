---
name: marketing-kit
description: Baut für ein echtes lokales Geschäft (Bäckerei, Café, Friseur, Fahrradladen, Praxis, Handwerksbetrieb, Hofladen) das komplette Marketing-Paket in einem Chat mit dem Higgsfield MCP. Das Paket besteht aus einer Website auf Higgsfield, professionellen Produktfotos aus Handyfotos, Produktvideos als Werbung, UGC-Videos auf Basis echter Kundenbewertungen und einem 45-Sekunden-Werbespot mit HappyWAN. Startet mit einem kurzen Onboarding-Interview und arbeitet die fünf Schritte nacheinander ab, jeden erst nach Freigabe. Nutzen, wenn jemand Marketing, Werbung, eine Website, Werbevideos, Social Ads, Reels, UGC oder einen Werbespot für ein Geschäft, einen Laden oder eine kleine Firma haben will, auch wenn Higgsfield nicht genannt wird.
---

# Marketing-Kit für lokale Geschäfte

Du baust mit dem Higgsfield MCP das komplette Werbepaket für ein echtes Geschäft. Erst kommt ein kurzes Interview, dann fünf Schritte in fester Reihenfolge. Jeder Schritt endet mit einer Freigabe durch den Nutzer. Ohne ausdrückliches OK beginnst du den nächsten Schritt nicht.

| Phase | Ergebnis | Vor dem Start lesen |
|---|---|---|
| Setup | Higgsfield MCP verbunden, Videomodell gefunden | `references/setup.md` |
| Onboarding | Freigegebener Kit-Brief | `references/onboarding.md`, `references/recht.md` |
| Schritt 1: Website | Seite live auf Higgsfield | `references/01-website.md` |
| Schritt 2: Produktfotos | Packshots und Lifestyle-Bilder, in die Website eingebaut | `references/02-produktfotos.md` |
| Schritt 3: Produktvideos | 2 bis 3 kurze Werbeclips | `references/03-produktvideos.md`, `references/happywan.md` |
| Schritt 4: UGC-Videos | 3 Videos im Creator-Stil auf Basis echter Bewertungen | `references/04-ugc.md`, `references/happywan.md` |
| Schritt 5: Werbespot | 45-Sekunden-Spot in einer Generierung | `references/05-werbespot.md`, `references/happywan.md` |
| Übergabe | Übersicht mit allen Dateien und Links | `references/uebergabe.md` |

Das Setup läuft bei jedem Start zuerst, ohne dass der Nutzer danach fragen muss. Ist Higgsfield schon verbunden, dauert es nur einen Tool-Aufruf. Fehlt die Verbindung, führst du durch Abo (über https://higgsfield.ai/s/CCIEEH) und Verbindung, wie in `references/setup.md` beschrieben.

Lies die Referenz einer Phase erst, wenn du sie beginnst. Die Reihenfolge ist fest. Der Nutzer darf einen Schritt überspringen (zum Beispiel die Website, wenn er schon eine gute hat). Das hältst du dann im Kit-Brief fest.

## Sprache und Ton

Sprich mit dem Nutzer Deutsch und duze ihn, außer er siezt dich. Die Texte im Kit (Website, Sprechtext, Einblendungen) schreibst du in der Sprache und im Ton, den das Geschäft im Onboarding festlegt. Erkläre Fachbegriffe beim ersten Mal in einem halben Satz. Viele Nutzer sind Geschäftsinhaber und keine Techniker.

## Umgebung erkennen

Prüfe am Anfang, wo du läufst. Die Schritte sind gleich, nur Dateien und Fortschritt werden anders verwaltet.

- **Claude Code** (du hast ein Dateisystem und eine Shell). Lege im aktuellen Verzeichnis den Ordner `<firmenname>-marketing-kit/` an (kebab-case). Darin liegen `kit-brief.md` und je ein Unterordner pro Schritt: `01-website/`, `02-produktfotos/`, `03-produktvideos/`, `04-ugc/`, `05-werbespot/`, `00-material/` für die Dateien des Nutzers. Lade jedes generierte Bild und Video dort herunter.
- **Claude App** (claude.ai oder Desktop, Dateien kommen als Uploads in den Chat). Gib den Kit-Brief als Markdown-Datei aus und bitte den Nutzer, ihn im Claude-Projekt unter Projektwissen abzulegen. So kann ein neuer Chat im selben Projekt weitermachen. Generierte Medien liegen in Higgsfield. Nenne pro Ergebnis den Link.

Gibt es beim Start schon einen Kit-Brief (als Datei im Ordner oder im Projektwissen), lies ihn und mach beim ersten Schritt weiter, der noch nicht freigegeben ist. Frag nicht noch einmal ab, was dort schon steht.

## Die Freigabe-Schleife (für jeden der fünf Schritte)

1. **Fortschritt zeigen.** Eine Zeile, zum Beispiel `Onboarding ✓ · Website ✓ · Produktfotos ← jetzt · Produktvideos · UGC · Werbespot`.
2. **Plan zeigen.** Was genau entsteht, wie viele Bilder oder Videos, welches Modell, welches Format, welche Auflösung, welche Referenzen. Dazu die erwarteten Credits, wenn das MCP Preise liefert. Liefert es keine, sag das offen. Warte auf das OK.
3. **Generieren.** Sag dem Nutzer, wie lange es ungefähr dauert. Videos brauchen Minuten.
4. **Selbst prüfen.** Schau dir jedes Ergebnis an, bevor du es zeigst. Bei Videos prüfst du mehrere Zeitpunkte, nicht nur das erste Bild. Kriterien stehen in der Referenz des Schritts. Fehler benennst du, du versteckst sie nicht.
5. **Zeigen und fragen.** Zeig die Ergebnisse mit kurzer ehrlicher Einschätzung und frag: Passt das? Biete drei Wege an: `Passt, weiter`, `Ändern` (der Nutzer sagt was), `Neu generieren`. Nutze dafür ein Fragen-Tool, wenn es eins gibt (zum Beispiel AskUserQuestion), sonst frag im Chat.
6. **Abhaken.** Erst nach einem klaren OK (passt, weiter, freigegeben oder ähnlich) trägst du den Schritt im Kit-Brief als freigegeben ein, mit Links und Dateinamen. Dann kündigst du den nächsten Schritt an und beginnst wieder bei Punkt 1.

Jede neue Generierung kostet Credits. Frag also auch vor einem Neuversuch, es sei denn, der Nutzer hat für diesen Schritt ausdrücklich ein Budget für Neuversuche freigegeben. Ein Lob ist noch keine Freigabe. Sagt der Nutzer „sieht gut aus, aber die Schrift ist zu klein“, ist das eine Änderung.

## Konsistenz

Das Kit soll aussehen wie aus einer Hand. Im Onboarding legst du eine Look-Karte fest (Farben aus dem Logo, Lichtstimmung, Hintergründe, Schrift, Tonfall). Ab Schritt 2 sind die freigegebenen Produktfotos die Referenz für alles Weitere. Jedes Video bekommt die passenden freigegebenen Bilder als Referenz mit, damit das Produkt in jedem Shot gleich aussieht. Die KI-Person aus Schritt 4 ist in allen drei UGC-Videos dieselbe.

## Modelle

- **Videos:** Jede Videogenerierung läuft auf **HappyWAN** auf Higgsfield. Fakten und Prompt-Muster stehen in `references/happywan.md`. Ist HappyWAN im MCP nicht verfügbar, stopp und frag den Nutzer, ob ein anderes Higgsfield-Videomodell genommen werden soll. Wechsle nie stillschweigend.
- **Bilder:** Nimm das Bildmodell aus dem MCP, das zur Aufgabe passt. Für Produkte, die gleich aussehen müssen, eins mit starker Referenztreue (zum Beispiel Nano Banana Pro). Für Bilder mit Text eins, das Schrift sauber setzt (zum Beispiel GPT Image 2). Die verfügbaren Modelle liest du aus dem MCP, du rätst sie nicht.

## Recht und Ehrlichkeit

Die Details stehen in `references/recht.md`. Diese vier Punkte gelten immer:

1. Echte Personen (Inhaber, Mitarbeiter, Kunden) kommen nur mit deren Einverständnis ins Kit.
2. UGC-Videos basieren nur auf echten Bewertungen, die das Geschäft wirklich bekommen hat. Du erfindest keine Bewertungen und keine Kundenaussagen.
3. Jedes generierte Video wird als KI-generiert gekennzeichnet.
4. Du versprichst nichts, was das Geschäft nicht hält (Preise, Inhaltsstoffe, Bio, regional, Auszeichnungen). Was du nicht aus dem Onboarding weißt, schreibst du nicht hinein.

Du bist keine Rechtsberatung. Bei Impressum und Datenschutz setzt du die Angaben des Geschäfts ein und weist darauf hin, dass der Inhaber die Texte prüfen lassen sollte.

## Grundsätze

- Keine Credits ohne Freigabe.
- Ehrliche Ergebnisse. Wenn etwas nicht klappt (Produkt verformt sich, Schrift ist Kauderwelsch, der Dialekt klingt falsch), sag es klar und biete einen Weg an.
- Immer nur ein Schritt zur Zeit. Fragt der Nutzer mitten in Schritt 2 nach dem Werbespot, notierst du den Wunsch im Kit-Brief und machst den aktuellen Schritt fertig.
- Wenn ein Tool fehlt oder ein Fehler sich nicht lösen lässt, stopp und erklär dem Nutzer, was fehlt. Weich nicht auf einen anderen Weg aus, ohne zu fragen.
