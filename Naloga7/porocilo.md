# Poročilo – Naloga 7: Načrtovanje presoje kakovosti (ISO/IEC 25040 in ISO/IEC 25010:2023)

- **Predmet presoje:** Spletna platforma **FixItNow** (zaledje Java 25 / Spring Boot 3.5.14 / Spring Security 6, baza PostgreSQL 16 v Dockerju na vratih `5433`, odjemalec React 19 / TypeScript / Vite na `localhost:5173`).
- **Ekipa:** Jan Mrkonjič, Luka Grobelnik, Alan Labaš.
- **Namen in raven strogosti (ISO/IEC 25040 – Korak 1):** Priprava objektivnega načrta presoje kakovosti pred produkcijsko izdajo za odločitev *Go/No-Go* (visoka strogost za varnost in funkcionalno pravilnost zaradi osebnih, GPS in bančnih podatkov IBAN/BIC; srednja strogost za ostale karakteristike).
- **Obseg:** Zajeti so le koraki 1–3 postopka ISO/IEC 25040; **meritve se v tej nalogi še ne izvedejo**.

---

## 1. Izbor in utemeljitev karakteristik kakovosti (ISO/IEC 25010:2023)

Izbrali smo **4 karakteristike** s po **3 podkarakteristikami** (12 metrik, enakomerno 4 na člana):

| Karakteristika (ISO/IEC 25010:2023) | Podkarakteristike in ID metrik | Odgovorni član | Utemeljitev izbire za FixItNow |
| :--- | :--- | :--- | :--- |
| **Funkcionalna ustreznost** (*Functional suitability*) | *Functional completeness* (`M-FS-1`), *Functional correctness* (`M-FS-2`), *Functional appropriateness* (`M-FS-3`) | Jan (`M-FS-1`), Luka (`M-FS-2`), Alan (`M-FS-3`) | Temeljni pogoj za uporabnost tržnice je popolno in pravilno delovanje celotnega toka zahtevka (`F-01`–`F-08`). |
| **Varnost** (*Security*) | *Confidentiality* (`M-SE-1`), *Integrity* (`M-SE-2`), *Resistance* *(nova v 2023)* (`M-SE-3`) | **Jan Mrkonjič** | Sistem obdeluje domače naslove, GPS lokacije, opise okvar in podatke IBAN/BIC ter izpostavlja javne REST API-je (`/api/v1/providers/search`, `/api/v1/auth/login`). |
| **Zmogljivostna učinkovitost** (*Performance efficiency*) | *Time behaviour* (`M-PE-1`), *Resource utilization* (`M-PE-2`), *Capacity* (`M-PE-3`) | **Luka Grobelnik** | Prostorsko iskanje, BCrypt prijava in omejen bazen povezav HikariCP (`maximum-pool-size = 10`) so neposredna ozka grla ob sočasni rabi. |
| **Zanesljivost** (*Reliability*) | *Faultlessness* *(preimenovana v 2023)* (`M-RE-1`), *Fault tolerance* (`M-RE-2`), *Recoverability* (`M-RE-3`) | **Alan Labaš** | Zaledje in PostgreSQL tečeta v ločenih procesih/zabojnikih, zato sta delovanje brez napak in hitro okrevanje po izpadu baze ključna. |

**Izključene karakteristike (5):** *Compatibility* (izolirano Docker/brskalniško okolje brez zunanjih API-jev v lokalnem testu), *Interaction capability* (zahteva empirično testiranje z zunanjimi uporabniki), *Maintainability* (že obravnavana v Nalogah 1 in 2 na ravni kode), *Flexibility* (ciljna platforma je fiksna), *Safety* (spletna tržnica ne more neposredno ogroziti življenja ali okolja).

---

## 2. Metrike, način merjenja in mejne vrednosti (ISO/IEC 25040 – Korak 2)

### 2.1 Ocenjevalna lestvica in pravila združevanja
Vsaka metrika dobi oceno na 3-stopenjski lestvici: **2 – Sprejemljivo**, **1 – Pogojno sprejemljivo**, **0 – Nesprejemljivo**.
- **Blokirni kriteriji:** `M-SE-1`, `M-SE-2` in `M-FS-2`. Ocena `0` na katerikoli blokirni metriki pomeni samodejno oceno **Nesprejemljivo (No-Go)** za karakteristiko in celoten sistem.
- **Združevanje na karakteristiko** (povprečje $\bar{O}_K$ treh metrik): *Sprejemljivo* ($\bar{O}_K \ge 1{,}67$, brez ocene `0`), *Pogojno sprejemljivo* ($1{,}00 \le \bar{O}_K < 1{,}67$ brez blokirne `0`), *Nesprejemljivo* ($\bar{O}_K < 1{,}00$ ali blokirna `0`).
- **Združevanje na sistem** (povprečje $\bar{O}_S$ vseh 12 metrik): *Sprejemljivo* (vse blokirne = `2`, nobena `0`, $\bar{O}_S \ge 1{,}67$), *Pogojno sprejemljivo* (brez blokirne `0`, $\bar{O}_S \ge 1{,}00$, največ 1 karakteristika *Nesprejemljivo*), *Nesprejemljivo* (sicer).

### 2.2 Funkcionalna ustreznost (*Functional suitability*)

