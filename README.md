-- =====================================================================
--  SISTEMA DI GESTIONE DELLE SPESE PERSONALI E DEL BUDGET
--  File    : sql/database.sql
--  Dialetto: SQLite 3 (versione 3.24 o successiva)
--
--  Contenuto
--    0) Pulizia              (DROP ... IF EXISTS)
--    1) Creazione database   (CREATE TABLE, indici, viste dei report)
--    2) Dati di esempio      (INSERT)
--    3) Prove dei vincoli    (istruzioni che DEVONO fallire, in commento)
--
--  Uso da riga di comando (facoltativo: il programma esegue questo
--  script da solo al primo avvio, quando il database e' vuoto):
--      sqlite3 spese.db < sql/database.sql
--
--  ATTENZIONE: lo script cancella e ricrea le tabelle.
-- =====================================================================

-- In SQLite le chiavi esterne sono SPENTE di default: vanno accese
-- su ogni connessione (il programma lo fa all'avvio).
PRAGMA foreign_keys = ON;


-- ---------------------------------------------------------------------
-- 0) PULIZIA  (prima le viste, poi le tabelle "figlie", poi la "madre")
-- ---------------------------------------------------------------------
DROP VIEW  IF EXISTS v_elenco_spese;
DROP VIEW  IF EXISTS v_spese_vs_budget;
DROP VIEW  IF EXISTS v_spese_mensili;
DROP VIEW  IF EXISTS v_totale_per_categoria;
DROP TABLE IF EXISTS budget;
DROP TABLE IF EXISTS spesa;
DROP TABLE IF EXISTS categoria;


-- ---------------------------------------------------------------------
-- 1) CREAZIONE DELLE TABELLE
-- ---------------------------------------------------------------------

-- CATEGORIA: ogni categoria di spesa esiste una sola volta.
CREATE TABLE categoria (
    id_categoria  INTEGER NOT NULL,
    nome          TEXT    NOT NULL COLLATE NOCASE,   -- 'Casa' e 'casa' sono la stessa categoria

    CONSTRAINT pk_categoria       PRIMARY KEY (id_categoria),
    CONSTRAINT uq_categoria_nome  UNIQUE (nome),
    CONSTRAINT ck_categoria_nome  CHECK (length(trim(nome)) > 0)
);

-- SPESA: una riga per ogni spesa registrata.
CREATE TABLE spesa (
    id_spesa      INTEGER NOT NULL,
    data          TEXT    NOT NULL,                  -- formato ISO 'YYYY-MM-DD'
    importo       REAL    NOT NULL,                  -- in euro
    descrizione   TEXT,                              -- facoltativa: puo' essere NULL
    id_categoria  INTEGER NOT NULL,

    CONSTRAINT pk_spesa           PRIMARY KEY (id_spesa),
    CONSTRAINT ck_spesa_importo   CHECK (importo > 0),
    CONSTRAINT ck_spesa_data      CHECK (data GLOB '[0-9][0-9][0-9][0-9]-[0-9][0-9]-[0-9][0-9]'
                                         AND date(data) IS NOT NULL
                                         AND date(data) = data),     -- rifiuta es. 2025-02-30
    CONSTRAINT fk_spesa_categoria FOREIGN KEY (id_categoria)
        REFERENCES categoria (id_categoria)
        ON UPDATE CASCADE
        ON DELETE RESTRICT                           -- non si cancella una categoria usata
);

-- BUDGET: limite di spesa per una categoria in un dato mese.
CREATE TABLE budget (
    id_budget     INTEGER NOT NULL,
    mese          TEXT    NOT NULL,                  -- formato 'YYYY-MM'
    importo       REAL    NOT NULL,                  -- limite in euro
    id_categoria  INTEGER NOT NULL,

    CONSTRAINT pk_budget           PRIMARY KEY (id_budget),
    CONSTRAINT uq_budget_mese_cat  UNIQUE (mese, id_categoria),      -- un solo budget per mese+categoria
    CONSTRAINT ck_budget_importo   CHECK (importo > 0),
    CONSTRAINT ck_budget_mese      CHECK (mese GLOB '[0-9][0-9][0-9][0-9]-[0-9][0-9]'
                                          AND date(mese || '-01') IS NOT NULL
                                          AND strftime('%Y-%m', mese || '-01') = mese),
    CONSTRAINT fk_budget_categoria FOREIGN KEY (id_categoria)
        REFERENCES categoria (id_categoria)
        ON UPDATE CASCADE
        ON DELETE RESTRICT
);

