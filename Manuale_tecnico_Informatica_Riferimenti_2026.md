# Manuale Tecnico – Seconda Prova Esame di Stato (Riferimenti 2026)

**Autori:** Gemini e prof. Marco Rosario Cristaldi (Aggiornamento 2026)  
**Argomenti:** Modello Entità-Relazione, Normalizzazione, SQL (MySQL 8+), HTML5, CSS3, PHP 8+, MySQLi, PDO, Sessioni, Sicurezza, JSON, XML  

Usa questa guida sintetica per la seconda prova scritta di **Informatica**.  
Trovi qui le regole, la sintassi e gli esempi pratici per progettare **database** e sviluppare applicazioni **Web**.  

---

## 1. Progettazione di Database: Modello Entità-Relazione e Normalizzazione

### 1.1 Cardinalità e Tipi di Associazione

La **cardinalità** si scrive come coppia `(minima, massima)` e indica quante volte una **riga** partecipa a una **associazione**.  
La **cardinalità minima** vale `0` (partecipazione facoltativa oppure parziale) oppure `1` (partecipazione obbligatoria oppure totale).  
La **cardinalità massima** vale `1` oppure `N` (molti) e determina il tipo di associazione: **1 a 1 (`1:1`)**, **1 a molti (`1:N`)** oppure **molti a molti (`N:M`)**.  
Leggi questa tabella per tradurre ogni **cardinalità** nel **modello logico relazionale**.  

| Cardinalità | Significato | Traduzione nel modello logico relazionale |
| --- | --- | --- |
| `(0,1)` | Partecipazione facoltativa, al massimo 1 volta | Aggiungi una **chiave esterna** che accetta il valore `NULL`, oppure crea una nuova **tabella** |
| `(1,1)` | Partecipazione obbligatoria, esattamente 1 volta | Aggiungi una **chiave esterna** con vincolo `NOT NULL` |
| `(0,N)` oppure `(1,N)` | Partecipazione facoltativa oppure obbligatoria, molte volte | Nell'associazione **1 a molti**, sposta la **chiave primaria** del lato `N` nella **tabella** del lato `1` come **chiave esterna**. Nell'associazione **molti a molti**, crea una nuova **tabella** |

### 1.2 Ristrutturazione del Diagramma Entità-Relazione (E-R)

Prima di creare le **tabelle**, semplifica il **diagramma Entità-Relazione (E-R)**.  
Segui questi 5 passaggi nell'ordine indicato.  

#### a. Analisi della ridondanza
La **ridondanza** esiste in 2 casi principali:
- Il diagramma contiene cicli di **associazioni**.
- Una **tabella** contiene **colonne** calcolabili da altre **colonne** (per esempio `OraInizio`, `OraFine` e `Durata`).

Elimina le **colonne** calcolabili per evitare dati incoerenti.  
Elimina una **associazione** del ciclo solo quando ottieni lo stesso significato.  
Mantieni una **ridondanza** solo quando velocizza **interrogazioni** molto frequenti, e scrivi sempre la motivazione.  

#### b. Divisione e unione di entità
- **Divisione (partizionamento):** dividi una **entità** in 2 **entità** collegate **1 a 1** quando usi spesso solo alcune **colonne**.
- **Unione (accorpamento):** unisci 2 **entità** collegate **1 a 1** per evitare operazioni di `JOIN`.

Se una delle 2 **entità** ha partecipazione facoltativa `(0,1)`, le sue **colonne** accettano il valore `NULL`.  

#### c. Eliminazione delle colonne composte
Una **colonna composta** contiene più dati insieme (per esempio `Indirizzo` formato da `Via`, `Numero` e `Città`).  
Hai 2 modi per eliminarla:
- Sostituiscila con 1 sola **colonna** di testo e controlla il formato nel codice.
- Sostituiscila con più **colonne** separate, 1 per ogni parte, mantenendo gli stessi vincoli.

#### d. Eliminazione delle colonne multivalore
Una **colonna multivalore** può contenere più valori per la stessa **riga** (per esempio più numeri di telefono).  
Crea una nuova **entità** con lo stesso nome della **colonna multivalore**.  
Usa quella **colonna** come **chiave primaria** della nuova **entità**.  
Collega la nuova **entità** alla **entità** di origine con una **associazione 1 a molti** (oppure **molti a molti** se il valore è condiviso).  

#### e. Eliminazione delle gerarchie di generalizzazione (ISA)
Una **gerarchia di generalizzazione (ISA)** lega una **entità padre** alle sue **entità figlie**.  
Scegli 1 di queste 3 strategie:
- **Mantieni solo il padre:** sposta tutte le **colonne** dei figli nel padre come facoltative (`NULL`). Aggiungi una **colonna** `Tipo` per distinguere i figli. Sposta le **associazioni** dei figli sul padre come facoltative.
- **Mantieni solo i figli (solo se la gerarchia è totale):** copia le **colonne** e le **associazioni** del padre in ogni figlio. Se la gerarchia è esclusiva, imponi che 2 figli abbiano sempre **chiavi primarie** diverse.
- **Sostituisci con associazioni:** lascia padre e figli separati. Collega il padre `(0,1)` a ogni figlio `(1,1)` con una **associazione 1 a 1**. Usa la **chiave primaria** del padre come **chiave primaria** ed esterna di ogni figlio.

### 1.3 Traduzione nel Modello Logico Relazionale

#### Entità
Trasforma ogni **entità** in una **tabella** con le stesse **colonne**.  
Trasforma l'identificatore interno nella **chiave primaria (PK)**.  
Se l'identificatore è esterno oppure misto, inserisci nella **chiave primaria** anche la **chiave primaria** della **tabella** collegata, come **chiave esterna (FK)**.  

#### Associazioni binarie
- **Associazione 1 a 1:**
  - Con `(1,1)` e `(0,1)`, metti la **chiave primaria** del lato `(0,1)` come **chiave esterna** nel lato `(1,1)`.
  - Con `(1,1)` e `(1,1)`, scegli tu quale **chiave primaria** spostare come **chiave esterna** nell'altra **tabella**.
  - Con `(0,1)` e `(0,1)`, usa una **chiave esterna** che accetta `NULL`, oppure crea una nuova **tabella** con entrambe le **chiavi esterne** e scegli 1 delle 2 come **chiave primaria**.
  - Inserisci le **colonne** dell'associazione nella **tabella** che riceve la **chiave esterna**.
- **Associazione 1 a molti (`1:N`):**
  - Sposta la **chiave primaria** della **tabella** lato `N` nella **tabella** lato `1` come **chiave esterna**.
  - Inserisci le eventuali **colonne** dell'associazione nella **tabella** lato `1`.
  - Se il lato `1` è facoltativo `(0,1)`, la **chiave esterna** accetta `NULL`.
- **Associazione molti a molti (`N:M`):**
  - Crea una nuova **tabella** con il nome dell'associazione.
  - Inserisci le **chiavi primarie** di entrambe le **tabelle** come **chiavi esterne**, più le eventuali **colonne** dell'associazione.
  - Usa l'insieme delle **chiavi esterne** come **chiave primaria** composta.
  - Se devi registrare lo stesso collegamento più volte nel tempo, usa una **chiave primaria** numerica `AUTO_INCREMENT`.
- **Associazioni ternarie, doppie associazioni e reverse engineering:**
  - Una **associazione ternaria** (tra 3 entità) diventa sempre una nuova **tabella** con le 3 **chiavi esterne** e le eventuali **colonne** proprie.
  - Se 2 **tabelle** hanno 2 associazioni diverse (per esempio `Squadra` di casa e `Squadra` ospite in `Partita`), inserisci 2 **chiavi esterne** distinte verso la stessa **tabella** padre.
  - Nel **reverse engineering** (da modello logico a diagramma E-R), una **tabella** con **chiave primaria** composta da 2 **chiavi esterne** rappresenta una associazione **molti a molti (`N:M`)**.

### 1.4 Vincoli di Integrità e Normalizzazione

#### Tipi di vincoli
- **Vincoli intrarelazionali (interni a 1 tabella):** includono i **vincoli di dominio** (tipo di dato, `NOT NULL`, `CHECK`, `ENUM`), i **vincoli di tupla** (`CHECK` tra più **colonne** della stessa **riga**) e i **vincoli di integrità di entità / chiave** (`PRIMARY KEY`, `UNIQUE`).
- **Vincoli interrelazionali (tra 2 tabelle):** garantiscono l'**integrità referenziale** con la **chiave esterna** (`FOREIGN KEY ... REFERENCES ...`).

