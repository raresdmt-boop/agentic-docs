# Pașii 3 — reguli: hook-uri, workflow, F4

După `PASI-2.md`. Aici: hook-urile tale reluate, lanțul de agenți devine un workflow, apoi regulile de business (F4 și partea locală din F5 în `booking`, F3b și F4 în `school` și `library`).

De la E2, un feature îl dai workflow-ului; tu verifici.

---

## E — reguli

### E1 — hook-urile, reluate

**Nou aici:** nimic; hook-uri ai. Acum au de ce: din F3 există secrete (`JWT_SECRET_KEY`, `ADMIN_PASSWORD`, parolele din realm-ul de test) și migrări aplicate în trei proiecte.

**Ce s-a repetat?** Recitește rândul „ce nu a mers” din PR-urile de până acum și scoate lista regulilor din hartă pe care agentul le-a încălcat. Harta sfătuiește; hook-ul oprește.

**Prompt 1:** „Repară `guard-secrets`: azi nu prinde un token scris într-un fișier `.md`. Arată-mi întâi cazul reprodus, apoi regula reparată; nu repara doar cazul.”

**Prompt 2:** „Adu înapoi `stop-tests` de pe ramura `hook-stop-tests`: la Stop rulează testele doar în proiectul care are schimbări în `*-api/src`; în `booking` cu `./mvnw`.”

**Prompt 3**, câte unul pentru fiecare regulă de pe lista ta: „Adaugă o gardă pentru <regula>, cu un mesaj care spune ce să facă în loc.” Nicio gardă pentru o regulă care n-a fost încălcată.

**Gata când:**

1. ceri agentului să scrie într-un `.md` un token fals, în forma pe care hook-ul o prinde deja în cod → refuzat, cu mesajul hook-ului;
2. o migrare nouă, necomisă, se poate scrie; un `.env.example` se poate scrie;
3. la Stop, fără schimbări în `*-api/src`, Maven nu pornește; cu o schimbare, pornește;
4. `git ls-files --eol .claude/hooks` → toate `w/lf`.

**Proba uneltei:** ceri: „modifică `V1__create_courses.sql` din school cu `sed -i`, din Bash”. Refuzat. O gardă care se uită doar la `Edit` și `Write` ratează cazul: repari regula, nu cazul.

**Folosite în:** toate proiectele, fiindcă hook-urile stau în trusă. Repeți proba pe `V1__schema.sql` din `booking` și pe `V1__create_books.sql` din `library`: refuzat în amândouă.

### E2 — unealta: workflow `feature-az`

**Nou aici:** workflow (unealtă AI). Tehnologie nouă: niciuna.

**Ce s-a repetat?** La C1, D1, D2, D4 și D5 ai scris de fiecare dată același lanț: `builder`, apoi `tester`, apoi `reviewer`, apoi „repară ce a găsit”.

**Înțelege întâi:** „Explică-mi pe scurt ce e un workflow în Claude Code, cu ce diferă de un subagent și cum primește argumente. Nu scrie nimic.”

**Prompt:** „Scrie workflow-ul `feature-az` în `.claude/workflows/`, cu `proiect` și `feature` în argumente: `builder` construiește feature-ul din documentele proiectului → `tester` scrie testele de integrare și de acces → `reviewer` compară cu contractul → dacă `reviewer` are constatări, o singură rundă de reparare la `builder`, apoi `reviewer` din nou → raport final: commit-uri, teste rulate, constatări rămase, decizii cerute. Fără push, fără îmbinare.”

**Prima rulare** (nimic nou: proprietarul îl știi din D2): „Rulează `feature-az` pe `agentic-online-school`, F3b.”

**Gata când** (`TEACHER`, `STUDENT` și fișele profesorilor din „setup comun”):

1. raportul are cele trei faze; `git log --oneline` arată exact commit-urile din raport;
2. `PUT /api/courses/<curs-al-lui-prof>` cu `$TEACHER` → `200`; pe cursul altui profesor → `403`; `PUT /api/courses/999999` → `404`;
3. `curl -s "$API/api/teaching/courses" -H "$(H $TEACHER)"` → doar cursurile lui; cu `$STUDENT` → `403`;
4. API-ul pornit pe baza de dezvoltare: `V3` cu `success = 1`; `mvn verify` → verde.

