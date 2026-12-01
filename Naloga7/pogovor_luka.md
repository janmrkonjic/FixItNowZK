# Priloga: Celoten pogovor z agentom UI (Luka Grobelnik)

- **Projekt:** FixItNow (`Zagotavljanje kakovosti` – Naloga 7)
- **Datum:** 1. 12. 2026
- **Orodje / Model:** Antigravity (Gemini)

---

## Sporočilo 1 – Uporabnik (Luka Grobelnik)

Pri predmetu Zagotavljanje kakovosti delamo na projektu FixItNow Nalogo 7, kjer pripravljamo načrt presoje kakovosti po korakih 1 do 3 standarda ISO/IEC 25040 in modelu ISO/IEC 25010:2023. Meritev v tej nalogi še ne izvajamo.

Jan je v datoteki Naloga7/porocilo.md že naredil uvod, izbor 4 karakteristik, ocenjevalno lestvico 0 do 2 z blokirnimi kriteriji in svoj del, zame in za Alana pa je pustil TODO mesta. Moj del so naslednje 4 metrike:
1. Funkcionalna ustreznost: M-FS-2 Functional correctness (blokirna)
2. Zmogljivostna učinkovitost (Performance efficiency): M-PE-1 Time behaviour, M-PE-2 Resource utilization in M-PE-3 Capacity

Najprej preglej Naloga7/porocilo.md, da bo vse v istem slogu in strukturi kot Janov del, potem pa preveri še dejanske datoteke v projektu (naloga4/fixitnow_k6_test.js, naloga4/porocilo.md, Naloga3/porocilo.md, Naloga5/porocilo.md, backend/src/main/resources/application.yml, backend/pom.xml, backend/docker-compose.yml ter teste v backend in frontend mapi), da bodo vsi endpointi, nastavitve in orodja res iz našega projekta.

Nato v Naloga7/porocilo.md dopolni samo moja TODO mesta:
- V razdelku 2.2 napiši metriko M-FS-2 (Functional correctness) s formulo po ISO/IEC 25023, načinom merjenja na FixItNow (scenariji TS-01 do TS-09 in backend unit testi) ter mejnimi vrednostmi za ocene 2, 1 in 0.
- V razdelku 2.4 napiši vse tri metrike za zmogljivostno učinkovitost (M-PE-1, M-PE-2, M-PE-3) s formulami po ISO/IEC 25023, konkretnimi orodji in nastavitvami iz projekta (Grafana k6 profili load, stress, spike, HikariCP bazen, PostgreSQL v Dockerju) ter mejnimi vrednostmi 2, 1 in 0.
- V razdelku 3 dodaj še kritično verifikacijo za moje 4 metrike v tabeli, kjer za vsako odgovoriš na vsa 3 vprašanja: ali res meri to podkarakteristiko (skupaj z omejitvijo), ali se jo da izmeriti na FixItNow in na čem temelji mejna vrednost.

Ne poganjaj nobenih testov ali meritev, Janovega dela ne spreminjaj in pusti Alanove TODO oznake pri miru. Piši kratko, jedrnato in z izrazoslovjem ISO/IEC 25010:2023.

---

## Odgovor 1 – Agent UI

*(Orodja: branje datotek `Naloga7/porocilo.md`, `naloga4/fixitnow_k6_test.js`, `naloga4/porocilo.md`, `Naloga3/porocilo.md`, `Naloga5/porocilo.md`, `backend/src/main/resources/application.yml`, `backend/pom.xml`, `backend/docker-compose.yml` ter pregled krmilnikov v `backend/src/main/java/com/example/backend/web/controller/` in testov v `backend/src/test/`, `frontend/e2e/`, `frontend/cypress/e2e/`; urejanje datoteke `Naloga7/porocilo.md`.)*

Pregledal sem `Naloga7/porocilo.md` ter dejanske konfiguracije in testne datoteke v repozitoriju in dopolnil tvoja `[TODO]` mesta.

### Kaj sem preveril v kodi pred zapisom metrik
- **`backend/pom.xml` in `application.yml`:** zaledje uporablja Spring Boot `3.5.14` / Java `25`, HikariCP ima nastavljen `maximum-pool-size: 10`, `minimum-idle: 5` in `connection-timeout: 20000`, baza pa teče v Docker zabojniku `backend_postgres` (PostgreSQL 16 na vratih `5433`). Ker `spring-boot-starter-actuator` ni dodan v `backend/pom.xml`, sem za `M-PE-2` namesto končnih točk `/actuator/metrics` uporabil dejansko razpoložljiva orodja (`docker stats`, `jstat -gc` / `pidstat`, PostgreSQL `pg_stat_activity` in dnevnike Spring Boot).
- **Grafana k6 (`naloga4/fixitnow_k6_test.js`):** potrjeni so profili `load` (do 50 VUs), `stress` (do 800 VUs) in `spike` (400 VUs) ter metrike `search_duration` (`GET /api/v1/providers/search`), `login_duration` (`POST /api/v1/auth/login`) in `create_ticket_duration` (`POST /api/tickets`).
- **Funkcionalni in enotski testi:** projekt vsebuje vseh 9 E2E scenarijev (`frontend/e2e/ts01..ts06` v Playwrightu in `frontend/cypress/e2e/ts07..ts09` v Cypressu) ter 27 razredov zalednih testov JUnit (`./mvnw test`, npr. `GeoUtilsTest`, `IbanValidatorTest`, `TicketServiceTest`, `ReviewServiceImplTest`, `ProviderSearchServiceImplTest`).

