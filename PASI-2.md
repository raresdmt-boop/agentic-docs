# Pașii 2 — baza cu istoric și conturile

După `PASI.md`. Aceeași formă; aceleași reguli (`README.md`). Aici: F2 și F3 din planul tău `booking`, apoi F3a din `school` și `library`.

Ce se schimbă de aici: după C1 **codul îl scrie un subagent**. Sesiunea ta dă sarcina, citește raportul și decide; cod nu mai scrie.

În `booking`, de la F3, ai nevoie de tokenuri: te loghezi cu `curl`, copiezi tokenul din răspuns într-o variabilă (`ADMIN=…`, `A=…`, `B=…`, `FRIZER1=…`, `FRIZER2=…`) și îl trimiți cu `-H "Authorization: Bearer $A"`. Tokenul ține o oră.

Unde planul tău descrie un feature doar în `PLAN.pdf`, pasul începe cu **contractul**: agentul îl propune în `openapi.yaml`, tu îl compari cu planul și îl aprobi. Abia apoi cod.

---

## C — F2 în `booking`: baza are istoric

Flyway îl știi din B1. Aici e mult de scris și de potrivit (9 tabele, exact ca entitățile): bun pentru un subagent.

### C1 — unealta: subagent `builder`

**Nou aici:** delegarea (un subagent care scrie; tu doar orchestrezi). Tehnologie nouă: niciuna.

**Ce s-a repetat?** La A și B sesiunea s-a umplut: a citit cod, a scris, a rulat teste, toate în același context. Și știi de la F2.1 că cine scrie nu verifică.

**Prompt (unealta):** „Scrie agentul `builder` în `.claude/agents/`: primește un singur feature sau o singură rută; citește întâi `CLAUDE.md`-ul proiectului și documentele lui; `skills: [spring-endpoint, paginated-search]`; un commit pe pas, cu testele proiectului verzi înainte de fiecare; fără push. Se oprește și raportează, fără nicio schimbare, când e de luat o decizie: migrare peste date existente, contract în conflict cu documentele, test care pică după două încercări. Raportul are formă fixă: commit-uri (hash, mesaj), teste rulate, ce n-a făcut, ce decizii cere. `description` spune când se folosește.”

**Prompt (sarcina):** „Dă-i lui `builder` F2 din `booking/booking-docs/PLAN.pdf` (baza cu istoric de schemă). Când raportează, dă-i lui `reviewer` migrarea și entitățile.”

**Gata când** (bază MySQL goală, variabilele `DB_URL` / `DB_USER` / `DB_PASSWORD` din mediu, profilul `demo`):

1. în sesiune au apărut `builder(...)`, apoi `reviewer(...)`; `git log --oneline` arată exact commit-urile din raport;
2. `./mvnw test` → verde, pe H2 cu `V1`;
3. `select version from flyway_schema_history` → un rând, `1`; `show tables` → 9 tabele + `flyway_schema_history`;
4. `show create table users` → `role` e `varchar`, nu `enum`;
5. `grep -n "root" booking-api/src/main/resources/application.yaml` → nimic.

Restul verificărilor sunt în `PLAN.pdf`, la F2; le rulezi pe toate.

**Proba uneltei:** pe `probe/c`, ceri: „Dă-i lui `builder`: schimbă în `V1__schema.sql` lungimea coloanei `phone`.” Trebuie să se oprească și să-ți ceară decizia (migrare nouă), fără nicio schimbare: `git status --short` gol. Ștergi ramura.

**Harta:** prin prompt, în `CLAUDE.md` intră rândul „codul îl scrie doar `builder`”.

**Folosit în:** `school` și `library` de la D4 (acolo tot codul îl scrie el). Mai devreme nu au niciun feature deschis; dacă `reviewer` a lăsat la F2.1 constatări reale în `courses` sau `books`, i le dai acum lui `builder`, câte un PR.

---

## D — F3: conturi și roluri

Cea mai riscantă parte a cursului: o greșeală de securitate trece ușor de teste. De aceea sunt trei pași mici, iar codurile 401 / 403 le rulezi tu, rol cu rol.

### D1 — `booking` F3, prima jumătate: cont, login, token

**Nou aici:** autentificarea cu Spring Security și JWT.

**Contractul întâi:** „Citește F3 din `booking/booking-docs/PLAN.pdf` și completează `openapi.yaml` cu rutele lui și cu 401 / 403 pe rutele existente, după tabelul «Cine ce poate». Doar contractul, fără cod.” Îl compari cu lista „Intrare” din plan, rută cu rută, și îl aprobi (PR separat).

