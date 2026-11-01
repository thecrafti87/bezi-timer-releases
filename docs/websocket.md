# BeZi Timer – WebSocket-Schnittstelle

Fremdsoftware kann den laufenden Timer live mitlesen: Restzeit, Zustand, Nachricht
an die Bühne, laufender und nächster Programmpunkt.

Gedacht für Anzeigen und Fernbedienungen, die mitlaufen sollen – zum Beispiel
Bauchbinden-Player, Studio-Uhren, eigene Dashboards.

---

## In zwei Sätzen

Verbinde dich mit `ws://<timer-rechner>:8080/ws`. Du bekommst sofort eine
Begrüßung und den vollen Zustand, danach bei jeder Änderung einen neuen Zustand –
mindestens einmal pro Sekunde, weil die Uhrzeit mitläuft. Du musst nichts anfragen.

```js
const ws = new WebSocket('ws://192.168.1.50:8080/ws')
ws.onmessage = (e) => {
  const m = JSON.parse(e.data)
  if (m.type === 'state') console.log(m.timer.displayMs, m.event?.title)
}
```

---

## Zwei Sprachen

Dieselbe Adresse spricht zwei Formate – du wählst es über einen Parameter:

| Adresse | Format |
|---|---|
| `ws://…/ws` | **BeZi Timer** (Vorgabe) – vollständig, mit Hochzähler, externer Quelle und Nachrichtenfarbe |
| `ws://…/ws?format=ontime` | **Ontime v4** – für Software, die bereits Ontime liest, ohne eine Zeile Änderung |

Das Ontime-Format ist nur eine Übersetzung aus demselben Zustand. Es zeigt
weniger, weil Ontime manches nicht vorsieht (Hochzähler, externe Quelle,
Nachrichtenfarbe) – wer das braucht, nimmt das eigene Format.

## Verbindung

| | |
|---|---|
| Adresse | `ws://<timer-rechner>:<webport>/ws` |
| Standard-Port | **8080** (derselbe wie die Crew-Ansichten; im Timer unter *Verbindungen → Crew-Ansichten* änderbar) |
| Unterprotokoll | keines |
| Anmeldung | keine – Mitlesen ist frei, so wie die Crew-Ansichten |
| Komprimierung | keine (`permessage-deflate` wird nicht ausgehandelt) |

Der WebSocket hängt am selben Server wie die Crew-Ansichten. Wer `http://…:8080/`
im Browser erreicht, erreicht auch den WebSocket – es gibt keinen zweiten Port
und keine zusätzliche Firewall-Regel.

**Die Verbindung kann jederzeit abreißen** (Timer neu gestartet, WLAN weg). Baue
sie nach ein paar Sekunden neu auf; beim Verbinden kommt ohnehin der volle
Zustand, du musst nichts nachholen.

---

## Nachrichten

Alles ist JSON mit einem Feld `type`. Was du nicht kennst, ignoriere einfach –
es können jederzeit Felder dazukommen.

### `hello` – einmal direkt nach dem Verbinden

```json
{
  "type": "hello",
  "v": 1,
  "app": "bezi-timer",
  "appVersion": "0.19.0"
}
```

`v` ist die Fassung dieses Formats. Prüfe sie, wenn du später auf Nummer sicher
gehen willst; solange `v` gleich bleibt, ändert sich die Bedeutung der Felder nicht.

### `state` – der Zustand, bei jeder Änderung

```json
{
  "type": "state",
  "v": 1,
  "timer": {
    "state": "PLAYING",
    "remainingMs": 123400,
    "elapsedMs": 176600,
    "durationMs": 300000,
    "displayMs": 123400,
    "phase": "none",
    "overtime": false,
    "countUp": false,
    "external": false,
    "mode": "TIMER",
    "clock": "14:03:12"
  },
  "message": {
    "text": "Bitte zum Ende kommen",
    "visible": true,
    "color": "warn",
    "blink": false
  },
  "event": {
    "number": 4,
    "id": "e1m2k3",
    "title": "Keynote",
    "speaker": "Anna Berger",
    "scheduledStart": "14:35",
    "durationMs": 1200000,
    "type": "timer"
  },
  "next": {
    "number": 5,
    "id": "e1m2k4",
    "title": "Pause",
    "speaker": "",
    "scheduledStart": "14:55",
    "durationMs": 900000,
    "type": "timer"
  },
  "plan": {
    "events": 12,
    "finishClock": "14:55:00",
    "driftMs": 60000
  }
}
```

---

## Die Felder

### `timer`