#### Le 3 Forme Normali
Usa la **normalizzazione** per eliminare duplicati e le 3 **anomalie** (di **inserimento**, di **aggiornamento** e di **cancellazione**).  
Una **dipendenza funzionale** `X -> Y` indica che il valore di `X` determina in modo univoco il valore di `Y`.  
Se una **tabella** manca di una **chiave candidata** naturale univoca, introduci una **chiave primaria surrogata** (per esempio `id INT AUTO_INCREMENT`).  
- **Prima Forma Normale (1FN):** ogni **colonna** contiene 1 solo valore atomico e la **tabella** possiede una **chiave primaria**.
- **Seconda Forma Normale (2FN):** la **tabella** rispetta la **1FN** e elimina ogni **dipendenza parziale** da una parte della **chiave primaria** composta (`A, B -> C` con `A -> C` viola la 2FN: estrai una nuova **tabella** con `A` come **chiave primaria** e `C`).
- **Terza Forma Normale (3FN):** la **tabella** rispetta la **2FN** e elimina ogni **dipendenza transitiva** tra **colonne** normali (`PK -> X -> Y` viola la 3FN: estrai una nuova **tabella** con `X` come **chiave primaria** e `Y`, lasciando `X` come **chiave esterna**).

### 1.5 Architettura del Database e File Multimediali

Un **Sistema di Gestione di Database (DBMS)** segue l'**architettura a 3 livelli (ANSI/SPARC)**:
- **Livello esterno:** mostra le viste personalizzate per ogni utente.
- **Livello logico globale:** descrive tutte le **tabelle** e le **colonne** del **database**.
- **Livello fisico:** gestisce i file su disco e gli **indici**.

Per le immagini e i file sul **Web**, salva il file sul disco del server (oppure su archiviazione cloud) e scrivi nel **database** solo il percorso testuale (`VARCHAR`).  
Questa scelta riduce la dimensione del **database**, velocizza i backup e sfrutta la cache del browser meglio del tipo binario `BLOB`.  

---

## 2. Structured Query Language (SQL) per MySQL 8+

Il linguaggio **SQL** si divide in 4 gruppi di comandi:
- **Data Definition Language (DDL):** definisce e modifica la struttura (`CREATE`, `ALTER`, `DROP`).
- **Data Manipulation Language (DML):** inserisce, modifica, cancella e legge i dati (`INSERT`, `UPDATE`, `DELETE`, e **Data Query Language (DQL)** `SELECT`). Usi il **DML** in modo **autonomo** da console SQL, oppure in modo **ospitato** dentro un linguaggio come **PHP**.
- **Data Control Language (DCL):** gestisce utenti, ruoli e permessi (`CREATE USER`, `CREATE ROLE`, `GRANT`, `REVOKE`).
- **Transaction Control Language (TCL):** gestisce le **transazioni** (`START TRANSACTION`, `COMMIT`, `ROLLBACK`).

#### Convenzioni di lettura per la sintassi SQL
- Scrivi le parole chiave SQL in **MAIUSCOLO**.
- Sostituisci ogni `<segnaposto>` con un nome oppure un valore reale.
- Le parti tra `[parentesi quadre]` sono **facoltative**.
- Le opzioni tra `{parentesi graffe}` separate da `|` indicano una scelta **obbligatoria**; tra `[parentesi quadre]` indicano una scelta **facoltativa**.

#### Database di esempio (`Negozio`)
Tutti gli esempi di questa sezione usano le stesse 5 **tabelle** autodescrittive:
- `Categorie(id_categoria, nome_categoria)`
- `Prodotti(id_prodotto, codice_sku, nome_prodotto, prezzo_unitario, giacenza, stato, data_inserimento, id_categoria)`
- `Clienti(id_cliente, nome, cognome, email, citta)`
- `Ordini(id_ordine, data_ordine, stato_ordine, totale_ordine, id_cliente)`
- `DettagliOrdine(id_ordine, id_prodotto, quantita, prezzo_vendita)`

### 2.1 Tipi di Dato

#### Numeri interi ed esatti
- `TINYINT [UNSIGNED]`: intero a 8 bit (da `-128` a `127`; con `UNSIGNED` da `0` a `255`).
- `SMALLINT [UNSIGNED]`: intero a 16 bit (da `-32.768` a `32.767`; con `UNSIGNED` da `0` a `65.535`).
- `MEDIUMINT [UNSIGNED]`: intero a 24 bit (da `-8.388.608` a `8.388.607`; con `UNSIGNED` da `0` a `16.777.215`).
- `INT [UNSIGNED]` oppure `INTEGER [UNSIGNED]`: intero a 32 bit (da `-2.147.483.648` a `2.147.483.647`; con `UNSIGNED` da `0` a `4.294.967.295`).
- `BIGINT [UNSIGNED]`: intero a 64 bit.
- `DECIMAL[(<cifre_totali>[, <cifre_decimali>])]` oppure `NUMERIC`: numero esatto con virgola fissa. Usalo sempre per i prezzi (per esempio `DECIMAL(8,2)`).

#### Numeri decimali approssimati
- `FLOAT`: numero in virgola mobile a 32 bit.
- `DOUBLE` oppure `REAL`: numero in virgola mobile a 64 bit.

#### Testi e file binari
- `CHAR(<lunghezza_fissa>)`: testo di lunghezza fissa da `0` a `255` caratteri.
- `VARCHAR(<lunghezza_massima>)`: testo di lunghezza variabile fino a `65.535` caratteri.
- `TEXT`, `MEDIUMTEXT`, `LONGTEXT`: testi lunghi.
- `BLOB`, `MEDIUMBLOB`, `LONGBLOB`: dati binari.

Racchiudi i testi tra apici singoli (per esempio `'Milano'`).  
Racchiudi tra backtick i nomi che contengono caratteri speciali come il trattino (per esempio `` `e-mail` ``).  

#### Date e orari
- `DATE`: data nel formato `YYYY-MM-DD` (da `1000-01-01` a `9999-12-31`).
- `DATETIME`: data e ora nel formato `YYYY-MM-DD HH:MM:SS`.
- `TIMESTAMP`: data e ora in fuso orario universale (UTC), dal `1970` al `2038`.
- `TIME[(<cifre_frazionarie>)]`: orario oppure durata (per esempio `TIME(3)` include i millisecondi).
- `YEAR`: anno a 4 cifre (da `1901` a `2155`).

#### Altri tipi
- `BOOLEAN` oppure `BOOL`: vale `0` per `FALSE` e `1` per `TRUE`.
- `ENUM('<valore1>', '<valore2>', ...)`: accetta 1 solo valore tra quelli elencati.
- `SET('<valore1>', '<valore2>', ...)`: accetta 0 oppure più valori tra quelli elencati.
- `JSON`: memorizza un documento **JSON** validato da MySQL.

---

### 2.2 Creazione e Modifica della Struttura (DDL)

#### Creare, selezionare ed eliminare un database
```sql
-- Sintassi
CREATE DATABASE [IF NOT EXISTS] <nome_database>
  [CHARACTER SET <set_caratteri>]
  [COLLATE <collation>];

USE <nome_database>;
DROP DATABASE [IF EXISTS] <nome_database>;

-- Esempio
CREATE DATABASE IF NOT EXISTS Negozio
  CHARACTER SET utf8mb4
  COLLATE utf8mb4_unicode_ci;
USE Negozio;
```

