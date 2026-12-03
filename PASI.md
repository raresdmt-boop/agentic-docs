# Pașii

Regulile sunt în `README.md`. Aici: start, A și B (F1), F2. Restul vine pas cu pas.

Forma unui pas: **Nou aici** (cel mult un lucru) · **Prompt** (ținta; o spui cu cuvintele tale, în sesiune nouă, din folderul de lucru) · **Gata când** (comenzi rulate de tine, câte una) · **Ce s-a repetat?** (dacă da, scoți unealta) · **Proba uneltei** (se încarcă singură și prinde o greșeală plantată) · **Folosită în** (aceeași unealtă în celelalte aplicații).

Când „Nou aici” e o tehnologie, apar două rubrici: **Înțelege întâi** (agentul îți arată în model și îți explică; nu scrie cod) și **Dovada că ai înțeles** (comenzi rulate de tine și două fraze cu cuvintele tale, în PR). Nu aprobi cod pe care nu-l poți explica.

Fiecare pas = o ramură (`git switch -c`, înainte de prompt) + un PR în repo-ul atins. Agentul comite, tu împingi. În descrierea PR-ului: promptul, ieșirile „Gata când” lipite și trei rânduri: ce a ieșit · ce nu a mers (ce regulă a încălcat agentul, ce ai găsit tu și el nu) · ce schimbi. Îmbini abia după ce ieșirile sunt acolo.

În comenzi: `J='Content-Type: application/json'`.

---

## Start — harta și configurația

**Nou aici:** nimic. `CLAUDE.md` știi; acum e harta a patru proiecte.

**De mână, o dată:**