| Feld | Bedeutung |
|---|---|
| `state` | `"STOPPED"`, `"PLAYING"` oder `"PAUSED"` |
| `remainingMs` | Restzeit in Millisekunden. **Negativ heißt Überziehung.** |
| `elapsedMs` | Verstrichene Zeit in Millisekunden |
| `durationMs` | Eingestellte Dauer des Punkts |
| **`displayMs`** | **Die Zahl, die du anzeigen solltest** – siehe unten |
| `overtime` | `true`, sobald die Zeit abgelaufen ist |
| `countUp` | `true`, wenn der Punkt hochzählt statt herunter |
| `external` | `true`, wenn die Zeit von außen kommt (QLab, HyperDeck, PowerPoint) |
| `phase` | `"none"`, `"warning"`, `"danger"` oder `"overtime"` – fertige Warnstufe nach den im Timer eingestellten Schwellen. Damit musst du die Farbe nicht selbst ausrechnen. |
| `mode` | Was die Bühne zeigt: `"TIMER"`, `"CLOCK"`, `"BLACK"` oder `"TEST"` |
| `clock` | Wanduhr des Timer-Rechners als `"HH:MM:SS"` |

### Wichtig: nimm `displayMs`

Der BeZi Timer kennt zwei Betriebsarten. Normalerweise zählt ein Punkt **herunter**,
dann ist die anzuzeigende Zahl `remainingMs`. Es gibt aber auch **Hochzähler**
(`countUp: true`) – zum Beispiel für Diskussionen –, und dort ist die anzuzeigende
Zahl `elapsedMs`.

`displayMs` nimmt dir die Entscheidung ab und enthält immer die richtige:

```js
const sekunden = Math.floor(Math.abs(m.timer.displayMs) / 1000)
```

Nimmst du stattdessen `remainingMs`, zeigt deine Anzeige bei einem Hochzähler
rückwärts laufende Zahlen.

**Die Farbe kommt weiterhin aus `remainingMs`**: Auch ein Hochzähler wird rot,
wenn die eingestellte Dauer überschritten ist – dann ist `remainingMs` negativ
und `overtime` ist `true`.

### `message` – Nachricht an die Bühne

| Feld | Bedeutung |
|---|---|
| `text` | Der Text |
| `visible` | `true`, wenn die Nachricht gerade steht |
| `color` | `"normal"`, `"warn"` (dringend) oder `"danger"` (sofort) |
| `blink` | `true`, wenn sie blinken soll |

### `event` und `next` – laufender und nächster Punkt

Beide können `null` sein (kein Punkt geladen, kein nächster vorhanden).

| Feld | Bedeutung |
|---|---|
| `number` | Laufnummer, so wie sie im Timer steht – Text-Zeilen und Gruppen zählen nicht mit |
| `id` | Unveränderliche Kennung des Punkts |
| `title` | Titel |
| `speaker` | Sprecher, oft leer |
| `scheduledStart` | Geplante Startzeit als `"HH:MM"`, leer wenn keine gesetzt |
| `durationMs` | Geplante Dauer |
| `type` | `"timer"` oder `"external"` (Zeit kommt von QLab, HyperDeck, PowerPoint) |

`next` überspringt Text-Zeilen und Gruppen – es ist wirklich der nächste Punkt,
der laufen wird.

### `plan`

| Feld | Bedeutung |
|---|---|
| `events` | Anzahl echter Programmpunkte |
| `finishClock` | Voraussichtliches Ende des laufenden Punkts, `"HH:MM:SS"` oder `null` |
| `driftMs` | Abweichung vom Plan in Millisekunden; **positiv = später als geplant**, `null` wenn der Punkt keine Sollzeit hat |

---

## Taktung

- **Beim Verbinden**: `hello`, dann sofort ein `state`.
- **Danach**: ein `state` bei jeder Änderung, aber nur wenn sich wirklich etwas
  geändert hat. Weil `clock` sekundengenau mitläuft, kommt praktisch mindestens
  einmal pro Sekunde eine Nachricht – auch wenn der Timer steht.
- Es gibt **kein** Abfragen und keine Anfragen deinerseits. Höre einfach zu.
- Der Timer schickt alle 20 Sekunden ein Ping. Übliche WebSocket-Bibliotheken
  und alle Browser antworten von selbst; du musst nichts tun.
- Hinkt eine Verbindung stark hinterher, lässt der Timer für sie einzelne
  Zwischenstände aus, statt sie zu stauen. Eine laufende Show darf nie auf eine
  langsame Anzeige warten.

---

## Was du schicken kannst

Gesteuert wird (noch) nicht, aber zwei Dinge beantwortet der Timer:

**Lebenszeichen.** Schickst du `{"tag":"ping","payload":123}`, kommt
`{"tag":"pong","payload":123}` zurück – dieselbe Nutzlast, damit du Laufzeiten
messen oder Antworten zuordnen kannst. Nötig ist das nicht: Der Timer sendet
ohnehin mindestens einmal pro Sekunde und schickt selbst alle 20 Sekunden ein
WebSocket-Ping.