#### Creare una tabella e impostare i vincoli
```sql
-- Sintassi
CREATE TABLE [IF NOT EXISTS] <nome_tabella> (
    <nome_colonna> <tipo_dato> [NOT NULL] [UNIQUE] [AUTO_INCREMENT] [DEFAULT <valore_default>] [PRIMARY KEY] [CHECK (<condizione>)],
    ...
    [[CONSTRAINT <nome_chiave_primaria>] PRIMARY KEY (<colonna_pk1>[, <colonna_pk2>, ...]),]
    [[CONSTRAINT <nome_vincolo_unico>] UNIQUE (<colonna_u1>[, <colonna_u2>, ...]),]
    [[CONSTRAINT <nome_vincolo_check>] CHECK (<condizione_tupla>), ]
    [[CONSTRAINT <nome_chiave_esterna>] FOREIGN KEY (<colonna_fk1>[, ...])
        REFERENCES <tabella_padre>(<colonna_pk_padre1>[, ...])
        [ON DELETE {RESTRICT | NO ACTION | CASCADE | SET NULL | SET DEFAULT}]
        [ON UPDATE {RESTRICT | NO ACTION | CASCADE | SET NULL | SET DEFAULT}]]
);

-- Esempio
CREATE TABLE Prodotti (
    id_prodotto INT AUTO_INCREMENT PRIMARY KEY,
    codice_sku CHAR(10) NOT NULL UNIQUE,
    nome_prodotto VARCHAR(100) NOT NULL,
    prezzo_unitario DECIMAL(8,2) NOT NULL CHECK (prezzo_unitario > 0),
    giacenza INT NOT NULL DEFAULT 0 CHECK (giacenza >= 0),
    stato ENUM('disponibile', 'esaurito') NOT NULL DEFAULT 'disponibile',
    data_inserimento DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    id_categoria INT,
    CONSTRAINT fk_prodotti_categorie FOREIGN KEY (id_categoria)
        REFERENCES Categorie(id_categoria)
        ON DELETE SET NULL
        ON UPDATE CASCADE
);
```

Ricorda queste regole importanti sui vincoli:
- **`INSERT` con chiave esterna:** MySQL rifiuta l'inserimento se il valore della **chiave esterna** manca nella `<tabella_padre>`.
- **Azioni `ON DELETE` e `ON UPDATE`:** `RESTRICT` e `NO ACTION` bloccano l'operazione se esistono **righe** collegate. `CASCADE` propaga la modifica oppure l'eliminazione alle **righe** figlie. `SET NULL` imposta la **chiave esterna** a `NULL`. `SET DEFAULT` imposta il valore predefinito.
- **Vincolo `CHECK`:** MySQL 8.0.16 e versioni successive applicano attivamente ogni vincolo `CHECK`.
- **`AUTO_INCREMENT`:** genera in automatico il numero intero successivo quando ometti la **colonna** in `INSERT` (oppure passi `NULL`).

#### Modificare ed eliminare una tabella (`ALTER TABLE` e `DROP TABLE`)
```sql
-- Sintassi
ALTER TABLE <nome_tabella> ADD [COLUMN] <nome_colonna> <tipo_dato> [<vincoli>];
ALTER TABLE <nome_tabella> MODIFY [COLUMN] <nome_colonna> <nuovo_tipo> [<vincoli>];
ALTER TABLE <nome_tabella> RENAME COLUMN <vecchio_nome> TO <nuovo_nome>;             -- MySQL 8+
ALTER TABLE <nome_tabella> CHANGE [COLUMN] <vecchio_nome> <nuovo_nome> <tipo_dato>;  -- MySQL < 8
ALTER TABLE <nome_tabella> DROP [COLUMN] <nome_colonna>;
ALTER TABLE <nome_tabella> ADD [CONSTRAINT <nome_fk>] FOREIGN KEY (<colonna_fk>)
    REFERENCES <tabella_padre>(<colonna_pk>)
    [ON DELETE <azione>] [ON UPDATE <azione>];
ALTER TABLE <nome_tabella> DROP FOREIGN KEY <nome_fk>;
DROP TABLE [IF EXISTS] <nome_tabella>;

-- Esempio
ALTER TABLE Clienti ADD COLUMN telefono VARCHAR(20);
ALTER TABLE Clienti RENAME COLUMN email TO `e-mail`;
ALTER TABLE Ordini ADD CONSTRAINT fk_ordini_clienti
    FOREIGN KEY (id_cliente) REFERENCES Clienti(id_cliente)
    ON DELETE RESTRICT ON UPDATE CASCADE;
```

#### Creare ed eliminare un indice (`CREATE INDEX`)
```sql
-- Sintassi
CREATE [UNIQUE] INDEX <nome_indice>
ON <nome_tabella> (<colonna1> [ASC | DESC][, <colonna2> [ASC | DESC], ...]);

DROP INDEX <nome_indice> ON <nome_tabella>;

-- Esempio
CREATE INDEX idx_clienti_cognome ON Clienti (cognome ASC, nome ASC);
```
Un **indice** (struttura ad albero B-Tree) velocizza le ricerche `SELECT`, `WHERE`, `JOIN` e `ORDER BY`.  
Tuttavia occupa spazio su disco e rallenta leggermente `INSERT`, `UPDATE` e `DELETE`.  
MySQL crea gli **indici** in automatico su `PRIMARY KEY` e `UNIQUE`.  

#### Creare ed eliminare una vista (`CREATE VIEW`)
Una **vista** è una **tabella virtuale** che salva una interrogazione `SELECT` senza duplicare i dati su disco.  
Usi le **viste** per 3 scopi principali: semplificare interrogazioni complesse, limitare l'accesso a **colonne** oppure **righe** sensibili e mantenere l'indipendenza logica del **database**.  
Le **viste** che contengono `JOIN`, `GROUP BY`, `DISTINCT` oppure funzioni di aggregazione servono solo in lettura (non accettano `INSERT` oppure `UPDATE` diretti).  

```sql
-- Sintassi
CREATE [OR REPLACE] VIEW <nome_vista> AS
<query_select>;

DROP VIEW [IF EXISTS] <nome_vista>;

-- Esempio
CREATE OR REPLACE VIEW RiepilogoOrdiniClienti AS
SELECT c.cognome, c.nome, o.id_ordine, o.data_ordine, o.totale_ordine
FROM Clienti AS c
JOIN Ordini AS o ON c.id_cliente = o.id_cliente
WHERE o.stato_ordine = 'confermato';
```

#### Creare un trigger e una procedura (`CREATE TRIGGER` e `CREATE PROCEDURE`)
Un **trigger** esegue istruzioni SQL in automatico prima oppure dopo un comando `INSERT`, `UPDATE` oppure `DELETE`.  
Leggi i valori precedenti con `OLD.<nome_colonna>` e i nuovi valori con `NEW.<nome_colonna>`.  

```sql
-- Sintassi Trigger
DELIMITER //
CREATE TRIGGER <nome_trigger>
{BEFORE | AFTER} {INSERT | UPDATE | DELETE}
ON <nome_tabella>
FOR EACH ROW
BEGIN
    <istruzioni_sql> -- Usa OLD.<colonna>, NEW.<colonna> e CURRENT_USER()
END //

-- Sintassi Procedura (Stored Procedure)
CREATE PROCEDURE <nome_procedura> ([{IN | OUT | INOUT} <parametro> <tipo_dato>[, ...]])
BEGIN
    <istruzioni_sql>
END //
DELIMITER ;

CALL <nome_procedura> ([<argomento1>, ...]);

-- Esempio Trigger e Procedura
DELIMITER //
CREATE TRIGGER trg_log_stato_ordine
AFTER UPDATE ON Ordini
FOR EACH ROW
BEGIN
    IF NEW.stato_ordine <> OLD.stato_ordine THEN
        INSERT INTO LogOrdini (id_ordine, vecchio_stato, nuovo_stato, utente_db, data_ora)
        VALUES (NEW.id_ordine, OLD.stato_ordine, NEW.stato_ordine, CURRENT_USER(), NOW());
    END IF;
END //

CREATE PROCEDURE ContaOrdiniCliente (IN p_id_cliente INT, OUT p_totale_ordini INT)
BEGIN
    SELECT COUNT(*) INTO p_totale_ordini
    FROM Ordini
    WHERE id_cliente = p_id_cliente;
END //
DELIMITER ;

CALL ContaOrdiniCliente(10, @numero_ordini);
```

---

### 2.3 Inserire, Modificare ed Eliminare Dati (DML)