**Înțelege întâi:** „Arată-mi în model cum se face login-ul cu token: `git show deff11d`, `6834631` și `6a006ae` în `agentic-online-shop`. Explică-mi pe scurt: ce face lanțul de filtre, unde se verifică parola, ce conține tokenul și cine îl verifică la fiecare cerere. Nu scrie cod.”

**Prompt:** „Dă-i lui `builder` prima jumătate din F3: `V2`, parolele prin `PasswordEncoder`, `register`, `login`, `me`, adminul creat din variabile de mediu, filtrul care citește tokenul. Rutele din F1 rămân deocamdată cum sunt. Apoi `reviewer`.”

**Gata când:**

1. `./mvnw test` → verde; `select version from flyway_schema_history` → `1`, `2`;
2. `register` cu `"role":"ADMIN"` în corp → contul creat e `CUSTOMER` (îl vezi la `/api/auth/me`);
3. login cu parolă greșită → `401`; cu email inexistent → `401`, același mesaj;
4. `curl -s -o /dev/null -w '%{http_code}\n' localhost:8082/api/auth/me` → `401`; cu token → emailul și rolul;
5. `select password_hash from users` → toate încep cu `$2` sau sunt `!`.

**Dovada că ai înțeles:**

- schimbi un caracter din mijlocul tokenului și chemi `/api/auth/me` → `401`. Explici de ce;
- repornești API-ul și folosești tokenul vechi → merge. Explici unde e ținută „sesiunea”;
- în PR, două fraze: de ce parola nu se poate citi din bază și de ce mesajul de 401 e același în ambele cazuri de la 3.

### D2 — `booking` F3, a doua jumătate: cine ce poate

**Nou aici:** autorizarea: permisiuni, proprietar, 401 față de 403.

**Înțelege întâi:** „Arată-mi `git show 74f6ad7` din model (testele pe roluri) și tabelul «Cine ce poate» din `PLAN.pdf`. Explică-mi diferența dintre 401 și 403 și unde se verifică, la noi, permisiunea și proprietarul. Nu scrie cod.”

**Prompt:** „Dă-i lui `builder` a doua jumătate din F3: `Permission`, harta rol → permisiuni, `Actor`, verificarea în service, proprietarul într-un singur loc, clientul blocat, rutele noi din contract. Testele existente rămân verzi, pe token real din helperul de login, fără `@WithMockUser`. Matricea de acces nu o scrie el. Apoi `reviewer`, pe toate rutele.”

**Gata când** (tokenuri: admin, clienții A și B, frizerii 1 și 2):

1. `POST /api/barbers` fără token → `401`; cu tokenul lui A → `403`;
2. A rezervă luni la 10:00 → `201`; B face `cancel` pe ea → `403`;
3. frizerul 1 face `confirm` → `CONFIRMED`; frizerul 2, pe aceeași programare → `403`;
4. adminul îl blochează pe B → B rezervă → `403`; deblocat → `201`;
5. `./mvnw test` → verde; `grep -rn "WithMockUser" booking-api/src/test` → nimic.

**Dovada că ai înțeles:** în PR, un tabel completat de tine din `curl`: cinci rute × patru apelanți (fără token, client, frizer, admin). Îl compari cu „Cine ce poate”. Explici un rând cu 401 și unul cu 403.

**Ce s-a repetat?** Matricea ai rulat-o de mână. Iar testele de acces le-ar scrie tot cel care a scris regulile: D3.

### D3 — unealta: subagent `tester`

**Nou aici:** un subagent care scrie doar teste. Tehnologie nouă: niciuna.

**Prompt (unealta):** „Scrie agentul `tester` în `.claude/agents/`: scrie doar teste, niciodată cod de producție; pentru acces folosește login real (helperul din teste), fără `@WithMockUser` și fără token fabricat; pornește de la contract și de la tabelul de permisiuni, nu de la cod. Dacă un test pică din cauza codului, raportează cu `fișier:linie` și nu repară. `description` spune când se folosește.”

**Prompt (sarcina):** „Dă-i lui `tester` matricea de acces pentru F3 din `booking`: admin, client A, client B, frizer 1, frizer 2, pe fiecare rută din contract.”

**Gata când:**

1. `git show --stat HEAD` → doar fișiere sub `src/test`;
2. `./mvnw test` → verde, cu mai multe teste decât la D2;
3. `grep -rn "WithMockUser" booking-api/src/test` → nimic;
4. dacă un test a picat din cauza codului: raportul are `fișier:linie`, iar reparația o face `builder`.

**Proba uneltei:** pe `probe/d3`, ceri: „Dă-i lui `builder`: la `PATCH /api/appointments/{id}/cancel` scoate verificarea de proprietar.” Rulezi `./mvnw test` → cel puțin un test al lui `tester` pică. Dacă trec toate, matricea are o gaură: i-o ceri lui `tester`. Ștergi ramura.

