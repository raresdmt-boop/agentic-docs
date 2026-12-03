# Curs agentic — ce ai de făcut

Scopul: înveți să lucrezi agentic. Construiești features, iar din ele scoți uneltele AI (skill, subagent, hook, workflow, plugin, MCP). O unealtă apare doar după ce ai simțit nevoia ei: ai repetat ceva, ți s-a umplut sesiunea, agentul a încălcat o regulă.

**Regula cursului:** începi din proiectul tău, `booking`, unde știi tot. Dintr-un feature făcut acolo scoți o unealtă. Apoi ACEEAȘI unealtă o folosești în celelalte aplicații: `agentic-online-school` și `agentic-online-library`. `agentic-online-shop` e modelul: doar îl citești. O unealtă nefolosită în celelalte aplicații nu e gata. Dacă o unealtă are sens doar în `school` (căutarea paginată), pasul spune că acolo `school` e sursa și când o primește `booking`.

Pașii sunt în `PASI.md`, apoi `PASI-2.md` … `PASI-6.md`, în ordine. Nu sari: fiecare fișier folosește uneltele celui dinainte.

## Reguli de lucru

1. Nu scrii cod de mână. Dacă ceva e greșit, îi spui agentului ce și de ce; dacă greșeala vine dintr-o unealtă, repari unealta, nu doar linia.
2. „Gata când” îl rulezi TU, comandă cu comandă. Raportul agentului nu e dovadă. Ieșirile le lipești în descrierea PR-ului; un PR fără ele nu se îmbină.
3. Un pas = o ramură + un PR, îmbinat înainte de pasul următor.
4. Commit-uri în engleză, Conventional Commits, fără atribuire.
5. Fișa nu se dă agentului: conține greșelile plantate. Stă în `C:\agentic-docs`, în afara folderului de lucru; fără `--add-dir`, fără lipit din ea. Promptul îl spui cu cuvintele tale.
6. Tehnologia nouă o înveți tot agentic, în pas, fără lecție înainte. Pasul are „Nou aici”, „Înțelege întâi” (agentul îți arată în model și îți explică, fără să scrie cod) și „Dovada că ai înțeles” (comenzi rulate de tine și două fraze cu cuvintele tale). Nu aprobi cod pe care nu-l poți explica. Pe un pas e nou cel mult un lucru: ori o tehnologie, ori o unealtă AI.
7. Windows: Git Bash; `./mvnw` în `booking`, `mvn` în proiectele cursului; Docker Desktop pornit înainte de `mvn verify`.

## Traseul

| Fișier · pași | Ce construiești | Unealta AI care iese · de ce aici | Scoasă din | Folosită în |
|---|---|---|---|---|
| `PASI.md` · start | — | hartă `CLAUDE.md`: agentul nu știe ce e al tău și ce e model | cele patru proiecte | toți pașii |
| `PASI.md` · A, B | F1: rutele fără controller din `booking` | **skill** `spring-endpoint`: același prompt scris a doua oară | `booking` | restul F1 `booking` · `school` F1 · `library` F1 |
| `PASI.md` · F2 | F2 în `school` și `library` | **subagent** `reviewer`: cine a scris a și verificat | `booking` | `school` · `library` |
| | | **skill** `paginated-search`: aceeași căutare a doua oară | `school` (aici e sursa) | `library` · `booking`: când contractul are liste paginate |
| `PASI-2.md` · C | F2 `booking`: baza cu istoric | **subagent** `builder`: sesiunea se umple; tu doar orchestrezi | `booking` | `school` · `library`, de la F3a |
| `PASI-2.md` · D | F3: conturi și roluri | **subagent** `tester`: testele de acces nu le scrie cine a scris regulile | `booking` | `school` F3a · `library` F3a |
| | | **skill** `keycloak-resource-server` | `school` (aici e sursa) | `library` · `booking`: la F14 |
| `PASI-3.md` · E | F4: reguli; două cereri deodată | **hook-uri**: reguli din hartă încălcate; harta sfătuiește, hook-ul oprește | PR-urile tale | toate proiectele |
| | | **workflow** `feature-az`: același lanț builder → tester → reviewer, scris a cincea oară | lanțul din C și D | `school` F3b, F4 · `library` F3b, F4 · `booking` F4, F5 |
| | | **skill** `business-rules`: regula pusă pe o rută și uitată pe alta | `booking` | `school` F4 · `library` F4 |
| `PASI-4.md` · G | U2 și paginile din `booking`; clienții din `school` și `library` | **skill** `react-screen`: aceleași cerințe la fiecare ecran | `booking-client` | `school` · `library` |
| | | **workflow** `ecran-az`: ecran → test în browser → ce vede fiecare rol | `booking-client` + `school` | `library` · `booking`: la ecranele care vin |
| `PASI-5.md` · H | CI; stiva în compose cu nginx | **skill** `compose-stack` | `school` (aici e sursa) | `library` · `booking`: la F5 pe server |
| | | **plugin** + review în CI: trusa merge doar din folderul tău de lucru | toată trusa | toate proiectele, pe fiecare PR |
| `PASI-6.md` · I | F6 și F7 `booking`; F5 și F6 în `school` și `library` | **MCP**: aplicația ca unealtă a agentului | `booking` | `school` · `library` |
| | | **skill** `mcp-tool` | `booking` + `school` | `library` |