#### Inserire nuove righe (`INSERT`)
```sql
-- Sintassi
INSERT INTO <nome_tabella> [(<colonna1>[, <colonna2>, ...])]
VALUES (<valore1_a>[, <valore1_b>, ...])[, (<valore2_a>[, <valore2_b>, ...]), ...]
[ON DUPLICATE KEY UPDATE <colonna> = <espressione>[, ...]];

-- Esempio
INSERT INTO Clienti (nome, cognome, email, citta)
VALUES ('Mario', 'Rossi', 'mario.rossi@esempio.it', 'Catania'),
       ('Laura', 'Bianchi', 'laura.bianchi@esempio.it', 'Milano');

-- Esempio Upsert: aggiorna la giacenza se codice_sku esiste già
INSERT INTO Prodotti (codice_sku, nome_prodotto, prezzo_unitario, giacenza)
VALUES ('SKU-000100', 'Tastiera meccanica', 79.90, 15)
ON DUPLICATE KEY UPDATE giacenza = giacenza + VALUES(giacenza);
```
Puoi omettere l'elenco delle **colonne** quando fornisci i valori per tutte le **colonne** nell'ordine esatto della **tabella**.  
Puoi usare le parole chiave `NULL` e `DEFAULT` al posto di un valore.  

#### Modificare righe esistenti (`UPDATE`)
```sql
-- Sintassi
UPDATE <nome_tabella>
[JOIN <altra_tabella_o_subquery> ON <condizione_join>]
SET <colonna1> = <espressione1>[, <colonna2> = <espressione2>, ...]
[WHERE <condizione_filtro>];

-- Esempio semplice
UPDATE Prodotti
SET prezzo_unitario = prezzo_unitario * 1.10
WHERE id_categoria = 3;

-- Esempio con tabella derivata (aggiorna totale_ordine dalla somma dei dettagli)
UPDATE Ordini AS o
JOIN (
    SELECT id_ordine, SUM(quantita * prezzo_vendita) AS importo_calcolato
    FROM DettagliOrdine
    GROUP BY id_ordine
) AS calcoli ON o.id_ordine = calcoli.id_ordine
SET o.totale_ordine = calcoli.importo_calcolato
WHERE o.stato_ordine = 'aperto';
```

#### Eliminare righe (`DELETE`)
```sql
-- Sintassi
DELETE FROM <nome_tabella>
[WHERE <condizione_filtro>];

-- Esempio
DELETE FROM Ordini
WHERE stato_ordine = 'annullato' AND data_ordine < '2024-01-01';
```

---

### 2.4 Interrogare il Database (`SELECT`)

#### Ordine esatto delle clausole
Scrivi sempre le clausole di una `SELECT` in questo ordine preciso:
```sql
SELECT [DISTINCT] <colonna_o_espressione> [[AS] <alias_colonna>][, ...]
FROM <tabella_principale> [[AS] <alias_principale>]
[[INNER | LEFT [OUTER] | RIGHT [OUTER] | CROSS | NATURAL] JOIN <tabella_collegata> [[AS] <alias_collegata>]
    [ON <condizione_join> | USING (<colonna_comune>[, ...])]]
[WHERE <condizione_su_righe>]
[GROUP BY <colonna_raggruppamento1>[, <colonna_raggruppamento2>, ...]]
[HAVING <condizione_su_gruppi>]
[ORDER BY <colonna_ordinamento1> [ASC | DESC][, <colonna_ordinamento2> [ASC | DESC], ...]]
[LIMIT <numero_righe> [OFFSET <scostamento>]];
```

#### Collegare più tabelle (`JOIN`)
- **Prodotto cartesiano con `WHERE`:**
  ```sql
  SELECT Clienti.cognome, Ordini.data_ordine
  FROM Clienti, Ordini
  WHERE Clienti.id_cliente = Ordini.id_cliente;
  ```
- **`INNER JOIN ... ON`:** restituisce solo le **righe** presenti in entrambe le **tabelle** (la parola `INNER` è facoltativa).
  ```sql
  SELECT c.cognome, o.id_ordine, o.totale_ordine
  FROM Clienti AS c
  [INNER] JOIN Ordini AS o ON c.id_cliente = o.id_cliente;
  ```
- **`LEFT [OUTER] JOIN ... ON`:** restituisce tutte le **righe** della **tabella** a sinistra, più le corrispondenze di destra (`NULL` se mancano).
  - Usa `WHERE <chiave_destra> IS NULL` per trovare gli elementi senza corrispondenza (per esempio i clienti senza ordini):
    ```sql
    SELECT c.id_cliente, c.cognome
    FROM Clienti AS c
    LEFT JOIN Ordini AS o ON c.id_cliente = o.id_cliente
    WHERE o.id_ordine IS NULL;
    ```
  - Metti i filtri sulla **tabella** di destra dentro `ON` per mantenere i conteggi pari a `0`:
    ```sql
    SELECT c.id_cliente, c.cognome, COUNT(o.id_ordine) AS numero_ordini_2025
    FROM Clienti AS c
    LEFT JOIN Ordini AS o ON c.id_cliente = o.id_cliente AND YEAR(o.data_ordine) = 2025
    GROUP BY c.id_cliente, c.cognome;
    ```
- **`RIGHT [OUTER] JOIN ... ON`:** mantiene tutte le **righe** della **tabella** a destra.
- **`SELF JOIN`:** collega una **tabella** a sé stessa usando 2 alias diversi (per esempio `FROM Clienti AS cliente1 JOIN Clienti AS cliente2 ON cliente1.citta = cliente2.citta AND cliente1.id_cliente < cliente2.id_cliente`).
- **`JOIN ... USING (<colonna_comune>[, ...])`:** unisce 2 **tabelle** tramite **colonne** con lo stesso nome (per esempio `FROM Clienti JOIN Ordini USING (id_cliente)`).
- **`NATURAL JOIN`:** unisce 2 **tabelle** in automatico su tutte le **colonne** con lo stesso nome.

#### Filtrare le righe (`WHERE`)
- **Confronto:** `=`, `<>` oppure `!=`, `<`, `<=`, `>`, `>=`.
- **Operatori logici:** `AND`, `OR`, `NOT`.
- **Intervallo:** `<nome_colonna> [NOT] BETWEEN <estremo_inf> AND <estremo_sup>` include entrambi gli estremi (per esempio `prezzo_unitario BETWEEN 10.00 AND 50.00`).
- **Elenco di valori:** `<nome_colonna> [NOT] IN (<valore1>, <valore2>, ...)` oppure `<nome_colonna> [NOT] IN (<subquery>)` (per esempio `citta IN ('Catania', 'Palermo', 'Messina')`).
- **Ricerca testuale:** `<nome_colonna> [NOT] LIKE '<modello>'`. Il simbolo `%` sostituisce `0` oppure più caratteri; il simbolo `_` sostituisce esattamente `1` carattere (per esempio `cognome LIKE 'Ros%'`).
- **Valori nulli:** usa `IS NULL` oppure `IS NOT NULL`. Le funzioni di aggregazione ignorano i valori `NULL`.

#### Funzioni di aggregazione, `GROUP BY` e `HAVING`
- `COUNT(*)`: conta tutte le **righe** e restituisce `0` se il risultato è vuoto.
- `COUNT([DISTINCT] <nome_colonna>)`: conta i valori presenti (oppure distinti).
- `SUM([DISTINCT] <nome_colonna>)`: calcola la somma.
- `AVG([DISTINCT] <nome_colonna>)`: calcola la media.
- `MIN(<nome_colonna>)` e `MAX(<nome_colonna>)`: trovano il valore minimo e massimo.

Quando usi `GROUP BY`, scrivi nella `SELECT` solo le **colonne** del `GROUP BY` e le funzioni di aggregazione.  
Distingui bene `WHERE` da `HAVING`:
- **`WHERE`** filtra le singole **righe** *prima* del `GROUP BY` e accetta solo condizioni sulle **colonne** (senza funzioni di aggregazione).
- **`HAVING`** filtra i gruppi *dopo* il `GROUP BY` e accetta funzioni di aggregazione come `COUNT`, `SUM` e `AVG`.

```sql
SELECT c.citta, COUNT(o.id_ordine) AS totale_ordini, SUM(o.totale_ordine) AS fatturato_citta
FROM Clienti AS c
JOIN Ordini AS o ON c.id_cliente = o.id_cliente
GROUP BY c.citta
HAVING COUNT(o.id_ordine) > 5
ORDER BY fatturato_citta DESC;
```

#### Sottointerrogazioni (Subquery) e Unione di risultati
- **Subquery con valore singolo:**
  ```sql
  SELECT nome_prodotto, prezzo_unitario
  FROM Prodotti
  WHERE prezzo_unitario = (SELECT MAX(prezzo_unitario) FROM Prodotti);
  ```