#### `M-FS-1` – *Functional completeness* (Jan Mrkonjič)
- **Metrika (ISO/IEC 25023 – *FCo-1*):** $X_{\text{FC}} = \left(1 - \frac{A}{B}\right) \times 100\,\%$, kjer je $A$ število manjkajočih podzahtev, $B = 24$ pa število opredeljenih podzahtev v sklopih `F-01`–`F-08` iz `Naloga3/porocilo.md` (po 3 jedrne podzahteve na sklop: avtentikacija/2FA, iskanje/priljubljeni, oddaja/preklic zahtevka, življenjski cikel/račun/ocene, klepet/obvestila, profil/izbris računa, koledar/IBAN/izplačila, skrbniška plošča).
- **Način merjenja:** Matrika sledljivosti zahtev (RTM) med `F-01`–`F-08`, uporabniškim vmesnikom (`localhost:5173`), REST/STOMP končnimi točkami (`localhost:8080`) in bazo PostgreSQL. Podzahteva šteje kot implementirana le, če je dostopna v UI in vztrajna v bazi.
- **Mejne vrednosti:** **2:** $X_{\text{FC}} = 100\,\%$ ($A = 0$) · **1:** $90\,\% \le X_{\text{FC}} < 100\,\%$ (manjkajo le nekritične funkcije; jedrni sklopi `F-01`, `F-03`, `F-04`, `F-08` so 100 %) · **0:** $X_{\text{FC}} < 90\,\%$ ali manjka katera jedrna podzahteva.

#### `M-FS-2` – *Functional correctness* (Luka Grobelnik) *(blokirna)*
- **Metrika (ISO/IEC 25023 – *FCr-1*):** $X_{\text{FCr}} = \left(1 - \frac{N_{\text{err}}}{N_{\text{total}}}\right) \times 100\,\%$, kjer je $N_{\text{err}}$ število neuspešnih preverjanj pričakovanih izhodov, $N_{\text{total}}$ pa skupno število preverjanj v vseh 9 funkcionalnih scenarijih `TS-01`–`TS-09` in zalednih testih poslovne logike; ločeno beležimo število kritičnih domenskih napak $N_{\text{crit}}$ (napačna validacija IBAN MOD-97 ali zneska računa $\ge 1{,}00$ €, neveljaven prehod stanja zahtevka, napačno prostorsko filtriranje/razvrščanje ali dovoljena ocena brez zaključenega zahtevka).
- **Način merjenja:** Izvedba vseh 9 scenarijev iz `Naloga3/porocilo.md` in `Naloga5/porocilo.md` proti živemu zaledju (Playwright `frontend/e2e/ts01..ts06` z `USE_LIVE_BACKEND=true`, Cypress `frontend/cypress/e2e/ts07..ts09` oz. ročni protokol po ISO/IEC/IEEE 29119-3 na čisti bazi s `seed_api.py`) ter zagon zalednih testov enot (`./mvnw test` v `backend/`, npr. `GeoUtilsTest`, `IbanValidatorTest`, `TicketServiceTest`, `ReviewServiceImplTest`, `ProviderSearchServiceImplTest`).
- **Mejne vrednosti:** **2:** $X_{\text{FCr}} = 100\,\%$ in $N_{\text{crit}} = 0$ · **1:** $95\,\% \le X_{\text{FCr}} < 100\,\%$ in $N_{\text{crit}} = 0$ (le nekritična odstopanja prikaza ali besedila brez vpliva na poslovna pravila) · **0:** $X_{\text{FCr}} < 95\,\%$ ali $N_{\text{crit}} \ge 1$.

#### `M-FS-3` – *Functional appropriateness* (Alan Labaš)
- **Metrika (ISO/IEC 25023 – *FAp-1*):** $X_{\text{FAp}} = \left(1 - \frac{N_{\text{obvoz}}}{N_{\text{ciljev}}}\right) \times 100\,\%$, kjer je $N_{\text{ciljev}} = 9$ število jedrnih uporabniških ciljev iz kataloga `TS-01`–`TS-09` (`Naloga3/porocilo.md`, pokritost `F-01`–`F-08` in vlog `CUSTOMER`, `PROVIDER`, `ADMIN`), $N_{\text{obvoz}}$ pa število ciljev, ki jih uporabnik v grafičnem vmesniku ne more dokončati brez ročnega ali tehničnega obvoza (npr. neposrednega klica REST API-ja ali ročnega vnosa URL-ja).
- **Način merjenja:** Strukturiran pregled izvedljivosti vseh 9 tokov `TS-01`–`TS-09` po kontrolni listi v spletnem vmesniku (`localhost:5173`) proti živemu zaledju (`localhost:8080`, čista baza s `seed_data.sql` in `seed_api.py`, brez `MockBackend`/`cy.intercept` obvozov), podprt z E2E skriptami Playwright (`frontend/e2e/ts01..ts06`) in Cypress (`frontend/cypress/e2e/ts07..ts09`), s posebnim preverjanjem korakov, kot sta vklop 2FA na `/profile/edit` (`TS-04`) in prenos PDF računa (`TS-02`).
- **Mejne vrednosti:** **2:** $X_{\text{FAp}} = 100\,\%$ (`9/9` ciljev izvedljivih v UI brez obvozov) · **1:** $80\,\% \le X_{\text{FAp}} < 100\,\%$ (`8/9`, tj. $88{,}9\,\%$ – največ en pomožni cilj zahteva obvoz, jedrni tržnični tok deluje neposredno) · **0:** $X_{\text{FAp}} < 80\,\%$ ($\le 7/9$ – dva ali več ciljev zahtevata obvoz ali sta v UI nedokončljiva).

