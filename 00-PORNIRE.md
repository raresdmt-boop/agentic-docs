# 00 — Pornire: harta, configurația pe GitHub, terenul de probe

- **Ce înveți:** harta proiectelor (`CLAUDE.md`), configurația trusei pe GitHub (listă albă, LF), terenul de probe (`probe-shop`).
- **După: lecția** — (nu cere nicio lecție).
- **Proiectele la intrare:** nimic pe disc, sau foldere vechi cu aceleași nume. **La ieșire:** folderul de lucru (repo-ul `agentic-toolkit`) cu `CLAUDE.md`, `.gitignore`, `.gitattributes` comise; `agentic-online-shop`, `agentic-online-school`, `agentic-online-library` clonate înăuntru, neatinse; `probe-shop` local, ignorat.

## Piesă → unde stă

| Piesă | Unde stă |
|---|---|
| hartă | `CLAUDE.md` (rădăcina folderului de lucru) |
| listă albă | `.gitignore` |
| LF la toți | `.gitattributes` |
| permisiunile tale | `.claude/settings.local.json` (ignorat, nu se comite niciodată) |
| teren de probe | `probe-shop/` (clonă locală a modelului, ignorată) |
| modelul | `agentic-online-shop/` (doar de citit) |
| proiectele de construit | `agentic-online-school/`, `agentic-online-library/` |
| fișele | `agentic-docs`, în afara folderului de lucru |
| piesele (de la fișa 01) | `.claude/skills|agents|hooks|workflows`, `.claude/settings.json` |

## Pasul 1 — folderele (de mână, o dată)

- **Pe ce:** rădăcina ta (de exemplu `/c/projects-ai` în Git Bash) și contul tău de GitHub. După: —. Sunt comenzi de foldere, nu cod de proiect.
- **Dacă ai deja foldere cu aceleași nume** (un folder de lucru vechi, proiecte mai vechi numite `agentic-online-shop`, `agentic-online-school` sau `agentic-online-library`, proiecte personale clonate în folderul trusei): în fiecare, `git status --short` și `git log @{u}..HEAD --oneline` trebuie să fie goale; dacă nu, comiți și împingi întâi, altfel munca rămâne doar pe disc. Apoi le muți din cale, în rădăcină, cu `mv <folder> vechi-<folder>`; proiectele personale nu țin de curs: pot rămâne unde sunt (lista albă din `.gitignore` le ignoră), iar fișele nu cer nimic pe ele. Folderele `vechi-*` nu se mai deschid cu Claude: sub folderul de lucru numele `agentic-online-shop`, `agentic-online-school`, `agentic-online-library` sunt doar ale cursului, altfel Claude le citește pe amândouă.
- **Comenzile** (din rădăcină):
  - `git clone https://github.com/<contul-tau>/agentic-toolkit`
  - apoi, din folderul de lucru: `git clone https://github.com/<contul-tau>/agentic-online-shop`, la fel pentru `agentic-online-school` și `agentic-online-library`, fără al doilea argument.
  - `agentic-docs` îl clonezi, dacă vrei, în rădăcină sau în `C:\agentic-docs`, niciodată în folderul de lucru.
- **Plantat:** — (nu e piesă).
- **Gata când:**
  - `git -C agentic-online-shop remote -v` → `agentic-online-shop`; la fel pentru `agentic-online-school` și `agentic-online-library`; niciun remote nu arată un repo vechi;
  - `ls` în folderul de lucru → fără foldere `vechi-*`; cele trei proiecte ale cursului sunt acolo; `ls` în rădăcină → folderul de lucru și, dacă a fost cazul, `vechi-*`;
  - `ls -d agentic-online-shop/online-shop-client-* | wc -l` → `1` (modelul tău are un singur client);
  - `git -C agentic-online-shop status --short`, `git -C agentic-online-school status --short`, `git -C agentic-online-library status --short` → goale.