- **Massimo di un'aggregazione (include eventuali pari merito):**
  ```sql
  SELECT id_categoria, COUNT(*) AS numero_prodotti
  FROM Prodotti
  GROUP BY id_categoria
  HAVING COUNT(*) >= ALL (
      SELECT COUNT(*) FROM Prodotti GROUP BY id_categoria
  );
  ```
- **Subquery correlata (prodotto più economico di ogni categoria):**
  ```sql
  SELECT p_esterno.id_categoria, p_esterno.nome_prodotto, p_esterno.prezzo_unitario
  FROM Prodotti AS p_esterno
  WHERE p_esterno.prezzo_unitario = (
      SELECT MIN(p_interno.prezzo_unitario)
      FROM Prodotti AS p_interno
      WHERE p_interno.id_categoria = p_esterno.id_categoria
  );
  ```
- **Tabella derivata dentro `FROM` (calcola la media dei conteggi):**
  ```sql
  SELECT AVG(conteggi.ordini_per_cliente) AS media_ordini_cliente
  FROM (
      SELECT id_cliente, COUNT(*) AS ordini_per_cliente
      FROM Ordini
      GROUP BY id_cliente
  ) AS conteggi;
  ```
- **Differenza tra `ANY`, `ALL` ed `EXISTS`:**
  - `ANY` e `ALL` confrontano un valore tramite un operatore (`=`, `>`, `<`, `>=`) con almeno 1 elemento (`ANY`) oppure con tutti gli elementi (`ALL`) della sottointerrogazione.
  - `EXISTS` è un test logico (vero/falso) che controlla se la sottointerrogazione correlata trova almeno 1 **riga**.
  ```sql
  -- Esempio ANY: prodotti più cari di almeno 1 prodotto della categoria 2
  SELECT nome_prodotto, prezzo_unitario
  FROM Prodotti
  WHERE prezzo_unitario > ANY (SELECT prezzo_unitario FROM Prodotti WHERE id_categoria = 2);

  -- Esempio EXISTS: clienti che hanno almeno 1 ordine superiore a 500 euro
  SELECT c.cognome, c.nome
  FROM Clienti AS c
  WHERE EXISTS (
      SELECT 1 FROM Ordini AS o WHERE o.id_cliente = c.id_cliente AND o.totale_ordine > 500
  );
  ```
- **Nota MySQL su `LIMIT` dentro `IN`:** in MySQL racchiudi una sottointerrogazione con `LIMIT` dentro una **tabella derivata** (per esempio `WHERE id_prodotto IN (SELECT id_prodotto FROM (SELECT id_prodotto FROM Prodotti ORDER BY prezzo_unitario DESC LIMIT 3) AS top3)`).
- **Unione di risultati:** `<query_select_1> UNION [ALL] <query_select_2>`. `UNION` rimuove i duplicati; `UNION ALL` li mantiene tutti.

#### Funzioni per condizioni, testi, numeri e date
- **Valori nulli e scelte:**
  - `COALESCE(<espressione1>, <espressione2>[, ...])` e `IFNULL(<espressione>, <valore_alternativo>)`: restituiscono il primo valore diverso da `NULL` (per esempio `COALESCE(SUM(totale_ordine), 0)`).
  - `CASE WHEN <condizione1> THEN <risultato1> [WHEN <condizione2> THEN <risultato2> ...] [ELSE <risultato_default>] END`
  - **Conteggio condizionale e percentuale:** `ROUND(SUM(CASE WHEN stato_ordine = 'confermato' THEN 1 ELSE 0 END) * 100.0 / COUNT(*), 2)`.
- **Testi e numeri:**
  - `CONCAT(<stringa1>, <stringa2>[, ...])`, `UPPER(<stringa>)`, `LOWER(<stringa>)`, `LENGTH(<stringa>)`.
  - `ROUND(<numero>[, <cifre_decimali>])`, `GREATEST(<val1>, <val2>[, ...])`, `LEAST(<val1>, <val2>[, ...])`.
- **Date e orari:**
  - `CURDATE()` oppure `CURRENT_DATE()`, `CURRENT_TIME()`, `NOW()` oppure `CURRENT_TIMESTAMP`.
  - `DATE(<data_ora>)`, `TIME(<data_ora>)`, `YEAR(<data>)`, `MONTH(<data>)`, `DAY(<data>)`.
  - `EXTRACT({YEAR | MONTH | DAY | HOUR | MINUTE | SECOND} FROM <data_ora>)`.
  - `DATEDIFF(<data_fine>, <data_inizio>)` calcola la differenza in giorni.
  - `TIMESTAMPDIFF({SECOND | MINUTE | HOUR | DAY | MONTH | YEAR}, <data_inizio>, <data_fine>)` calcola la differenza nell'unità scelta.
  - `DATE_ADD(<data>, INTERVAL <numero> {DAY | MONTH | YEAR})` e `DATE_SUB(<data>, INTERVAL <numero> {DAY | MONTH | YEAR})`.

---

### 2.5 Transazioni, Concorrenza (ACID) e Permessi (DCL)

#### Transazioni e proprietà ACID
Una **transazione** raggruppa più operazioni SQL in 1 sola unità indivisibile.  
Garantisce 4 proprietà (**ACID**): **Atomicità**, **Consistenza**, **Isolamento** e **Durabilità**.  

```sql
-- Sintassi
START TRANSACTION;
-- Scrivi qui le operazioni SQL (per esempio SELECT ... FOR UPDATE, UPDATE, INSERT)
{COMMIT | ROLLBACK};

-- Esempio: blocca la riga del prodotto per evitare vendite doppie simultanee
START TRANSACTION;
SELECT giacenza FROM Prodotti WHERE id_prodotto = 12 FOR UPDATE;
UPDATE Prodotti SET giacenza = giacenza - 1 WHERE id_prodotto = 12 AND giacenza >= 1;
COMMIT;
```
- **Anomalie di concorrenza:** *Lost Update* (aggiornamento perso), *Dirty Read* (lettura sporca), *Non-Repeatable Read* (lettura incoerente), *Phantom Read* (righe fantasma) e *Deadlock* (blocco reciproco).
- **Livelli di isolamento (dal meno al più restrittivo):** `READ UNCOMMITTED` (nessuna protezione), `READ COMMITTED` (evita *Dirty Read*), `REPEATABLE READ` (valore predefinito in MySQL; evita anche *Non-Repeatable Read*), `SERIALIZABLE` (evita tutte le anomalie, incluse *Phantom Read*).
- **Controllo accessi concorrenti e deadlock:** protocollo *Two-Phase Locking (2PL)* con blocchi condivisi (`S`, lettura) ed esclusivi (`X`, scrittura tramite `SELECT ... FOR UPDATE`) e *Multi-Version Concurrency Control (MVCC)*. Il DBMS risolve un *deadlock* tramite timeout oppure annullando (`ROLLBACK`) 1 delle transazioni coinvolte.

#### Utenti, ruoli e permessi (DCL)
Applica sempre il **principio del minimo privilegio**: assegna a ogni utente solo i permessi strettamente necessari.  
Per nascondere **colonne** sensibili oppure filtrare **righe**, crea prima una **vista** (`CREATE VIEW`) e concedi `GRANT SELECT` solo sulla **vista**.  

```sql
-- Sintassi
CREATE USER [IF NOT EXISTS] '<nome_utente>'@'<host_o_ip>' IDENTIFIED BY '<password>';
CREATE ROLE [IF NOT EXISTS] '<nome_ruolo>';
GRANT {<privilegio1>[, <privilegio2>, ...] | ALL PRIVILEGES} ON <nome_database>.{<nome_tabella> | *} TO {'<nome_utente>'@'<host_o_ip>' | '<nome_ruolo>'};
GRANT '<nome_ruolo>' TO '<nome_utente>'@'<host_o_ip>';
REVOKE {<privilegio1>[, ...] | ALL PRIVILEGES} ON <nome_database>.{<nome_tabella> | *} FROM {'<nome_utente>'@'<host_o_ip>' | '<nome_ruolo>'};
[FLUSH PRIVILEGES;]

-- Esempio
CREATE USER IF NOT EXISTS 'operatore_ordini'@'192.168.6.6' IDENTIFIED BY 'PasswordSicura1!';
CREATE ROLE IF NOT EXISTS 'lettore_catalogo';
GRANT SELECT ON Negozio.Prodotti TO 'lettore_catalogo';
GRANT 'lettore_catalogo' TO 'operatore_ordini'@'192.168.6.6';
GRANT SELECT, INSERT, UPDATE ON Negozio.Ordini TO 'operatore_ordini'@'192.168.6.6';
REVOKE UPDATE ON Negozio.Ordini FROM 'operatore_ordini'@'192.168.6.6';
FLUSH PRIVILEGES;
```

