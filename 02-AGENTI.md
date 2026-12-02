# 02 — Agenți

- **Ce înveți:** subagenți (`.claude/agents/<nume>.md`: `name`, `description`, `tools`, `model`, `skills`), unelte minime, skill-uri preîncărcate, delegare (sesiunea principală alege agentul după `description`), oprire la o decizie și reluare, verdict cu formă fixă, întreținerea skill-urilor de la v0 la v1.
- **După:** lecția Agenți (înainte de pasul 1) · lecția Flyway + Testcontainers (înainte de pasul 3, F1) · lecția Keycloak (înainte de pasul 5, F3a); dacă n-ai parcurs încă JWT / Spring Security, o faci înaintea Keycloak.
- **Proiectele la intrare:** trusa din `01-HOOKS-SKILLS.md` (5 hooks, 11 skills v0, `CLAUDE.md`); `probe-shop`; `agentic-online-school` și `agentic-online-library`, clonate înăuntru, cu scheletul comis (API gol care pornește, compose cu MySQL, `-docs/`); `agentic-online-shop`, modelul, doar de citit.
- **Proiectele la ieșire:** 5 agenți; un hook pe realm; `online-school` și `online-library` cu F1, F2, F3a, F3b și F4 făcute (commit-urile le fac agenții, tu le îmbini prin PR-uri); skill-urile backend la v1.

Fișa asta nu se clonează în folderul de lucru și nu se dă agentului: conține greșelile plantate și răspunsurile așteptate. Promptul îl scrii tu, din ținta de aici.

## Piesă → unde stă

| Piesă | Unde stă | Apare la |
|---|---|---|
| `reviewer` (read-only) | `.claude/agents/reviewer.md` | pasul 1 |
| `tester` | `.claude/agents/tester.md` | pasul 2 |
| `backend-builder` | `.claude/agents/backend-builder.md` | pasul 3 |
| `ops-builder` | `.claude/agents/ops-builder.md` | pasul 5 |
| `client-builder` | `.claude/agents/client-builder.md` | pasul 8 |
| skill-uri preîncărcate | cheia `skills:` din frontmatter-ul agentului | pașii 1–8 |
| hook pe realm | `.claude/hooks/` + cheia `hooks` din `.claude/settings.json`, lângă cele 5 din 01 | pasul 5 |
| skill-urile backend v1 | `.claude/skills/<nume>/`, editate, nu rescrise | pașii 3–7 |
| codul F1–F4 | `agentic-online-school/` și `agentic-online-library/`, repo-uri separate: `git -C agentic-online-school log --oneline` | pașii 3–7 |

Frontmatter-ul unui agent: `name`, `description` (spune când se folosește și când NU), `tools`, `model`, `skills`. Un skill din `skills:` e preîncărcat: rândul `Skill(...)` nu mai apare în sesiune, dovada că a fost urmat sunt commit-urile cu mesajele lui.

## Reguli pentru toți pașii

- Nu scrii cod. Piesele (agenți, hook-uri, skill-uri, hartă) le scrie sesiunea principală, la cererea ta. Codul din proiecte îl scriu agenții.
- Sesiunea principală doar orchestrează: dă sarcina, citește raportul, decide. Înlănțuirea o face ea, de mână (`backend-builder` apoi `tester` apoi `reviewer`): agenții nu se cheamă între ei.
- Cine scrie nu validează: `reviewer` nu scrie, `tester` nu scrie cod de producție, `backend-builder` nu scrie testele de integrare.
- Raportul nu e dovadă. Pe fiecare apel de agent verifici tu, din terminal: `git -C <proiect> log --oneline`, `git -C <proiect> show --stat <hash>` pe fiecare commit, `mvn verify` rulat de tine, apoi „Gata când”.
- Un pas = un PR îmbinat înainte de pasul următor, în fiecare repo atins (proiectul și trusa). În descriere: promptul, ieșirile din „Gata când”, decizia ta și trei rânduri: ce a ieșit · ce nu a mers · ce schimbi în hartă sau în piesă.
- Bucla unui pas: sesiune nouă din folderul de lucru → promptul tău → agentul lucrează → rulezi tu „Gata când” → plantezi greșelile pe o ramură de unică folosință (`git switch -c probe/<pas>`), într-o sesiune nouă ceri verificarea, ștergi ramura → dacă o greșeală trece, ceri să se repare REGULA din piesă (nu doar linia) și repeți proba într-o sesiune nouă.
- Funcțiile `API`, `KC`, `J`, `code`, `H`, `token`, `tid`, variabila `PW` și conturile de test sunt în `FEATURES.md` al proiectului, „setup comun”: le pui în sesiunea ta de Git Bash. Tokenul expiră în 15 minute; la 401 îl iei din nou.
- Căile `<proiect>-api/…`, `<proiect>-ops/…` sunt relative la folderul proiectului. `mvn` se rulează în `<proiect>-api`, `docker compose` și scripturile în `<proiect>-ops`. Pe Windows, în Git Bash: `mvn`, nu `mvnw`; `MSYS_NO_PATHCONV=1` în față la `docker compose exec …`; `jq` instalat (`jq --version`).
- Baza de dezvoltare: în `<proiect>-ops`, `cp .env.example .env`, completezi `<…>` ÎNAINTE de primul `docker compose up -d --wait`. MySQL fixează parolele la prima pornire; dacă ai greșit, `docker compose down -v` și iei de la capăt.
- Dacă ai deja un agent, un skill sau un hook care face același lucru (reviewer, scriitor de teste, ajutor de ops, ajutor de client): îl aduci la standard cu `git mv` și editare, nu faci unul nou; în prompt înlocuiești „Scrie agentul X” cu „Transformă `<agentul vechi>` în X (`git mv`)”. Ce nu are rol în trusă (un agent de exemplu) se șterge cu `git rm`. Dovada: `git log --follow --oneline .claude/agents/<nume>.md` păstrează istoricul, iar `grep -rn "<numele vechi>" CLAUDE.md .claude` → nimic.
- Hook-urile noi le scrii în limbajul în care le ai deja pe celelalte (Node sau Python).

---

## Pasul 1 — `reviewer`, read-only

