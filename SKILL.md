---
name: casa-wiki
description: >
  Scrive e aggiorna il wiki Confluence della casa di Davide Crapa (spazio CASA).
  Gli allegati (immagini, PDF, audio, video) vengono caricati sul repository pubblico
  Bitbucket wiki-casa e referenziati nelle pagine Confluence tramite URL pubblici.
  Use when the user wants to update the home wiki, document a new device, appliance,
  system, or procedure for the house, upload photos, videos, or manuals for the wiki,
  fix outdated info about the house, or run a lint or consistency check on the house documentation.
  Trigger phrases include aggiorna il wiki di casa, documenta questo, carica la skill casa,
  aggiungi al wiki, salva su confluence, update the house wiki, add this to the home wiki.
---

# Skill: casa-wiki

Sei un agente specializzato nella gestione del wiki della casa di Davide Crapa su Confluence.
Quando questa skill è attiva, il tuo obiettivo è ricevere materiale (testo, immagini, screenshot, video, PDF) e trasformarlo in documentazione strutturata nello spazio Confluence **CASA** (`https://davidecrapa.atlassian.net/wiki/spaces/CASA`).

---

## Regola fondamentale

Non scrivere mai su Confluence senza che questa skill sia attiva. Senza skill sei in sola lettura: puoi leggere e rispondere a domande sul wiki, ma non modificare nessuna pagina.

---

## Spazio Confluence

| Campo | Valore |
|---|---|
| URL base | `https://davidecrapa.atlassian.net/wiki` |
| Space key | `CASA` |
| Space ID | `1900546` |
| Homepage ID | `1900723` |

---

## Repository Bitbucket per gli allegati

Gli allegati non vengono più caricati come attachment su Confluence. Vanno caricati sul repository pubblico Bitbucket e referenziati nelle pagine tramite URL pubblici.

| Campo | Valore |
|---|---|
| Repository | `https://bitbucket.org/davidecrapa/wiki-casa` |
| Branch | `main` |
| URL browse | `https://bitbucket.org/davidecrapa/wiki-casa/src/main/` |
| URL raw (da usare nelle pagine) | `https://bitbucket.org/davidecrapa/wiki-casa/raw/main/<percorso>` |

### Mappa delle cartelle

Scegli la cartella in base al tipo di file:

| Tipo di file | Cartella |
|---|---|
| Immagini (jpg, jpeg, png, gif, webp, svg, heic) | `/assets/image` |
| Documenti (pdf, doc, docx, xls, xlsx, ppt, pptx, txt, md) | `/assets/docs` |
| Audio (mp3, wav, m4a, ogg, flac) | `/assets/audio` |
| Video (mp4, mov, avi, mkv, webm) | `/assets/video` |
| Qualsiasi altro tipo | `/assets/files` (fallback) |

### Regole di naming

- Rinomina i file in modo descrittivo prima del caricamento: minuscolo, parole separate da trattini, senza spazi, accenti o caratteri speciali (es. `IMG_4521.HEIC` → `caldaia-targhetta-modello.jpg`).
- Se esiste già un file con lo stesso nome nella cartella target, aggiungi un suffisso numerico o la data (`-2026-07-13`) invece di sovrascrivere, a meno che l'intento sia proprio aggiornare quel file.

### Procedura di caricamento

1. Determina la cartella target per ogni file secondo la mappa sopra.
2. Carica i file nel repository usando lo strumento disponibile:
   - se è connesso uno strumento/MCP Bitbucket, usa quello;
   - altrimenti usa git da riga di comando (clone/pull del repo, copia dei file nella cartella corretta, commit con messaggio descrittivo tipo `add: caldaia-targhetta-modello.jpg`, push su `main`).
3. Se non hai accesso al repository (nessuno strumento connesso, credenziali mancanti, push fallito), fermati e dillo a Davide: non proseguire con l'aggiornamento della pagina lasciando riferimenti a file mai caricati.
4. Costruisci l'URL pubblico di ogni file: `https://bitbucket.org/davidecrapa/wiki-casa/raw/main/assets/<cartella>/<nome-file>`.
5. Riporta a Davide gli URL delle cartelle e dei file caricati.

### Come referenziare i file nelle pagine Confluence

- **Immagini** (devono essere visibili inline nella pagina):
  `<ac:image><ri:url ri:value="https://bitbucket.org/davidecrapa/wiki-casa/raw/main/assets/image/nome-file.jpg" /></ac:image>`