-- Indici: velocizzano i filtri per data e i collegamenti con la categoria.
CREATE INDEX idx_spesa_data      ON spesa (data);
CREATE INDEX idx_spesa_categoria ON spesa (id_categoria);


-- ---------------------------------------------------------------------
-- VISTE (una vista e' una query salvata nel database con un nome).
-- Il programma C++ legge i report con semplici SELECT su queste viste.
-- ---------------------------------------------------------------------

-- REPORT 1: totale speso per ogni categoria (anche quelle ancora a zero).
CREATE VIEW v_totale_per_categoria AS
SELECT  c.nome                                  AS categoria,
        ROUND(COALESCE(SUM(s.importo), 0), 2)   AS totale_speso
FROM    categoria AS c
        LEFT JOIN spesa AS s ON s.id_categoria = c.id_categoria
GROUP BY c.id_categoria, c.nome;

-- Supporto al report 2: totale speso per ogni coppia (mese, categoria).
CREATE VIEW v_spese_mensili AS
SELECT  strftime('%Y-%m', data)  AS mese,
        id_categoria,
        ROUND(SUM(importo), 2)   AS speso
FROM    spesa
GROUP BY strftime('%Y-%m', data), id_categoria;

-- REPORT 2: speso e budget per mese e categoria.
--   1a SELECT: tutte le coppie che hanno un budget (speso = 0 se non c'e' nessuna spesa)
--   2a SELECT: coppie con spese ma SENZA budget (budget = NULL)
CREATE VIEW v_spese_vs_budget AS
SELECT  b.mese                  AS mese,
        c.nome                  AS categoria,
        b.importo               AS budget,
        COALESCE(m.speso, 0)    AS speso
FROM    budget AS b
        JOIN      categoria       AS c ON c.id_categoria = b.id_categoria
        LEFT JOIN v_spese_mensili AS m ON m.mese = b.mese
                                      AND m.id_categoria = b.id_categoria
UNION ALL
SELECT  m.mese, c.nome, NULL, m.speso
FROM    v_spese_mensili AS m
        JOIN categoria AS c ON c.id_categoria = m.id_categoria
WHERE   NOT EXISTS (SELECT 1
                    FROM   budget AS b
                    WHERE  b.mese = m.mese
                      AND  b.id_categoria = m.id_categoria);

-- REPORT 3: elenco completo delle spese con il nome della categoria.
CREATE VIEW v_elenco_spese AS
SELECT  s.id_spesa, s.data, c.nome AS categoria, s.importo, s.descrizione
FROM    spesa AS s
        JOIN categoria AS c ON c.id_categoria = s.id_categoria;


-- ---------------------------------------------------------------------
-- 2) DATI DI ESEMPIO
--    Gennaio: Alimentari supera il budget, Trasporti e Svago no,
--             Salute e Casa hanno spese ma nessun budget.
--    Febbraio: Trasporti supera il budget, le altre categorie no.
-- ---------------------------------------------------------------------
INSERT INTO categoria (id_categoria, nome) VALUES
    (1, 'Alimentari'),
    (2, 'Trasporti'),
    (3, 'Svago'),
    (4, 'Salute'),
    (5, 'Casa');