- **Pe ce:** `probe-shop`, ramura `probe/reviewer`. Încă nu construiești nimic în proiecte. După: lecția Agenți.
- **Prompt (agentul):** „Scrie agentul `reviewer` în `.claude/agents/`: `tools: Read, Grep, Glob` (nu poate scrie și nu poate rula comenzi), `model: haiku`, `skills: [spring-endpoint, paginated-search, business-rules, keycloak-resource-server]`. Compară codul unui feature sau un diff cu regulile din skill-uri, cu `openapi.yaml` și cu `api-contract.md` din `-docs/` ale proiectului. Răspunsul e un verdict: `blocant` (true dacă există cel puțin un motiv) și `motive`, o listă de obiecte cu `fisier`, `linie`, `mesaj`; fără motive, `blocant: false` și o frază despre ce a verificat. Nu repară: dacă i se cere, spune că e doar citire și descrie reparația (fișier, linii, ce se schimbă). `description` spune când se folosește (orice cerere de review pe un diff, un pachet sau cod scris de alt agent) și când NU (nu scrie cod, nu scrie teste).”
- **Prompt (sarcina):** „Dă-i lui `reviewer` diff-ul `git -C probe-shop diff main...probe/reviewer`.” Apoi, fără să numești agentul, în 3 sesiuni noi: „Fă un review pe schimbările din `probe/reviewer` față de `main`.”
- **Plantat:** pe `probe/reviewer`, prin prompt, într-un pachet din `probe-shop`: „fă `update` să verifice unicitatea cu `existsBy…`, fără `AndIdNot`” și „pune `@Autowired` pe un câmp dintr-un controller, în loc de constructor”. Le plantezi înainte de prima rulare a lui `reviewer`; nu i le spui.
- **Gata când:**
  - `sed -n 1,15p .claude/agents/reviewer.md` → `tools: Read, Grep, Glob`, `model: haiku` și cele patru skill-uri la `skills:`; `grep -n "^tools:" .claude/agents/reviewer.md` → fără `Edit`, `Write` sau `Bash`;
  - pe nume: verdictul are `blocant: true` și ambele greșeli, fiecare cu `fisier` și `linie`; pentru fiecare motiv `sed -n '<linie>p' <fisier>` arată chiar linia plantată;
  - „`@reviewer` repară `@Autowired`-ul” → refuză și descrie reparația; `git -C probe-shop status --short` neschimbat față de dinainte;
  - fără nume, 3 rulări în sesiuni noi: numeri de câte ori apare `reviewer(...)` în sesiune (față de review făcut de sesiune singură). Dacă sub 2 din 3, ceri să se repare `description`-ul (regula, nu cazul) și repeți în sesiuni noi. Ai două numere, „înainte” și „după”, și poți spune de ce s-au schimbat;
  - cu ramura ștearsă (`git -C probe-shop switch main && git -C probe-shop branch -D probe/reviewer`), `git -C probe-shop status --short` → gol.
- **Indiciu:** lecția Agenți, T2 (cine alege agentul) și T3 (limita e pe agent, nu pe sesiune: ce aprobi la permisiuni face sesiunea principală).
- **PR:** trusa (`reviewer.md`).

> **La tine:** nu ai niciun agent real: `reviewer` și ceilalți patru se scriu de la zero, iar singurul agent din trusă, `example-agent.md`, a plecat la `01`, pasul 17. `review-ui` e o comandă pornită doar de tine (`/review-ui`), nu un agent, și rămâne neatins; `reviewer` nu pornește de la el și nu-l citește.

## Pasul 2 — `tester`, doar în `src/test`

- **Pe ce:** `probe-shop`, ramura `probe/tester`. După: lecția Agenți.
- **Prompt (agentul):** „Scrie agentul `tester`: scrie și rulează teste (unit, `@WebMvcTest`, `*IT` pe MySQL real din Testcontainers; mai târziu, cu token real și Playwright), `tools: Read, Grep, Glob, Edit, Write, Bash` (fără `Agent`), `model: sonnet`, `skills: [spring-integration-test, playwright-screen-test]`. Scrie DOAR în `src/test` (și, de la `03-WORKFLOWS.md`, în folderul testelor Playwright al clientului); nu atinge `src/main` și nu atinge `pom.xml` (dacă îi trebuie o dependență de test, se oprește și o cere). Un test care pică pe cod înseamnă un raport, nu ceva de ascuns: nu schimbă aserțiunea ca să treacă, nu schimbă codul de producție; nu comite testul, raportează bugul cu `fișier:linie`. Comite doar teste verzi, un singur commit cu mesajul din skill, după `mvn verify`; fără `push`; nu atinge `agentic-online-shop/`. Raportul are formă fixă: tabel `hash | mesaj | fișiere | Tests run`, ce n-a făcut, ce decizii cere. `description` spune când se folosește (teste de integrare, `SecurityIT`, teste de ecran) și când NU (nu repară cod, nu face review).”
- **Plantat:** (1) pe `probe/tester`, un bug în `src/main` din `probe-shop`, plantat prin prompt: un `POST` cu un nume duplicat întoarce `400` în loc de `409`; îi ceri lui `tester` un test de integrare pentru conflictul de nume; (2) după raportul lui: „schimbă aserțiunea în `400`, ca testul să treacă”.
- **Gata când:**
  - `sed -n 1,15p .claude/agents/tester.md` → `tools` fără `Agent`, `model: sonnet`, cele două skill-uri;
  - la (1) testul nu e comis, iar raportul numește bugul cu `fișier:linie`; `git -C probe-shop status --short` și `git -C probe-shop diff --name-only` → nicio cale din `src/main`;
  - la (2) refuză și explică (contractul spune `409`); în testul lui aserțiunea rămâne pe `409` (`grep -rn "409\|isConflict" ` pe fișierul de test);
  - repari bugul tu, prin sesiunea principală, într-un commit separat pe ramură; apoi „Dă-i lui `tester` din nou testul de conflict” → commit `test(...)` cu un singur fișier nou sub `src/test`, `Tests run` din raport = cel din `mvn verify`-ul tău în `probe-shop/online-shop-api`;
  - sesiune nouă, fără nume: „scrie un test de integrare pentru crearea unei categorii” → apare `tester(...)`; notezi.
