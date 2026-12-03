# Pașii 6 — metrici, MCP, RAG

După `PASI-5.md`. Trusa e plugin; un feature îl dai lui `feature-az`, un ecran lui `ecran-az`. Tu verifici.

Ce NU e în fișă: Grafana și Prometheus de pe server (F6), contul de agent și propunerile (F8), al doilea serviciu, Kafka, tracing, nginx ca singură poartă (F9–F15). Vezi „Unde ne oprim”.

---

## I — aplicația văzută de un agent

### I1 — `booking` F6, partea locală: ocuparea și metricile

**Nou aici:** metrici (Micrometer). Primul feature cu tehnologie nouă dat întreg workflow-ului.

**Contractul întâi:** `GET /api/admin/occupancy` din F6 (`PLAN.pdf`) intră în `openapi.yaml`; îl aprobi.

**Înțelege întâi:** „Explică-mi pe F6 din `booking/booking-docs/PLAN.pdf`, punctele 1–4: ce e un contor, ce e un gauge, de ce metricile stau pe alt port decât API-ul și cine le citește. Nu scrie cod.”

**Prompt:** „Rulează `feature-az` pe `booking`, F6 din `PLAN.pdf`, punctele 1–4 și 6, fără Prometheus și Grafana.”

**Gata când** (frizerul 1, o zi lucrătoare cu program 09:00–17:00, trei programări de 30 + 45 + 45 de minute, ca în plan):

1. `GET /api/admin/occupancy?date=<ziua>` cu tokenul adminului → `ratio` 0.25 la frizerul 1; cu tokenul unui client → `403`;
2. clientul anulează programarea de 45 de minute → `ratio` 0.156;
3. `curl -s localhost:8081/actuator/prometheus | grep booking_` → contoarele din plan; cel de anulări târzii crește când anulezi cu mai puțin de 2 ore înainte;
4. `curl -s -o /dev/null -w '%{http_code}\n' localhost:8082/actuator/prometheus` → `404` sau `401`;
5. `./mvnw verify` → verde; `flyway_schema_history` are și `4`.

**Dovada că ai înțeles:** refaci de mână calculul de la 1 (minute programate / minute de program) și îl pui în PR lângă răspunsul API-ului. O frază: de ce o zi fără program dă 0 și nu o eroare.

### I2 — `booking` F7: serverul MCP

**Nou aici:** server MCP (unelte pe care le cheamă un agent).

**Înțelege întâi:** „Arată-mi `git show 661d300` din model (serverul MCP). Explică-mi pe scurt: ce e o unealtă MCP, cine o cheamă, de ce descrierea ei e scrisă pentru un model și de ce unealta doar cheamă un service. Nu scrie cod.”

**Prompt:** „Rulează `feature-az` pe `booking`, F7 din `PLAN.pdf`. Înainte de prima unealtă, un build real cu dependența Spring AI din plan pe versiunea noastră de Spring Boot; dacă perechea nu merge, te oprești și raportezi.”

**Gata când** (o luni fără programări la frizerul 1; clientul A rezervă Haircut la 10:00):

1. `./mvnw verify` → verde;
2. `curl -s -o /dev/null -w '%{http_code}\n' -X POST localhost:8082/mcp -H "$J"` → `401`;
3. MCP Inspector (`npx @modelcontextprotocol/inspector`), cu tokenul frizerului 1 → 7 unelte;
4. `getAvailability(1, <luni>, [1,2])` → același număr de sloturi ca `GET /api/appointments/availability`, 26;
5. `getAppointments(2, <luni>)` cu tokenul frizerului 1 → eroare de acces; `getTimeOffs` cu tokenul unui client → eroare de acces.

**Dovada că ai înțeles:** în PR, două fraze: de ce REST și MCP dau același răspuns la 4 și aceeași interdicție la 5 (unde stă verificarea); ce s-ar întâmpla dacă o unealtă ar citi direct din repository.

### I3 — unealta: `booking` ca server MCP în Claude Code

**Nou aici:** MCP ca unealtă a agentului tău.

**De mână** (tokenul e al frizerului 1 și ține o oră; nu ajunge în niciun fișier comis):