---

## 3. HyperText Markup Language (HTML5) e Cascading Style Sheets (CSS3)

### 3.1 Struttura e Tag Principali

Usa questi **tag HTML5** per costruire la struttura di ogni pagina Web.  

| Tag | Funzione | Esempio oppure nota |
| --- | --- | --- |
| `<!DOCTYPE html>` | Dichiara il documento HTML5 | Scrivilo nella prima riga, fuori da `<html>` |
| `<html>...</html>` | Racchiude l'intera pagina | `<html lang="it">` |
| `<head>...</head>` | Contiene metadati e risorse | Inserisci qui `<title>`, `<meta>`, `<link>`, `<style>`, `<script>` |
| `<meta charset="UTF-8">` | Imposta la codifica dei caratteri | Inseriscilo dentro `<head>` |
| `<meta name="viewport" content="width=device-width, initial-scale=1.0">` | Adatta la pagina a smartphone e tablet | Indispensabile per il design adattivo (*responsive*) |
| `<link rel="stylesheet" href="stile.css">` | Collega un foglio di stile CSS esterno | Inseriscilo dentro `<head>` |
| `<body>...</body>` | Contiene la parte visibile della pagina | Inserisci qui titoli, testi, tabelle e moduli |
| `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, `<footer>` | Tag semantici di struttura | Organizzano le sezioni principali della pagina |
| `<div>`, `<span>` | Contenitori generici | `div` va a capo; `span` resta sulla stessa riga. Usali con `class` e `id` |
| `<h1>` fino a `<h6>`, `<p>`, `<br>`, `<hr>` | Titoli, paragrafi, a capo, linea | `<h1>` indica il titolo principale |
| `<em>`, `<strong>`, `<small>`, `<sub>`, `<sup>` | Stile del testo | Corsivo, grassetto, piccolo, pedice, apice |
| `<a href="url">testo</a>` | Collegamento ipertestuale | Supporta `mailto:info@esempio.it` e `target="_blank"` |
| `<img src="foto.jpg" alt="descrizione" width="120" height="60" usemap="#mappa">` | Immagine (anche collegata a mappa) | Scrivi sempre `alt` per l'accessibilità; usa `usemap` per collegare una `<map>` |
| `<video controls><source src="video.mp4" type="video/mp4"><track src="sub.vtt" kind="subtitles" srclang="it"></video>` | Video con sottotitoli | Tag multimediale HTML5 |
| `<map name="mappa"><area shape="rect" coords="..." href="..."></map>` | Immagine con aree cliccabili | In alternativa usa una grafica vettoriale `<svg>` con `<path>` |

### 3.2 Liste e Tabelle

- **Liste:** usa `<ul>` per una lista puntata, `<ol>` per una lista numerata e `<li>` per ogni voce.
- **Tabelle:** usa `<table>`, `<caption>` (titolo), `<thead>`, `<tbody>`, `<tr>` (riga), `<th>` (intestazione) e `<td>` (dato).

```html
<table>
  <caption>Elenco Clienti</caption>
  <tr><th>Nome</th><th>Cognome</th></tr>
  <tr><td>Mario</td><td>Rossi</td></tr>
</table>
```

### 3.3 Moduli (Form) HTML5

Usa il tag `<form>` per inviare dati al server.  
Scegli `method="GET"` per ricerche e filtri visibili nell'indirizzo Web.  
Scegli `method="POST"` per login, inserimenti e modifiche.  
Aggiungi `enctype="multipart/form-data"` ogni volta che il modulo include `<input type="file">`.  

```html
<form action="elabora.php" method="POST" enctype="multipart/form-data">
  <fieldset>
    <legend>Dati Cliente</legend>
    <label for="nome">Nome:</label>
    <input type="text" id="nome" name="nome" placeholder="Scrivi il nome" maxlength="50" required>

    <input type="password" name="password" required>
    <input type="email" name="email">
    <input type="number" name="eta" min="1" max="120">
    <input type="date" name="data_nascita">
    <input type="time" name="ora">
    <input type="hidden" name="id_cliente" value="42">
    <input type="file" name="allegato">

    <input type="radio" name="sesso" value="M"> M
    <input type="radio" name="sesso" value="F"> F

    <input type="checkbox" name="mezzi[]" value="auto"> Auto
    <input type="checkbox" name="mezzi[]" value="bici"> Bici

    <select name="id_categoria">
      <option value="1">Informatica</option>
    </select>
    <select name="etichette[]" multiple>
      <option value="offerta">Offerta</option>
    </select>

    <textarea name="note" rows="4" cols="40" maxlength="160"></textarea>

    <button type="submit">Invia</button>
    <input type="submit" value="Invia">
    <input type="reset" value="Pulisci">
  </fieldset>
</form>
```
Altri valori utili per l'attributo `type` sono: `button`, `color`, `datetime-local`, `image`, `month`, `range`, `search`, `tel`, `url` e `week`.  

### 3.4 Stile e Design Adattivo (CSS3)

Per rendere una pagina leggibile su desktop, tablet e smartphone applica i 4 principi del **Responsive Web Design** (approccio *mobile-first*):
- Usa il tag `<meta name="viewport">` in `<head>`.
- Imposta **griglie fluide** con **Flexbox** (`display: flex`) oppure **CSS Grid** (`display: grid`) e unità relative (`%`, `rem`, `vw`).
- Rendi le immagini flessibili con `max-width: 100%; height: auto;`.
- Adatta colonne e spaziature con le **Media Query** (`@media`).

```css
/* Selettori: nome tag, .classe, #identificatore */
body { font-family: Verdana, Arial, sans-serif; margin: 0; }
img { max-width: 100%; height: auto; }
.layout { display: flex; gap: 16px; max-width: 1000px; margin: auto; }
.menu { flex: 1; }
.contenuto { flex: 3; }

/* Media Query per schermi piccoli e tablet */
@media (max-width: 768px) {
  .layout { flex-direction: column; padding: 8px; }
}
```

---

## 4. PHP 8+: Sintassi, Oggetti, Database, Sicurezza e Scambio Dati

### 4.1 Variabili, Operatori, Testi e Array

| Concetto | Sintassi ed esempio | Regola pratica |
| --- | --- | --- |
| **Variabile** | `$prezzo = 15; $citta = "Catania";` | Inizia sempre con `$` e cambia tipo in automatico |
| **Operatori aritmetici** | `+`, `-`, `*`, `/`, `%`, `**`, `intdiv($a, $b)` | `/` produce un decimale se serve; `intdiv` calcola il quoziente intero |
| **Confronto** | `==`, `===`, `!=`, `<>`, `!==`, `<`, `<=`, `>`, `>=` | `===` e `!==` confrontano sia il valore sia il tipo |
| **Logici e ternario** | `&&`, `\|\|`, `!`, `$condizione ? $vero : $falso` | Valutano solo le espressioni necessarie |
| **Valore predefinito** | `$citta = $_POST['citta'] ?? '';` | Usa il valore a destra quando manca la chiave |
| **Testi (stringhe)** | `"Ciao $nome"` oppure `'Ciao ' . $nome` | Le doppie virgolette leggono le variabili; il punto `.` unisce 2 testi |
| **Array numerico** | `$numeri = [10, 20]; $numeri[0] = 5; $numeri[] = 30;` | Il primo elemento ha indice `0` |
| **Array associativo** | `$cliente = ['nome' => 'Mario', 'eta' => 25];` | Usa chiavi testuali al posto dei numeri |
| **Stampa HTML** | `echo "<h1>$titolo</h1>";` oppure `<?= htmlspecialchars($testo) ?>` | Usa sempre `htmlspecialchars($s, ENT_QUOTES, 'UTF-8')` contro attacchi **XSS** |
| **Funzioni utili** | `isset()`, `empty()`, `trim()`, `intval()`, `floatval()`, `number_format($n, 2, ',', '.')`, `urlencode()`, `http_build_query()`, `count()`, `explode(',', $testo)`, `implode(',', $lista)`, `file($percorso)`, `unlink($percorso)`, `filter_input(INPUT_POST, 'id', FILTER_VALIDATE_INT)` | Validazione, pulizia spazi, numeri, URL, CSV e file |
| **Inclusione file** | `require_once 'config.php';` oppure `include 'intestazione.php';` | `require_once` blocca lo script se il file manca |

### 4.2 Decisioni, Cicli, Funzioni e Programmazione a Oggetti (OOP)

```php
// Selezione
if ($totale > 100) {
    // istruzioni
} elseif ($totale === 100) {
    // istruzioni
} else {
    // istruzioni
}