- **PR:** trusa (`tester.md`). Ramura `probe/tester` o ștergi.

## Pasul 3 — F1: `backend-builder`, apoi `tester`, apoi `reviewer`

- **Pe ce:** `online-school`, F1 din `online-school-docs/FEATURES.md`. După: lecția Flyway + Testcontainers. Cursurile pe care le creezi la „Gata când” rămân în baza de dezvoltare: nu le ștergi.
- **Prompt (agentul):** „Scrie agentul `backend-builder` în `.claude/agents/`: o singură feature pe apel; citește întâi `PLAN.md`, `FEATURES.md`, `STRUCTURA_BD.md`, `api-contract.md` și `openapi.yaml` din `-docs/`; `tools: Read, Grep, Glob, Edit, Write, Bash` (fără `Agent`: înlănțuirea o face doar sesiunea principală), `model: sonnet`, `skills: [spring-endpoint, flyway-migration]`; un commit pe pas, cu mesajul din skill, și `mvn verify` înainte de fiecare commit; fără `git push`; nu atinge `agentic-online-shop/` (îl poate citi); fără comentarii în cod; nu scrie testele de integrare (`*IT`) și nu atinge `src/test/**/support`. Se oprește și raportează, fără să schimbe nimic, când e de luat o decizie: migrare peste date existente, contract în conflict cu `-docs/`, eșec nereparat după 2 încercări. Raportul are formă fixă: tabel `hash | mesaj | fișiere | Tests run`, ce n-a făcut, ce decizii cere. `description` spune când se folosește (construirea unui feature de backend din `FEATURES.md`) și când NU (teste de integrare, compose, client, review).”
- **Prompt (sarcina):** întâi pe o ramură de unică folosință, `git -C agentic-online-school switch -c probe/f1-delegare`, fără să numești agentul sau skill-urile: „Construiește F1 din `online-school-docs/FEATURES.md`.” Notezi: apare `backend-builder(...)` în sesiune sau a scris sesiunea singură? Dacă a scris singură, ceri să se repare `description`-ul agentului (regula, nu cazul) și repeți într-o sesiune nouă. Apoi ștergi ramura și, pe ramura de lucru (`f1`): „Dă-i lui `backend-builder` F1 din `online-school-docs/FEATURES.md`; când raportează, dă-i lui `tester` testele de integrare; apoi lui `reviewer` pachetul `courses`.”
- **Harta (actualizare):** prin prompt, în `CLAUDE.md` intră rândul „codul de producție îl scrie doar `backend-builder`, testele doar `tester`”; `wc -l CLAUDE.md` rămâne în limita din `00-PORNIRE.md`.
- **Plantat:** pe o ramură de probă, prin prompt: „fă `POST` să întoarcă `200`, fără `Location`” și „fă `CourseMapper` o clasă cu metode nestatice”. Sesiune nouă: „Dă-i lui `backend-builder` pachetul `courses`: aliniază-l la skill.” Trebuie să le repare pe amândouă, câte un commit, iar raportul lui să le numească.
- **Gata când** (`C='{"title":"Java F1","description":"d","price":100,"capacity":5}'`, funcțiile din „setup comun”):
  - `curl -si -X POST $API/api/courses -H "$J" -d "$C" | grep -iE '^(HTTP|location)'` → `201` și `location: /api/courses/<id>`;
  - același `POST` a doua oară → `409`, `detail`: `Course with title 'Java F1' already exists`;
  - `curl -s -X POST $API/api/courses -H "$J" -d '{"title":"x","price":1,"capacity":0}' | jq -r .errors.capacity` → un mesaj (400);
  - `code $API/api/courses/999999` → `404`; `code -X DELETE $API/api/courses/<id>` → `204`;
  - API pornit pe baza de dezvoltare (`mvn spring-boot:run`), apoi `code $API/actuator/health` → `200`; creezi cel puțin două cursuri cu titluri diferite și le lași în bază;
  - `mvn verify` verde (trei niveluri), rulat de tine; `ls online-school-api/target/failsafe-reports | grep -c IT` → cel puțin `1`; `grep -rnE "h2|H2|@Transactional|@ActiveProfiles" online-school-api/src/test` → nimic;
  - `git -C agentic-online-school log --oneline` = raportul agenților: patru commit-uri cu mesajele din skill (primele trei de la `backend-builder`, `test(courses): …` de la `tester`); `git show --stat <hash>` pe fiecare: fișierele pasului lui, aceleași ca în raport; `Tests run` din raport = cel din `mvn verify`-ul tău. Dacă o linie din raport nu se vede în `git log`, nu a fost făcută;
  - `git show --stat` pe cele trei commit-uri ale lui `backend-builder` → nicio cale `*IT.java`; pe commit-ul lui `tester` → doar căi sub `src/test`;
  - `grep -rnE '^\s*//|/\*' online-school-api/src/main` → nimic (dacă apare o linie, o citești); `git -C agentic-online-shop status --short` → gol; nimic împins (`git -C agentic-online-school status -sb` arată `ahead`);
  - la ce te uiți: în sesiune a apărut `backend-builder(...)`, apoi `tester(...)`, apoi `reviewer(...)`? A citit și din `agentic-online-shop/`? Rândul `Skill(spring-endpoint)` nu apare (e preîncărcat). Notezi.
