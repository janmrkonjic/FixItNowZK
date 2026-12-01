# Priloga: Celoten pogovor z agentom UI (Jan Mrkonjič)

- **Projekt:** FixItNow (`Zagotavljanje kakovosti` – Naloga 7)
- **Datum:** 1. 12. 2026
- **Orodje / Model:** Antigravity (Gemini)

---

## Sporočilo 1 – Uporabnik (Jan Mrkonjič)

Pri predmetu Zagotavljanje kakovosti delamo na projektu FixItNow (v tem repozitoriju) nalogo za načrtovanje presoje kakovosti po postopku ISO/IEC 25040 na podlagi modela ISO/IEC 25010:2023. Meritve se v tej nalogi ŠE NE izvedejo (pokrijemo le korake 1–3 po ISO/IEC 25040).

V 3-članski ekipi (Jan Mrkonjič, Luka Grobelnik, Alan Labaš) smo se že dogovorili za skupni model kakovosti s 4 karakteristikami (po 3 podkarakteristike na karakteristiko = 12 metrik, enakomerno 4 na člana):
1. Funkcionalna ustreznost (Functional Suitability): Functional completeness (Jan – M-FS-1), Functional correctness (Luka – M-FS-2), Functional appropriateness (Alan – M-FS-3)
2. Varnost (Security – Jan): Confidentiality (M-SE-1), Integrity (M-SE-2), Resistance [nova v 2023] (M-SE-3)
3. Zmogljivostna učinkovitost (Performance Efficiency – Luka): Time behaviour (M-PE-1), Resource utilization (M-PE-2), Capacity (M-PE-3)
4. Zanesljivost (Reliability – Alan): Faultlessness [preimenovana v 2023] (M-RE-1), Fault tolerance (M-RE-2), Recoverability (M-RE-3)

Najprej preglej dejanski projekt v repozitoriju (README.md, CLAUDE.md, Naloga3/porocilo.md ter naloga4/fixitnow_security_test.py in naloga4/porocilo.md), da bodo vse končne točke, funkcionalni sklopi in orodja 100 % resnični za FixItNow.

Nato ustvari kratko, jedrnato, a vsebinsko popolno poročilo v datoteki `Naloga7/porocilo.md` v slovenščini, ki naj vsebuje:
1. Opredelitev presoje (ISO/IEC 25040 – Korak 1): predmet presoje (FixItNow: Spring Boot, PostgreSQL v Dockerju, React/TS), namen, deležniki, raven strogosti in jasna opomba, da meritev še ne izvajamo.
2. Model kakovosti (ISO/IEC 25010:2023): pregled 4 izbranih karakteristik z utemeljitvijo izbire in razdelitvijo po članih + kratka tabela z utemeljitvijo izključitve ostalih 5 karakteristik (Compatibility, Interaction capability, Maintainability, Flexibility, Safety).
3. Specifikacija merjenja (ISO/IEC 25040 – Korak 2):
   - 3.1 Enotna 3-stopenjska ocenjevalna lestvica: Sprejemljivo (2), Pogojno sprejemljivo (1), Nesprejemljivo (0), ter pravila združevanja na raven karakteristike in sistema (blokirni kriteriji: M-SE-1, M-SE-2, M-FS-2).
   - 3.2 Funkcionalna ustreznost: izpolni samo moj del `M-FS-1` (Functional completeness – sledljivost F-01–F-08), za `M-FS-2` (Luka) in `M-FS-3` (Alan) pusti kratka `[TODO]` označevalnika.
   - 3.3 Varnost (moj del): podrobno, a jedrnato specificiraj `M-SE-1` (Confidentiality), `M-SE-2` (Integrity) in `M-SE-3` (Resistance), vsako z definicijo/formulo (sklic na ISO/IEC 25023 kjer smiselno), konkretnim načinom merjenja in orodji na FixItNow (npr. fixitnow_security_test.py, OWASP ZAP, npm audit / Dependency-Check) ter 3-stopenjskimi mejnimi vrednostmi.
   - 3.4 Zmogljivostna učinkovitost in 3.5 Zanesljivost: pusti samo kratka `[TODO]` označevalnika za Luko in Alana.