**Version.** `{"tag":"version"}` wird mit `{"tag":"version","payload":"0.19.0"}`
beantwortet.

Alles andere wird angenommen und verworfen.

## Passwort

Mitlesen ist frei – wie die Crew-Ansichten, die auch ohne Passwort laufen.

Hat der Timer ein Bediener-Passwort und du hängst `?token=…` an die Adresse,
wird es geprüft. Stimmt es nicht, wird die Verbindung mit Code **1008**
geschlossen. Ohne `?token=` kommst du weiterhin zum Mitlesen durch.

## Steuern

In dieser Fassung ist die Schnittstelle **nur zum Mitlesen**. Was du schickst,
wird angenommen und verworfen.

Steuern geht heute über die HTTP-API auf demselben Port – dieselben Vokabeln:

```
GET http://<timer>:8080/api/status      Zustand einmalig abfragen
GET http://<timer>:8080/api/go          starten
GET http://<timer>:8080/api/pause       pausieren
GET http://<timer>:8080/api/toggle      umschalten
GET http://<timer>:8080/api/next        nächster Punkt
GET http://<timer>:8080/api/cue?n=3     Punkt 3 laden
GET http://<timer>:8080/api/message?text=Hallo
```

Ist im Timer ein Bediener-Passwort gesetzt, brauchen die steuernden Aufrufe ein
Token (`/api/auth`); `/api/status` bleibt frei.

Steuerbefehle über den WebSocket kommen, wenn sie gebraucht werden – sag Bescheid.

---

## Das Ontime-Format im Einzelnen

Mit `?format=ontime` entfallen `hello` und das eigene Format. Du bekommst
stattdessen – beim Verbinden und bei jeder Änderung:

```json
{
  "tag": "runtime-data",
  "payload": {
    "clock": "14:03:12",
    "timer": {
      "current": 123400,
      "playback": "play",
      "duration": 300000,
      "elapsed": 176600,
      "phase": "none"
    },
    "eventNow":  { "title": "Keynote", "cue": "4", "id": "e1m2k3" },
    "eventNext": { "title": "Pause",   "cue": "5", "id": "e1m2k4" }
  }
}
```

| Feld | Bedeutung |
|---|---|
| `timer.current` | Restzeit in Millisekunden, **negativ = Überzeit** |
| `timer.playback` | `play`, `pause`, `armed` (Punkt geladen, noch nicht gestartet) oder `stop` (nichts geladen) |
| `timer.duration` | Eingestellte Dauer |
| `timer.elapsed` | Verstrichene Zeit |
| `timer.phase` | `none`, `warning`, `danger`, `overtime` |
| `eventNow` / `eventNext` | `title`, `cue` (die Laufnummer als Text) und `id`; `null`, wenn es keinen gibt |

**Es kommt immer der volle Stand**, nicht nur die geänderten Teile. Ein Client,
der Teilstücke zusammenführt, kommt damit zurecht.

`roll` gibt es nicht (der BeZi Timer kennt keinen zeitgesteuerten Selbstlauf),
ebenso wenig `auxtimer1–3`. Ein **Hochzähler** erscheint hier als gewöhnlicher
Punkt: `current` zählt herunter und wird negativ, `phase` wird `overtime`. Wer
sehen will, dass es ein Hochzähler ist, braucht das eigene Format.

## Was es (noch) nicht gibt

Damit du nicht danach suchst:

- keine Steuerung über den WebSocket (siehe oben)
- keine Liste aller Programmpunkte – nur der laufende und der nächste
- keine Anmeldung für das Mitlesen
- im Ontime-Format: kein `roll`, keine `auxtimer`, kein `message`-Teil

---

## Stabilität dieser Schnittstelle

Es gilt: **Es kommt nur dazu, es wird nichts umbenannt und nichts entfernt.**

Neue Felder können jederzeit auftauchen – ignoriere, was du nicht kennst, dann
bleibt dein Code heil. Sollte sich die Bedeutung eines vorhandenen Feldes
einmal ändern, bekommt die Nachricht eine höhere `v`, und beide Fassungen laufen
eine Weile nebeneinander.

---

## Zum Ausprobieren

`docs/websocket-beispiel.html` im Browser öffnen, Adresse eintragen, fertig –
eine Seite ohne Abhängigkeiten, die den laufenden Timer anzeigt. Taugt zum
Prüfen, ob die Verbindung steht, und als Vorlage.

Oder schnell auf der Kommandozeile, ohne Datei:

```bash
node -e "const w=new WebSocket('ws://127.0.0.1:8080/ws');w.onmessage=e=>console.log(e.data)"
```

(Node 22 oder neuer – ältere Fassungen haben keinen eingebauten WebSocket-Client.)