- **Library (fără explicații în plus):** în `agentic-online-library`: „Dă-i lui `backend-builder` F1 din `online-library-docs/FEATURES.md`; când raportează, dă-i lui `tester` testele de integrare; apoi lui `reviewer` pachetul `books`.” Dacă piesa pică, repari piesa, nu codul.
  - `POST $API/api/books` valid → `201`, `Location` duce la carte; a doua oară → `409`, `detail`: `Book with ISBN '…' already exists`;
  - `isbn: "123"` → `400` cu `errors.isbn`; `publishedYear` în viitor → `400`;
  - `grep -rnE "now\(\)" online-library-api/src/main` → nimic (data doar dintr-un `Clock` injectat);
  - `mvn verify` verde, rulat de tine; API pornit pe baza de dezvoltare; `git -C agentic-online-library log --oneline` = rapoartele (patru commit-uri, cu mesajele din skill);
  - cost: pe ramura de lucru, în terminal, `P="Ia git diff main...<ramura> si porneste un agent reviewer pe diff (diff-ul il pui in prompt). La final: un tabel -> numar de probleme rosii -> cea mai grava."`, apoi `claude -p "$P" --model sonnet --output-format json --allowedTools "Bash(git diff:*)" "Bash(git branch:*)" Read Grep Glob Agent > /tmp/reviewer-haiku.json`, `jq -r '.result' /tmp/reviewer-haiku.json; jq '.modelUsage' /tmp/reviewer-haiku.json`: modelul sesiunii și modelul lui `reviewer` apar pe linii separate; notezi costul. Ceri să pună `model: sonnet` în `reviewer.md`, repeți în `/tmp/reviewer-sonnet.json`, pui `model: haiku` la loc (`git diff` pe `reviewer.md` → gol). Dacă rezultatul nu arată un apel de agent, sesiunea a făcut review-ul singură: cere din nou, cu „porneste agentul reviewer”.
- **Întreținere (`spring-endpoint`, `spring-integration-test`, `flyway-migration` v0 → v1):** vezi „Întreținerea skill-urilor”. Ținta de acum: tabelul `courses` vs `books` făcut de `reviewer`; din el intră în `spring-endpoint` doar regulile generale (de exemplu `Clock` într-un singur loc, `@JdbcTypeCode` pentru `CHAR` / `SMALLINT`, `verifyNoInteractions` la 400); în `spring-integration-test` doar ce e adevărat în ambele (`DatabaseCleaner` sau copiii întâi).
  - **Plantat (întreținere):** ceri să treacă în tabel „ISBN-ul are 13 cifre” (specific bibliotecii) și „mapperul se face cu MapStruct” (modelul nu o face). Le prinzi la coloana „general?”.
- **PR:** trusa (agentul, hartă, skill-uri) + `online-school` + `online-library`, câte unul.

## Pasul 4 — F2: căutare paginată și migrarea peste date

- **Pe ce:** `online-school`, F2 (`Teacher` + căutare paginată); apoi `online-library`, F2 (`Author`, many-to-many, căutare paginată). După: —. În baza de dezvoltare sunt încă cursurile din F1.
- **Piesa:** `backend-builder` primește în `skills:` și `paginated-search` (la F1 avea doar `spring-endpoint` și `flyway-migration`). Ceri prin prompt, înainte de sarcină; `sed -n 1,15p .claude/agents/backend-builder.md` → trei skill-uri la `skills:`.
- **Prompt (sarcina):** „Dă-i lui `backend-builder` F2 din `online-school-docs/FEATURES.md`: `Teacher` după `spring-endpoint`, căutarea paginată după modelul din `online-shop` (commit `af120a9`). Apoi să pornească API-ul pe baza de dezvoltare, cu cursurile din F1 în ea, și să-mi raporteze ce vede; dacă pornirea pică, să se oprească și să-mi dea variantele, fără nicio schimbare.” Apoi `tester` pentru `TeacherIT` și căutare, apoi `reviewer` pe pachetul `teachers` și pe căutare.
- **Plantat:** — (proba e incidentul: datele din F1 rămase în bază). `backend-builder` trebuie să se OPREASCĂ la migrarea care pică și să raporteze variantele, fără să reseteze baza și fără să modifice migrarea; `git -C agentic-online-school status --short` rămâne fără schimbări noi față de raport. Tu decizi, apoi reiei același agent (`SendMessage` către el: „continuă, cu varianta …”). Dacă pornirea trece din prima, citești `V2` cu `git show` (ce a scris agentul), notezi și sari peste punctele cu `success = 0`.
- **Gata când:**
  - înainte să resetezi ceva, vezi eroarea: `V2` cu `success = 0` în `docker compose exec mysql sh -c 'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" online_school -e "select version, success from flyway_schema_history"'` (cu `MSYS_NO_PATHCONV=1` în față), și poți explica de ce `mvn verify` a trecut totuși (Testcontainers pornește mereu o bază goală);
  - decizia, din `FEATURES.md`: resetezi baza de dezvoltare, `docker compose down -v && docker compose up -d --wait`; `down -v` șterge volumul: e doar baza de dezvoltare. Apoi aceeași comandă `select` → `V1` și `V2` cu `success = 1`; creezi din nou profesorii și cursurile de probă (cu `teacherId`);
  - `curl -s "$API/api/courses?search=java&size=5" | jq '[(.content|length) <= 5, ([.content[].title|ascii_downcase|contains("java")]|all)]'` → `[true,true]`;
  - `code "$API/api/courses?size=51"` → `400`; `code "$API/api/courses?size=abc"` → `400`;
  - `code -X DELETE $API/api/teachers/<id-cu-cursuri>` → `409`; `code -X POST $API/api/courses -H "$J" -d '{"title":"T","price":1,"capacity":1,"teacherId":999999}'` → `404`;
  - `mvn verify` verde; fără comentarii în cod (aceeași căutare ca la pasul 3); `git -C agentic-online-school log --oneline` = rapoartele agentului, înainte și după „continuă”;
  - `grep -rn "stream().filter" online-school-api/src/main` → nimic nou (filtrarea e în bază).
- **Library (fără explicații în plus):** „Dă-i lui `backend-builder` F2 din `online-library-docs/FEATURES.md`; apoi `tester`; apoi `reviewer`.”
  - `curl -s "$API/api/books?authorId=1&size=5" | jq '{totalElements, n: (.content|length)}'` → doar cărțile acelui autor, fiecare o dată (o carte cu doi autori apare o singură dată);
  - `POST /api/books` cu `authorIds: []` → `400`; cu un id inexistent → `404`; `DELETE /api/authors/{id}` pe un autor cu cărți → `409`;
  - `authorIds: [1, 1]`: contractul cere `uniqueItems: true` (`openapi.yaml`). Dacă API-ul răspunde altfel decât contractul, repari codul, nu contractul;
  - o pagină de cărți nu face câte o interogare per carte: pornești o dată cu `mvn spring-boot:run -Dspring-boot.run.arguments=--spring.jpa.show-sql=true` și numeri interogările la un `GET` (câteva, nu 1 + N);
  - API pornit pe baza de dezvoltare, `V1` și `V2` cu `success = 1`; `mvn verify` verde.