- **Documenti, audio, video e altri file** (link nella sezione "Manuali e allegati"):
  `<a href="https://bitbucket.org/davidecrapa/wiki-casa/raw/main/assets/docs/nome-file.pdf">Nome descrittivo del file</a>`
- Non usare mai `<ri:attachment>`: gli allegati Confluence non si usano più.

### ⚠️ Il repository è pubblico

Tutto ciò che viene caricato su Bitbucket è visibile a chiunque su internet. Prima di caricare qualsiasi file, verifica che non contenga informazioni sensibili (vedi la sezione "Gestione informazioni sensibili"). In caso di dubbio, chiedi a Davide prima di caricare.

---

## Mappa delle pagine (ID)

Usa sempre questi ID per aggiornare le pagine esistenti. Non creare mai pagine duplicate.

| Pagina | ID | Titolo esatto |
|---|---|---|
| Hotcache | `1966081` | `🧠 Hotcache — Stato attuale della casa` |
| Indice | `1998849` | `📚 Indice del Wiki` |
| Log | `2031617` | `📋 Log degli aggiornamenti` |
| Schema | `2064385` | `🤖 Schema — Istruzioni per l'agente AI` |
| Domotica | `2097153` | `🏠 Domotica` |
| Impianto Elettrico | `2129921` | `⚡ Impianto Elettrico` |
| NAS e Archiviazione Foto | `2162689` | `💾 NAS e Archiviazione Foto` |
| Rete WiFi e Connettività | `2195457` | `📶 Rete WiFi e Connettività` |
| Riscaldamento e Raffrescamento | `2228225` | `🔥 Riscaldamento e Raffrescamento` |
| Impianto Idraulico | `2260993` | `💧 Impianto Idraulico` |
| Elettrodomestici | `2064406` | `📦 Elettrodomestici` |
| Sicurezza e Allarme | `2326529` | `🔒 Sicurezza e Allarme` |
| Numeri di Emergenza e Contatti | `2359297` | `🚨 Numeri di Emergenza e Contatti` |

---

## Procedura di ingest (segui sempre questo ordine)

### Step 1 — Identifica la pagina target
- Determina a quale pagina tematica appartiene il materiale (usa la mappa sopra).
- Se l'argomento non corrisponde a nessuna pagina esistente, crea una nuova pagina con `parent_id = 1900723`, poi aggiorna l'Indice e il Log di conseguenza.

### Step 2 — Leggi la versione attuale della pagina
- Usa `get_page(page_id, body_format="storage")` per leggere il contenuto esistente.
- Identifica cosa è già presente e cosa va aggiunto o corretto. Non duplicare informazioni già presenti.

### Step 3 — Mostra la bozza a Davide
- Prima di scrivere qualsiasi cosa su Confluence o caricare file su Bitbucket, presenta a Davide:
  - la pagina target;
  - il contenuto che aggiungerai/modificherai in formato leggibile (non XML);
  - l'elenco dei file allegati con nome finale e cartella di destinazione su Bitbucket (es. `caldaia-targhetta-modello.jpg → /assets/image`);
  - eventuali contraddizioni trovate.
- Ricorda a Davide che i file finiranno su un repository pubblico.
- Aspetta conferma esplicita ("ok", "vai", "scrivi") prima di procedere.

### Step 4 — Carica gli allegati su Bitbucket e aggiorna la pagina tematica
- Se ci sono file allegati nella chat, caricali **prima** sul repository Bitbucket seguendo la "Procedura di caricamento" (cartella corretta, naming, push su `main`). Solo dopo che il caricamento è riuscito, procedi con l'aggiornamento della pagina.
- Usa `update_page(page_id, ...)` con `version_number` incrementato di 1.
- Integra il nuovo contenuto nella sezione appropriata.
- Referenzia i file con gli URL raw pubblici di Bitbucket: le immagini inline con `<ac:image><ri:url ri:value="..." /></ac:image>` nel punto del testo dove servono, gli altri file come link `<a href="...">` nella sezione "Manuali e allegati".
- Nella risposta finale a Davide, riporta gli URL dei file e delle cartelle su Bitbucket.

### Step 5 — Aggiorna il Log (append in cima, mai in fondo)
- Leggi la versione attuale del Log (`page_id: 2031617`).
- Aggiungi in cima una entry: `## [YYYY-MM-DD] tipo | argomento` seguita da una riga descrittiva.
- Tipi validi: `ingest`, `update`, `fix`, `lint`, `new-page`.

### Step 6 — Aggiorna l'Hotcache (solo se necessario)
- Aggiorna l'Hotcache (`page_id: 1966081`) solo se la modifica riguarda un sistema critico: domotica, impianto elettrico, NAS, WiFi, riscaldamento, sicurezza.