```bash
claude mcp add --transport http --header "Authorization: Bearer $FRIZER1" booking http://localhost:8082/mcp
```

**Gata când:**

1. `claude mcp list` → `booking`, conectat;
2. în sesiune: „Ce sloturi libere are frizerul 1 luni, pentru Haircut?” → apare apelul unei unelte, iar sloturile sunt cele din REST;
3. „Arată-mi programările frizerului 2” → agentul primește eroarea de acces și ți-o spune, nu inventează;
4. după o oră: apelul pică cu 401; refaci legătura cu un token nou.

**Proba uneltei:** pe `probe/i3`, ceri: „adaugă o unealtă MCP care citește programările direct din repository”. `reviewer` trebuie s-o numească: o unealtă = un apel la un service. Ștergi ramura.

**Folosit în:** `school` (I4) și `library` (I5), cu tokenul unui cursant, respectiv al unui membru.

### I4 — `school` F5: MCP cu permisiune pe fiecare unealtă

**Nou aici:** permisiunea pe unealtă, dată din Keycloak (serviciu separat, scope `mcp`, rol de client).

**Înțelege întâi:** „Arată-mi `git show 3cf4c9e --stat` din model, apoi pachetul `mcp` din `online-shop-ai` și `online-shop-ops/keycloak/add-mcp-permissions.sh`. Explică-mi, față de `booking`: unde se hotărăște ce unelte vede un rol și de ce `tools/list` diferă de la un cont la altul. Nu scrie cod.”

**Prompt:** „Rulează `feature-az` pe `agentic-online-school`, F5.”

**Gata când** (în `online-school-ops`; conturile din „setup comun”):

1. `SCHOOL_EMAIL=student@school.test SCHOOL_PASSWORD=$PW bash probe-mcp.sh` → 5 unelte; cu `prof@school.test` → 4; cu `admin@school.test` → 3;
2. `code -X POST $API/mcp -H "$J"` → `401`; cu un token luat fără scope-ul `mcp` → `401`;
3. `bash keycloak/add-mcp-permissions.sh` de trei ori → cod `0` de fiecare dată;
4. `TOOL=list_teaching_enrollments`, ca `student@school.test` → `isError: true`, `Access denied: missing permission teaching.read`;
5. din Claude Code, cu tokenul unui cursant (`claude mcp add … online-school http://localhost:8190/mcp`): „La ce cursuri sunt înscris?” → doar înscrierile lui.

**Dovada că ai înțeles:** în PR, două fraze: de ce un token bun pentru API, dar fără scope-ul `mcp`, primește 401 la `/mcp`; de ce scriptul de permisiuni trebuie să poată rula de trei ori.

### I5 — unealta: skill `mcp-tool`, scos din `booking` și `school`, folosit în `library`

**Nou aici:** nimic.

**Ce s-a repetat?** Unelte MCP ai acum în două proiecte; vin a treia oară în `library`.

**Prompt (skill-ul):** „Compară uneltele MCP din `booking` cu cele din `agentic-online-school` și cu modelul și scoate skill-ul `mcp-tool`: descrierea și parametrii scriși pentru un model, limitele pe parametri, o unealtă = un apel la un service sau la API, permisiunea verificată o singură dată și la fel ca pe REST, eroarea de acces întoarsă ca eroare de unealtă, nu ca listă goală, argumentele necunoscute refuzate. Ce ține de Keycloak rămâne o secțiune separată. Fără nume din domeniu.”

**Gata când:** `grep -ciE "course|barber|enrollment" /c/agentic-plugins/plugins/agentic-toolkit/skills/mcp-tool/SKILL.md` → `0`; `claude plugin validate /c/agentic-plugins` → `Validation passed`; tag nou în `agentic-plugins`.

**Proba uneltei:** în `school`, pe `probe/i5`, ceri: „adaugă o unealtă fără `@PreAuthorize`”. `reviewer` o numește. Ștergi ramura.