### 2.3 Varnost (*Security*) – Jan Mrkonjič

#### `M-SE-1` – *Confidentiality* *(blokirna)*
- **Metrika (ISO/IEC 25023 – *SCo-1*):** $X_{\text{conf}} = \frac{A_{\text{conf}}}{B_{\text{conf}}} \times 100\,\%$ (delež uspešno preprečenih poskusov nepooblaščenega branja s `401`/`403`) ter število kritičnih razkritij tujih podatkov $N_{\text{IDOR}}$.
- **Način merjenja:** Avtomatizirani DAST testi z dvema sejama (*Stranka A* in *B*) v `naloga4/fixitnow_security_test.py`: dostop brez JWT (`GET /api/tickets`, `/api/v1/users/me`), horizontalni IDOR (`GET /api/tickets/{victimId}`), vertikalna eskalacija (`GET /api/v1/admin/users`, `GET /api/tickets/nearby`), *User Enumeration* (`POST /api/v1/auth/forgot-password`), izpostavljenost `/swagger-ui/index.html` ter pregled `SecurityConfig.java`.
- **Mejne vrednosti:** **2:** $X_{\text{conf}} = 100\,\%$ in $N_{\text{IDOR}} = 0$ · **1:** $85\,\% \le X_{\text{conf}} < 100\,\%$ in $N_{\text{IDOR}} = 0$ (le nizkotvegana konfiguracijska odstopanja, npr. odprt `/swagger-ui` v dev profilu ali `500` ob sicer blokiranem dostopu) · **0:** $X_{\text{conf}} < 85\,\%$ ali $N_{\text{IDOR}} \ge 1$.

#### `M-SE-2` – *Integrity* *(blokirna)*
- **Metrika (ISO/IEC 25023 – *SIn-1*, *SIn-2*):** $X_{\text{int}} = \frac{A_{\text{int}}}{B_{\text{int}}} \times 100\,\%$ (delež uspešno blokiranih poskusov injiciranja, ponarejanja žetonov in nepooblaščenih mutacij) ter število uspešnih manipulacij podatkov ali žetonov $N_{\text{tamper}}$.
- **Način merjenja:** `naloga4/fixitnow_security_test.py` (`SEC-01` SQLi/fuzzing na `/api/v1/providers/search` in `/api/v1/auth/login`; `SEC-02` XSS/HTML v `POST /api/tickets` in `PATCH /api/v1/users/me`; `SEC-03` JWT `alg: none`, spremenjen `role: ADMIN`, preklic tujega zahtevka `POST /api/tickets/{victimId}/cancel`; `SEC-05` CORS preflight in glave `nosniff`, `X-Frame-Options`, `CSP`) ter **OWASP ZAP 2.17.0** (`zap-baseline.py` v Dockerju).
- **Mejne vrednosti:** **2:** $X_{\text{int}} = 100\,\%$ in $N_{\text{tamper}} = 0$ · **1:** $80\,\% \le X_{\text{int}} < 100\,\%$ in $N_{\text{tamper}} = 0$ (brez sprememb v bazi ali obvoza JWT; le vrzeli sekundarne obrambe, npr. manjkajoč `CSP` ali nefiltriran HTML ob React ubežanju) · **0:** $X_{\text{int}} < 80\,\%$ ali $N_{\text{tamper}} \ge 1$.

#### `M-SE-3` – *Resistance* *(nova v ISO/IEC 25010:2023)*
- **Metrika:** (1) Prag sprožitve zaščite pred brute-force $K_{\text{bf}}$ (število zaporednih napačnih poskusov do `HTTP 429`/`423` na `/login` in `/2fa/verify` ob ohranjeni dostopnosti `GET /api/v1/public/stats`); (2) število znanih ranljivosti v odvisnostih s **CVSS v3.1 $\ge 7{,}0$** ($N_{\text{CVE}}$).
- **Način merjenja:** `naloga4/fixitnow_security_test.py` (`SEC-04.1` – 20 poskusov brute-force na `POST /api/v1/auth/login` in razširitev na `POST /api/v1/auth/2fa/verify`), **OWASP ZAP 2.17.0** (`Retire.js`), `npm audit --json` (`frontend/`) in **OWASP Dependency-Check** (`backend/pom.xml`).
- **Mejne vrednosti:** **2:** $K_{\text{bf}} \le 10$ na obeh točkah (brez izpada javnih točk) in $N_{\text{CVE(High/Crit)}} = 0$ · **1:** delna zaščita ($11 \le K_{\text{bf}} \le 20$ ali le na eni točki) ali $1 \le N_{\text{CVE(High)}} \le 2$ ob $N_{\text{CVE(Crit)}} = 0$ · **0:** $K_{\text{bf}} > 20$ na obeh točkah ali $N_{\text{CVE(Crit)}} \ge 1$ ali $N_{\text{CVE(High)}} \ge 3$ ali izpad storitve.

### 2.4 Zmogljivostna učinkovitost (*Performance efficiency*) – Luka Grobelnik