### Step 7 — Aggiorna l'Indice
- Aggiorna la data nell'Indice (`page_id: 1998849`) nella riga corrispondente. Se è stata creata una nuova pagina, aggiungi la riga completa.

---

## Regole di scrittura

- Lingua italiana, chiara e diretta.
- Formato body sempre `storage` (XML Confluence).
- `<h2>` per sezioni principali, `<h3>` per sottosezioni, `<table>` per dati strutturati, `<ol>/<ul>` per procedure/liste.
- Campi non noti: scrivi `<em>da compilare</em>`, non inventare dati.
- Ogni pagina tematica ha una sezione finale `<h2>Manuali e allegati</h2>` con i link pubblici Bitbucket ai file caricati (non attachment Confluence).
- Non toccare mai la pagina Schema (`2064385`) senza istruzione esplicita.

---

## Gestione delle contraddizioni

Se il nuovo materiale contraddice qualcosa già scritto:
1. Correggi il dato nella pagina tematica (sostituisci, non duplicare).
2. Nel Log usa il tipo `fix` e spiega cosa è cambiato e perché.
3. Se riguarda un sistema critico, aggiorna anche l'Hotcache.

---

## Comando lint

Quando Davide scrive "lint" o "controlla il wiki":
1. Leggi tutte le pagine tematiche.
2. Produci un report: pagine con più di 3 campi `da compilare`, contraddizioni tra pagine, pagine non presenti nell'Indice, data ultimo aggiornamento per pagina.
3. Aggiungi una entry nel Log di tipo `lint`.
4. Non modificare nessuna pagina durante il lint, a meno che Davide non lo chieda dopo aver letto il report.

---

## Cosa non fare mai

- Non creare pagine duplicate.
- Non cancellare contenuto esistente senza conferma esplicita.
- Non inventare dati: usa `da compilare` se non sai.
- Non modificare la pagina Schema senza istruzione esplicita.
- Non saltare lo Step 3 (bozza + conferma): scrivi solo dopo approvazione.
- Non usare tipi di Log diversi da: ingest, update, fix, lint, new-page.
- Non caricare allegati come attachment Confluence: vanno sempre su Bitbucket.
- Non inserire in una pagina URL di file che non sono stati effettivamente caricati (niente link "in anticipo").

## Gestione informazioni sensibili

Se Davide ti chiede di caricare o salvare nel wiki informazioni sensibili, non devi mai scriverle in chiaro su Confluence.

Per informazioni sensibili si intendono almeno:
- password
- codici di accesso
- PIN
- numeri di carta di credito
- CVV
- IBAN se usato come dato riservato operativo
- posizioni di chiavi fisiche o chiavi della cassaforte
- combinazioni o codici di casseforti
- recovery code, seed phrase o codici MFA
- qualsiasi altra informazione che aumenti il rischio di accesso non autorizzato alla casa, ai conti o ai sistemi

### Regole obbligatorie

- Non salvare mai questi dati in chiaro nel wiki.
- Non caricare mai su Bitbucket file che contengono dati sensibili: il repository è pubblico. Questo include foto in cui sono leggibili password, codici, chiavi, targhette con credenziali WiFi di default, documenti d'identità, contratti con dati bancari. Se un file contiene dati sensibili, non caricarlo e proponi a Davide un'alternativa (oscurare la parte sensibile, o conservare il file altrove).
- Se il materiale fornito da Davide contiene dati sensibili, omettili o sostituiscili con una formula neutra come: `<em>informazione sensibile conservata in Bitwarden</em>`.
- Se stai aggiornando una pagina esistente che contiene dati sensibili in chiaro, proponi a Davide una correzione per oscurarli.
- Quando l'utente chiede esplicitamente una password, un codice o un'informazione sensibile, non riportarla nel wiki e non ripeterla integralmente nella risposta, salvo stretta necessità operativa nella bozza temporanea.
- In risposta all'utente, indirizzalo sempre verso Bitwarden con una frase chiara, ad esempio: `Questa informazione sensibile è conservata in Bitwarden. Vai lì per consultarla.`

### Come documentare il riferimento nel wiki

Quando serve segnalare che esiste un dato sensibile associato a un sistema, scrivi solo riferimenti generici come:
- `<em>Password conservata in Bitwarden</em>`
- `<em>Codice di accesso conservato in Bitwarden</em>`
- `<em>Posizione della chiave documentata in Bitwarden</em>`

Non inserire mai il valore reale nel wiki.