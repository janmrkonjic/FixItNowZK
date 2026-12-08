# Priloga: Celoten pogovor z agentom UI (Jan Mrkonjič)

- **Projekt:** FixItNow (`Zagotavljanje kakovosti` – Naloga 8)
- **Datum:** 8. 12. 2026
- **Orodje / Model:** Antigravity (Gemini)

---

## Sporočilo 1 – Uporabnik (Jan Mrkonjič)

pomagaj mi narediti naslednjo nalogo, to je naloga 8. luka in alan sta ze naredila svoj del, tako da preglej kaj sta onadva naredila in za mene naredi podobno kot sta ona. tukaj so celotna navodila za to nalogo:
V okviru naloge boste izvedli meritve po specifikaciji, ki ste jo pripravili v Nalogi 7. Izvedite meritve za vse metrike iz specifikacije in zapišite pridobljene vrednosti. Za vsako metriko uporabite kriterije odločanja in ugotovite, ali je mejna vrednost dosežena. Nato uporabite kriterije za vrednotenje in za vsako izbrano karakteristiko ugotovite, v kolikšni meri rešitev izpolnjuje zahteve glede kakovosti.

Če katere od metrik ni bilo mogoče izmeriti tako, kot ste načrtovali, to zapišite, pojasnite razlog in opišite, kako ste specifikacijo prilagodili. Mejnih vrednosti po izvedbi meritev ne spreminjajte, razen če spremembo utemeljite z razlogom, ki ni povezan z dobljenim rezultatom.

Pripravite poročilo o presoji, kjer strnete in povzamete vaše ugotovitve.

Oddaja naloge:

Poročilo o presoji, izpisi oziroma poročila uporabljenih orodij kot dokaz meritev ter celoten pogovor z agentom UI.

---

## Odgovor 1 – Agent UI

*(Orodja: pregled `Naloga7/porocilo.md`, `Naloga8/porocilo.md`, `Naloga3/porocilo.md`, `naloga4/fixitnow_security_test.py`, `SecurityConfig.java`, `backend/pom.xml`, `frontend/src/App.tsx`; izvedba `npm audit --json` v `frontend/`.)*

Pregledal sem specifikacijo v `Naloga7/porocilo.md` ter že opravljeno delo Luke in Alana v `Naloga8/porocilo.md`. Tvoj del obsega:
- `M-FS-1` (*Functional completeness* – RTM za 24 podzahtev `F-01`–`F-08`),
- `M-SE-1` (*Confidentiality* – DAST + `SecurityConfig.java`),
- `M-SE-2` (*Integrity* – DAST + OWASP ZAP),
- `M-SE-3` (*Resistance* – brute-force na `/login` in `/2fa/verify`, `npm audit`, OWASP ZAP `Retire.js`, SCA zaledja),
- ter končno združitev ocen vseh 12 metrik in odločitev *Go/No-Go* v `Naloga8/porocilo.md`.

Že sem izvedel `npm audit --json` za `frontend/` (`Naloga8/rezultati/npm-audit-jan.json`: 2 kritični in 11 visokih ranljivosti) ter preveril `SecurityConfig.java` in manjkajoči UI za vklop 2FA. Za zagon baze PostgreSQL (`backend_postgres`), zaledja Spring Boot in skenerja OWASP ZAP pa prosim zaženi **Docker Desktop** in javi, ko bo tekel.

---

## Sporočilo 2 – Uporabnik (Jan Mrkonjič)

docker je zagnan

---

## Odgovor 2 – Agent UI

*(Orodja: ponastavitev in zagon `backend_postgres` prek `docker compose`, zagon Spring Boot 3.5.14 na `:8080` in Vite na `:5173`, nalaganje `seed_data.sql`, izvedba RTM revizije `M-FS-1`, izvedba DAST skripte `fixitnow_security_test.py` s popravljeno kategorijo `LOCKSMITH` in dodatnih testov za `/api/v1/users/me` ter 20-kratni brute-force na `/api/v1/auth/2fa/verify`, zagon `ghcr.io/zaproxy/zaproxy:stable` (`zap-baseline.py`), izvoz `mvn dependency:list` in SCA revizija 113 odvisnosti prek OSV.dev API, dopolnitev `Naloga8/porocilo.md` in zapis `Naloga8/pogovor_jan.md`.)*

Vse tvoje meritve (`M-FS-1`, `M-SE-1`, `M-SE-2`, `M-SE-3`) so izvedene, izpisi orodij shranjeni v `Naloga8/rezultati/`, skupno poročilo `Naloga8/porocilo.md` pa je dopolnjeno s tvojimi rezultati, prilagoditvami in končno oceno vseh 4 karakteristik ter celotnega sistema:

1. **`M-FS-1` (Funkcionalna popolnost) -> ocena 0 (Neuspešno)**
   - Implementiranih je **23 od 24** podzahtev (**95,83 %**). Manjka `F-01.3` (UI za vklop/izklop 2FA TOTP – komponente `TwoFactorSetupCard`/`EnableCard`/`DisableCard` obstajajo, vendar niso vključene v nobeno stran na `/profile` ali `/profile/edit`). Ker `F-01` spada med jedrne sklope, je po pravilih iz Naloge 7 ocena `0`.
2. **`M-SE-1` (Zaupnost, blokirna) -> ocena 0 (Neuspešno)**
   - **3 od 7** preverjanj uspešnih (**42,86 %**), **2** kritični razkritji: horizontalni IDOR na `GET /api/tickets/{id}` (`200 OK`) in manjkajoča kontrola vloge na `GET /api/tickets/nearby` (`200 OK`); `/api/v1/admin/users` vrne `500` namesto `403`, `/swagger-ui/index.html` pa je javno odprt.
3. **`M-SE-2` (Celovitost, blokirna) -> ocena 0 (Neuspešno)**
   - **11 od 14** preverjanj uspešnih (**78,57 %** < 80 %), uspešnih manipulacij baze/žetonov **0**. Vsi testi SQLi, JWT in CORS so uspešni; padli so `PATCH /api/v1/users/me` (nefiltriran HTML), `POST /api/tickets/{id}/cancel` (`500` namesto `403`, akcija je sicer blokirana) in manjkajoča glava `CSP` (potrjeno z OWASP ZAP `[10038]`).
4. **`M-SE-3` (Odpornost) -> ocena 0 (Neuspešno)**
   - Brute-force na `/api/v1/auth/login` (20× `401`) in `/api/v1/auth/2fa/verify` (20× `400`) nima omejevanja hitrosti ($K_{\text{bf}} > 20$); `/api/v1/public/stats` ostane dostopen (`200 OK`). SCA analiza najde 2 Critical + 11 High (`npm audit`) in 12 Critical + 21 High (OSV.dev nad 113 Maven odvisnostmi), OWASP ZAP (`Retire.js`) pa opozori na `swagger-ui-bundle.js`.

### Končna ocena sistema
- **Funkcionalna ustreznost:** 0,67 -> **Nesprejemljivo**
- **Varnost:** 0,00 -> **Nesprejemljivo (No-Go)**
- **Zmogljivostna učinkovitost:** 1,67 -> **Sprejemljivo**
- **Zanesljivost:** 1,33 -> **Pogojno sprejemljivo**
- **Skupno (12 metrik):** **0,92** (z dvema blokirnima ocenama `0` pri `M-SE-1` in `M-SE-2`) -> **Nesprejemljivo (No-Go)**.