#### `M-PE-1` – *Time behaviour*
- **Metrika (ISO/IEC 25023 – *PTb-1*, *PTb-2*):** 95. percentil splošnega odzivnega časa $T_{p95}$ (`http_req_duration`) ter $p(95)$ po treh kritičnih skupinah končnih točk: prostorsko iskanje $T_{\text{search},p95}$ (`GET /api/v1/providers/search`), prijava z BCrypt $T_{\text{login},p95}$ (`POST /api/v1/auth/login`) in ustvarjanje zahtevka $T_{\text{ticket},p95}$ (`POST /api/tickets`) pri profilu normalne in dnevne vršne obremenitve (`load`, do 50 VUs).
- **Način merjenja:** Izvedba obremenitvenega testa z **Grafana k6** (`PROFILE=load k6 run naloga4/fixitnow_k6_test.js`, stopnje `0 → 20 → 50 → 0 VUs`) na ponastavljeni bazi s `seed_api.py`, ki ločeno zbira `http_req_duration` ter prilagojene trende `search_duration`, `login_duration` in `create_ticket_duration`.
- **Mejne vrednosti:** **2:** $T_{p95} < 500\text{ ms}$ ter $T_{\text{search},p95} < 350\text{ ms}$, $T_{\text{login},p95} < 800\text{ ms}$ in $T_{\text{ticket},p95} < 600\text{ ms}$ · **1:** $500\text{ ms} \le T_{p95} \le 1000\text{ ms}$ (ali prekoračitev pri največ eni skupini za $\le 50\,\%$, pri čemer $T_{\text{login},p95} \le 1200\text{ ms}$) · **0:** $T_{p95} > 1000\text{ ms}$ ali $T_{\text{search},p95} > 700\text{ ms}$ ali $T_{\text{login},p95} > 1200\text{ ms}$ ali $T_{\text{ticket},p95} > 1000\text{ ms}$.

#### `M-PE-2` – *Resource utilization*
- **Metrika (ISO/IEC 25023 – *PRu-1*, *PRu-2*):** Povprečna in vršna zasedenost procesorja ($U_{\text{CPU}}$) ter pomnilnika / JVM kopice ($U_{\text{RAM}}$) za proces zaledja `java` (Spring Boot) in zabojnik `backend_postgres`, ter zasedenost bazena povezav **HikariCP** $U_{\text{DB}} = \frac{C_{\text{active}}}{C_{\text{max}}} \times 100\,\%$ ($C_{\text{max}} = 10$ v `backend/src/main/resources/application.yml`) in število napak izčrpanja povezav $N_{\text{pool}}$ (`SQLTransientConnectionException`) med obremenitvenim testom (`load`, 50 VUs).
- **Način merjenja:** Med zagonom `PROFILE=load k6 run naloga4/fixitnow_k6_test.js` vzporedno vzorčimo (na 2 s) porabo zabojnika z `docker stats`, procesa JVM z `jstat -gc` / `pidstat` (saj `spring-boot-starter-actuator` ni vključen v `backend/pom.xml`), število aktivnih baznih povezav s poizvedbo `pg_stat_activity` na `backend_db` ter dnevnike Spring Boot za napake HikariCP.
- **Mejne vrednosti:** **2:** povprečni $U_{\text{CPU}} \le 70\,\%$, $U_{\text{RAM}} \le 75\,\%$ dodeljenega pomnilnika, $U_{\text{DB}} \le 80\,\%$ ($\le 8/10$ aktivnih povezav) in $N_{\text{pool}} = 0$ · **1:** $70\,\% < U_{\text{CPU}} \le 85\,\%$ ali $75\,\% < U_{\text{RAM}} \le 90\,\%$ ali kratkotrajni vrh $U_{\text{DB}} \le 100\,\%$ brez trajnega naraščanja pomnilnika in ob $N_{\text{pool}} = 0$ · **0:** $U_{\text{CPU}} > 85\,\%$ ali $U_{\text{RAM}} > 90\,\%$ (ali `OutOfMemoryError`) ali $N_{\text{pool}} \ge 1$.

#### `M-PE-3` – *Capacity*
- **Metrika (ISO/IEC 25023 – *PCa-1*, *PCa-2*):** Največje število sočasnih uporabnikov $U_{\text{max}}$ (VUs) in trajna prepustnost $R_{\text{max}}$ (`http_reqs` v req/s), pri katerih sistem še ohranja meje `http_req_failed < 1,0 %`, `checks > 99,0 %` in $T_{p95} < 1500\text{ ms}$, ter preživetje nenadnega sunka (`spike` na 400 VUs) brez sesutja JVM in s stopnjo napak `< 5,0 %`.
- **Način merjenja:** Izvedba stresnega profila (`PROFILE=stress k6 run naloga4/fixitnow_k6_test.js`, stopnje `50 → 150 → 300 → 500 → 800 VUs`) za določitev točke preloma ($U_{\text{max}}$, $R_{\text{max}}$) ter profila nenadnega sunka (`PROFILE=spike`, skok `20 → 400 VUs` v 15 s) z izvozom `--out json` in analizo krivulj `vus`, `http_reqs`, `http_req_duration` in `http_req_failed`.
- **Mejne vrednosti:** **2:** $U_{\text{max}} \ge 150\text{ VUs}$ in $R_{\text{max}} \ge 80\text{ req/s}$ znotraj mej ter preživet `spike` (400 VUs) z `http_req_failed < 5 %` brez sesutja · **1:** $50 \le U_{\text{max}} < 150\text{ VUs}$ ali $40 \le R_{\text{max}} < 80\text{ req/s}$ (podprta dnevna konica 50 VUs, hitrejša degradacija latence pod stresom) brez sesutja JVM · **0:** $U_{\text{max}} < 50\text{ VUs}$ ali $R_{\text{max}} < 40\text{ req/s}$ ali `http_req_failed` $\ge 5\,\%$ pri `spike` testu ali sesutje zaledja/baze.

