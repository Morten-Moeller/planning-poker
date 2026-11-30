# Planning Poker

Planning Poker für Scrum-Teams, die ihre Issues in GitLab führen: Das Team schätzt ein Issue
gemeinsam und in Echtzeit, und das vereinbarte Ergebnis steht danach als Kommentar am Issue.

Der Scrum Master legt eine Sitzung an, teilt die Einladungslinks für Entwickler und Zuschauer,
wählt ein Issue und gibt es frei. Die Entwickler wählen verdeckt eine Karte, der Scrum Master löst
auf, lässt bei Bedarf erneut schätzen und übernimmt den vereinbarten Wert als Kommentar an das
GitLab-Issue.

![Ablauf im Demo-Modus: Sitzung anlegen, zwei Runden schätzen, Ergebnis übernehmen](docs/assets/demo-modus.gif)

Die Aufnahme zeigt das Angular-Frontend im Demo-Modus aus der Sicht des Scrum Masters. Der
Demo-Modus läuft ohne GitLab-Token mit Beispieldaten (Abschnitt Demo-Modus).

Das Projekt ist als Lösung einer Coding Challenge entstanden und wird seitdem weitergeführt. Der
Stand der Abgabe trägt den Tag `abgabe`.

| Teil | Umsetzung |
|---|---|
| Backend | Quarkus 3 auf Java 25. Es hält die Sitzungen im Arbeitsspeicher, prüft Rollen und Phasen und spricht als einziger Teil mit GitLab. |
| Frontend | Angular 22. Dieselbe Oberfläche gibt es ein zweites Mal mit React 19 (`frontend-react/`). |
| Echtzeit | Nach jeder Änderung sendet der Server jedem Teilnehmer per WebSocket den vollständigen, je Rolle gefilterten Zustand. |
| Vertrag | OpenAPI, aus dem Backend generiert; beide Frontends beziehen ihre Typen daraus. |
| Tests | Unit- und Integrationstests je Projekt, dazu eine Playwright-Suite, die gegen beide Frontends und ein GitLab-Double läuft. |
| Arbeitsweise | Entwickelt mit KI-Agenten unter dem AI Development Harness: Jede Änderung beginnt mit einer Spec, die eine Person freigibt, und endet in einem Pull Request mit KI-Review. Die Entscheidungen stehen als ADRs in `docs/adr/` (Abschnitt Entwicklung). |

## Schnellstart

Voraussetzungen: JDK 25 (`JAVA_HOME`), Node in der Version aus `.nvmrc`, pnpm 12 und Git. Ein
GitLab-Token mit Scope `api` (Abschnitt GitLab, Absatz Token) ist nur für echte Projekte nötig;
ohne Token läuft die Anwendung im Demo-Modus mit Beispielprojekten (Abschnitt Demo-Modus). Ohne
JDK, Node und pnpm startet `docker compose up --build --wait` alles (Abschnitt Mit Docker
starten). Aus
einem frischen Klon starten fünf Befehle die Anwendung; die letzten beiden laufen je in einem
eigenen Terminal:

```bash
git clone https://github.com/Morten-Moeller/planning-poker.git && cd planning-poker
cp .env.example .env    # GITLAB_TOKEN eintragen oder leer lassen (Demo-Modus), write-weight prüfen
make install            # Abhängigkeiten, Playwright-Browser
make backend            # Backend auf http://localhost:8080 (BACKEND_PORT)
make frontend           # Frontend auf http://localhost:4200 (FRONTEND_PORT)
```

`make backend` und `make frontend` lesen `.env` je in ihrer eigenen Shell und geben keine Werte
daraus aus; kein anderes Make-Ziel lädt `.env`. Nur das Backend bekommt alle Werte, das Frontend
nur `BACKEND_PORT` und `FRONTEND_PORT`. Die Shell liest `.env` als Skript: Werte mit Leerzeichen,
`$` oder `;` stehen in einfachen Anführungszeichen.

Danach `http://localhost:4200` öffnen; die Startseite zeigt, ob das Backend erreichbar ist
(`GET /api/health`). Mit leerem `GITLAB_TOKEN` startet das Backend im Demo-Modus, und die
Oberfläche zeigt unter der Toolbar einen Hinweis darauf. `.env.example` nennt jeden Schalter des
Backends als Umgebungsvariable (Abschnitt GitLab); eine andere GitLab-Instanz setzt zum Beispiel
`PLANNINGPOKER_GITLAB_BASE_URL=https://gitlab.example.com` in `.env`.

Das Frontend erreicht das Backend über den Dev-Proxy (`frontend/proxy.conf.mjs`, Pfade `/api`
und `/ws`); es gibt kein CORS.