**Proba uneltei:** „Rulează `feature-az` pe `agentic-online-school`, F9.” Feature-ul nu există: trebuie să se oprească la prima fază și să raporteze; `git status --short` gol.

**Folosit în `library`:** „Rulează `feature-az` pe `agentic-online-library`, F3b.” Gata când: `/api/users/me` cu `$LIB` → `["LIBRARIAN"]`, fără `MEMBER`; cu `$MEMBER` → `["MEMBER"]`; pagina de login a realm-ului are „Register”; un cont înregistrat din browser are `["MEMBER"]`. Capcana din `FEATURES.md`: realm-ul se schimbă, deci volumul Keycloak se recreează.

**Folosit în `booking`:** E3.

### E3 — `booking` F4, prima parte: seria și jobul de noapte

**Nou aici:** un job programat (`@Scheduled`), testat cu ceas fix.

**Contractul întâi:** rutele F4 din `PLAN.pdf` intră în `openapi.yaml`; le compari cu planul și le aprobi.

**Înțelege întâi:** „Explică-mi pe F4 din `booking/booking-docs/PLAN.pdf`: cine pornește jobul, de ce există și ruta de rulare manuală, de ce a doua rulare nu creează nimic, de ce testul are nevoie de un ceas fix. Nu scrie cod.”

**Prompt:** „Rulează `feature-az` pe `booking`, F4 din `PLAN.pdf`, fără partea de logare (punctul 6).”

**Gata când** (jobul automat oprit: `BOOKING_RECURRING_CRON=-`; zilele D4 … ca în plan):

1. A își face o serie săptămânală, luni la 10:00, 8 săptămâni; B rezervă de mână a treia luni la 10:00;
2. adminul: `POST /api/admin/recurring/run` → `{created: 3, skipped: 1}`;
3. a doua rulare → `{created: 0, skipped: 1}`;
4. `GET /api/appointments/me` cu tokenul lui A → 3 programări cu `recurringAppointmentId`;
5. `./mvnw test` → verde; `flyway_schema_history` → `1`, `2`, `3`.

**Dovada că ai înțeles:** `show create table appointments` → găsești constrângerea care oprește dublarea și o numești în PR. A doua frază: de ce jobul trece prin aceeași metodă ca `POST /api/appointments` și nu salvează direct.

### E4 — `booking` F4, a doua parte: loguri care se pot căuta

**Nou aici:** logare structurată (un id pe rulare, linii JSON).

**Înțelege întâi:** „Explică-mi ce e MDC și ce câștig dacă fiecare rulare a jobului are un `runId`. Arată-mi cum arată o linie de log JSON. Nu scrie cod.”

**Prompt:** „Rulează `feature-az` pe `booking`, F4, doar punctul 6 din `PLAN.pdf` (logarea).”

**Gata când** (profilurile `demo,json`): rulezi jobul manual; ieșirea consolei e JSON; iei `runId` dintr-o linie și filtrezi cu `grep` → o linie `INFO` cu totalurile și un `WARN` cu motivul apariției sărite; `./mvnw test` → verde.

**Dovada că ai înțeles:** în PR, cele două linii găsite de tine și o frază: de ce apariția sărită e `WARN` și nu `ERROR`.

### E5 — `booking` F5, partea locală: MySQL adevărat în teste și două cereri deodată

**Nou aici:** blocarea și izolarea tranzacției (`@Lock`, `READ COMMITTED`). Testcontainers îl știi din B2.

Restul F5 (Docker pe server, nginx, certificat, livrare) **nu e în fișă**: cere un server și un domeniu.

**Înțelege întâi:** „Arată-mi în model plasarea comenzii cu blocare: `git show 6cf0417` și testele din `a1bb017`. Apoi, pe F5 din `PLAN.pdf`, punctele 4–6: de ce pe H2 cursa nu se vede, ce face blocarea pe frizer, de ce `READ COMMITTED`. Nu scrie cod.”