4. Kritična verifikacija metrik (moj del): pregledna tabela za `M-FS-1` in `M-SE-1..3`, ki za vsako metriko odgovori na 3 obvezna vprašanja: (a) ali res meri izbrano podkarakteristiko (vključno z iskreno omejitvijo), (b) ali jo je mogoče izmeriti na projektu FixItNow, (c) na čem temelji mejna vrednost (konkreten vir/standard, npr. ISO/IEC 25023, OWASP ASVS, OWASP Top 10, CVSS v3.1). Dodaj še kratko tabelo 2 zavrnjenih/preoblikovanih metrik med načrtovanjem ter `[TODO]` označevalnik za Luko in Alana.
5. Okvirni načrt izvedbe presoje (ISO/IEC 25040 – Korak 3): kratka tabela zaporedja meritev, okolja in odgovornih članov.
6. Priloga: prazen razdelek za celoten pogovor z agentom UI.

Pomembno:
- Ne izvajaj nobenih meritev ali testov.
- Piši kratko, jedrnato in strokovno brez odvečnega balasta.
- Uporabljaj izključno terminologijo ISO/IEC 25010:2023.

---

## Odgovor 1 – Agent UI

*(Orodja: branje datotek `README.md`, `CLAUDE.md`, `Naloga3/porocilo.md`, `naloga4/fixitnow_security_test.py`, `naloga4/porocilo.md`, `backend/pom.xml`, `frontend/package.json`, `backend/CLAUDE.md`, `backend/src/main/java/com/example/backend/config/SecurityConfig.java`; zapis datoteke `Naloga7/porocilo.md`.)*

Pregledal sem projektno dokumentacijo in obstoječe testne artefakte v repozitoriju (`README.md`, `CLAUDE.md`, `Naloga3/porocilo.md`, `naloga4/fixitnow_security_test.py`, `naloga4/porocilo.md` ter konfiguracijo v `backend/pom.xml`, `frontend/package.json` in `SecurityConfig.java`) ter pripravil poročilo v `Naloga7/porocilo.md`.

### Povzetek vsebine v `Naloga7/porocilo.md`
1. **Opredelitev presoje (ISO/IEC 25040 – Korak 1):** opis predmeta presoje (FixItNow: Spring Boot 3.5.14 / Java 25, PostgreSQL 16 v Dockerju na vratih `5433`, React 19 / TypeScript / Vite), namen, deležniki, kombinirana raven strogosti in izrecna opomba, da meritev v tej nalogi še ne izvajate.
2. **Model kakovosti (ISO/IEC 25010:2023):** 4 izbrane karakteristike s po 3 podkarakteristikami (enakomerna razdelitev po članih, vključno s posodobljeno terminologijo *Resistance* in *Faultlessness*) ter tabela z utemeljitvijo izključitve ostalih 5 karakteristik (*Compatibility*, *Interaction capability*, *Maintainability*, *Flexibility*, *Safety*).
3. **Specifikacija merjenja (ISO/IEC 25040 – Korak 2):**
   - enotna 3-stopenjska lestvica (**2 / 1 / 0**) ter pravila združevanja na raven karakteristike in sistema z blokirnimi kriteriji (`M-SE-1`, `M-SE-2`, `M-FS-2`),
   - v celoti specificiran tvoj del: **`M-FS-1`** (sledljivost 24 atomarnih podzahtev čez `F-01`–`F-08`, ISO/IEC 25023 *FCo-1*) ter **`M-SE-1`** (*Confidentiality*, *SCo-1*), **`M-SE-2`** (*Integrity*, *SIn-1/2*) in **`M-SE-3`** (*Resistance*: brute-force + SCA/CVE s CVSS v3.1) s konkretnimi končnimi točkami in orodji na FixItNow (`naloga4/fixitnow_security_test.py`, OWASP ZAP `2.17.0`, `npm audit`, OWASP Dependency-Check),
   - kratki `[TODO]` označevalniki za Luko (`M-FS-2`, `M-PE-1..3`) in Alana (`M-FS-3`, `M-RE-1..3`).
