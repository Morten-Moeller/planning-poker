---
id: "0069"
title: "Docker Compose: Backend und beide Frontends mit einem Befehl starten"
status: approved
risk: high
adrs: ["0019"]
owner: Morten Möller
created: 2026-11-30
updated: 2026-11-30
pr: ""
note: freigegeben in der Session
---

# Docker Compose: Backend und beide Frontends mit einem Befehl starten

## Ziel

Wer das öffentliche Repository klont und Docker hat, soll die Anwendung ohne JDK, Node und pnpm
ausprobieren können. `docker compose up` baut und startet das Backend und beide Frontends; ohne
`GITLAB_TOKEN` läuft das Backend im Demo-Modus (ADR 0018). Gelöst ist es, wenn ein frischer Klon
ohne `.env` nach `docker compose up --build --wait` unter http://localhost:4200 (Angular) und
http://localhost:4300 (React) den ganzen Ablauf bis „Ergebnis übernehmen“ zeigt.

## Scope

Gilt für beide Frontends (ADR 0016): Jedes bekommt ein eigenes Image mit derselben
nginx-Konfiguration.

### Enthalten

- `docker-compose.yml` im Wurzelordner mit drei Diensten: `backend`, `angular`, `react`.
- Drei Dockerfiles unter `docker/` und eine gemeinsame nginx-Konfiguration.
- `.dockerignore`, damit `node_modules`, `target`, `dist`, `.env` und `.git` nicht in den
  Build-Kontext gehen.
- `.env` optional: Compose reicht die Werte an das Backend durch; ohne Datei oder ohne
  `GITLAB_TOKEN` Demo-Modus.
- Ein CI-Workflow, der die Images baut, startet und `/api/health` und die Startseite über beide
  nginx-Container abfragt.
- Dependabot für die Basis-Images.
- README-Abschnitt „Mit Docker starten“.

### Nicht enthalten

- Veröffentlichte Images in einer Registry.
- TLS, ein öffentlicher Betrieb, Kubernetes.
- Der Eintrag `nginx 1.31` in `harness/config.yml` (Liste `stack`): Die Datei ändert nur die
  Person; sie trägt die Zeile nach dem Merge ein.
- Den CI-Workflow `compose` zur Pflicht im Ruleset zu machen (Sache der Person).
- Änderungen an Backend- oder Frontend-Code.

## Begriffe

| Begriff | Bedeutung hier |
|---|---|
| Demo-Modus | Unverändert (ADR 0018). |

## Akzeptanzkriterien

| Nr | Kriterium | Prüfung |
|---|---|---|
| A1 | In einem Klon ohne `.env` endet `docker compose up --build --wait` mit Exit-Code 0, alle drei Dienste sind `healthy`. | Aufruf |
| A2 | Danach antwortet `GET http://localhost:4200/api/health` und `GET http://localhost:4300/api/health` mit 200, und `GET …/api/config` meldet `demo: true`. | Aufruf (CI-Workflow `compose`) |
| A3 | `http://localhost:4200/` liefert das Angular-Frontend, `http://localhost:4300/` das React-Frontend; ein direkter Aufruf einer Route wie `/session/ABCDEFGH/join` liefert ebenfalls die Seite und nicht 404. | Aufruf (CI-Workflow `compose`), Bildschirm |
| A4 | Im Angular- und im React-Frontend im Container: Sitzung anlegen, über den Einladungslink in einem zweiten Browser beitreten, schätzen, auflösen und „Ergebnis übernehmen“ funktioniert; die Echtzeit-Aktualisierung über `/ws` kommt im zweiten Browser an. | Bildschirm (/verify) |
| A5 | Mit `GITLAB_TOKEN=<wert>` in `.env` meldet `GET /api/config` `demo: false`; ohne Token oder mit leerem Wert `demo: true`. | Aufruf (/verify) |
| A6 | Die Host-Ports kommen aus `FRONTEND_PORT` (Standard 4200) und `FRONTEND_REACT_PORT` (Standard 4300) in `.env` oder der Umgebung; das Backend ist nicht auf dem Host veröffentlicht. | Aufruf (`docker compose config`) |
| A7 | Backend- und nginx-Prozesse laufen nicht als `root` (für nginx: die Worker-Prozesse); `docker compose exec backend id -u` ist nicht 0. | Aufruf (/verify) |
| A8 | Der Workflow `.github/workflows/compose.yml` läuft im PR dieser Spec grün; er baut die Images, startet sie mit `--wait` und prüft A2 und A3 mit `curl`. | CI |
| A9 | `.github/dependabot.yml` hat das Ökosystem `docker` für `docker/backend`, `docker/angular` und `docker/react`. | Aufruf (`grep`) |
| A10 | Das README beschreibt im Abschnitt „Mit Docker starten“ den Befehl, die Ports, den Demo-Modus ohne `.env` und den Token in `.env`. | Aufruf (`grep`) |

## Contracts

keine

## Risiko

Stufe: high
Begründung: `docker-compose.yml`, drei Dockerfiles und `.github/workflows/compose.yml`
(Infrastruktur und Workflows); dazu `.github/dependabot.yml` und `project-rules/testing.md`.
Gates: G2 (Label `human-approved` nach dem letzten Push), G3 (Status `verified`), KI-Review Code,
Sicherheit und Architektur.
ADR nötig: ja, 0019 (hohes Risiko; neues Basis-Image nginx).

