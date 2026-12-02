# AI toolkit — Java: ce ai de făcut

Cursul „AI toolkit — Java”. Lucrezi agentic: nu scrii cod, agentul scrie tot. Scopul e să înveți unelte AI (hook, skill, agent, workflow, plugin, MCP, RAG) folosindu-le pe proiecte reale. Fișele sunt în acest repo, `agentic-docs`; fiecare are pașii ei.

La final `online-school` și `online-library` sunt terminate, iar trusa (piesele) merge ca plugin, folosit din CI.

## Rolul tău

1. scrii promptul: ținta din fișă, adaptată cu cuvintele tale, nu copiată orbește;
2. ceri piesa (hook, skill, agent, workflow, plugin) tot prin prompt;
3. plantezi cele două greșeli ale pasului, tot prin prompt, și vezi dacă piesa le prinde;
4. rulezi TU „Gata când”, cu comenzile și codurile din fișă;
5. citești diff-ul și decizi.

Nu editezi cod. Din fișa 02 codul backend îl scrie un subagent, iar sesiunea principală doar orchestrează: dă sarcina, citește raportul, decide. Ea scrie și întreține piesele (hartă, skill-uri, agenți, hook-uri); cod de proiect nu scrie niciodată. Cine scrie nu validează: cazurile de test le alegi tu, nu agentul care a scris piesa.

Dacă ceva e greșit, îi spui ce e greșit și de ce. Repari REGULA din piesă sau din hartă, nu doar linia din cod, și rulezi aceeași probă într-o sesiune nouă.

## Forma unui pas

**Pe ce** (sursa din model, hash-uri sau fișiere) · **Prompt** (text-țintă, de adaptat) · **Plantat** (două greșeli, unde pasul produce o piesă) · **Gata când** (comenzi și rezultate, rulate de tine) · **PR**.

„După: lecția X” = o condiție: lecția de tehnologie o predă profesorul separat, în fișe nu se explică.

## Bucla unui pas

1. sesiune nouă din folderul de lucru; promptul tău;
2. lucrul îl face agentul (de la fișa 02 un subagent); tu nu atingi codul;
3. „Gata când”, rulat de tine, cu rezultatele în descrierea PR-ului;
4. plantezi greșelile pe o ramură de unică folosință, într-o sesiune nouă ceri verificarea față de piesă, apoi ștergi ramura;
5. dacă o greșeală trece, ceri repararea REGULII din piesă (nu doar a cazului) și repeți proba într-o sesiune nouă;
6. PR, îmbinat în `main` înainte de pasul următor;
7. trei rânduri în PR: ce a ieșit · ce nu a mers · ce schimbi în hartă sau în piesă.

## Ordinea fișelor

| Fișa | Ce înveți | După: lecția |
|---|---|---|
| `00-PORNIRE.md` | harta (`CLAUDE.md`), configurația pe GitHub, terenul de probe | — |
| `01-HOOKS-SKILLS.md` | 5 hook-uri, 11 skill-uri (v0) | Skills, Hooks |
| `02-AGENTI.md` | subagenți, `skills:` preîncărcate, delegare, reluare | Agenți · F1: Flyway + Testcontainers · F3a: Keycloak (dacă nu ai făcut JWT, lecția de JWT întâi) |
| `03-WORKFLOWS.md` | workflows cu `args` și `schema` | client + Playwright |
| `04-PLUGINS-CI.md` | marketplace, plugin `agentic-toolkit`, CI pe PR | Pluginuri + nginx |
| `05-MCP.md` | server MCP și Claude Code ca client | MCP |
| `06-RAG.md` | RAG | RAG |
| `PROIECTUL-TAU.md` | o probă pe fișă, pe proiectul tău personal | — |

Ordinea e fixă: fiecare fișă folosește piesele celei dinainte.

## Ce a făcut agentul (nu din raportul lui)

- `git log --oneline` și `git show --stat <hash>`, din terminalul tău, în fiecare repo atins;
- raportul lui comparat cu `git log` și cu `mvn verify` rulat de tine;
- „Gata când” din fișă, rulat de tine;
- regula: **raportul nu e dovadă**. Dacă o linie din raport nu se vede în `git log`, nu a fost făcută. Cu un skill preîncărcat în agent, rândul `Skill(...)` nu mai apare în sesiune: dovada că skill-ul a fost urmat sunt commit-urile cu mesajele lui.