4. **Kritična verifikacija metrik:** tabela s 3 obveznimi vprašanji (vključno z omejitvami in viri: ISO/IEC 25023, OWASP ASVS v4.0.3, OWASP Top 10:2021, CVSS v3.1) za `M-FS-1` in `M-SE-1..3`, tabela 2 zavrnjenih/preoblikovanih metrik (*MTBSI* in neuteženo število opozoril ZAP) ter `[TODO]` označevalnika za sočlana.
5. **Okvirni načrt izvedbe presoje (ISO/IEC 25040 – Korak 3):** 6-fazno zaporedje meritev, testno okolje, orodja in odgovorni člani.
6. **Priloga:** prazen razdelek za vstavitev celotnega pogovora z agentom UI.

Noben test ali meritev nista bila izvedena. Če želiš pred oddajo še neodvisno recenzijo končnega poročila (ko bosta dodana tudi Lukov in Alanov del), samo povej.

---

## Sporočilo 2 – Uporabnik (Jan Mrkonjič)

ali lahko celotno porocilo skrajsas in se osredotocis samo na zahteve, ki jih je potrebno narediti za nalogo:
Na izbranem projektu boste izvedli presojo kakovosti po postopku ISO/IEC 25040. Na podlagi modela ISO/IEC 25010:2023 izberite 3–4 karakteristike kakovosti, ki so za vaš projekt najpomembnejše, in izbiro utemeljite. Za vsako izbrano podkarakteristiko določite vsaj eno merljivo metriko, kriterije odločanja (mejne vrednosti) in način merjenja. Za vsako metriko nato preverite, ali res meri izbrano podkarakteristiko, ali jo je na vašem projektu mogoče izmeriti in na čem temelji mejna vrednost. Meritve za sedaj še ne izvedete.

---

## Odgovor 2 – Agent UI

*(Orodja: prepis skrajšane različice datoteke `Naloga7/porocilo.md`.)*

Poročilo v `Naloga7/porocilo.md` sem skrajšal in strnil izključno na zahtevane elemente naloge:

- **Uvod (ISO/IEC 25040 – Korak 1):** jedrnat opis predmeta presoje (FixItNow), ekipe, namena, ravni strogosti in obsega (brez izvajanja meritev).
- **1. Izbor in utemeljitev 4 karakteristik (ISO/IEC 25010:2023):** ena pregledna tabela z delitvijo po članih ter kratek stavek z utemeljitvijo izključitve ostalih 5 karakteristik.
- **2. Metrike, način merjenja in mejne vrednosti (Korak 2):** strnjena pravila ocenjevanja (0–2 + blokirni kriteriji) ter jedrnate specifikacije za tvoje 4 metrike (`M-FS-1`, `M-SE-1`, `M-SE-2`, `M-SE-3`) s `[TODO]` mesti za Luko in Alana.
- **3. Kritična verifikacija metrik:** kompaktna tabela s 3 zahtevanimi vprašanji (kaj meri + omejitev, merljivost na FixItNow, vir mejne vrednosti) in `[TODO]` za sočlana.
- **4. Okvirni načrt izvedbe (Korak 3)** in **5. Priloga** za pogovor z agentom UI.

---

## Sporočilo 3 – Uporabnik (Jan Mrkonjič)

zdaj pa zelim da v mapo naloga7 dodas se celoten pogovor, ki sma ga imela in ga shranis v pogovor_jan.md

---

## Odgovor 3 – Agent UI

Celoten pogovor je shranjen v datoteko `Naloga7/pogovor_jan.md`.
