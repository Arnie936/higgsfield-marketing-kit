# Setup: Higgsfield MCP verbinden

Prüfe das Setup, bevor du das Onboarding beginnst. Ohne funktionierendes MCP kann kein Schritt laufen.

## 1. Ist das MCP schon da?

Schau, ob du Tools des Higgsfield MCP hast (Bildgenerierung, Videogenerierung, Website-Tools wie `get_website_creation_instructions`). Wenn ja, ruf ein harmloses Tool auf, das nichts kostet (zum Beispiel eine Modell- oder Kontoabfrage), um zu sehen, dass die Verbindung wirklich steht.

Wenn die Tools fehlen, führ den Nutzer durch die Einrichtung für seine Umgebung.

## 2a. Claude App (claude.ai oder Desktop)

1. Einen Higgsfield-Account anlegen oder einloggen: https://higgsfield.ai/s/mcp-arnold-oberleiter-PGBQCb
2. In Claude: **Einstellungen → Connectors**. Higgsfield aus dem Verzeichnis hinzufügen. Steht es dort nicht, über **Eigenen Connector hinzufügen** mit der URL `https://mcp.higgsfield.ai/mcp`.
3. Auf **Verbinden** klicken und den Login bei Higgsfield bestätigen.
4. Im Chat über das Tools-Menü prüfen, dass Higgsfield eingeschaltet ist.
5. Empfehlung: Für das Geschäft ein eigenes **Claude-Projekt** anlegen. Fotos, Logo und später der Kit-Brief kommen ins Projektwissen. So geht nichts verloren, wenn ein Chat zu lang wird.

## 2b. Claude Code

```bash
claude mcp add --transport http higgsfield https://mcp.higgsfield.ai/mcp
```

Danach in Claude Code `/mcp` aufrufen, Higgsfield auswählen und den Login im Browser bestätigen. Wer noch keinen Account hat, legt ihn hier an: https://higgsfield.ai/s/mcp-arnold-oberleiter-PGBQCb

Optional, aber hilfreich: `ffmpeg -version`. Mit ffmpeg kannst du Kontaktbögen aus Videos ziehen und Videos fürs Web verkleinern. Fehlt es, frag vor einer Installation.

## 3. Videomodell finden

Lies aus dem MCP die Liste der Videomodelle und such **HappyWAN**. Merk dir den genauen Modellnamen bzw. die ID, wie das MCP sie angibt, und trag sie in den Kit-Brief ein. Lies dir auch das Parameter-Schema des Videotools an (Dauer, Auflösung, Seitenverhältnis, Referenzen, Start- und Endbild, Audio). Wenn die Live-Werte von `references/happywan.md` abweichen, gelten die Live-Werte.

Fehlt HappyWAN, sag es dem Nutzer und frag, ob ein anderes Modell genommen werden soll.

## 4. Fotos an Higgsfield übergeben

Die Fotos des Nutzers müssen als Referenz bei Higgsfield landen.

- Gibt es im MCP ein Upload- oder Media-Tool, nimm das.
- In Claude Code liegen die Dateien lokal in `00-material/`. Lade sie über das Upload-Tool hoch.
- Kann das MCP keine Dateien aus dem Chat annehmen, bitte den Nutzer, die Fotos direkt auf higgsfield.ai hochzuladen. Danach greifst du über das MCP darauf zu.

Teste das mit einem Foto, bevor das Onboarding endet. So merkst du ein Problem nicht erst in Schritt 2.