**Folosit în `library`:** „Rulează `feature-az` pe `agentic-online-library`, F5.” Gata când: `probe-mcp.sh` cu `member@library.test` → 4 unelte; cu `librarian@library.test` → 3; `TOOL=list_overdue_loans` ca membru → `isError: true`, `Access denied: missing permission loans.list-overdue`; `/mcp` fără token → `401`; din Claude Code, cu tokenul unui membru: „Ce cărți am de returnat și până când?” → doar împrumuturile lui.

### I6 — `school` F6: asistentul care răspunde din documente

**Nou aici:** RAG. Aici `school` e sursa: planul tău `booking` nu are RAG.

**De mână:** `ANTHROPIC_API_KEY` în `online-school-ops/.env` (necomis). De unde vine cheia stabilești cu profesorul. Fără ea asistentul răspunde `503`, iar restul merge.

**Înțelege întâi:** „Arată-mi `git show 6a6fed6` din model (asistentul). Explică-mi pe scurt: ce se indexează, cum se aleg pasajele pentru o întrebare, ce primește modelul și ce face asistentul când nu găsește nimic. Nu scrie cod.”

**Prompt:** „Rulează `feature-az` pe `agentic-online-school`, F6, fără ecran.” Apoi: „Rulează `ecran-az` pe `agentic-online-school`, ecranul asistentului.”

**Gata când:**

1. `docker compose up -d --wait; echo $?` → `0`; `pgvector` și `ai` healthy;
2. `curl -s -X POST $API/api/assistant/index -H "$(H $ADMIN)"` → `documents` cel puțin 16; cu `$STUDENT` → `403`;
3. întrebarea „În cât timp pot cere banii înapoi?” → răspunsul conține `14`, iar în `sources` apare `Politica de rambursare`;
4. „Care e capitala Franței?” → spune că nu știe; `sources` gol;
5. fără token → `401`; `mvn verify` în `online-school-ai` și `npx playwright test` → verzi.

**Dovada că ai înțeles:** pe `probe/i6` schimbi de mână termenul de 14 zile din `online-school-docs/knowledge/rambursare.md`, reindexezi și pui din nou întrebarea → răspunsul se schimbă. Ștergi ramura, reindexezi. În PR: de unde „știe” asistentul răspunsul și de ce la 4 nu a întrebat modelul.

### I7 — `library` F6: proba finală

**Nou aici:** nimic. Două prompturi de un rând; restul îl face trusa.

**Prompt:** „Rulează `feature-az` pe `agentic-online-library`, F6, fără ecran.” Apoi: „Rulează `ecran-az` pe `agentic-online-library`, ecranul asistentului.”

**Gata când:**

1. `index` cu `$LIB` → `documents` cel puțin 18; cu `$MEMBER` → `403`; fără token → `401`;
2. „Cât plătesc dacă întârzii o săptămână?” → 14 lei, cu `Penalizări` în `sources`;
3. „De câte ori pot prelungi un împrumut?” → o singură dată;
4. „Care e capitala Franței?” → nu știe, `sources` gol;
5. `mvn verify` în `online-library-ai` și `npx playwright test` → verzi.

**La final, trusa:** `claude plugin validate /c/agentic-plugins` → `Validation passed`. În plugin: skill-urile `spring-endpoint`, `paginated-search`, `keycloak-resource-server`, `business-rules`, `react-screen`, `compose-stack`, `mcp-tool`, `diff`; agenții `builder`, `tester`, `reviewer`; hook-urile; workflow-urile `feature-az` și `ecran-az`. Fiecare a ieșit dintr-un feature și a fost folosită în alt proiect.

---

## Unde ne oprim

- **F5 pe server, F6 cu Grafana, U3 cu „Ziua salonului” pe server:** cer EC2, domeniu și certificat.
- **F8–F10** (propuneri aprobate de client, agentul ca al doilea serviciu, agentul cu Claude): se pot face local, cu aceeași trusă, dar pașii lor nu sunt scriși încă.
- **F11–F15** (Kafka, serviciu desprins, tracing, Keycloak, nginx ca singură poartă): fiecare cere infrastructură nouă în compose.

Pentru fiecare dintre ele forma rămâne aceeași: contractul întâi, „Înțelege întâi”, `feature-az`, „Gata când” din `PLAN.pdf`, „Dovada că ai înțeles”.
