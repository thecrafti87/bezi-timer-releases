# BeZi Timer - Downloads

Fertige Installer des BeZi Timers (Show-Timer mit Ablaufplan, Crew-Ansichten,
Interspace-, Companion-, OSC-, QLab- und HyperDeck-Anbindung).

Die jeweils neueste Version liegt unter **Releases**.

Hinweis: Die App ist unsigniert - beim ersten Start Rechtsklick -> "Oeffnen".

## Fuer Entwickler: den laufenden Timer mitlesen

Ab Version 0.21.0 koennen andere Programme den laufenden Timer ueber WebSocket
live mitlesen - Restzeit, Zustand, Nachricht an die Buehne, laufender und
naechster Programmpunkt. Adresse ist `ws://<timer-rechner>:8080/ws`, also
derselbe Port wie die Crew-Ansichten. Mitlesen aendert nie etwas am Timer.

- **Beschreibung:** [docs/websocket.md](docs/websocket.md)
- **Beispielseite zum Ausprobieren:** [docs/websocket-beispiel.html](docs/websocket-beispiel.html)
  (herunterladen, im Browser oeffnen, Adresse eintragen)

Software, die bisher nur Ontime liest, laeuft ohne Umbau mit:
`ws://<timer-rechner>:8080/ws?format=ontime` spricht das Format von Ontime v4.