INSERT INTO spesa (data, importo, descrizione, id_categoria) VALUES
    -- gennaio 2025
    ('2025-01-03',  62.40, 'Spesa al supermercato',       1),
    ('2025-01-05',  45.00, 'Abbonamento mensile autobus', 2),
    ('2025-01-08',  18.90, 'Cinema',                      3),
    ('2025-01-10',  71.30, 'Spesa al supermercato',       1),
    ('2025-01-12',  32.00, 'Farmacia',                    4),
    ('2025-01-15',  25.00, 'Pranzo',                      1),
    ('2025-01-17',  30.00, 'Benzina',                     2),
    ('2025-01-20',  58.80, 'Spesa al supermercato',       1),
    ('2025-01-22', 120.00, 'Bolletta della luce',         5),
    ('2025-01-25',  40.00, 'Cena con amici',              3),
    ('2025-01-28', 103.00, NULL,                          1),   -- descrizione facoltativa assente
    -- febbraio 2025
    ('2025-02-02',  66.20, 'Spesa al supermercato',       1),
    ('2025-02-04',  45.00, 'Abbonamento mensile autobus', 2),
    ('2025-02-06',  74.10, 'Spesa al supermercato',       1),
    ('2025-02-09',  52.00, 'Benzina',                     2),
    ('2025-02-11',  35.40, 'Concerto',                    3),
    ('2025-02-14',  85.00, 'Cena al ristorante',          1),
    ('2025-02-16',  28.60, 'Libro',                       3),
    ('2025-02-19',  41.00, 'Benzina',                     2),
    ('2025-02-21',  68.30, 'Spesa al supermercato',       1),
    ('2025-02-23', 135.50, 'Bolletta del gas',            5),
    ('2025-02-26',  54.00, 'Spesa al supermercato',       1);

INSERT INTO budget (mese, importo, id_categoria) VALUES
    ('2025-01', 300.00, 1),   -- Alimentari: speso 320.50 -> SUPERAMENTO
    ('2025-01', 100.00, 2),   -- Trasporti : speso  75.00 -> nel budget
    ('2025-01',  58.90, 3),   -- Svago     : speso  58.90 -> nel budget (caso limite: uguale)
    ('2025-02', 350.00, 1),   -- Alimentari: speso 347.60 -> nel budget
    ('2025-02', 100.00, 2),   -- Trasporti : speso 138.00 -> SUPERAMENTO
    ('2025-02',  80.00, 3),   -- Svago     : speso  64.00 -> nel budget
    ('2025-02', 150.00, 5);   -- Casa      : speso 135.50 -> nel budget


-- ---------------------------------------------------------------------
-- 3) PROVE DEI VINCOLI
--    Ognuna di queste istruzioni deve essere RIFIUTATA dal database.
--    Per provarle: togli i "-- " davanti a UNA riga alla volta.
-- ---------------------------------------------------------------------
-- NOT NULL    : INSERT INTO spesa (data, importo, id_categoria) VALUES (NULL, 10, 1);
-- CHECK       : INSERT INTO spesa (data, importo, id_categoria) VALUES ('2025-03-01', -5, 1);
-- CHECK (data): INSERT INTO spesa (data, importo, id_categoria) VALUES ('2025-02-30', 10, 1);
-- CHECK (mese): INSERT INTO budget (mese, importo, id_categoria) VALUES ('2025-13', 50, 1);
-- UNIQUE      : INSERT INTO categoria (nome) VALUES ('alimentari');
-- UNIQUE      : INSERT INTO budget (mese, importo, id_categoria) VALUES ('2025-01', 50, 1);
-- PRIMARY KEY : INSERT INTO categoria (id_categoria, nome) VALUES (1, 'Altro');
-- FOREIGN KEY : INSERT INTO spesa (data, importo, id_categoria) VALUES ('2025-03-01', 10, 99);
-- FK RESTRICT : DELETE FROM categoria WHERE id_categoria = 1;


// =============================================================================
//  SISTEMA DI GESTIONE DELLE SPESE PERSONALI E DEL BUDGET
//  Applicazione console in C++17 + database SQLite
//
//  Come lavorano insieme le parti:
//
//      Utente (tastiera + schermo)
//              |   cin / cout
//      Programma C++    -> mostra i menu, legge l'input, VALIDA i dati
//              |   istruzioni SQL (API C di SQLite)
//      Database SQLite  -> memorizza i dati, applica i vincoli, produce i report
//
//  Compilazione:  g++ -std=c++17 -Wall -Wextra -o spese src/main.cpp -lsqlite3
//  Avvio:         ./spese        (dalla cartella principale del repository)
// =============================================================================

#include <sqlite3.h>

#include <cctype>
#include <cmath>
#include <fstream>
#include <iomanip>
#include <iostream>
#include <sstream>
#include <stdexcept>
#include <string>

#ifdef _WIN32
#define NOMINMAX
#include <windows.h>
#endif

using namespace std;

// =============================================================================
//  1. INPUT DA CONSOLE E FUNZIONI DI SUPPORTO
// =============================================================================

