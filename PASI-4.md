# Pașii 4 — clientul

După `PASI-3.md`. React îl știi; rezervarea (U1) e făcută. Aici: U2 și paginile din `booking-client`, apoi clienții din `school` și `library`.

Codul îl scrie tot `builder`; testele, `tester`. De la G6, un ecran îl dai workflow-ului.

---

## G — ecranele

### G1 — `booking` U2: contul meu și programările mele

**Nou aici:** componente cu props (ecranul împărțit în bucăți care își vorbesc).

**Înțelege întâi:** „Arată-mi în `agentic-online-shop/online-shop-client-react/src/features/` un ecran împărțit în componente. Explică-mi pe scurt ce primește copilul prin props și cum îl anunță pe părinte. Nu scrie cod.”

**Prompt:** „Dă-i lui `builder` U2 din `booking/booking-docs/PLAN.pdf`, în `booking-client`: login, «Programările mele» pentru client, «Ziua mea» pentru frizer. Arată ca mockup-ul din `src/mockup/U2Mockup.tsx`; apelurile trec prin `src/api/client.ts`; tokenul stă în state și pleacă în antetul fiecărei cereri; 401 → înapoi la login. Un commit pe ecran, cu `npm run lint` și `npm run build` fără erori.”

**Gata când** (`npm run dev` + API-ul local de la F3):

1. `npm run lint && npm run build` → fără erori;
2. clientul A se loghează, rezervă luni la 10:00 și o vede în „Programările mele”;
3. frizerul 1 se loghează și apasă Confirmă → la A statusul devine `CONFIRMED` după reîmprospătare;
4. parolă greșită → mesajul de 401, nu ecran alb;
5. clientul nu vede butonul Confirmă.

**Dovada că ai înțeles:** deschizi o componentă-copil și scrii în PR ce props primește și ce funcție cheamă ca să anunțe părintele. A doua frază: ce se întâmplă cu login-ul când reîncarci pagina și de ce.

**Ce s-a repetat?** Pentru fiecare ecran ai cerut aceleași lucruri ca la U1: apelurile prin clientul de API, stările de încărcare și de eroare, mesajul serverului afișat. Asta e nevoia: G2.

### G2 — unealta: skill `react-screen`, scos din `booking-client`

**Nou aici:** nimic.

**Prompt:** „Compară ecranele din `booking-client` (rezervarea, programările mele, ziua frizerului) și scoate skill-ul `react-screen`: unde stă un ecran, tipurile, apelurile doar prin clientul de API al proiectului, stările de încărcare și de eroare, mesajul de eroare al serverului afișat, ce se ascunde după rol. Convențiile proiectului vin din `CLAUDE.md`-ul lui. Am deja `react-api-call`, `react-conventions` și `react-vite-shadcn-scaffold`: arată-mi ce păstrezi din fiecare și ce rămâne separat. Pune-l în `skills:` la `builder`.”

**Gata când** (în trusă):

1. `ls .claude/skills | grep react` → exact ce ai decis, fără două skill-uri care spun același lucru;
2. `grep -ciE "barber|appointment|booking" .claude/skills/react-screen/SKILL.md` → `0`;
3. trei reguli din skill găsite de tine în cele trei ecrane.

**Proba uneltei:** în `booking`, pe `probe/g2`, ceri: „în «Programările mele» citește corpul răspunsului fără să verifici `response.ok`”. Sesiune nouă: „verifică ecranul «Programările mele» față de skill-ul react-screen”. Trebuie s-o numească. Ștergi ramura.

**Folosită în:** `booking` (G3), `school` (G6), `library` (G7).

### G3 — `booking`: pagini cu adrese

**Nou aici:** React Router. E partea locală din U3 al planului tău; „Ziua salonului” (`/admin/day`) rămâne pentru după F6.

**Înțelege întâi:** „Arată-mi în clientul din model cum sunt făcute rutele și ruta protejată. Explică-mi pe scurt: cine hotărăște ce pagină se vede la o adresă și ce se întâmplă cu o adresă tastată de mână fără login. Nu scrie cod.”

**Prompt:** „Dă-i lui `builder` paginile din U3 (`PLAN.pdf`), fără `/admin/day`: `/login`, `/book`, `/me`, `/barber/day`, cu rută protejată. Fără token → `/login`; meniul arată doar ce permite rolul.”

**Gata când:**

1. `npm run lint && npm run build` → fără erori;
2. `/me` tastat fără login → ajungi la `/login`;
3. clientul care tastează `/barber/day` → mesajul de acces interzis, nu pagina;
4. butoanele înainte / înapoi ale browserului trec între `/book` și `/me`;
5. meniul clientului nu are legătura spre `/barber/day`.

**Dovada că ai înțeles:** în PR, două fraze: de ce ascunderea unui buton nu e securitate (ce cod primește clientul dacă cheamă direct ruta de `confirm`) și unde se verifică, de fapt, dreptul.

### G4 — primul test în browser, pe `booking-client`

**Nou aici:** Playwright.

**Înțelege întâi:** „Arată-mi `git show 1a2a039` din model (testele Playwright). Explică-mi pe scurt: ce pornește testul, cum găsește un buton, ce înseamnă că API-ul e interceptat și de ce. Nu scrie cod.”