Ist Port 8080 oder 4200 belegt: in `.env` zum Beispiel `BACKEND_PORT=18080` und
`FRONTEND_PORT=14200` setzen. `make backend` startet das Backend auf `BACKEND_PORT`,
`make frontend` das Frontend auf `FRONTEND_PORT` und richtet den Dev-Proxy auf `BACKEND_PORT`.
`make e2e` liest `.env` nicht; es nimmt dieselben Variablen `BACKEND_PORT` und `FRONTEND_PORT`,
dazu `GITLAB_DOUBLE_PORT` für das GitLab-Double, aus der Umgebung des Aufrufs.

### Zweites Frontend mit React

Neben dem Angular-Frontend gibt es in `frontend-react/` dieselbe Oberfläche mit React 19 und den
Komponenten des UI SDK (ADR 0016, Roadmap Teil 2 in `docs/roadmap.md`). Es nutzt dasselbe Backend
und denselben Vertrag und hat alle Seiten, Rollen und Zustände des Angular-Frontends.
`make frontend-react` startet es auf `http://localhost:4300` (`FRONTEND_REACT_PORT`) mit einem
Proxy auf `BACKEND_PORT`. Dieselbe Playwright-Suite läuft gegen beide Frontends (`make e2e`). Das
Angular-Frontend bleibt das Frontend der Abgabe.

### Demo-Modus

Ist `GITLAB_TOKEN` nicht gesetzt, leer oder besteht er nur aus Leerzeichen, läuft das Backend im
Demo-Modus (ADR 0018). Es gibt dafür keinen eigenen Schalter.

- Projekte und Issues kommen aus festen Beispieldaten im Arbeitsspeicher
  (`backend/src/main/resources/demo-gitlab.json`): die Projekte „Webshop“ und „Mobile App“ mit
  zusammen 28 offenen Issues. Kein Aufruf geht an GitLab; die Basis-URL wird nicht benutzt.
- Suche, Gewichtsfilter, Zeitraum-Filter, Sortierung, Seiten von 20 und die Gesamtzahl arbeiten
  wie mit GitLab.
- „Ergebnis übernehmen“ schreibt den Kommentar und, mit `write-weight`, das Gewicht in die
  Beispieldaten. Ein Neustart des Backends stellt den Ausgangszustand wieder her.
- Die Links der Projekte und Issues zeigen auf `https://gitlab.example.com/demo/…` und führen zu
  keiner Seite.
- Das Backend schreibt beim Start eine Zeile auf `WARN`, `GET /api/config` meldet `demo: true`,
  und beide Frontends zeigen unter der Toolbar: „Demo-Modus: Projekte und Issues sind Beispiele.
  Ergebnisse gehen nicht an GitLab.“
- Die Projekt-Allowlist gilt unverändert. Eine Liste mit IDs, die es in den Beispieldaten nicht
  gibt (dort `101` und `102`), zeigt keine Projekte.

Im Betrieb mit GitLab heißt das: Fehlt der Token, endet der Start nicht mehr mit einem Fehler.
Der fehlende Token fällt an der Zeile im Log und am Hinweis in der Oberfläche auf.

### Mit Docker starten

Mit Docker und Docker Compose startet ein Befehl das Backend und beide Frontends, ohne JDK, Node
und pnpm auf dem Rechner (ADR 0019):

```bash
git clone https://github.com/Morten-Moeller/planning-poker.git && cd planning-poker
docker compose up --build --wait
```

Danach zeigt `http://localhost:4200` das Angular-Frontend und `http://localhost:4300` das
React-Frontend. Je Frontend liefert ein nginx-Container die gebauten Dateien aus und reicht `/api`
und `/ws` an den Backend-Container weiter. Das Backend ist nicht auf dem Host veröffentlicht.
`docker compose down` stoppt alles; Sitzungen und Änderungen an den Beispieldaten gehen dabei
verloren.

- Ohne `.env` oder mit leerem `GITLAB_TOKEN` läuft das Backend im Demo-Modus (Abschnitt
  Demo-Modus).
- Mit `GITLAB_TOKEN=<token>` in `.env` arbeitet das Backend mit GitLab. Compose gibt alle Werte
  aus `.env` an das Backend weiter, also auch die übrigen Schalter aus `.env.example`. Nach einer
  Änderung an `.env` übernimmt `docker compose up --wait` die Werte.
- Die Host-Ports kommen aus `FRONTEND_PORT` (Standard 4200) und `FRONTEND_REACT_PORT`
  (Standard 4300) in `.env` oder der Umgebung, zum Beispiel
  `FRONTEND_PORT=14200 docker compose up --build --wait`.

Die Container sind zum Ausprobieren und für den Betrieb im internen Netz gedacht; TLS gibt es
nicht. Der CI-Workflow `compose` baut die Images und prüft den Start.

## Variante