// Lanciata quando l'input finisce (Ctrl+D / Ctrl+Z, oppure file di input terminato).
struct FineInput {};

// Toglie spazi, tabulazioni e ritorni a capo a inizio e fine stringa.
static string trim(const string &s)
{
    const char *spazi = " \t\r\n";
    size_t inizio = s.find_first_not_of(spazi);
    if (inizio == string::npos) return "";
    size_t fine = s.find_last_not_of(spazi);
    return s.substr(inizio, fine - inizio + 1);
}

// Mostra un messaggio e legge UNA riga intera con cin.
// Con getline() anche i nomi con spazi ("Tempo libero") vengono letti per intero.
static string leggiRiga(const string &messaggio)
{
    cout << messaggio;
    string riga;
    if (!getline(cin, riga)) throw FineInput{};
    return trim(riga);
}

// Legge la scelta di un menu. Restituisce -1 se l'input non e' un numero intero positivo
// (cosi' "abc" o una riga vuota finiscono nel caso "Scelta non valida").
static int leggiScelta(const string &messaggio)
{
    string riga = leggiRiga(messaggio);
    if (riga.empty() || riga.size() > 4 || riga.find_first_not_of("0123456789") != string::npos)
        return -1;
    return stoi(riga);
}

// Converte un testo in numero decimale. Accetta punto e virgola ("12.50" e "12,50").
// Restituisce false se il testo non e' un numero valido.
static bool leggiNumero(string testo, double &valore)
{
    for (char &c : testo)
        if (c == ',') c = '.';
    if (testo.empty() || testo.find_first_not_of("0123456789.+-") != string::npos)
        return false;
    try {
        size_t letti = 0;
        double v = stod(testo, &letti);
        if (letti != testo.size() || !isfinite(v) || fabs(v) > 1e9) return false;  // "12abc", "1.2.3", valori assurdi
        valore = v;
        return true;
    } catch (const exception &) {
        return false;  // stod lancia un'eccezione se il testo non e' convertibile
    }
}

// Legge un importo in euro e lo arrotonda ai centesimi (12.345 -> 12.35).
static bool leggiImporto(const string &testo, double &importo)
{
    double v = 0;
    if (!leggiNumero(testo, v)) return false;
    importo = round(v * 100.0) / 100.0;
    return true;
}

// true se il testo e' una data nel formato YYYY-MM-DD che ESISTE davvero (2025-02-30 no).
static bool dataValida(const string &d)
{
    if (d.size() != 10 || d[4] != '-' || d[7] != '-') return false;
    for (size_t i = 0; i < d.size(); i++)
        if (i != 4 && i != 7 && !isdigit(static_cast<unsigned char>(d[i]))) return false;

    int anno = stoi(d.substr(0, 4));
    int mese = stoi(d.substr(5, 2));
    int giorno = stoi(d.substr(8, 2));
    if (mese < 1 || mese > 12 || giorno < 1) return false;

    static const int giorniNelMese[12] = {31, 28, 31, 30, 31, 30, 31, 31, 30, 31, 30, 31};
    bool bisestile = (anno % 4 == 0 && anno % 100 != 0) || anno % 400 == 0;
    int giorniMax = giorniNelMese[mese - 1];
    if (mese == 2 && bisestile) giorniMax = 29;
    return giorno <= giorniMax;
}

// true se il testo e' un mese nel formato YYYY-MM (mese da 01 a 12).
static bool meseValido(const string &m)
{
    if (m.size() != 7 || m[4] != '-') return false;
    for (size_t i = 0; i < m.size(); i++)
        if (i != 4 && !isdigit(static_cast<unsigned char>(m[i]))) return false;
    int mese = stoi(m.substr(5, 2));
    return mese >= 1 && mese <= 12;
}

// Allunga 's' con il carattere 'riempimento' fino a 'larghezza' caratteri (almeno uno).
// Conta i caratteri UTF-8 e non i byte, cosi' le lettere accentate non rovinano le colonne.
static string riempi(const string &s, size_t larghezza, char riempimento = ' ')
{
    size_t lunghezza = 0;
    for (unsigned char c : s)
        if ((c & 0xC0) != 0x80) lunghezza++;  // i byte 10xxxxxx continuano un carattere gia' contato
    size_t extra = (lunghezza < larghezza) ? larghezza - lunghezza : 1;
    return s + string(extra, riempimento);
}