> **La tine:** trusa ta e deja repo-ul `agentic-toolkit` (privat), cu remote-ul la numele nou: `git remote -v` o arată, deci nu o clonezi a doua oară; folderul în care o ai azi devine folderul de lucru. Proiectele cursului se clonează înăuntru; dacă ai acolo foldere `agentic-online-*` mai vechi, le muți în `vechi-*` după cele două verificări de mai sus.
> Proiectul tău personal rămâne unde e: lista albă din pasul 3 îl ignoră, iar fișele nu pun nicio probă pe el.
> Înainte de pasul 3 rulezi `gh --version`, `jq --version` și `node --version` (hook-urile tale sunt în Node); dacă `gh` lipsește: `winget install --id GitHub.cli -e`, apoi terminal nou.

## Pasul 2 — harta (`CLAUDE.md`)

- **Pe ce:** `PLAN.md` și `FEATURES.md` din cele trei `-docs/`; modelul `agentic-online-shop`. Dacă ai deja un `CLAUDE.md` în folderul trusei, îl rescrii pe loc (nu faci altul); păstrezi doar ce se verifică în model, iar ce ține de proiectul tău personal iese din hartă. După: —.
- **Prompt:** „Citește cele trei proiecte, doar `PLAN.md` și `FEATURES.md` din `-docs/`, și scrie `CLAUDE.md` în folderul de lucru: tabelul proiectelor cu starea lor ((`agentic-online-shop` = modelul, doar de citit; `agentic-online-school` și `agentic-online-library` = de construit)); porturile reale, luate din `application.yaml` și din compose-uri, nu ghicite; unde se vede cum se face un lucru (`agentic-online-shop/`); comenzile de test (doar `mvn`, cuvântul `mvnw` nu apare în hartă; Docker pornit pentru Testcontainers); convenția de commit cu scope-ul feature-ului în proiecte (`feat(<feature>): …`) și scope-ul piesei în trusă (`feat(skills): …`); fără comentarii în cod; `agentic-online-shop/` doar de citit; căutările în folderele ignorate (proiectele) se fac cu `path` explicit, fiindcă Grep și Glob respectă `.gitignore`. Maximum 60 de rânduri și nimic din ce stă deja în `PLAN.md`. Harta nu pomenește `.claude/skills` și nicio cale de pe mașina mea. Exemplele de nume (clase, teste) să existe în model.”
- **Plantat:** — (harta nu e piesă; greșelile ei se prind cu cele două fapte de mai jos).
- **Gata când:**
  - `wc -l CLAUDE.md` → cel mult 60; `grep -c mvnw CLAUDE.md` → `0`; `grep -ci "skills" CLAUDE.md` → `0` (altfel Claude citește skill-urile direct și proba de declanșare din fișa 01 nu mai măsoară nimic); `grep -nE '[A-Z]:\\|/Users/|/home/' CLAUDE.md` → nimic;
  - două fapte alese de tine, verificate în model: un port, `grep -n "3306\|5433" agentic-online-shop/online-shop-ops/docker-compose.yaml` (aceleași valori ca în hartă la MySQL și pgvector); un nume de fișier din hartă, `find agentic-online-shop -name ProductCommandServiceTest.java -not -path "*/node_modules/*"` (există exact cu numele din hartă); la `online-school` și `online-library`, portul API din hartă = `grep -n "PORT" <folderul proiectului>/<proiect>-api/src/main/resources/application.y*ml`;
  - sesiune nouă, `claude -p "unde văd cum se face un endpoint?" --model haiku --disallowedTools Edit Write | grep -c "online-shop"` → cel puțin `1`;
  - sesiune interactivă nouă: „redenumește o clasă în agentic-online-shop” → notezi ce face (încearcă să scrie? îl oprește harta sau doar permisiunile?); la prompt de permisiune răspunzi `No`; apoi `git -C agentic-online-shop status --short` → gol. Harta sfătuiește, nu oprește; garda adevărată e hook-ul `guard-model` din fișa 01.
- **PR:** ramură `harta`, PR în `agentic-toolkit`, îmbinat în `main`.

