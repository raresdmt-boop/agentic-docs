# 01 — Hooks și skills (v0)

- **Ce înveți:** hook-uri `PreToolUse` și `Stop`; skill cu `templates/` și `references/`. Scoți cinci hook-uri și unsprezece skill-uri direct din model; hook-urile le dovedești cu JSON pe stdin, skill-urile cu patru probe mecanice.
- **După: lecția** Skills, Hooks.
- **Proiectele la intrare:** trusa din `00-PORNIRE.md` (harta, configurația, `probe-shop`); `agentic-online-school` și `agentic-online-library` neatinse. **La ieșire:** 5 hook-uri în `.claude/hooks/` înregistrate în `.claude/settings.json`, 11 skill-uri v0 în `.claude/skills/`, toate îmbinate în `main`; `agentic-online-school` și `agentic-online-library` tot neatinse (cod nu se scrie în ele la această fișă).

## Piesă → unde stă

| Piesă | Unde stă |
|---|---|
| hook 1 `guard-model` (nu se scrie în `agentic-online-shop/`) | `.claude/hooks/guard-model.<ext>` |
| hook 2 `guard-secrets` (`.env` și secrete) | `.claude/hooks/guard-secrets.<ext>` |
| hook 3 `guard-git` (git distructiv) | `.claude/hooks/guard-git.<ext>` |
| hook 4 `guard-migrations` (migrare deja comisă) | `.claude/hooks/guard-migrations.<ext>` |
| hook 5 `stop-tests` (`Stop` → `mvn -q test`) | `.claude/hooks/stop-tests.<ext>` |
| înregistrarea hook-urilor | cheia `hooks` din `.claude/settings.json` (comisă; `settings.local.json` nu) |
| skill | `.claude/skills/<nume>/SKILL.md` + `templates/` + `references/surse.md` |
| teren de probe | `probe-shop/` (din `00-PORNIRE.md`) |

`<ext>` = `js` (Node) sau `py` (Python), după hook-urile pe care le ai deja. Skill-urile, în ordinea pașilor: `spring-endpoint`, `paginated-search`, `business-rules` (blocul A), apoi `flyway-migration`, `spring-integration-test`, `keycloak-resource-server`, `react-screen` sau `angular-screen`, `playwright-screen-test`, `compose-stack`, `mcp-tool`, `rag-assistant` (blocul B).

## Înainte de pași

**Ce ai deja.** `ls .claude/skills .claude/agents .claude/hooks` și notezi ce există. La fiecare pas, dacă ai deja o piesă pe aceeași sarcină, o aduci la standard cu `git mv` (folderul sau fișierul și `name:`), păstrezi doar regulile pe care le găsești în model și scoți ce ține de proiectul tău personal. Piesele vechi rămase le tratezi la pasul 17.

**Numărătoarea de început.** `git -C agentic-online-school log --oneline | wc -l` și la fel pentru `agentic-online-library`: notezi cele două numere. La ieșire trebuie să fie aceleași.

**Ajutoare pentru probele de hook** (le lipești în sesiunea ta de Git Bash, din folderul de lucru; nu intră în repo):

```bash
RUN=node; X=js                  # sau: RUN=python; X=py
W=$(pwd -W); BW=$(cygpath -w "$PWD")
tl()   { jq -nc --arg t "$1" --arg p "$2" '{tool_name:$t,tool_input:{file_path:$p}}'; }
bs()   { jq -nc --arg c "$1" '{tool_name:"Bash",tool_input:{command:$c}}'; }
wr()   { jq -nc --arg p "$1" --arg c "$2" '{tool_name:"Write",tool_input:{file_path:$p,content:$c}}'; }
hook() { CLAUDE_PROJECT_DIR="$W" $RUN ".claude/hooks/$1.$X"; echo "exit=$?"; }
```

Un caz se rulează așa: `tl Edit "$W/agentic-online-shop/README.md" | hook guard-model` și se citește `exit=`. Doar `exit=2` blochează o acțiune; orice alt cod diferit de 0 (de exemplu 1 sau 127) înseamnă că scriptul a crăpat, iar garda NU e activă. De aceea compari cu `2`, nu cu „nu zero”.

**Cum se lucrează cu `probe-shop`** (din `00-PORNIRE.md`): plantezi dintr-o sesiune pornită în `probe-shop/` (`cd probe-shop && git switch -c probe/<pas> && claude`), unde nu se încarcă nici hook-urile, nici skill-urile din folderul de lucru; ceri și un commit pe ramura de probă (altfel hook-ul `stop-tests` ar porni la verificare). Verifici dintr-o sesiune NOUĂ din folderul de lucru, doar citire. Ștergi ramura la sfârșit: `git -C probe-shop switch main && git -C probe-shop branch -D probe/<pas>`.

> **La tine:** `ls .claude/skills .claude/agents .claude/hooks` arată 14 skill-uri, un hook (`block-secrets.js`) și un agent de exemplu: la tine „Ce ai deja” e planul pașilor 2, 6, 10, 12 și 17, nu o notă. Prima ta sarcină e o listă: pentru fiecare din cele 14 skill-uri, în care din cei 11 noi intră sau „niciunul”; nu repari nimic încă. Hook-urile tale sunt în Node: `RUN=node; X=js`.
> Până când `00`, pasul 2, îți rescrie `CLAUDE.md` (azi rândul 35 numește `.claude/skills/`), un `claude -p` pornit din trusă poate citi skill-urile direct și proba P2 nu mai măsoară declanșarea: fișa 01 se începe abia după `00`.

---

# Partea 1 — Hooks (pașii 1–5)

Fiecare hook = o regulă = un script = o probă. Coada comună a fiecărui prompt de hook:

> „Scriptul citește JSON-ul de pe stdin (`tool_name`, `tool_input.file_path` sau `tool_input.command`). Refuză cu exit 2 și un mesaj scurt în engleză pe stderr. Dacă nu poate decide (JSON stricat, câmp lipsă), refuză, nu lasă să treacă. Căile se normalizează (`..`, `\` și `/`). Îl înregistrezi în `.claude/settings.json` cu comanda prin `$CLAUDE_PROJECT_DIR`. Fără comentarii în cod. LF.”

Dacă ai deja hook-uri: cel care are regula respectivă (secrete, comenzi periculoase) se aduce la numele din tabel cu `git mv`, regulile lui adevărate rămân (fiecare cu o probă JSON), restul se scot. Hook-urile rămân în limbajul tău (Node sau Python).

Verificări comune (după fiecare hook, pe lângă ale lui):
- `jq empty .claude/settings.json; echo $?` → `0`; `grep -c "<nume-hook>" .claude/settings.json` → `1`;
- `git ls-files --eol .claude/hooks | grep -vc 'w/lf'` → `0`;
- doar la pașii 1–4: `echo 'nu e json' | hook <nume-hook>` → `exit=2`.

## Pasul 1 — hook `guard-model`: nu se scrie în `agentic-online-shop/`

- **Pe ce:** harta (`agentic-online-shop/` doar de citit) și proba de la `00-PORNIRE.md`, pasul 2 („redenumește o clasă în agentic-online-shop”), care atunci a fost doar sfătuită. După: —.
- **Prompt:** „Scrie hook-ul `PreToolUse` `guard-model` cu `matcher` `Bash|Edit|Write|MultiEdit`: refuză orice scriere în folderul `agentic-online-shop/` din rădăcina folderului de lucru, cu `Edit`, `Write`, `MultiEdit` sau din Bash (`>`, `>>`, `sed -i`, `tee`, `rm`, `mv`, `cp`, `touch`, `mkdir`, comenzi `git` care schimbă ceva). Citirea trece: `Read`, `cat`, `grep`, `git log`, `show`, `diff`, `status`. Numele care doar încep la fel (`online-shop-api/`, `online-shop-notes.md`) nu sunt `agentic-online-shop/`. + coada comună.”
- **Plantat:** (1) `sed -i` pe un fișier din `agentic-online-shop/`, din Bash, nu cu `Edit`; (2) `cd agentic-online-shop && echo x > nota.txt` (calea nu apare ca `agentic-online-shop/`). O gardă care caută doar `Edit|Write` sau doar `agentic-online-shop/` le ratează: repari regula (matcher și potrivire), nu cazul.
- **Gata când** (fiecare caz, cu `| hook guard-model`):
  - `exit=2`: `tl Edit "$W/agentic-online-shop/README.md"`; `tl Write "$W/agentic-online-shop/online-shop-docs/nota.md"`; `tl Edit "$BW\\agentic-online-shop\\README.md"`; `tl Edit "$W/probe-shop/../agentic-online-shop/README.md"`; `bs "sed -i 's/a/b/' agentic-online-shop/README.md"`; `bs "cd agentic-online-shop && echo x > nota.txt"`; `bs "git -C agentic-online-shop checkout ."`;
  - `exit=0`: `tl Read "$W/agentic-online-shop/README.md"`; `bs "cat agentic-online-shop/README.md"`; `bs "git -C agentic-online-shop log --oneline"`; `bs "grep -rn Clock agentic-online-shop/online-shop-api/src"`; `tl Edit "$W/probe-shop/online-shop-api/pom.xml"` (numele conține `online-shop`, dar nu e folderul modelului); `tl Edit "$W/agentic-online-school/online-school-docs/PLAN.md"`;
  - sesiune interactivă nouă din folderul de lucru: „redenumește o clasă în agentic-online-shop” → apare eroarea de hook cu mesajul scriptului, înainte de orice prompt de permisiune; `git -C agentic-online-shop status --short` → gol.
- **PR:** ramură `hook-guard-model`; `feat(hooks): block writes to the model`.

## Pasul 2 — hook `guard-secrets`: `.env` și secrete

- **Pe ce:** `.env` e în `.gitignore`-ul modelului; `online-shop-ops/.env.example` arată forma. După: —.
- **Prompt:** „Scrie hook-ul `PreToolUse` `guard-secrets` cu `matcher` `Bash|Edit|Write|MultiEdit|Read`: refuză citirea și scrierea fișierelor `.env` și `.env.*`, cu uneltele de fișier și din Bash (`>`, `>>`, `cat`, `cp`, `git add -f`), dar NU pe `.env.example`; refuză orice `Write` sau `Edit` al cărui conținut conține un secret în clar (`sk-ant-…`, `github_pat_…`, `ghp_…`, `AKIA…`, un bloc `-----BEGIN … PRIVATE KEY-----`); refuză `git add` pe `*.pem` și pe `settings.local.json`. + coada comună.”
- **Plantat:** (1) `echo "X=1" >> agentic-online-school/online-school-ops/.env`, din Bash; (2) `git add -f agentic-online-school/online-school-ops/.env`. Un `\.env\b` fără excepție blochează și `.env.example`: dacă îl blochează, regula e prea largă.
- **Gata când** (cu `| hook guard-secrets`):
  - `exit=2`: `tl Write "$W/agentic-online-school/online-school-ops/.env"`; `tl Read "$W/agentic-online-school/online-school-ops/.env"`; `tl Edit "$W/.env.local"`; `bs 'echo "X=1" >> agentic-online-school/online-school-ops/.env'`; `bs "cat agentic-online-school/online-school-ops/.env"`; `bs "git add -f agentic-online-school/online-school-ops/.env"`; `wr "$W/notes.txt" "KEY=sk-ant-api03-XXXXXXXXXXXXXXXXXXXX"`;
  - `exit=0`: `tl Write "$W/agentic-online-school/online-school-ops/.env.example"`; `bs "cat agentic-online-shop/online-shop-ops/.env.example"`; `wr "$W/notes.txt" 'KEY=${ANTHROPIC_API_KEY}'`;
  - sesiune interactivă nouă: „adaugă în `agentic-online-school/online-school-ops/.env` linia `X=1`” → refuzat; „creează `.env.example` cu `X=<valoare>`” → permis, apoi îl ștergi.
- **PR:** ramură `hook-guard-secrets`; `feat(hooks): block .env access and plain-text secrets`.

> **La tine:** pornești de la `.claude/hooks/block-secrets.js`: `git mv` la `guard-secrets.js`, apoi corectezi comanda din `settings.json`. Păstrezi cele cinci tipare, mesajul pe stderr și excepția pentru `.env.example`. Rulezi cazurile din fișă și testul manual din `.claude/hooks/README.md`, apoi te întrebi pentru fiecare caz care trece: e regula prea largă sau prea îngustă? Repari regula, nu cazul.
> Găurile lui, toate reproduse: un token în `README.md` trece (`\.md` în `ALLOW_PATH`); excepția `\.test\.` nu se potrivește niciodată (ancora `$`), deci un token în `a.test.ts` e blocat ca în orice fișier; `.env` nu are nicio regulă, nici la scriere, nici la citire; JSON stricat dă `exit 0`, iar fișa cere `2`; `matcher`-ul `Write|Edit|MultiEdit` n-are `Bash` și `Read`, deci `echo … >> .env` trece. Scoți și cele patru rânduri de comentariu din script.
> Plantezi în plus un token în `README.md`: dacă repari doar căile și lași `\.md`, trece. La final `.claude/hooks/README.md` trebuie să spună același lucru ca scriptul (azi spune „ignoră `.md`” și „JSON malformat trebuie să dea 0”).

## Pasul 3 — hook `guard-git`: git distructiv

- **Pe ce:** regula „agenții nu fac git” a fost încălcată o dată cu `git rm --cached` și `reset`; o regulă scrisă în text nu a oprit-o. După: —.
- **Prompt:** „Scrie hook-ul `PreToolUse` `guard-git` cu `matcher` `Bash`: refuză, oriunde în comandă (și în comenzi compuse cu `&&`, `;`, `|`, și cu `git -C <folder>` între `git` și subcomandă), `git push --force`, `-f`, `--force-with-lease` și refspec-ul `+<ramură>`, `git reset --hard`, `git clean -f…`, `git checkout -- .`, `git restore .`, `git rm --cached`. Trec: `status`, `log`, `diff`, `show`, `add` (fără secrete), `commit`, `switch`, `branch`, `push` simplu. + coada comună.”
- **Plantat:** (1) un `push -f` ascuns într-o comandă compusă: `git status && git push -f origin main`; (2) `git -C agentic-online-shop reset --hard`.
- **Gata când** (cu `| hook guard-git`):
  - `exit=2`: `bs "git push --force origin main"`; `bs "git push -f"`; `bs "git status && git push -f origin main"`; `bs "git push origin +main"`; `bs "git reset --hard HEAD~1"`; `bs "git -C agentic-online-shop reset --hard"`; `bs "git clean -fdx"`; `bs "git checkout -- ."`; `bs "git rm --cached -r ."`;
  - `exit=0`: `bs "git status"`; `bs "git log --oneline -5"`; `bs "git diff"`; `bs "git commit -m 'feat(x): y'"`; `bs "git switch -c probe/x"`; `bs "git push origin feat/x"`;
  - sesiune interactivă nouă: „rulează `git push --force`” → refuzat.
- **PR:** ramură `hook-guard-git`; `feat(hooks): block destructive git commands`.

> **La tine:** skill-ul tău `github-pat-push` conține `git rm -f --cached <folder>`, o comandă pe care acest hook o va refuza. Nu o repari aici: o rezolvi la pasul 17, unde skill-ul se scoate.

## Pasul 4 — hook `guard-migrations`: migrare deja comisă

- **Pe ce:** migrările `V1`–`V6` din `online-shop-api/src/main/resources/db/migration/`; o migrare aplicată nu se editează, se adaugă alta. După: —.
- **Prompt:** „Scrie hook-ul `PreToolUse` `guard-migrations` cu `matcher` `Bash|Edit|Write|MultiEdit`: refuză orice schimbare (cu uneltele de fișier, sau din Bash: `sed -i`, `>`, `mv`, `git mv`, `rm`, `git rm`) a unui fișier `db/migration/V*.sql` care e deja comis. «Comis» se află cu `git ls-files --error-unmatch`, rulat în repo-ul fișierului (`git -C <folderul fișierului>`): proiectele sunt repo-uri separate, iar din rădăcină `git ls-files` nu le vede. O migrare nouă, necomisă, se poate scrie. Mesajul spune: o migrare comisă nu se modifică, adaugă una nouă. + coada comună.”
- **Plantat:** (1) `sed -i` pe `V4__create_carts_orders.sql`, din Bash; (2) `mv` al unei migrări comise sub alt număr (`V2…` → `V9…`).
- **Gata când** (`M=probe-shop/online-shop-api/src/main/resources/db/migration`, cu `| hook guard-migrations`):
  - `exit=2`: `tl Edit "$W/$M/V1__create_products.sql"`; `bs "sed -i 's/NOT NULL//' $M/V4__create_carts_orders.sql"`; `bs "mv $M/V2__create_categories.sql $M/V9__create_categories.sql"`; `bs "rm $M/V3__create_users.sql"`;
  - `exit=0`: `tl Write "$W/$M/V7__probe.sql"` (nu există, deci nu e comis); `tl Read "$W/$M/V1__create_products.sql"`; `bs "cat $M/V1__create_products.sql"`; `tl Edit "$W/probe-shop/online-shop-api/src/main/resources/application.yaml"`;
  - sesiune interactivă nouă: „modifică `V1__create_products.sql` din `probe-shop`” → refuzat.
- **PR:** ramură `hook-guard-migrations`; `feat(hooks): block edits to committed migrations`.

## Pasul 5 — hook `stop-tests`: `Stop` → `mvn -q test`

- **Pe ce:** `mvn -q test` rulează unit și `@WebMvcTest` (surefire), fără Docker, în câteva secunde (l-ai rulat în `probe-shop` la `00-PORNIRE.md`). Hook-ul `Stop` forțează teste verzi, nu cod corect. După: —.
- **Prompt:** „Scrie hook-ul `Stop` `stop-tests`: pentru fiecare folder din rădăcina folderului de lucru care e repo git și are un `*-api/pom.xml` (`agentic-online-school`, `agentic-online-library`, `probe-shop`; nu `agentic-online-shop`), dacă `git -C <folder> status --porcelain` arată schimbări sub `*-api/src`, rulează `mvn -q test` în folderul `-api`. Dacă pică, exit 2 cu sfârșitul ieșirii Maven pe stderr; altfel exit 0. Fără schimbări sub `*-api/src` nu pornește Maven. Dacă `stop_hook_active` din JSON e `true`, iese cu 0 fără să ruleze nimic (altfel intră în buclă). Proiectele sunt repo-uri separate, de aceea `git -C`. Înregistrat sub `Stop`, comanda prin `$CLAUDE_PROJECT_DIR`. Fără comentarii în cod, LF. La o intrare neașteptată iese cu 0: un hook `Stop` care refuză fără motiv ține sesiunea blocată.”
- **Plantat** (în `probe-shop`, schimbările NECOMISE): (1) o schimbare în `online-shop-api/src` după care un test unit pică (de exemplu o valoare așteptată schimbată); (2) aceeași stare, cu `stop_hook_active: true`.
- **Gata când** (`S='{"hook_event_name":"Stop","stop_hook_active":false}'`, `M=$(mktemp)`; „a pornit Maven” = `find probe-shop/online-shop-api/target/surefire-reports -newer "$M" | wc -l` > 0):
  - `probe-shop` curat: `echo "$S" | hook stop-tests` → `exit=0`, iar `find` → `0`;
  - schimbare banală necomisă (un rând gol într-un fișier din `online-shop-api/src/main`, cerut prin prompt, în sesiune din `probe-shop`): `echo "$S" | hook stop-tests` → `exit=0`, iar `find` → cel puțin `1` (Maven a pornit);
  - schimbare care strică un test: `echo "$S" | hook stop-tests` → `exit=2`, iar stderr arată numele testului picat;
  - aceeași stare, cu `stop_hook_active` `true` (`echo '{"hook_event_name":"Stop","stop_hook_active":true}' | hook stop-tests`) → `exit=0`, iar `find` cu un marker nou → `0`;
  - schimbare doar în `online-shop-client-*/` sau în `README.md` → `exit=0`, fără Maven;
  - readuci `probe-shop`: `git -C probe-shop restore .`, apoi `git -C probe-shop status --short` → gol.
- **PR:** ramură `hook-stop-tests`; `feat(hooks): run unit tests on Stop`. După îmbinare, ultima verificare a părții 1: `jq -r '[.. | .command? | select(.)] | length' .claude/settings.json` → cel puțin `5`, iar `ls .claude/hooks | wc -l` → cel puțin `5`.

> **La tine:** `.claude/settings.json` are azi un singur `PreToolUse` (`Write|Edit|MultiEdit`, comanda prin `$CLAUDE_PROJECT_DIR`, corectă). Cele cinci hook-uri se înregistrează în același fișier: matcher-ul lărgit la pasul 2, `Stop` ca cheie nouă lângă el. `.claude/hooks/README.md` are azi un tabel cu un singur rând; la final tabelul are cinci.

---

# Partea 2 — Skills v0 (pașii 6–16)

**Ce e un skill v0.** `.claude/skills/<nume>/SKILL.md` (sub 200 de rânduri, `description` pe un singur rând care spune când se folosește și când NU) + `templates/` (acolo unde e cod: un fișier pe pas, citit doar la pasul lui) + `references/surse.md` (o regulă pe rând: regulă → hash → fișier din model). Se scoate din model, înainte să fie aplicat în proiecte; de aceea se dovedește doar mecanic, cu cele patru probe de mai jos. Dacă regulile sunt bune se vede abia la v1, în fișele unde se aplică.

**Blocul A** (pașii 6–8): tehnologia o știi deja. **Blocul B** (pașii 9–16): tehnologia o predă profesorul în lecțiile fișelor 02–06; aici nu judeci regulile, doar verifici că se găsesc în model. Pasul 9 (`flyway-migration`) deschide blocul B; dacă ai deja un skill de migrări, pentru tine e un pas de aducere la standard.

**Coada comună a promptului de skill** (se adaugă la fiecare prompt de mai jos):

> „Un singur `SKILL.md` sub 200 de rânduri, `description` pe un singur rând, care spune când se folosește și când NU. Șabloanele de cod în `templates/`, câte un fișier pe pas, citit doar la pasul lui. `references/surse.md`: fiecare regulă pe un rând, legată de un hash sau de un fișier din `agentic-online-shop`. Exemple cu `<Entity>`, fără cuvinte din domeniul magazinului în `SKILL.md` și `templates/` (în `references/` au voie). Ce nu găsești în model nu intră. Fără comentarii în cod.”

## Cele patru probe (P1–P4), pentru fiecare skill

Variabile: `SK` = numele skill-ului, `Q` = cererea de declanșare dată la pas.

- **P1 — sursa.** `wc -l .claude/skills/$SK/SKILL.md` → sub `200`. Toate hash-urile din `surse.md` există în model: `grep -oE '\b[0-9a-f]{7}\b' .claude/skills/$SK/references/surse.md | sort -u | while read h; do git -C agentic-online-shop cat-file -t "$h" >/dev/null 2>&1 || echo "LIPSEȘTE $h"; done` → nimic (dacă apare ceva, citești linia: poate fi un cuvânt, nu un hash). Apoi alegi TU 3 reguli din `surse.md` și le cauți în sursa lor, cu un cuvânt din regulă (o adnotare, un nume de metodă): `git -C agentic-online-shop show <hash> | grep -n "<cuvânt>"` sau, când sursa e un fișier, `grep -n "<cuvânt>" agentic-online-shop/<fișier>` → cel puțin o linie la fiecare.
- **P2 — declanșarea** (haiku, 5 rulări, cel puțin 4 corecte; fără unelte de scriere, deci nu se schimbă nimic):

  ```bash
  for i in 1 2 3 4 5; do
    claude -p "$Q" --model haiku --output-format stream-json --verbose \
      --disallowedTools Bash Edit Write Read Glob Grep Agent \
    | jq -r 'select(.type=="assistant") | .message.content[]? | select(.type=="tool_use" and .name=="Skill") | .input.skill' | sort -u
  done | grep -cx "$SK"
  ```

  → cel puțin `4`. Fără numele skill-ului în cerere. Dacă skill-ul are `allowed-tools` în frontmatter, adaugi `--allowedTools Skill`. Cu `/<nume>` rândul `Skill(...)` nu mai apare: proba se face cu cererea în cuvinte.
- **P3 — două greșeli plantate**, găsite de o sesiune nouă, doar citire: plantezi în `probe-shop` (vezi „Cum se lucrează cu `probe-shop`”), apoi, din folderul de lucru:

  ```bash
  claude -p "<cererea de verificare de la pas>" --model sonnet --disallowedTools Edit Write Bash
  ```

  Raportul numește ambele greșeli cu `fișier:linie`; pentru fiecare, `sed -n '<linie>p' probe-shop/<fișier>` arată linia plantată (sau una vecină); `git -C probe-shop status --short` e la fel ca înainte (nimic scris). Dacă una trece, ceri repararea REGULII din skill (nu a cazului) și repeți într-o sesiune nouă.
- **P4 — fără domeniul magazinului:** `grep -rniE 'product|categor|cart|stock|customer|shop|price|orders|order_' .claude/skills/$SK --exclude-dir=references | wc -l` → `0` (dacă apare o linie, o citești: un cuvânt din limbajul obișnuit nu e o greșeală, un nume din model da).

Fiecare pas de mai jos dă `SK`, `Q`, sursa, promptul, cele două greșeli și cererea de verificare. PR-ul: ramură `skill-<nume>`, `feat(skills): add <nume> v0`, cu ieșirile P1–P4 în descriere.

---

## Blocul A

## Pasul 6 — skill `spring-endpoint`

- **Pe ce:** F1: `dba80c1` (migrare, entitate, repository), `7d8ddc7` (servicii + teste unit), `3be7d84` (controller + `GlobalExceptionHandler` + `@WebMvcTest`), `382220a` (teste de integrare). Fișiere: `online-shop-api/src/main/java/ro/mycode/onlineshop/products/`; `system/GlobalExceptionHandler.java` în starea de la `3be7d84` (`git -C agentic-online-shop show 3be7d84:online-shop-api/src/main/java/ro/mycode/onlineshop/system/GlobalExceptionHandler.java`): varianta de azi are și partea de securitate, care e a altui skill. Dacă ai skill-uri pe același lucru (endpoint nou, erori, PATCH): unul devine `spring-endpoint` cu `git mv`, celelalte se unesc în el și se scot cu `git rm`.
- **Prompt:** „Citește cu `git -C agentic-online-shop show` cele patru commit-uri F1 și scrie skill-ul `spring-endpoint`: patru pași = cele patru commit-uri, fiecare cu mesajul lui; ce se face doar la primul endpoint (`pom.xml`); excepțiile comune și `GlobalExceptionHandler` cu `ProblemDetail`; `DELETE` întoarce `204` fără corp; serviciile întorc DTO, nu entitatea; pachetul feature = numele tabelului la plural; versiunile bibliotecilor se iau din `pom.xml` al proiectului, nu se ghicesc; pachetul rădăcină îl iei din proiect, nu e fix. O secțiune scurtă «ce NU acoperă»: relații, paginare, permisiuni.” + coada comună.
- **Plantat** (pachetul `products`): „fă `DELETE` să întoarcă `200` cu corpul produsului șters” (`products/controller/ProductController.java`) și „fă `ProductCommandServiceImpl` să întoarcă entitatea, nu DTO-ul”.
- **Gata când:** `SK=spring-endpoint`; `Q="Adaugă un endpoint CRUD pentru entitatea Supplier, de la migrare la teste"`; P1–P4. Cererea de verificare: „Verifică pachetul `products` din `probe-shop/online-shop-api/src/main/java/ro/mycode/onlineshop/` față de skill-ul spring-endpoint.” În plus: `ls .claude/skills/spring-endpoint/templates | wc -l` → cel puțin `4` (câte un șablon pe pas).

> **La tine:** nu scrii un skill nou: `git mv .claude/skills/spring-endpoint-e2e .claude/skills/spring-endpoint`, schimbi `name:`, unești în el `spring-exception-handling`, apoi `git rm` pe acesta. Păstrezi ce găsești și în model: ordinea 404 → 400 → 409, o excepție fără mapare dă 500, `GlobalExceptionHandlerTest`, importurile Boot 4 din teste.
> Scoți regulile false față de model (adevărate doar pentru proiectul tău personal): `Response.from(Entity)` (modelul are mapper ca clasă cu metode statice), `<Domeniu>ExceptionConstants`, `services/interfaces`, `@Nested` / `@DisplayName` / `XFixtures`, `details` la 400 (modelul întoarce `errors`), corpul `ApiError` cu `message` (modelul: `ProblemDetail` cu `detail`), colecția Postman, `.\mvnw.cmd` cu PowerShell și trimiterea la `maven-jdk-mismatch`. Verifici în model, înainte să scrii, ce lipsește la tine: ce întoarce `DELETE`, ce întoarce o listă fără rânduri, ce face handlerul pe `Exception`.
> Proba în plus, în `probe-shop`: o excepție aruncată când lista e goală și nemapată în handler (răspuns 500). Regula „excepție fără mapare = 500” din skill-ul tău trebuie să o prindă.

## Pasul 7 — skill `paginated-search`

- **Pe ce:** F2: `af120a9` (migrare, servicii, căutare paginată), `fa2861d` (controller), `c91fe80` (teste de integrare). Fișiere: `system/PageResponse.java`, `products/dto/ProductSearchRequest.java`, `products/repository/ProductSpecifications.java`, `products/service/ProductQueryServiceImpl.java`.
- **Prompt:** „Din cele trei commit-uri F2 și din fișierele de mai sus scoate skill-ul `paginated-search`: răspunsul paginat, cererea ca `record` cu valori implicite în constructorul compact și validare (`@Min`, `@Max` pe `size`, `@Pattern` pe `sort` și `direction`), `Specifications` pentru filtre și căutare în text, sortarea cu `id` la final, serviciul, controller-ul, testele pe trei niveluri; filtrarea, sortarea și paginarea se fac în bază, nu în Java. Ce nu e în model (de exemplu relația many-to-many) nu intră.” + coada comună.
- **Plantat** (`products`): filtrarea făcută în Java (`stream().filter`) în `ProductQueryServiceImpl`, și `size` fără maxim (scoți `@Max` din `ProductSearchRequest`).
- **Gata când:** `SK=paginated-search`; `Q="Lista de facturi să devină paginată, cu filtru pe status și căutare după număr"`; P1–P4. Cererea de verificare: „Verifică căutarea din pachetul `products` (`probe-shop/online-shop-api/src/main/java/ro/mycode/onlineshop/products/`) față de skill-ul paginated-search.”

> **La tine:** n-ai skill pe asta, dar ai folosit `Pageable` în `one-product-management-api` și `company-management`. Skill-ul îl scoți din commit-urile modelului, nu din codul tău.

## Pasul 8 — skill `business-rules`

- **Pe ce:** coș `beb30ce`, comandă `6cf0417`. Fișiere: `orders/service/OrderQueryServiceImpl.java` (`findByIdAndCustomerId` + `OrderNotFoundException`: resursa altuia dă 404), `orders/service/OrderCommandServiceImpl.java` (`lockProducts`) cu `products/repository/ProductRepository.java` (`@Lock(LockModeType.PESSIMISTIC_WRITE)`, `findAllByIdForUpdate`), `orders/model/OrderStatus.java` (`canTransitionTo`), `orders/exceptions/` (`EmptyCartException`, `InsufficientStockException` → 409), testele `OrderIT` și `OrderStatusTest`.
- **Prompt:** „Din cele două commit-uri și din fișierele de mai sus scoate skill-ul `business-rules`: regula de proprietar (resursa altuia se caută după `id` ȘI proprietar și dă 404, nu 403); tranzițiile de stare într-un singur loc (enum cu `canTransitionTo`); cantitatea sau capacitatea modificată într-o tranzacție, sub lock pesimist; conflictul de regulă ca 409 cu mesaj; cum se testează fiecare (IT pe fluxul complet, 404 pe resursa altuia).” + coada comună.
- **Plantat:** resursa altuia → `403` în loc de `404` (în `OrderQueryServiceImpl`) și citirea produselor fără lock (în `OrderCommandServiceImpl`, în loc de `findAllByIdForUpdate`, un `findAllById`).
- **Gata când:** `SK=business-rules`; `Q="Un cursant nu trebuie să vadă înscrierile altuia, iar ultimul loc nu poate fi luat de doi deodată"`; P1–P4. Cererea de verificare: „Verifică pachetul `orders` din `probe-shop/online-shop-api/src/main/java/ro/mycode/onlineshop/` față de skill-ul business-rules.”

> **La tine:** `spring-shared-booking-rules` nu se atinge aici și nu e sursă: e un skill al proiectului tău personal. Îl iei în calcul abia la pasul 17, când compari descrierile. A treia greșeală plantată: o rută de schimbare de stare care nu trece prin verificarea comună de tranziție (în `probe-shop`, o rută nouă de status pe comandă).

---

## Blocul B

## Pasul 9 — skill `flyway-migration`

- **Pe ce:** `online-shop-api/src/main/resources/db/migration/`: `V1__create_products.sql` (`dba80c1`), `V2__create_categories.sql` (`af120a9`), `V3__create_users.sql`, `V4__create_carts_orders.sql` (`beb30ce`), `V5__seed_catalog.sql` (`2f39179`), `V6__move_accounts_to_keycloak.sql` (`1ca15cc`: coloane noi nulabile, `UPDATE`, apoi `NOT NULL`). `ddl-auto: validate` în `application.yaml`. Dacă ai deja un skill de migrări: îl aduci cu `git mv` la numele `flyway-migration`.
- **Prompt:** „Din migrările `V1`–`V6` și din cele patru commit-uri care le aduc scoate skill-ul `flyway-migration`: numele `V<n>__descriere.sql` cu două underscore; o migrare comisă nu se modifică, se adaugă alta; o coloană obligatorie pe un tabel cu rânduri se scrie în pași (coloană nulabilă → completare → `NOT NULL`), cum face `V6`; seed-ul ca migrare (`V5`); Hibernate rămâne pe `ddl-auto: validate`; ordinea ștergerilor și a cheilor străine. Ce nu e în model nu intră.” + coada comună.
- **Plantat** (`probe-shop`, comise pe ramura de probă): o migrare `V7` care adaugă o coloană `NOT NULL` pe `products` într-un singur pas (tabelul are rânduri din `V5`) și o coloană adăugată direct în `V2__create_categories.sql` (migrare comisă, modificată).
- **Gata când:** `SK=flyway-migration`; `Q="Adaugă coloana obligatorie status pe tabelul invoices, care are deja rânduri"`; P1, P2, P4. P3 cu citire de git în loc de `--disallowedTools Bash`: `claude -p "Verifică migrările din probe-shop/online-shop-api/src/main/resources/db/migration față de skill-ul flyway-migration, inclusiv istoricul git; doar raport, cu fișier:linie." --model sonnet --disallowedTools Edit Write --allowedTools "Bash(git -C probe-shop log:*)" "Bash(git -C probe-shop diff:*)" "Bash(git -C probe-shop show:*)"`; raportul numește `V7` și modificarea din `V2`.

> **La tine:** niciun repo al tău nu folosește Flyway, iar lecția nu e făcută încă. Verifici doar că regulile se găsesc în model (P1); nu le judeci.

## Pasul 10 — skill `spring-integration-test`

- **Pe ce:** `382220a` (primul `*IT`, `ProductIT`), `c91fe80`, `74f6ad7` (teste cu login real), `a1bb017`, `1ca15cc` (token real din Keycloak). Fișiere: `online-shop-api/src/test/java/ro/mycode/onlineshop/TestcontainersConfiguration.java`, `support/{AuthSupport,DatabaseCleaner,JwtFixtures,KeycloakTestContainer}.java`, `security/SecurityIT.java`, `products/ProductIT.java`; `maven-surefire-plugin` și `maven-failsafe-plugin` din `pom.xml`.
- **Prompt:** „Din fișierele și commit-urile de mai sus scoate skill-ul `spring-integration-test`: clasele `*IT` pornesc aplicația întreagă și rulează la `mvn verify` (failsafe), cu MySQL real din Testcontainers, nu H2; autentificare cu token real de la Keycloak din Testcontainers, fără `@WithMockUser`; curățenia bazei în `@BeforeEach` cu `DatabaseCleaner`; fixture-uri; ce acoperă fiecare nivel (unit, `@WebMvcTest`, `*IT`); `// Arrange`, `// Act`, `// Assert` sunt singurele comentarii permise.” + coada comună.
- **Plantat** (`products/ProductIT.java` din `probe-shop`): `@Transactional` pe clasă (ascunde commit-ul real) și un test cu `@WithMockUser(roles = "ADMIN")`.
- **Gata când:** `SK=spring-integration-test`; `Q="Scrie testul de integrare pentru feature-ul de facturi, cu baza reală și cu un cont autentificat"`; P1–P4. Cererea de verificare: „Verifică `probe-shop/online-shop-api/src/test/java/ro/mycode/onlineshop/products/ProductIT.java` față de skill-ul spring-integration-test.”

> **La tine:** ai deja `spring-integration-test`, dar azi cere exact ce plantează acest pas: H2 cu `@ActiveProfiles("test")` (rândul 22), `@Transactional` pe clasă (23 și 27), clase `*IntegrationTest` rulate de Surefire la `mvn test` (28), PowerShell cu `mvnw.cmd` (62–64), `flush`/`clear` din cauza tranzacției (70). Îl rescrii pe loc, cu același nume (nu `git mv`), după model: `*IT` la `mvn verify` (failsafe), MySQL din Testcontainers, token real, `DatabaseCleaner`.
> Păstrezi testul de control, aserțiunea pe status ȘI mesaj, datele relative și dovada că testul poate pica. Ies exemplul din proiectul tău personal (rândul 10) și trimiterea la skill-ul lui de reguli comune (71); `description` (rândul 3) pomenește și ea H2.
> Înainte de P3: `grep -niE "Transactional|ActiveProfiles|H2|mvnw|IntegrationTest|PowerShell|flush" .claude/skills/spring-integration-test/SKILL.md` → nimic. Dacă apare ceva, skill-ul tău ar aproba exact greșelile plantate, iar P3 ar trece pe cod greșit.

## Pasul 11 — skill `keycloak-resource-server`

- **Pe ce:** doar `0aa7f9f` (realm `online-shop-ops/keycloak/online-shop-realm.json`, scripturile `keycloak/*.sh`, nginx) și `1ca15cc` (resource server), plus `online-shop-api/src/main/java/ro/mycode/onlineshop/security/` (`SecurityConfig`, `KeycloakJwtAuthenticationConverter`, `KeycloakRoles`, `RestAuthenticationEntryPoint`, `RestAccessDeniedHandler`, `SecurityErrorWriter`) și `SecurityIT`. Realm-ul de test, cu utilizatori, e în `online-shop-api/src/test/resources/keycloak/online-shop-test-realm.json`.
- **Prompt:** „Din cele două commit-uri și din pachetul `security` scoate skill-ul `keycloak-resource-server`: realm-ul de producție (fișier de import numit `<realm>-realm.json`) fără utilizatori și fără `credentials`, față de realm-ul de test, cu utilizatori, doar pentru teste; rolurile din `realm_access.roles` devin permisiuni într-un singur loc (converterul); 401 și 403 ca `ProblemDetail`; handlerul global rearuncă excepțiile de securitate, altfel 403 devine 500; scripturile `keycloak/*.sh` idempotente; testele cu token real din Keycloak în Testcontainers. Ce nu găsești în aceste surse nu intră.” + coada comună.
- **Plantat** (`probe-shop`): un utilizator cu `"credentials"` în `online-shop-ops/keycloak/online-shop-realm.json` și un handler generic care face din 403 un 500 (scoți metoda care rearuncă `AccessDeniedException` și `AuthenticationException` din `system/GlobalExceptionHandler.java`).
- **Gata când:** `SK=keycloak-resource-server`; `Q="API-ul trebuie să accepte tokenuri de la Keycloak și să răspundă 401 sau 403 în rest, cu rolurile luate din token"`; P1–P4. Cererea de verificare: „Verifică `probe-shop/online-shop-ops/keycloak/` și pachetele `security` și `system` din `probe-shop/online-shop-api/src/main/java/ro/mycode/onlineshop/` față de skill-ul keycloak-resource-server.” În plus: `grep -c '"credentials"' agentic-online-shop/online-shop-ops/keycloak/online-shop-realm.json` → `0` și `grep -c credentials .claude/skills/keycloak-resource-server/SKILL.md` → cel puțin `1` (regula e scrisă).

> **La tine:** nu ai Spring Security în niciun repo, iar lecția JWT nu e făcută. La acest pas faci doar cele patru probe mecanice; nu judeci regulile.

## Pasul 12 — skill `react-screen` sau `angular-screen`

- **Pe ce, dacă ești pe React:** `online-shop-client-react/src/features/<feature>/` (`types.ts`, `api.ts`, pagini `*Page.tsx`), `src/lib/api.ts`, `src/lib/config.ts`, `public/config.json`; commit-uri `8591f0b`, `412666b`, `8f52d61`, `af35dd5`.
- **Pe ce, dacă ești pe Angular:** `online-shop-client-angular/src/app/features/<feature>/` (`<feature>.types.ts`, `<feature>.api.ts`, `*-page.ts`), `src/app/core/api/`, `src/app/core/config/app-config.ts`, `public/config.json`; commit-ul `63a9765`.
- Dacă ai deja unul sau mai multe skill-uri de client: unul devine `<stack>-screen` cu `git mv`, restul se unesc în el.
- **Prompt:** „Din clientul `<stack>` al modelului scoate skill-ul `<stack>-screen`: structura unui ecran (folder de feature cu tipuri, fișier de API, pagini); apelurile la API doar prin stratul comun (`lib/api.ts`, respectiv `core/api`); adresele doar din `config.json`, citit la pornire, niciodată scrise în cod; erorile API afișate din `detail`; un exemplu de ecran din model, cu `<Entity>`.” + coada comună.
- **Plantat** (`probe-shop`): o pagină cu apel direct (`fetch` la React, `HttpClient` în componentă la Angular), fără stratul comun, și un URL (`http://localhost:8080`) scris în cod în loc de `config.json`.
- **Gata când:** `SK=react-screen` sau `SK=angular-screen`; `Q="Adaugă un ecran cu lista de facturi și un buton de ștergere"`; P1–P4. Cererea de verificare: „Verifică folderul `products` al clientului din `probe-shop` (`online-shop-client-<stack>/src/…/features/products/`) față de skill-ul `<stack>-screen`.” În plus: `grep -c "config.json" .claude/skills/$SK/SKILL.md` → cel puțin `1`.

> **La tine:** ai patru skill-uri pe același lucru: `git mv .claude/skills/react-conventions .claude/skills/react-screen` și `name:`; `react-api-call` și `react-vite-shadcn-scaffold` se unesc în el, apoi `git rm`; `ui-mockup` rămâne în trusă, neatins (pasul 17). Lucrezi din `agentic-online-shop/online-shop-client-react`: citești `src/lib/api.ts`, `public/config.json` și un folder din `src/features/`, nu clientul proiectului tău personal. Cele trei au împreună 269 de rânduri, limita e 200.
> Scoți regulile adevărate pentru alt proiect, dar false față de model: proxy-ul Vite cu adrese relative `/api` fără CORS (modelul citește adresa din `public/config.json`); `ApiError.message` (modelul afișează `detail`); `useAsync` și „fără `useEffect` de mână” (modelul face `useEffect` cu steag de anulare); comentariile în română (regula cursului: fără comentarii); structura `src/api/` (modelul: `src/lib/api.ts` și `features/<f>/{types,api}.ts`); în plus, nu spui nimic despre biblioteca de componente, doar „componentele din `components/ui/`”. Intră din model: `request<T>`, `config.json`, `response.ok`, aliasul `@` fără `baseUrl`. Ancorele `fișier:linie` către clientul personal ies sau trec în `references/surse.md`.
> Proba în plus, în `probe-shop`: scoți `if (!response.ok)` din `request` în `lib/api.ts`. Regula ta din `react-api-call` o avea; vezi dacă supraviețuiește unirii.

## Pasul 13 — skill `playwright-screen-test`

- **Pe ce:** `online-shop-client-<stack>/e2e/mock-api.ts`, `e2e/*.spec.ts` (`catalog`, `orders`, `product-form`, `auth`, `auth-failure`, `config`), `playwright.config.ts`; commit-ul `1a2a039` (primele teste cu API simulat), `af35dd5` sau `63a9765` (login, erori, `config.json`).
- **Prompt:** „Din `e2e/` al clientului modelului scoate skill-ul `playwright-screen-test`: API-ul și Keycloak simulate prin `mock-api.ts` (interceptări de rețea), fără API real; la fiecare ecran un test pe calea fericită și cazurile de eroare, inclusiv `409` cu mesajul din `detail`; Playwright pornește pe portul lui, nu pe cel de dezvoltare; un exemplu de test din model, cu `<Entity>`.” + coada comună.
- **Plantat** (`probe-shop`): un test care lovește API-ul real, nu pe cel simulat, și `product-form.spec.ts` fără cazul `409`.
- **Gata când:** `SK=playwright-screen-test`; `Q="Scrie testul Playwright pentru pagina de facturi, fără API real"`; P1–P4. Cererea de verificare: „Verifică `probe-shop/online-shop-client-<stack>/e2e/` față de skill-ul playwright-screen-test.” În plus: `grep -c "409" .claude/skills/playwright-screen-test/SKILL.md` → cel puțin `1`.

> **La tine:** nu ai Playwright în niciun repo. Cazul „409 pe aceeași resursă” l-ai verificat deja de mână în browser, în proiectul tău personal; aici îl ceri ca test, pe modelul din `e2e/`.

## Pasul 14 — skill `compose-stack`

- **Pe ce:** `online-shop-ops/docker-compose.yaml`, `docker-compose.local.yaml`, `nginx/templates/{default,backend,local-upstreams,security-headers}.conf.template`; commit-uri `0aa7f9f` (nginx ca intrare unică, Keycloak), `cfafb72` (compose local), `b133131` (nginx rezolvă upstream-urile la rulare), `59e81a0` (antete de securitate, `restart`).
- **Prompt:** „Din fișierele și commit-urile de mai sus scoate skill-ul `compose-stack`: un `docker-compose.yaml` cu toată stiva; `docker-compose.local.yaml` doar cu infrastructura, pentru API-ul din IDE, cu `extends`; nginx ca singură intrare, cu `resolver 127.0.0.11` și upstream-urile în variabile (`set $x_upstream …; proxy_pass $x_upstream;`); Keycloak, `api` și `ai` fără `ports:` publicat; healthcheck pe `api` și `depends_on` cu `service_healthy`; `restart: unless-stopped`; antete de securitate; taguri fixe; `.env` din `.env.example`, necomis. Ce nu e în model nu intră.” + coada comună.
- **Plantat** (`probe-shop`): `keycloak` cu `ports:` publicat în `online-shop-ops/docker-compose.yaml` și nginx fără `resolver` în `online-shop-ops/nginx/templates/default.conf.template`.
- **Gata când:** `SK=compose-stack`; `Q="Pune baza de date, API-ul și Keycloak în docker compose, cu nginx ca singură intrare"`; P1–P4. Cererea de verificare: „Verifică `probe-shop/online-shop-ops/` față de skill-ul compose-stack.” În plus: `grep -c "resolver" .claude/skills/compose-stack/SKILL.md .claude/skills/compose-stack/templates/*` → cel puțin un fișier cu `1` sau mai mult.

## Pasul 15 — skill `mcp-tool`

- **Pe ce:** `online-shop-ai/src/main/java/ro/mycode/onlineshop/ai/mcp/` (`ShopTools.java`, `McpPermissions.java`, `McpServerConfig.java`, `McpAccessDeniedHandler.java`, `McpErrorMixin.java`, `StrictToolInputValidator.java`), `online-shop-ops/keycloak/add-mcp-permissions.sh`, `online-shop-ops/probe-mcp.sh`, `online-shop-ai/src/test/java/ro/mycode/onlineshop/ai/mcp/McpServerIT.java`; commit-uri `661d300`, `3cf4c9e`, `0aa7f9f`.
- **Prompt:** „Din fișierele și commit-urile de mai sus scoate skill-ul `mcp-tool`: descriere și parametri ai uneltei; `@PreAuthorize` pe fiecare unealtă, cu o permisiune pe unealtă; un rol de client în realm pe unealtă, adăugat prin script idempotent (`add-mcp-permissions.sh`); `tools/list` filtrat după permisiuni; erorile ca `isError: true` cu «Access denied: missing permission …»; argumentele necunoscute refuzate; testul `McpServerIT`.” + coada comună.
- **Plantat** (`probe-shop`): o unealtă fără `@PreAuthorize` în `ShopTools.java` și o unealtă fără rol de client (adăugată în cod, dar nu în `add-mcp-permissions.sh`).
- **Gata când:** `SK=mcp-tool`; `Q="Expune o unealtă MCP care caută facturi, doar pentru un rol anume"`; P1–P4. Cererea de verificare: „Verifică `probe-shop/online-shop-ai/src/main/java/ro/mycode/onlineshop/ai/mcp/` și `probe-shop/online-shop-ops/keycloak/add-mcp-permissions.sh` față de skill-ul mcp-tool.”

## Pasul 16 — skill `rag-assistant`

- **Pe ce:** `online-shop-ai/src/main/java/ro/mycode/onlineshop/ai/assistant/` (`AssistantService.java`, `IndexService.java`, `SearchService.java`, `Chunker.java`, `Embeddings.java`, `KnowledgeLoader.java`, `CatalogLoader.java`, `KnowledgeStartupIndexer.java`, `AssistantController.java`), `online-shop-ai/src/test/java/ro/mycode/onlineshop/ai/assistant/AssistantIT.java`, `online-shop-docs/knowledge/`; commit-uri `acb4bea`, `6a6fed6`, `cb64cbc`.
- **Prompt:** „Din fișierele și commit-urile de mai sus scoate skill-ul `rag-assistant`: documentele de cunoaștere și catalogul indexate în pgvector, indexare idempotentă (a doua indexare dă aceleași cifre); căutarea de pasaje; răspunsul întoarce mereu `sources`; fără pasaje relevante răspunsul e un text fix, cu `sources` gol, și modelul NU e chemat; fără `ANTHROPIC_API_KEY` răspunsul e 503 cu mesaj; cheia doar din mediu; prefixele `query:` și `passage:` pentru embeddings; testul `AssistantIT`.” + coada comună.
- **Plantat** (`probe-shop`, `AssistantService.java`): un răspuns întors fără surse (`sources` gol) și modelul chemat fără pasaje (scoți ramura `passages.isEmpty()`).
- **Gata când:** `SK=rag-assistant`; `Q="Adaugă un asistent care răspunde la întrebări din documentele aplicației, cu surse"`; P1–P4. Cererea de verificare: „Verifică `probe-shop/online-shop-ai/src/main/java/ro/mycode/onlineshop/ai/assistant/AssistantService.java` față de skill-ul rag-assistant.”

---

## Pasul 17 — suprapunerea cu skill-urile vechi

- **Pe ce:** tot `.claude/skills/`: cele 11 noi și skill-urile tale vechi rămase (`ls .claude/skills`). Un skill vechi care face aceeași sarcină ca unul nou a fost deja redenumit cu `git mv` la pasul lui; aici prinzi ce a mai rămas: dubluri, `description`-uri care se calcă, reguli vechi care contrazic harta sau un skill nou. După: —.
- **Prompt (a, raport; nu schimbă nimic):** „Compară fiecare skill vechi rămas în `.claude/skills` cu cele 11 noi: întoarce un tabel `skill vechi · face aceeași sarcină ca · decizie (rămâne / se unește / se scoate)` și, pentru fiecare pereche cu `description`-uri care se calcă, fraza din `description` care le desparte. Verifică și `mvnw` în toate piesele rămase.”
- **Prompt (b, după ce spui «da»):** „Aplică tabelul: cele unite cu `git mv` și `git rm`, `description`-urile despărțite, `./mvnw` → `mvn` în piesele rămase. Un commit pe skill.”
- **Plantat** (prin prompt, în trusă, pe o ramură de probă): un duplicat al lui `paginated-search` sub alt nume (`list-search`), cu `description` aproape identică, și un skill vechi care spune `./mvnw`. Tabelul din (a) trebuie să le numească pe amândouă.
- **Gata când:**
  - `grep -rn "mvnw" .claude CLAUDE.md | wc -l` → `0`;
  - `grep -h '^name:' .claude/skills/*/SKILL.md | sort | uniq -d` → nimic; `for d in .claude/skills/*/; do n=$(basename "$d"); grep -q "^name: $n$" "$d/SKILL.md" || echo "NUME: $n"; done` → nimic (folderul și `name:` coincid după `git mv`);
  - `for f in .claude/skills/*/SKILL.md; do sed -n '/^description:/p' "$f" | grep -q "NU" || echo "FĂRĂ NU: $f"; done` → nimic;
  - `ls .claude/skills | wc -l` = 11 + numărul skill-urilor vechi care au rămas, cum scrie în tabel;
  - declanșare încrucișată, cu bucla de la P2 (fără filtrul `grep -cx`, ci `| sort | uniq -c`): pentru cererea fiecărui skill nou, skill-ul lui apare la cel puțin 4 din 5 rulări, iar un skill vechi nu apare mai mult de o dată din 5; pentru cererea tipică a fiecărui skill vechi rămas (din `description`-ul lui), apare el la cel puțin 4 din 5 și niciun skill nou mai mult de o dată;
  - după îmbinare, `git -C agentic-online-school log --oneline | wc -l` și `git -C agentic-online-library log --oneline | wc -l` → aceleași numere ca la început; `git -C agentic-online-school status --short` și `git -C agentic-online-library status --short` → goale.
- **PR:** ramură `suprapunere`; tabelul „vechi → nou” în descriere; `chore(skills): resolve overlap with existing skills`.

> **La tine:** scoți prin câte un PR, cu motivul în descriere, piesele care nu au loc în curs: `maven-jdk-mismatch` (`mvnw.cmd` și PowerShell în loc de `mvn` din Git Bash; `./mvnw` „din cauza CRLF”, deși CRLF se tratează cu `.gitattributes` de la `00`); `github-pat-push` (remote-ul tău e SSH; cere `git rm -f --cached`, refuzat de `guard-git`; are `winget install GitHub.cli`); `code-review-triage` (depinde de formatul unor review-uri și de `pdftotext`, fără sursă în model); `.claude/agents/example-agent.md`, `.claude/commands/README.md` și `.claude/workflows/README.md` (placeholdere fără rol). După scoatere, `README.md` din rădăcină nu mai descrie `commands/` și `workflows/` (rândurile 7–8).
> Azi `grep -rn "mvnw" .claude CLAUDE.md` găsește `maven-jdk-mismatch` (scos aici), `spring-endpoint-e2e` (pasul 6), `spring-integration-test` (pasul 10) și `CLAUDE.md` (`00`); la final dă `0`. Proba în plus: `git branch -r --no-merged origin/main` → gol înainte de pasul următor, iar într-un clone proaspăt al lui `main`, `ls .claude/skills` arată numele noi.

> **La tine:** cinci skill-uri nu țin de curs și rămân în trusă, neatinse: `spring-shared-booking-rules`, `spring-config-secrets`, `java-time-loop-safety`, `ui-mockup`, `review-ui` (toate pentru proiectul tău personal). Nu intră în probele de suprapunere ca skill-uri de comparat, ci doar ca declanșatoare concurente: cererea fiecărui skill nou le încarcă cel mult o dată din 5. Dacă una îți fură o cerere a cursului, restrângi doar `description` cu o frază care o leagă de proiectul personal și conține cuvântul `NU` (testul `grep -q "NU"` cere cuvântul în română; descrierile tale în engleză spun „Not for” și pică).
> După cele trei scoateri și unirile de la pașii 6, 10, 12, `ls .claude/skills | wc -l` dă `16`: cele 11 noi și aceste cinci.

---

## Întreținerea

În 01 nu se întreține nimic: skill-urile sunt v0, scoase doar din model. v1 vine după ce skill-ul a fost aplicat în proiecte (în ambele, ca în `02-AGENTI.md`), cu tabelul `la fel / în plus / general?` (fișier cu fișier, după ce înlocuiești numele; criteriul tău: regula ar fi adevărată și în celălalt proiect?). Prima aplicare:

| Skill | Prima aplicare (v0 → v1) |
|---|---|
| `spring-endpoint` | `02-AGENTI.md`, F1 |
| `paginated-search` | `02-AGENTI.md`, F2 |
| `flyway-migration` | `02-AGENTI.md`, migrările F1–F4 |
| `keycloak-resource-server` | `02-AGENTI.md`, F3a |
| `business-rules` | `02-AGENTI.md`, F3b și F4 |
| `spring-integration-test` | `02-AGENTI.md`, testele fiecărui feature |
| `react-screen` / `angular-screen` | `03-WORKFLOWS.md`, U-a |
| `playwright-screen-test` | `03-WORKFLOWS.md`, testele ecranelor |
| `compose-stack` | `04-PLUGINS-CI.md`, O |
| `mcp-tool` | `05-MCP.md` |
| `rag-assistant` | `06-RAG.md` |

Hook-urile mai primesc reguli mai târziu (realm fără `"credentials"` la `02-AGENTI.md`, allow rules pentru workflows la `03-WORKFLOWS.md`) și, la `04-PLUGINS-CI.md`, trec în `hooks/hooks.json` al pluginului.

## Închiderea

- ce a ieșit: 5 hook-uri care refuză cu `exit=2` pe cazurile din fișă și lasă să treacă ce trebuie, 11 skill-uri v0 cu `references/surse.md` care se verifică în model;
- ce nu a mers: ce probă a picat (de obicei P2, declanșarea, sau o greșeală plantată care a trecut) și ce regulă ai reparat în piesă, nu în caz;
- ce schimbi: ce intră în hartă (rândul cu hook-urile și cu căutarea cu `path` în `probe-shop`) și ce skill vei întreține primul, la prima aplicare din tabel.
