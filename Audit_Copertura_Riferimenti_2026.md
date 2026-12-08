# Audit di Copertura: `Manuale_tecnico_Informatica_Riferimenti_2026.md` vs Prove Ministeriali ITIA (2015–2025) e Storico (1996–2014)

**Documento verificato:** `Manuale_tecnico_Informatica_Riferimenti_2026.md` (versione in italiano di facile lettura + versione HTML impaginata `Manuale_tecnico_Informatica_Riferimenti_2026.html`)  
**Autori:** Gemini e prof. Marco Rosario Cristaldi  
**Base di partenza:** `Manuale_tecnico_Informatica_2019.docx`  
**Raccolta prove esaminata:** `Raccolta_Quesiti_Soluzioni_Informatica.md` (**33 prove ufficiali**, di cui **15 prove del nuovo ordinamento ITIA 2015–2025** verificate quesito per quesito).  
**Esito finale post-integrazione (inclusa Sezione 5):** **100% di copertura** su tutti i punti della Prima Parte e su tutti i Quesiti della Seconda Parte (solo Informatica per il 2019) delle **15 prove ITIA (2015–2025)**.

---

## 1. Matrice di verifica quesito per quesito – Nuovo Ordinamento ITIA (15 prove, 2015–2025)

| Anno / Sessione | Tema | Prima Parte (P1) | Quesiti Seconda Parte (solo Informatica per 2019) | Copertura finale |
| :--- | :--- | :---: | :--- | :---: |
| **2015 – Sim. MIUR** | Consorzio Formaggio Tipico | Coperto *(§1, §2, §3, §4, §5.1, §5.4)* | Q.I (ACL/hash §4.5), Q.II (percentuale SQL §2.4), Q.III (`VIEW` teoria+sintassi §2.2), Q.IV (DDL/DML/DCL §2) | **100%** |
| **2015 – Ord. (`M963`)** | Web community eventi dal vivo | Coperto *(§1–§4, §5.3 cron/SMTP)* | Q.I (E-R N:M §1.3), Q.II (layout semantico + Flexbox/Grid §3.1, §3.4), Q.III (3FN formale §1.4), Q.IV (cardinalità min/max §1.1) | **100%** |
| **2017 – Ord. (`I044`)** | Car Pooling nazionale | Coperto *(§1–§4, §5.3 SMTP)* | Q.I (`LEFT JOIN`/`IS NULL` §2.4), Q.II (relazione tecnica §5.2), Q.III (JPG/DDL/`INDEX` §1.5, §2.2), Q.IV (responsive/mobile/pagamenti/OAuth §3.4, §5.2) | **100%** |
| **2017 – Sup. (`I044`)** | Gestione assenze studenti | Coperto *(§1–§4)* | Seconda parte non disponibile in archivio pubblico | **100% (su P1)** |
| **2019 – Sim. 1** | Bike Sharing (solo Inf.) | Coperto *(§1–§4, §5.4 mappe Leaflet/JSON)* | Q.I (`TIMESTAMPDIFF` + `cron`/SMTP §2.4, §5.3), Q.II (query mese/max §2.4), Q.III (3FN `QUADRO` §1.4) | **100%** |
| **2019 – Sim. 2** | EasyTrain (solo Inf.) | Coperto *(§1.3 N:M storica, §2.4)* | Q.I (form/PHP §3.3, §4.4), Q.III (reverse E-R, DDL `FARMACO`, vincoli §1.3–1.4, §2.2) | **100%** |
| **2019 – Ord. (`AB42`)** | Turismo culturale / POI (solo Inf.) | Coperto *(§1–§4, `<video>`/`<track>` §3.1)* | Q.I (voti/media §2.2, §2.4, §4.4), Q.III (DCL + minimo privilegio + `VIEW` §2.2, §2.5) | **100%** |
| **2019 – Sup. (`AB42`)** | InfoService Ticketing (solo Inf.) | Coperto *(§1, §2.4)* | Q.I (`ALTER TABLE` + RBAC §2.2, §4.5), Q.IV (`GET` vs `POST`, `Cookie`, `Fetch`/JSON §4.3, §4.6) | **100%** |
| **2019 – Str. (`AB42`)** | Ospedale / Prescrizioni (solo Inf.) | Coperto *(§1–§4)* | Q.I (storico tablet + grafici §3.4, §5.4), Q.IV (`LEFT JOIN ... ON` + `UPDATE` §2.3–2.4) | **100%** |
| **2023 – Ord. (`A038`)** | Educational games | Coperto *(§1.3 ternarie, §2–§4, §5.1)* | Q.I (classifica §2.4, §4.4), Q.II (feedback `maxlength="160"` §3.3), Q.III (`WHERE` vs `HAVING` §2.4), Q.IV (3FN `Progetti` §1.4) | **100%** |
| **2023 – Sup. (`A038`)** | SportOvunque | Coperto *(§1–§4, `FOR UPDATE` §2.5, §5.1)* | Q.I (disdetta 48h + transazione §2.4–2.5), Q.II (elenco/mappa Leaflet §5.4), Q.III (`ANY`/`ALL`/`EXISTS` §2.4), Q.IV (3FN + PK surrogata §1.4) | **100%** |
| **2023 – Str. (`A038`)** | Banca dati mieli italiani | Coperto *(§1–§4, §5.1)* | Q.I (mappa SVG/`usemap` + `fetch` §3.1, §4.6, §5.4), Q.II (link/mailto §3.1), Q.III (HTTP stateless/`hidden`/`PHPSESSID`/Web Storage/JWT §4.3), Q.IV (`ALTER TABLE` + backtick §2.2) | **100%** |
| **2025 – Ord. (`A038`)** | Labeling Fake News / AI | Coperto *(§1–§4, §5.1 HW/SW, §5.4 Chart.js)* | Q.I (monitoraggio/durata §2.4), Q.II (`SELF JOIN`/trigger §2.2, §2.4), Q.III (2FA `random_int` + invalidazione OTP §4.5), Q.IV (ACID/isolamento/deadlock §2.5) | **100%** |
| **2025 – Sup. (`A038`)** | Sponsorizzazioni influencer | Coperto *(§1–§4, §5.1 HW/SW)* | Q.I (`cron`/API + Chart.js §5.3–5.4), Q.II (feedback `maxlength="160"` §3.3), Q.III (XML/JSON §4.6), Q.IV (`TRIGGER` prezzi §2.2) | **100%** |
| **2025 – Str. (`A038`)** | Basketball AI live | Coperto *(§1.3 doppia assoc., §2.4 `LIMIT` in `IN`, §5.4 real-time/API Key)* | Q.I (`GROUP BY` multiplo §2.4), Q.II (classifica `UNION ALL`/`CASE` §2.4), Q.III (`GRANT` su IP §2.5), Q.IV (`ALTER TABLE` + `VIEW` §2.2) | **100%** |

