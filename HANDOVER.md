# Übergabe: GL.iNet-IP-Liste für russische Netze

Stand: 17.12.2026. Das Dokument ist für einen KI-Agenten ohne Vorwissen geschrieben. Es beschreibt das Projekt, den aktuellen Zustand, die Entscheidungen und alles, was für Kontrolle, Wartung und Weiterentwicklung nötig ist.

## 1. Kurzfassung

- Der Nutzer hat einen GL.iNet-Router mit VPN. Ziele in Russland sollen am VPN vorbei direkt laufen (Split-Tunneling), alles andere durch den VPN.
- Dafür lädt der Router täglich eine Liste aller russischen IPv4-Netze von dieser URL:
  ```
  https://raw.githubusercontent.com/zz52gw8/amnezia-tunneling-ru33/main/glinet-ip.txt
  ```
- Die Liste pflegt GitHub Actions im Repo [`zz52gw8/amnezia-tunneling-ru33`](https://github.com/zz52gw8/amnezia-tunneling-ru33) vollautomatisch. Die Daten stammen aus `ru.txt` von [v2fly/geoip](https://github.com/v2fly/geoip).
- Am 17.12.2026 läuft alles stabil, und es ist nichts offen. Der Nutzer wird nur aktiv, wenn GitHub einen Fehler meldet. Sein Ziel ist, dass alles ohne sein Zutun läuft.

**Erste Schritte für einen neuen Agenten**
1. Status mit den Befehlen in Abschnitt 11 prüfen: letzte Läufe, Workflow-Status, Erreichbarkeit der URL.
2. Ist alles grün, gibt es nichts zu tun. Dem Nutzer kurz berichten.
3. Bei Fehlern nach Abschnitt 9 vorgehen. Vor jeder Änderung an `main` den Nutzer fragen.

## 2. Zustand am 17.12.2026

| Punkt | Stand |
|---|---|
| Repo | `github.com/zz52gw8/amnezia-tunneling-ru33`, öffentlich, Fork von `lib4u/amnezia-tunneling-ru`, angelegt am 18.10.2026, Standardbranch `main` |
| Liste | `glinet-ip.txt`: 13.129 Zeilen, davon 19 Einzeladressen, zuletzt geändert am 05.12.2026 |
| Workflow „Build GL.iNet IP List“ | `.github/workflows/glinet.yml`, Status `active`. 62 Läufe seit dem 18.10.2026, alle erfolgreich, der letzte am 17.12.2026 |
| Änderungen der Liste | 03.11.2026 (+462/−455 Zeilen) und 05.12.2026 (+488/−261), jeweils nach einer neuen Veröffentlichung von v2fly |
| Workflow „Build Amnezia Domain List“ | `.github/workflows/build.yml`, startet nur noch manuell. Einziger Lauf am 18.10.2026 |
| Amnezia-Dateien im Fork | `amnezia.json`, `amnezia-ip.json`, `amnezia-ip-lite.json`: Stand 18.10.2026, werden nicht mehr aktualisiert |
| Router | Laut Nutzer eingerichtet; er hat die Liste erfolgreich eingelesen. Die genauen Einstellungen am Router hat kein Agent gesehen |

## 3. Datenfluss

```
v2fly/geoip, Branch "release", text/ru.txt
  (erscheint etwa monatlich; Daten von MaxMind GeoLite2 und DB-IP;
   am 17.12.2026: 13.129 IPv4- und 10.232 IPv6-Netze)
        │  täglich per Zeitplan '23 4 * * *' (UTC); GitHub startet oft Stunden später
        ▼
.github/workflows/glinet.yml  →  scripts/extract_glinet.py
        │  nur IPv4, zusammengefasst und sortiert, /32 als reine Adresse,
        │  Abbruch, wenn die Liste um mehr als ein Viertel schrumpft
        ▼
glinet-ip.txt in "main" (Commit von github-actions[bot] nur bei Änderung)
        │  https://raw.githubusercontent.com/.../main/glinet-ip.txt
        ▼
GL.iNet-Router (Subscription URL, lädt die Datei selbst einmal am Tag neu)
```

## 4. Dateien im Repo

| Datei | Rolle |
|---|---|
| `glinet-ip.txt` | Die Liste für den Router. Wird erzeugt, nie von Hand bearbeiten |
| `scripts/extract_glinet.py` | Wandelt `ru.txt` in `glinet-ip.txt` um (Inhalt in Anhang B) |
| `.github/workflows/glinet.yml` | Die Automatik (Inhalt in Anhang A) |
| `.github/workflows/build.yml` | Sammlung der Amnezia-Listen aus dem Original-Repo. In diesem Fork nur noch manuell (`workflow_dispatch`) |
| `scripts/extract_amnezia.py`, `extract_ip.py`, `derive_ip.py`, `fill_ips.py` | Skripte des Original-Repos für die Amnezia-Listen. Für die GL.iNet-Liste nicht nötig |
| `amnezia.json`, `amnezia-ip.json`, `amnezia-ip-lite.json` | Amnezia-Listen, eingefroren auf den 18.10.2026 |
| `README.md` | Russisch (Doku des Original-Repos), ergänzt um den Abschnitt „📡 Как подключить на роутере GL.iNet“ und Schritt 7 im Update-Ablauf. Den Werbeblock am Anfang hat der Nutzer am 19.10.2026 entfernt |
| Release `latest` im Fork | Stammt vom einzigen Lauf der Amnezia-Sammlung (18.10.2026). Veraltet und ungenutzt, die README verlinkt auf die Releases von lib4u |

## 5. Workflow `glinet.yml` im Detail

- **Auslöser:**
  - Zeitplan `23 4 * * *` (UTC);
  - manuell (`workflow_dispatch`);
  - Push auf `main`, wenn sich `glinet.yml` oder `scripts/extract_glinet.py` ändert.
- **Rechte:** `contents: write`. `concurrency` ist auf den Workflow-Namen gesetzt, Läufe werden also nacheinander ausgeführt.
- **Schritte:**
  1. Checkout (`actions/checkout@v4`);
  2. `curl -sSfL https://raw.githubusercontent.com/v2fly/geoip/release/text/ru.txt -o ru.txt`;
  3. `python3 scripts/extract_glinet.py ru.txt glinet-ip.txt`;
  4. `rm ru.txt`;
  5. nur wenn sich `glinet-ip.txt` geändert hat: Commit `chore: update GL.iNet IP list (JJJJ-MM-TT)` und Push.
- **Ohne Änderung entsteht kein Commit.** Das ist fast jeden Tag so.

**Verhalten von `extract_glinet.py`**
- Überspringt Leerzeilen und Kommentarzeilen (`#`).
- Parst streng (`ipaddress.ip_network`). Unbekannte Zeilen, eine HTML-Fehlerseite oder gesetzte Host-Bits brechen den Lauf mit einem Fehler ab.
- Übernimmt nur IPv4, denn GL.iNet dokumentiert nur IPv4. Danach fasst `collapse_addresses` die Netze zusammen und sortiert sie.
- **Schutz gegen Schrumpfen:** Ist die neue Liste leer oder kleiner als 75 % der bestehenden Datei, bricht das Skript ab. Die Meldung beginnt mit `ошибка: … похоже на сбой источника, список публиковать нельзя`. Die bestehende Datei bleibt dann unverändert.
- Schreibt einen Eintrag pro Zeile mit LF-Zeilenenden und gibt `/32` als reine IPv4-Adresse aus.
- Logzeile im Erfolgsfall: `N подсетей -> glinet-ip.txt (было M)`.

## 6. GL.iNet: Format und Router

- **Format** laut [GL.iNet-Doku](https://docs.gl-inet.com/router/en/4/tutorials/how_to_configure_domain_and_ip_filtering_rules_for_glinet_routers_via_an_online_text_file/) (ab Firmware 4.7):
  - eine Regel pro Zeile;
  - erlaubt sind Domain, Subdomain, CIDR-Bereich und einzelne IPv4-Adresse;
  - geladen wird eine Textdatei per HTTP(S) oder GitHub-Raw-URL.
  - Kommentare sind nicht dokumentiert. Darum stehen in der Datei weder Kommentare noch Kopfzeilen noch IPv6.
- **Empfohlene Einrichtung** laut [Doku für Firmware 4.8](https://docs.gl-inet.com/router/en/4/interface_guide/vpn_dashboard_v4.8/):
  - VPN → VPN Dashboard → Policy Mode;
  - in der Tunnel-Regel **To** = „Exclude Specified Domain / IP List“ und **Via** = „Use VPN“;
  - **Input Mode** = „Subscription URL“ mit der URL aus Abschnitt 1.
  - Subscription-URLs aktualisiert der Router laut Doku täglich selbst. Nach Berichten im Forum passiert das gegen 03:00 Ortszeit.
- **Größe:** GL.iNet nennt keine Höchstzahl an Einträgen. Rund 13.100 Zeilen funktionieren beim Nutzer.

## 7. Entscheidungsverlauf

1. **18.10.2026, Auftrag:** Die Liste `amnezia-ip.json` (alle russischen IPv4-Netze) sollte als eigene Datei im GL.iNet-Format entstehen, über eine GitHub-Raw-URL abrufbar und höchstens alle 4 Tage aktualisiert. Umgesetzt in [PR #1](https://github.com/zz52gw8/amnezia-tunneling-ru33/pull/1), gemergt: `glinet-ip.txt`, `extract_glinet.py` und `glinet.yml`. `glinet.yml` lief damals nach dem Tagesbuild und hatte eine 4-Tage-Sperre.
2. **Erkenntnis beim Merge:** Im Fork waren vorher nie eigene Actions gelaufen. Die täglichen Commits in der Historie stammten aus dem Original-Repo `lib4u/amnezia-tunneling-ru`.
3. **Analyse:** `amnezia-ip.json` ist genau der IPv4-Teil von `ru.txt`, alle 12.895 Einträge stimmten am 18.10. überein.
   - Der Weg über die Amnezia-Sammlung brachte nur fremde Fehlerquellen mit. Die Sammlung löst rund 2.300 Domains per DNS auf und bricht ab, wenn weniger als 75 % gelingen. Außerdem lädt sie Daten von iptoasn.com.
   - `ru.txt` ändert sich etwa einmal im Monat. In 74 Aktualisierungen des Original-Repos hat sich `amnezia-ip.json` nur 2-mal geändert.
   - Die täglichen Läufe im Original dienen den Domain-Listen, deren aufgelöste IP-Adressen sich fast täglich ändern.
4. **Entscheidung des Nutzers (18.10.2026):**
   - Die GL.iNet-Liste wird direkt aus `ru.txt` gebaut.
   - Die 4-Tage-Sperre fällt weg. Der Nutzer sagte, alle 30 Tage reiche. Umgesetzt ist das als tägliche Prüfung mit einem Commit nur bei Änderung: Eine feste Sperre würde keine Änderung einsparen, könnte aber Korrekturen von v2fly bis zu 30 Tage zurückhalten.
   - `build.yml` startet nur noch manuell.
   - Umgesetzt in [PR #2](https://github.com/zz52gw8/amnezia-tunneling-ru33/pull/2), gemergt.
5. **19.10.2026:** Erster planmäßiger Lauf erfolgreich, Kontrolle abgeschlossen.
6. **Nebenthema Amnezia-App (iOS):** vom Nutzer für erledigt erklärt, siehe Abschnitt 10.
7. **17.12.2026:** Status geprüft (alle 62 Läufe erfolgreich, Updates am 03.11. und 05.12.) und dieses Übergabedokument erstellt.

## 8. Betrieb

**Läuft automatisch:** die tägliche Prüfung, der Commit bei neuen Daten und der Download durch den Router.

**Eingreifen ist nur in diesen Fällen nötig:**
- **GitHub meldet einen fehlgeschlagenen Lauf.** Die Meldung geht an den Nutzer, der zuletzt die Zeitplan-Zeile geändert hat, also an das Konto `zz52gw8`. Ob sie zugestellt wird, hängt von dessen Einstellungen unter Settings → Notifications → Actions ab. Während des Fehlers bleibt die alte Liste online.
- **GitHub pausiert den Zeitplan.** Das passiert in öffentlichen Repos nach 60 Tagen ohne Aktivität. Die monatlichen Commits der Liste verhindern das normalerweise; der letzte war am 05.12.2026. Zum Reaktivieren siehe Abschnitt 9, Fall D.

**Normal und harmlos:**
- Läufe starten verspätet. Angesetzt ist 04:23 UTC, tatsächlich lag der Start zwischen 00 und 22 Uhr UTC, im Median um 12 Uhr UTC.
- Einzelne Tage fallen aus (am 02.12. und 15.12.2026). Der nächste Lauf holt alles nach.

## 9. Fehlerbehebung

**A. Lauf scheitert beim Download (`curl` meldet HTTP 4xx/5xx)**
- Prüfen mit `curl -sSfIL https://raw.githubusercontent.com/v2fly/geoip/release/text/ru.txt`.
- Ist es nur vorübergehend, nichts tun.
- Hat sich der Pfad bei v2fly geändert, die neue Datei im Branch `release` von v2fly/geoip suchen, die URL in `glinet.yml` anpassen und einen PR anlegen. Vorher den Nutzer fragen.

**B. Lauf scheitert mit `ValueError`** (zum Beispiel „does not appear to be an IPv4 or IPv6 network“ oder „has host bits set“)
- Die Quelle liefert ein unerwartetes Format. Die Datei ansehen und die Ursache klären.
- Den strengen Parser nicht pauschal lockern.

**C. Lauf scheitert mit `ошибка: N подсетей против M …`** (Schutz gegen Schrumpfen)
- Zuerst klären, ob die Quelle kaputt ist: Zeilen zählen und mit dem vorherigen Stand vergleichen.
- Ist sie kaputt, abwarten, bis v2fly korrigiert.
- Ist die Liste zu Recht kleiner, zum Beispiel weil v2fly umsortiert hat, nach Rücksprache mit dem Nutzer einmalig bewusst neu erzeugen. Im Repo-Klon auf einem Arbeitsbranch:
  ```bash
  curl -sSfL https://raw.githubusercontent.com/v2fly/geoip/release/text/ru.txt -o /tmp/ru.txt
  rm glinet-ip.txt && python3 scripts/extract_glinet.py /tmp/ru.txt glinet-ip.txt
  ```
  Das Ergebnis prüfen und per PR übernehmen. Weil die Datei in einem einzigen Commit ersetzt wird, ist sie für den Router nie weg.

**D. Es kommen keine Läufe mit Auslöser `schedule` mehr**
- Den Status prüfen. Steht dort etwa `disabled_inactivity`, den Workflow wieder aktivieren:
  ```bash
  gh api repos/zz52gw8/amnezia-tunneling-ru33/actions/workflows/glinet.yml --jq .state
  gh api -X PUT repos/zz52gw8/amnezia-tunneling-ru33/actions/workflows/glinet.yml/enable
  ```
- Alternativ in der Weboberfläche: Actions → „Build GL.iNet IP List“ → „Enable workflow“.

**E. Läufe scheitern wegen der Node-Version von `actions/checkout@v4`**
- GitHub hat Node.js 20 abgekündigt. Derzeit gibt es nur eine Warnung, die Aktion läuft auf Node.js 24 weiter.
- Scheitern Läufe deswegen, in `glinet.yml` (und `build.yml`) `actions/checkout@v4` durch `@v5` ersetzen.

**F. Der Router übernimmt nichts**
- Die URL muss HTTP 200 liefern, das Repo öffentlich sein, und Dateiname und Branch dürfen sich nicht geändert haben.
- Am Router die eingetragene Subscription-URL kontrollieren.

## 10. Abgeschlossenes Thema: Amnezia-App auf iOS

Nur aufgreifen, wenn der Nutzer danach fragt.

- **Kein Abo:** Die iOS-App von Amnezia kann keine Liste abonnieren. Listen werden von Hand importiert, über ⋮ → Import → „Replace site list“.
- **Welche Liste:** Für iOS taugt nur `amnezia-ip-lite.json` mit rund 1.200 Einträgen. Die volle Liste mit rund 13.000 Routen bringt den Tunnel auf Mobilgeräten nicht zum Laufen.
- **Bezugsquelle:** das Original-Repo, das täglich aktualisiert wird: `https://github.com/lib4u/amnezia-tunneling-ru/releases/download/latest/amnezia-ip-lite.json`. Die Kopie im Fork ist eingefroren.
- **Auswertung** der Historie vom 18.08. bis 18.10.2026: Eine 30 Tage alte Lite-Liste enthält noch rund 99 % der Adressen von Diensten in russischen Netzen. Bei Diensten auf ausländischen CDNs sind es nur rund 76 %; dort fehlen schon nach einem Tag rund 19 %.
- **Empfehlung an den Nutzer:** einmal im Monat neu importieren.

## 11. Nützliche Befehle

Die Befehle nutzen `gh api` (REST). In Claude-Cloud-Sitzungen funktioniert `gh` nur mit REST, GraphQL und damit `gh pr` oder `gh repo view` sind dort gesperrt.

```bash
# Letzte Läufe
gh api "repos/zz52gw8/amnezia-tunneling-ru33/actions/workflows/glinet.yml/runs?per_page=5" \
  --jq '.workflow_runs[] | [.created_at, .event, .conclusion, .html_url] | @tsv'

# Status des Workflows (active, disabled_inactivity, ...)
gh api repos/zz52gw8/amnezia-tunneling-ru33/actions/workflows/glinet.yml --jq .state

# Letzte Änderungen der Liste
gh api "repos/zz52gw8/amnezia-tunneling-ru33/commits?path=glinet-ip.txt&per_page=5" \
  --jq '.[] | [.commit.committer.date, .commit.message] | @tsv'

# Erreichbarkeit der Router-URL (erwartet: 200)
curl -sS -o /dev/null -w '%{http_code} %{size_download}\n' \
  https://raw.githubusercontent.com/zz52gw8/amnezia-tunneling-ru33/main/glinet-ip.txt

# Manuell starten (ändert nur, wenn die Quelle neue Daten hat)
gh api -X POST repos/zz52gw8/amnezia-tunneling-ru33/actions/workflows/glinet.yml/dispatches -f ref=main

# Lokal nachbauen und mit der veröffentlichten Liste vergleichen (im Repo-Klon)
curl -sSfL https://raw.githubusercontent.com/v2fly/geoip/release/text/ru.txt -o /tmp/ru.txt
cp glinet-ip.txt /tmp/glinet-ip.txt
python3 scripts/extract_glinet.py /tmp/ru.txt /tmp/glinet-ip.txt
cmp -s glinet-ip.txt /tmp/glinet-ip.txt && echo "identisch" || echo "Quelle hat neue Daten"
```

## 12. Regeln für Agenten

- **Kommunikation:** auf Deutsch, sachlich, faktenbasiert, knapp.
- **Code-Stil:** Kommentare in Skripten und Workflows auf Russisch, wie im Original-Repo. Commit-Messages auf Englisch im Stil von Conventional Commits (`feat:`, `fix:`, `refactor:`, `chore:`).
- **Änderungen:** immer über Branch und Pull Request. Vor dem Merge nach `main` den Nutzer fragen, denn der Router liest `main` direkt.
- **Nicht tun:**
  - `glinet-ip.txt` umbenennen oder verschieben, `main` umbenennen, das Repo umbenennen oder löschen. Jedes davon macht die URL im Router ungültig.
  - `glinet-ip.txt` von Hand bearbeiten oder Kommentare, Kopfzeilen oder IPv6 hineinschreiben.
  - „Sync fork“ mit `lib4u/amnezia-tunneling-ru`. Der Abgleich ist nicht nötig und erzeugt Konflikte.
  - Das Repo privat stellen. Der Router braucht öffentlichen Zugriff, und GitHub erlaubt das bei Forks öffentlicher Repos ohnehin nicht.
  - Den Schutz gegen Schrumpfen oder den strengen Parser entfernen.
  - Den Zeitplan von `build.yml` ohne Rückfrage wieder einschalten. Der Workflow würde täglich committen und mit `glinet.yml` um Pushes auf `main` konkurrieren.

## 13. Optional, ohne Handlungsbedarf

- Der Branch `claude/elegant-rubin-yb0r53` ist ein Überbleibsel und kann gelöscht werden.
- Das Release `latest` im Fork vom 18.10.2026 ist veraltet und kann gelöscht werden.
- Die README nennt für `amnezia-ip-lite.json` „~650“ Netze, tatsächlich sind es rund 1.200. Der Text stammt aus dem Original-Repo.
- Wenn nötig, `actions/checkout@v4` durch `@v5` ersetzen (siehe Abschnitt 9, Fall E).

## 14. Quellen

- GL.iNet, Regeln aus einer Online-Textdatei: https://docs.gl-inet.com/router/en/4/tutorials/how_to_configure_domain_and_ip_filtering_rules_for_glinet_routers_via_an_online_text_file/
- GL.iNet, VPN Dashboard für Firmware 4.8: https://docs.gl-inet.com/router/en/4/interface_guide/vpn_dashboard_v4.8/
- GitHub Actions, Auslöser `schedule` (Benachrichtigungen, 60-Tage-Regel, Verzögerungen): https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows
- v2fly/geoip: https://github.com/v2fly/geoip
- Amnezia, Split-Tunneling: https://docs.amnezia.org/documentation/instructions/vpn-split-tunneling/

## Anhang A: `.github/workflows/glinet.yml` (Stand 17.12.2026)

Maßgeblich ist immer die Datei im Repo.

```yaml
name: Build GL.iNet IP List

on:
  # ru.txt в v2fly/geoip обновляется примерно раз в месяц. Ежедневная
  # проверка почти всегда ничего не меняет: коммит появляется только
  # вместе с новыми данными источника.
  schedule:
    - cron: '23 4 * * *'
  workflow_dispatch:
  push:
    branches: [main]
    paths:
      - '.github/workflows/glinet.yml'
      - 'scripts/extract_glinet.py'

permissions:
  contents: write

concurrency:
  group: ${{ github.workflow }}

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout root repo
        uses: actions/checkout@v4

      - name: Build glinet-ip.txt
        run: |
          curl -sSfL "https://raw.githubusercontent.com/v2fly/geoip/release/text/ru.txt" -o ru.txt
          python3 scripts/extract_glinet.py ru.txt glinet-ip.txt
          rm ru.txt

      - name: Commit updated list
        run: |
          git config user.name "github-actions[bot]"
          git config user.email "github-actions[bot]@users.noreply.github.com"
          git add glinet-ip.txt
          if ! git diff --cached --quiet; then
            git commit -m "chore: update GL.iNet IP list ($(date -u +%Y-%m-%d))"
            git push
          fi
```

## Anhang B: `scripts/extract_glinet.py` (Stand 17.12.2026)

```python
#!/usr/bin/env python3
"""Собирает текстовый список для роутеров GL.iNet из ru.txt (v2fly/geoip).

Формат — онлайн-файл правил VPN-политики по целевым адресам (прошивка
4.7+): по одной записи на строку, CIDR-подсеть или одиночный IPv4-адрес.
IPv6 и комментарии документацией не предусмотрены, поэтому в файле только
IPv4-записи.
https://docs.gl-inet.com/router/en/4/tutorials/how_to_configure_domain_and_ip_filtering_rules_for_glinet_routers_via_an_online_text_file/

Использование: extract_glinet.py <ru.txt> <out.txt>
"""
import ipaddress, os, sys

SRC, OUT = sys.argv[1], sys.argv[2]

nets = []
for line in open(SRC, encoding='utf-8'):
    line = line.strip()
    if not line or line.startswith('#'):
        continue
    # Строгий разбор: биты хоста или мусор роняют сборку, а не уходят на роутер
    net = ipaddress.ip_network(line)
    if net.version == 4:
        nets.append(net)
nets = list(ipaddress.collapse_addresses(nets))

# Роутер сам перекачивает файл раз в сутки и применяет как есть. Обрезанный
# ru.txt молча снял бы правила с части российских сетей, поэтому резкое
# сокращение считаем ошибкой.
old = 0
if os.path.exists(OUT):
    old = sum(1 for line in open(OUT, encoding='utf-8') if line.strip())
if not nets or len(nets) < old * 0.75:
    sys.exit(f"ошибка: {len(nets)} подсетей против {old} в текущем {OUT} — "
             f"похоже на сбой источника, список публиковать нельзя")

with open(OUT, 'w', encoding='utf-8', newline='\n') as f:
    for n in nets:
        # /32 пишем голым адресом: этот формат в документации указан явно
        f.write(f"{n.network_address if n.prefixlen == 32 else n}\n")
print(f"{len(nets)} подсетей -> {OUT} (было {old})")
```