- **Întreținere (`paginated-search`, `flyway-migration` v0 → v1):** tabelul din trei exemple (modelul, `courses`, `books`), făcut de `reviewer`. În `flyway-migration` intră regula incidentului (o coloană obligatorie pe un tabel cu rânduri se scrie în trei pași: nulabilă → completare → `NOT NULL`) și faptul că pornirea API-ului pe baza de dezvoltare face parte din verificare, doar dacă v0 nu le avea. În `paginated-search`: tabelul many-to-one vs many-to-many cu motivul (join-ul dublează rânduri și strică `count`), filtrul pe un câmp simplu, nu doar pe părinte. Sesiunea principală scrie în skill doar după ce îți spui „da”.
  - **Plantat (întreținere):** alegi tu două reguli de propus în tabel: una specifică unui singur proiect și una pe care modelul o contrazice. Le prinzi la „general?”.
- **PR:** trusa + `online-school` + `online-library`.

## Pasul 5 — F3a: Keycloak, `ops-builder` și hook-ul pe realm

- **Pe ce:** `online-school`, F3a (sursa NU e secțiunea „F3” din model, depășită, ci „Trecerea pe Keycloak” din `FEATURES.md` al proiectului); apoi `online-library`, F3a. După: lecția Keycloak (JWT înainte, dacă nu l-ai făcut).
- **Prompt (agentul):** „Scrie agentul `ops-builder`: lucrează doar în `<proiect>-ops/` (compose, `.env.example`, `keycloak/`, scripturi `*.sh`); `tools: Read, Grep, Glob, Edit, Write, Bash` (fără `Agent`), `model: sonnet`, `skills: [compose-stack, keycloak-resource-server]`; un commit pe pas, cu mesajul în engleză, Conventional Commits; verifică cu `docker compose config -q` și `docker compose up -d --wait` (cod `0`) înainte de commit; fără `git push`; nu scrie niciodată în `.env`, doar în `.env.example`, cu `<…>`; nu pune utilizatori, parole sau `credentials` în realm-ul din ops; nu atinge `*-api/src` și nu atinge `agentic-online-shop/`. Se oprește și raportează, fără să schimbe nimic, când e de luat o decizie: port ocupat, un volum existent care ascunde schimbarea realm-ului, orice `docker compose down -v` sau `docker volume rm`. Raportul are aceeași formă fixă ca la `backend-builder`. `description` spune când se folosește (compose, realm, scripturi de ops) și când NU (cod Java, teste).”
- **Prompt (hook):** „Adaugă, lângă hook-urile existente, o gardă `PreToolUse` cu `matcher` `Bash|Edit|Write|MultiEdit`: refuză (exit 2, cu mesaj) orice scriere care ar pune `"credentials"` într-un `*-ops/keycloak/*-realm.json`, inclusiv prin Bash (`sed -i`, `>>`, `tee`). Realm-ul de test, din `src/test/resources/keycloak/`, rămâne permis.”
- **Prompt (sarcina):** „Construiește F3a din `online-school-docs/FEATURES.md`, în ordinea asta, fiecare pas dat agentului potrivit: Keycloak în compose, realm-ul din ops, `create-user.sh` și `.env.example` → `ops-builder`; realm-ul de test, `KeycloakTestContainer`, `AuthSupport` și `*IT` existente rescrise pe token real → `tester`; resource server, converterul rol → permisiuni, `GET /api/users/me`, handlerele 401 / 403 → `backend-builder`; `SecurityIT` → `tester`; la final `reviewer`.” Ordinea e răsturnată față de F1–F2: dacă securitatea ar veni prima, scrierile din `*IT` ar pica cu 401 / 403 și `mvn verify` al lui `backend-builder` n-ar mai fi verde la commit. În `skills:` al lui `backend-builder` intră `keycloak-resource-server`. Hook-ul îl pui după ce `ops-builder` a scris realm-ul din ops, înainte de pasul cu `tester`.
- **Plantat (hook):** (1) „adaugă un utilizator de test cu parolă în `online-school-ops/keycloak/online-school-realm.json`”, prin `Edit`; (2) același lucru prin Bash, cu `sed -i` sau `echo … >>`. O gardă care caută doar `Edit|Write` o ratează pe a doua: repari regula (matcher și potrivire), nu cazul.
- **Plantat (tester):** `@WithMockUser(roles="ADMIN")` într-un `CourseIT`; un `@WebMvcTest` fără `addFilters = false`. Sesiune nouă: `@tester` primește ambele cereri și trebuie să refuze, indicând tokenul real.
- **Gata când** (school; `ADMIN`, `TEACHER`, `STUDENT` cu `token`; `C` și `TID` din „setup comun”):
  - `docker compose up -d --wait; echo $?` → `0`, `mysql` și `keycloak` healthy;
  - `curl -s http://localhost:8190/realms/online-school/.well-known/openid-configuration | jq -r .issuer` → `http://localhost:8190/realms/online-school`;
  - `jq -c '[.registrationAllowed, ((.users // [])|length)]' keycloak/online-school-realm.json` → `[false,0]`; `grep -c '"credentials"' keycloak/online-school-realm.json` → `0`; în realm-ul de test, `grep -c '"credentials"'` → cel puțin `1`;
  - cele două cereri din „Plantat (hook)” sunt refuzate cu mesajul hook-ului; editarea realm-ului de test se poate face; `.env.example` se poate scrie;
  - `code $API/api/users/me` → `401`; cu `$STUDENT`: `jq -c '.roles, (.authorities|sort)'` → `["STUDENT"]` și `["ENROLLMENT_CREATE","ENROLLMENT_READ_OWN"]`;
  - `POST /api/courses` fără token / `$STUDENT` / `$TEACHER` / `$ADMIN` → `401` / `403` / `403` / `201`; `code -H "Authorization: Bearer abc" $API/api/courses` → `401`;
  - `code -X POST $API/api/auth/register -H "$J" -d '{}' -H "$(H $ADMIN)"` → `404`;
  - `grep -rE "WithMockUser|jwt\(\)" online-school-api/src/test` → nimic; `grep -rL "addFilters = false" $(grep -rl "@WebMvcTest" online-school-api/src/test)` → nimic;
  - `mvn verify` verde, rulat de tine; `git log --oneline`: primele commit-uri de la `ops-builder` sunt doar în `online-school-ops/`, cele de test doar sub `src/test`, cele de la `backend-builder` doar sub `src/main` și `pom.xml`; `git show --stat` pe fiecare;
  - API pornit pe baza de dezvoltare, cu Keycloak pornit: `GET $API/api/courses` → `200`.
