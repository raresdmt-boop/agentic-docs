# Curs agentic — ce ai de făcut

Scopul: înveți să lucrezi agentic. Construiești features, iar din ele scoți uneltele AI (skill, subagent, hook, workflow, plugin, MCP). O unealtă apare doar după ce ai simțit nevoia ei: ai repetat ceva, ți s-a umplut sesiunea, agentul a încălcat o regulă.

**Regula cursului:** începi din proiectul tău, `booking`, unde știi tot. Dintr-un feature făcut acolo scoți o unealtă. Apoi ACEEAȘI unealtă o folosești în celelalte aplicații: `agentic-online-school` și `agentic-online-library`. `agentic-online-shop` e modelul: doar îl citești. O unealtă nefolosită în celelalte aplicații nu e gata. Dacă o unealtă are sens doar în `school` (căutarea paginată), pasul spune că acolo `school` e sursa și când o primește `booking`.

Pașii sunt în `PASI.md`. Primești acum start, A și B (F1) și F2; restul vine pas cu pas.

## Reguli de lucru

1. Nu scrii cod de mână. Dacă ceva e greșit, îi spui agentului ce și de ce; dacă greșeala vine dintr-o unealtă, repari unealta, nu doar linia.
2. „Gata când” îl rulezi TU, comandă cu comandă. Raportul agentului nu e dovadă. Ieșirile le lipești în descrierea PR-ului; un PR fără ele nu se îmbină.
3. Un pas = o ramură + un PR, îmbinat înainte de pasul următor.
4. Commit-uri în engleză, Conventional Commits, fără atribuire.
5. Fișa nu se dă agentului: conține greșelile plantate. Stă în `C:\agentic-docs`, în afara folderului de lucru; fără `--add-dir`, fără lipit din ea. Promptul îl spui cu cuvintele tale.
6. Tehnologia nouă o înveți tot agentic, în pas, fără lecție înainte. Pasul are „Nou aici”, „Înțelege întâi” (agentul îți arată în model și îți explică, fără să scrie cod) și „Dovada că ai înțeles” (comenzi rulate de tine și două fraze cu cuvintele tale). Nu aprobi cod pe care nu-l poți explica. Pe un pas e nou cel mult un lucru: ori o tehnologie, ori o unealtă AI.
7. Windows: Git Bash; `./mvnw` în `booking`, `mvn` în proiectele cursului; Docker Desktop pornit înainte de `mvn verify`.

## Traseul

| Pas | Ce construiești | Unealta AI care iese · de ce aici | Scoasă din | Folosită în |
|---|---|---|---|---|
| start | — | hartă `CLAUDE.md`: agentul nu știe ce e al tău și ce e model | cele patru proiecte | toți pașii; `booking/CLAUDE.md` separat |
| A, B (F1) | rutele fără controller din F1 `booking` | **skill** `spring-endpoint`: ai scris același prompt a doua oară | `booking` (două rute) | restul rutelor F1 `booking` · `school` F1 · `library` F1 |
| F2 | F2 în `school` și `library` | **subagent** `reviewer`: cine a scris a și verificat; regula verificată pe o rută și uitată pe alta | `booking` (rutele F1) | `school` · `library` |
| F2 | căutarea paginată | **skill cu șabloane** `paginated-search`: aceeași căutare a doua oară | `school` (aici e sursa) | `library` F2 · `booking`: când contractul are liste paginate |
| F3 | conturi și roluri | **subagenți** `builder` (+ `tester`): sesiunea se umple | se fixează la pas | — |
| F4 | reguli de business | **hook-uri**: o regulă din hartă pe care agentul a încălcat-o; harta sfătuiește, hook-ul oprește | regulile încălcate, notate în PR-uri | toate |
| U | ecranele | **skill** de ecran, apoi **workflow**: ecranele se repetă, pașii unui ecran sunt mereu aceiași | se fixează la pas | — |
| O | compose, nginx, CI | **plugin**: trusa trebuie să meargă și în CI | toată trusa | toate |
| F5 | server MCP | **MCP**: agentul are nevoie de datele aplicației, nu doar de cod | se fixează la pas | — |
| F6 | asistent RAG | — (trusa întreagă, verificată) | — | — |

