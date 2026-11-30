# 0019: Docker Compose mit einem Backend-Container und einem nginx-Container je Frontend

Status: accepted
Datum: 2026-11-30
Spec: docs/specs/0069-docker-compose.md
Ersetzt Grundregeln: keine

## Kontext

Das Repository ist öffentlich, und der Demo-Modus (ADR 0018) läuft ohne GitLab-Token. Zum
Ausprobieren braucht ein Besucher bisher JDK 25, Node 26, pnpm 12 und zwei oder drei Terminals.
Die Person möchte, dass ein Befehl die Anwendung mit beiden Frontends startet.

Im Betrieb ohne Dev-Server fehlt der Proxy, der `/api` und `/ws` an das Backend reicht
(`frontend/proxy.conf.mjs`, `frontend-react/vite.config.ts`). Die Frontends rufen das Backend
über relative Pfade auf; es gibt kein CORS (README, Schnellstart).

## Optionen

### Option A: Backend-Container und je Frontend ein nginx-Container

Ein Image baut das Backend mit dem Maven-Wrapper und startet es auf Eclipse Temurin 25. Je
Frontend baut ein Image den Build mit Node 26 und pnpm und liefert ihn mit nginx aus; nginx reicht
`/api` und `/ws` an den Backend-Container weiter und beantwortet jede andere unbekannte Route mit
`index.html`.

- Vorteile:
  - Kein Eingriff in den Code von Backend und Frontends; dieselbe Aufteilung wie im Dev-Modus.
  - Beide Frontends laufen nebeneinander am selben Backend.
- Nachteile:
  - nginx ist ein neues Basis-Image und eine neue Konfiguration.
  - Drei Images zu bauen.

### Option B: Ein Container, Quarkus liefert die gebauten Frontends aus

- Vorteile:
  - Ein Image, kein nginx.
- Nachteile:
  - Neuer Backend-Code für statische Dateien und die Routen der Single-Page-Anwendungen.
  - Zwei Frontends brauchen zwei Pfade oder zwei Ports im selben Prozess.

## Entscheidung

Option A, von der Person in der Session gewählt (2026-11-30). Compose reicht `.env` an das
Backend durch: ohne `GITLAB_TOKEN` Demo-Modus, mit Token der echte GitLab-Zugriff. Ein eigener
CI-Workflow baut die Images und prüft den Start.

## Folgen

- Neue Basis-Images: `eclipse-temurin` 25 (JDK zum Bauen, JRE zum Starten), `node` 26 zum Bauen
  der Frontends, `nginx` 1.31 zum Ausliefern. nginx hat keine LTS-Linien; 1.31 ist die neueste
  Linie (`harness/scripts/stack-check.sh --latest nginx`, 2026-11-30). Die Person trägt
  `nginx 1.31` in die Liste `stack` von `harness/config.yml` ein.
- Dependabot bekommt das Ökosystem `docker` für die drei Dockerfiles.
- Die Container sind für das Ausprobieren und für einen Betrieb im internen Netz gedacht, wie
  ADR 0005 es beschreibt; TLS und ein öffentlicher Betrieb sind nicht Teil davon.
- Eine Änderung an Build oder Proxy eines Frontends muss in `docker/` nachgezogen werden; der
  CI-Workflow `compose` zeigt einen Bruch.
