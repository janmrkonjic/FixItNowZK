# Poročilo – Naloga 8: Izvedba meritev kakovosti (Luka Grobelnik)

Izvedene so meritve za moje 4 metrike iz specifikacije v [Naloga7/porocilo.md](../Naloga7/porocilo.md) (`M-FS-2`, `M-PE-1`, `M-PE-2`, `M-PE-3`). Vsi izpisi orodij so v mapi [rezultati/](rezultati/).

## 1. Tabela rezultatov

| Metrika | Izmerjena vrednost | Mejna vrednost (ocena `2`) | Ocena | Razlog in opombe |
| :--- | :--- | :--- | :---: | :--- |
| **`M-FS-2`**<br>*Functional correctness* *(blokirna)* | $X_{\text{FCr}} = 99{,}27\,\%$ ($271/273$)<br>$N_{\text{crit}} = 0$ | $X_{\text{FCr}} = 100\,\%$<br>$N_{\text{crit}} = 0$ | **1** | Zaledni testi (`mvn test`): $265/267$ uspešnih; 2 padca v `ReviewServiceImplTest` (ob `null` ID-ju vrže `ResourceNotFoundException` oz. `NullPointerException` namesto `ApiException` – ni kritična domenska napaka). Playwright (`TS-01`–`TS-06`): $6/6$ uspešnih. Cypress (`TS-07`–`TS-09`) se na Fedori 45 ni zagnal. |
| **`M-PE-1`**<br>*Time behaviour* | $T_{p95} = 235{,}29\text{ ms}$<br>$T_{\text{search},p95} = 4{,}74\text{ ms}$<br>$T_{\text{login},p95} = 240{,}56\text{ ms}$<br>$T_{\text{ticket},p95} = 13{,}87\text{ ms}$ | $T_{p95} < 500\text{ ms}$<br>search $< 350\text{ ms}$<br>login $< 800\text{ ms}$<br>ticket $< 600\text{ ms}$ | **2** | Profil `load` (do 50 VUs, $6193$ zahtev, $0{,}00\,\%$ napak). Vsi 95. percentili so pod mejo za oceno `2`. |
| **`M-PE-2`**<br>*Resource utilization* | CPU Java: $5{,}27\,\%$ skupno ($84{,}29\,\%$ enega jedra)<br>CPU Postgres: $1{,}14\,\%$<br>RAM Java: $3{,}87\,\%$ ($613\text{ MiB}$)<br>HikariCP: maks. $2/10$ ($20\,\%$), $N_{\text{pool}} = 0$ | $U_{\text{CPU}} \le 70\,\%$<br>$U_{\text{RAM}} \le 75\,\%$<br>$U_{\text{DB}} \le 80\,\%$<br>$N_{\text{pool}} = 0$ | **2** | 56 vzorcev med profilom `load`. Bazen HikariCP ni bil zasičen, pomnilnik JVM je ostal stabilen (`jstat` Old gen maks. $53{,}4\text{ MB}$), brez `OutOfMemoryError` ali `SQLTransientConnectionException`. |
| **`M-PE-3`**<br>*Capacity* | $U_{\text{max}} = 124\text{ VUs}$<br>$R_{\text{max}} = 154{,}80\text{ req/s}$<br>`spike` (400 VUs): $0{,}00\,\%$ napak | $U_{\text{max}} \ge 150\text{ VUs}$<br>$R_{\text{max}} \ge 80\text{ req/s}$<br>`spike` napak $< 5\,\%$ | **1** | Pri profilu `stress` (do 800 VUs, $46.478$ zahtev, $0{,}00\,\%$ napak) je $T_{p95} < 1500\text{ ms}$ veljal do $124\text{ VUs}$ ($984{,}06\text{ ms}$), pri $149\text{ VUs}$ pa je narasel na $1599{,}93\text{ ms}$. Ker je $50 \le 124 < 150$, je ocena `1`. Sunka `spike` (400 VUs) ni zrušil strežnika ($0{,}00\,\%$ napak). |

## 2. Prilagoditve načrta merjenja

1. **Podman namesto Dockerja in `k6` v vsebniku:** Na gostitelju sta bila uporabljena `podman` (`postgres:16-alpine` na vratih `5433`, `grafana/k6`) in ročno nameščen Maven `3.9.9`, ker `docker` in lokalni `k6` nista nameščena.
2. **Vzorčenje virov brez `pidstat`:** Ker `pidstat` ni nameščen, je bila poraba procesa `java` merjena z `ps` in `jstat -gc`, poraba baze pa s `podman stats` in `pg_stat_activity`.
3. **E2E testi (`M-FS-2`):**
   - Playwright `TS-01`–`TS-06` so tekli z `MockBackend` na vratih `5174` (namesto `USE_LIVE_BACKEND=true` na `5173`), ker imajo testi vnaprej zapisane mock žetone in imena ter ker so bila vrata `5173` zasedena.
   - Cypress `TS-07`–`TS-09` se na Fedori 45 zaradi napake binarnega zagona Electrona (`--no-sandbox` / `--smoke-test`) ni zagnal.
4. **Uskladitev `SEED_USERS`:** `seed_api.py` ustvari naključna slovenska imena, zato smo 30 testnih uporabnikov (`CUSTOMER`) v bazi posodobili na e-poštne naslove iz `naloga4/fixitnow_k6_test.js`, da sta prijava in ustvarjanje zahtevkov delovala brez napak.

## 3. Vrednotenje karakteristik

- **Zmogljivostna učinkovitost** (*Performance efficiency*): $\bar{O}_K = (2 + 2 + 1) / 3 = 1{,}67 \ge 1{,}67$, brez ocene `0` $\implies$ **Sprejemljivo**.
- **Funkcionalna ustreznost** (*Functional suitability*): `M-FS-2` dosega oceno **1 – Pogojno sprejemljivo** (ni blokirne `0`); končna ocena karakteristike in celotnega sistema zahteva še meritve preostalih članov (`M-FS-1`, `M-FS-3`, `M-SE-1..3`, `M-RE-1..3`).

## 4. Priloge

- Izpisi orodij: [mvn-test.log](rezultati/mvn-test.log), [playwright.log](rezultati/playwright.log), [cypress.log](rezultati/cypress.log), [k6-load.log](rezultati/k6-load.log), [m-pe-2-resources.csv](rezultati/m-pe-2-resources.csv), [k6-spike.log](rezultati/k6-spike.log), [k6-stress.log](rezultati/k6-stress.log), [k6-stress-stages.csv](rezultati/k6-stress-stages.csv), [backend.log](rezultati/backend.log)
- Pogovor z agentom UI: [pogovor_luka.md](pogovor_luka.md)