### Povzetek dopolnitev v `Naloga7/porocilo.md`
1. **`M-FS-2` (*Functional correctness*, blokirna):** formula po ISO/IEC 25023 (*FCr-1*) glede na delež uspešnih preverjanj v scenarijih `TS-01`–`TS-09` proti živemu zaledju in v zalednih testih poslovne logike (`./mvnw test`), z ločenim štetjem kritičnih domenskih napak $N_{\text{crit}}$.
2. **`M-PE-1` (*Time behaviour*):** 95. percentil splošnega odzivnega časa $T_{p95}$ in ločeni $p(95)$ pragovi za iskanje, BCrypt prijavo ter ustvarjanje zahtevka pri profilu `load` (do 50 VUs).
3. **`M-PE-2` (*Resource utilization*):** poraba CPU ($U_{\text{CPU}}$), pomnilnika / JVM kopice ($U_{\text{RAM}}$), zasedenost bazena HikariCP ($U_{\text{DB}}$) in število napak izčrpanja povezav $N_{\text{pool\_err}}$ med obremenitvenim testom (`load`), merjeno z `docker stats`, `jstat`/`pidstat` in `pg_stat_activity`.
4. **`M-PE-3` (*Capacity*):** največje število sočasnih uporabnikov ($U_{\text{max}}$) in prepustnost ($R_{\text{max}}$ v req/s) znotraj SLA mej pri profilu `stress` ter preživetje sunka `spike` (400 VUs) brez sesutja JVM.
5. **Razdelek `3.2` (Kritična verifikacija):** tabela za `M-FS-2` in `M-PE-1..3` z odgovori na vsa tri vprašanja, omejitvami in viri (ISO/IEC 25023:2016, ISO/IEC/IEEE 29119-3:2021, Nielsen Norman Group, Google SRE, SLA iz `naloga4/porocilo.md`).

Noben test ali meritev nista bila izvedena; Janov del in Alanovi `[TODO]` označevalniki so ostali nespremenjeni.

---

## Sporočilo 2 – Uporabnik (Luka Grobelnik)

Pri M-FS-2, ker je blokirna metrika, bi rad jasno ločil kritične poslovne napake (npr. IBAN validacija, minimalni znesek računa, prehodi stanj zahtevka, iskanje in razvrščanje, oddaja ocene pred zaključkom) od manjših napak v prikazu ali besedilu, da drobna UI napaka ne vrže takoj ocene 0.
Pazi, da se M-PE-1 in M-PE-3 ne prekrivata. M-PE-1 naj meri samo odzivne čase (p95) pri normalnem load profilu do 50 uporabnikov, M-PE-3 pa naj meri mejo zmogljivosti in prepustnost pri stress profilu ter preživetje spike testa na 400 uporabnikov.
V tabeli za načrt izvedbe (razdelek 4) pri fazah 2 in 4 dodaj še orodja, ki jih uporabljam za moj del (Playwright, Cypress, mvnw test, k6 profili, docker stats, jstat/pidstat, pg_stat_activity), celoten zapis pa naj ostane tako kratek kot Janov.

---

## Odgovor 2 – Agent UI

*(Orodja: dopolnitev razdelkov `2.2`, `2.4`, `3.2` in `4` v datoteki `Naloga7/porocilo.md`.)*

Vse tri popravke sem vnesel v `Naloga7/porocilo.md`:

- **`M-FS-2`:** jasno so opredeljene kritične domenske napake $N_{\text{crit}}$ (IBAN MOD-97, minimalni znesek računa $\ge 1{,}00\text{ €}$, prehodi stanj zahtevka, prostorsko filtriranje/razvrščanje, blokada ocenjevanja pred `COMPLETED`), medtem ko nekritična odstopanja prikaza ali besedila pri $95\,\% \le X_{\text{FCr}} < 100\,\%$ in $N_{\text{crit}} = 0$ dobijo oceno `1` (*Pogojno sprejemljivo*).
- **`M-PE-1` in `M-PE-3`:** `M-PE-1` pokriva izključno $p(95)$ odzivne čase v profilu `PROFILE=load` (do 50 VUs), `M-PE-3` pa zgornjo mejo sočasnih uporabnikov ($U_{\text{max}}$) in prepustnost ($R_{\text{max}}$) v profilu `PROFILE=stress` (do 800 VUs) ter preživetje sunka `PROFILE=spike` (400 VUs).
- **Razdelek `4` (Okvirni načrt izvedbe):** v 2. fazi so dodani `Playwright/Cypress` in `./mvnw test`, v 4. fazi pa k6 profili (`load`, `stress`, `spike`) ter `docker stats`, `jstat`/`pidstat` in `pg_stat_activity`. Dolžina in slog sta usklajena z Janovim delom.

---

## Sporočilo 3 – Uporabnik (Luka Grobelnik)

Zdaj pa shrani še celoten najin pogovor v mapo Naloga7 kot pogovor_luka.md in v Naloga7/porocilo.md v razdelku Priloga zamenjaj moj TODO s povezavo na to datoteko.

---

## Odgovor 3 – Agent UI

*(Orodja: zapis datoteke `Naloga7/pogovor_luka.md`; posodobitev povezave v razdelku `5` datoteke `Naloga7/porocilo.md`.)*

Celoten pogovor je shranjen v datoteko `Naloga7/pogovor_luka.md`, v razdelku `5. Priloga` datoteke `Naloga7/porocilo.md` pa je dodana povezava `[pogovor_luka.md](pogovor_luka.md)`.