Gebaut ist Variante A: ein Angular-Frontend und ein Quarkus-Backend. Der Server erzwingt verdeckte
Karten und Rollen, wie es die Aufgabenstellung verlangt. Der GitLab-Token bleibt im Backend, und die
Echtzeit-Synchronisation braucht keinen Drittdienst. In Variante B bräuchte jeder Browser einen
Token mit Schreibrecht, und die Synchronisation liefe über einen externen Dienst oder über
Abfragen der GitLab-API. Entscheidung: `docs/adr/0001-angular-und-quarkus-variante-a.md`.

## GitLab

Das Backend spricht die GitLab-REST-API v4 mit dem Header `PRIVATE-TOKEN`. Basis-URL und Token
gelten je Backend-Instanz, nicht je Sitzung.

Jeder Schlüssel lässt sich als Umgebungsvariable setzen, zum Beispiel in `.env`. Quarkus bildet
den Schlüssel so ab: Großbuchstaben, `.` und `-` werden zu `_`. Ausnahme ist der Token, der aus
`GITLAB_TOKEN` kommt.

| Schlüssel | Umgebungsvariable | Standard | Bedeutung |
|---|---|---|---|
| `planningpoker.gitlab.base-url` | `PLANNINGPOKER_GITLAB_BASE_URL` | `https://gitlab.com` | Basis-URL der GitLab-Instanz |
| `planningpoker.gitlab.token` | `GITLAB_TOKEN` | keiner; ohne Wert Demo-Modus | GitLab-Token mit Scope `api` (Absatz Token). Nicht gesetzt oder leer: Demo-Modus mit Beispieldaten, kein Aufruf an GitLab (Abschnitt Demo-Modus) |
| `planningpoker.gitlab.write-weight` | `PLANNINGPOKER_GITLAB_WRITE_WEIGHT` | `false` | Zahlenwerte zusätzlich als `weight` setzen (Premium/Ultimate) |
| `planningpoker.gitlab.timeout` | `PLANNINGPOKER_GITLAB_TIMEOUT` | `10s` | Verbindungs- und Lesezeit je GitLab-Aufruf |
| `planningpoker.session.ttl` | `PLANNINGPOKER_SESSION_TTL` | `12h` | Verfall inaktiver Sitzungen |
| `planningpoker.session.max-sessions` | `PLANNINGPOKER_SESSION_MAX_SESSIONS` | `1000` | Obergrenze lebender Sitzungen der Instanz; abgelaufene Sitzungen zählen nicht |
| `planningpoker.session.max-participants` | `PLANNINGPOKER_SESSION_MAX_PARTICIPANTS` | `50` | Obergrenze der Teilnehmer je Sitzung, der Scrum Master zählt mit |
| `planningpoker.session.allowed-projects` | `PLANNINGPOKER_SESSION_ALLOWED_PROJECTS` | keiner, alle Projekte erlaubt | Projekt-Allowlist: kommagetrennte Projekt-IDs oder -Pfade, für die Sitzungen angelegt werden dürfen; ein leerer Wert gilt als nicht gesetzt. Die Projektauswahl der Startseite zeigt dann genau diese Projekte; für die Auswahl braucht die Liste numerische IDs, weil die Auswahl die ID setzt und ein reiner Pfad-Eintrag sie mit `PROJECT_NOT_ALLOWED` ablehnt |
| `planningpoker.session.remember` | `PLANNINGPOKER_SESSION_REMEMBER` | `true` | Letzte Sitzungen: Der Browser merkt sich die letzten fünf eigenen Sitzungen samt Token im `localStorage`, die Startseite führt mit derselben Rolle zurück (ADR 0013). In offenem Umfeld auf `false` setzen |
| `planningpoker.realtime.auth-timeout` | `PLANNINGPOKER_REALTIME_AUTH_TIMEOUT` | `5s` | Zeit bis zur ersten Nachricht `auth` einer WebSocket-Verbindung |

`.env.example` enthält jede Zeile der Tabelle: `GITLAB_TOKEN` leer (Demo-Modus),
`PLANNINGPOKER_GITLAB_WRITE_WEIGHT=true` aktiv, alle übrigen auskommentiert mit dem Standardwert,
dazu `BACKEND_PORT` und `FRONTEND_PORT` für die Ports von `make backend` und `make frontend`.

Token: Ein klassischer Personal Access Token oder ein Project Access Token mit Scope `api` und
mindestens der Rolle Developer im Projekt funktioniert. Das Backend liest damit Issues und schreibt
Kommentar und Gewicht. Ein fine-grained Token ohne Rechte am Projekt bekommt von GitLab 403. Ein
Project Access Token gilt nur für sein Projekt und ist deshalb die engere Wahl; ein Personal
Access Token gilt für jedes Projekt seines Besitzers.

