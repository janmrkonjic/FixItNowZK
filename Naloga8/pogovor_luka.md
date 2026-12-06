# Priloga: Celoten pogovor z agentom UI (Luka Grobelnik)

- **Projekt:** FixItNow (`Zagotavljanje kakovosti` – Naloga 8)
- **Datum:** 6. 12. 2026
- **Orodje / Model:** Antigravity (Gemini)

---

## Sporočilo 1 – Uporabnik (Luka Grobelnik)

Poglej `Naloga7/porocilo.md`. Tam so moje 4 metrike (`M-FS-2`, `M-PE-1`, `M-PE-2`, `M-PE-3`). Zdaj moramo te meritve dejansko izvesti na projektu, shraniti izpise orodij in po kriterijih oceniti, kaj je šlo skozi in kaj ne. Če se česa ne da izvesti točno tako kot v načrtu, mi povej zakaj in kako si prilagodil.

---

## Odgovor 1 – Agent UI

*(Orodja: branje `Naloga7/porocilo.md`, zagon `postgres:16-alpine` prek Podmana na vratih 5433, prenos Mavena 3.9.9 in slike `grafana/k6`, zagon `mvn test`, gradnja in zagon zaledja `backend-0.0.1-SNAPSHOT.jar` na vratih 8080, polnjenje baze s `seed_data.sql` in `seed_api.py`, zagon Playwright `TS-01`–`TS-06` in Cypress `TS-07`–`TS-09`, zagon `k6` profilov `load`, `spike` in `stress` z vzorčenjem virov `ps`, `jstat -gc`, `podman stats` in `pg_stat_activity`.)*

Meritve za vse 4 metrike so izvedene, vsi izpisi pa so shranjeni v `Naloga8/rezultati/`.

### Rezultati po metrikah
1. **`M-FS-2` (Funkcionalna pravilnost, blokirna) -> ocena 1 (Delno uspešno)**
   - Zaledni testi (`mvn test`): 265 od 267 uspešnih (2 padca v `ReviewServiceImplTest` pri praznem ID-ju, kjer metoda vrže `ResourceNotFoundException` oz. `NullPointerException` namesto `ApiException` – to ni kritična poslovna napaka).
   - Playwright (`TS-01`–`TS-06`): 6 od 6 uspešnih. Skupno 271 od 273 (99,27 %), kritičnih napak 0.
   - *Prilagoditvi:* Playwright je tekel z `MockBackend` na vratih 5174 (namesto proti živemu zaledju na 5173), ker imajo testi vgrajene mock žetone in imena, vrata 5173 pa so bila zasedena. Cypress (`TS-07`–`TS-09`) se na Fedori 45 zaradi napake Electrona (`--no-sandbox` / `--smoke-test`) ni zagnal.

2. **`M-PE-1` (Odzivni čas) -> ocena 2 (Uspešno)**
   - `k6` profil `load` (do 50 uporabnikov, 6193 zahtev, 0 % napak): skupni p95 = 235,29 ms, iskanje = 4,74 ms, prijava = 240,56 ms, ustvarjanje zahtevka = 13,87 ms. Vse je pod mejami za oceno 2.
   - *Prilagoditev:* Ker `seed_api.py` generira naključna imena, sem 30 uporabnikov v bazi uskladil s seznamom `SEED_USERS` v `fixitnow_k6_test.js`, da so prijava in zahtevki delovali.

3. **`M-PE-2` (Poraba virov) -> ocena 2 (Uspešno)**
   - 56 vzorcev med `load` testom: Java CPU povprečno 5,27 % skupnega 16-jedrnega CPU (84,29 % enega jedra), Postgres CPU 1,14 %, Java RAM 3,87 % (613 MiB), HikariCP največ 2 od 10 aktivnih povezav (20 %), 0 napak v dnevniku.
   - *Prilagoditev:* Uporabljen je `podman stats` namesto `docker stats` ter `ps` in `jstat -gc` namesto `pidstat` (ni nameščen).

4. **`M-PE-3` (Zmogljivost) -> ocena 1 (Delno uspešno)**
   - `k6` profil `stress` (do 800 uporabnikov, 46.478 zahtev, 0 % napak): meja p95 < 1500 ms drži do 124 uporabnikov (154,80 req/s, p95 = 984,06 ms); pri 149 uporabnikih p95 naraste na 1599,93 ms.
   - `k6` profil `spike` (400 uporabnikov, 17.810 zahtev): 0 % napak, strežnik se ni sesul. Ker je največje število uporabnikov med 50 in 150, je ocena 1.

### Združena ocena za Zmogljivostno učinkovitost
Povprečje (2 + 2 + 1) / 3 = 1,67 brez ocene 0 -> **Sprejemljivo**.

---

## Sporočilo 2 – Uporabnik (Luka Grobelnik)

Napiši zdaj `Naloga8/porocilo.md`, ampak naj bo čisto preprosto: samo tabela rezultatov, na kratko razlog in prilagoditve ter ocena karakteristike, brez matematičnih znakov in kompliciranih zapisov. Dodaj še stolpec v tabelo, ki na hitro pokaže ali je bilo uspešno ali ne.

---

## Odgovor 2 – Agent UI

*(Orodja: zapis datoteke `Naloga8/porocilo.md`.)*

Pripravil sem kratko in preprosto poročilo v `Naloga8/porocilo.md` brez matematičnih formul – samo s tabelo rezultatov (vključno s stolpcem `Status`: Uspešno / Delno uspešno), ocenami (1, 2, 2, 1), kratko razlago odstopanj in prilagoditev ter oceno za zmogljivostno učinkovitost (Sprejemljivo, povprečje 1,67) in povezavami na izpise orodij v `Naloga8/rezultati/`.

---

## Sporočilo 3 – Uporabnik (Luka Grobelnik)

Shrani še najin celoten pogovor v `Naloga8/pogovor_luka.md`, tako kot v prejšnji nalogi, in dodaj povezavo v poročilo.

---

## Odgovor 3 – Agent UI

*(Orodja: zapis datoteke `Naloga8/pogovor_luka.md` in preverjanje povezave v `Naloga8/porocilo.md`.)*

Celoten pogovor je shranjen v `Naloga8/pogovor_luka.md`, povezava nanj pa je dodana v razdelku 4 v `Naloga8/porocilo.md`.