- în `C:\Users\<tu>\.claude\settings.json` adaugi `"attribution": { "commit": "", "pr": "" }` (dispar `Co-Authored-By` și „Generated with Claude Code”);
- `gh pr close 5` în trusă (`stop-tests` revine la F4); `git pull` în cele trei `agentic-online-*`; `probe-shop\` îl poți șterge.

**Prompt (configurația, în trusă):** „`.gitignore` devine listă albă: intră doar `.gitignore`, `.gitattributes`, `CLAUDE.md`, `README.md` și `.claude/`, fără `.claude/settings.local.json`. Adaugă `.gitattributes` cu `* text=auto eol=lf` și normalizează fișierele.”

**Prompt (harta, în trusă):** „Rescrie `CLAUDE.md` ca hartă a folderului de lucru, cel mult 60 de rânduri: `booking` = proiectul meu; `agentic-online-shop` = modelul, doar de citit; `agentic-online-school` și `agentic-online-library` = de construit; fiecare e repo separat. Porturile citite din `application.yaml` și compose; comenzile de test; commit-uri în engleză, Conventional Commits; fără comentarii în cod. Repo-ul se cheamă `agentic-toolkit`. Ce ține doar de `booking` iese de aici.”

**Prompt (în `booking`):** „Citește `booking/booking-api` și scrie `booking/CLAUDE.md` cu convențiile pe care le găsești în cod, nu cu ce ar fi mai bine: pachetele, forma serviciilor, DTO-urile, erorile, testele, comenzile, unde stau contractul și colecția Postman. Fiecare cu un fișier care există, ca exemplu. Nu schimba cod.”

**Gata când:**

1. `git status --short` în trusă → nu apare niciun proiect;
2. `git ls-files --eol | grep -c "i/crlf"` → `0`;
3. `wc -l CLAUDE.md` → cel mult 60; `grep -c "claude-config" CLAUDE.md` → `0`;
4. `git log -1 --format=%B | grep -ci "claude\|anthropic"` → `0`;
5. `booking/CLAUDE.md`: trei fișiere date ca exemplu arată ce spune harta. Trebuie să apară: servicii Command / Query cu interfață + `*Impl`, `XResponse.from(...)`, `ApiError`, `./mvnw`, fără Flyway.

Un PR în trusă, unul în `booking`. În `booking` toate ramurile pleacă din `feat/f1` (acolo e codul la zi) și PR-urile merg către ea.

---

## A — F1 în `booking`: rutele fără controller

Aici știi tot. Singurul lucru nou e unealta AI.

### A1 — prima rută, prin prompt

**Nou aici:** nimic.

**Prompt:** „Implementează `PUT /api/barbers/{id}/schedule` din `booking/booking-docs/openapi.yaml`. Convențiile sunt în `booking/CLAUDE.md`; ca exemplu de rută făcută cap-coadă ia `PATCH /api/barbers/{id}/deactivate`. Pașii: serviciul cu teste unit, controllerul cu `@WebMvcTest`, cererile în colecția Postman; un commit pe pas, cu `./mvnw test` verde. Fără push.”

**Gata când** (`booking` pornit pe 8082; pentru 200 folosești un frizer de test, nu frizerul 1: `PUT` înlocuiește toată săptămâna):

1. `./mvnw test` → verde, cu teste noi;
2. `curl -si -X PUT localhost:8082/api/barbers/<id>/schedule -H "$J" -d '[{"dayOfWeek":1,"startTime":"09:00","endTime":"17:00"}]'` → `200` și săptămâna nouă;
3. aceeași comandă cu `"startTime":"17:00","endTime":"09:00"` → `400` cu `ApiError`, nu `500`;
4. cu ziua 1 de două ori → `400`; pe `/api/barbers/999999/schedule` → `404`;
5. `git log --oneline` → un commit pe pas.

Dacă apare `Skill(spring-endpoint-e2e)`, notezi în PR: e skill-ul tău vechi; îl judecăm la A3.

### A2 — a doua rută

**Nou aici:** nimic.

**Prompt:** același, pentru `POST /api/barbers`. Scrie-l din nou, întreg.

**Gata când:**

1. `./mvnw test` → verde;
2. `curl -si -X POST localhost:8082/api/barbers -H "$J" -d '{"email":"test.frizer@example.com","firstName":"Test","lastName":"Frizer","phone":"0712345678"}'` → `201`; a doua oară → `409`;
3. aceeași comandă fără `phone` → `400`.

**Ce s-a repetat?** Promptul: aceiași pași, același exemplu, aceeași verificare. Asta e nevoia: A3.

### A3 — unealta: skill `spring-endpoint`

**Nou aici:** un skill scos din codul tău (două rute), nu scris din cap.

**Prompt:** „Compară cele două rute făcute (`PUT schedule`, `POST barbers`) și scoate skill-ul `spring-endpoint`: procesul pe pași, cu commit-ul fiecăruia, și verificarea de la final. Convențiile (pachete, forma serviciilor, erorile, comenzile) nu le fixezi în skill: le ia din `CLAUDE.md` al proiectului. Fără nume din `booking`. Am deja `spring-endpoint-e2e`: arată-mi ce păstrezi din fiecare și lasă unul singur, cu numele `spring-endpoint`.”

**Gata când** (în trusă):

1. `ls .claude/skills | grep spring-endpoint` → un singur rând;
2. `grep -ciE "barber|booking|appointment" .claude/skills/spring-endpoint/SKILL.md` → `0` (dacă nu, citești linia);
3. alegi trei reguli din skill și le găsești cu `grep -rn` în codul ambelor rute.

**Proba uneltei:** se încarcă singură la A4 (apare `Skill(spring-endpoint)` fără să-i spui numele). Greșeala plantată: în `booking`, pe `probe/a`, ceri „fă `PUT …/schedule` să întoarcă entitățile `BarberSchedule`, nu DTO-ul”. Sesiune nouă: „verifică rutele de program față de skill-ul spring-endpoint”. Trebuie s-o numească; dacă nu, ceri regula în skill și repeți. Ștergi ramura.

**Folosită în:** restul rutelor din `booking` (A4), apoi `school` și `library` (B). E gata abia după toate trei.

### A4 — Folosită în `booking`: restul rutelor F1

**Nou aici:** nimic.

**Prompt**, câte unul pe grup, un rând: „Implementează `<rutele>` din `booking/booking-docs/openapi.yaml`.” Fără pași, fără exemplu: vin din skill.

| Rute | Gata când |
|---|---|
| `PUT /api/barbers/{id}` | `200`; frizer inexistent → `404` |
| `POST`, `PUT` pe `/api/barbers/{barberId}/procedures` | `201`; același nume la același frizer → `409`; `"durationMinutes":0` → `400`; procedura altui frizer → `404` |
| time-off: `POST`, `GET`, `DELETE` | `201`; sfârșit înaintea începutului → `400`; peste o programare ne-anulată → `409`; `DELETE` → `204` |

La fiecare grup: `./mvnw test` verde și colecția Postman rulată de două ori la rând, fără nicio cerere roșie. La final: toate „Gata când” de la F1 din `PLAN.pdf`, rulate de tine.

---

## B — aceeași unealtă în `agentic-online-school` și `agentic-online-library`

Unealta o știi. Nou e tehnologia, câte una pe pas. Codul iese în stilul modelului, nu al tău: convențiile vin din proiect.

### B1 — F1 `Course` în `school`, până la controller

**Nou aici:** Flyway (schema bazei stă în migrări).

**De mână:** Docker Desktop pornit; în `online-school-ops`, `cp .env.example .env`, pui parola în locul lui `<parola-root>`, abia apoi `docker compose up -d --wait` (MySQL pe 3307).

**Înțelege întâi:** „Arată-mi în model cum e făcută schema: `git show dba80c1` în `agentic-online-shop`. Explică-mi pe scurt, pe fișierele de acolo: ce e o migrare, cine o rulează și când, ce face `ddl-auto: validate`. Nu scrie cod.”

**Prompt:** „Construiește F1 din `agentic-online-school/online-school-docs/FEATURES.md`, fără testele de integrare. Skill-ul meu nu are pasul de migrare: ia-l din model (`git show dba80c1`) și spune-mi la final ce a lipsit din skill.”

**Gata când** (în `online-school-api`):

1. `mvn verify` → `BUILD SUCCESS`; apoi `mvn spring-boot:run` în alt terminal (8090);
2. `curl -si -X POST localhost:8090/api/courses -H "$J" -d '{"title":"Java F1","description":"d","price":100,"capacity":5}'` → `201` și `Location`; a doua oară → `409`;
3. aceeași comandă cu `"capacity":0` și alt titlu → `400`, cu `errors.capacity`;
4. `curl -s -o /dev/null -w '%{http_code}\n' localhost:8090/api/courses/999999` → `404`;
5. `grep -rn "ApiError" src/main` → nimic (aici erorile sunt `ProblemDetail`, ca în model).

**Dovada că ai înțeles:**

- din clientul tău SQL, pe `localhost:3307`: `select version, success from flyway_schema_history` → `1`, `1`. Explici ce e tabelul ăsta;
- adaugi de mână un spațiu în `V1__create_courses.sql` și repornești API-ul → nu pornește, `checksum mismatch`. `git restore` pe fișier → pornește. De asta ai hook-ul `guard-migrations`;
- în PR, două fraze: de ce aici e `ddl-auto: validate`, iar în `booking` e `update`.

**Întreținere (PR în trusă):** pasul de migrare intră în `spring-endpoint` ca proces general (doar când proiectul are Flyway). Convențiile proiectelor cursului stau în harta trusei, nu în skill.

Cursul „Java F1” rămâne în bază; îl folosești la F2.

### B2 — testele de integrare pentru `Course`

**Nou aici:** Testcontainers (testul își pornește singur baza).

**Înțelege întâi:** „Arată-mi `git show 382220a` din model și explică-mi pe scurt: ce pornește testul, pe ce bază rulează, de ce se numește `*IT` și ce comandă îl rulează. Nu scrie cod.”

**Prompt:** „Adaugă testele de integrare pentru `courses`, ca în model (`382220a`). Spune-mi ce a lipsit din skill.”

**Gata când:** `mvn verify` → `BUILD SUCCESS`, cu `CourseIT` în listă; `git log --oneline` → `test(courses): …`.

**Dovada că ai înțeles:**

- în timp ce rulează `mvn verify`, în alt terminal `docker ps` → apare un al doilea MySQL, pe alt port decât 3307. Explici cine l-a pornit;
- `mvn test`, apoi `mvn verify`: compari `Tests run`. Explici de ce `CourseIT` rulează doar la a doua;
- în PR: testul vede cursul „Java F1” din baza ta? De ce?

**Întreținere:** pasul `*IT` intră în skill, la fel (doar când proiectul are Testcontainers).

### B3 — F1 `Book` în `library`

**Nou aici:** nimic. Aici se vede dacă unealta e generală.

**Prompt:** „Construiește F1 din `agentic-online-library/online-library-docs/FEATURES.md`.” Atât. Ce trebuie explicat în plus lipsește din skill: îl completezi, nu lungești promptul.

**Gata când** (în `online-library-api`, după `.env` și `docker compose up -d --wait`):

1. `mvn verify` → `BUILD SUCCESS`;
2. `curl -si -X POST localhost:8070/api/books -H "$J" -d '{"isbn":"9780134685991","title":"Effective Java","publishedYear":2018,"totalCopies":3}'` → `201`; a doua oară → `409`;
3. aceeași comandă cu `"isbn":"123"` → `400`, cu `errors.isbn`; cu `"publishedYear":2999` → `400`;
4. `git log --oneline` → patru commit-uri cu mesajele din skill: dovada că l-a urmat.

**Ce s-a repetat?** În PR: ce a ieșit la fel în `booking`, `courses` și `books` (rămâne în skill) și ce a fost diferit, cu sursa.

---

## F2 — cine verifică, apoi căutarea paginată

### F2.1 — unealta: subagent `reviewer`, scos din `booking`

**Nou aici:** subagent (unealtă AI). Tehnologie nouă: niciuna.

**Ce s-a repetat?** Rutele din A le-a verificat agentul care le-a scris. Iar greșeala care revine la tine e regula verificată pe o rută și uitată pe alta.

**Înțelege întâi:** „Explică-mi pe scurt ce e un subagent, cu ce diferă de un skill și unde stă fișierul lui. Nu scrie nimic.”

**Prompt:** „Scrie agentul `reviewer` în `.claude/agents/`, doar de citit (`tools: Read, Grep, Glob`): primește un grup de rute, le compară cu contractul proiectului și cu `CLAUDE.md`-ul lui și caută fiecare regulă pe TOATE rutele care o cer. Raportează cu `fișier:linie`; nu repară. `description` spune când se folosește.”

**Gata când:**

1. `grep -n "tools" .claude/agents/reviewer.md` → fără `Edit`, `Write`, `Bash`. Explici în PR de ce;
2. „Dă-i lui `reviewer` rutele de programări din `booking`.” → în sesiune apare `reviewer(...)`, raportul are `fișier:linie`;
3. `git -C booking status --short` → gol;
4. o constatare din raport o verifici tu cu `curl`: raportul nu e dovadă. Dacă e reală, o repari prin prompt, în alt PR.

**Proba uneltei:** în `booking`, pe `probe/f2`, ceri „la `PUT /api/appointments/{id}` nu mai verifica dacă frizerul lucrează la ora nouă”. Sesiune nouă: „verifică rutele de programări față de contract”, fără numele agentului. Trebuie să pornească singur și s-o numească: regula e la `POST`, lipsește la `PUT`. Ștergi ramura.

**Folosit în:** „Dă-i lui `reviewer` pachetul `courses` din `agentic-online-school`.”, apoi la fel `books` din `library`. Gata când, în fiecare: raport cu `fișier:linie` față de `openapi.yaml`-ul acelui proiect, `git status --short` gol, o constatare verificată de tine. De acum fiecare PR are raportul lui.

### F2.2 — F2 în `school`: `Teacher` + căutare paginată

**Nou aici:** paginare și filtre făcute în bază.

**Înțelege întâi:** „Arată-mi în model căutarea paginată (`git show af120a9`) și explică-mi pe scurt: ce primește cererea, unde se face filtrarea, ce întoarce. Nu scrie cod.”

**Prompt:** „Construiește F2 din `agentic-online-school/online-school-docs/FEATURES.md`; căutarea paginată ca în model (`af120a9`). La final pornește API-ul pe baza de dezvoltare, cu cursul din F1 în ea, și spune-mi ce vezi. Dacă nu pornește, te oprești și îmi dai variantele; nu resetezi baza și nu schimbi migrarea. Apoi dă-i lui `reviewer` ce ai făcut.”

**Ce o să vezi:** `mvn verify` e verde, dar API-ul NU pornește. Decizia e în `FEATURES.md`: `docker compose down -v`, apoi `docker compose up -d --wait`.

**Gata când** (după resetare creezi un profesor, `POST /api/teachers` cu `{"fullName":"Ana Pop","email":"ana@school.test"}`, și două cursuri cu „Java” în titlu și `"teacherId":<id>`):

1. `mvn verify` → `BUILD SUCCESS`; `curl -s -o /dev/null -w '%{http_code}\n' localhost:8090/actuator/health` → `200`;
2. `curl -s "localhost:8090/api/courses?search=java&size=1"` → un curs în `content`, `totalElements` = 2;
3. `curl -s -o /dev/null -w '%{http_code}\n' "localhost:8090/api/courses?size=51"` → `400`;
4. `curl -s -o /dev/null -w '%{http_code}\n' -X DELETE localhost:8090/api/teachers/<id-cu-cursuri>` → `409`.

**Dovada că ai înțeles:**

- înainte de resetare: `select version, success from flyway_schema_history` → `2` cu `success = 0`. În PR, două fraze: de ce testele au trecut și API-ul n-a pornit;
- pornești cu `mvn spring-boot:run -Dspring-boot.run.arguments=--spring.jpa.show-sql=true` și faci cererea de la 2 → în log un `select … limit` și un `select count`. Explici ce s-ar întâmpla cu 100 000 de cursuri dacă filtrarea ar fi în Java.

**Întreținere:** în `spring-endpoint` intră regula „pornirea API-ului pe baza de dezvoltare face parte din «gata»”.

### F2.3 — unealta: skill `paginated-search`, scos din `school`, folosit în `library`

**Nou aici:** în `library`, relația many-to-many (o carte are mai mulți autori). Skill-ul nu e nou ca unealtă.

**Ce s-a repetat?** Căutarea e scrisă a doua oară (model, `courses`) și vine a treia în `library`. Aici `school` e sursa: contractul din `booking` nu are liste paginate.

**Prompt (skill-ul, PR în trusă):** „Compară căutarea paginată din model (`af120a9`) cu cea din `courses` și scoate skill-ul `paginated-search`, cu șabloane scurte: cererea cu valori implicite și maxim pe `size`, filtrele în bază, răspunsul paginat, 400 la parametri greșiți. Fără cuvinte din domeniu.” Gata când: `grep -ciE "course|teacher|product" .claude/skills/paginated-search/SKILL.md` → `0`.

**Proba uneltei:** în `school`, pe `probe/search`, ceri „fă filtrarea după `search` în Java, cu `stream().filter`”. Sesiune nouă: „verifică căutarea din `courses`” → o numește. Ștergi ramura.

**Înțelege întâi (many-to-many):** „Explică-mi pe `STRUCTURA_BD.md` din `agentic-online-library` ce e `book_authors` și de ce o carte cu doi autori ar putea apărea de două ori într-o listă. Nu scrie cod.”

**Folosită în `library` — prompt:** „Construiește F2 din `agentic-online-library/online-library-docs/FEATURES.md`, apoi dă-i lui `reviewer` ce ai făcut.” Atât.

**Gata când** (creezi doi autori și o carte cu amândoi):

1. `mvn verify` → `BUILD SUCCESS`; `localhost:8070/actuator/health` → `200`;
2. `curl -s "localhost:8070/api/books?authorId=<id>&size=5"` → cartea o singură dată, cu ambii autori în `authors`;
3. `POST /api/books` cu `"authorIds":[]` → `400`; cu `"authorIds":[999999]` → `404`;
4. în sesiune a apărut `Skill(paginated-search)`, fără să-i spui numele.

**Dovada că ai înțeles:** `select * from book_authors` (pe `localhost:3308`) → două rânduri pentru carte; lista o arată o dată. În PR, o frază: de ce. Ce a lipsit din skill pentru many-to-many intră în el.

**Folosită în `booking`: nu încă.** `grep -n "page\|size" booking/booking-docs/openapi.yaml` → nimic. Revine când contractul tău primește o listă paginată; nu adaugi una doar ca să folosești skill-ul.

---

## Ce urmează

După F2 continui cu `PASI-2.md` (baza cu istoric, conturile), apoi `PASI-3.md` (hook-uri, workflow, F4), `PASI-4.md` (clientul), `PASI-5.md` (CI, compose, plugin) și `PASI-6.md` (metrici, MCP, RAG). Tabelul traseului e în `README.md`.