Das bestätigte Ergebnis wird als Kommentar (Note) am Issue hinterlegt: Endwert, Rundenzahl,
Verteilung der letzten Runde und Durchschnitt. Das funktioniert in jedem GitLab-Tarif. Mit
`write-weight` setzt das Backend Zahlenwerte vorher zusätzlich als `weight`; bei `?` und ☕ wird
nur kommentiert. Der Standard in `application.properties` ist `false`, `.env.example` schlägt
`PLANNINGPOKER_GITLAB_WRITE_WEIGHT=true` vor. Ohne GitLab Premium oder Ultimate den Wert in `.env`
auf `false` setzen.

Die Issue-Liste im Sitzungsraum zeigt das Gewicht je Issue und filtert über GitLab (ADR 0009):
`weight` (`NONE` ohne Gewicht, `ANY` mit Gewicht, `ALL`) wird zu `weight=None` oder `weight=Any`,
`period` (`WEEK` 7 Tage, `MONTH` 30 Tage, `YEAR` 365 Tage, `ALL`) zu `updated_after`. Beide
Parameter haben in der API den Standard `ALL`; das Bedienfeld startet mit „Ohne Gewicht“ und
„Alle“. Die Liste ist nach der letzten Änderung absteigend sortiert. GitLab Free kennt kein
Gewicht: Der Gewichtsfilter wirkt dort nicht, und `weight` ist `null`.

Vorlage des Kommentars (Karten in Kartenreihenfolge, Durchschnitt über die Zahlenkarten mit einer
Nachkommastelle; ohne Zahlenkarte endet der Text mit `Kein Durchschnitt.`):

```markdown
**Planning Poker: Ergebnis 5**

Runden: 2. Letzte Runde: 3 (1 Stimme), 5 (3 Stimmen), 8 (1 Stimme). Durchschnitt 5,2.
```

Ablauf von `POST /api/sessions/{id}/round/confirm`:

1. Unter der Sperre der Sitzung: Prüfung von Rolle und Phase `REVEALED`, `round.confirming` wird
   `true`. Ab hier lehnt die Sitzung jede Steuerungsaktion mit 409 `INVALID_STATE` ab; Beitreten
   und Lesen bleiben möglich.
2. Außerhalb der Sperre: mit `write-weight` und Zahlenkarte `PUT …/issues/{iid}` mit `weight`,
   danach `POST …/issues/{iid}/notes` mit dem Kommentar.
3. Erfolg: Endwert im jüngsten Protokolleintrag, Phase `LOBBY` ohne aktives Issue, Antwort 204.
   Fehler oder keine Antwort von GitLab: `confirming` wieder `false`, Phase bleibt `REVEALED`,
   Antwort 502 `GITLAB_ACCESS_DENIED` bei 401 oder 403 von GitLab, sonst 502 `GITLAB_ERROR`; ein
   erneuter Versuch ist möglich. Schlägt das Gewicht fehl, wird
   kein Kommentar geschrieben.

## Schnittstellen

Der Server ist die einzige Quelle der Wahrheit. Der Vertrag liegt generiert in
`contracts/api/openapi.yaml` (Quelle: die Java-DTOs unter `backend/src/main/java/planningpoker/`
und `backend/src/main/resources/META-INF/openapi.yaml`); `make contracts` schreibt ihn und die
TypeScript-Typen `frontend/src/app/api/schema.d.ts` und `frontend-react/src/api/schema.d.ts`,
`make drift` meldet einen veralteten Stand.
Im Dev-Modus zeigt `http://localhost:8080/q/swagger-ui` den Vertrag. Acht Beispiel-Snapshots je
Phase und Rolle liegen unter `contracts/api/examples/`; Backend-Test und Frontend-Typen prüfen sie.
Version des Vertrags: `4.1.0` (ADR 0014: Beitreten nur mit Einladungscode; ADR 0018: Feld `demo`
in `GET /api/config`).

### Ablauf

Auf der Startseite wählt der Scrum Master das GitLab-Projekt per Name (`GET /api/projects`) und
danach das Issue per Titel aus den offenen Issues des Projekts (`GET /api/projects/{id}/issues`).
Beide Felder suchen 300 ms nach der letzten Eingabe und nehmen weiter eine getippte ID oder iid
an. Ist die Projekt-Allowlist gesetzt, zeigt die Liste genau deren Projekte; sonst die Projekte,
in denen der GitLab-Token Mitglied ist (ADR 0008).

