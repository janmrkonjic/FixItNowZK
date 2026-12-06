# Priloga: Celoten pogovor z agentom UI (Luka Grobelnik)

- **Projekt:** FixItNow (`Zagotavljanje kakovosti` – Naloga 8)
- **Datum:** 6. 12. 2026
- **Orodje / Model:** Antigravity (Gemini)

---

## Sporočilo 1 – Uporabnik (Luka Grobelnik)

Poglej `Naloga7/porocilo.md`. Tam so moje 4 metrike (`M-FS-2`, `M-PE-1`, `M-PE-2`, `M-PE-3`). Zdaj moramo te meritve dejansko izvesti na projektu, shraniti izpise orodij in po kriterijih oceniti, kaj je šlo skozi in kaj ne. Če se česa ne da izvesti točno tako kot v načrtu, mi povej zakaj in kako si prilagodil.

---

## Odgovor 1 – Agent UI

*(Orodja: branje `Naloga7/porocilo.md`, zagon `postgres:16-alpine` prek Podmana na `:5433`, prenos Mavena `3.9.9` in slike `grafana/k6`, zagon `mvn test`, gradnja in zagon zaledja `backend-0.0.1-SNAPSHOT.jar` na `:8080`, polnjenje baze s `seed_data.sql` in `seed_api.py`, zagon Playwright `TS-01`–`TS-06` in Cypress `TS-07`–`TS-09`, zagon `k6` profilov `load`, `spike` in `stress` z vzorčenjem virov `ps`, `jstat -gc`, `podman stats` in `pg_stat_activity`.)*

Meritve za vse 4 metrike so izvedene, vsi izpisi pa so shranjeni v `Naloga8/rezultati/`.

### Rezultati po metrikah
1. **`M-FS-2` (*Functional correctness*, blokirna) → ocena `1` (*Pogojno sprejemljivo*)**
   - Zaledni testi (`mvn test`): `265/267` uspešnih (`2` padca v `ReviewServiceImplTest` pri `null` ID-ju, kjer metoda vrže `ResourceNotFoundException` oz. `NullPointerException` namesto `ApiException` – to ni kritična domenska napaka).
   - Playwright (`TS-01`–`TS-06`): `6/6` uspešnih. Skupno $271/273 \implies X_{\text{FCr}} = 99{,}27\,\%$, $N_{\text{crit}} = 0$.
   - *Prilagoditvi:* Playwright je tekel z `MockBackend` na vratih `5174` (namesto `USE_LIVE_BACKEND=true` na `5173`), ker imajo testi vgrajene mock žetone in imena, vrata `5173` pa so bila zasedena. Cypress (`TS-07`–`TS-09`) se na Fedori 45 zaradi napake Electrona (`--no-sandbox` / `--smoke-test`) ni zagnal.

2. **`M-PE-1` (*Time behaviour*) → ocena `2` (*Sprejemljivo*)**
   - `k6` `PROFILE=load` (do 50 VUs, $6193$ zahtev, `0,00 %` napak): $T_{p95} = 235{,}29\text{ ms}$, iskanje $4{,}74\text{ ms}$, prijava $240{,}56\text{ ms}$, ustvarjanje zahtevka $13{,}87\text{ ms}$. Vse je pod mejami za oceno `2`.
   - *Prilagoditev:* Ker `seed_api.py` generira naključna imena, sem 30 uporabnikov v bazi uskladil s seznamom `SEED_USERS` v `fixitnow_k6_test.js`, da so prijava in zahtevki delovali.

3. **`M-PE-2` (*Resource utilization*) → ocena `2` (*Sprejemljivo*)**
   - 56 vzorcev med `load` testom: Java CPU povpr. `5,27 %` skupnega 16-jedrnega CPU (`84,29 %` enega jedra), Postgres CPU `1,14 %`, Java RAM `3,87 %` (`613 MiB`), HikariCP maks. `2/10` aktivnih povezav (`20 %`), `0` napak v dnevniku.
   - *Prilagoditev:* Uporabljen je `podman stats` namesto `docker stats` ter `ps` in `jstat -gc` namesto `pidstat` (ni nameščen).

4. **`M-PE-3` (*Capacity*) → ocena `1` (*Pogojno sprejemljivo*)**
   - `PROFILE=stress` (do 800 VUs, $46.478$ zahtev, `0,00 %` napak): meja $T_{p95} < 1500\text{ ms}$ drži do **$U_{\text{max}} = 124\text{ VUs}$** ($R_{\text{max}} = 154{,}80\text{ req/s}$, $p95 = 984{,}06\text{ ms}$); pri `149 VUs` p95 naraste na `1599,93 ms`.
   - `PROFILE=spike` (400 VUs, $17.810$ zahtev): `0,00 %` napak, strežnik se ni sesul. Ker je $50 \le 124 < 150$, je ocena `1`.

### Združena ocena za Zmogljivostno učinkovitost
Povprečje $\bar{O}_K = (2 + 2 + 1) / 3 = 1{,}67 \ge 1{,}67$ brez ocene `0` $\implies$ **Sprejemljivo**.

---

## Sporočilo 2 – Uporabnik (Luka Grobelnik)

Napiši zdaj `Naloga8/porocilo.md`, ampak naj bo čisto preprosto: samo tabela rezultatov, na kratko razlog in prilagoditve ter ocena karakteristike, brez nakladanja.

---

## Odgovor 2 – Agent UI

*(Orodja: zapis datoteke `Naloga8/porocilo.md`.)*

Pripravil sem kratko poročilo v `Naloga8/porocilo.md` zgolj s tabelo izmerjenih vrednosti, ocenami (`1`, `2`, `2`, `1`), kratko razlago odstopanj in prilagoditev ter združeno oceno za zmogljivostno učinkovitost (*Sprejemljivo*, $\bar{O}_K = 1{,}67$) in povezavami na izpise orodij v `Naloga8/rezultati/`.

---

## Sporočilo 3 – Uporabnik (Luka Grobelnik)

Shrani še najin celoten pogovor v `Naloga8/pogovor_luka.md`, tako kot v prejšnji nalogi, in dodaj povezavo v poročilo.

---

## Odgovor 3 – Agent UI

*(Orodja: zapis datoteke `Naloga8/pogovor_luka.md` in preverjanje povezave v `Naloga8/porocilo.md`.)*

Celoten pogovor je shranjen v `Naloga8/pogovor_luka.md`, povezava nanj pa je dodana v razdelku `4. Priloge` v `Naloga8/porocilo.md`.
