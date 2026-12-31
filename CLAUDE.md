# Hinweise für Agents

Was die App kann und welche Datei wofür zuständig ist, steht in `README.md`. Hier steht, was man beim Arbeiten sonst erst mühsam herausfindet.

## Konventionen

- Oberfläche und README auf Deutsch, Code und Kommentare auf Englisch.
- In der Oberfläche heißt es „Responses“, im Code und in der Datenbank `Endpoint`/`endpoints`. „Andere“ ist im Code `workspace: .None` und in der Datenbank `NULL`.
- Ändert sich das Verhalten, `README.md` mitziehen.
- `mock_server.exe` ist nicht im Git. Der Nutzer startet sie aus dem Projektordner, also nach jeder fertigen Änderung neu bauen.

- Farben: nur Weiß, Grau und Rot, auch beim JSON (`JsonPart.color`). Grün und Blau wollte der Nutzer ausdrücklich nicht.

## Tickets und Git

- Tickets sind GitHub-Issues: `gh issue view <Nr> --json title,body,comments,labels`.
- Gearbeitet wird auf `dev`, das ist auf GitHub auch der Standard-Branch. `Closes #<Nr>` im Commit schließt ein Ticket daher beim Push.
- Nur committen und pushen, wenn der Nutzer es sagt. Commit-Nachrichten auf Englisch.

## Prüfen

Vor dem Abschluss müssen alle drei durchlaufen. Sie sind unabhängig, also parallel starten (Bash, zusammen etwa 20 s):

```sh
T=$(mktemp -d)
blood test >$T/test 2>&1 & blood lint >$T/lint 2>&1 & blood build -o "$(cygpath -m $T)/mock_server.exe" >$T/build 2>&1 &
wait; tail -n 30 $T/test $T/lint $T/build
```

- `blood check --all-errors` ist schnell, reicht aber nicht: Manche Fehler (z. B. `view_escapes`) meldeten erst Test oder Build.
- Einzelner Test: `blood test 'mock_server.<Testname>'`.
- Bei Änderungen an der Darstellung zusätzlich das echte Fenster ansehen. Abgeschnittener Text und falsche Farben fielen nur im Screenshot auf, nie in Tests. Dabei auch Umlaute, Tabs, breite Zeichen (日本) und überlange Zeilen ausprobieren.
- Zeigt eine Änderung Daten beliebiger Länge an, auch die Last messen (CPU-Zeit des Prozesses vor und nach dem Öffnen), z. B. mit `[1,1,1,…]` aus 15.000 Zahlen als Body.

## `requests.db` gehört dem Nutzer

- Die Datei im Projektordner enthält echte Daten, auch Zugangsdaten im Klartext. Nicht öffnen, ändern oder löschen.
- Die App nimmt die `requests.db` aus dem **Arbeitsverzeichnis**. Zum Ausprobieren die `.exe` in einen Temp-Ordner kopieren und **dort** starten, nie `blood run` im Projektordner. Testdaten bei geschlossener App mit Python `sqlite3` einfügen; solange sie läuft, ist die Datei gesperrt.
- Schema ändern: in `store.blood` einen Schritt an `MIGRATIONS` **anhängen**, bestehende nie ändern. Mit einer Datei im vorigen Format testen (Vorbild: „a file from before workspaces keeps its requests“).

## Architektur

- Der UI-Thread besitzt `State` und `Store`. Alle Änderungen laufen über `Msg` und `on` in `main.blood`; `view.blood` zeichnet nur.
- Start: Der UI-Thread bindet den Port und schickt den Server über `Control.jobs` an den Task `run_servers`. Stop: `ServerHandle.shutdown()`; `Msg.Poll` (alle 100 ms) merkt, wann er beendet ist.
- Der Server fasst die Datenbank nie an. Er schickt Requests über `Control.seen`, `Poll` speichert sie. Er antwortet nach `Control.workspaces`, einer Kopie von `State.workspaces`. Nach jeder Änderung an Workspaces oder Endpoints deshalb `load_workspaces` aufrufen. Ebenso ist `Control.cors` eine Kopie von `State.cors`; beide setzt `set_cors`.
- `on` schließt das Methoden-Dropdown bei jeder Nachricht außer `Poll`.

- Request-Bodys werden nur für die Anzeige eingerückt (`Selected.json`), gespeichert bleiben sie unverändert. Bodys von Responses werden nie umformatiert, denn sie werden genau so gesendet.
- `json_tokens` lehnt nichts ab, weil auch halb getippter Text eingefärbt wird. Es ist kein Prüfer für gültiges JSON.

## Oberfläche