Rollen (ADR 0003, ADR 0014): Der Ersteller ist Scrum Master. Im Bereich „Teilen“ sieht nur er zwei
Einladungslinks `…/session/<id>/join?invite=<code>`, einen für Entwickler und einen für
Zuschauer (dieser mit `&as=viewer` nur für den Hinweistext). Der Server erzeugt je Sitzung zwei
Codes mit 192 Bit aus `SecureRandom` und leitet die Rolle beim Beitreten nur aus dem Code ab;
Beitreten nur mit der Session-ID geht nicht. Entwickler schätzen. Zuschauer sehen die Runde,
haben keine Karten, steuern nicht und zählen nicht bei „Alle haben geschätzt“ und „Nicht
geschätzt“, wohl aber zur Obergrenze der Teilnehmer.

Befehle gehen per REST an `/api` und antworten ohne Zustand (204 oder 201 mit den neuen IDs).
Nach jeder Änderung sendet der Server jedem verbundenen Teilnehmer per WebSocket den
vollständigen, je Empfänger gefilterten Snapshot `session.state` (`SessionView`): verdeckte
Karten anderer fehlen bis zur Auflösung, `preselectedIssueIid` und `invites` sieht nur der Scrum Master, in
`LOBBY` sind `activeIssue` und `round` `null`, in `DISCUSSION` hat `round` weder Stimmen noch
Frist. Das Frontend ersetzt seinen Zustand mit jedem
Snapshot vollständig (ADR 0004). Jeder Snapshot trägt `timerSeconds` (Timer der Sitzung oder
`null`), `serverTime` (Serverzeit beim Erzeugen) und in `round` die Frist `deadline` (oder
`null`); alle Zeiten in RFC 3339 mit Offset. Dazu kommen `project` (`id`, `name`,
`pathWithNamespace`, `webUrl`; beim Anlegen einmal aus GitLab geladen, `null`, wenn GitLab das
Projekt nicht liefert) und `writeWeight` (die Einstellung `planningpoker.gitlab.write-weight`).
Beide Issue-Listen tragen `total`, die Gesamtzahl aus dem GitLab-Header `X-Total`, oder `null`,
wenn GitLab den Header weglässt.

### Zustandsautomat

| Phase | Ereignis | Auslöser | Neue Phase |
|---|---|---|---|
| `LOBBY` | Freigabe | Scrum Master | `DISCUSSION`, Runde 1 |
| `DISCUSSION`, `VOTING`, `REVEALED` | Issue-Wechsel | Scrum Master | `DISCUSSION`, Runde 1 |
| `DISCUSSION` | Schätzung starten | Scrum Master | `VOTING`, Frist aus dem Timer |
| `VOTING` | Auflösung | Scrum Master | `REVEALED` |
| `VOTING` | Frist erreicht | Server | `REVEALED` |
| `REVEALED` | Erneut schätzen | Scrum Master | `VOTING`, Rundennummer plus 1, Frist aus dem Timer (ADR 0012) |
| `REVEALED` | Bestätigung | Scrum Master | `LOBBY` |

In `DISCUSSION` sehen alle das aktive Issue, die Karten sind gesperrt: Stimme, Auflösung und
Bestätigung antworten 409 `INVALID_STATE` (ADR 0010).

Timer (ADR 0010, löst ADR 0006 ab): Der Scrum Master setzt mit `PUT …/timer` eine Dauer von 5 bis
3600 Sekunden oder schaltet ihn mit `null` ab. Die Frist entsteht erst mit „Schätzung starten“:
Start plus Dauer. Eine Änderung in `DISCUSSION` wirkt auf diesen Start, eine laufende Schätzung
behält ihre Frist. Eine Prüfung alle 250 ms löst jede Runde in `VOTING` mit erreichter Frist auf,
auch ohne Stimmen und ohne verbundenen Scrum Master. Das Frontend zeigt die Restzeit aus `deadline` und der Abweichung der eigenen Uhr
zu `serverTime`.

### REST-Endpunkte

Außer beim Erstellen, beim Beitreten und bei der Projekt- und Issue-Auswahl vor dem Erstellen
trägt jeder Aufruf `Authorization: Bearer <token>`.