## Ce știi → ce e nou

Pornim de la ce știi: Spring Boot CRUD cu teste unit și `@WebMvcTest`, React + TypeScript + shadcn, skill-uri și hook-uri în Claude Code. Pe un pas e nou cel mult un lucru; pașii nepomeniți aici nu aduc nimic nou.

| Pas | Nou aici | Cum îl înveți (agentic) | Dificultate | În planul tău `booking` |
|---|---|---|---|---|
| A3 | unealtă: skill scos din codul tău | îl compari cu `spring-endpoint-e2e`; greșeala plantată | 2 / 5 | F1 |
| B1 | Flyway | `dba80c1` din model; citești `flyway_schema_history`; strici o migrare aplicată | 2 / 5 | F2 |
| B2 | Testcontainers | `382220a`; `docker ps` în timpul testelor; `mvn test` față de `mvn verify` | 3 / 5 | F5 |
| F2.1 | unealtă: subagent | verifici că nu poate scrie | 3 / 5 | — |
| F2.2 | paginare în bază | `af120a9`; `show-sql` arată `limit` și `count` | 3 / 5 | nu apare |
| F2.3 | many-to-many | citești `book_authors` din bază | 3 / 5 | nu apare |
| C1 | unealtă: delegarea către `builder` | compari raportul cu `git log` | 3 / 5 | F2 |
| D1 | autentificare: Spring Security + JWT | `deff11d`, `6834631`, `6a006ae`; strici un caracter din token | 4 / 5 | F3 |
| D2 | autorizare: permisiuni, proprietar | `74f6ad7`; tabelul tău rute × roluri, din `curl` | 4 / 5 | F3 |
| D3 | unealtă: `tester` | scoți o regulă și vezi că un test pică | 3 / 5 | F3 |
| D4 | Keycloak | `1ca15cc`; emitentul; realm fără parole | 4 / 5 | F14 |
| E2 | unealtă: workflow | un feature inexistent îl oprește | 3 / 5 | — |
| E3 | job programat | a doua rulare nu creează nimic; constrângerea din bază | 3 / 5 | F4 |
| E4 | loguri structurate | filtrezi după `runId` | 2 / 5 | F4 |
| E5 | blocare și izolare | `6cf0417`; scoți blocarea și testul pică | 4 / 5 | F5 |
| G1 | componente cu props | citești o componentă și spui ce primește | 2 / 5 | U2 |
| G3 | React Router | adresa tastată fără login | 2 / 5 | U3 |
| G4 | Playwright | `1a2a039`; schimbi un text și testul pică | 3 / 5 | U4 |
| G5 | login OIDC | parola nu mai apare în aplicație | 4 / 5 | U5 |
| H1 | GitHub Actions | un PR stricat devine roșu | 3 / 5 | F5 |
| H2 | nginx în fața stivei | ce e publicat și ce nu | 4 / 5 | F5 |
| H4 | unealtă: plugin | hook-ul te oprește și din alt folder | 3 / 5 | — |
| H5 | Claude în CI | PR cu migrare modificată → roșu | 4 / 5 | — |
| I1 | metrici | refaci calculul de mână | 3 / 5 | F6 |
| I2, I3 | server MCP, apoi Claude Code ca client | `661d300`; REST și MCP dau același răspuns | 4 / 5 | F7 |
| I4 | permisiune pe unealtă | `3cf4c9e`; unelte diferite pe rol | 4 / 5 | — |
| I6 | RAG | schimbi un document și răspunsul se schimbă | 4 / 5 | nu e în plan |

Nu sunt în fișă: serverul din F5, Grafana din F6, F8–F15. Motivele sunt la finalul `PASI-6.md`.

## Pe disc

```
C:\mycode\projects\            folderul de lucru = repo-ul agentic-toolkit; Claude pornește mereu de aici
  CLAUDE.md  .gitignore  .gitattributes
  .claude\                     skills, agents, hooks, workflows, settings.json
  booking\                     proiectul tău, cu CLAUDE.md-ul lui; aici începe fiecare pas
  agentic-online-shop\         modelul, doar de citit
  agentic-online-school\       aici folosești unealta
  agentic-online-library\      aici folosești unealta
C:\agentic-docs\               fișa asta, în afara folderului de lucru
C:\agentic-plugins\            trusa ca plugin, de la H4 (`PASI-5.md`)
```

Fiecare proiect e repo separat, cu ramurile și PR-urile lui. Trusa (`CLAUDE.md` + `.claude\`) se comite din folderul de lucru.

## Ce ai deja

- **4 hook-uri** îmbinate (`guard-model`, `guard-secrets`, `guard-git`, `guard-migrations`): sunt ale tale și rămân active. Le reluăm la E1 (`PASI-3.md`); acolo reparăm `guard-secrets` (nu mai prinde un token într-un `.md`) și revine `stop-tests`.
- **14 skill-uri**: nu le atingi acum. Când scoți `spring-endpoint` la A3, îl compari cu `spring-endpoint-e2e` și păstrezi unul singur. Cele `react-*` vin la G2 (`PASI-4.md`).
- **`booking`**: F1 are încă rute din `booking-docs/openapi.yaml` fără controller. De acolo începem.
