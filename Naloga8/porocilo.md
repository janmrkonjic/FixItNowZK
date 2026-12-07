# Poročilo – Naloga 8: Izvedba meritev kakovosti

Izvedene so meritve po specifikaciji iz [Naloga7/porocilo.md](../Naloga7/porocilo.md) za člana **Luka Grobelnik** (`M-FS-2`, `M-PE-1..3`) in **Alan Labaš** (`M-FS-3`, `M-RE-1..3`). Vsi izpisi orodij so v mapi [rezultati/](rezultati/).

## 1. Tabela rezultatov

| Metrika | Izmerjena vrednost | Mejna vrednost (ocena 2) | Ocena | Status | Razlog |
| :--- | :--- | :--- | :---: | :---: | :--- |
| **`M-FS-2`**<br>Funkcionalna pravilnost *(blokirna)* | 99,27 % (271 od 273)<br>Kritičnih napak: 0 | 100 %<br>Kritičnih napak: 0 | **1** | Delno uspešno | Zaledni testi (`mvn test`): 265 od 267 uspešnih. Padla sta 2 testa v `ReviewServiceImplTest` (ob praznem ID-ju vrže napačen tip izjeme, ni kritična poslovna napaka). Playwright (`TS-01`–`TS-06`): 6 od 6 uspešnih. Cypress (`TS-07`–`TS-09`) se na Fedori 45 ni zagnal. |
| **`M-FS-3`**<br>Funkcionalna primernost | 88,89 % (8 od 9 ciljev)<br>Obvoz: 1 (`TS-04`) | 100 % (9 od 9 ciljev)<br>Brez obvozov v UI | **1** | Delno uspešno | V živem UI proti zaledju (brez mockov) je neposredno izvedljivih 8 od 9 ciljev (`TS-01`–`TS-03`, `TS-05`–`TS-09`; Cypress `TS-07`–`TS-09`: 3 od 3). Pri `TS-04` na `/profile/edit` manjka UI za vklop 2FA TOTP (potreben je neposreden klic REST API-ja). |
| **`M-PE-1`**<br>Odzivni čas | Skupni p95: 235,29 ms<br>Iskanje p95: 4,74 ms<br>Prijava p95: 240,56 ms<br>Zahtevek p95: 13,87 ms | Skupni p95 < 500 ms<br>Iskanje < 350 ms<br>Prijava < 800 ms<br>Zahtevek < 600 ms | **2** | Uspešno | Profil `load` (do 50 uporabnikov, 6193 zahtev, 0 % napak). Vsi odzivni časi so pod mejo za oceno 2. |
| **`M-PE-2`**<br>Poraba virov | CPU Java: 5,27 % skupno (84,29 % enega jedra)<br>CPU Postgres: 1,14 %<br>RAM Java: 3,87 % (613 MiB)<br>HikariCP: maks. 2 od 10 (20 %), 0 napak | CPU <= 70 %<br>RAM <= 75 %<br>HikariCP <= 80 %<br>Napak povezav: 0 | **2** | Uspešno | 56 vzorcev med `load` testom. Bazen povezav ni bil zasičen, pomnilnik je ostal stabilen (Old gen maks. 53,4 MB), brez napak v dnevniku. |
| **`M-PE-3`**<br>Zmogljivost | Maks. uporabnikov: 124<br>Prepustnost: 154,80 req/s<br>Spike (400 uporabnikov): 0 % napak | Maks. uporabnikov >= 150<br>Prepustnost >= 80 req/s<br>Spike napak < 5 % | **1** | Delno uspešno | Pri `stress` testu (do 800 uporabnikov, 46.478 zahtev, 0 % napak) je bil p95 pod 1500 ms do 124 uporabnikov (984,06 ms), pri 149 pa je narasel na 1599,93 ms. Ker je med 50 in 150, je ocena 1. Spike na 400 uporabnikov ni povzročil napak ali sesutja. |
| **`M-RE-1`**<br>Brezhibnost (*Faultlessness*) | 0,00 % napak (0 od 34.571 zahtev)<br>JVM: aktiven, HikariCP maks. 8/10 | Napake <= 0,1 %<br>Brez sesutja JVM in HikariCP | **2** | Uspešno | 15-minutni Locust soak test (40 uporabnikov, 38,42 req/s, p50 = 8 ms, p95 = 38 ms, 4.002 nova zahtevka) je potekal brez ene same strežniške napake ali poteka časa; pomnilnik RSS je ostal stabilen (~468–501 MiB). |
| **`M-RE-2`**<br>Odpornost na napake (*Fault tolerance*) | 29,73 % uspešnih (44 od 148 zahtev)<br>Preživetje JVM: da (`S_JVM = 1`) | Uspešnih >= 95,0 %<br>Preživetje JVM: da | **0** | Neuspešno | Med 60-sekundno zakasnitvijo baze (`pumba netem` 300 ms ± 50 ms, 20 uporabnikov) se je 10-povezavni bazen HikariCP zaradi več zaporednih SQL poizvedb na zahtevo hitro zapolnil (104 poteki časa 8–10 s). Proces JVM se ni sesul in je po motnji takoj okreval (`p50 = 11 ms`), vendar je delež pod mejo 80 %. |
| **`M-RE-3`**<br>Zmožnost okrevanja (*Recoverability*) | RTO maks.: 13 s (`pause` 11 s, `restart` 13 s)<br>Podatki: 100 % (1503 >= 1498), 0 obviselih | RTO <= 15 s (samodejno)<br>Podatki 100 %, 0 obviselih | **2** | Uspešno | Pri 40 uporabnikih si je sistem po 25-sekundni zamrznitvi (`pumba pause`) in po `docker restart` samodejno opomogel brez ponovnega zagona zaledja (brez novih napak po 10 s oz. 1 s; drseči `Failures/s = 0` v 11 s oz. 13 s). Vsi potrjeni zahtevki so ohranjeni (`RPO = 0`), v bazi je ostalo 0 obviselih transakcij. |