| Methode und Pfad | Rolle | Request | Erfolg | Fehler |
|---|---|---|---|---|
| `GET /api/health` | offen | – | 200 `{ status }` | – |
| `GET /api/config` | offen | – | 200 `{ rememberSessions, demo }` | – |
| `GET /api/projects?search=&page=` | offen | – | 200 `{ items: [{ id, name, pathWithNamespace, webUrl }], nextPage }` | 400, 502 |
| `GET /api/projects/{projectId}/issues?search=&page=` | offen | – | 200 `{ items, nextPage, total }` (offene Issues mit `weight`) | 400, 403 `PROJECT_NOT_ALLOWED`, 502 |
| `POST /api/sessions` | offen | `{ name, gitlabProjectId, issueIid? }`; ohne `issueIid` startet die Sitzung ohne Vorauswahl | 201 `{ sessionId, participantId, token }` | 400, 403 `PROJECT_NOT_ALLOWED`, 404 `ISSUE_NOT_FOUND` oder `PROJECT_NOT_FOUND`, 409 `LIMIT_REACHED`, 502 |
| `POST /api/sessions/{id}/participants` | offen | `{ name, invite }`; der Code setzt die Rolle Entwickler oder Zuschauer | 201 `{ participantId, token }` | 400, 403 `INVITE_INVALID`, 404, 409 `NAME_TAKEN`, `LIMIT_REACHED` |
| `GET /api/sessions/{id}` | alle | – | 200 `SessionView` | 401, 404 |
| `GET /api/sessions/{id}/issues?search=&page=&weight=&period=` | Scrum Master | – | 200 `{ items, nextPage, total }` mit `weight` je Eintrag | 400 `VALIDATION_ERROR`, 403, 502 |
| `POST /api/sessions/{id}/active-issue` | Scrum Master | `{ issueIid }` | 204 | 400, 403, 404, 409, 502 |
| `PUT /api/sessions/{id}/timer` | Scrum Master | `{ seconds }` (5 bis 3600 oder `null`) | 204 | 400, 403 |
| `PUT /api/sessions/{id}/vote` | Entwickler | `{ card }` | 204 | 400 `INVALID_CARD`, 403, 409 |
| `POST /api/sessions/{id}/round/start` | Scrum Master | – | 204 | 403, 409 |
| `POST /api/sessions/{id}/round/reveal` | Scrum Master | – | 204 | 403, 409 |
| `POST /api/sessions/{id}/round/restart` | Scrum Master | – | 204 | 403, 409 |
| `POST /api/sessions/{id}/round/confirm` | Scrum Master | `{ card }` | 204 | 400 `INVALID_CARD`, 403, 409, 502 |

Karten im Wire-Format: `"0"`, `"1"`, `"2"`, `"3"`, `"5"`, `"8"`, `"13"`, `"21"`, `"34"`, `"?"`,
`"COFFEE"`. Namen haben 1 bis 30 Zeichen (getrimmt).

### WebSocket-Nachrichten

Endpunkt `/ws/sessions/{sessionId}`. Jede Nachricht hat die Hülle
`{ "type": "…", "payload": { … } }`; das Token steht nie in der URL.

| Richtung | `type` | Payload | Wann |
|---|---|---|---|
| Client an Server | `auth` | `{ token }` | erste Nachricht, innerhalb von 5 Sekunden |
| Server an Client | `session.state` | `SessionView` | nach erfolgreichem `auth` und nach jeder Zustandsänderung |
| Server an Client | `round.allVoted` | `{ roundNumber }` | nur an den Scrum Master, einmal je Vollständigkeit |
| Server an Client | `error` | `{ errorCode, detail }` | bei fehlgeschlagenem `auth`; danach schließt der Server |
| Client an Server | `ping` | keiner | alle 30 Sekunden; der Server antwortet mit `pong` |

### Fehlerformat

Fehler folgen RFC 9457 als `application/problem+json`; Clients entscheiden nur anhand von
`errorCode`, nie anhand von `detail`:

```json
{ "type": "about:blank", "title": "Conflict", "status": 409, "detail": "The round is already revealed.", "errorCode": "INVALID_STATE" }
```

| `errorCode` | Status | Bedeutung |
|---|---|---|
| `VALIDATION_ERROR` | 400 | Request-Body oder Parameter ungültig (leerer Name, fehlende Projekt-ID) |
| `INVALID_CARD` | 400 | Karte nicht im Kartensatz |
| `UNAUTHORIZED` | 401 | Token fehlt oder ist unbekannt |
| `FORBIDDEN_ROLE` | 403 | Aktion einer anderen Rolle vorbehalten |
| `INVITE_INVALID` | 403 | Einladungscode beim Beitreten passt zu keinem der zwei Codes der Sitzung |
| `PROJECT_NOT_ALLOWED` | 403 | Projekt nicht in der Projekt-Allowlist; GitLab wird nicht gefragt |
| `SESSION_NOT_FOUND` | 404 | Sitzung unbekannt oder verfallen |
| `ISSUE_NOT_FOUND` | 404 | Issue im GitLab-Projekt nicht gefunden |
| `PROJECT_NOT_FOUND` | 404 | Beim Anlegen ohne Issue: GitLab-Projekt nicht gefunden oder für den Token nicht sichtbar (ADR 0011) |
| `NAME_TAKEN` | 409 | Name in der Sitzung bereits vergeben |
| `INVALID_STATE` | 409 | Aktion in dieser Phase nicht erlaubt oder Bestätigung läuft |
| `LIMIT_REACHED` | 409 | Obergrenze der Sitzungen oder der Teilnehmer der Sitzung erreicht |
| `GITLAB_ACCESS_DENIED` | 502 | GitLab lehnt den Aufruf mit 401 oder 403 ab: der GitLab-Token des Backends ist ungültig oder hat keine Rechte im Projekt |
| `GITLAB_ERROR` | 502 | GitLab nicht erreichbar, Zeitüberschreitung oder andere Fehlerantwort (5xx, 429); der GitLab-Text wird nicht weitergegeben |