// Numero con esattamente 2 decimali (es. 320.5 -> "320.50").
static string euro(double valore)
{
    ostringstream os;
    os << fixed << setprecision(2) << valore;
    return os.str();
}

// =============================================================================
//  2. ACCESSO AL DATABASE (SQLite)
// =============================================================================

// Involucro per un'istruzione SQL preparata (sqlite3_stmt).
// Il distruttore chiama sqlite3_finalize() da solo quando l'oggetto esce dall'ambito:
// non possiamo dimenticarcene, nemmeno con un return anticipato.
class Istruzione {
public:
    Istruzione(sqlite3 *db, const char *sql)
    {
        if (sqlite3_prepare_v2(db, sql, -1, &stmt_, nullptr) != SQLITE_OK)
            throw runtime_error(string("problema con il database - ") + sqlite3_errmsg(db));
    }
    ~Istruzione() { sqlite3_finalize(stmt_); }
    Istruzione(const Istruzione &) = delete;
    Istruzione &operator=(const Istruzione &) = delete;
    operator sqlite3_stmt () const { return stmt_; }  // si puo' passare alle funzioni sqlite3_

private:
    sqlite3_stmt *stmt_ = nullptr;
};

// Associa un testo al parametro ?N dell'istruzione.
// I valori dell'utente NON vengono mai incollati dentro la stringa SQL: viaggiano come parametri.
// Cosi' un nome come  Bar'; DROP TABLE spesa; --  e' solo testo e non puo' rompere il database.
static void legaTesto(sqlite3_stmt *st, int posizione, const string &valore)
{
    sqlite3_bind_text(st, posizione, valore.c_str(), -1, SQLITE_TRANSIENT);
}

// Legge una colonna di testo del risultato (stringa vuota se il valore e' NULL).
static string colonnaTesto(sqlite3_stmt *st, int colonna)
{
    const unsigned char *t = sqlite3_column_text(st, colonna);
    return t ? reinterpret_cast<const char *>(t) : "";
}

// Esegue uno script SQL con piu' istruzioni.
static void eseguiScript(sqlite3 *db, const string &script)
{
    char *errore = nullptr;
    if (sqlite3_exec(db, script.c_str(), nullptr, nullptr, &errore) != SQLITE_OK) {
        string messaggio = errore ? errore : "errore sconosciuto";
        sqlite3_free(errore);
        throw runtime_error("errore nello script SQL: " + messaggio);
    }
}

// Legge un intero file di testo. Restituisce false se il file non si apre.
static bool leggiFile(const string &percorso, string &contenuto)
{
    ifstream file(percorso);
    if (!file) return false;
    stringstream buffer;
    buffer << file.rdbuf();
    contenuto = buffer.str();
    return true;
}

// Prepara la connessione: accende le chiavi esterne e, al primo avvio, crea le tabelle.
static void preparaDatabase(sqlite3 *db)
{
    // In SQLite i vincoli FOREIGN KEY sono spenti di default: vanno accesi a ogni connessione.
    eseguiScript(db, "PRAGMA foreign_keys = ON;");

    int tabelle = 0;
    {
        Istruzione st(db, "SELECT COUNT(*) FROM sqlite_master "
                          "WHERE type = 'table' AND name IN ('categoria', 'spesa', 'budget')");
        if (sqlite3_step(st) == SQLITE_ROW) tabelle = sqlite3_column_int(st, 0);
    }
    if (tabelle == 3) return;  // database gia' pronto
    if (tabelle != 0)
        throw runtime_error("il database e' incompleto: elimina il file .db e riavvia il programma");

    // Database vuoto (primo avvio): lo creo eseguendo lo script SQL del repository.
    const char *percorsi[] = {"sql/database.sql", "../sql/database.sql"};
    string script;
    for (const char *p : percorsi)
        if (leggiFile(p, script)) break;
    if (script.empty())
        throw runtime_error("database vuoto e file sql/database.sql non trovato.\n"
                            "Avvia il programma dalla cartella principale del repository.");
    cout << "Primo avvio: creo il database da sql/database.sql ...\n";
    eseguiScript(db, script);
}