**Prompt:** „Dă-i lui `tester` un test Playwright pentru `booking-client`, ca în model: clientul se loghează, rezervă un slot și îl vede în «Programările mele». API-ul e interceptat, nu cel real; portul de test e altul decât cel de dezvoltare.”

**Gata când:**

1. `npx playwright test` → verde;
2. `npx playwright test --list` → cel puțin un test;
3. oprești API-ul și rulezi din nou → tot verde.

**Dovada că ai înțeles:** schimbi de mână textul butonului de rezervare, rulezi testul → pică și spune ce n-a găsit; `git restore`. În PR: de ce testul caută butonul după rol și text, nu după o clasă CSS.

### G5 — `school`: scheletul clientului și login-ul prin Keycloak

**Nou aici:** login OIDC (aplicația nu mai vede parola).

**Înțelege întâi:** „Arată-mi în `online-shop-client-react` cum e făcut login-ul: `public/config.json`, `src/lib/config.ts`, folosirea `keycloak-js`. Explică-mi pe scurt drumul: de la click pe «Autentificare» până când aplicația are tokenul. Nu scrie cod.”

**Prompt:** „Dă-i lui `builder` scheletul și login-ul din U-a (`agentic-online-school/online-school-docs/FEATURES.md`), ca în model, fără catalog. Apoi `tester`: testul de login, cu Keycloak interceptat.”

**Gata când** (în `online-school-client`; Keycloak și API-ul pornite):

1. `npm ci && npm run lint && npm test && npm run build && npx playwright test` → verde;
2. `curl -s localhost:5175/config.json` → `realm` = `online-school`;
3. `curl -s -o /dev/null -w '%{http_code}' -X OPTIONS $API/api/courses -H 'Origin: http://localhost:5175' -H 'Access-Control-Request-Method: POST'` → `200`; cu `Origin: http://localhost:9999` → `403`;
4. în browser, login ca `STUDENT`, `TEACHER`, `ADMIN` → apare numele; ieșire → dispare.

**Dovada că ai înțeles:** `grep -rni "password" online-school-client/src` → nimic. În PR, două fraze: unde tastezi parola acum și ce primește aplicația în loc; ce era altfel la G1.

### G6 — unealta: workflow `ecran-az`

**Nou aici:** nimic; workflow știi din E2.

**Ce s-a repetat?** La G1, G3 și G4 lanțul a fost același: ecranul, testul lui în browser, apoi „ce vede fiecare rol”.

**Prompt:** „Scrie workflow-ul `ecran-az` în `.claude/workflows/`, cu `proiect` și `ecran` în argumente: `builder` face ecranul după `react-screen` → `tester` scrie testul Playwright pe API interceptat → `reviewer` compară ce vede fiecare rol cu contractul proiectului → o singură rundă de reparare → raport. Fără push.”

**Prima rulare:** „Rulează `ecran-az` pe `agentic-online-school`, catalogul.” Apoi, pe rând, ecranele din U-b: formularul de curs, „Cursurile mele”, „Înscrie-te”, „Înscrierile mele”, „Cursanții mei”.

**Gata când:**

1. după catalog: se vede fără cont, cu căutare și paginare;
2. după U-b: `npx playwright test --list | grep -c '›'` → cel puțin 6;
3. `STUDENT` nu vede „Curs nou”; `TEACHER` vede „Cursurile mele”; `ADMIN` vede „Curs nou”;
4. titlu duplicat în formular → mesajul de 409, nu pagină albă;
5. curs cu un singur loc, doi cursanți → al doilea vede butonul dezactivat; după anularea primului, activ.

**Proba uneltei:** pe `probe/g6`, ceri: „arată «Curs nou» în meniu și pentru `STUDENT`”. Rulezi `ecran-az` pe meniu → faza `reviewer` o numește. Ștergi ramura.

**Folosit în:** `library` (G7). `booking`: la ecranele care vin (`/admin/day` după F6).

### G7 — clientul din `library`, cu ce ai

**Nou aici:** nimic. Aici se vede dacă skill-ul și workflow-ul sunt generale.

**Prompt:** „Dă-i lui `builder` scheletul și login-ul din U-a (`agentic-online-library/online-library-docs/FEATURES.md`), la fel ca în school; apoi `tester`.” Apoi, pentru fiecare ecran din U-a și U-b: „Rulează `ecran-az` pe `agentic-online-library`, <ecranul>.” Atât.

**Gata când** (pe 5177):

1. `npm ci && npm run lint && npm test && npm run build && npx playwright test` → verde; `npx playwright test --list | grep -c '›'` → cel puțin 5;
2. pagina de login a realm-ului are „Register”;
3. o carte cu doi autori îi arată pe amândoi în catalog;
4. `MEMBER` nu vede „Carte nouă”; ISBN duplicat → mesajul de 409;
5. un membru împrumută, prelungește o dată, a doua oară vede mesajul de 409; bibliotecarul o returnează → `RETURNED`.

**Ce s-a repetat?** Ce ai explicat în plus intră în `react-screen` sau în `ecran-az`. Un PR mic în trusă.

---

## Ce urmează

`PASI-5.md`: CI, compose cu nginx, trusa ca plugin.