// Cicli
while ($condizione) { /* istruzioni */ }
for ($i = 0; $i < $numero_elementi; $i++) { /* istruzioni */ }
foreach ($elenco as $elemento) { /* istruzioni */ }
foreach ($elenco as $chiave => $valore) { /* istruzioni */ }

// Funzioni
function calcolaSomma(int $valore1, int $valore2 = 0): int {
    return $valore1 + $valore2;
}

// Programmazione a Oggetti (Classi, Incapsulamento, Ereditarietà)
class Cliente {
    private string $nome;
    public function __construct(string $nome) {
        $this->nome = $nome;
    }
    public function getNome(): string {
        return $this->nome;
    }
}
class ClienteVip extends Cliente { /* metodi aggiuntivi */ }
$cliente = new Cliente("Anna");
```

### 4.3 Dati dal Client, Cookie, Sessioni, Web Storage e Token JWT

Il protocollo **HTTP** è senza stato (*stateless*), cioè dimentica ogni richiesta dopo aver risposto.  
Usa questi strumenti per passare e conservare i dati dell'utente tra una pagina e l'altra:  

| Strumento | Sintassi PHP oppure JavaScript | Quando usarlo |
| --- | --- | --- |
| **Parametri `GET`** | `$_GET['id_prodotto']` | Viaggiano nell'URL (*query string*): visibili, con limite di lunghezza, ideali per ricerche e link condivisibili |
| **Dati `POST` e campo nascosto** | `$_POST['username']`, `$_SERVER['REQUEST_METHOD'] === 'POST'`, `<input type="hidden">` | Viaggiano nel corpo (*body*) HTTP (`application/x-www-form-urlencoded`): ideali per login, inserimenti e modifiche |
| **Caricamento file** | `$_FILES['allegato']['error'] === UPLOAD_ERR_OK`, `move_uploaded_file($_FILES['allegato']['tmp_name'], $destinazione)` | Usa `POST` con `enctype="multipart/form-data"` per immagini e file CSV |
| **Cookie HTTP** | `setcookie('tema', 'scuro', ['expires' => time()+3600, 'httponly' => true, 'secure' => true, 'samesite' => 'Lax']);` e `$_COOKIE['tema']` | Il browser invia l'intestazione `Cookie` in automatico a ogni richiesta (massimo circa 4 KB) |
| **Sessioni server** | `session_start(); $_SESSION['id_cliente'] = $id; $_SESSION['ruolo'] = 'admin';` | I dati restano sul server; nel browser viaggia solo il cookie identificativo `PHPSESSID` |
| **Sicurezza sessione** | `session_regenerate_id(true);` al login; `session_unset(); session_destroy();` al logout | Protegge dal furto di sessione |
| **Web Storage (JS)** | `localStorage.setItem('chiave', 'valore')` (persistente) oppure `sessionStorage.setItem('chiave', 'valore')` (solo scheda corrente) | Dati lato browser (circa 5 MB, restano sul client) |
| **Token JWT** | Intestazione HTTP `Authorization: Bearer <header.payload.signature>` | Autenticazione per applicazioni API REST |
| **Redirect, Stato, Mail** | `header('Location: login.php'); exit();` oppure `http_response_code(403);` oppure `mail($a, $oggetto, $testo, $intestazioni);` | Cambio pagina (prima di ogni stampa HTML), errori HTTP ed email |

Ricorda la differenza principale nel trasferimento dati tra client e server:
- Le chiamate **sincrone** (`<form>` con `GET` oppure `POST`) ricaricano l'intera pagina HTML.
- Le chiamate **asincrone** (`AJAX` / `fetch` con JSON) scambiano dati in background e aggiornano solo una parte della pagina.

### 4.4 Collegare PHP al Database: MySQLi e PDO

Usa sempre **MySQLi** oppure **PHP Data Objects (PDO)** con **Prepared Statements** per bloccare gli attacchi di **SQL Injection**.  
Le vecchie funzioni `mysql_*` appartengono a PHP 5 e mancano in PHP 7 e PHP 8.  

#### MySQLi – Stile Procedurale
```php
$conn = mysqli_connect($host, $utente, $password, $database);
if (!$conn) { die("Errore connessione: " . mysqli_connect_error()); }
mysqli_set_charset($conn, "utf8mb4");

// Interrogazione sicura con Prepared Statement
$stmt = mysqli_prepare($conn, "SELECT id_cliente, cognome FROM Clienti WHERE citta = ?");
mysqli_stmt_bind_param($stmt, "s", $citta); // i=intero, d=decimale, s=testo, b=binario
mysqli_stmt_execute($stmt);
$risultato = mysqli_stmt_get_result($stmt);

while ($riga = mysqli_fetch_assoc($risultato)) {
    echo htmlspecialchars($riga['cognome']);
}

$ultimo_id = mysqli_insert_id($conn); // legge l'ID dopo una INSERT AUTO_INCREMENT
mysqli_stmt_close($stmt);
mysqli_close($conn);
```
Per una interrogazione fissa priva di input dell'utente, puoi usare `$risultato = mysqli_query($conn, $sql);`, `mysqli_num_rows($risultato)` e `mysqli_fetch_array($risultato, MYSQLI_ASSOC | MYSQLI_NUM)`.  

#### MySQLi – Stile Orientato agli Oggetti (OO)
```php
$conn = new mysqli($host, $utente, $password, $database);
if ($conn->connect_error) { die("Errore: " . $conn->connect_error); }
$conn->set_charset("utf8mb4");

// Interrogazione fissa priva di input utente
$ris0 = $conn->query("SELECT id_cliente, cognome FROM Clienti");
$numero_righe = $ris0->num_rows;

// Interrogazione sicura con Prepared Statement
$stmt = $conn->prepare("SELECT id_prodotto, nome_prodotto FROM Prodotti WHERE id_categoria = ? AND prezzo_unitario <= ?");
$stmt->bind_param("id", $id_categoria, $prezzo_max);
$stmt->execute();
$risultato = $stmt->get_result();

while ($riga = $risultato->fetch_assoc()) {
    echo "<tr><td>" . htmlspecialchars($riga['nome_prodotto']) . "</td></tr>";
}
$ultimo_id = $conn->insert_id;

// Transazione in MySQLi OO
$conn->begin_transaction();
try {
    // esegui qui le query
    $conn->commit();
} catch (Exception $errore) {
    $conn->rollback();
}
$conn->close();
```

#### PHP Data Objects (PDO – compatibile con più DBMS)
```php
$pdo = new PDO("mysql:host=$host;dbname=$database;charset=utf8mb4", $utente, $password, [
    PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION,
    PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC
]);

$stmt = $pdo->prepare("SELECT id_cliente, cognome FROM Clienti WHERE citta = :citta");
$stmt->execute([':citta' => $citta]);
$righe = $stmt->fetchAll(); // oppure while ($riga = $stmt->fetch()) { ... }

$ultimo_id = $pdo->lastInsertId();

// Transazione in PDO
$pdo->beginTransaction();
try {
    // esegui qui le query
    $pdo->commit();
} catch (Exception $errore) {
    $pdo->rollBack();
}
```

### 4.5 Sicurezza Web, Autenticazione e Autenticazione a 2 Fattori (2FA)

Applica sempre queste 4 difese fondamentali:
- Usa **HTTPS (TLS)** per cifrare credenziali e dati durante la trasmissione.
- Usa **Prepared Statements** per bloccare la **SQL Injection**.
- Usa `htmlspecialchars()` per bloccare il **Cross-Site Scripting (XSS)**.
- Usa il **controllo accessi basato sui ruoli (RBAC)** e registra le modifiche importanti in una **tabella** di log.

```php
// Registrazione: trasforma la password in un hash sicuro
$password_hash = password_hash($password_chiaro, PASSWORD_DEFAULT);