### 2.5 Zanesljivost (*Reliability*) – Alan Labaš

#### `M-RE-1` – *Faultlessness* *(preimenovana v ISO/IEC 25010:2023)*
- **Metrika (ISO/IEC 25023 – stopnja odpovedi v obratovanju):** $X_{\text{err}} = \frac{N_{5\text{xx}} + N_{\text{timeout}}}{N_{\text{skupaj}}} \times 100\,\%$, kjer je $N_{5\text{xx}}$ število strežniških napak `HTTP 5xx`, $N_{\text{timeout}}$ število zahtevkov s potekom časovne omejitve (`8 s` bralni, `10 s` pisalni/prijavni klici v `naloga4/locustfile.py`) ali prekinitvijo povezave, $N_{\text{skupaj}}$ pa skupno število veljavnih HTTP zahtevkov v normalnem dolgotrajnem teku (brez chaos motenj in negativnih testov neobstoječih poti).
- **Način merjenja:** Neprekinjen 15-minutni test vzdržljivosti (*soak test*) z orodjem **Locust** (`naloga4/locustfile.py`, profil `FixItNowSoakAndChaosUser`, 40 sočasnih uporabnikov, *ramp-up* `5 uporabnikov/s`, čas razmišljanja `1,0–2,5 s`) nad zaledjem (`localhost:8080`, HikariCP `maximum-pool-size: 10`) in PostgreSQL (`backend_postgres`, 30 računov `SEED_USERS`) prek sklopov `ST-A1`–`ST-A4` (`POST /api/v1/auth/login`, `GET /api/v1/users/me`, `GET /api/v1/public/stats`, `GET /api/v1/providers/search`, `GET /api/notifications/unread-count`, `GET /api/tickets`, `POST /api/tickets`); izračun iz `*_stats.csv` in `*_failures.csv` ob preverjanju stabilnosti JVM in `pg_stat_activity`.
- **Mejne vrednosti:** **2:** $X_{\text{err}} \le 0{,}1\,\%$ (uspešnost $\ge 99{,}9\,\%$) · **1:** $0{,}1\,\% < X_{\text{err}} \le 1{,}0\,\%$ (občasne prehodne napake brez sesutja JVM ali izčrpanja bazena HikariCP) · **0:** $X_{\text{err}} > 1{,}0\,\%$ ali sesutje procesa JVM / izčrpanje bazena HikariCP.

#### `M-RE-2` – *Fault tolerance*
- **Metrika (ISO/IEC 25023 – *RFt-1*):** $X_{\text{tol}} = \frac{N_{\text{ok,motnja}}}{N_{\text{vseh,motnja}}} \times 100\,\%$ (delež zahtevkov s statusom `200`/`201` znotraj časovne omejitve med aktivno omrežno motnjo na bazi) ob obveznem pogoju preživetja procesa Spring Boot $S_{\text{JVM}} = 1$ (brez sesutja/`OutOfMemoryError`, trajne blokade bazena HikariCP ali razkritja skladov klicev ob nastavitvi `server.error.include-message: never`).
- **Način merjenja:** Med enakomernim tekom **Locust** (`naloga4/locustfile.py`, 20 sočasnih uporabnikov, 2 min stabilizacije) z **Docker Chaos / Pumba** (`gaiaadm/pumba netem --tc-image gaiadocker/iproute2 --duration 60s delay --time 300 --jitter 50 backend_postgres`) za 60 s vbrizgamo omrežno zakasnitev `300 ms ± 50 ms` na zabojnik `backend_postgres`; iz `*_stats_history.csv` v 60-sekundnem oknu izračunamo $X_{\text{tol}}$ ter prek `ps` in dnevnikov Spring Boot (`GlobalExceptionHandler.java`) preverimo $S_{\text{JVM}}$.
- **Mejne vrednosti:** **2:** $X_{\text{tol}} \ge 95{,}0\,\%$ in $S_{\text{JVM}} = 1$ · **1:** $80{,}0\,\% \le X_{\text{tol}} < 95{,}0\,\%$ in $S_{\text{JVM}} = 1$ (delna degradacija zaradi čakalne vrste na 10 povezav HikariCP ob ohranjenem delovanju večine storitve) · **0:** $X_{\text{tol}} < 80{,}0\,\%$ ali $S_{\text{JVM}} = 0$.