## Ce știi → ce e nou

Pornim de la ce știi: Spring Boot CRUD cu teste unit și `@WebMvcTest`, React + TypeScript + shadcn, skill-uri și hook-uri în Claude Code.

| Pas | Nou aici (cel mult unul) | Cum îl înveți (agentic) | Dificultate | În planul tău `booking` |
|---|---|---|---|---|
| start | — | — | 1 / 5 | — |
| A1, A2 | — (știi tot) | — | 1 / 5 | F1: `PUT` schedule, `POST` frizer |
| A3, A4 | unealtă: skill scos din codul tău | îl compari cu `spring-endpoint-e2e`; greșeala plantată | 2 / 5 | F1: restul rutelor |
| B1 `school` | tehnologie: Flyway | agentul îți arată `dba80c1` din model; tu citești `flyway_schema_history` și strici o migrare aplicată | 2 / 5 | F2 al tău (îl poți face după B1) |
| B2 `school` | tehnologie: Testcontainers | `382220a` din model; `docker ps` în timpul testelor; `mvn test` față de `mvn verify` | 3 / 5 | F5 |
| B3 `library` | — | — | 2 / 5 | — |
| F2.1 | unealtă: subagent | agentul îți explică diferența față de skill; tu verifici că nu poate scrie | 3 / 5 | — |
| F2.2 `school` | tehnologie: paginare în bază | `af120a9` din model; `show-sql` arată `limit` și `count` | 3 / 5 | nu apare în plan |
| F2.3 `library` | tehnologie: many-to-many | citești `book_authors` din bază | 3 / 5 | nu apare în plan |
| F3 | Spring Security + JWT, apoi Keycloak, apoi subagentul `builder` — pași separați | la fel: modelul + verificările tale | 4 / 5 | F3; Keycloak = F14 |
| F4 | reguli în tranzacție; hook-urile le ai, le repari | la fel | 3 / 5 | F5 |
| U | Playwright, apoi workflow | la fel | 3 / 5 | U1–U4 |
| O | compose, nginx, CI, apoi plugin | la fel | 4 / 5 | F5 |
| F5, F6 | MCP, apoi RAG | la fel | 4 / 5 | F7–F8; RAG nu e în plan |

## Pe disc

```
C:\mycode\projects\            folderul de lucru = repo-ul agentic-toolkit; Claude pornește mereu de aici
  CLAUDE.md  .gitignore  .gitattributes
  .claude\                     skills, hooks, settings.json (de la F2 și agents)
  booking\                     proiectul tău, cu CLAUDE.md-ul lui; aici începe fiecare pas
  agentic-online-shop\         modelul, doar de citit
  agentic-online-school\       aici folosești unealta
  agentic-online-library\      aici folosești unealta
C:\agentic-docs\               fișa asta, în afara folderului de lucru
```

Fiecare proiect e repo separat, cu ramurile și PR-urile lui. Trusa (`CLAUDE.md` + `.claude\`) se comite din folderul de lucru.

## Ce ai deja

- **4 hook-uri** îmbinate (`guard-model`, `guard-secrets`, `guard-git`, `guard-migrations`): sunt ale tale și rămân active. Le reluăm la F4; acolo reparăm `guard-secrets` (nu mai prinde un token într-un `.md`) și revine `stop-tests`.
- **14 skill-uri**: nu le atingi acum. Când scoți `spring-endpoint` la A3, îl compari cu `spring-endpoint-e2e` și păstrezi unul singur. Cele `react-*` vin la U.
- **`booking`**: F1 are încă rute din `booking-docs/openapi.yaml` fără controller. De acolo începem.
