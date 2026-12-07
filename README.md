# Marketing-Kit: komplettes Marketing für dein Geschäft in einem Chat

Ein Skill für Claude, der mit dem Higgsfield MCP das komplette Werbepaket für ein echtes lokales Geschäft baut: Bäckerei, Café, Friseur, Fahrradladen, Praxis, Handwerksbetrieb.

Am Ende hast du:

1. **Eine Website**, gebaut und gehostet auf Higgsfield
2. **Professionelle Produktfotos**, gemacht aus deinen Handyfotos
3. **2 bis 3 Produktvideos** als Werbung für Reels, TikTok und Ads
4. **3 UGC-Videos** auf Basis echter Kundenbewertungen, eins davon im Dialekt
5. **Einen Werbespot von 45 Sekunden**, in einer einzigen Generierung mit HappyWAN

## So läuft es ab

Claude stellt dir zuerst ein paar Fragen: Wie heißt das Geschäft, was macht es besonders, welche Fotos, welches Logo, welche Website gibt es schon, welche echten Bewertungen, welcher Tonfall. Daraus entsteht ein Kit-Brief.

Dann geht Claude die fünf Schritte der Reihe nach durch. Vor jedem Schritt siehst du den Plan und was er ungefähr kostet. Nach jedem Schritt siehst du das Ergebnis und entscheidest: passt, ändern oder neu. Erst nach deinem OK geht es weiter. Ohne deine Freigabe gibt Claude keine Credits aus.

## Was du brauchst

- Einen Claude-Account. Für die Claude App ein bezahlter Plan mit aktivierter Code-Ausführung (Skills laufen nur damit), oder Claude Code.
- Einen Higgsfield-Account mit Abo. Noch keins? Hier anlegen: **https://higgsfield.ai/s/CCIEEH**
- Fotos von deinen Produkten und deinem Laden. Handyfotos reichen.
- Das Einverständnis des Inhabers, falls du das Kit für jemand anderen baust.

## Installation in der Claude App (claude.ai oder Desktop)

1. **Skill herunterladen:** [marketing-kit.zip](https://github.com/Arnie936/higgsfield-marketing-kit/releases/latest/download/marketing-kit.zip)
2. In Claude: **Einstellungen → Fähigkeiten**. Prüfen, dass Code-Ausführung an ist. Unter **Skills** die ZIP-Datei hochladen und den Skill einschalten.
3. **Higgsfield verbinden:** [Diesen Link öffnen](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Higgsfield&connectorUrl=https%3A%2F%2Fmcp.higgsfield.ai%2Fmcp). Er legt den Connector mit einem Klick an. Dann auf Verbinden klicken und bei Higgsfield einloggen. Ohne den Link geht es über **Einstellungen → Connectors → Eigenen Connector hinzufügen**, Name `Higgsfield`, URL `https://mcp.higgsfield.ai/mcp`.
4. **Ein Projekt anlegen:** Für dein Geschäft ein eigenes Claude-Projekt erstellen. Fotos und Logo kannst du gleich ins Projektwissen legen.
5. Im Projekt einen Chat starten, zum Beispiel mit:

   > Bau mir das komplette Marketing für meine Bäckerei.

Hast du Schritt 3 vergessen, merkt der Skill das beim Start und führt dich durch.

## Installation in Claude Code

```bash
git clone https://github.com/Arnie936/higgsfield-marketing-kit.git
mkdir -p ~/.claude/skills
cp -r higgsfield-marketing-kit/marketing-kit ~/.claude/skills/
claude mcp add --transport http --scope user higgsfield https://mcp.higgsfield.ai/mcp
```

Windows (PowerShell):

```powershell
git clone https://github.com/Arnie936/higgsfield-marketing-kit.git
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
Copy-Item -Recurse higgsfield-marketing-kit\marketing-kit "$HOME\.claude\skills\"
claude mcp add --transport http --scope user higgsfield https://mcp.higgsfield.ai/mcp
```

Danach Claude Code starten, `/mcp` aufrufen, Higgsfield auswählen und **Authenticate** wählen. Den `claude mcp add`-Befehl kannst du auch weglassen: Fehlt Higgsfield, trägt der Skill es beim Start selbst ein und sagt dir, wann du neu starten und einloggen musst. Leg einen Ordner für dein Geschäft an, starte darin Claude Code und schreib zum Beispiel:

> /marketing-kit Bau mir das komplette Marketing für meine Bäckerei.

Claude Code legt dort den Ordner `<firmenname>-marketing-kit/` an, mit dem Kit-Brief und einem Unterordner pro Schritt.

## Was der Skill dir abnimmt und was nicht

- Er fragt vor jeder Generierung und zeigt dir die erwarteten Kosten, soweit Higgsfield sie angibt.
- Er sagt dir ehrlich, wenn etwas nicht gut geworden ist (verformtes Produkt, kaputte Schrift, Dialekt klingt falsch).
- Er baut UGC-Videos nur aus **echten** Bewertungen. Erfundene Kundenbewertungen sind in der EU verboten.
- Er kennzeichnet KI-Videos und erinnert dich an die KI-Kennzeichnung beim Posten.
- Er ist **keine Rechtsberatung**. Impressum und Datenschutz auf der Website bitte selbst prüfen oder prüfen lassen.

## Aufbau

```
marketing-kit/
  SKILL.md                    Ablauf, Freigabe-Schleife, Grundregeln
  references/
    setup.md                  Higgsfield MCP verbinden, Videomodell finden
    onboarding.md             das Interview in fünf Runden, Look-Karte
    recht.md                  Einverständnis, Bewertungen, KI-Kennzeichnung, Impressum
    01-website.md             Website über den Higgsfield-Website-Builder
    02-produktfotos.md        Handyfotos zu Packshots und Lifestyle-Bildern
    03-produktvideos.md       kurze Werbeclips
    04-ugc.md                 KI-Person, echte Bewertungen, Dialekt
    05-werbespot.md           Drehbuch, 45-Sekunden-Render, Ändern per Prompt
    happywan.md               was das Videomodell kann, Prompt-Regeln
    uebergabe.md              Übersicht, Posting-Plan, Checkliste
  templates/
    kit-brief.md              Vorlage für den Kit-Brief
```

---

Gebaut von AI mit Arnie. Die Higgsfield-Links in diesem Repo sind Partnerlinks.