// Login: verifica la password inserita
if (password_verify($password_inserita, $riga['password_hash'])) {
    session_regenerate_id(true);
    $_SESSION['id_cliente'] = $riga['id_cliente'];
    $_SESSION['ruolo'] = $riga['ruolo'];
}

// Protezione di una pagina riservata all'amministratore
session_start();
if (!isset($_SESSION['id_cliente']) || $_SESSION['ruolo'] !== 'admin') {
    header('Location: login.php');
    exit();
}
```

#### Autenticazione a 2 Fattori (2FA)
Aggiungi queste **colonne** alla **tabella** `Utenti`: `twofa_enabled BOOLEAN DEFAULT 0`, `twofa_secret VARCHAR(64)`, `otp_hash VARCHAR(255)` e `otp_scadenza DATETIME`.  
Segui questi 3 passi lato server:
- Verifica username e password, poi salva uno stato temporaneo in `$_SESSION['attesa_2fa']`.
- Genera un codice monouso **One-Time Password (OTP)** con `random_int(100000, 999999)` e scadenza (salvato come hash nel **database**), oppure verifica un codice **Time-based OTP (TOTP)** generato da un'app Authenticator.
- Dopo la verifica corretta, invalida subito il codice **OTP** nel **database**, rimuovi `$_SESSION['attesa_2fa']`, esegui `session_regenerate_id(true)` e attiva la sessione definitiva.

### 4.6 Scambio Dati: JSON, XML, REST e Chiamate Asincrone (Fetch)

#### JavaScript Object Notation (JSON) ed Endpoint PHP
```json
{"id_prodotto": 42, "nome_prodotto": "Mouse wireless", "prezzi": [19.90, 24.90]}
```
```php
header('Content-Type: application/json; charset=utf-8');
echo json_encode($dati); // trasforma un array PHP in testo JSON

// Legge dati JSON ricevuti dal client (per esempio in una chiamata POST oppure PUT)
$input = json_decode(file_get_contents('php://input'), true);
```
Nelle interfacce **REST** ogni verbo **HTTP** svolge 1 compito preciso: `GET` legge, `POST` crea, `PUT` oppure `PATCH` aggiorna e `DELETE` elimina.  

#### Chiamata asincrona dal browser (`fetch`) e aggiornamento in tempo reale
```javascript
// Lettura GET in formato JSON
fetch('api_ordini.php?citta=Catania')
  .then(risposta => risposta.json())
  .then(dati => { /* aggiorna la pagina con i dati JSON */ });

// Lettura GET in formato HTML e aggiornamento diretto del DOM
fetch('tabella_ordini.php?citta=Catania')
  .then(risposta => risposta.text())
  .then(html => { document.getElementById('risultati').innerHTML = html; });

// Invio POST in formato JSON (JSON.stringify trasforma un oggetto in testo; JSON.parse fa il contrario)
fetch('api_ordini.php', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ id_prodotto: 42, quantita: 2 })
}).then(risposta => risposta.json()).then(dati => { /* gestisci la risposta */ });

// Aggiornamento periodico ogni 5 secondi; alternative in tempo reale: WebSocket oppure Server-Sent Events (SSE)
setInterval(() => fetch('stato_live.php').then(r => r.json()).then(aggiornaVista), 5000);
```

#### eXtensible Markup Language (XML)
```xml
<?xml version="1.0" encoding="UTF-8"?>
<catalogo>
  <prodotto id="42">
    <nome>Mouse wireless</nome>
  </prodotto>
</catalogo>
```
Scegli **JSON** quando vuoi file leggeri e veloci per JavaScript e API REST (`application/json`).  
Scegli **XML** quando hai bisogno di schemi di validazione rigorosi (XSD oppure DTD), attributi nei tag e trasformazioni XSLT (`application/xml`).  

---

## 5. Architettura Hardware e Software, Automazione e Componenti Client

### 5.1 Architettura Web a 3 Livelli e Risorse Hardware e Software

Un'applicazione Web moderna usa una **architettura a 3 livelli**:
- **Livello presentazione (Client):** il browser mostra le pagine HTML5, CSS3 e JavaScript.
- **Livello applicativo (Server Web):** esegue il codice PHP, controlla i permessi per ruolo (**RBAC**) e separa le pagine pubbliche dalle aree riservate.
- **Livello dati (Server Database):** memorizza e protegge le tabelle con il **DBMS**.

Quando descrivi le **risorse tecnologiche** del progetto, elenca sempre 2 parti:
- **Risorse hardware:** server con processore multi-core, memoria RAM adeguata per server Web e database, dischi veloci SSD oppure NVMe in configurazione **RAID** per la ridondanza, archiviazione separata (Object Storage) per foto e video, gruppo di continuità (**UPS**) e backup automatici giornalieri.
- **Risorse software:** sistema operativo Linux, server Web Apache oppure Nginx, interprete **PHP 8+**, database **MySQL 8+** (stack **LAMP** oppure **LEMP**), certificato **HTTPS (TLS 1.3)** e formato CSV oppure JSON per esportare i dati.

### 5.2 Relazione Tecnica per il Committente e Fruizione Mobile

Quando scrivi una **relazione tecnica** per il committente, organizza il documento in 6 punti ordinati:
- Obiettivi del progetto e profili degli utenti.
- Architettura del sistema e risorse hardware e software scelte.
- Struttura del database e delle pagine Web principali.
- Interfacce **API REST** ed eventuali servizi esterni (pagamenti tramite **Payment Gateway** oppure accesso con **OAuth 2.0 / OpenID Connect**).
- Sicurezza, privacy e piano di backup.
- Piano di manutenzione e scalabilità (per esempio passaggio al cloud).

Per i dispositivi mobili puoi confrontare 3 soluzioni:
- **Web App responsive:** 1 solo sito adattivo con CSS3, accessibile da qualsiasi browser senza installazione.
- **Progressive Web App (PWA) oppure App ibrida:** usa tecnologie Web con accesso a funzioni del dispositivo.
- **App nativa:** sviluppata separatamente per Android e iOS, offre prestazioni massime ma costi più alti.

### 5.3 Automazione Periodica (`cron`) e Invio Email (SMTP)

Usa un'attività pianificata (**cron** su Linux oppure **Utilità di pianificazione** su Windows) per eseguire script PHP in automatico a orari fissi (per esempio ogni giorno alle ore 02:00).  
Questo approccio serve per 3 compiti ricorrenti:
- Inviare newsletter, promemoria oppure report periodici agli utenti.
- Interrogare ogni giorno API REST esterne tramite **PHP cURL** per salvare serie storiche nel database.
- Eliminare dati temporanei scaduti (per esempio codici OTP scaduti).

Per inviare email affidabili in produzione, usa un server **SMTP** autenticato con cifratura TLS (per esempio tramite la libreria **PHPMailer**) invece della funzione base `mail()`.  

### 5.4 Mappe Interattive, Grafici Client-Side e Aggiornamento Live

- **Mappa vettoriale SVG cliccabile:** assegna un attributo `data-regione` a ogni `<path>` dell'immagine `<svg>`. Al clic, JavaScript legge `data-regione`, chiama `fetch('apiari.php?regione=...')` e aggiorna un `<div id="risultati">`.
- **Mappe geografiche con coordinate:** salva latitudine e longitudine in colonne `DECIMAL(9,6)`. Usa una libreria come **Leaflet.js** con **OpenStreetMap** (oppure Google Maps) per mostrare i marker letti in formato **JSON** oppure **GeoJSON**. Puoi leggere la posizione dell'utente nel browser con `navigator.geolocation`.
- **Grafici statistici nel browser:** inserisci un elemento `<canvas id="grafico"></canvas>` nella pagina HTML e usa una libreria come **Chart.js** alimentata dai dati JSON restituiti da uno script PHP.
- **Dati in tempo reale e sicurezza API:** proteggi gli endpoint REST di invio dati da sistemi esterni (per esempio moduli AI) con una chiave **API Key** (`X-API-Key`) oppure un token **JWT** (`Authorization: Bearer`). Per aggiornare una pagina live scegli tra **polling periodico** (`setInterval` + `fetch`), **Server-Sent Events (SSE)** (solo dal server al client) oppure **WebSocket** (comunicazione bidirezionale continua).