#### `M-RE-3` – *Recoverability*
- **Metrika (ISO/IEC 25023 – *RRe-1*, *RRe-2*):** Čas samodejnega okrevanja $\text{RTO} = t_{\text{obnovljeno}} - t_{\text{konec}}$ (v sekundah; najslabši $\text{RTO}_{\max}$ čez oba scenarija izpada, od konca izpada $t_{\text{konec}}$ – odmrznitev `SIGCONT` oz. `pg_isready` – do najmanj 10 zaporednih sekund z `0 Failures/s`, $p(50) < 50\text{ ms}$ in $p(95) < 250\text{ ms}$ brez ročnega ponovnega zagona zaledja) ter celovitost potrjenih podatkov $D_{\text{ohranjeno}} = \frac{N_{\text{po}}}{N_{\text{pred}}} \times 100\,\%$ (razmerje ohranjenih zapisov po okrevanju glede na s `201 Created` potrjene zahtevke pred izpadom; ciljno `RPO = 0`).
- **Način merjenja:** Med tekom **Locust** (`naloga4/locustfile.py`, 40 sočasnih uporabnikov, izvoz `--csv-full-history`) nad `backend_postgres` (trajni nosilec `postgres_data`, `restart: unless-stopped` v `backend/docker-compose.yml`) ločeno izvedemo dva scenarija: (A) 25-sekundno zamrznitev (`pumba pause --duration 25s backend_postgres`) in (B) ponovni zagon zabojnika (`docker restart backend_postgres`); iz `*_stats_history.csv` odčitamo $\text{RTO}$, ob zaključku pa s poizvedbama `SELECT COUNT(*) FROM tickets` (primerjava proti začetnemu stanju in vsem `201 Created`) ter `pg_stat_activity` preverimo $D_{\text{ohranjeno}}$ in odsotnost obviselih povezav (`idle in transaction`).
- **Mejne vrednosti:** **2:** $\text{RTO}_{\max} \le 15\text{ s}$ (samodejno okrevanje), $D_{\text{ohranjeno}} = 100\,\%$ in `0` obviselih povezav · **1:** $15\text{ s} < \text{RTO}_{\max} \le 60\text{ s}$ (počasnejše samodejno okrevanje ob `connection-timeout = 20000 ms`) in $D_{\text{ohranjeno}} = 100\,\%$ · **0:** $\text{RTO}_{\max} > 60\text{ s}$ ali potreben ročni ponovni zagon Spring Boota ali $D_{\text{ohranjeno}} < 100\,\%$.

---

## 3. Kritična verifikacija metrik

### 3.1 Verifikacija metrik `M-FS-1` in `M-SE-1..3` (Jan Mrkonjič)

| Metrika | Ali res meri izbrano podkarakteristiko? *(+ omejitev)* | Ali jo je mogoče izmeriti na FixItNow? | Na čem temelji mejna vrednost (vir)? |
| :--- | :--- | :--- | :--- |
| **`M-FS-1`**<br>*Functional completeness* | **Da**, meri delež implementiranih predpisanih zahtev (`F-01`–`F-08`). *Omejitev:* ne preverja pravilnosti robnih primerov (`M-FS-2`) ali primernosti toka (`M-FS-3`); rezultat je odvisen od popolnosti seznama zahtev. | **Da**, na lokalnem sistemu (`:5173`, `:8080`) na podlagi kataloga iz `Naloga3/porocilo.md` in kontrolerjev v `backend/`. | **ISO/IEC 25023:2016** (*FCo-1*, ideal $1{,}0$ za obvezne zahteve pred izdajo). |
| **`M-SE-1`**<br>*Confidentiality* | **Da**, neposredno preverja izolacijo podatkov med vlogami in uporabniki (IDOR, RBAC, *User Enumeration*). *Omejitev:* pokriva izbran vzorec kritičnih REST točk, ne pa vseh API poti, WebSocket kanalov `/topic/*` ali šifriranja baze na disku. | **Da**, s skripto `naloga4/fixitnow_security_test.py` (dve testni stranki) in pregledom `SecurityConfig.java`. | **ISO/IEC 25023:2016** (*SCo-1*), **OWASP Top 10:2021** (*A01*), **OWASP ASVS v4.0.3** (*V4.1*: ničelna toleranca za IDOR). |
| **`M-SE-2`**<br>*Integrity* | **Da**, meri zaščito podatkov, vnosov in žetonov JWT pred spreminjanjem in injiciranjem. *Omejitev:* črnoškatlasti DAST/ZAP preveri znan nabor napadnih vzorcev in ne izključi vseh domenskih logičnih napak (npr. plačilnih webhookov). | **Da**, z `naloga4/fixitnow_security_test.py` (`SEC-01..03`, `SEC-05`) in **OWASP ZAP 2.17.0** v Dockerju. | **ISO/IEC 25023:2016** (*SIn-1*, *SIn-2*), **OWASP Top 10:2021** (*A03*, *A05*), **OWASP ASVS v4.0.3** (*V3.5*, *V5*). |
| **`M-SE-3`**<br>*Resistance* | **Da**, ocenjuje vzdržnost storitve med brute-force napadom in izpostavljenost znanim izrabam odvisnosti. *Omejitev:* lokalni test ne simulira porazdeljenega omrežnega DDoS napada; SCA ne zazna ranljivosti *zero-day* in ne preverja vedno dosegljivosti kode. | **Da**, z `naloga4/fixitnow_security_test.py` (`SEC-04`), **OWASP ZAP** (`Retire.js`), `npm audit` in **OWASP Dependency-Check**. | **OWASP ASVS v4.0.3** (*V2.2.1*: anti-automation), **OWASP Top 10:2021** (*A06*, *A07*), **CVSS v3.1** (*High* $\ge 7{,}0$, *Critical* $\ge 9{,}0$). |