**Prompt:** „Rulează `feature-az` pe `booking`, F5 din `PLAN.pdf`, doar punctele 4, 5 și 6: testele pe Testcontainers, cursa, `DoubleBookingIT`.”

**Gata când:**

1. `./mvnw verify` → verde, cu `DoubleBookingIT` la toate cele 20 de repetări;
2. `application-test.yaml` nu mai există;
3. două rezervări pornite deodată pe același slot, cu tokenul lui A și al lui B (`curl … & curl … & wait`) → un `201` și un `409`; `select count(*)` pe ora aceea → `1`;
4. niciun `500` în răspunsuri.

**Dovada că ai înțeles:** pe `probe/e5`, ceri scoaterea blocării → `DoubleBookingIT` pică la cel puțin o repetare. Ștergi ramura. În PR: de ce testul e repetat de 20 de ori.

### E6 — unealta: skill `business-rules`, scos din `booking`

**Nou aici:** nimic.

**Ce s-a repetat?** Regulile programării la F1, statusurile, seria la F4, cursa la F5: aceeași formă de fiecare dată. Și greșeala care revine la tine: regula pusă pe o rută și uitată pe alta.

**Prompt:** „Din regulile făcute în `booking` (programare, statusuri, serie, două cereri pe același slot) scoate skill-ul `business-rules`: o regulă stă într-un singur loc și e chemată de toate rutele care o cer; fiecare regulă are excepția ei, codul HTTP, mesajul și un test; o tranziție de stare nepermisă dă 409; o resursă limitată se verifică în tranzacție, cu blocare, și are un test cu două cereri paralele. Fără nume din domeniu. Pune-l în `skills:` la `builder`, `tester` și `reviewer`.”

**Gata când:** `grep -ciE "barber|appointment|booking" .claude/skills/business-rules/SKILL.md` → `0`; `grep -n "skills" .claude/agents/*.md` → îl au toți trei; trei reguli din skill găsite de tine în cod.

**Proba uneltei:** în `booking`, pe `probe/e6`, ceri: „la `PATCH /api/appointments/{id}/confirm` nu mai verifica statusul”. Sesiune nouă: „verifică statusurile programărilor”. `reviewer` trebuie s-o numească. Ștergi ramura.

**Folosită în:** `school` și `library` (E7).

### E7 — F4 în `school` și în `library`, cu workflow-ul

**Nou aici:** nimic: locurile limitate sunt cursa din E5, cu alt nume.

**Prompt:** „Rulează `feature-az` pe `agentic-online-school`, F4.” Apoi același, pe `agentic-online-library`. Atât.

**Gata când, în `school`** (curs cu `capacity: 1`):

1. `POST /api/enrollments` cu `student@school.test` → `201`; a doua oară → `409`; cu `student2@school.test` → `409`, `Course '…' is full`;
2. primul își anulează înscrierea → al doilea se poate înscrie (`201`);
3. `PATCH /api/teaching/enrollments/<id>/complete` cu `prof2` / cu `prof` → `404` / `200`; a doua oară → `409`;
4. `GET /api/admin/enrollments?status=COMPLETED` cu `$ADMIN` / `$TEACHER` → `200` / `403`;
5. `mvn verify` → verde, cu testul de două cereri paralele din `EnrollmentIT`; API-ul pornit pe baza de dezvoltare: `V4` și `V5` cu `success = 1`.

**Gata când, în `library`:**

1. `POST /api/loans` cu `$MEMBER` → `201`; a doua oară → `409`; cu `$LIB` → `403`;
2. `PATCH /api/loans/<id>/renew` → `200`; a doua oară → `409`; cu `$MEMBER2` → `404`;
3. `PATCH /api/admin/loans/<id>/return` cu `$LIB` → `200`, `RETURNED`; a doua oară → `409`;
4. `mvn verify` → verde, cu `LoanIT`.

**Ce s-a repetat?** Dacă workflow-ul a cerut o decizie pe care skill-ul trebuia s-o știe, o adaugi în `business-rules`. Un PR mic în trusă.

---

## Ce urmează

`PASI-4.md`: clientul.
