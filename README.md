# Mock Server

Kleine Desktop-App in [Blood](https://github.com/anomalyco/blood) (0.0.28), die per Knopfdruck einen HTTP-Server startet und stoppt.

- `GET /health` antwortet mit `200 OK`, alles andere mit `404`.
- Der Server lauscht nur auf `127.0.0.1`.

```sh
blood run                          # starten
blood test                         # Tests
blood build -o mock_server.exe     # Programm bauen
```

`main.blood` enthält das Fenster, `server.blood` Routen und Serverlauf.
