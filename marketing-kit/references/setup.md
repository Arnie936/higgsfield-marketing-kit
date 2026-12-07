# Setup: Higgsfield MCP verbinden

Das Setup läuft immer zuerst, automatisch, bevor das Onboarding beginnt. Ohne funktionierendes MCP kann kein Schritt laufen. Du prüfst selbst, was fehlt, erledigst, was du selbst erledigen kannst, und führst den Nutzer nur durch die Klicks, die er selbst machen muss.

## 1. Prüfen, ob Higgsfield schon verbunden ist

Schau, ob du Tools des Higgsfield MCP hast (Bildgenerierung, Videogenerierung, Website-Tools wie `get_website_creation_instructions`). Wenn ja, ruf ein Tool auf, das nichts kostet (zum Beispiel eine Modell-, Konto- oder Guthabenabfrage). Antwortet es, ist das Setup erledigt. Mach weiter bei Punkt 4.

Wenn die Tools fehlen oder der Aufruf mit einem Login-Fehler endet, geht es bei Punkt 2 weiter.

## 2. Higgsfield-Account und Abo

Frag den Nutzer: „Hast du schon einen Higgsfield-Account mit Abo?“

- **Nein:** Er legt Account und Abo über diesen Link an: **https://higgsfield.ai/s/CCIEEH**. Sag ihm, dass die Bilder und Videos im Kit Higgsfield-Credits kosten und das Abo dafür nötig ist. Warte, bis er bestätigt, dass er fertig ist.
- **Ja:** direkt weiter zu Punkt 3.

Nenne nur diesen einen Link für Anmeldung und Abo, keinen anderen.

## 3. Verbinden

### Claude App (claude.ai oder Desktop)

Connectors kann nur der Nutzer selbst hinzufügen. Gib ihm diese Schritte:

1. Diesen Link öffnen. Er legt den Higgsfield-Connector mit einem Klick an:
   https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Higgsfield&connectorUrl=https%3A%2F%2Fmcp.higgsfield.ai%2Fmcp
   Falls der Link nicht geht: **Einstellungen → Connectors → Eigenen Connector hinzufügen**, Name `Higgsfield`, URL `https://mcp.higgsfield.ai/mcp`.
2. Auf **Hinzufügen** und dann **Verbinden** klicken und sich bei Higgsfield einloggen.
3. Zurück im Chat: über das **+** bzw. das Tools-Menü unten im Eingabefeld prüfen, dass Higgsfield eingeschaltet ist.
4. „weiter“ schreiben.

Erscheinen die Higgsfield-Tools danach nicht, soll der Nutzer im selben Projekt einen neuen Chat öffnen und „Marketing-Kit weiter“ schreiben. Bei Team- und Enterprise-Plänen muss ein Admin eigene Connectors erlauben. Sag das, wenn das Hinzufügen gesperrt ist.

Empfiehl ein eigenes **Claude-Projekt** für das Geschäft. Fotos, Logo und später der Kit-Brief kommen ins Projektwissen.

### Claude Code

Den Server trägst du selbst ein. Frag kurz, dann führ aus:

```bash
claude mcp add --transport http --scope user higgsfield https://mcp.higgsfield.ai/mcp
```

`--scope user` macht Higgsfield in allen Projekten verfügbar. Gibt es schon einen Eintrag namens `higgsfield`, prüf ihn mit `claude mcp get higgsfield`, statt einen zweiten anzulegen.

Neue MCP-Server lädt Claude Code erst nach einem Neustart. Sag dem Nutzer:

1. Claude Code beenden und mit `claude --continue` neu starten. Dann geht dieser Chat weiter.
2. `/mcp` eingeben, **higgsfield** auswählen, **Authenticate** wählen und im Browser bei Higgsfield einloggen.
3. „weiter“ schreiben.

Danach prüfst du wieder wie in Punkt 1.

## 4. Videomodell finden

Lies aus dem MCP die Liste der Videomodelle und such **HappyWAN**. Trag den genauen Namen bzw. die ID, wie das MCP sie angibt, in den Kit-Brief ein. Lies auch das Parameter-Schema des Videotools (Dauer, Auflösung, Seitenverhältnis, Referenzen, Start- und Endbild, Audio, Bearbeiten, Verlängern). Weichen die Live-Werte von `references/happywan.md` ab, gelten die Live-Werte.

Fehlt HappyWAN, sag es dem Nutzer und frag, ob ein anderes Higgsfield-Videomodell genommen werden soll.

## 5. Fotos an Higgsfield übergeben

Die Fotos des Nutzers müssen als Referenz bei Higgsfield landen.

- Gibt es im MCP ein Upload- oder Media-Tool, nimm das.
- In Claude Code liegen die Dateien lokal in `00-material/`. Lade sie über das Upload-Tool hoch.
- Kann das MCP keine Dateien aus dem Chat annehmen, bitte den Nutzer, die Fotos direkt auf higgsfield.ai hochzuladen. Danach greifst du über das MCP darauf zu.

Teste das mit einem Foto, sobald der Nutzer im Onboarding das erste Foto schickt. So merkst du ein Problem nicht erst in Schritt 2.

## 6. Was sonst noch nötig ist

| | Claude App | Claude Code |
|---|---|---|
| Claude-Plan | bezahlter Plan (Pro, Max, Team, Enterprise) | Claude Code mit Login |
| Code-Ausführung | muss an sein (Einstellungen → Fähigkeiten), sonst laufen keine Skills | nicht nötig |
| Skill | als ZIP hochgeladen und eingeschaltet | in `~/.claude/skills/marketing-kit/` |
| Websuche | optional, damit du bestehende Website und Bewertungen lesen kannst | optional |
| ffmpeg | nicht nötig | optional, für Kontaktbögen aus Videos. Prüfen mit `ffmpeg -version`, vor einer Installation fragen |

Wenn der Skill läuft, sind Plan, Code-Ausführung und Skill-Installation bereits erledigt. Du musst sie nur ansprechen, wenn etwas davon offensichtlich fehlt.

## Wenn etwas nicht geht

Klappt die Verbindung nach dem zweiten Versuch nicht, stopp und sag dem Nutzer genau, was fehlt (zum Beispiel „Login bei Higgsfield abgelaufen“ oder „Connector ist im Chat ausgeschaltet“). Weich nicht auf einen anderen Weg aus, etwa ein CLI oder die Higgsfield-Website, ohne zu fragen.