- Jede Größe in `view.blood` und `text_area.blood` mit `SCALE` multiplizieren, und jedem Text eine `font` geben, sonst bleibt er klein.
- `ui.kit.*` hat feste Größen, und die eingebaute Skalierung von `ui` endet bei 1,6. Deshalb die eigenen `button`, `tabs`, `switch`, `field_style` und `draw_method` in `view.blood` verwenden.
- Textfelder sind ohne `h` in der `FieldSpec` fest 34 pt hoch. Ein Button ohne `bg` bekommt einen dunklen Hintergrund; durchsichtig ist `ui.Color.clear()`.
- Mehrfarbigen Text kennt `ui` nur als `v.paint_text`. Der muss vor allen Kindern der Gruppe kommen und ist für Screenreader unsichtbar, siehe `paint_code_line` in `text_area.blood`.
- Lange Texte nicht als ein Element pro Zeile zeichnen: Bei 10.000 Zeilen hing das Fenster. `draw_json` malt alles in ein Element. `draw_text_area` legt noch Elemente pro Zeile an, mit sehr langen Bodys ist es nicht gemessen.
- `std.bytes.of_str` kopiert den ganzen Text, also nie pro Zeichen aufrufen. `text.byte(i)` kopiert nicht.
- Der mehrzeilige Editor von `ui` wird von `ui.app` auf dem Desktop nicht angesteuert, daher `TextArea`.
- `run_window` ersetzt `ui.app.run`, weil die Zwischenablage das Fenster-Handle braucht.

### Fenster ohne Bildschirm testen

`ui_tests.blood` ist das Vorbild: `ui.Scene` mit `ui.FakeShell` zeichnet, `press` schickt Eingaben. Die Szene muss so groß sein wie das echte Fenster, sonst sind Elemente außerhalb per Tab nicht erreichbar.

### Echtes Fenster bedienen

Mit dem Skill `orca-computer-use`, falls vorhanden (`$ORCA_CLI_COMMAND`, läuft im Hintergrund):

- `computer get-app-state --app mock_server --json` liefert Elementbaum und Screenshot-Pfad, `computer click --element-index N --app mock_server --json` klickt.
- Vor jedem Klick den Zustand neu holen, die Nummern ändern sich. Ohne das ging der erste Klick nach einem Neustart ins Leere.
- Text eintippen geht so nicht. Daten vorher in die Datenbank schreiben und Eingaben in `ui_tests.blood` testen.
- Die Reihenfolge im Elementbaum ist nicht die auf dem Bildschirm; dafür zählt der Screenshot.
- Der Klick auf „Close“ meldet `app_not_found`, weil das Fenster dann weg ist. Das ist kein Absturz, der Exit-Code zeigt es.
- Der Port lässt sich so nicht ändern, 8080 muss also frei sein.

## Blood 0.0.28

Die Sprache ist neu, also nachschlagen statt raten: `blood guide list`, `blood guide <Thema>`, `blood show <Symbol>`, `blood map --sig '<Muster>'`. `show` und `map` scheitern, solange das Projekt Ladefehler hat. Der Quelltext der Pakete liegt in `$LOCALAPPDATA/blood/cache/v1/pkgs/<Hash>/` (Name in der jeweiligen `package.blood`), die `*_tests.blood` dort sind gute Beispiele.

Stolperfallen:

- Kein veränderliches Matching (`if mut x is .Some(mut y)`), keine Typ-Aliase. `copy` und `clone` sind als Methodennamen reserviert, `workspace.blood` als Dateiname.
- Ein `str`-Ausschnitt, der seine Quelle überlebt, braucht `.clone()`.
- Closures, die etwas einfangen, lassen sich nicht in einem `let` speichern, nur direkt übergeben. Stattdessen eine Funktion schreiben.
- `for x in move xs` braucht ein eigenes `let xs`, kein Literal.
- Benannte Argumente beim Aufruf gehen nicht zuverlässig (`w: .Fill` wurde abgelehnt), also der Reihe nach übergeben.
- Was verbraucht werden muss (`Store`, `Control`, Channel, `ServerHandle`, `TempDir`), direkt nach dem Anlegen mit `defer x.close()` bzw. `release()` absichern, vor jedem `?`. Im `scope` mit `fork` kein `?` vor `join_ok`.
- Ein Layer kann einen lokalen `Mutex` nicht direkt einfangen; über eine Hilfsfunktion mit Parameter gehen (`send` in `server_tests.blood`).
- Eine `priv`-Methode (`priv fn T.f`) ist nur in ihrer Datei aufrufbar, eine freie `priv fn` dagegen im ganzen Namespace, auch in Tests.
- `std.sys.Host` nur in `main` und Tests verwenden.
- Wer einen Paket-Namespace direkt benutzt, muss das Paket in `package.blood` eintragen und mit `blood pkg lock` neu sperren.

## Bekannte Grenzen

- Echtes Tippen, Markieren mit der Maus und die Zwischenablage im Body-Feld sind nur automatisch getestet oder gar nicht, nie von Hand durch einen Agent.
- Keine Platzhalter in Pfaden (`/users/:id`).
- Nur unter Windows ausprobiert.