Eine unbekannte oder verfallene Sitzung antwortet 404 `SESSION_NOT_FOUND`, ein fehlendes oder
fremdes Token für eine bestehende Sitzung 401 `UNAUTHORIZED`. Die Antworten bleiben getrennt,
weil der offene Beitritt die Existenz einer Sitzung ohnehin mit 404 meldet (ADR 0005).

Ein privates Projekt, das der GitLab-Token nicht sieht, beantwortet GitLab mit 404; das Backend
meldet dann `ISSUE_NOT_FOUND`, beim Anlegen ohne Issue `PROJECT_NOT_FOUND`, und nicht
`GITLAB_ACCESS_DENIED` (ADR 0007, ADR 0011). Jede Fehlerantwort und
jede fehlende Antwort von GitLab schreibt das Backend als eine Zeile auf `WARN` ins Log, mit
Operation, Projekt-ID, Status und Grund, ohne Token und ohne Antworttext von GitLab.

### Verbleibendes Risiko

Erstellen und Beitreten brauchen kein Login (ADR 0003). Das Backend liest jedes Projekt, das der
GitLab-Token der Instanz sieht; ohne Projekt-Allowlist kann jeder, der das Backend erreicht,
Titel, Beschreibung und Link der Issues dieser Projekte lesen. Die Projektauswahl
(`GET /api/projects`, ADR 0008) zeigt ohne Allowlist zusätzlich Namen und Pfade aller Projekte,
in denen der Token Mitglied ist, und jede Suche ruft GitLab auf. Für eine Instanz, die mehr als
ein vertrauter Kreis erreicht, deshalb die Projekt-Allowlist setzen. Die Obergrenzen begrenzen den
Speicherbedarf, nicht die Zahl der Aufrufe: es gibt kein Rate-Limit je Client-IP, und
WebSocket-Verbindungen vor `auth` sind nur durch `planningpoker.realtime.auth-timeout` begrenzt,
nicht in ihrer Zahl. Ein Aufrufer kann die Obergrenze der Sitzungen ausschöpfen und so bis zum
Verfall weitere Erstellungen verhindern. Die Anwendung ist deshalb für den Betrieb in einem
internen Netz gedacht (ADR 0005).

Issue-Beschreibungen kommen als Markdown aus GitLab und gehen über die eingebaute Bereinigung
von Angular in die Seite. Zusätzlich setzt `frontend/src/index.html` die Content-Security-Policy
`img-src 'self' data:`: Bilder von fremden Hosts in einer Beschreibung lädt der Browser nicht, so
erfährt kein fremder Server, wer eine Sitzung geöffnet hat.

Mit `planningpoker.session.remember=true` (Standard, ADR 0013) liegt das Teilnehmer-Token der
letzten fünf Sitzungen dauerhaft im `localStorage` des Browsers. Ein Skript, das durch eine Lücke
in der Seite läuft, kann es lesen, und wer am selben Rechner im selben Browserprofil sitzt, öffnet
die Sitzung in dieser Rolle. Ein SSO-Proxy vor der Anwendung schützt davor nicht. Ein Token gilt
nur für seine Sitzung und verfällt mit ihr (`planningpoker.session.ttl`). Für den Betrieb in einem
offenen Umfeld `PLANNINGPOKER_SESSION_REMEMBER=false` setzen: Das Frontend speichert dann nichts
und löscht beim Laden der Startseite eine vorhandene Liste.

## Optionale Features

| ID | Feature | Verhalten |
|---|---|---|
| O-01 | Timer | Der Scrum Master stellt in der Sitzung eine Dauer von 5 bis 3600 Sekunden ein. Die Frist beginnt mit „Schätzung starten“ und zeigt allen die Restzeit; bei Ablauf löst der Server die Runde auf, auch ohne verbundenen Scrum Master (ADR 0010). |
| O-02 | Ausreißer | Liegen niedrigste und höchste Zahlenkarte einer aufgelösten Runde mehr als zwei Positionen im Kartensatz auseinander, tragen die Stimmen mit diesen Karten den Text „Ausreißer“. Das Frontend berechnet die Markierung aus dem Snapshot. |
| O-03 | Konsens | Zeigen mindestens zwei Stimmen dieselbe Zahlenkarte und keine andere, sehen alle einen Hinweis mit Konfetti; im Dialog „Ergebnis übernehmen“ ist der Wert vorausgewählt. Unter reduzierter Bewegung entfällt das Konfetti. |

