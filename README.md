# Mock Server

Kleine Desktop-App in [Blood](https://github.com/anomalyco/blood) (0.0.28), die per Knopfdruck einen HTTP-Server startet und stoppt.

- Jeder Request mit einer Standard-Methode bekommt auf jedem Pfad `200 OK`. Unbekannte Methoden, fehlerhafte Requests und Bodys über 16 MB lehnt der Server ab, ohne sie zu loggen.
- Alle Requests landen in `requests.db` (SQLite) in dem Ordner, aus dem die App gestartet wurde. Das Fenster listet sie auf; ein Klick zeigt Header und Body.
- Der Server lauscht nur auf `127.0.0.1`.

```sh
blood run                          # starten
blood test                         # Tests
blood build -o mock_server.exe     # Programm bauen
```

`main.blood` enthält das Fenster, `server.blood` den Server, `log.blood` die SQLite-Ablage.