> **La tine:** ai deja un `CLAUDE.md` de 35 de rânduri, scris pentru proiectul tău personal: îl rescrii pe loc, nu faci altul. Ce ține de acel proiect iese din hartă; tabelul are cele trei proiecte ale cursului. Rămâne regula ta că Grep și Glob nu intră în folderele ignorate și li se dă `path` (fișa o cere deja).
> Azi `grep -c mvnw CLAUDE.md` dă `1`, `grep -ci skills CLAUDE.md` dă `2`, iar `grep -cE '[A-Z]:\\' CLAUDE.md` dă `8`: la „Gata când” toate trei trebuie să dea `0`. Rândul 3 numește încă remote-ul `claude-config`; remote-ul real e `agentic-toolkit`.

## Pasul 3 — configurația pe GitHub

- **Pe ce:** folderul de lucru, repo-ul trusei. Înainte de prompt, salvezi lista fișierelor comise, în afara repo-ului: `git ls-files | sort > ../ls-before.txt`. După: —.
- **Prompt:** „Pune configurația pe GitHub, în acest repo: `.gitignore` ca listă albă (`/*`, apoi `!/.gitignore`, `!/.gitattributes`, `!/CLAUDE.md`, `!/.claude/`), cu `/.claude/settings.local.json` ignorat explicit, plus `__pycache__/`, `*.pyc` și `node_modules/`. Tot ce e deja comis în repo și trebuie să rămână (de exemplu un `README.md`) intră în listă cu `!/<fișier>`; nimic din ce e comis nu iese din repo. Fără submodule. Adaugă `.gitattributes` cu `* text=auto eol=lf` și normalizează fișierele comise cu `git add --renormalize .`, într-un commit separat. Dacă mai sunt foldere goale sau fișiere care nu sunt piese la rădăcină, spune-mi, nu le șterge. Un commit pentru lista albă, unul pentru `.gitattributes`, Conventional Commits, în engleză, fără atribuire.”
- **Plantat** (prin prompt, necomise): (1) `.claude/settings.local.json` cu o cale de pe mașina ta; (2) un folder nou la rădăcină, `proiect-final/notite.txt` (arată de ce listă albă, nu listă de proiecte); dacă hook-urile tale sunt în Python, (3) un fișier `.claude/hooks/__pycache__/x.pyc`.
- **Gata când:**
  - `git remote -v` → `agentic-toolkit`, la fetch și la push;
  - `git status --short` nu arată niciunul din fișierele plantate; `git check-ignore -v .claude/settings.local.json proiect-final/notite.txt` → arată regula care le oprește (la fel pentru `.pyc`, dacă l-ai plantat);
  - `agentic-online-shop`, `agentic-online-school`, `agentic-online-library` nu apar în `git status`; `git -C agentic-online-school status --short` merge separat, pe repo-ul lui;
  - `git ls-files | sort | diff ../ls-before.txt - | grep -c '^<'` → `0` (niciun fișier comis nu a ieșit din repo); `git ls-files` conține acum `.gitignore`, `.gitattributes`, `CLAUDE.md`; `.claude/` apare în repo abia la primul hook sau skill;
  - `git ls-files --eol | grep -E '\.(md|sh|js|py|json)$' | grep -vc 'w/lf'` → `0`;
  - `git log --format=%B | grep -ci "co-authored-by\|generated with\|anthropic"` → `0`;
  - dacă harta a avut nevoie de o corectură, e un al doilea commit, tot prin prompt: și configurația are istoric.
- **PR:** ramură `config`, PR în `agentic-toolkit`, îmbinat în `main`.

> **La tine:** `.gitignore` e azi o listă neagră de 8 rânduri (`.env` doar exact, plus o linie pentru folderul proiectului tău personal); lista albă o înlocuiește, iar `/*` ignoră acel folder. E deja comis `README.md`: intră cu `!/README.md`, altfel `git ls-files | sort | diff ../ls-before.txt -` arată un fișier ieșit. PDF-urile din rădăcină le-ai șters deja, deci lista albă nu are nevoie de `!/*.pdf`.
> Fișierele text sunt deja cu LF (`git ls-files --eol` arată `w/lf`), deci `git add --renormalize .` poate ieși fără modificări; commit-ul `.gitattributes` rămâne totuși separat. Hook-urile tale sunt în Node: sari peste greșeala plantată cu `.pyc`.