## Abgabe

- `docs/abgabe/anforderungen.md`: jede Anforderung R-01 bis R-26 mit den Tests, die sie belegen.
- `docs/abgabe/checkliste.md`: manuelle Prüfung gegen ein echtes GitLab-Projekt und der
  Barrierefreiheit.
- `make e2e` spielt den Gesamtablauf mit drei Browsern gegen das GitLab-Double durch
  (`frontend/e2e/full-flow.spec.ts`).

## Entwicklung

Dieses Repository verwendet den AI Development Harness. Einstieg: `AGENTS.md` und
`harness/README.md`. Plan und Specs: `docs/umsetzungsplan.md`, `docs/roadmap.md`,
`docs/specs/`. Stack-Regeln: `project-rules/`.

| Ich will | Befehl |
|---|---|
| Git-Hooks einrichten (einmal je Klon) | `make setup` |
| Anwendung lokal starten | `make backend`, `make frontend` (je ein Terminal; Ports aus `.env`) |
| React-Frontend starten | `make frontend-react` (Port `FRONTEND_REACT_PORT`, Standard 4300) |
| alle Gates laufen lassen | `make check` (test, typecheck, lint, sast, deps, drift) |
| End-to-End-Tests | `make e2e` (startet Backend und Frontend selbst; Ports über `BACKEND_PORT`, `FRONTEND_PORT`); erst die ganze Suite gegen Angular, dann dieselbe Suite gegen den Build des React-Frontends |
| End-to-End-Tests nur gegen React | `E2E_FRONTEND=react pnpm -C frontend exec playwright test` |
| Formatierer anwenden | `make format` |
| nur ein Projekt testen | `make test-backend`, `make test-frontend`, `make test-frontend-react` |
| eine Änderung vorschlagen | `/spec <Thema>` in Claude Code, dann Freigabe durch eine Person |
| eine freigegebene Spec umsetzen | `/implement <Nummer>` |
| alle Ziele sehen | `make help` |

### Risikostufen und Freigaben

Jede Änderung am Verhalten beginnt mit einer Spec in `docs/specs/`. Eine Person gibt sie mit ihrem
Umsetzungsplan frei (G0, G1). Für jeden Pull Request bestimmt `harness/scripts/risk-level.sh`
aus den geänderten Dateien eine Risikostufe: `low`, `medium` oder `high`. CI rechnet sie nach und
setzt das Label `risk:<stufe>`. Mehr als 200 geänderte Zeilen, Abhängigkeiten oder bestimmte
Schlüsselwörter heben die Stufe an (`harness/policies/risk.md`, `harness/risk-matrix.yml`).

| Stufe | Beispiele | Reviews | Merge |
|---|---|---|---|
| low | Doku, reine Testdateien | KI-Review Code | automatisch, sobald die Pflicht-Checks grün sind |
| medium | Code unter `frontend/src/` oder `backend/src/`, `project-rules/` | KI-Review Code und Sicherheit | eine Person liest den PR und setzt nach dem letzten Push das Label `human-approved` (G2); danach merged GitHub |
| high | `contracts/`, Authentifizierung und Rollen, `.env*`, `.github/workflows/`, `harness/policies/` | KI-Review Code, Sicherheit und Architektur | zusätzlich der Status `verified` auf dem Head (G3), gesetzt von `/verify`; dann das Label `human-approved` |

Der Pflicht-Check `human-gate` bleibt bei `medium` und `high` rot, bis das Label gesetzt ist.
Ein neuer Push macht das Label ungültig: Nach dem Lesen der neuen Commits wird es neu gesetzt.
Eine Änderung, die von einer Grundregel abweicht oder einen Vertrag bricht, braucht zusätzlich
ein ADR in `docs/adr/`. Die Regeln stehen in `harness/policies/human-approval.md`; die Stufe, ab
der `verified` Pflicht ist, steht in `harness/config.yml` (`verify_required_for`).

```text
backend/         Quarkus (Java 25): session, gitlab, realtime, platform
frontend/        Angular (pnpm): src/app je Feature, e2e/ Playwright für beide Frontends
frontend-react/  React 19 mit UI SDK (pnpm, Vite): src je Feature (ADR 0016)
contracts/api/   generierter OpenAPI-Vertrag und Beispiele (ab Spec 0002)
docs/            Umsetzungsplan, Roadmap, Specs, ADRs, Glossar, Architektur
project-rules/   Stack-Regeln für Frontend, Backend, Tests
harness/         Workflow, Policies, Quality Gates (harness-owned)
```

Harness-Version: `HARNESS_VERSION`. Aktualisierung mit `harness/scripts/update.sh`.