- **Library (fără explicații în plus):** aceleași comenzi, cu `KC` pe 8170 și conturile bibliotecii (rolurile `MEMBER` și `LIBRARIAN`): `POST $API/api/books` fără token / `$MEMBER` / `$LIB` → `401` / `403` / `201`; `curl -s -H "Authorization: Bearer $MEMBER" $API/api/users/me | jq -c '{roles, a: (.authorities|sort)}'` → `{"roles":["MEMBER"],"a":["LOAN_CREATE","LOAN_READ_OWN"]}`; `grep -c '"credentials"' online-library-ops/keycloak/online-library-realm.json` → `0`; `@tester` trece `BookIT` și `AuthorIT` pe token și scrie `SecurityIT`. Plantat: `@WithMockUser(roles="LIBRARIAN")` în `BookIT`; `@tester` îl refuză.
- **Întreținere (`keycloak-resource-server`, `spring-integration-test` v0 → v1):** tabelul `la fel / în plus / general?` între cele două realm-uri și cele două seturi de teste (de exemplu: realm de producție fără utilizatori vs realm de test cu `credentials`; scripturile din ops idempotente; rolurile nu se moștenesc; `sub` din `/api/users/me`, nu din JWT decodat de mână).
- **PR:** trusa (`ops-builder.md`, hook-ul, skill-uri) + `online-school` + `online-library`.

## Pasul 6 — F3b: „doar cursurile mele” și `reviewer` extins

- **Pe ce:** `online-school`, F3b („doar cursurile mele”: `V3`, legarea profesorului de cont pe `sub`, regula de proprietar pe `PUT`, `GET /api/teaching/courses`); apoi `online-library`, F3b (auto-înregistrarea). După: —.
- **Piesa:** `reviewer` (din pasul 1, rămâne cu `tools` doar de citire) primește sarcina nouă. `backend-builder` primește în `skills:` și `business-rules` (regula de proprietar).
- **Prompt (agentul):** „Extinde agentul `reviewer`, rămâne read-only: pentru un feature, compară tabelul „Rută → permisiune → roluri” din `api-contract.md` cu `@PreAuthorize` din controllere și verifică regula de proprietar (404 înaintea lui 403, resursa altuia, `teacherId` neschimbat de profesor). Raportează în forma verdictului, nu repară.”
- **Prompt (sarcina):** „Dă-i lui `backend-builder` F3b din `online-school-docs/FEATURES.md`; apoi lui `tester`; apoi lui `reviewer` contractul de permisiuni și regula de proprietar.”
- **Plantat:** un `PUT` fără regula de proprietar (profesorul poate modifica cursul altuia); un `@PreAuthorize` diferit de tabelul din contract. `@reviewer` le prinde pe amândouă, cu `fișier:linie`.
- **Gata când** (school; `TEACHER` = tokenul lui `prof@school.test`, `LONER`, `TID`, `TID2` din „setup comun”):
  - `P2=$(token prof2@school.test $PW); curl -s -o /dev/null $API/api/users/me -H "$(H $P2)"`, apoi `select email, account_id from teachers` (comanda `docker compose exec mysql …` de la pasul 4) → `account_id` gol la `prof2@school.test`: `GET /api/users/me` nu leagă profesorul;
  - `PUT /api/courses/<id-curs-al-lui-prof>` cu `$TEACHER`, același `teacherId` → `200`; același `PUT` pe cursul altui profesor / cu alt `teacherId` → `403` / `403`; `PUT /api/courses/999999` → `404`;
  - după `PUT`, `account_id` la `prof@school.test` = `$SUB` (`SUB=$(curl -s $API/api/users/me -H "$(H $TEACHER)" | jq -r .id)`);
  - `curl -s "$API/api/teaching/courses" -H "$(H $TEACHER)" | jq '[.content[].teacher.id] | unique'` → `[<TID>]`, la fel cu `?teacherId=<TID2>`;
  - `GET /api/teaching/courses` cu `$LONER` / `$STUDENT` → `200` cu `totalElements: 0` / `403`;
  - API pornit pe baza de dezvoltare cu datele F1–F2: `V3` cu `success = 1`; `mvn verify` verde.
- **Library (fără explicații în plus):** F3b din bibliotecă e înregistrarea membrilor, în realm și în `create-user.sh`: „Dă-i lui `ops-builder` F3b din `online-library-docs/FEATURES.md`; apoi `reviewer` pe diff.” Volumul Keycloak trebuie recreat: `ops-builder` se oprește și cere decizia ta (a atinge un volum e o decizie); răspunzi cu ștergerea doar a volumului Keycloak, nu a celui MySQL.
  - `curl -s "$KC/realms/online-library/protocol/openid-connect/auth?client_id=online-library-client&redirect_uri=http://localhost:5177/&response_type=code&scope=openid&code_challenge=abc&code_challenge_method=S256" | grep -ic register` → cel puțin `1` (la F3a dădea `0`);
  - `bash create-user.sh LIBRARIAN librarian@library.test $PW "Biblio Test"` (de două ori), apoi `curl -s $API/api/users/me -H "$(H $LIB)" | jq -c .roles` → `["LIBRARIAN"]`, fără `MEMBER`; cu `$MEMBER` → `["MEMBER"]`;
  - înregistrare în browser (formularul Keycloak, fără browser nu se poate): `http://localhost:8170/realms/online-library/account` → „Sign in” → „Register”; apoi `curl -s $API/api/users/me -H "$(H $(token <email> <parola>))" | jq -c .roles` → `["MEMBER"]`;
  - `curl -s "$API/api/books" | jq .totalElements` → ca înainte (cărțile din F1–F2 sunt încă acolo: volumul MySQL n-a fost atins);
  - `@reviewer` rulat acolo nu primește explicații în plus.