// Cerca una categoria per nome (maiuscole/minuscole ignorate, grazie a COLLATE NOCASE nella tabella).
// Restituisce il suo id, oppure -1 se non esiste.            (SQL SELECT)
static int cercaCategoria(sqlite3 *db, const string &nome)
{
    Istruzione st(db, "SELECT id_categoria FROM categoria WHERE nome = ?1");
    legaTesto(st, 1, nome);
    return (sqlite3_step(st) == SQLITE_ROW) ? sqlite3_column_int(st, 0) : -1;
}

// Mostra le categorie esistenti (aiuta a scrivere il nome giusto).
static void mostraCategorie(sqlite3 *db)
{
    Istruzione st(db, "SELECT nome FROM categoria ORDER BY nome");
    string elenco;
    while (sqlite3_step(st) == SQLITE_ROW) {
        if (!elenco.empty()) elenco += ", ";
        elenco += colonnaTesto(st, 0);
    }
    cout << "Categorie esistenti: " << (elenco.empty() ? "(nessuna)" : elenco) << "\n";
}

// =============================================================================
//  3. MODULI DEL PROGRAMMA
// =============================================================================

// ---- MODULO 1: Gestione delle categorie -------------------------------------
// Input: nome. Elaborazione: non vuoto -> non esistente (SELECT) -> inserimento (INSERT).
static void gestioneCategorie(sqlite3 *db)
{
    cout << "\n--- GESTIONE CATEGORIE ---\n";
    mostraCategorie(db);
    string nome = leggiRiga("Nome della categoria: ");

    if (nome.empty()) {
        cout << "Errore: il nome della categoria non può essere vuoto.\n";
        return;
    }
    if (cercaCategoria(db, nome) != -1) {
        cout << "La categoria esiste già.\n";
        return;
    }

    Istruzione st(db, "INSERT INTO categoria (nome) VALUES (?1)");
    legaTesto(st, 1, nome);
    if (sqlite3_step(st) == SQLITE_DONE)
        cout << "Categoria inserita correttamente.\n";
    else
        cout << "Errore del database: " << sqlite3_errmsg(db) << "\n";
}

// ---- MODULO 2: Inserimento di una spesa -------------------------------------
// Input: data, importo, categoria, descrizione (facoltativa).
static void inserisciSpesa(sqlite3 *db)
{
    cout << "\n--- INSERISCI SPESA ---\n";
    mostraCategorie(db);

    // 1) Acquisizione di tutti gli input
    string data = leggiRiga("Data (YYYY-MM-DD): ");
    string testoImporto = leggiRiga("Importo: ");
    string nomeCategoria = leggiRiga("Nome della categoria: ");
    string descrizione = leggiRiga("Descrizione (facoltativa, premi Invio per saltare): ");

    // 2) Validazione dell'importo:  if (importo <= 0) -> errore
    double importo = 0;
    if (!leggiImporto(testoImporto, importo)) {
        cout << "Errore: l'importo non è un numero valido (esempio: 12.50).\n";
        return;
    }
    if (importo <= 0) {
        cout << "Errore: l'importo deve essere maggiore di zero.\n";
        return;
    }
    if (!dataValida(data)) {
        cout << "Errore: la data non è valida (formato richiesto: YYYY-MM-DD).\n";
        return;
    }

    // 3) Verifica dell'esistenza della categoria (SELECT)
    int idCategoria = cercaCategoria(db, nomeCategoria);
    if (idCategoria == -1) {
        cout << "Errore: la categoria non esiste.\n";
        return;
    }

    // 4) Inserimento della spesa (INSERT con chiave esterna id_categoria)
    Istruzione st(db, "INSERT INTO spesa (data, importo, descrizione, id_categoria) "
                      "VALUES (?1, ?2, ?3, ?4)");
    legaTesto(st, 1, data);
    sqlite3_bind_double(st, 2, importo);
    if (descrizione.empty())
        sqlite3_bind_null(st, 3);  // descrizione assente -> NULL nel database
    else
        legaTesto(st, 3, descrizione);
    sqlite3_bind_int(st, 4, idCategoria);

    if (sqlite3_step(st) == SQLITE_DONE)
        cout << "Spesa inserita correttamente.\n";
    else
        cout << "Errore del database: " << sqlite3_errmsg(db) << "\n";
}

