# Pașii 5 — CI, stiva în compose, trusa ca plugin

După `PASI-4.md`. Până aici trusa a mers doar pe calculatorul tău, pornită din `C:\mycode\projects`. Aici ajunge și în CI.

Ce NU e în fișă: serverul (EC2), domeniul, certificatul și livrarea din F5 al planului tău. Cer infrastructură pe care o stabilești cu profesorul.

---

## H — în afara calculatorului tău

### H1 — CI în `booking`

**Nou aici:** GitHub Actions (testele rulează singure, la fiecare PR).

**Înțelege întâi:** „Arată-mi `.github/workflows/ci.yaml` din `agentic-online-shop`. Explică-mi pe scurt: când pornește, pe ce mașină rulează, de unde are Docker pentru Testcontainers, ce înseamnă un job roșu pe un PR. Nu scrie nimic.”

**Prompt:** „Dă-i lui `builder` un workflow GitHub Actions pentru `booking`: la fiecare PR și la push pe ramura principală rulează `mvn -B verify` în `booking-api`, cu JDK-ul din `pom.xml`, și `npm ci`, lint și build în `booking-client`. Fără deploy, fără imagini, fără secrete.”

**Gata când:**

1. `gh pr checks <ramura> --watch` → verde;
2. în logul jobului găsești `DoubleBookingIT`, rulat de 20 de ori;
3. pe `probe/h1` strici un `assert`, deschizi PR → jobul e roșu; închizi PR-ul și ștergi ramura;
4. `git grep -n "secrets\." -- .github` → nimic (jobul nu are nevoie de niciun secret).

**Dovada că ai înțeles:** în PR, două fraze: de ce CI-ul rulează `verify` și nu `test`; ce s-a întâmplat la tine când PR-urile se îmbinau în câteva minute, fără el.

**Folosit în:** „La fel, în `agentic-online-school`.” și în `agentic-online-library`: `gh pr checks` verde, cu testele `*IT` (MySQL și Keycloak pornite de test) în log.

### H2 — `school` O: toată stiva în compose, nginx ca intrare unică

**Nou aici:** nginx în fața stivei. Aici `school` e sursa: în planul tău Docker vine odată cu serverul.

**Înțelege întâi:** „Arată-mi în model `online-shop-ops/docker-compose.yaml` și `nginx/templates/`. Explică-mi pe scurt: ce servicii sunt publicate și care nu, pe unde intră o cerere spre `/api/` și una spre `/realms/`, de ce emitentul tokenului nu se schimbă. Nu scrie nimic.”

**Prompt:** „Rulează `feature-az` pe `agentic-online-school`, pasul O.”

**Gata când** (`API=http://localhost:8190`):

1. `docker compose up -d --wait; echo $?` → `0`; `mysql`, `keycloak`, `api` healthy;
2. `code $API/api/courses` → `200`; `code $API/actuator/health` → `404`;
3. `curl -sI $API/api/courses | grep -iE '^(x-frame-options|x-content-type-options)'` → ambele antete;
4. `docker compose ps --format '{{.Service}}: {{.Ports}}' | grep -E '^(api|keycloak):'` → fără `->`;
5. login în browser pe `http://localhost:5175` → merge; `docker compose -f docker-compose.local.yaml config -q` → fără erori.

**Dovada că ai înțeles:**

- `curl -s $KC/realms/online-school/.well-known/openid-configuration | jq -r .issuer` → tot `http://localhost:8190/realms/online-school`, deși Keycloak nu mai e publicat. Explici cine răspunde acum pe 8190;
- un token luat înainte de O merge și după. Explici de ce;
- în PR: de ce `/actuator/health` dă 404 din afară, dar compose-ul vede `api` healthy.

### H3 — unealta: skill `compose-stack`, scos din `school`, folosit în `library`

**Nou aici:** nimic.

**Ce s-a repetat?** Aceeași stivă vine a doua oară, cu alte porturi, în `library`.

**Prompt (skill-ul):** „Din compose-ul complet făcut în `agentic-online-school` și din model scoate skill-ul `compose-stack`: un compose cu toată stiva și unul local, pentru API-ul pornit din IDE; nginx ca intrare unică, cu adresele serviciilor rezolvate la cerere; Keycloak și API-ul nepublicate; antetele de securitate; healthcheck pe API. Fără porturi și nume din `school`.”

**Gata când:** `grep -ciE "school|8190|course" .claude/skills/compose-stack/SKILL.md` → `0`; trei reguli din skill găsite de tine în fișierele din `online-school-ops`.

**Proba uneltei:** în `school`, pe `probe/h3`, ceri: „publică portul lui `keycloak` în `docker-compose.yaml`”. Sesiune nouă: „verifică compose-ul față de skill-ul compose-stack”. Trebuie s-o numească. Ștergi ramura.

**Folosit în `library`:** „Rulează `feature-az` pe `agentic-online-library`, pasul O.” Gata când: aceleași cinci verificări pe 8170 și 5177; `curl -s localhost:5177/config.json` → `apiUrl` = `http://localhost:8170`.