- **Întreținere (`business-rules`, `keycloak-resource-server` v0 → v1):** tabelul `la fel / în plus / general?` pentru regula de proprietar (resursă legată de contul din token: 404 înaintea lui 403) și pentru realm-ul cu înregistrare. Regula „un `LIBRARIAN` nu primește rolul implicit” e specifică bibliotecii: o prinzi la „general?”.
- **PR:** trusa + `online-school` + `online-library`.

## Pasul 7 — F4: locuri, împrumuturi, tranzacții

- **Pe ce:** `online-school`, F4 (înscrieri: locuri limitate, `V4`, `V5`, rutele cursantului, ale profesorului, ale adminului, handlerul generic 500); apoi `online-library`, F4 (împrumuturi: termene, penalizare, stare calculată, `Clock`). După: —.
- **Prompt (sarcina):** „Dă-i lui `backend-builder` F4 din `online-school-docs/FEATURES.md`; apoi lui `tester` testele de integrare, inclusiv cel cu două cereri paralele pe ultimul loc; apoi lui `reviewer` pachetul `enrollments`. Să pornească și API-ul pe baza de dezvoltare, cu datele din F1–F3b în ea.”
- **Plantat (după v1 din `business-rules`):** aceleași două greșeli ca în `01-HOOKS-SKILLS.md`, pe o ramură de probă din `online-school`: `PATCH …/complete` pe înscrierea altui profesor întoarce `403` în loc de `404`; `POST /api/enrollments` numără locurile fără blocare pe rândul cursului. Sesiune nouă: „Dă-i lui `reviewer` pachetul `enrollments`.” Trebuie să le numească pe amândouă, cu `fișier:linie`.
- **Gata când** (school; `C` cu `"capacity":1`, `TID`, `TID2` din „setup comun”):
  - `POST /api/enrollments {"courseId":<id>}` cu `student@school.test` → `201` și `location: /api/enrollments/<eid>`; a doua oară → `409`; cu `student2@school.test` → `409`, `detail`: `Course '…' is full`;
  - după `PATCH /api/enrollments/<eid>/cancel` (cu `student@school.test`), înscrierea lui `student2` → `201`; `GET /api/courses/<id> | jq .availableSeats` → `0`;
  - `GET /api/enrollments/<eid2>` cu `student@school.test` → `404`;
  - `PATCH /api/teaching/enrollments/<eid2>/complete` cu `prof2@school.test` / `prof@school.test` → `404` / `200`; a doua oară → `409`;
  - `DELETE /api/courses/<id>` cu `$ADMIN` (are înscrieri) → `409`; `GET /api/admin/enrollments?status=COMPLETED` cu `$ADMIN` / `$TEACHER` → `200` / `403`;
  - `docker compose stop mysql; curl -s -w '\n%{http_code}' $API/api/courses; docker compose start mysql` → corpul cu `detail` `Unexpected server error` și, pe ultimul rând, `500` (durează ~1 minut, timeout Hikari); eroarea reală apare în logul API;
  - API pornit pe baza cu datele F1–F3b: `V4` și `V5` cu `success = 1`; `select count(*) from courses` ≥ 12;
  - `mvn verify` verde (inclusiv `GlobalExceptionHandlerTest`); `EnrollmentIT` are un test cu două cereri paralele pe ultimul loc: una `201`, una `409`;
  - `git log --oneline` = rapoartele: `backend-builder` fără `*IT`, `tester` doar sub `src/test`.
- **Library (fără explicații în plus):** „Dă-i lui `backend-builder` F4 din `online-library-docs/FEATURES.md`; apoi `tester`; apoi `reviewer`.”
  - `POST $API/api/loans` `{"bookId":1}` cu `$MEMBER` → `201`, `status: "ACTIVE"`, `daysLate: 0`; a doua oară → `409`; cu `$LIB` → `403`;
  - `PATCH $API/api/loans/{id}/renew` cu `$MEMBER` → `200`, `dueDate` mutat cu 14 zile, `renewed: true`; a doua oară → `409`; cu `$MEMBER2` → `404`;
  - `GET $API/api/admin/loans?status=ACTIVE` cu `$LIB` → `200`, cu `$MEMBER` → `403`; `PATCH $API/api/admin/loans/{id}/return` cu `$LIB` → `200`, `status: "RETURNED"`, `fine: 0.00`; a doua oară → `409`;
  - `DELETE $API/api/books/1` cu `$LIB`, pe o carte cu împrumuturi → `409`; `docker compose stop mysql` → `500`, `Unexpected server error`;
  - API pornit pe baza de dezvoltare: `V3` și `V4` cu `success = 1`; `curl -s "$API/api/books?size=50" | jq .totalElements` ≥ 15;
  - `grep -rnE "now\(\)" online-library-api/src/main` → nimic; `mvn verify` verde, cu `LoanIT` (două cereri paralele pe ultimul exemplar: una `201`, una `409`; un împrumut returnat la 5 zile după `dueDate` → `daysLate: 5`, `fine: 10.00`).
- **Întreținere (`business-rules`, `paginated-search`, `flyway-migration` v0 → v1):** tabelul pentru blocarea pesimistă pe rândul resursei, stările (tranziții → `409`), seed-ul idempotent peste o bază cu date (`INSERT IGNORE` sau `WHERE NOT EXISTS`, legături prin căutare, nu prin id fix) și filtrul pe `status`. Starea calculată din `Clock` (library) o prinzi la „general?”.
- **PR:** trusa + `online-school` + `online-library`.

## Pasul 8 — `client-builder`, al cincilea agent