---

## 2. Riepilogo delle integrazioni applicate dopo l'audit quesito-per-quesito

- **Sezione 1:** distinzione cardinalità minima/massima (1.1); associazioni ternarie, doppie associazioni tra le stesse 2 tabelle e reverse engineering (1.3); terminologia formale per 3FN — vincoli di dominio/tupla/entità, dipendenza funzionale `X -> Y`, parziale, transitiva, chiave candidata/surrogata e 3 anomalie (1.4).
- **Sezione 2:** teoria delle viste (`VIEW`) e limiti di aggiornamento (2.2); contrasto `WHERE` vs `HAVING`, esempi concreti di `ANY` e `EXISTS` correlata, nota `LIMIT` dentro `IN` con tabella derivata, percentuale con `SUM(CASE WHEN ...)` (2.4); mappa anomalie per livello di isolamento, gestione deadlock, principio del minimo privilegio e `GRANT` su `VIEW` (2.5).
- **Sezione 3:** `usemap="#mappa"` su `<img>` (3.1), `maxlength="160"` su moduli/textarea (3.3), Flexbox/Grid e pilastri Responsive Web Design *mobile-first* (3.4).
- **Sezione 4:** `<input type="hidden">`, `PHPSESSID` e confronto protocollare `GET` vs `POST` vs `Cookie` (4.3); `random_int()` e invalidazione OTP post-uso nella 2FA (4.5); `fetch` con `risposta.text()` e aggiornamento DOM `innerHTML` (4.6).
- **Sezione 5 (nuova):** Architettura Web a 3 livelli e risorse HW/SW (5.1), relazione tecnica per committente e confronto mobile/PWA/native/OAuth/pagamenti (5.2), automazione `cron`/cURL/SMTP (5.3), mappe SVG/Leaflet/GeoJSON, grafici Chart.js, API Key e aggiornamento live (polling/SSE/WebSocket) (5.4).

---

## 3. Copertura sullo storico 1996–2014 (18 prove)

Tutte le **18 prove storiche** (1996–2005 e 2006–2014) risultano coperte al **100%** per ogni costrutto ER, SQL, HTML e PHP (restano fuori perimetro solo i temi pre-riforma non Web/DB: acquisizione analogica/C 1996, LAN Ethernet/barcode 1997, MailMerge 2000, algebra relazionale opzionale 2002).