## Un pas = un PR

- PR în fiecare repo atins (trusa; proiectul; `agentic-plugins` de la fișa 04), cu în descriere: promptul, ieșirile din „Gata când”, decizia ta.
- PR-ul se îmbină în `main` înainte de pasul următor: o piesă rămasă pe o ramură nu se vede când pornești Claude de altundeva.
- Mesajele de commit: în engleză, Conventional Commits.
- Până la fișa 04 PR-urile nu au CI: verificarea e „Gata când”, rulat de tine.

## Piese pe care le ai deja

Dacă ai deja un skill, un agent sau un hook care face ce cere pasul: îl aduci la standard cu `git mv` (nume, `description`, structură), nu faci unul nou lângă el. Păstrezi o regulă doar dacă o găsești în model. Ce ține de proiectul tău personal iese din piesă și se reia în `PROIECTUL-TAU.md`. Hook-urile rămân în limbajul pe care îl ai deja (Node sau Python).

## Windows

- Git Bash pentru toate comenzile; verifici `jq --version`, apoi `node --version` sau `python --version`, după limbajul hook-urilor tale (dacă `python` deschide Microsoft Store, dezactivezi aliasul din „App execution aliases” sau instalezi Python).
- `.gitattributes` din trusă forțează LF (`* text=auto eol=lf`); verifici cu `git ls-files --eol`: fișierele `.sh`, `.js`, `.py`, `.md` au `w/lf`.
- Scripturile care rulează comenzi în containere (`docker compose exec …`): `MSYS_NO_PATHCONV=1` în față, altfel Git Bash strică căile (`/opt/...`).
- `mvn`, nu `mvnw`.
- Docker Desktop pornit înainte de orice `mvn verify` (Testcontainers) și de `docker compose`.
- Funcția `code` din „setup comun” (`FEATURES.md` al proiectului) acoperă în acea sesiune comanda `code` a VS Code; deschizi VS Code din alt terminal.

## Pe disc

```
C:\projects-ai\                 rădăcina ta (alt nume e în regulă, fără spații)
  <folderul de lucru>\           folderul de lucru = repo-ul `agentic-toolkit`; Claude pornit mereu de aici
    CLAUDE.md  .gitignore  .gitattributes
    .claude\                    skills, agents, hooks, workflows, settings.json
    agentic-online-shop\                modelul, doar de citit
    agentic-online-school\              de construit
    agentic-online-library\             de construit
    probe-shop\                 clonă locală a modelului, pentru probe (fișa 00)
C:\agentic-plugins\             repo `agentic-plugins`, clonat abia la fișa 04
C:\agentic-docs\                repo `agentic-docs` (fișele)
```

- Trusa: `agentic-toolkit`, clonat într-un folder oricum numit; acela e folderul de lucru. Proiectele se clonează înăuntru, fără al doilea argument: `agentic-online-shop`, `agentic-online-school`, `agentic-online-library`. Lista albă din `.gitignore` le ignoră; fiecare e repo separat (`git -C agentic-online-school …`). Comenzile exacte sunt în `00-PORNIRE.md`.
- Fiecare proiect are `<proiect>-api`, `-ai`, `-client`, `-ops`, `-docs`. Modelul tău are UN singur client; același stack îl alegi și în `online-school` și `online-library`.
- Piesele și harta se comit direct din `.claude/` și `CLAUDE.md`, fără copiere. La fișa 04 piesele pleacă din `.claude/` în `agentic-plugins`, repo separat folosit din CI.
- `.claude/settings.local.json` (permisiunile tale, căi de pe mașină) nu se comite niciodată.

## `agentic-docs` nu se dă agentului

Acest repo conține greșelile plantate și răspunsurile așteptate. Dacă agentul le citește, probele nu mai dovedesc nimic. Îl citești pe GitHub sau îl clonezi în afara folderului de lucru (de exemplu `C:\agentic-docs`). Nu se dă agentului: fără `--add-dir`, fără copiere în folderul de lucru, fără lipit din el în prompt. Promptul îl scrii tu, din fișă, cu cuvintele tale.