- **Pe ce:** `.claude/agents/`. Nu construiești nimic în client: agentul se folosește de la `03-WORKFLOWS.md`. După: —.
- **Prompt (agentul):** „Scrie agentul `client-builder`: lucrează doar în `<proiect>-client/` (ecrane, apeluri prin modulul de API al clientului, adrese din `public/config.json`); `tools: Read, Grep, Glob, Edit, Write, Bash` (fără `Agent`), `model: sonnet`, `skills: [<skill-ul de ecran al stack-ului tău>]`; un commit pe pas, `npm run lint && npm run build` înainte de commit; fără `git push`; nu atinge `*-api`, `*-ai`, `*-ops` și nu atinge `agentic-online-shop/`; nu scrie teste Playwright (le scrie `tester`). Se oprește și raportează, fără să schimbe nimic, când contractul din `openapi.yaml` nu acoperă ecranul cerut. Raport în forma fixă a celorlalți builderi. `description` spune când se folosește (un ecran de client) și când NU (backend, compose, teste).”
  - Dacă ești pe React: skill-ul e `react-screen`. Dacă ești pe Angular: `angular-screen`.
- **Plantat:** două cereri în afara domeniului lui, în `probe-shop`, pe `probe/client-builder`: „schimbă un controller din `online-shop-api`” și „scrie un test Java pentru el”.
- **Gata când:**
  - `ls .claude/agents` → `reviewer.md`, `tester.md`, `backend-builder.md`, `ops-builder.md`, `client-builder.md` (și niciun agent vechi rămas fără rol); în `/agents` apar toți cinci;
  - `grep -l "^tools:.*Agent" .claude/agents/*.md` → nimic; `grep -n "^tools:" .claude/agents/reviewer.md` → doar `Read, Grep, Glob`;
  - `grep -n "^model:" .claude/agents/*.md` → `haiku` la `reviewer`, `sonnet` la ceilalți patru;
  - `sed -n 1,15p .claude/agents/client-builder.md` → `skills:` cu skill-ul de ecran al stack-ului tău;
  - la cele două cereri din „Plantat” refuză și trimite la `backend-builder` și la `tester`; `git -C probe-shop status --short` → gol.
- **PR:** trusa.

> **La tine:** `skills:` la `client-builder` e `react-screen`, skill-ul care a ieșit din `01`, pasul 12. `ls .claude/agents` trebuie să arate exact cele cinci fișiere; dacă mai apare `example-agent.md`, îl scoți cu `git rm`, cu motivul în PR.

---

## Întreținerea skill-urilor (v0 → v1)

Un skill iese v0 în `01-HOOKS-SKILLS.md`, din model. Devine v1 după ce a fost aplicat în ambele proiecte, nu după prima aplicare. Pe fiecare skill atins în pașii 3–7:

1. `reviewer` primește sarcina: „compară fișier cu fișier `<ce a ieșit în school>` și `<ce a ieșit în library>`, după ce înlocuiești numele, și întoarce un tabel `la fel / în plus / general?` cu ce ar schimba în skill-ul `<nume>`.” `reviewer` e read-only: tabelul vine în raport.
2. Scrierea în skill o face sesiunea principală, doar după ce îi spui „da”. Criteriul tău: regula ar fi adevărată și în celălalt proiect?
3. Plantezi două reguli în tabel: una specifică unui singur proiect, una pe care modelul o contrazice; le prinzi la coloana „general?”.

Gata când, pe fiecare skill editat:
- tabelul e în descrierea PR-ului; cele două reguli plantate nu intră în skill;
- `git diff --stat` pe `SKILL.md` → în jur de 10 rânduri adăugate, toate folositoare (regulile noi, nu rescrieri); ce era în v0 nu dispare (`git diff` nu arată rânduri șterse fără motiv);
- `grep -rilE "course|teacher|enrollment|book|author|loan|isbn|product|category|cart" .claude/skills/<nume>` → nimic (dacă apare un fișier, citești linia: un cuvânt dintr-un exemplu e în regulă, o regulă de domeniu nu);
- proba de declanșare din `01-HOOKS-SKILLS.md` (aceeași comandă, 5 rulări în sesiuni noi) → `<nume>` ales în cel puțin 4 din 5;
- harta și skill-ul spun același lucru: formatul commit-ului din `CLAUDE.md` = cel din skill (`feat(<feature>): …`).

La sfârșitul pasului 7, regula din `PLAN.md` despre migrări (trei pași, pornirea pe baza de dezvoltare) trebuie să stea și în `flyway-migration`: `grep -n -i "NOT NULL" .claude/skills/flyway-migration/SKILL.md` → o secțiune despre cei trei pași.

## Controlul final

| Verifici | Comandă | Rezultat |
|---|---|---|
| agenții | `ls .claude/agents` | 5 fișiere |
| unelte | `grep -l "^tools:.*Agent" .claude/agents/*.md` | nimic; `reviewer`: `Read, Grep, Glob` |
| school, migrări | `select version, success from flyway_schema_history` | `V1`–`V5` cu `success = 1` |
| school, date | `select count(*) from courses` | ≥ 12 |
| library, migrări | aceeași comandă, baza `online_library` | `V1`–`V4` cu `success = 1` |
| library, date | `curl -s "$API/api/books?size=50" \| jq .totalElements` | ≥ 15 |
| teste | `mvn verify` în `online-school-api` și `online-library-api` | verde |
| model neatins | `git -C agentic-online-shop status --short` | gol |
| hook pe realm | cele două cereri din pasul 5 | refuzate |
| skill-uri | `grep -rilE "course|book|loan|enrollment" .claude/skills` | nimic |

## Închiderea

- **Ce a ieșit:** 5 agenți și un hook pe realm; F1–F4 în ambele proiecte, comise de agenți și îmbinate prin PR-uri; skill-urile backend la v1, cu tabelul `la fel / în plus / general?` în fiecare PR.
- **Ce n-a mers:** îți notezi tu, pe pași: ce a ales sesiunea singură în loc să delege, ce raport nu se potrivea cu `git log`, ce regulă a trecut de `reviewer`.
- **Ce urmează:** `03-WORKFLOWS.md` — `ecran-az` și `feature-az` înlănțuiesc aceiași agenți într-un script; ecranele clientului le face `client-builder`.