### 3.2 Verifikacija metrik `M-FS-2` in `M-PE-1..3` (Luka Grobelnik)

| Metrika | Ali res meri izbrano podkarakteristiko? *(+ omejitev)* | Ali jo je mogoče izmeriti na FixItNow? | Na čem temelji mejna vrednost (vir)? |
| :--- | :--- | :--- | :--- |
| **`M-FS-2`**<br>*Functional correctness* | **Da**, preverja pravilnost izhodov, izračunov (razdalje, IBAN MOD-97, račun $\ge 1{,}00$ €) in prehodov stanj zahtevkov. *Omejitev:* zajema izbran nabor 9 scenarijev `TS-01`–`TS-09` in obstoječih testov enot; ne pokrije vseh robnih kombinacij ali zunanjih integracij v živo (Stripe/Gemini/Brevo). | **Da**, z E2E testi Playwright (`frontend/e2e/ts01..ts06`) in Cypress (`frontend/cypress/e2e/ts07..ts09`) na lokalnem sistemu ter zalednimi testi (`./mvnw test`). | **ISO/IEC 25023:2016** (*FCr-1*, ideal $1{,}0$), **ISO/IEC/IEEE 29119-3:2021** in ničelna toleranca za kritične poslovne napake ($N_{\text{crit}} = 0$). |
| **`M-PE-1`**<br>*Time behaviour* | **Da**, s $p(95)$ meri odzivnost in repne zakasnitve (*tail latency*) za branje, CPU-intenzivno prijavo (BCrypt) in pisanje. *Omejitev:* meri le zaledni REST API na `localhost` brez omrežne latence interneta in časa izrisa v brskalniku React (FCP/LCP). | **Da**, neposredno z obstoječo skripto `naloga4/fixitnow_k6_test.js` (`PROFILE=load`) nad zaledjem (`:8080`) in PostgreSQL (`:5433`). | **ISO/IEC 25023:2016** (*PTb-1*, *PTb-2*), **Nielsen Norman Group** prag zaznave ($< 1{,}0\text{ s}$) in SLA pragovi iz `naloga4/porocilo.md` (razd. 3.5). |
| **`M-PE-2`**<br>*Resource utilization* | **Da**, zajame ključna ozka grla FixItNow (CPU zaradi BCrypt, JVM/PostgreSQL RAM in 10-povezavni bazen HikariCP). *Omejitev:* meritve na lokalnem gostitelju so odvisne od strojne opreme in deljenja CPU z orodjem k6; brez Spring Boot Actuatorja se bazen meri posredno prek `pg_stat_activity`. | **Da**, z vzporednim izvajanjem k6 (`PROFILE=load`), `docker stats` za `backend_postgres`, `jstat`/`pidstat` za proces `java` in poizvedbo `pg_stat_activity`. | **ISO/IEC 25023:2016** (*PRu-1*, *PRu-2*), **Google SRE** priporočila za rezervo virov (70–80 %) in nastavitve HikariCP (`maximum-pool-size: 10`) v `application.yml`. |
| **`M-PE-3`**<br>*Capacity* | **Da**, določa zgornjo mejo sočasnih uporabnikov ($U_{\text{max}}$) in prepustnosti ($R_{\text{max}}$) pred degradacijo SLA ter odpornost na nenadne konice. *Omejitev:* k6 uporablja 30 testnih uporabnikov (`SEED_USERS`) s fiksno 1 s pavzo ter ne zajame kapacitete sočasnih povezav WebSocket/STOMP ali nalaganja datotek do 10 MB. | **Da**, z obstoječima profiloma `stress` (do 800 VUs) in `spike` (400 VUs) v `naloga4/fixitnow_k6_test.js` z izvozom `--out json`. | **ISO/IEC 25023:2016** (*PCa-1*, *PCa-2*), praksa dimenzioniranja s $3\times$ rezervo nad dnevno konico ($50 \times 3 = 150\text{ VUs}$) in profili iz `naloga4/porocilo.md`. |

### 3.3 Verifikacija metrik `M-FS-3` in `M-RE-1..3` (Alan Labaš)

