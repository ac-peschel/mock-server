# Mock Server

Kleine Desktop-App in [Blood](https://github.com/anomalyco/blood) (0.0.28), die per Knopfdruck einen HTTP-Server startet und stoppt.

- Jeder Request mit einer Standard-Methode bekommt auf jedem Pfad `200 OK`, solange kein Workspace etwas anderes festlegt. Unbekannte Methoden, fehlerhafte Requests und Bodys über 16 MB lehnt der Server ab, ohne sie zu loggen.
- Alle Requests landen in `requests.db` (SQLite) in dem Ordner, aus dem die App gestartet wurde. Das Fenster zeigt die angefragten Pfade (ohne Query-String); aufgeklappt stehen darunter Methode und Zeitstempel der einzelnen Requests, und ein Klick darauf zeigt auch Status, Header und Body.
- **Workspaces** fassen alle Requests unter einem Pfad zusammen, z. B. `/ws1` und `/ws1/*`; bei verschachtelten Pfaden gilt der längste. Alles Übrige steht unter „Andere“, auch die Requests gelöschter Workspaces.
- **Anmeldung** pro Workspace: Basic Auth, Bearer Token oder beides (dann genügt eins davon). Ohne gültige Anmeldung kommt `401`.
- **Responses** pro Workspace sind feste Antworten für genau einen Pfad, mit Status, Content-Type und Body. Eine Response für eine bestimmte Methode geht vor einer für alle; eine für GET beantwortet auch HEAD.
- **CORS** (Schalter neben „Start“, anfangs aus) lässt Webseiten jeder Herkunft im Browser auf den Server zugreifen, auch mit Anmeldung und Cookies. Preflight-Anfragen beantwortet er dann selbst mit `204`, noch vor Anmeldung und Responses; geloggt werden sie trotzdem.
- JSON in Request- und Response-Bodys wird farbig dargestellt, sobald der Text mit `{` oder `[` beginnt. Request-Bodys werden dabei eingerückt angezeigt, gespeichert bleiben sie unverändert.
- Änderungen gelten sofort, auch bei laufendem Server. Workspaces und der CORS-Schalter liegen ebenfalls in `requests.db`, **Passwörter und Tokens im Klartext**.
- Der Server lauscht nur auf `127.0.0.1`.

```sh
blood run                          # starten
blood test                         # Tests
blood build -o mock_server.exe     # Programm bauen
```

## Release

Auf GitHub unter **Actions → Release → Run workflow** `patch`, `minor` oder `major` wählen, oder:

```sh
gh workflow run release.yml -f bump=patch
```

Der Workflow erhöht `version` in `package.blood`, testet und baut. Erst wenn das klappt, pusht er Commit und Tag `vX.Y.Z` nach `dev` und legt das Release mit `mock_server.exe` und SHA-256-Datei an. Die Blood-Version dafür steht in `package.blood` unter `toolchain`. Die `.exe` braucht Windows x64 und eine CPU mit AVX2.

## Dateien

| Datei | Inhalt |
| --- | --- |
| `main.blood` | Zustand des Fensters und was jede Aktion ändert |
| `view.blood` | Darstellung; `SCALE` legt die Größe der Oberfläche fest |
| `text_area.blood` | mehrzeiliges Textfeld für den Body, Anzeige von Code |
| `json.blood` | Zerlegung, Einrückung und Farben für JSON |
| `server.blood` | HTTP-Server |
| `workspaces.blood` | Zuordnung, Anmeldung und Antworten der Workspaces |
| `store.blood` | SQLite-Ablage |