## Umsetzung

Entscheidungen:

- Neue Basis-Images: `eclipse-temurin:25-jdk` und `eclipse-temurin:25-jre`, `node:26` (Build der
  Frontends, pnpm über Corepack in der Version aus `packageManager`), `nginx:1.31-alpine`
  (ADR 0019). Versionen je Image mit der Linie gepinnt, nicht `latest`.
- Ein neuer CI-Workflow `compose`, kein Pflicht-Check.
- Compose liest `.env` mit `env_file` und `required: false` für das Backend; die Host-Ports kommen
  aus der Interpolation von Compose.
- Keine Änderung an Backend- oder Frontend-Code; die Builds nutzen die vorhandenen Skripte
  (`./mvnw package`, `pnpm build`).

Dateien:

- `docs/adr/0019-docker-compose-mit-nginx-je-frontend.md`: neu
- `docs/adr/README.md`: ändern, Zeile 0019
- `docker-compose.yml`: neu, Dienste `backend`, `angular`, `react`, Healthchecks, Ports
- `.dockerignore`: neu
- `docker/backend/Dockerfile`: neu, Build mit dem Maven-Wrapper, Start der Quarkus-App als Nutzer ohne Root
- `docker/angular/Dockerfile`: neu, `pnpm install --frozen-lockfile` und `pnpm build` in `frontend/`, Auslieferung mit nginx
- `docker/react/Dockerfile`: neu, dasselbe für `frontend-react/`
- `docker/nginx.conf`: neu, statische Dateien, Rückfall auf `index.html`, `/api` und `/ws` (mit Upgrade) an `backend:8080`
- `.github/workflows/compose.yml`: neu
- `.github/dependabot.yml`: ändern, Ökosystem `docker`
- `project-rules/testing.md`: ändern, Workflow `compose` und welche Pfade ihn betreffen
- `README.md`: ändern, Abschnitt „Mit Docker starten“, Verweis im Schnellstart

Schritte:

1. `.dockerignore` und die drei Dockerfiles; Build-Kontext ist der Wurzelordner.
2. `docker/nginx.conf`: `try_files $uri $uri/ /index.html`, Proxy für `/api` und `/ws` mit
   `Upgrade` und `Connection`, Timeouts für offene WebSocket-Verbindungen über dem Ping von
   30 Sekunden.
3. `docker-compose.yml`: Healthcheck des Backends auf `/api/health`, die Frontends warten mit
   `depends_on: condition: service_healthy`; Healthcheck der Frontends auf `/`.
4. Lokal: `docker compose up --build --wait`, A1 bis A7 prüfen.
5. Workflow `compose`: auf `pull_request` und `push` nach `main`, mit Pfadfilter auf `docker/**`,
   `docker-compose.yml`, `.dockerignore`, `backend/**`, `frontend/**`, `frontend-react/**` und den
   Workflow selbst; Actions mit SHA gepinnt wie in den übrigen Workflows; `permissions:
   contents: read`.
6. Dependabot, README, Regeln.

Tests:

| Kriterium | Test |
|---|---|
| A1 | `/verify`: `docker compose up --build --wait` in einem Klon ohne `.env`; CI-Workflow `compose` |
| A2 | `.github/workflows/compose.yml`: `curl` auf beide `/api/health` und `/api/config` |
| A3 | `.github/workflows/compose.yml`: `curl` auf `/` und `/session/ABCDEFGH/join` je Frontend; Browser: Startseite beider Frontends |
| A4 | Browser (`/verify`): Ablauf in beiden Frontends mit zwei Browser-Kontexten |
| A5 | `/verify`: `docker compose up` mit und ohne Token in `.env`, `curl …/api/config` |
| A6 | `/verify`: `docker compose config` mit und ohne `FRONTEND_PORT` |
| A7 | `/verify`: `docker compose exec backend id -u`, `ps` im nginx-Container |
| A8 | CI-Workflow `compose` im PR |
| A9 | `grep` in `.github/dependabot.yml` |
| A10 | `grep` in `README.md` |

Testdaten: keine; der Demo-Modus bringt seine Beispieldaten mit.

## Offene Fragen

- [x] Wie sind die Container geschnitten? → Backend und ein nginx-Container je Frontend (Morten Möller, 2026-11-30)
- [x] Welche Frontends starten? → Beide (Morten Möller, 2026-11-30)
- [x] Was passiert mit einem Token in `.env`? → Ohne Token Demo-Modus, mit Token echter Zugriff (Morten Möller, 2026-11-30)
- [x] Prüft CI den Build? → Ja, eigener Workflow (Morten Möller, 2026-11-30)

## Verifikationsplan

- make check
- `docker compose up --build --wait` in einem frischen Klon ohne `.env`, danach A2 bis A7
- CI-Workflow `compose`
- Browser: Startseite und Raum im Angular- und im React-Frontend aus den Containern, ein Ablauf
  bis „Ergebnis übernehmen“ mit zwei Browser-Kontexten
