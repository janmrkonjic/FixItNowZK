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
> `[TODO – izpolni Luka Grobelnik]`

#### `M-FS-3` – *Functional appropriateness* (Alan Labaš)
> `[TODO – izpolni Alan Labaš]`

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
> `[TODO – izpolni Luka Grobelnik: M-PE-1, M-PE-2, M-PE-3]`

### 2.5 Zanesljivost (*Reliability*) – Alan Labaš
> `[TODO – izpolni Alan Labaš: M-RE-1, M-RE-2, M-RE-3]`

---

## 3. Kritična verifikacija metrik

### 3.1 Verifikacija metrik `M-FS-1` in `M-SE-1..3` (Jan Mrkonjič)

| Metrika | Ali res meri izbrano podkarakteristiko? *(+ omejitev)* | Ali jo je mogoče izmeriti na FixItNow? | Na čem temelji mejna vrednost (vir)? |
| :--- | :--- | :--- | :--- |
| **`M-FS-1`**<br>*Functional completeness* | **Da**, meri delež implementiranih predpisanih zahtev (`F-01`–`F-08`). *Omejitev:* ne preverja pravilnosti robnih primerov (`M-FS-2`) ali primernosti toka (`M-FS-3`); rezultat je odvisen od popolnosti seznama zahtev. | **Da**, na lokalnem sistemu (`:5173`, `:8080`) na podlagi kataloga iz `Naloga3/porocilo.md` in kontrolerjev v `backend/`. | **ISO/IEC 25023:2016** (*FCo-1*, ideal $1{,}0$ za obvezne zahteve pred izdajo). |
| **`M-SE-1`**<br>*Confidentiality* | **Da**, neposredno preverja izolacijo podatkov med vlogami in uporabniki (IDOR, RBAC, *User Enumeration*). *Omejitev:* pokriva izbran vzorec kritičnih REST točk, ne pa vseh API poti, WebSocket kanalov `/topic/*` ali šifriranja baze na disku. | **Da**, s skripto `naloga4/fixitnow_security_test.py` (dve testni stranki) in pregledom `SecurityConfig.java`. | **ISO/IEC 25023:2016** (*SCo-1*), **OWASP Top 10:2021** (*A01*), **OWASP ASVS v4.0.3** (*V4.1*: ničelna toleranca za IDOR). |
| **`M-SE-2`**<br>*Integrity* | **Da**, meri zaščito podatkov, vnosov in žetonov JWT pred spreminjanjem in injiciranjem. *Omejitev:* črnoškatlasti DAST/ZAP preveri znan nabor napadnih vzorcev in ne izključi vseh domenskih logičnih napak (npr. plačilnih webhookov). | **Da**, z `naloga4/fixitnow_security_test.py` (`SEC-01..03`, `SEC-05`) in **OWASP ZAP 2.17.0** v Dockerju. | **ISO/IEC 25023:2016** (*SIn-1*, *SIn-2*), **OWASP Top 10:2021** (*A03*, *A05*), **OWASP ASVS v4.0.3** (*V3.5*, *V5*). |
| **`M-SE-3`**<br>*Resistance* | **Da**, ocenjuje vzdržnost storitve med brute-force napadom in izpostavljenost znanim izrabam odvisnosti. *Omejitev:* lokalni test ne simulira porazdeljenega omrežnega DDoS napada; SCA ne zazna ranljivosti *zero-day* in ne preverja vedno dosegljivosti kode. | **Da**, z `naloga4/fixitnow_security_test.py` (`SEC-04`), **OWASP ZAP** (`Retire.js`), `npm audit` in **OWASP Dependency-Check**. | **OWASP ASVS v4.0.3** (*V2.2.1*: anti-automation), **OWASP Top 10:2021** (*A06*, *A07*), **CVSS v3.1** (*High* $\ge 7{,}0$, *Critical* $\ge 9{,}0$). |

### 3.2 Verifikacija metrik preostalih članov
> `[TODO – izpolni Luka Grobelnik za M-FS-2 in M-PE-1..3]`
>
> `[TODO – izpolni Alan Labaš za M-FS-3 in M-RE-1..3]`

---

## 4. Okvirni načrt izvedbe (ISO/IEC 25040 – Korak 3)

| Zaporedje | Faza in metrike | Okolje in orodja | Odgovorni |
| :---: | :--- | :--- | :--- |
| **1** | Priprava čistega okolja in podatkov | Docker PostgreSQL (`:5433`), Spring Boot (`:8080`), React/Vite (`:5173`), `seed_api.py` | Vsi |
| **2** | Funkcionalna ustreznost (`M-FS-1..3`) | Čista baza; RTM `F-01`–`F-08`, scenariji `TS-01`–`TS-09` | Jan, Luka, Alan |
| **3** | Varnost (`M-SE-1..3`) | Čista baza; `fixitnow_security_test.py`, OWASP ZAP, `npm audit`, Dependency-Check | Jan |
| **4** | Zmogljivostna učinkovitost (`M-PE-1..3`) | Ponastavljena baza; Grafana k6 (`fixitnow_k6_test.js`) | Luka |
| **5** | Zanesljivost (`M-RE-1..3`) | Ponastavljena baza (zadnje zaradi zamrznitev); Locust + Pumba | Alan |
| **6** | Združitev ocen in končno poročilo *(Korak 5)* | Lestvica 0–2, blokirni kriteriji (`M-SE-1`, `M-SE-2`, `M-FS-2`) | Vsi |

---

## 5. Priloga: Celoten pogovor z agentom UI

- **Jan Mrkonjič:** [pogovor_jan.md](pogovor_jan.md)
- **Luka Grobelnik:** `[TODO – dodati povezavo na pogovor_luka.md]`
- **Alan Labaš:** `[TODO – dodati povezavo na pogovor_alan.md]`