// ---- MODULO 3: Definizione del budget mensile -------------------------------
// Input: mese, categoria, importo. Se il budget (mese, categoria) c'e' gia', viene aggiornato.
static void definisciBudget(sqlite3 *db)
{
    cout << "\n--- DEFINISCI BUDGET MENSILE ---\n";
    mostraCategorie(db);

    string mese = leggiRiga("Mese (YYYY-MM): ");
    string nomeCategoria = leggiRiga("Nome della categoria: ");
    string testoImporto = leggiRiga("Importo del budget: ");

    double importo = 0;
    if (!leggiImporto(testoImporto, importo)) {
        cout << "Errore: il budget non è un numero valido (esempio: 300).\n";
        return;
    }
    if (importo <= 0) {
        cout << "Errore: il budget deve essere maggiore di zero.\n";
        return;
    }
    if (!meseValido(mese)) {
        cout << "Errore: il mese non è valido (formato richiesto: YYYY-MM).\n";
        return;
    }
    int idCategoria = cercaCategoria(db, nomeCategoria);
    if (idCategoria == -1) {
        cout << "Errore: la categoria non esiste.\n";
        return;
    }

    // Inserimento oppure aggiornamento in un'unica istruzione ("UPSERT"):
    // se esiste gia' una riga con lo stesso (mese, id_categoria) -> vincolo UNIQUE -> si aggiorna l'importo.
    Istruzione st(db, "INSERT INTO budget (mese, importo, id_categoria) VALUES (?1, ?2, ?3) "
                      "ON CONFLICT (mese, id_categoria) DO UPDATE SET importo = excluded.importo");
    legaTesto(st, 1, mese);
    sqlite3_bind_double(st, 2, importo);
    sqlite3_bind_int(st, 3, idCategoria);

    if (sqlite3_step(st) == SQLITE_DONE)
        cout << "Budget mensile salvato correttamente.\n";
    else
        cout << "Errore del database: " << sqlite3_errmsg(db) << "\n";
}

// ---- MODULO 4: Report (sottomenu) -------------------------------------------

// REPORT 1: totale delle spese per categoria.
static void reportTotalePerCategoria(sqlite3 *db)
{
    Istruzione st(db, "SELECT categoria, totale_speso FROM v_totale_per_categoria "
                      "ORDER BY totale_speso DESC, categoria");

    cout << "\n" << riempi("Categoria", 30, '.') << "Totale Speso\n";
    bool vuoto = true;
    while (sqlite3_step(st) == SQLITE_ROW) {
        vuoto = false;
        cout << riempi(colonnaTesto(st, 0), 30, '.') << euro(sqlite3_column_double(st, 1)) << "\n";
    }
    if (vuoto) cout << "Nessuna categoria presente.\n";
}

// REPORT 2: spese mensili a confronto con il budget.
// Il database calcola le somme (GROUP BY), il programma decide lo stato con if / else.
static void reportSpeseVsBudget(sqlite3 *db)
{
    Istruzione st(db, "SELECT mese, categoria, budget, speso FROM v_spese_vs_budget "
                      "ORDER BY mese, categoria");

    bool vuoto = true;
    while (sqlite3_step(st) == SQLITE_ROW) {
        vuoto = false;
        string mese = colonnaTesto(st, 0);
        string categoria = colonnaTesto(st, 1);
        bool haBudget = (sqlite3_column_type(st, 2) != SQLITE_NULL);
        double budget = sqlite3_column_double(st, 2);
        double speso = sqlite3_column_double(st, 3);

        cout << "\nMese: " << mese << "\n";
        cout << "Categoria: " << categoria << "\n";
        cout << "Budget: " << (haBudget ? euro(budget) : string("non definito")) << "\n";
        cout << "Speso: " << euro(speso) << "\n";

        // Confronto in centesimi interi: evita gli errori di arrotondamento dei numeri decimali.
        long long spesoCent = llround(speso * 100.0);
        long long budgetCent = llround(budget * 100.0);
        if (!haBudget)
            cout << "Stato: NESSUN BUDGET DEFINITO\n";
        else if (spesoCent > budgetCent)
            cout << "Stato: SUPERAMENTO BUDGET\n";
        else
            cout << "Stato: NEL BUDGET\n";
    }
    if (vuoto) cout << "\nNessun dato da mostrare.\n";
}

