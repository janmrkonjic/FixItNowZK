# Poročilo – Naloga 8: Izvedba meritev kakovosti (Luka Grobelnik)

Izvedene so meritve za moje 4 metrike iz [Naloga7/porocilo.md](../Naloga7/porocilo.md). Vsi izpisi orodij so v mapi [rezultati/](rezultati/).

## 1. Tabela rezultatov

| Metrika | Izmerjena vrednost | Mejna vrednost (ocena 2) | Ocena | Status | Razlog |
| :--- | :--- | :--- | :---: | :---: | :--- |
| **`M-FS-2`**<br>Funkcionalna pravilnost *(blokirna)* | 99,27 % (271 od 273)<br>Kritičnih napak: 0 | 100 %<br>Kritičnih napak: 0 | **1** | Delno uspešno | Zaledni testi (`mvn test`): 265 od 267 uspešnih. Padla sta 2 testa v `ReviewServiceImplTest` (ob praznem ID-ju vrže napačen tip izjeme, ni kritična poslovna napaka). Playwright (`TS-01`–`TS-06`): 6 od 6 uspešnih. Cypress (`TS-07`–`TS-09`) se na Fedori 45 ni zagnal. |
| **`M-PE-1`**<br>Odzivni čas | Skupni p95: 235,29 ms<br>Iskanje p95: 4,74 ms<br>Prijava p95: 240,56 ms<br>Zahtevek p95: 13,87 ms | Skupni p95 < 500 ms<br>Iskanje < 350 ms<br>Prijava < 800 ms<br>Zahtevek < 600 ms | **2** | Uspešno | Profil `load` (do 50 uporabnikov, 6193 zahtev, 0 % napak). Vsi odzivni časi so pod mejo za oceno 2. |
| **`M-PE-2`**<br>Poraba virov | CPU Java: 5,27 % skupno (84,29 % enega jedra)<br>CPU Postgres: 1,14 %<br>RAM Java: 3,87 % (613 MiB)<br>HikariCP: maks. 2 od 10 (20 %), 0 napak | CPU <= 70 %<br>RAM <= 75 %<br>HikariCP <= 80 %<br>Napak povezav: 0 | **2** | Uspešno | 56 vzorcev med `load` testom. Bazen povezav ni bil zasičen, pomnilnik je ostal stabilen (Old gen maks. 53,4 MB), brez napak v dnevniku. |
| **`M-PE-3`**<br>Zmogljivost | Maks. uporabnikov: 124<br>Prepustnost: 154,80 req/s<br>Spike (400 uporabnikov): 0 % napak | Maks. uporabnikov >= 150<br>Prepustnost >= 80 req/s<br>Spike napak < 5 % | **1** | Delno uspešno | Pri `stress` testu (do 800 uporabnikov, 46.478 zahtev, 0 % napak) je bil p95 pod 1500 ms do 124 uporabnikov (984,06 ms), pri 149 pa je narasel na 1599,93 ms. Ker je med 50 in 150, je ocena 1. Spike na 400 uporabnikov ni povzročil napak ali sesutja. |

## 2. Prilagoditve

1. **Podman in zunanji Maven:** Ker `docker` in `k6` nista bila nameščena na sistemu, sem uporabil `podman` (`postgres:16-alpine` in `grafana/k6`) ter Maven 3.9.9.
2. **Vzorčenje virov brez `pidstat`:** Porabo procesa Java sem meril z `ps` in `jstat -gc`, bazo pa s `podman stats` in `pg_stat_activity`.
3. **E2E testi (`M-FS-2`):**
   - Playwright (`TS-01`–`TS-06`) je tekel z `MockBackend` na vratih 5174 (namesto proti živemu zaledju na 5173), ker imajo testi vgrajene testne žetone in imena ter so bila vrata 5173 zasedena.
   - Cypress (`TS-07`–`TS-09`) se na Fedori 45 zaradi napake Electrona (`--no-sandbox` / `--smoke-test`) ni zagnal.
4. **Testni uporabniki za k6:** `seed_api.py` ustvari naključna imena, zato sem 30 uporabnikov v bazi posodobil na naslove iz `fixitnow_k6_test.js`, da sta prijava in ustvarjanje zahtevkov delovala.

## 3. Ocena karakteristik

- **Zmogljivostna učinkovitost:** povprečje (2 + 2 + 1) / 3 = **1,67** (brez ocene 0) -> **Sprejemljivo**.
- **Funkcionalna ustreznost:** `M-FS-2` ima oceno **1 (Pogojno sprejemljivo)**. Za končno oceno te karakteristike in celotnega sistema manjkajo še meritve ostalih članov.

## 4. Priloge

- Izpisi orodij: [mvn-test.log](rezultati/mvn-test.log), [playwright.log](rezultati/playwright.log), [cypress.log](rezultati/cypress.log), [k6-load.log](rezultati/k6-load.log), [m-pe-2-resources.csv](rezultati/m-pe-2-resources.csv), [k6-spike.log](rezultati/k6-spike.log), [k6-stress.log](rezultati/k6-stress.log), [k6-stress-stages.csv](rezultati/k6-stress-stages.csv), [backend.log](rezultati/backend.log)
- Pogovor z agentom UI: [pogovor_luka.md](pogovor_luka.md)
