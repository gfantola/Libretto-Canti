# Libretto dei canti – San Paolo, Cagliari

**Liturgia Digitale · Libretto 1.1 / Area capocoro 1.3**  
Ultimo aggiornamento del libretto: 30 novembre 2026, ore 10:31 (ora italiana).

Ultimo aggiornamento area capocoro: 30/11/2026 · 11:40 (ora italiana).

Libretto digitale dei canti della Messa delle ore 17, progettato per la consultazione da smartphone durante la celebrazione.

## Collegamenti

- [Libretto pubblico](https://gfantola.github.io/Libretto-Canti/)
- [Area capocoro](https://gfantola.github.io/Libretto-Canti/admin.html)
- [Repository GitHub](https://github.com/gfantola/Libretto-Canti)

## Funzionalità

- Consultazione dei 109 canti e del Credo Apostolico.
- Ricerca per numero, titolo e parole del testo; filtri per categoria.
- Preferiti personali, tema chiaro/scuro e dimensione del testo regolabile.
- Navigazione tra i canti e PDF originale incorporato.
- Programmazione condivisa dei canti della celebrazione, per data e nell'ordine stabilito dal coro.
- Accesso pubblico senza registrazione.
- Consultazione offline del file HTML; disponibilità della programmazione del giorno già scaricata se il browser conserva la cache locale.

## Guida per l'assemblea

Aprire il libretto pubblico, selezionare **Preferiti** e consultare i canti della celebrazione. I canti personali sono separati da quelli programmati dal coro. La selezione personale rimane sul dispositivo e non viene sostituita dalla programmazione condivisa.

Per ricevere una nuova programmazione è necessaria una connessione Internet. In assenza di rete, il libretto tradizionale resta utilizzabile se il file è disponibile sul dispositivo; una programmazione non ancora scaricata non può essere recuperata offline.

## Guida per il coro

1. Aprire l'area capocoro dal collegamento in fondo al libretto o dall'indirizzo diretto.
2. Accedere con le credenziali autorizzate (nome utente o e-mail e password).
3. Selezionare la data della celebrazione.
4. Cercare i canti per numero, titolo o momento liturgico (ad es. Offertorio) nel campo «Aggiungi canti». La ricerca rimane attiva dopo ogni aggiunta.
5. Riordinarli secondo la sequenza prevista.
6. Premere **Pubblica** e confermare.
7. Verificare nel libretto pubblico, nella data corrispondente, la sezione Preferiti.

È possibile modificare una programmazione già pubblicata. Il sistema gestisce una sola lista per giornata, senza distinzione di orario o parrocchia.

## Architettura

Il frontend statico è ospitato su GitHub Pages. Supabase gestisce esclusivamente autenticazione e programmazione condivisa; i testi rimangono nel libretto HTML. La pagina amministrativa legge il catalogo incorporato nello stesso libretto, evitando duplicazioni.

| File | Funzione |
| --- | --- |
| `index.html` | Ingresso pubblico e reindirizzamento al libretto |
| `Canti-Messa-17-San-Paolo-Cagliari.html` | Libretto, catalogo, PDF incorporato e consultazione della programmazione |
| `admin.html` | Accesso riservato, selezione e pubblicazione |
| `favicon.png` | Icona del sito |
| `apple-touch-icon.png` | Icona Apple |
| `README.md` | Documentazione |

### Supabase

- Organizzazione: **Liturgia Digitale**.
- Progetto: `liturgia-core`.
- Autenticazione: Supabase Auth.
- Database: PostgreSQL, schema `public`.

| Tabella | Campi principali |
| --- | --- |
| `app_admins` | `user_id` (UUID, PK), `nome`, `ruolo` |
| `canti_programmazione` | `data` (DATE, PK), `canti` (TEXT[] ordinato), `aggiornato_il`, `aggiornato_da` |

La Row Level Security (RLS) consente la consultazione pubblica della programmazione e limita le modifiche agli utenti autorizzati presenti in `app_admins`, con ruolo `admin` o `capocoro`. Attualmente entrambi i ruoli possono gestire i canti.

### Gestione degli account

Creare gli utenti da Supabase → Authentication → Users, quindi inserire il relativo UID in `public.app_admins` tramite SQL Editor. Gli utenti operativi non devono essere membri dell'organizzazione Supabase né avere accesso a GitHub.

È consigliato disabilitare la registrazione pubblica spontanea. Preferire account individuali per la tracciabilità; un eventuale account condiviso del coro richiede una password dedicata, distribuita in modo sicuro e cambiata quando cambia il gruppo autorizzato. Per gli account con alias, creare un utente con indirizzo `nomeutente@example.com` e Auto Confirm User; nella pagina di accesso basta digitare il nome utente. Il suffisso viene aggiunto automaticamente. Gli indirizzi reali continuano a funzionare. Gli alias senza casella reale non consentono il recupero autonomo della password. Per ora gli account sono creati manualmente; inviti SMTP e ruoli multipli sono evoluzioni future.

La URL del progetto e la publishable key sono utilizzabili dal frontend pubblico con RLS attiva. Non inserire mai nel repository password, secret key o service_role key. Non pubblicare credenziali nel README.

## Aggiornamenti e manutenzione

Conservare i numeri dei canti come identificativi stabili. Se si modifica il catalogo, verificare la compatibilità delle programmazioni esistenti. Non modificare il nome del libretto senza aggiornare i collegamenti e la pagina amministrativa.

Per ogni rilascio aggiornare in fondo al libretto il numero di versione, la data e l'orario effettivo dell'aggiornamento (Europe/Rome). Caricare i file modificati nel repository e verificare il deployment di GitHub Pages.

### Collaudo consigliato

- Accesso con account autorizzato e rifiuto delle modifiche da utenti non autorizzati.
- Ricerca, riordinamento, pubblicazione e recupero della selezione.
- Visualizzazione della lista del giorno da un secondo dispositivo senza login.
- Conservazione dei preferiti personali e comportamento offline.
- Cambio di data, lista vuota e indisponibilità di Supabase.

Il primo collaudo online è stato confermato dal gestore del progetto; il funzionamento offline e i test completi dei permessi restano da verificare indipendentemente. Il piano gratuito di Supabase può prevedere sospensione per inattività: controllare periodicamente lo stato del progetto.

## Evoluzioni future

L'infrastruttura Liturgia Digitale è predisposta per eventuali integrazioni con Messalino, Bibbia digitale e Rosario. Queste integrazioni non sono ancora implementate nel libretto.

## Contenuti e diritti

Il catalogo deriva dal documento «Libretto Canti Messa Ore 17.pdf». I diritti sui testi, sulle musiche e sulle immagini restano ai rispettivi titolari. La disponibilità del codice non implica una licenza di riutilizzo dei contenuti: verificare le autorizzazioni necessarie alla pubblicazione e diffusione.

## Cronologia

- **Area capocoro 1.3 — 30/11/2026 · 11:40:** ricerca unificata nel campo «Aggiungi canti», senza menu categoria.
- **Area capocoro 1.2 — 30/11/2026 · 11:37:** ricerca per momento liturgico, filtro categoria e categorie visibili nei risultati, secondo l’indice originale.
- **Area capocoro 1.1:** accesso con nome utente o e-mail.

- **1.1 — 30/11/2026, 10:31:** integrazione Supabase, programmazione condivisa, area capocoro e footer di versione.
- **1.0:** libretto digitale con ricerca, filtri, preferiti personali e lettura offline.