// REPORT 3: elenco completo delle spese, dalla piu' vecchia alla piu' recente.
static void reportElencoSpese(sqlite3 *db)
{
    Istruzione st(db, "SELECT data, categoria, importo, descrizione FROM v_elenco_spese "
                      "ORDER BY data, id_spesa");

    cout << "\n" << riempi("Data", 12) << riempi("Categoria", 20) << riempi("Importo", 10) << "Descrizione\n";
    cout << string(70, '-') << "\n";
    bool vuoto = true;
    while (sqlite3_step(st) == SQLITE_ROW) {
        vuoto = false;
        cout << riempi(colonnaTesto(st, 0), 12)
             << riempi(colonnaTesto(st, 1), 20)
             << riempi(euro(sqlite3_column_double(st, 2)), 10)
             << colonnaTesto(st, 3) << "\n";
    }
    if (vuoto) cout << "Nessuna spesa registrata.\n";
}

// Sottomenu dei report: ciclo + switch, come il menu principale.
static void menuReport(sqlite3 *db)
{
    int scelta = 0;
    do {
        cout << "\n-------------------------\n"
             << " REPORT\n"
             << "-------------------------\n"
             << "1. Totale spese per categoria\n"
             << "2. Spese mensili vs budget\n"
             << "3. Elenco completo delle spese ordinate per data\n"
             << "4. Ritorna al menu principale\n"
             << "-------------------------\n";
        scelta = leggiScelta("Inserisci la tua scelta: ");

        switch (scelta) {
        case 1: reportTotalePerCategoria(db); break;
        case 2: reportSpeseVsBudget(db); break;
        case 3: reportElencoSpese(db); break;
        case 4: break;  // il ciclo termina e si torna al menu principale
        default: cout << "Scelta non valida. Riprovare.\n"; break;
        }
    } while (scelta != 4);
}

// =============================================================================
//  4. MENU PRINCIPALE
// =============================================================================

static void stampaMenuPrincipale()
{
    cout << "\n-------------------------\n"
         << " SISTEMA SPESE PERSONALI\n"
         << "-------------------------\n"
         << "1. Gestione Categorie\n"
         << "2. Inserisci Spesa\n"
         << "3. Definisci Budget Mensile\n"
         << "4. Visualizza Report\n"
         << "5. Esci\n"
         << "-------------------------\n";
}

int main(int argc, char *argv[])
{
#ifdef _WIN32
    SetConsoleOutputCP(CP_UTF8);  // mostra correttamente le lettere accentate nel terminale Windows
    SetConsoleCP(CP_UTF8);
#endif

    // Il file del database e' "spese.db" (si puo' indicare un altro nome come primo argomento).
    const string percorsoDb = (argc > 1) ? argv[1] : "spese.db";

    sqlite3 *db = nullptr;
    if (sqlite3_open(percorsoDb.c_str(), &db) != SQLITE_OK) {
        cerr << "Impossibile aprire il database '" << percorsoDb << "': " << sqlite3_errmsg(db) << "\n";
        sqlite3_close(db);
        return 1;
    }

    int esito = 0;
    try {
        preparaDatabase(db);
        cout << "Benvenuto nel Sistema di Gestione delle Spese Personali e del Budget!\n";

        int scelta = 0;
        do {  // ciclo: ripete il menu finche' l'utente non sceglie 5
            stampaMenuPrincipale();
            scelta = leggiScelta("Inserisci la tua scelta: ");

            switch (scelta) {
            case 1: gestioneCategorie(db); break;
            case 2: inserisciSpesa(db); break;
            case 3: definisciBudget(db); break;
            case 4: menuReport(db); break;
            case 5: cout << "Arrivederci!\n"; break;
            default: cout << "Scelta non valida. Riprovare.\n"; break;
            }
        } while (scelta != 5);
    } catch (const FineInput &) {
        cout << "\nInput terminato: chiusura del programma.\n";
    } catch (const exception &e) {
        cerr << "Errore: " << e.what() << "\n";
        esito = 1;
    }

    sqlite3_close(db);
    return esito;
}