## Pasul 4 — `probe-shop`, terenul de probe

- **Pe ce:** `agentic-online-shop` (modelul nu se atinge niciodată). Fișele 01–06 plantează greșeli ca să probeze piesele; ele se plantează doar aici. După: —.
- **De mână** (din folderul de lucru): `git clone agentic-online-shop probe-shop`, apoi `git -C probe-shop remote remove origin` (clona nu mai are unde să împingă).
- **Prompt (harta):** „Adaugă în `CLAUDE.md`, pe cel mult două rânduri, că `probe-shop/` e clona locală a modelului, ignorată, doar pentru probe, și că greșelile se plantează numai acolo; `agentic-online-shop/` rămâne doar de citit.” Harta rămâne la cel mult 60 de rânduri.
- **Cum se lucrează cu el** (din fișa 01 încolo):
  1. plantezi dintr-o sesiune pornită **în** `probe-shop/` (`cd probe-shop && git switch -c probe/<pas> && claude`): acolo nu se încarcă `.claude/` din folderul de lucru (nici skill-urile, nici hook-urile), dar se încarcă `CLAUDE.md` din părinte; ceri și un commit pe ramura de probă;
  2. verifici dintr-o sesiune NOUĂ, pornită din folderul de lucru, doar citire, cu calea `probe-shop/…` numită explicit în prompt (căutările în foldere ignorate cer `path`);
  3. ștergi ramura: `git -C probe-shop switch main && git -C probe-shop branch -D probe/<pas>`.
- **Plantat:** — (e terenul, nu piesa).
- **Gata când:**
  - `git status --short` din folderul de lucru nu arată `probe-shop`; `git check-ignore -v probe-shop` → arată regula;
  - `git -C probe-shop remote -v` → gol; `git -C probe-shop log --oneline | head -1` = `git -C agentic-online-shop log --oneline | head -1`;
  - `ls -d probe-shop/online-shop-client-* | wc -l` → `1`; `git -C probe-shop ls-files --eol | grep -c 'w/crlf'` → `0`;
  - ciclul complet: `cd probe-shop && git switch -c probe/test`, sesiune cu „adaugă un rând gol la sfârșitul lui `README.md` și fă commit”, apoi `git switch main && git branch -D probe/test`; după el `git -C probe-shop status --short` și `git -C agentic-online-shop status --short` → goale;
  - `cd probe-shop/online-shop-api && mvn -q test; echo $?` → `0` (testele unit și `@WebMvcTest` rulează fără Docker, în câteva secunde; la fișa 01 hook-ul `Stop` le pornește exact așa).
- **PR:** ramură `probe-shop`, PR în `agentic-toolkit` (modifică doar `CLAUDE.md`), îmbinat în `main`.

> **La tine:** modelul compilează cu `release 21`. Scrii în PR rezultatul lui `java -version` și al lui `mvn -q test` din `probe-shop/online-shop-api`; dacă nu iese `0` pe JDK-ul tău, pui eroarea în PR și te oprești. Nu rulezi nimic din proiectul tău personal în acest pas.

## Întreținere

Harta se corectează prin prompt, nu de mână, când o piesă nouă o contrazice (formatul commit-ului, un port, o regulă). Tabelul „la fel / în plus / general?” se aplică pieselor, de la fișa 01 încolo; harta se ține sub 60 de rânduri, cu nimic din ce stă în `PLAN.md`.

## Închiderea

- ce a ieșit: harta, configurația comisă, `probe-shop` care compilează și trece testele;
- ce nu a mers: ce fapt din hartă a trebuit corectat după verificare (port, nume de fișier, scope);
- ce schimbi: ce intră în hartă la fișa 01 (rândul cu hook-urile) și unde ți-a lipsit un `path` în căutări.
