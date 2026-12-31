# Mock Server

Kleine Desktop-App in [Blood](https://github.com/anomalyco/blood) (0.0.28), die per Knopfdruck einen HTTP-Server startet und stoppt.

- Jeder Request mit einer Standard-Methode bekommt auf jedem Pfad `200 OK`, solange kein Workspace etwas anderes festlegt. Unbekannte Methoden, fehlerhafte Requests und Bodys über 16 MB lehnt der Server ab, ohne sie zu loggen.
- Alle Requests landen in `requests.db` (SQLite) in dem Ordner, aus dem die App gestartet wurde. Das Fenster listet sie auf; ein Klick zeigt Header und Body.
- **Workspaces** fassen alle Requests unter einem Pfad zusammen, z. B. `/ws1` und `/ws1/*`; bei verschachtelten Pfaden gilt der längste. Alles Übrige steht unter „Andere“, auch die Requests gelöschter Workspaces.
- **Anmeldung** pro Workspace: Basic Auth, Bearer Token oder beides (dann genügt eins davon). Ohne gültige Anmeldung kommt `401`.
- **Endpunkte** pro Workspace antworten auf genau ihrem Pfad mit festem Status, Content-Type und Body. Ein Endpunkt für eine bestimmte Methode geht vor einem für alle.
- Änderungen gelten sofort, auch bei laufendem Server. Workspaces liegen ebenfalls in `requests.db`, **Passwörter und Tokens im Klartext**.
- Der Server lauscht nur auf `127.0.0.1`.

```sh
blood run                          # starten
blood test                         # Tests
blood build -o mock_server.exe     # Programm bauen
```

| Datei | Inhalt |
| --- | --- |
| `main.blood` | Zustand des Fensters und was jede Aktion ändert |
| `view.blood` | Darstellung |
| `text_area.blood` | mehrzeiliges Textfeld für den Body |
| `server.blood` | HTTP-Server |
| `workspaces.blood` | Zuordnung, Anmeldung und Antworten der Workspaces |
| `store.blood` | SQLite-Ablage |