## 2. Prilagoditve

### Luka Grobelnik
1. **Podman in zunanji Maven:** Ker `docker` in `k6` nista bila nameščena na sistemu, sem uporabil `podman` (`postgres:16-alpine` in `grafana/k6`) ter Maven 3.9.9.
2. **Vzorčenje virov brez `pidstat`:** Porabo procesa Java sem meril z `ps` in `jstat -gc`, bazo pa s `podman stats` in `pg_stat_activity`.
3. **E2E testi (`M-FS-2`):**
   - Playwright (`TS-01`–`TS-06`) je tekel z `MockBackend` na vratih 5174 (namesto proti živemu zaledju na 5173), ker imajo testi vgrajene testne žetone in imena ter so bila vrata 5173 zasedena.
   - Cypress (`TS-07`–`TS-09`) se na Fedori 45 zaradi napake Electrona (`--no-sandbox` / `--smoke-test`) ni zagnal.
4. **Testni uporabniki za k6:** `seed_api.py` ustvari naključna imena, zato sem 30 uporabnikov v bazi posodobil na naslove iz `fixitnow_k6_test.js`, da sta prijava in ustvarjanje zahtevkov delovala.

### Alan Labaš
1. **OpenJDK 25 in izoliran Locust:** Zaradi nezdružljivosti Lomboka s privzetim OpenJDK 27 na macOS je bilo zaledje zgrajeno in zagnano z OpenJDK 25 ter Maven 3.10.2, Locust 2.34.0 pa je tekel v izoliranem Python okolju.
2. **Testni podatki iz `seed_api.py`:** Za Locust je bilo 30 strank v bazi usklajenih na naslove `SEED_USERS` iz `naloga4/locustfile.py`; za živi pregled `TS-07`, `TS-08` in `TS-02` sta bila testni izvajalki (`barbara.rant@izvajalec.si`) usklajena veljavno geslo `Password1!` (namesto neveljavne zgoščene vrednosti v `seed_api.py`) in veljaven mariborski naslov za geokodiranje Nominatim.
3. **Zunanja integracija Stripe (`TS-08`):** Lokalno okolje nima nastavljenega `STRIPE_SECRET_KEY`, zato je bilo v živem UI preverjeno, da je gumb Stripe Connect prisoten in vrne nadzorovano obvestilo, celoten tok `TS-08` pa je dodatno preverjen s Cypressom (`3/3`).
4. **Neprekinjena izvedba Chaos testov (`M-RE-2`, `M-RE-3`):** Ker je macOS med prvim poskusom `M-RE-2` prešel v spanje, sta bili meritvi izvedeni s `caffeinate -dims` ter zastavico `--pull-image=false` pri `pumba netem`, da uporabi lokalno sliko `gaiadocker/iproute2` brez omrežnega prenosa.

## 3. Ocena karakteristik

- **Zmogljivostna učinkovitost:** povprečje (2 + 2 + 1) / 3 = **1,67** (brez ocene 0) -> **Sprejemljivo**.
- **Zanesljivost:** povprečje (2 + 0 + 2) / 3 = **1,33** (brez blokirne ocene 0, z oceno 0 pri `M-RE-2`) -> **Pogojno sprejemljivo**.
- **Funkcionalna ustreznost:** `M-FS-2` ima oceno **1**, `M-FS-3` ima oceno **1** (*Pogojno sprejemljivo*). Za končno oceno te karakteristike, *Varnosti* (`M-SE-1..3`) in celotnega sistema manjkajo še meritve Jana Mrkonjiča.

## 4. Priloge

- Izpisi orodij (Luka Grobelnik): [mvn-test.log](rezultati/mvn-test.log), [playwright.log](rezultati/playwright.log), [cypress.log](rezultati/cypress.log), [k6-load.log](rezultati/k6-load.log), [m-pe-2-resources.csv](rezultati/m-pe-2-resources.csv), [k6-spike.log](rezultati/k6-spike.log), [k6-stress.log](rezultati/k6-stress.log), [k6-stress-stages.csv](rezultati/k6-stress-stages.csv), [backend.log](rezultati/backend.log)
- Izpisi orodij (Alan Labaš): [m-fs-3-live-audit.log](rezultati/m-fs-3-live-audit.log), [cypress_alan.log](rezultati/cypress_alan.log), [m-re-1-soak.log](rezultati/m-re-1-soak.log), [m-re-1-soak_stats.csv](rezultati/m-re-1-soak_stats.csv), [m-re-1-resources.csv](rezultati/m-re-1-resources.csv), [m-re-2-fault.log](rezultati/m-re-2-fault.log), [m-re-2-pumba.log](rezultati/m-re-2-pumba.log), [m-re-2-fault_stats_history.csv](rezultati/m-re-2-fault_stats_history.csv), [m-re-3-recovery.log](rezultati/m-re-3-recovery.log), [m-re-3-chaos.log](rezultati/m-re-3-chaos.log), [m-re-3-recovery_stats_history.csv](rezultati/m-re-3-recovery_stats_history.csv), [seed_alan.log](rezultati/seed_alan.log)
- Pogovor z agentom UI: [pogovor_luka.md](pogovor_luka.md), [pogovor_alan.md](pogovor_alan.md)