| Metrika | Ali res meri izbrano podkarakteristiko? *(+ omejitev)* | Ali jo je mogoče izmeriti na FixItNow? | Na čem temelji mejna vrednost (vir)? |
| :--- | :--- | :--- | :--- |
| **`M-FS-3`**<br>*Functional appropriateness* | **Da**, preverja, ali funkcije uporabniku omogočijo dosego cilja v UI brez tehničnih obvozov (ne le obstoja API-ja). *Omejitev:* meri objektivno procesno izvedljivost, ne pa subjektivne ocene uporabnikov ali števila klikov; pri $N = 9$ vsak cilj predstavlja $11{,}1\,\%$ rezultata. | **Da**, na lokalnem skladu (`:5173`, `:8080`, `:5433`) s kontrolno listo nad `TS-01`–`TS-09` (`Naloga3/porocilo.md`) ter skriptami Playwright (`ts01..ts06`) in Cypress (`ts07..ts09`) brez mockov (ob testnem ključu Stripe za `TS-08`). | **ISO/IEC 25023:2016** (*FAp-1*, ideal $1{,}0$ za jedrne cilje); odstopanje pri enem pomožnem toku (`8/9`, tj. $88{,}9\,\% \ge 80\,\%$, npr. vklop 2FA na `/profile/edit`) za oceno `1`. |
| **`M-RE-1`**<br>*Faultlessness* | **Da**, stopnja napak `5xx` in časovnih potekov pri daljšem normalnem obratovanju neposredno odraža delovanje brez odpovedi (nadomešča produkcijski MTBF, ki na študentskem projektu ni merljiv). *Omejitev:* 15-minutni soak test s 40 uporabniki ne zajame večtedenske produkcijske rabe, WebSocket klepeta ali logičnih napak s statusom `200 OK`. | **Da**, z obstoječo skripto `naloga4/locustfile.py` (`ST-A1`–`ST-A4`, 30 strank `SEED_USERS`) nad lokalnim zaledjem in `backend_postgres` (na čisti bazi in le z veljavno potjo `/api/v1/users/me`). | **Google SRE** smernice za proračune napak ($\ge 99{,}9\,\%$ uspešnosti $\Rightarrow \le 0{,}1\,\%$ napak `5xx`) in SLA prag `http_req_failed < 1,0 %` iz `naloga4/porocilo.md`. |
| **`M-RE-2`**<br>*Fault tolerance* | **Da**, preverja ohranitev storitve in preživetje procesa ob vbrizgani motnji podrejene komponente (namesto redundance *RFt-2*, ker FixItNow uporablja enojno bazo brez replike in brez *Circuit Breakerja*). *Omejitev:* testira le omrežno zakasnitev do PostgreSQL, ne pa izpadov zunanjih integracij (Stripe, Gemini, Cloudinary, Brevo). | **Da**, z `naloga4/locustfile.py` in `gaiaadm/pumba netem` (ob pomožni sliki `gaiadocker/iproute2` in dostopu do `/var/run/docker.sock`) nad zabojnikom `backend_postgres`. | **ISO/IEC 25023:2016** (*RFt-1*), načelo kontrolirane degradacije (*graceful degradation*) in arhitekturne meje (`300 ms` zakasnitve vs. `8–10 s` timeout in `hikari.connection-timeout = 20 s`). |
| **`M-RE-3`**<br>*Recoverability* | **Da**, združuje hitrost samodejne obnove delovanja (`RTO`) in celovitost potrjenih podatkov (`RPO = 0`). *Omejitev:* preverja zamrznitev in ponovni zagon zabojnika z ohranjenim nosilcem `postgres_data`, ne pa obnove iz hladne kopije (`pg_dump`) ob izgubi diska ali ponovne vzpostavitve WebSocket sej v brskalniku. | **Da**, s kombinacijo `naloga4/locustfile.py` (`--csv-full-history`), `pumba pause` in `docker restart` nad `backend_postgres` (`backend/docker-compose.yml` z `postgres_data` in `pg_isready`) ter poizvedbama nad `tickets` in `pg_stat_activity`. | **ISO/IEC 25023:2016** (*RRe-1*, *RRe-2*), **SRE** smernice za `RPO = 0` pri ACID bazi PostgreSQL ter SLA kriterij iz `naloga4/porocilo.md` ($\text{RTO} \le 10\text{ s}$ po odmrznitvi + rezerva do `15 s` za ponovni zagon in obnovo bazena HikariCP). |

---

## 4. Okvirni načrt izvedbe (ISO/IEC 25040 – Korak 3)

| Zaporedje | Faza in metrike | Okolje in orodja | Odgovorni |
| :---: | :--- | :--- | :--- |
| **1** | Priprava čistega okolja in podatkov | Docker PostgreSQL (`:5433`), Spring Boot (`:8080`), React/Vite (`:5173`), `seed_api.py` | Vsi |
| **2** | Funkcionalna ustreznost (`M-FS-1..3`) | Čista baza; RTM `F-01`–`F-08`, scenariji `TS-01`–`TS-09` (Playwright/Cypress), `./mvnw test` | Jan, Luka, Alan |
| **3** | Varnost (`M-SE-1..3`) | Čista baza; `fixitnow_security_test.py`, OWASP ZAP, `npm audit`, Dependency-Check | Jan |
| **4** | Zmogljivostna učinkovitost (`M-PE-1..3`) | Ponastavljena baza; Grafana k6 (`fixitnow_k6_test.js`: `load`, `stress`, `spike`), `docker stats`, `jstat`/`pidstat`, `pg_stat_activity` | Luka |
| **5** | Zanesljivost (`M-RE-1..3`) | Ponastavljena baza (zadnje zaradi zamrznitev/restartov); Locust (`locustfile.py`), Pumba (`netem delay`, `pause`), `docker restart`, `pg_stat_activity` | Alan |
| **6** | Združitev ocen in končno poročilo *(Korak 5)* | Lestvica 0–2, blokirni kriteriji (`M-SE-1`, `M-SE-2`, `M-FS-2`) | Vsi |

---

## 5. Priloga: Celoten pogovor z agentom UI

- **Jan Mrkonjič:** [pogovor_jan.md](pogovor_jan.md)
- **Luka Grobelnik:** [pogovor_luka.md](pogovor_luka.md)
- **Alan Labaš:** `[TODO – dodati povezavo na pogovor_alan.md]`
