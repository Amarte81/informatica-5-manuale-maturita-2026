# Guida alla Prima Parte – Seconda Prova di Informatica (Esame di Stato)

**Autori:** Gemini e prof. Marco Rosario Cristaldi (Edizione 2026)  
**Destinatari:** Studenti di classe 5ª – Istituto Tecnico, indirizzo *Informatica e Telecomunicazioni*, articolazione *Informatica* (`ITIA`)  
**Abbinamento consigliato:** [`Manuale_tecnico_Informatica_Riferimenti_2026.md`](Manuale_tecnico_Informatica_Riferimenti_2026.md) (per consultare rapidamente sintassi e comandi)

Questa guida ti spiega **cosa scrivere** e **come scrivere bene** ogni punto della **Prima Parte obbligatoria** della Seconda Prova scritta di **Informatica**.  
Non è una semplice lista di comandi: ti accompagna passo dopo passo **dal foglio bianco fino alla consegna**, usando un **unico caso d'esame reale** come filo rosso dall'inizio alla fine.  
Nell'ultimo capitolo trovi una **Sintesi Finale** compatta, pensata per ripassare velocemente nei giorni prima della prova.

---

## Indice dei contenuti

- [0. Capire la prova prima di scrivere: regole, voti e gestione delle 6 ore](#0-capire-la-prova-prima-di-scrivere-regole-voti-e-gestione-delle-6-ore)
- [1. Punto 1 – Analisi della realtà, ipotesi aggiuntive e Schema Concettuale (E-R)](#1-punto-1--analisi-della-realtà-ipotesi-aggiuntive-e-schema-concettuale-e-r)
- [2. Punto 2 – Schema Logico Relazionale e controllo in 3ª Forma Normale (3FN)](#2-punto-2--schema-logico-relazionale-e-controllo-in-3ª-forma-normale-3fn)
- [3. Punto 3 – Definizione SQL (DDL) di un sottoinsieme di tabelle](#3-punto-3--definizione-sql-ddl-di-un-sottoinsieme-di-tabelle)
- [4. Punto 4 – Interrogazioni SQL (`SELECT`)](#4-punto-4--interrogazioni-sql-select)
- [5. Punto 5 – Progetto di massima dell'applicazione Web e Risorse HW/SW](#5-punto-5--progetto-di-massima-dellapplicazione-web-e-risorse-hwsw)
- [6. Punto 6 – Codice significativo (HTML5 senza CSS + PHP 8+ con database)](#6-punto-6--codice-significativo-html5-senza-css--php-8-con-database)
- [7. Il Filo Rosso della Coerenza: revisione finale in 10 minuti](#7-il-filo-rosso-della-coerenza-revisione-finale-in-10-minuti)
- [8. Sintesi Finale per Ripasso e Consultazione Rapida](#8-sintesi-finale-per-ripasso-e-consultazione-rapida)

---

## 0. Capire la prova prima di scrivere: regole, voti e gestione delle 6 ore

### 0.1 Com'è fatta la Seconda Prova di Informatica

Secondo il **Quadro di Riferimento ministeriale (D.M. 769/2018)**, la Seconda Prova scritta dura **6 ore** ed è divisa in **2 parti**:

- **Prima Parte (obbligatoria):** presenta un **caso professionale reale** (una scuola, un'azienda, un'associazione, una startup) che ha bisogno di un database e di un'applicazione Web. Tutti gli studenti devono svolgerla per intero.
- **Seconda Parte (a scelta):** propone **4 quesiti** di approfondimento (di solito 2 estensioni del caso e 2 domande teorico-pratiche su SQL, normalizzazione, concorrenza o sicurezza). Devi sceglierne e svolgerne **solo 2**.

> **Regola fondamentale:** la Prima Parte è la spina dorsale del tuo elaborato. Anche i quesiti pratici della Seconda Parte si basano quasi sempre sulle tabelle che hai progettato nella Prima Parte. Se imposti bene la Prima Parte, lavori in discesa per tutto il resto della prova.

### 0.2 Come ti valuta la commissione (Griglia nazionale MIM – 20 punti)

La prova vale al massimo **20 punti**. La commissione valuta il tuo compito usando i **4 indicatori ufficiali del Ministero (D.M. 769/2018)**:

| Indicatore ufficiale MIM | Punti max | Cosa guarda il commissario | Come guadagni tutti i punti |
| --- | :---: | --- | --- |
| **1. Padronanza delle conoscenze disciplinari** | **4** | Conosci regole E-R, normalizzazione, SQL, architettura Web e sicurezza? | Usa notazioni corrette, tipi di dato adeguati, vincoli SQL reali (`FK`, `CHECK`, `UNIQUE`) e *prepared statements*. |
| **2. Padronanza delle competenze tecnico-professionali** | **6** | Sai analizzare il problema e fare scelte progettuali sensate? | Scrivi **ipotesi aggiuntive** intelligenti, scegli bene le tabelle e spiega **perché** prendi ogni decisione tecnica. |
| **3. Completezza, coerenza e correttezza degli elaborati** | **6** | Hai risposto a tutti i 6 punti senza contraddizioni tra una sezione e l'altra? | Controlla che nomi di tabelle, colonne, chiavi, query e codice PHP coincidano al 100%. |
| **4. Capacità di argomentare, collegare e sintetizzare** | **4** | Ti esprimi in modo chiaro, ordinato e con lessico tecnico preciso? | Usa titoli numerati, elenchi puntati, legende, brevi commenti tecnici e frasi corte e chiare. |

**Nota importante:** un codice scritto benissimo ma **senza spiegazioni** perde punti sugli Indicatori 2 e 4. Al contrario, scrivere 2 righe chiare per motivare ogni scelta importante fa salire subito il punteggio.

### 0.3 Come gestire le 6 ore senza andare in affanno

Sei ore sembrano tante, ma se inizi a scrivere subito senza un piano rischi di arrivare di corsa al codice o alla Seconda Parte. Usa questo **budget del tempo** come guida:

| Fase della prova | Tempo consigliato | Obiettivo concreto |
| --- | :---: | --- |
| **Lettura attiva e mappa in brutta** | **20 min** | Leggi tutta la traccia 2 volte (anche la Seconda Parte!). Sottolinea entità, verbi, vincoli e ruoli. |
| **Punto 1 – Analisi, Ipotesi ed E-R** | **45 min** | Scrivi ipotesi chiare e disegna un E-R pulito, già pronto per la traduzione. |
| **Punto 2 – Schema Logico + 3FN** | **25 min** | Traduci ogni entità e associazione, controlla PK/FK e verifica la 3FN. |
| **Punto 3 – DDL SQL (sottoinsieme)** | **25 min** | Scrivi `CREATE TABLE` per 3–4 tabelle collegate con vincoli ricchi e corretti. |
| **Punto 4 – Interrogazioni SQL** | **45 min** | Scrivi le 3–4 query richieste, verificando `JOIN`, `LEFT JOIN`, date, `GROUP BY` e massimi. |
| **Punto 5 – Progetto Web + HW/SW** | **35 min** | Architettura 3-tier, ruoli, mappa pagine, sicurezza e risorse hardware/software. |
| **Punto 6 – Codice HTML5 + PHP** | **45 min** | Scrivi HTML5 semantico (**senza CSS**) + PHP sicuro con PDO/MySQLi coerente col DB. |
| **Seconda Parte (2 quesiti su 4)** | **1h 30 min** | Circa 45 minuti per ciascuno dei 2 quesiti scelti. |
| **Revisione "Filo Rosso" e bella copia** | **30 min** | Controllo incrociato di nomi, chiavi, parentesi, punti e virgola e ordine del foglio. |

> **Trucco dei primi 20 minuti:** leggi **subito** anche i 4 quesiti della Seconda Parte prima di disegnare l'E-R. A volte un quesito della Seconda Parte chiede di aggiungere una funzione (per esempio lo storico delle modifiche o i feedback): saperlo prima ti aiuta a scegliere i 2 quesiti più adatti a te e a evitare scelte scomode nella Prima Parte.

### 0.4 Il nostro Filo Rosso: Esame di Stato 2025 – Ordinaria (`A038`)

Per mostrarti in concreto **come si applica ogni regola**, useremo lungo tutta la guida una traccia ufficiale recente del Ministero: la **Sessione Ordinaria 2025 (`A038`) – Piattaforma Web di *Labeling* contro le *Fake News***.

Ecco in sintesi i requisiti del caso professionale:

- Una società informatica sviluppa una piattaforma Web per creare un **training dataset** (archivio di notizie etichettate per addestrare un sistema di Intelligenza Artificiale contro le *fake news*).
- Ogni **news** proviene da una **fonte**, descritta da una **tipologia** (blog, social media, giornale online, streaming, ecc.) e da un **nome o dominio** (es. *New York Times*, *Instagram*, *YouTube*).
- Ogni **news** ha: `URL`, `data di pubblicazione`, eventuale `titolo`, `autore` (se disponibile) e `contenuto testuale`. Alla stessa news possono essere collegati più **contenuti multimediali** (audio, video, immagini) e più **commenti**.
- Ogni **news** viene classificata con due etichette:
  - **`Topic`** (argomento: Economia, Politica, Medicina e Salute, Cultura, Cronaca, Scienza e Tecnologia, Sport, ecc.);
  - **`Result`**: `"Fake"`, `"Vera"`, `"Dubbia"`. Se il risultato è `"Fake"`, bisogna indicare anche una delle **7 motivazioni** ufficiali (*contenuto fabbricato*, *contenuto manipolato*, *contenuto diffuso da impostori*, *falso contesto*, *contenuto ingannevole*, *falsa connessione*, *satira o parodia*) più una **nota** di supporto.
- Il lavoro avviene in **2 fasi**:
  1. Gli **esperti junior** fanno una **etichettatura provvisoria**.
  2. Gli **esperti senior** fanno la **validazione finale**, confermando o correggendo quanto inserito dai junior.
  Quindi ogni news può trovarsi in 3 stati: *non ancora etichettata*, *etichettatura provvisoria*, *etichettatura validata*.

**Le 6 richieste ufficiali della Prima Parte (che risolveremo una per una):**
1. Analisi della realtà di riferimento e **schema concettuale (E-R)**.
2. **Schema logico** relazionale.
3. Definizione **SQL (DDL)** di un sottoinsieme delle relazioni con vincoli di integrità referenziale e/o di dominio.
4. **4 interrogazioni SQL** (`4a`, `4b`, `4c`, `4d`).
5. **Progetto di massima** della struttura dell'applicazione Web, indicando **risorse tecnologiche hardware e software** idonee.
6. **Sviluppo di una parte significativa dell'applicazione** (lato client e lato server) con interazione verso il database.

---

## 1. Punto 1 – Analisi della realtà, ipotesi aggiuntive e Schema Concettuale (E-R)

### 1.1 Perché questo punto decide metà del voto

Lo schema concettuale è le fondamenta della casa. Se qui dimentichi un'entità o sbagli una cardinalità, poi dovrai correggere lo schema logico, le `CREATE TABLE`, le query e il codice PHP. Dedicargli **45 minuti fatti bene** ti fa risparmiare molto tempo dopo.

### 1.2 Metodo passo dopo passo (4 passaggi)

#### Passo 1 – Lettura attiva della traccia (sul foglio della prova)
Mentre leggi il testo, evidenzia o annota 4 categorie di elementi:
- **Sostantivi principali** → candidati a diventare **Entità** (es. *News*, *Fonte*, *Esperto*, *Topic*, *Commento*).
- **Proprietà dei sostantivi** → candidati a diventare **Attributi** (es. *URL*, *data di pubblicazione*, *titolo*). Fai attenzione alle parole *"eventuale"* o *"se disponibile"*: indicano attributi **facoltativi** (`NULL`).
- **Verbi e relazioni** → candidati a diventare **Associazioni** (es. *proviene da*, *classifica*, *contiene*).
- **Parole quantitative e regole** → indicano **cardinalità e vincoli** (*"ogni"*, *"almeno uno"*, *"uno o più"*, *"al massimo 3"*, *"se Fake allora..."*, *"entro la scadenza"*).

#### Passo 2 – Scrivere l'Analisi e le Ipotesi Aggiuntive
La traccia lascia sempre alcuni dettagli aperti di proposito, proprio per vedere come ragioni (Indicatore 2). Prima del diagramma, scrivi un breve elenco puntato con:
1. **Obiettivo del sistema e attori coinvolti** (2–3 righe di sintesi).
2. **Ipotesi aggiuntive motivate** (5–7 punti concreti):
   - **Identificatori (chiavi):** scegli chiavi surrogate intere (`id_...`) quando i dati naturali possono cambiare, ripetersi o essere lunghi (es. URL o nomi di persone).
   - **Dati opzionali o con formato particolare:** chiarisci cosa può essere `NULL` e come memorizzi file/immagini (sempre **percorso o URL sul server/storage**, mai il file binario dentro il DB, salvo richiesta esplicita — vedi Manuale `§1.5`).
   - **Gestione del flusso e degli stati:** spiega come gestisci le fasi temporali o gli stati del processo.
   - **Utenti e ruoli:** chiarisci se un utente accede con `username`/`email` e `password_hash` e come distingui i ruoli (es. `junior`, `senior`, `admin`).
   - **Regole di dominio ambigue:** per esempio, una news può avere 1 solo `Topic` principale o più `Topic`? Dichiaralo esplicitamente!

#### Passo 3 – Disegnare lo Schema E-R in modo chiaro e leggibile
Segui la metodologia standard (Atzeni–Ceri–Paraboschi–Torlone, *Basi di dati*; vedi Manuale `§1.1`):
- Usa simboli ordinati: **rettangoli** per le entità, **rombi** per le associazioni, **ovali** (o elenco accanto al rettangolo se gli attributi sono tanti, purché leggibile) per gli attributi, **pallino pieno** (o sottolineatura) per l'identificatore principale.
- Scrivi **sempre la coppia `(min, max)` su entrambi i lati di ogni associazione** (`(0,1)`, `(1,1)`, `(0,N)`, `(1,N)`). Non scrivere solo `1:N` generico senza i minimi!
- Verifica sempre i **3 casi delicati**:
  - **Attributo multivalore** (es. *"più contenuti multimediali"*, *"fino a 3 immagini"*): non metterlo dentro l'entità, trasformalo subito in un'entità collegata `1:N`.
  - **Associazione `N:M` con attributi** (es. *studente svolge gioco con punteggio*, *esperto etichetta news con data e risultato*): scrivi gli attributi sull'associazione (o promuovila direttamente a entità associativa se partecipa ad altre associazioni).
  - **Gerarchia ISA** (es. *Utente* → *Junior* / *Senior*): se i due ruoli hanno gli stessi attributi, evita la gerarchia e usa un semplice attributo `ruolo` (spiegando perché!).

#### Passo 4 – Breve nota di ristrutturazione (3–4 righe)
Prima di passare al Punto 2, scrivi poche righe per dichiarare le scelte di ristrutturazione (Manuale `§1.2`):
- **Ridondanze:** se tieni un attributo derivabile (es. `stato_labeling` su `News` per filtrare velocemente le news non ancora etichettate), **dichiara che è una ridondanza controllata** e spiega il beneficio in lettura.
- **Gerarchie ISA / attributi composti:** spiega come li hai risolti.

---

### 1.3 Applicazione al Filo Rosso (Fake News 2025 – Punto 1)

#### Analisi della realtà e ipotesi aggiuntive

Il sistema deve gestire la raccolta di notizie Web e il loro processo di etichettatura (*labeling*) in due fasi (provvisoria da parte di esperti junior e validazione finale da parte di esperti senior), al fine di produrre un *training dataset* affidabile contro le *fake news*.

**Ipotesi aggiuntive adottate:**
1. **Chiavi surrogate:** ogni entità principale usa un codice numerico univoco (`id_...`) come identificatore primario, per evitare chiavi lunghe (come l'URL) o soggette a omonimie (come nome e cognome degli esperti).
2. **Unicità di `Topic` e `Motivazione`:** ogni etichettatura assegna esattamente **1 `Topic`** alla news e, solo quando `result = 'Fake'`, esattamente **1 delle 7 motivazioni** previste (altrimenti il riferimento alla motivazione è assente/`NULL`).
3. **Gestione delle 2 fasi senza perdita di dati:** invece di sovrascrivere le etichette direttamente sull'entità `News`, si modella l'entità associativa **`Etichettatura`**. Per ogni news esistono al massimo **2 etichettature**: una in fase `'provvisoria'` (fatta da un esperto `junior`) e una in fase `'validata'` (fatta da un esperto `senior`). In questo modo si mantiene lo storico completo e si semplificano anche le query di monitoraggio.
4. **Ridondanza controllata sullo stato:** si mantiene l'attributo `stato_labeling` (`non_etichettata`, `provvisoria`, `validata`) sull'entità `News` per trovare subito le notizie ancora da assegnare ai junior senza interrogare ogni volta `Etichettatura`. Lo stato viene aggiornato in modo atomico dall'applicazione.
5. **Ruoli degli esperti:** poiché gli esperti `junior` e `senior` condividono gli stessi dati anagrafici e di accesso, non serve una gerarchia ISA separata: si usa una sola entità `Esperto` con l'attributo `ruolo` (`'junior'`, `'senior'`).
6. **File multimediali:** audio, video e immagini associati alle news sono salvati su filesystem/object storage; nel database si memorizzano solo il tipo e il percorso/URL della risorsa.

#### Struttura dello Schema Concettuale (E-R)

> **Suggerimento per il foglio d'esame:** disegna il diagramma in modo spazioso usando matita e righello (poi ripassa a penna se richiesto), scrivendo le cardinalità `(min, max)` ben visibili vicino a ogni entità. Qui sotto trovi lo schema del Filo Rosso rappresentato in forma grafica testuale.

```text
 [TipologiaFonte] (1,N) ──< appartiene >── (1,1) [Fonte]
  - id_tipologia (PK)                             - id_fonte (PK)
  - nome                                          - nome_dominio
                                                       │ (0,N)
                                                < proviene_da >
                                                       │ (1,1)
 [ContenutoMultimediale] (1,1) ──< allega >── (0,N) [News] (0,N) ──< riceve >── (1,1) [Commento]
  - id_contenuto (PK)                                - id_news (PK)                    - id_commento (PK)
  - tipo                                             - url                             - autore_commento
  - url_risorsa                                      - data_pubblicazione              - data_ora
                                                     - titolo (opz.)                   - testo
                                                     - autore (opz.)
                                                     - testo
                                                     - stato_labeling
                                                       │ (0,2)
                                              < viene_etichettata >
                                                       │ (1,1)
                                                [Etichettatura]
                                                 - id_etichettatura (PK)
                                                 - data_ora
                                                 - fase ('provvisoria'|'validata')
                                                 - result ('Fake'|'Vera'|'Dubbia')
                                                 - nota (opz.)
                                      ┌────────────────┼────────────────┐
                                (1,1) │          (1,1) │          (0,1) │
                             < svolge >        < classifica >   < motiva >
                                (0,N) │          (0,N) │          (0,N) │
                              [Esperto]          [Topic]       [Motivazione]
                              - id_esperto (PK)  - id_topic     - id_motivazione (PK)
                              - nome               (PK)         - descrizione
                              - cognome          - nome
                              - ruolo
                              - email
                              - username
                              - password_hash
```

**Verifica rapida delle cardinalità chiave:**
- `TipologiaFonte (1,N)` – `Fonte (1,1)`: ogni fonte ha 1 sola tipologia; una tipologia raggruppa molte fonti (oppure `(0,N)` se una tipologia può esistere in catalogo prima di avere fonti associate: scelta valida se motivata).
- `News (0,N)` – `ContenutoMultimediale (1,1)` e `News (0,N)` – `Commento (1,1)`: una news può non avere allegati o commenti (`0`), oppure averne molti (`N`); ogni allegato/commento appartiene esattamente a 1 news (`1,1`).
- `News (0,2)` – `Etichettatura (1,1)`: una news parte senza etichettature (`0`) e può averne al massimo `2` (1 provvisoria + 1 validata).
- `Etichettatura (0,1)` – `Motivazione (0,N)`: la cardinalità minima `0` lato `Etichettatura` rappresenta esattamente la regola del testo (*motivazione presente solo se `result = 'Fake'`*).

### 1.4 Errori tipici vs Risposta da 20/20 (Punto 1)

| Errore tipico (fa perdere punti) | Risposta da 20/20 |
| --- | --- |
| Disegnare subito l'E-R senza scrivere analisi né ipotesi aggiuntive. | Dedicare 10–15 righe a un elenco chiaro di ipotesi motivate prima del diagramma. |
| Scrivere solo `1:N` senza indicare la cardinalità minima (`0` oppure `1`). | Indicare sempre `(min, max)` su **tutti** i rami e verificare gli zeri facoltativi. |
| Mettere `allegati` o `commenti` come attributo testuale dentro `News`. | Separarli subito in entità dedicate collegate `1:N` (evita violazioni di 1FN). |
| Mettere `id_topic` e `result` solo dentro `News`, sovrascrivendo il lavoro del junior. | Separare `Etichettatura` per gestire in modo pulito le 2 fasi e le query su junior/senior. |
| Dimenticare le credenziali di accesso (`username`, `password_hash`, `ruolo`). | Inserire gli attributi di autenticazione negli attori che usano l'area riservata. |

### 1.5 Checklist del Punto 1 (prima di passare al Punto 2)
- [ ] Ho esplicitato almeno 4–6 ipotesi aggiuntive chiare e pertinenti?
- [ ] Ogni entità ha una chiave primaria chiara?
- [ ] Ogni associazione ha le cardinalità `(min, max)` su **entrambi** i lati?
- [ ] Non ci sono attributi multivalore nascosti dentro un'entità?
- [ ] Se ho tenuto una ridondanza, l'ho dichiarata e motivata?

*(Per approfondire cardinalità, ristrutturazione, ternarie e gerarchie ISA, vedi Manuale Tecnico `§1.1`, `§1.2`, `§1.3`.)*

---

## 2. Punto 2 – Schema Logico Relazionale e controllo in 3ª Forma Normale (3FN)

### 2.1 Cosa chiede la commissione

La commissione vuole verificare che tu sappia **tradurre meccanicamente e senza errori** il diagramma E-R in tabelle relazionali (Indicatore 1 e Indicatore 3), evitando dati duplicati e anomalie.

### 2.2 Metodo passo dopo passo

#### Passo 1 – Dichiara subito la legenda grafica
Sul foglio d'esame scrivi sempre 2 righe di legenda in cima al Punto 2. Così il commissario capisce al volo la tua notazione:
- **Chiave primaria (PK):** attributo sottolineato (in digitale: **grassetto**).
- **Chiave esterna (FK):** attributo seguito da asterisco `*` (o prefisso `FK_`) con indicazione della tabella riferita.
- **Attributo facoltativo:** indicato con `(opz.)` o `(NULL)`.

#### Passo 2 – Applica le 4 regole d'oro di traduzione (Manuale `§1.3`)
1. **Ogni entità** diventa una **tabella** con i suoi attributi e la sua **chiave primaria**.
2. **Associazione `1:N`:** non si crea una nuova tabella! Si porta la chiave primaria del lato **`1`** (dove la cardinalità massima verso l'altra entità è `N`) dentro la tabella del lato **`N`** (dove la cardinalità massima è `1`) come **chiave esterna (FK)**.  
   *Trucco infallibile per non sbagliare mai lato:* chiediti *"Quale delle due righe punta a un solo padre?"*. La FK va sempre nella tabella che ha cardinalità `(0,1)` o `(1,1)` verso l'altra! Esempio: una `News` proviene da `(1,1)` `Fonte` → quindi `id_fonte*` va dentro `News`.
3. **Associazione `N:M`:** si crea una **nuova tabella ponte** la cui chiave primaria è la coppia delle due chiavi esterne `(pk1*, pk2*)`, più eventuali attributi dell'associazione. (Se la stessa coppia può ripetersi nel tempo, si aggiunge una data/timestamp alla chiave primaria oppure si usa un `id` surrogato con vincolo `UNIQUE` opportuno).
4. **Associazione `1:1`:** si inserisce la FK (con vincolo `UNIQUE`) nella tabella con partecipazione obbligatoria `(1,1)`, oppure si accorpano le due tabelle motivando la scelta.

#### Passo 3 – Verifica rapida della 3ª Forma Normale (3FN)
Dedica 3 minuti a controllare che lo schema sia in **3FN** (Manuale `§1.4`) e **scrivi una riga di conferma** nel compito:
- **1FN:** ogni colonna contiene un solo valore semplice (niente elenchi separati da virgola, niente gruppi ripetuti tipo `img1, img2, img3` quando il numero è variabile).
- **2FN:** se una tabella ha una **chiave primaria composta**, ogni colonna non chiave dipende da *tutta* la chiave e non solo da una parte di essa.
- **3FN:** nessuna colonna non chiave dipende da un'altra colonna non chiave (esempio classico: non mettere `nome_tipologia_fonte` dentro `News`, perché dipende da `id_fonte`, non direttamente da `id_news`).

---

### 2.3 Applicazione al Filo Rosso (Fake News 2025 – Punto 2)

**Legenda usata:** **grassetto** (su carta: *sottolineato*) = Chiave Primaria (PK); `*` = Chiave Esterna (FK); `(NULL)` = valore facoltativo.

1. `TipologieFonti(`**`id_tipologia`**, `nome)`  
   *Vincolo:* `nome` `UNIQUE`.
2. `Fonti(`**`id_fonte`**, `nome_dominio`, `id_tipologia`*)`  
   *FK:* `id_tipologia` → `TipologieFonti(id_tipologia)`.
3. `Topics(`**`id_topic`**, `nome)`  
   *Vincolo:* `nome` `UNIQUE`.
4. `Motivazioni(`**`id_motivazione`**, `descrizione)`  
   *Vincolo:* `descrizione` `UNIQUE`.
5. `Esperti(`**`id_esperto`**, `nome`, `cognome`, `ruolo`, `email`, `username`, `password_hash)`  
   *Vincoli:* `ruolo ∈ {'junior', 'senior'}`; `email` e `username` `UNIQUE`.
6. `News(`**`id_news`**, `url`, `data_pubblicazione`, `titolo (NULL)`, `autore (NULL)`, `testo`, `stato_labeling`, `id_fonte`*)`  
   *FK:* `id_fonte` → `Fonti(id_fonte)`.  
   *Vincoli:* `stato_labeling ∈ {'non_etichettata', 'provvisoria', 'validata'}`.
7. `ContenutiMultimediali(`**`id_contenuto`**, `tipo`, `url_risorsa`, `id_news`*)`  
   *FK:* `id_news` → `News(id_news)`.  
   *Vincolo:* `tipo ∈ {'audio', 'video', 'immagine'}`.
8. `Commenti(`**`id_commento`**, `autore_commento`, `data_ora`, `testo`, `id_news`*)`  
   *FK:* `id_news` → `News(id_news)`.
9. `Etichettature(`**`id_etichettatura`**, `data_ora`, `fase`, `result`, `nota (NULL)`, `id_news`*, `id_esperto`*, `id_topic`*, `id_motivazione`* `(NULL)`)  
   *FK:* `id_news` → `News(id_news)`; `id_esperto` → `Esperti(id_esperto)`; `id_topic` → `Topics(id_topic)`; `id_motivazione` → `Motivazioni(id_motivazione)`.  
   *Vincoli logici:*
   - `UNIQUE(id_news, fase)` → impedisce che la stessa news abbia 2 etichettature provvisorie o 2 validazioni finali;
   - `fase ∈ {'provvisoria', 'validata'}` e `result ∈ {'Fake', 'Vera', 'Dubbia'}`;
   - vincolo condizionale: se `result = 'Fake'` allora `id_motivazione` è obbligatorio (`NOT NULL`), altrimenti `id_motivazione` è `NULL`.

**Verifica di normalizzazione (3FN):** tutte le tabelle hanno attributi atomici (1FN), usano chiavi primarie singole eliminando dipendenze parziali (2FN) e separano `TipologieFonti`, `Fonti`, `Topics` e `Motivazioni` in tabelle dedicate eliminando dipendenze transitive (3FN).

### 2.4 Errori tipici vs Risposta da 20/20 (Punto 2)

| Errore tipico | Risposta da 20/20 |
| --- | --- |
| Mettere la FK sul lato sbagliato della `1:N` (es. `id_news*` dentro `Fonti`). | Controllare sempre: ogni `News` ha 1 sola `Fonte` → quindi `id_fonte*` sta in `News`. |
| Cambiare i nomi di tabelle o attributi rispetto all'E-R del Punto 1. | Mantenere corrispondenza 1-a-1 tra i nomi dell'E-R e quelli dello schema logico. |
| Non indicare a quale tabella punta ogni chiave esterna. | Esplicitare sempre `FK: colonna → TabellaPadre(pk)` per ogni chiave esterna. |
| Non spiegare i vincoli di unicità o opzionalità importanti. | Segnalare `(NULL)`, `UNIQUE` e vincoli di dominio chiave subito sotto le tabelle. |

### 2.5 Checklist del Punto 2
- [ ] Ho inserito una legenda chiara per PK e FK?
- [ ] Tutte le entità e le associazioni `N:M` dell'E-R sono presenti?
- [ ] Ogni FK è sul lato corretto e indica la tabella di riferimento?
- [ ] Ho verificato e dichiarato che lo schema rispetta la 3FN?

*(Per approfondire traduzione E-R e forme normali, vedi Manuale Tecnico `§1.3` e `§1.4`.)*

---

## 3. Punto 3 – Definizione SQL (DDL) di un sottoinsieme di tabelle

### 3.1 Cosa chiede la commissione

La traccia chiede quasi sempre: *"Definizione in linguaggio SQL (DDL) di un sottoinsieme delle relazioni contenenti vincoli di integrità referenziale e/o vincoli di dominio"*.  
Non devi scrivere tutte e 9 le tabelle! Scriverle tutte ti farebbe perdere 15 minuti inutili. Devi invece **scegliere bene** un sottoinsieme rappresentativo.

### 3.2 Come scegliere le tabelle giuste (strategia intelligente)

Scegli **3 o 4 tabelle collegate tra loro** che permettano al commissario di vedere subito che padroneggi l'intero DDL di MySQL 8+ (Manuale `§2.1–§2.2`):

1. **Includi almeno 1–2 tabelle padre** (con `PRIMARY KEY`, `AUTO_INCREMENT`, `NOT NULL`, `UNIQUE`, `ENUM`).
2. **Includi la tabella centrale/figlio più ricca** (quella con più `FOREIGN KEY`, vincoli `ON DELETE`/`ON UPDATE`, `DEFAULT` e almeno un `CHECK`).
3. **Scrivi le `CREATE TABLE` nell'ordine corretto (prima i padri, poi i figli):** un DBMS reale genera errore se crei una `FOREIGN KEY` verso una tabella che non esiste ancora. Se una tabella padre non fa parte del sottoinsieme scelto, scrivilo in un breve commento SQL (`-- Si assumono già create Fonti, Topics e Motivazioni`).
4. **Spiega in 2 righe perché hai scelto proprio quel sottoinsieme** (Indicatore 2 e Indicatore 4).

### 3.3 Come scegliere i tipi di dato e le azioni referenziali

Usa questa mini-tabella decisionale per non avere dubbi:

| Dato da salvare | Tipo SQL consigliato (MySQL 8+) | Errore da evitare |
| --- | --- | --- |
| Identificatore numerico | `INT AUTO_INCREMENT PRIMARY KEY` | Dimenticare `AUTO_INCREMENT` quando usi chiavi surrogate. |
| Testi brevi (nomi, email, URL) | `VARCHAR(n)` (es. `VARCHAR(80)`, `VARCHAR(500)`) | Usare `CHAR(80)` (spreca spazi) o `VARCHAR` senza lunghezza. |
| Testi lunghi (articoli, note) | `TEXT` o `LONGTEXT` | Usare `VARCHAR(255)` per il testo completo di un articolo. |
| Prezzi, budget, importi | `DECIMAL(10, 2)` | Usare `FLOAT` o `DOUBLE` (errori di arrotondamento sui centesimi). |
| Date e istanti temporali | `DATE` (solo giorno) / `DATETIME` (giorno + ora) | Salvare le date come `VARCHAR` (impedisce confronti e `DATE_SUB`). |
| Valori scelti da una lista chiusa | `ENUM('val1', 'val2')` oppure `VARCHAR` + `CHECK` | Lasciare testo libero senza vincolo di dominio. |

**Quando usare `ON DELETE` nelle chiavi esterne:**
- `ON DELETE RESTRICT` (o `NO ACTION`): **scelta di default più sicura**. Impedisce di cancellare un padre (es. un `Esperto` o un `Topic`) se ci sono già righe collegate.
- `ON DELETE CASCADE`: usalo solo quando i figli **non hanno senso senza il padre** (es. cancellando una `News`, si cancellano anche i suoi `Commenti` o `ContenutiMultimediali`).
- `ON DELETE SET NULL`: usalo solo se la colonna FK **accetta `NULL`** (es. una motivazione opzionale).
- `ON UPDATE CASCADE`: ottima prassi generale per propagare eventuali modifiche alla chiave primaria.

---

### 3.4 Applicazione al Filo Rosso (Fake News 2025 – Punto 3)

**Scelta motivata del sottoinsieme:** si definiscono in DDL le tabelle `Esperti`, `News` ed `Etichettature` (assumendo già create le tabelle di catalogo `Fonti`, `Topics` e `Motivazioni`), perché concentrano i principali vincoli di integrità referenziale, di unicità composta, di dominio (`ENUM`) e condizionali (`CHECK`).

```sql
-- Si assumono già definite le tabelle di catalogo:
-- TipologieFonti, Fonti(id_fonte), Topics(id_topic), Motivazioni(id_motivazione).

CREATE TABLE Esperti (
    id_esperto INT AUTO_INCREMENT PRIMARY KEY,
    nome VARCHAR(50) NOT NULL,
    cognome VARCHAR(50) NOT NULL,
    ruolo ENUM('junior', 'senior') NOT NULL,
    email VARCHAR(100) NOT NULL UNIQUE,
    username VARCHAR(40) NOT NULL UNIQUE,
    password_hash VARCHAR(255) NOT NULL
);

CREATE TABLE News (
    id_news INT AUTO_INCREMENT PRIMARY KEY,
    url VARCHAR(500) NOT NULL,
    data_pubblicazione DATE NOT NULL,
    titolo VARCHAR(255) NULL,
    autore VARCHAR(100) NULL,
    testo LONGTEXT NOT NULL,
    stato_labeling ENUM('non_etichettata', 'provvisoria', 'validata')
        NOT NULL DEFAULT 'non_etichettata',
    id_fonte INT NOT NULL,
    CONSTRAINT fk_news_fonte
        FOREIGN KEY (id_fonte) REFERENCES Fonti(id_fonte)
        ON DELETE RESTRICT
        ON UPDATE CASCADE
);

CREATE TABLE Etichettature (
    id_etichettatura INT AUTO_INCREMENT PRIMARY KEY,
    data_ora DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    fase ENUM('provvisoria', 'validata') NOT NULL,
    result ENUM('Fake', 'Vera', 'Dubbia') NOT NULL,
    nota TEXT NULL,
    id_news INT NOT NULL,
    id_esperto INT NOT NULL,
    id_topic INT NOT NULL,
    id_motivazione INT NULL,

    -- Al massimo 1 etichettatura provvisoria e 1 validata per ciascuna news
    CONSTRAINT uq_news_fase UNIQUE (id_news, fase),

    -- Vincolo di dominio condizionale: motivazione presente se e solo se result = 'Fake'
    CONSTRAINT chk_fake_motivazione CHECK (
        (result = 'Fake' AND id_motivazione IS NOT NULL)
        OR
        (result <> 'Fake' AND id_motivazione IS NULL)
    ),

    CONSTRAINT fk_etich_news
        FOREIGN KEY (id_news) REFERENCES News(id_news)
        ON DELETE CASCADE
        ON UPDATE CASCADE,
    CONSTRAINT fk_etich_esperto
        FOREIGN KEY (id_esperto) REFERENCES Esperti(id_esperto)
        ON DELETE RESTRICT
        ON UPDATE CASCADE,
    CONSTRAINT fk_etich_topic
        FOREIGN KEY (id_topic) REFERENCES Topics(id_topic)
        ON DELETE RESTRICT
        ON UPDATE CASCADE,
    CONSTRAINT fk_etich_motivazione
        FOREIGN KEY (id_motivazione) REFERENCES Motivazioni(id_motivazione)
        ON DELETE RESTRICT
        ON UPDATE CASCADE
);
```

### 3.5 Errori tipici vs Risposta da 20/20 (Punto 3)

| Errore tipico | Risposta da 20/20 |
| --- | --- |
| Definire solo 2 tabelle banali (es. `Topics` e `Motivazioni`) senza nessuna `FOREIGN KEY`. | Scegliere 3–4 tabelle collegate padre → figlio che mostrino `FK`, `UNIQUE`, `ENUM` e `CHECK`. |
| Scrivere `VARCHAR` senza lunghezza o `password VARCHAR(20)` in chiaro. | Usare sempre lunghezze esplicite e `password_hash VARCHAR(255)` (per `bcrypt`/`Argon2`). |
| Mettere una virgola prima della parentesi chiusa `);` o dimenticare il punto e virgola finale. | Rileggere ogni `CREATE TABLE` riga per riga controllando virgole, parentesi e `;`. |
| Usare `ON DELETE SET NULL` su una colonna dichiarata `NOT NULL`. | Verificare coerenza tra `NULL`/`NOT NULL` della FK e clausola `ON DELETE`. |

### 3.6 Checklist del Punto 3
- [ ] Ho motivato brevemente la scelta del sottoinsieme?
- [ ] L'ordine delle `CREATE TABLE` rispetta la sequenza padre → figlio?
- [ ] Ci sono sia vincoli di integrità referenziale (`FOREIGN KEY`) sia vincoli di dominio (`NOT NULL`, `UNIQUE`, `ENUM`/`CHECK`)?
- [ ] Tutti i nomi di tabelle e colonne sono identici al Punto 2?

*(Per approfondire DDL, `ALTER TABLE`, `INDEX`, `VIEW` e `TRIGGER`, vedi Manuale Tecnico `§2.1` e `§2.2`.)*

---

## 4. Punto 4 – Interrogazioni SQL (`SELECT`)

### 4.1 Cosa chiede la commissione

La traccia propone quasi sempre **3 o 4 query** di difficoltà crescente. È uno dei punti più oggettivi dell'intera prova: una query sintatticamente e logicamente corretta fa guadagnare molti punti su Conoscenze, Competenze e Completezza.

### 4.2 Il metodo delle 5 domande (prima di scrivere una sola parola di SQL)

Non partire mai a scrivere `SELECT ...` d'istinto. Rispondi mentalmente a queste **5 domande nell'ordine esatto**:

1. **Che cosa devo mostrare in uscita?** → clausola `SELECT` (usa alias leggibili con `AS`, es. `COUNT(...) AS num_fake`).
2. **In quali tabelle si trovano i dati e come le collego?** → `FROM` + `JOIN ... ON` (oppure `LEFT JOIN` se devi mostrare anche gli zeri!).
3. **Quali singole righe devo filtrare PRIMA di contare o sommare?** → clausola `WHERE`.
4. **Devo raggruppare per categoria e/o filtrare i gruppi?** → `GROUP BY` (includi tutte le colonne non aggregate della `SELECT`!) + eventuale `HAVING`.
5. **Serve un ordinamento o devo trovare un massimo/minimo?** → `ORDER BY` + eventuale subquery con `MAX` o `LIMIT`.

### 4.3 I 5 pattern d'esame ricorrenti (e le loro trappole)

Dall'analisi di tutte le prove ITIA 2015–2025 emergono **5 schemi che tornano quasi ogni anno** (Manuale `§2.4`):

1. **Elenco filtrato e ordinato:** `JOIN` tra 2–3 tabelle + `WHERE` su parametro + `ORDER BY ... ASC/DESC`.  
   *Come scrivere i parametri della traccia:* quando la traccia dice *"per uno specifico argomento"* o *"in un determinato periodo"*, puoi scrivere un valore realistico di esempio (es. `'Economia'`, `'2025-01-01'`) oppure un segnaposto chiaro (es. `:topic`), **dichiarandolo in un commento SQL**.
2. **Conteggio per categoria "anche quando vale 0":** quando la traccia dice *"per ciascun Topic"* o *"per ogni singola motivazione"*, usare un semplice `INNER JOIN` **nasconde le categorie con 0 elementi**.  
   - Usa **`LEFT JOIN`** partendo dalla tabella di catalogo (`Topics`, `Motivazioni`, `Settori`, ecc.).
   - Conta **`COUNT(tabella_figlio.id)`** (e MAI `COUNT(*)`, che conterebbe `1` anche quando la riga collegata è `NULL`!).
   - **Trappola mortale da evitare:** non filtrare le colonne della tabella in `LEFT JOIN` dentro il `WHERE`, altrimenti annulli il `LEFT JOIN` e lo trasformi di nuovo in un `INNER JOIN`! Metti i filtri nella condizione `ON` oppure dentro una **sottoquery (tabella derivata)** messa in `LEFT JOIN`.
3. **Filtri su date e durate:**
   - Ultimo anno: `data_pubblicazione >= DATE_SUB(CURDATE(), INTERVAL 1 YEAR)`
   - Ultimo mese: `data_ora >= DATE_SUB(NOW(), INTERVAL 1 MONTH)`
   - Periodo tra due date: `data_pubblicazione BETWEEN '2025-01-01' AND '2025-06-30'`
   - Durata in giorni/ore: `DATEDIFF(data_fine, data_inizio)` oppure `TIMESTAMPDIFF(HOUR, inizio, fine)`.
4. **`WHERE` contro `HAVING`:**
   - `WHERE` filtra **singole righe** *prima* del `GROUP BY` (non può mai contenere `COUNT`, `SUM`, `AVG`, `MAX`, `MIN`).
   - `HAVING` filtra **gruppi** *dopo* il `GROUP BY` (es. `HAVING COUNT(*) > 5`).
5. **Trovare il massimo ("chi ha fatto di più"):**
   - Soluzione rapida in MySQL: `ORDER BY totale DESC LIMIT 1` (attenzione: restituisce solo 1 riga anche se ci sono due persone a pari merito).
   - **Soluzione completa da 20/20 (gestisce i pari merito):** usa `HAVING COUNT(*) = (SELECT MAX(cnt) FROM ( ... ) AS sub)` oppure `HAVING COUNT(*) >= ALL (SELECT COUNT(*) ... GROUP BY ...)`.

---

### 4.4 Applicazione al Filo Rosso (Fake News 2025 – Punto 4)

Prima di scrivere le query, chiarisci con una riga di ipotesi: **le statistiche ufficiali sulle news classificate come `Fake` considerano le etichettature validate (`fase = 'validata'`)**, cioè quelle definitive approvate dagli esperti senior.

#### Query 4a – Numero di news classificate come `Fake` per ciascun `Topic`, pubblicate nell'ultimo anno

*Ragionamento:* partiamo da `Topics` con `LEFT JOIN` su una sottoquery che estrae le sole news `Fake` validate e pubblicate nell'ultimo anno. In questo modo compaiono **tutti** i `Topic`, anche quelli con `0` fake news!

```sql
-- 4a) Numero di news Fake (validate) per ciascun Topic pubblicate nell'ultimo anno
SELECT t.nome AS topic,
       COUNT(f.id_news) AS num_fake
FROM Topics t
LEFT JOIN (
    SELECT e.id_topic, e.id_news
    FROM Etichettature e
    JOIN News n ON e.id_news = n.id_news
    WHERE e.fase = 'validata'
      AND e.result = 'Fake'
      AND n.data_pubblicazione >= DATE_SUB(CURDATE(), INTERVAL 1 YEAR)
) AS f ON f.id_topic = t.id_topic
GROUP BY t.id_topic, t.nome
ORDER BY num_fake DESC, t.nome ASC;
```

#### Query 4b – Numero di news analizzate da un certo esperto senior (forniti nome e cognome)

*Ragionamento:* colleghiamo `Esperti` ed `Etichettature`, filtriamo `ruolo = 'senior'`, `fase = 'validata'`, `nome` e `cognome`. Usiamo `GROUP BY esp.id_esperto` per gestire correttamente anche eventuali casi di omonimia tra due esperti con lo stesso nome e cognome.

```sql
-- 4b) Numero di news validate da un certo esperto senior (parametri: nome, cognome)
SELECT esp.id_esperto,
       esp.nome,
       esp.cognome,
       COUNT(e.id_news) AS news_analizzate
FROM Esperti esp
LEFT JOIN Etichettature e
       ON e.id_esperto = esp.id_esperto
      AND e.fase = 'validata'
WHERE esp.ruolo = 'senior'
  AND esp.nome = 'Mario'
  AND esp.cognome = 'Rossi'
GROUP BY esp.id_esperto, esp.nome, esp.cognome;
```

#### Query 4c – Dato un `Topic` e un periodo di pubblicazione, numero di news `Fake` per ogni singola motivazione

*Ragionamento:* come nella 4a, vogliamo mostrare **tutte le 7 motivazioni**, anche se una motivazione ha `0` occorrenze per quel topic e quel periodo. Mettiamo quindi `Topics` e `News` nella sottoquery filtrata e poi la colleghiamo in `LEFT JOIN` a `Motivazioni` (evitando così la trappola del `WHERE` che cancella gli zeri!).

```sql
-- 4c) Dato un Topic e un periodo, numero di news Fake per ogni motivazione
-- Parametri di esempio: Topic = 'Economia', periodo 2025-01-01 .. 2025-06-30
SELECT m.descrizione AS motivazione,
       COUNT(f.id_news) AS num_fake
FROM Motivazioni m
LEFT JOIN (
    SELECT e.id_motivazione, e.id_news
    FROM Etichettature e
    JOIN Topics t ON e.id_topic = t.id_topic
    JOIN News n ON e.id_news = n.id_news
    WHERE e.fase = 'validata'
      AND e.result = 'Fake'
      AND t.nome = 'Economia'
      AND n.data_pubblicazione BETWEEN '2025-01-01' AND '2025-06-30'
) AS f ON f.id_motivazione = m.id_motivazione
GROUP BY m.id_motivazione, m.descrizione
ORDER BY num_fake DESC, m.descrizione ASC;
```

#### Query 4d – Nominativo dell'operatore senior con il maggior numero di validazioni nell'ultimo mese delle news di tipo `Fake`

*Ragionamento:* raggruppiamo le validazioni `Fake` dell'ultimo mese per esperto senior, poi confrontiamo il conteggio di ciascuno con il massimo complessivo tramite `HAVING COUNT(*) >= ALL (...)`. Questa forma è compatta, pulita e restituisce **tutti i vincitori** in caso di pari merito.

```sql
-- 4d) Operatore senior con il maggior numero di validazioni Fake nell'ultimo mese
-- Gestisce anche eventuali pari merito (ex-aequo)
SELECT esp.nome,
       esp.cognome,
       COUNT(e.id_etichettatura) AS num_validazioni_fake
FROM Esperti esp
JOIN Etichettature e ON e.id_esperto = esp.id_esperto
WHERE esp.ruolo = 'senior'
  AND e.fase = 'validata'
  AND e.result = 'Fake'
  AND e.data_ora >= DATE_SUB(NOW(), INTERVAL 1 MONTH)
GROUP BY esp.id_esperto, esp.nome, esp.cognome
HAVING COUNT(e.id_etichettatura) >= ALL (
    SELECT COUNT(e2.id_etichettatura)
    FROM Esperti esp2
    JOIN Etichettature e2 ON e2.id_esperto = esp2.id_esperto
    WHERE esp2.ruolo = 'senior'
      AND e2.fase = 'validata'
      AND e2.result = 'Fake'
      AND e2.data_ora >= DATE_SUB(NOW(), INTERVAL 1 MONTH)
    GROUP BY esp2.id_esperto
);
```

> **Nota utile:** se nella fretta dell'esame usi `ORDER BY num_validazioni_fake DESC LIMIT 1`, scrivi almeno un commento: *"Nota: `LIMIT 1` restituisce un solo operatore anche in caso di pari merito"*. Mostrare consapevolezza del limite vale sempre punti!

### 4.5 Errori tipici vs Risposta da 20/20 (Punto 4)

| Errore tipico | Risposta da 20/20 |
| --- | --- |
| Usare `LEFT JOIN` e poi mettere filtri sulla tabella destra nel `WHERE`. | Mettere i filtri nella condizione `ON` o in una sottoquery in `LEFT JOIN`. |
| Scrivere `COUNT(*)` insieme a `LEFT JOIN` (restituisce `1` al posto di `0`). | Contare una colonna della tabella figlia: `COUNT(f.id_news)`. |
| Scrivere `WHERE COUNT(*) > 5` o dimenticare colonne nel `GROUP BY`. | Usare `HAVING` per le funzioni di aggregazione e mettere nel `GROUP BY` tutte le colonne non aggregate della `SELECT`. |
| Dimenticare la condizione di `JOIN` creando un prodotto cartesiano. | Usare sempre la sintassi esplicita `JOIN ... ON pk = fk` (mai la virgola nel `FROM`). |

### 4.6 Checklist del Punto 4
- [ ] Ho usato sempre `JOIN ... ON` espliciti e alias chiari (`t`, `n`, `e`, `m`, `esp`)?
- [ ] Dove la traccia dice *"per ciascun..."* o *"per ogni..."*, ho valutato `LEFT JOIN` + `COUNT(colonna_figlio)`?
- [ ] Nessuna funzione di aggregazione è finita nel `WHERE`?
- [ ] Ogni colonna non aggregata della `SELECT` compare nel `GROUP BY`?
- [ ] Nomi di tabelle e colonne coincidono con il Punto 2?

*(Per approfondire `JOIN`, `GROUP BY`, `HAVING`, `ANY`/`ALL`/`EXISTS` e funzioni su date, vedi Manuale Tecnico `§2.4`.)*

---

## 5. Punto 5 – Progetto di massima dell'applicazione Web e Risorse HW/SW

### 5.1 Cosa chiede la commissione

Molti studenti sottovalutano il Punto 5 e scrivono 5 righe generiche (*"Serve un server con un database e qualche pagina HTML"*). È un errore grave: questo punto incide pesantemente su **Competenze tecnico-professionali (6 punti)** e **Argomentazione tecnica (4 punti)**, e dal 2025 richiede esplicitamente anche le **risorse tecnologiche hardware e software idonee**.

### 5.2 Lo schema in 5 blocchi per una risposta impeccabile

Per non dimenticare nulla, organizza sempre la risposta al Punto 5 in **5 sottosezioni titolate** (vedi Manuale `§5.1` e `§5.2`):

1. **Architettura logica (3 livelli / *3-tier*):**
   - **Livello di Presentazione (Client):** browser su PC/tablet con HTML5 (struttura semantica) ed eventuale JavaScript per interazioni lato client (es. abilitare campi condizionali o chiamate asincrone `fetch`).
   - **Livello Applicativo (Web / Application Server):** riceve le richieste HTTPS, gestisce sessioni e autorizzazioni, valida i dati, esegue la logica applicativa (PHP 8+) e genera la risposta (HTML o JSON).
   - **Livello Dati (Database Server):** DBMS relazionale (MySQL 8+) che garantisce integrità, vincoli, transazioni ACID e persistenza.
   - *(Extra apprezzato)*: un semplice schema a blocchi testuale del flusso `Client ↔ Web Server ↔ DBMS (+ Storage file)`.
2. **Ruoli utente e matrice dei permessi (RBAC – *Role-Based Access Control*):**
   - Una piccola tabella che elenca tutti gli attori del caso, se devono fare login e cosa possono vedere/fare.
3. **Mappa funzionale delle pagine e dei flussi:**
   - Elenca le pagine principali con il loro nome file coerente (es. `login.php`, `dashboard_junior.php`, `etichetta_news.php`, `valida_news.php`, `report.php`, `logout.php`) e descrivi in 1 riga cosa fa ciascuna.
   - *Nota:* qui puoi descrivere l'organizzazione logica dell'interfaccia (menu, filtri, tabelle), senza scrivere codice CSS.
4. **Sicurezza applicativa e dei dati (linee guida OWASP / QDR):**
   - **Trasporto:** protocollo **HTTPS (TLS 1.3)** per cifrare credenziali e cookie di sessione in transito.
   - **Autenticazione e sessioni:** password salvate solo come hash sicuro (`password_hash()` con bcrypt/Argon2), verifica con `password_verify()`, cookie di sessione `HttpOnly`, `Secure`, `SameSite=Lax`, rigenerazione dell'ID al login (`session_regenerate_id(true)`).
   - **Autorizzazione:** controllo lato server del ruolo su **ogni** pagina protetta (mai fidarsi solo del menu nascosto!).
   - **Difesa dagli attacchi Web:** *Prepared Statements* contro **SQL Injection**, escape dell'output con `htmlspecialchars()` contro **XSS**, token anti-CSRF nei form sensibili e validazione di tutti gli input lato server.
5. **Risorse tecnologiche Hardware e Software (dimensionate al caso):**
   - **Stack Software:** SO server Linux LTS (es. Ubuntu Server), Web Server (Nginx o Apache), runtime PHP 8+, DBMS MySQL 8+ (engine InnoDB per transazioni e FK), strumenti di monitoraggio/log e backup automatici.
   - **Risorse Hardware e Infrastruttura:** distingui se conviene un server dedicato/VPS o un'architettura Cloud scalabile; specifica CPU multi-core, RAM adeguata per cache DBMS e sessioni, dischi **SSD/NVMe in RAID 1 o RAID 10** (continuità + prestazioni), eventuale storage separato per file multimediali, firewall/reverse proxy, gruppo di continuità (UPS) e **backup automatici** (regola 3-2-1).

---

### 5.3 Applicazione al Filo Rosso (Fake News 2025 – Punto 5)

#### 1. Architettura applicativa a 3 livelli (3-tier)

L'applicazione adotta un'architettura Web **3-tier** che separa interfaccia, logica di business e persistenza dei dati, facilitando manutenzione, sicurezza e scalabilità:

```text
[Browser Client]  ──HTTPS (TLS 1.3)──>  [Web/App Server: Nginx + PHP 8+]  ──SQL/PDO──>  [DBMS: MySQL 8+ InnoDB]
 (HTML5 + JS)                                         │
                                                      └──> [Object Storage / NAS per audio, video, immagini]
```

#### 2. Ruoli utente e matrice dei permessi (RBAC)

| Ruolo | Autenticazione | Operazioni consentite |
| --- | :---: | --- |
| **Esperto Junior** | Login obbligatorio | Consulta l'elenco delle news con `stato_labeling = 'non_etichettata'`, visualizza il contenuto completo (testo, allegati, commenti) e salva l'etichettatura **provvisoria**. |
| **Esperto Senior** | Login obbligatorio | Visualizza le news con `stato_labeling = 'provvisoria'` (vedendo anche la proposta del junior), conferma o corregge `Topic`, `Result`, `Motivazione` e `nota`, e salva la **validazione finale**. Consulta i report statistici. |
| **Amministratore** | Login obbligatorio | Gestisce gli account degli esperti, i cataloghi (`TipologieFonti`, `Fonti`, `Topics`, `Motivazioni`), importa nuove news ed esporta il training dataset validato in formato CSV/JSON per la pipeline di Machine Learning. |

#### 3. Mappa delle pagine principali

- `login.php` / `logout.php`: autenticazione degli esperti e gestione sicura della sessione.
- `dashboard.php`: smista automaticamente l'utente autenticato alla coda di lavoro del proprio ruolo (`non_etichettata` per junior, `provvisoria` per senior).
- `etichetta_news.php` + `salva_etichettatura.php`: visualizzazione completa di una news non ancora etichettata e salvataggio dell'etichettatura provvisoria (flusso junior).
- `valida_news.php` + `salva_validazione.php`: revisione della proposta junior e salvataggio della validazione finale (flusso senior).
- `report_topic.php` e `report_motivazioni.php`: statistiche sulle fake news per `Topic` e per `Motivazione` in un periodo scelto.
- `admin_export.php`: area amministrativa per importazione news ed export del dataset validato in JSON/CSV.

#### 4. Misure di sicurezza

- Connessioni cifrate tramite **HTTPS (TLS 1.3)** e gestione sessioni con cookie `HttpOnly`, `Secure` e `SameSite`.
- Password memorizzate esclusivamente tramite `password_hash()` (Argon2id/bcrypt) e rigenerazione dell'ID di sessione al login.
- Controllo rigoroso dei ruoli lato server (un junior non può invocare `salva_validazione.php` nemmeno digitando l'URL a mano).
- Tutte le query eseguite con **Prepared Statements (PDO)** contro SQL Injection; ogni campo proveniente dal DB o dall'utente mostrato in HTML protetto con `htmlspecialchars()` contro XSS; token CSRF nei moduli di salvataggio.
- **Integrità in concorrenza:** il salvataggio dell'etichettatura usa una **transazione ACID** (con blocco sulla riga della news) per evitare che due esperti etichettino contemporaneamente la stessa news.

#### 5. Risorse tecnologiche Hardware e Software idonee

Poiché la piattaforma gestisce un **grande training dataset** di articoli (testi lunghi, commenti e file multimediali), serve un'infrastruttura affidabile e scalabile:

- **Risorse Software:**
  - Sistema operativo server: **Linux Ubuntu Server LTS** (stabile, open-source, aggiornamenti di sicurezza a lungo termine).
  - Web Server / Reverse Proxy: **Nginx** (oppure Apache HTTP Server) con certificato TLS (es. Let's Encrypt).
  - Linguaggio e librerie lato server: **PHP 8+** con estensione **PDO** (`pdo_mysql`).
  - DBMS: **MySQL 8+** (oppure PostgreSQL) con motore transazionale **InnoDB** e indici su `stato_labeling`, `data_pubblicazione` e chiavi esterne.
  - Lato client: qualsiasi browser moderno compatibile **HTML5** (con eventuale libreria JavaScript leggera, es. *Chart.js*, solo per i grafici statistici del punto 6b).
- **Risorse Hardware e Infrastruttura:**
  - **Architettura distribuita o Cloud (VPS/istanze separate):** separazione tra nodo Web/Applicativo (es. 4–8 vCPU, 8–16 GB RAM) e nodo Database (es. 4–8 vCPU, 16–32 GB RAM per tenere in memoria gli indici), così da poter scalare indipendentemente al crescere degli esperti connessi.
  - **Storage veloce e ridondato:** dischi **SSD NVMe in RAID 10** per il DBMS; **Object Storage / NAS separato** (es. S3-compatibile) per salvare audio, video e immagini delle news senza appesantire il database.
  - **Continuità e backup:** firewall perimetrale (esposte solo porte `443` HTTPS, porta DB `3306` accessibile solo su rete privata), gruppo di continuità (**UPS**) se on-premise e **backup automatici giornalieri** con copia remota esterna (regola 3-2-1).

### 5.4 Errori tipici vs Risposta da 20/20 (Punto 5)

| Errore tipico | Risposta da 20/20 |
| --- | --- |
| Scrivere 4 righe vaghe: *"Ci vuole un server potente e PHP con MySQL"*. | Strutturare i 5 blocchi: 3-tier, tabella ruoli, mappa pagine, sicurezza OWASP e dimensionamento HW/SW motivato. |
| Parlare di hardware senza collegarlo al caso della traccia. | Giustificare ogni scelta con il caso reale (es. *storage separato per i file multimediali*, *RAM per il grande training dataset*). |
| Dimenticare la sicurezza o confondere HTTP con HTTPS. | Citare concretamente TLS, `password_hash`, controllo ruoli lato server, Prepared Statements, XSS e transazioni. |

### 5.5 Checklist del Punto 5
- [ ] Ho descritto l'architettura a 3 livelli e il flusso delle richieste?
- [ ] Ho elencato tutti i ruoli e i rispettivi permessi in una tabella chiara?
- [ ] Ho indicato la mappa delle pagine coerente con il codice che scriverò al Punto 6?
- [ ] Ho inserito le misure di sicurezza fondamentali (HTTPS, password, ruoli, SQL Injection, XSS)?
- [ ] Ho specificato in modo motivato sia le **risorse software** sia le **risorse hardware**?

*(Per approfondire 3-tier, HW/SW, cron/SMTP e componenti client, vedi Manuale Tecnico `§5.1–§5.4`.)*

---

## 6. Punto 6 – Codice significativo (HTML5 senza CSS + PHP 8+ con database)

### 6.1 Perché NON scrivere CSS all'esame di Informatica

> **Regola pratica fondamentale:** nella Seconda Prova scritta di Informatica **non scrivere codice CSS**.  
> La griglia di valutazione ministeriale premia la progettazione del database, le query SQL, la logica applicativa client-server, l'interazione corretta con il DB e la sicurezza. Scrivere fogli di stile CSS fa perdere 15–20 minuti preziosi, sporca la leggibilità del foglio e **non aggiunge punti**.  
> Usa invece **HTML5 pulito e semantico** (`<header>`, `<main>`, `<section>`, `<form>`, `<label>`, `<input>`, `<select>`, `<textarea>`, `<table>`, `<button>`).

### 6.2 Che cosa rende "significativo" il codice del Punto 6

La commissione non ti chiede di scrivere l'intero sito, ma **una parte completa che lavori davvero dall'inizio alla fine**. Un codice da 20/20 contiene sempre questi **6 ingredienti**:

1. **Coerenza assoluta col DB:** i nomi di tabelle e colonne nelle query PHP devono essere **identici** a quelli del Punto 2 e Punto 3.
2. **Connessione pulita e riutilizzabile:** un piccolo file `db.php` con **PDO** (con modalità eccezioni attiva) — oppure `mysqli` se usi MySQLi a scuola — richiamato con `require_once 'db.php';`.
3. **Controllo di sessione e ruolo:** se la pagina è riservata (es. esperto junior/senior), inizia sempre con `session_start();` e verifica `$_SESSION['id_esperto']` e `$_SESSION['ruolo']`.
4. **Lato Client (HTML5 puro):** un `<form>` completo con `method` corretto (`POST` quando invii/salvi dati o credenziali; `GET` per filtri di ricerca condivisibili), `action` esplicito, `<label for="...">` e attributi di validazione HTML5 (`required`, `type="date"`, `min`, `max`, `maxlength`).
5. **Lato Server (PHP 8+ sicuro):**
   - leggi i dati con l'operatore `??` (`$_POST['campo'] ?? ''`) e validali **sempre lato server**;
   - esegui **sempre query parametriche (Prepared Statements)** (`$stmt = $pdo->prepare(...); $stmt->execute([...]);`);
   - usa una **transazione** (`beginTransaction()`, `commit()`, `rollBack()`) quando devi fare 2 modifiche collegate (es. inserire un'etichettatura e aggiornare lo stato della news);
   - proteggi ogni dato stampato in pagina con **`htmlspecialchars($valore, ENT_QUOTES, 'UTF-8')`** (contro XSS).
6. **Gestione degli errori:** blocco `try { ... } catch (PDOException $e) { ... }` con messaggi puliti per l'utente (senza stampare password o dettagli interni del server).

> **Nota su PDO e MySQLi:** in questa guida usiamo **PDO** perché è pulito, portabile e standard in PHP 8+. Se a scuola usi **MySQLi**, la logica è identica: sostituisci `$pdo->prepare()` + `$stmt->execute([...])` con `$conn->prepare()` + `$stmt->bind_param(...)` + `$stmt->execute()` (vedi Manuale Tecnico `§4.4`).

---

### 6.3 Applicazione al Filo Rosso (Fake News 2025 – Punto 6)

Nella traccia 2025 lo studente poteva scegliere tra 3 funzionalità (`6a`, `6b`, `6c`). Qui sotto vediamo **entrambi i grandi schemi d'esame** così sei pronto a qualsiasi traccia:
- **Schema A (Scrittura/Inserimento con form + transazione):** svolgimento completo del punto **6a** (*presentazione di una news non ancora etichettata all'esperto junior e salvataggio dell'etichettatura provvisoria*).
- **Schema B (Ricerca/Report con filtri e tabella risultati):** svolgimento essenziale del punto **6c** (*scelta di un `Topic` e di un periodo + conteggio delle fake news per motivazione*).

*(All'esame ne sceglierai ovviamente **uno solo**, quello più chiaro per te!)*

#### File condiviso: `db.php` (connessione PDO)

```php
<?php
// db.php – Connessione centralizzata al database tramite PDO
$dsn  = 'mysql:host=localhost;dbname=fakenews_db;charset=utf8mb4';
$user = 'app_user';
$pass = 'password_sicura';

$opzioni = [
    PDO::ATTR_ERRMODE            => PDO::ERRMODE_EXCEPTION,
    PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,
    PDO::ATTR_EMULATE_PREPARES   => false,
];

$pdo = new PDO($dsn, $user, $pass, $opzioni);
```

---

#### Schema A (Scrittura su DB – Punto 6a): `etichetta_news.php` e `salva_etichettatura.php`

**1. Pagina client + lettura dati dal DB (`etichetta_news.php` – HTML5 puro, zero CSS):**

```php
<?php
// etichetta_news.php – Mostra all'esperto junior 1 news non ancora etichettata
session_start();
require_once 'db.php';

// 1. Controllo autenticazione e ruolo (solo esperti junior)
if (!isset($_SESSION['id_esperto']) || $_SESSION['ruolo'] !== 'junior') {
    http_response_code(403);
    exit('Accesso riservato agli esperti junior.');
}

// 2. Lettura dell'id_news richiesto via GET (validato come intero positivo)
$idNews = filter_input(INPUT_GET, 'id_news', FILTER_VALIDATE_INT);
if (!$idNews || $idNews <= 0) {
    exit('Identificativo news non valido.');
}

// 3. Recupero dei dati della news e della sua fonte (solo se non ancora etichettata)
$sqlNews = "SELECT n.id_news, n.url, n.data_pubblicazione, n.titolo, n.autore, n.testo,
                   f.nome_dominio AS fonte, tf.nome AS tipologia_fonte
            FROM News n
            JOIN Fonti f ON n.id_fonte = f.id_fonte
            JOIN TipologieFonti tf ON f.id_tipologia = tf.id_tipologia
            WHERE n.id_news = ? AND n.stato_labeling = 'non_etichettata'";
$stmt = $pdo->prepare($sqlNews);
$stmt->execute([$idNews]);
$news = $stmt->fetch();

if (!$news) {
    exit('News non trovata oppure già etichettata.');
}

// 4. Recupero allegati multimediali e commenti associati
$stmtMedia = $pdo->prepare("SELECT tipo, url_risorsa FROM ContenutiMultimediali WHERE id_news = ?");
$stmtMedia->execute([$idNews]);
$mediaList = $stmtMedia->fetchAll();

$stmtComm = $pdo->prepare("SELECT autore_commento, data_ora, testo FROM Commenti WHERE id_news = ? ORDER BY data_ora ASC");
$stmtComm->execute([$idNews]);
$commenti = $stmtComm->fetchAll();

// 5. Recupero cataloghi Topic e Motivazioni per popolare le select del form
$topics      = $pdo->query("SELECT id_topic, nome FROM Topics ORDER BY nome")->fetchAll();
$motivazioni = $pdo->query("SELECT id_motivazione, descrizione FROM Motivazioni ORDER BY descrizione")->fetchAll();

function e(?string $testo): string {
    return htmlspecialchars($testo ?? '', ENT_QUOTES, 'UTF-8');
}
?>
<!DOCTYPE html>
<html lang="it">
<head>
  <meta charset="UTF-8">
  <title>Etichettatura provvisoria news</title>
</head>
<body>
  <header>
    <h1>Etichettatura provvisoria – News #<?= (int)$news['id_news'] ?></h1>
  </header>

  <main>
    <article>
      <h2><?= e($news['titolo'] ?: '(Nessun titolo)') ?></h2>
      <p><strong>Fonte:</strong> <?= e($news['fonte']) ?> (<?= e($news['tipologia_fonte']) ?>)</p>
      <p><strong>Autore:</strong> <?= e($news['autore'] ?: 'Non disponibile') ?></p>
      <p><strong>Data pubblicazione:</strong> <?= e($news['data_pubblicazione']) ?></p>
      <p><strong>URL:</strong> <a href="<?= e($news['url']) ?>" target="_blank" rel="noopener"><?= e($news['url']) ?></a></p>
      <section>
        <h3>Contenuto testuale</h3>
        <p><?= nl2br(e($news['testo'])) ?></p>
      </section>

      <?php if ($mediaList): ?>
      <section>
        <h3>Contenuti multimediali</h3>
        <ul>
          <?php foreach ($mediaList as $m): ?>
            <li>[<?= e($m['tipo']) ?>] <a href="<?= e($m['url_risorsa']) ?>" target="_blank" rel="noopener"><?= e($m['url_risorsa']) ?></a></li>
          <?php endforeach; ?>
        </ul>
      </section>
      <?php endif; ?>

      <?php if ($commenti): ?>
      <section>
        <h3>Commenti associati</h3>
        <ul>
          <?php foreach ($commenti as $c): ?>
            <li><strong><?= e($c['autore_commento']) ?></strong> (<?= e($c['data_ora']) ?>): <?= e($c['testo']) ?></li>
          <?php endforeach; ?>
        </ul>
      </section>
      <?php endif; ?>
    </article>

    <section>
      <h2>Assegna etichettatura provvisoria</h2>
      <form action="salva_etichettatura.php" method="POST">
        <input type="hidden" name="id_news" value="<?= (int)$news['id_news'] ?>">

        <p>
          <label for="id_topic">Argomento (Topic):</label>
          <select id="id_topic" name="id_topic" required>
            <option value="">-- Seleziona un argomento --</option>
            <?php foreach ($topics as $t): ?>
              <option value="<?= (int)$t['id_topic'] ?>"><?= e($t['nome']) ?></option>
            <?php endforeach; ?>
          </select>
        </p>

        <p>
          <label for="result">Esito classificazione (Result):</label>
          <select id="result" name="result" required>
            <option value="">-- Seleziona esito --</option>
            <option value="Vera">Vera</option>
            <option value="Dubbia">Dubbia</option>
            <option value="Fake">Fake</option>
          </select>
        </p>

        <p>
          <label for="id_motivazione">Motivazione (obbligatoria solo se Fake):</label>
          <select id="id_motivazione" name="id_motivazione">
            <option value="">-- Nessuna motivazione --</option>
            <?php foreach ($motivazioni as $mot): ?>
              <option value="<?= (int)$mot['id_motivazione'] ?>"><?= e($mot['descrizione']) ?></option>
            <?php endforeach; ?>
          </select>
        </p>

        <p>
          <label for="nota">Nota di supporto (facoltativa):</label><br>
          <textarea id="nota" name="nota" rows="4" cols="60"></textarea>
        </p>

        <button type="submit">Salva etichettatura provvisoria</button>
      </form>
    </section>
  </main>
</body>
</html>
```

**2. Elaborazione sicura lato server con transazione (`salva_etichettatura.php`):**

```php
<?php
// salva_etichettatura.php – Valida i dati e salva in transazione atomica
session_start();
require_once 'db.php';

if ($_SERVER['REQUEST_METHOD'] !== 'POST') {
    http_response_code(405);
    exit('Metodo non consentito.');
}

if (!isset($_SESSION['id_esperto']) || $_SESSION['ruolo'] !== 'junior') {
    http_response_code(403);
    exit('Accesso non autorizzato.');
}

// 1. Lettura e validazione input lato server
$idNews        = filter_input(INPUT_POST, 'id_news', FILTER_VALIDATE_INT);
$idTopic       = filter_input(INPUT_POST, 'id_topic', FILTER_VALIDATE_INT);
$result        = $_POST['result'] ?? '';
$idMotivazione = filter_input(INPUT_POST, 'id_motivazione', FILTER_VALIDATE_INT);
$nota          = trim($_POST['nota'] ?? '');

$esitiAmmessi = ['Fake', 'Vera', 'Dubbia'];
if (!$idNews || !$idTopic || !in_array($result, $esitiAmmessi, true)) {
    exit('Dati mancanti o non validi.');
}

// Controllo della regola di dominio: motivazione obbligatoria se e solo se Fake
if ($result === 'Fake') {
    if (!$idMotivazione) {
        exit('Per una news classificata come Fake è obbligatorio scegliere una motivazione.');
    }
} else {
    $idMotivazione = null;
}

try {
    // 2. Transazione atomica: blocca la news, inserisce l'etichettatura, aggiorna lo stato
    $pdo->beginTransaction();

    // Verifica e blocco pessimistico per evitare doppie etichettature concorrenti
    $stmtCheck = $pdo->prepare(
        "SELECT stato_labeling FROM News WHERE id_news = ? FOR UPDATE"
    );
    $stmtCheck->execute([$idNews]);
    $statoAttuale = $stmtCheck->fetchColumn();

    if ($statoAttuale !== 'non_etichettata') {
        $pdo->rollBack();
        exit('La news è già stata presa in carico da un altro operatore.');
    }

    // Inserimento etichettatura provvisoria
    $stmtIns = $pdo->prepare(
        "INSERT INTO Etichettature (fase, result, nota, id_news, id_esperto, id_topic, id_motivazione)
         VALUES ('provvisoria', ?, ?, ?, ?, ?, ?)"
    );
    $stmtIns->execute([
        $result,
        $nota !== '' ? $nota : null,
        $idNews,
        (int)$_SESSION['id_esperto'],
        $idTopic,
        $idMotivazione
    ]);

    // Aggiornamento dello stato sulla tabella News
    $stmtUpd = $pdo->prepare(
        "UPDATE News SET stato_labeling = 'provvisoria' WHERE id_news = ?"
    );
    $stmtUpd->execute([$idNews]);

    $pdo->commit();
    header('Location: dashboard.php?esito=ok');
    exit;
} catch (PDOException $e) {
    if ($pdo->inTransaction()) {
        $pdo->rollBack();
    }
    http_response_code(500);
    exit('Errore durante il salvataggio dei dati.');
}
```

---

#### Schema B (Ricerca e Report – Punto 6c): `report_motivazioni.php`

Questo secondo modello ti mostra come strutturare in modo pulito e veloce una pagina di **ricerca/report** (molto frequente al Punto 6 quando vuoi riutilizzare una query già scritta al Punto 4):

```php
<?php
// report_motivazioni.php – Form di filtro + tabella risultati (HTML5 puro, zero CSS)
session_start();
require_once 'db.php';

if (!isset($_SESSION['id_esperto'])) {
    http_response_code(403);
    exit('Effettua il login per accedere ai report.');
}

function e(?string $testo): string {
    return htmlspecialchars($testo ?? '', ENT_QUOTES, 'UTF-8');
}

$topics     = $pdo->query("SELECT id_topic, nome FROM Topics ORDER BY nome")->fetchAll();
$idTopic    = filter_input(INPUT_GET, 'id_topic', FILTER_VALIDATE_INT);
$dataInizio = $_GET['data_inizio'] ?? '';
$dataFine   = $_GET['data_fine'] ?? '';
$risultati  = [];
$errore     = '';

if ($idTopic && $dataInizio !== '' && $dataFine !== '') {
    if ($dataInizio > $dataFine) {
        $errore = 'La data di inizio non può essere successiva alla data di fine.';
    } else {
        // Stessa logica della Query 4c con LEFT JOIN su sottoquery per mostrare anche gli zeri
        $sql = "SELECT m.descrizione AS motivazione, COUNT(f.id_news) AS num_fake
                FROM Motivazioni m
                LEFT JOIN (
                    SELECT e.id_motivazione, e.id_news
                    FROM Etichettature e
                    JOIN News n ON e.id_news = n.id_news
                    WHERE e.fase = 'validata'
                      AND e.result = 'Fake'
                      AND e.id_topic = ?
                      AND n.data_pubblicazione BETWEEN ? AND ?
                ) AS f ON f.id_motivazione = m.id_motivazione
                GROUP BY m.id_motivazione, m.descrizione
                ORDER BY num_fake DESC, m.descrizione ASC";
        $stmt = $pdo->prepare($sql);
        $stmt->execute([$idTopic, $dataInizio, $dataFine]);
        $risultati = $stmt->fetchAll();
    }
}
?>
<!DOCTYPE html>
<html lang="it">
<head>
  <meta charset="UTF-8">
  <title>Report Fake News per motivazione</title>
</head>
<body>
  <main>
    <h1>Fake News per motivazione</h1>

    <form action="report_motivazioni.php" method="GET">
      <p>
        <label for="id_topic">Argomento (Topic):</label>
        <select id="id_topic" name="id_topic" required>
          <option value="">-- Scegli un argomento --</option>
          <?php foreach ($topics as $t): ?>
            <option value="<?= (int)$t['id_topic'] ?>" <?= ($idTopic === (int)$t['id_topic']) ? 'selected' : '' ?>>
              <?= e($t['nome']) ?>
            </option>
          <?php endforeach; ?>
        </select>
      </p>
      <p>
        <label for="data_inizio">Dal:</label>
        <input type="date" id="data_inizio" name="data_inizio" value="<?= e($dataInizio) ?>" required>
        <label for="data_fine">Al:</label>
        <input type="date" id="data_fine" name="data_fine" value="<?= e($dataFine) ?>" required>
      </p>
      <button type="submit">Mostra report</button>
    </form>

    <?php if ($errore !== ''): ?>
      <p><strong>Errore:</strong> <?= e($errore) ?></p>
    <?php elseif ($risultati): ?>
      <table border="1">
        <thead>
          <tr>
            <th>Motivazione</th>
            <th>Numero news Fake</th>
          </tr>
        </thead>
        <tbody>
          <?php foreach ($risultati as $r): ?>
            <tr>
              <td><?= e($r['motivazione']) ?></td>
              <td><?= (int)$r['num_fake'] ?></td>
            </tr>
          <?php endforeach; ?>
        </tbody>
      </table>
    <?php endif; ?>
  </main>
</body>
</html>
```

### 6.4 Errori tipici vs Risposta da 20/20 (Punto 6)

| Errore tipico | Risposta da 20/20 |
| --- | --- |
| Perdere tempo a scrivere decine di righe di CSS. | Scrivere **solo HTML5 semantico pulito** e investire il tempo su logica PHP, query e sicurezza. |
| Concatenare variabili nella query (`"WHERE id = " . $_POST['id']`). | Usare **sempre** Prepared Statements (`prepare` + `execute` con `?`). |
| Stampare `$r['titolo']` direttamente con `echo` senza protezione. | Passare sempre per `htmlspecialchars($val, ENT_QUOTES, 'UTF-8')`. |
| Usare `$_POST['campo']` senza controllare sessione, ruolo né validità. | Controllare `$_SESSION`, verificare il ruolo e validare ogni input lato server. |
| Usare nomi di tabelle/colonne diversi da quelli del Punto 2. | Tenere accanto il foglio del Punto 2 mentre scrivi le query nel PHP. |

### 6.5 Checklist del Punto 6
- [ ] Ho scritto sia il lato client (HTML5 pulito, senza CSS) sia il lato server (PHP)?
- [ ] Tutte le query usano Prepared Statements (nessuna concatenazione di input utente)?
- [ ] Ho verificato sessione e ruolo utente all'inizio delle pagine protette?
- [ ] Ogni dato stampato in HTML passa da `htmlspecialchars()`?
- [ ] Se eseguo 2 operazioni collegate di scrittura, le ho racchiuse in una transazione?

*(Per approfondire HTML5, form, sessioni, PDO/MySQLi e sicurezza, vedi Manuale Tecnico `§3.1–§3.3` e `§4.3–§4.5`.)*

---

## 7. Il Filo Rosso della Coerenza: revisione finale in 10 minuti

Negli ultimi **10–15 minuti** prima di consegnare, non riscrivere da capo: fai invece questi **6 controlli incrociati**. È il modo più efficace per salvare 2 o 3 punti sull'Indicatore 3 (Completezza e Coerenza):

1. **E-R ↔ Schema Logico:** ogni entità del diagramma è diventata una tabella? Ogni associazione `N:M` ha la sua tabella ponte? Ogni `1:N` ha la FK sul lato giusto?
2. **Schema Logico ↔ DDL:** i nomi delle tabelle e delle colonne nelle `CREATE TABLE` sono identici allo schema logico? I tipi di dato e i vincoli `NULL`/`NOT NULL` combaciano?
3. **Schema Logico ↔ Query SQL:** tutte le colonne citate nelle `SELECT`, `WHERE`, `ON` e `GROUP BY` esistono davvero nello schema logico con lo stesso identico nome?
4. **Query SQL ↔ Consegna:** rileggi parola per parola le richieste `4a, 4b, 4c, 4d`. Hai rispettato l'ordinamento richiesto? Hai filtrato il periodo giusto? Hai incluso gli zeri se chiede *"per ogni..."*?
5. **Punto 5 ↔ Punto 6:** i nomi dei file e i ruoli descritti nel progetto di massima corrispondono a quelli usati nel codice PHP?
6. **Pulizia del foglio:** ogni sezione ha un titolo ben visibile (`Punto 1`, `Punto 2`, ..., `Punto 6`), le legende sono chiare e non ci sono parentesi aperte o `;` dimenticati nel codice SQL/PHP?

---

## 8. Sintesi Finale per Ripasso e Consultazione Rapida

Usa questa sezione finale come **scheda tascabile** per ripassare il giorno prima della prova o durante le simulazioni in classe.

### 8.1 Mappa lampo del tempo (6 ore)

- **0:00 – 0:20 (20')** → Lettura completa (Prima + Seconda Parte) e sottolineatura di entità, verbi, vincoli, ruoli.
- **0:20 – 1:05 (45')** → **Punto 1:** Analisi + 5–6 ipotesi motivate + Schema E-R con `(min, max)`.
- **1:05 – 1:30 (25')** → **Punto 2:** Legenda + Schema Logico Relazionale + verifica 3FN.
- **1:30 – 1:55 (25')** → **Punto 3:** DDL SQL di 3–4 tabelle padre→figlio (`PK`, `FK`, `ON DELETE`, `UNIQUE`, `ENUM`/`CHECK`).
- **1:55 – 2:40 (45')** → **Punto 4:** Le 3–4 query SQL (occhio a `LEFT JOIN`, date, `HAVING` e massimi).
- **2:40 – 3:15 (35')** → **Punto 5:** 3-tier + Tabella ruoli + Mappa pagine + Sicurezza + Risorse HW/SW.
- **3:15 – 4:00 (45')** → **Punto 6:** Codice HTML5 (senza CSS) + PHP 8+ (PDO/MySQLi, sessioni, `htmlspecialchars`).
- **4:00 – 5:30 (90')** → **Seconda Parte:** 2 quesiti scelti tra i 4 proposti (~45' ciascuno).
- **5:30 – 6:00 (30')** → **Revisione incrociata** del Filo Rosso e rifinitura finale.

### 8.2 Tabella sinottica dei 6 punti della Prima Parte

| Punto | Cosa scrivere sempre | Trappola n. 1 da evitare | Rimando Manuale |
| --- | --- | --- | :---: |
| **1. Analisi + E-R** | Obiettivo, 5–6 ipotesi motivate, E-R con `(min, max)` su entrambi i lati, nota su eventuali ridondanze/ISA. | Dimenticare i minimi `(0/1)` o mettere attributi multivalore dentro un'entità. | `§1.1`, `§1.2`, `§1.5` |
| **2. Schema Logico** | Legenda PK/FK, tutte le tabelle con FK esplicitate, vincoli `UNIQUE`/`NULL`, conferma 3FN. | Mettere la FK sul lato sbagliato della `1:N` o cambiare i nomi dall'E-R. | `§1.3`, `§1.4` |
| **3. DDL SQL** | Motivazione scelta + 3–4 tabelle collegate in ordine padre→figlio con `FK`, `ON DELETE/UPDATE`, `UNIQUE`, `CHECK`/`ENUM`. | Scegliere tabelle isolate senza FK o usare `FLOAT` per soldi / `VARCHAR` per date. | `§2.1`, `§2.2` |
| **4. Query SQL** | Breve commento + `JOIN ... ON` espliciti, alias chiari, gestione date/intervalli, `HAVING` per aggregati, gestione pari merito sul massimo. | Mettere un filtro della tabella destra nel `WHERE` dopo un `LEFT JOIN` (cancella gli zeri!). | `§2.4` |
| **5. Progetto Web + HW/SW** | 5 blocchi: 3-tier, tabella ruoli RBAC, mappa pagine, sicurezza OWASP, risorse HW e SW dimensionate al caso. | Risposte vaghe senza sicurezza né motivazione dell'hardware/software. | `§5.1`, `§5.2`, `§5.4` |
| **6. Codice Client + Server** | `db.php` + HTML5 semantico (**NO CSS**) + PHP 8+ con sessione/ruolo, validazione server, Prepared Statements, transazione se serve, `htmlspecialchars()`. | Scrivere CSS inutile, concatenare SQL (SQL Injection) o usare nomi diversi dal Punto 2. | `§3.1–§3.3`, `§4.3–§4.5` |

### 8.3 Formulario delle scelte e motivazioni chiave (per l'Indicatore 4)

Tieni a mente queste **frasi tecniche pronte** per spiegare bene le tue scelte progettuali:

- **Chiave surrogata:** *"Si adotta una chiave primaria surrogata numerica (`AUTO_INCREMENT`) per garantire stabilità, semplicità nei `JOIN` e assenza di dipendenza da dati naturali modificabili."*
- **File multimediali:** *"I file multimediali sono salvati su filesystem/object storage; nel database si memorizza solo il percorso/URL per non appesantire tabelle e backup."*
- **Ridondanza controllata:** *"L'attributo di stato viene mantenuto in modo ridondante ma controllato tramite transazione per velocizzare le query di filtro più frequenti."*
- **Normalizzazione 3FN:** *"Lo schema rispetta la 3FN: tutti gli attributi sono atomici (1FN), non esistono dipendenze parziali (2FN) e le informazioni di catalogo sono separate in tabelle dedicate eliminando dipendenze transitive (3FN)."*
- **Scelta del `LEFT JOIN`:** *"Si utilizza `LEFT JOIN` con sottoquery filtrata e `COUNT(colonna_figlio)` per includere nei risultati anche le categorie con valore `0`."*
- **Scelta del massimo con `>= ALL`:** *"Il confronto con `HAVING COUNT(...) >= ALL (...)` garantisce la restituzione corretta di tutti i casi di pari merito."*
- **Sicurezza nel codice:** *"Si adottano Prepared Statements PDO per prevenire SQL Injection, `htmlspecialchars()` contro XSS, controllo dei ruoli lato server e transazioni ACID (`FOR UPDATE`) per evitare anomalie in concorrenza."*

### 8.4 Checklist finale "Semaforo Verde" prima della consegna

- [ ] **1.** Ho numerato chiaramente tutti i 6 punti della Prima Parte e i 2 quesiti scelti della Seconda Parte?
- [ ] **2.** Le ipotesi aggiuntive del Punto 1 sono coerenti con tutto il resto del compito?
- [ ] **3.** Ogni associazione dell'E-R ha `(min, max)` su entrambi i lati?
- [ ] **4.** Ho scritto la legenda PK/FK nello schema logico e verificato la 3FN?
- [ ] **5.** Nel DDL ho rispettato l'ordine padre → figlio e chiuso ogni istruzione con `;`?
- [ ] **6.** Nelle query SQL ho controllato `LEFT JOIN`, `COUNT(colonna)`, `GROUP BY`, `HAVING` e date?
- [ ] **7.** Nel Punto 5 ho trattato tutti i 5 blocchi, **incluse risorse HW e SW**?
- [ ] **8.** Nel Punto 6 ho scritto HTML5 pulito (**senza CSS**) + PHP con interazione reale verso il DB?
- [ ] **9.** Nel codice PHP non esiste alcuna query con concatenazione di variabili utente?
- [ ] **10.** Ogni stampa in HTML usa `htmlspecialchars()`?
- [ ] **11.** Nomi di tabelle e colonne sono identici nei Punti 2, 3, 4 e 6?
- [ ] **12.** Ho controllato la leggibilità del foglio, delle tabelle e delle frecce?

### 8.5 Fonti autorevoli di riferimento

| Categoria | Fonte | Utilizzo in questa guida |
| --- | --- | --- |
| **Normativa MIM (Primaria)** | **D.M. 769 del 26 novembre 2018** – *Quadro di Riferimento (QDR) per la Seconda Prova scritta – Indirizzo ITIA* | Struttura della prova, 4 nuclei tematici, 5 obiettivi, griglia nazionale di valutazione (`4+6+6+4 = 20 punti`). |
| **Normativa MIM (Primaria)** | **D.P.R. 88/2010** e *Linee Guida Istituti Tecnici – Informatica e Telecomunicazioni (PECUP)* | Taglio professionale del caso aziendale e competenze di documentazione tecnica. |
| **Archivio Prove MIM (Primaria)** | **Archivio tracce Esame di Stato ITIA (2015–2025)** (`istruzione.it/esame_di_stato/`), in particolare **A038 Ordinaria 2025** | Identificazione dei 6 punti fissi della Prima Parte, evoluzione 2023–2025 (risorse HW/SW) e caso Filo Rosso completo. |
| **Didattica accademica** | **P. Atzeni, S. Ceri, P. Fraternali, S. Paraboschi, R. Torlone**, *Basi di dati*, McGraw-Hill | Metodologia di progettazione concettuale (E-R con `(min, max)`), ristrutturazione, traduzione logica e 3FN. |
| **Standard tecnici ufficiali** | **MySQL 8.x Reference Manual**; **PHP 8.x Official Manual (PDO)**; **W3C / MDN Web Docs (HTML5)**; **OWASP Cheat Sheet Series** | Sintassi DDL/SQL verificata, HTML5 semantico, PDO con prepared statements, transazioni e sicurezza Web. |
| **Raccordo interno** | [`Manuale_tecnico_Informatica_Riferimenti_2026.md`](Manuale_tecnico_Informatica_Riferimenti_2026.md) e [`Audit_Copertura_Riferimenti_2026.md`](Audit_Copertura_Riferimenti_2026.md) | Rimandi puntuali ai paragrafi `§1–§5` verificati al 100% sulle 15 prove ITIA (2015–2025). |