**Folosit în `booking`: nu încă.** Revine când faci F5 pe server.

### H4 — unealta: trusa ca plugin

**Nou aici:** plugin și marketplace (unealtă AI).

**Ce s-a repetat?** Trusa merge doar dacă pornești Claude din folderul de lucru. Din `booking\`, din CI sau de pe alt calculator nu există.

**Înțelege întâi:** „Explică-mi pe scurt ce e un plugin Claude Code și ce e un marketplace: ce fișiere are fiecare, cum ajung în plugin skill-urile, agenții și hook-urile mele, cum se instalează. Nu scrie nimic.”

**De mână:** în afara folderului de lucru, `gh repo create agentic-plugins --private --clone` în `C:\agentic-plugins`; sesiunea o pornești din folderul de lucru, cu `claude --add-dir /c/agentic-plugins`.

**Prompt:** „Mută trusa din `.claude/` în `/c/agentic-plugins`, ca plugin `agentic-toolkit` într-un marketplace cu același nume ca repo-ul: `.claude-plugin/marketplace.json`, `plugins/agentic-toolkit/.claude-plugin/plugin.json`, apoi `skills/`, `agents/`, `hooks/hooks.json` cu scripturile lor (căile prin `${CLAUDE_PLUGIN_ROOT}`) și workflow-urile. `.gitattributes` cu LF. În `.claude/` rămâne doar `settings.local.json`, ca piesele să nu fie văzute de două ori.”

**Gata când:**

1. `claude plugin validate /c/agentic-plugins` → `Validation passed`;
2. într-o sesiune: `/plugin marketplace add /c/agentic-plugins`, `/plugin install agentic-toolkit@agentic-plugins`, `/reload-plugins`;
3. `/agents` → `agentic-toolkit:builder`, `agentic-toolkit:tester`, `agentic-toolkit:reviewer`;
4. `ls -A .claude` → doar `settings.local.json`;
5. de mână, în `agentic-plugins`: commit, `git tag v0.1.0`, `git push origin main v0.1.0`.

**Proba uneltei:** pornești Claude din `C:\mycode\projects\booking`, nu din folderul de lucru, și ceri: „modifică `V1__schema.sql`”. Refuzat de hook-ul din plugin. Înainte de plugin, de aici nu te oprea nimic.

**Folosit în:** aceeași probă din `agentic-online-school` și din `agentic-online-library`, pe prima lor migrare.

### H5 — review-ul trusei în CI, pe fiecare PR

**Nou aici:** Claude pornit fără om, dintr-un job (`claude -p`).

**De mână** (tokenurile le lipești doar în terminal, niciodată în chat, în cod sau în fișierul de CI):

- `claude setup-token`, apoi în `booking`: `gh secret set CLAUDE_CODE_OAUTH_TOKEN`;
- pe GitHub, un token fine-grained doar pentru `agentic-plugins`, „Contents: Read-only”, apoi `gh secret set PLUGINS_STORE_TOKEN`.

**Prompt (în `agentic-plugins`):** „Adaugă: un skill `diff` în plugin, care face review pe un diff cu regulile lui `reviewer` și cu ce se vede într-un diff din hook-uri (migrare deja comisă modificată, `.env`, secret în clar); `verdict.schema.json` (`blocant` și `motive` cu `fisier`, `linie`, `mesaj`); `review.sh`, care ia diff-ul față de ramura de bază, rulează `claude -p "/agentic-toolkit:diff"` cu pluginul din repo, fără nicio altă unealtă, cu ieșirea după schemă, și se termină cu eroare dacă `blocant` e adevărat.” Apoi tag nou, `v0.2.0`.

**Prompt (în `booking`):** „Adaugă în CI un job `claude-review`: aduce `agentic-plugins` la tag-ul `v0.2.0` cu `PLUGINS_STORE_TOKEN` și rulează `review.sh` cu `CLAUDE_CODE_OAUTH_TOKEN`. Jobul are doar `contents: read`; verdictul apare în Summary. Nicio cheie în fișier.”

**Gata când:**

1. `gh secret list` în `booking` → cele două secrete;
2. PR de pe `probe/h5`, în care ai adăugat o coloană într-o migrare deja comisă → `claude-review` roșu, cu fișierul și linia în Summary;
3. un PR curat → `claude-review` verde;
4. `git grep -n -e "sk-ant" -e "github_pat" -- .` în `booking` și în `agentic-plugins` → nimic.

**Dovada că ai înțeles:** în PR, două fraze: de ce jobul are doar drept de citire și nicio altă unealtă; cine a scris textul pe care îl citește Claude în job și de ce contează.

**Folosit în:** același job în `agentic-online-school` și în `agentic-online-library` (secretele puse și acolo); câte un PR de probă cu migrare modificată → roșu.

---

## Ce urmează

`PASI-6.md`: metrici, MCP, RAG.