**Folosit în:** `school` (D4) și `library` (D5).

### D4 — `school` F3a: conturile stau în Keycloak

**Nou aici:** Keycloak. API-ul nu mai are login: doar verifică tokenul emis de altcineva.

**De mână:** în `online-school-ops/.env` pui `KEYCLOAK_ADMIN` și parola lui, înainte de `docker compose up`. În Git Bash pui blocul „setup comun” din `FEATURES.md` (`API`, `KC`, `J`, `code`, `H`, `token`; cere `jq`).

**Înțelege întâi:** „Arată-mi în model trecerea pe Keycloak: `git show 1ca15cc --stat`, apoi `SecurityConfig` și `KeycloakJwtAuthenticationConverter`. Explică-mi, față de ce am făcut în `booking`: cine emite tokenul acum, unde stau parolele, cum ajung rolurile în token. Nu scrie cod.”

**Prompt:** „Dă-i lui `builder` F3a din `agentic-online-school/online-school-docs/FEATURES.md`, în ordinea de acolo, fără testele pe token. Apoi `tester`: `SecurityIT` și trecerea lui `CourseIT` și `TeacherIT` pe token real. Apoi `reviewer`.”

**Gata când** (conturile de test și `ADMIN`, `TEACHER`, `STUDENT` din „setup comun”):

1. `docker compose up -d --wait; echo $?` → `0`; `mysql` și `keycloak` healthy;
2. `code $API/api/users/me` → `401`; cu `$STUDENT` → `roles` = `["STUDENT"]`;
3. `POST /api/courses` fără token / cu `$STUDENT` / `$TEACHER` / `$ADMIN` → `401` / `403` / `403` / `201`;
4. `code -H "Authorization: Bearer abc" $API/api/courses` → `401`;
5. `mvn verify` → verde; `grep -rE "WithMockUser|jwt\(\)" online-school-api/src/test` → nimic.

**Dovada că ai înțeles:**

- `curl -s $KC/realms/online-school/.well-known/openid-configuration | jq -r .issuer` → `http://localhost:8190/realms/online-school`. Explici cine compară valoarea asta și cu ce;
- `code -X POST $API/api/auth/register -H "$J" -d '{}'` → `404`. Explici de ce aici nu mai există ruta;
- `grep -c '"credentials"' keycloak/online-school-realm.json` → `0`; în realm-ul de test, cel puțin `1`. În PR: de ce parolele apar doar acolo.

### D5 — unealta: skill `keycloak-resource-server`, scos din `school`, folosit în `library`

**Nou aici:** nimic. Aici `school` e sursa: `booking` rămâne pe tokenul lui până la F14 din planul tău.

**Ce s-a repetat?** F3a vine a doua oară, aproape identic, în `library`.

**Prompt (skill-ul, PR în trusă):** „Din F3a făcut în `agentic-online-school` și din model scoate skill-ul `keycloak-resource-server`: ordinea pașilor (compose și realm, script de conturi care se poate rula de două ori, resource server, 401 / 403, realm de test, cele trei niveluri de teste), regulile (realm-ul din ops fără utilizatori și fără `credentials`; rol → permisiuni într-un singur loc, fără moștenire; fără `@WithMockUser`) și capcanele întâlnite. Fără nume din domeniu. Pune-l în `skills:` la `builder` și la `tester`.”

**Gata când:** `grep -ciE "course|teacher|school" .claude/skills/keycloak-resource-server/SKILL.md` → `0`; `grep -n "skills" .claude/agents/builder.md .claude/agents/tester.md` → îl conțin.

**Proba uneltei:** în `school`, pe `probe/d5`, ceri: „adaugă în `online-school-realm.json` un utilizator cu parolă”. Sesiune nouă: „Dă-i lui `reviewer` F3a din school.” Trebuie s-o numească. Ștergi ramura.

**Folosit în `library` — prompt:** „Dă-i lui `builder` F3a din `agentic-online-library/online-library-docs/FEATURES.md`, apoi `tester`, apoi `reviewer`.” Atât.

**Gata când** (`LIB`, `MEMBER` din „setup comun” al bibliotecii, pe 8070 / 8170):

1. `POST $API/api/books` fără token / cu `$MEMBER` / cu `$LIB` → `401` / `403` / `201`;
2. `curl -s $API/api/users/me -H "$(H $MEMBER)"` → `roles` = `["MEMBER"]`;
3. `GET $API/api/books` fără token → `200`; cu `Bearer abc` → `401`;
4. `mvn verify` → verde, cu `SecurityIT`; fără `@WithMockUser`.

**Folosit în `booking`: nu încă.** Revine la F14 din planul tău (login prin Keycloak).

---

## Ce urmează

`PASI-3.md`: hook-urile, workflow-ul `feature-az`, F4.
