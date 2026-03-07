# Product Requirements Document (PRD): AI-Powered File Explorer

## 1. Visione del Prodotto (Executive Summary)

Il progetto mira a rivoluzionare la gestione dei file desktop abbandonando il rigido paradigma basato esclusivamente su percorsi e cartelle. Sfruttando l'Intelligenza Artificiale, l'applicazione indicizza, categorizza e recupera i documenti basandosi sul loro **significato semantico** e sul contenuto, non solo sul nome. L'app offrirà un'interfaccia ultra-veloce (Tauri) e un motore robusto (Rust), garantendo la massima privacy grazie al supporto per modelli AI locali e architetture "Bring Your Own Key" (BYOK).

## 2. Target e Casi d'Uso

- **Professionisti e Ricercatori:** Per trovare rapidamente fatture, paper scientifici, o contratti basandosi su concetti chiave ("trova le fatture di Mario dell'anno scorso con importo superiore a 1000€").
- **Sviluppatori e Creator:** Per organizzare script, asset o appunti disordinati.
- **Privacy-conscious users:** Utenti che necessitano dell'AI sui propri file sensibili senza inviarli a server cloud di terze parti (tramite LLM locali).

---

## 3. Funzionalità Core (Requisiti Funzionali)

### 3.1. Indicizzazione Intelligente dei File

- **Estrazione del Testo:** Capacità di leggere testo da PDF, DOCX, TXT, MD, CSV e file di codice sorgente.
- **Generazione di Embedding:** Conversione del testo estratto in vettori semantici tramite modelli AI.
- **File Watching in Real-Time:** Rilevamento automatico di file creati, modificati o eliminati per aggiornare l'indice senza interventi manuali.

### 3.2. Ricerca e Recupero Semantico (Semantic Retrieval)

- **Natural Language Search:** Barra di ricerca che accetta query colloquiali (es. "Il documento dove si parla delle specifiche tecniche del progetto X").
- **Ricerca Ibrida:** Combinazione di ricerca keyword-based classica e ricerca vettoriale semantica.

### 3.3. Ordinamento e Gestione AI (Smart Sorting)

- **Auto-Tagging:** Assegnazione automatica di tag descrittivi ai file appena creati o scaricati.
- **Smart Folders:** Cartelle virtuali popolate dinamicamente dall'AI in base a regole semantiche (es. cartella "Ricevute 2026").

### 3.4. Modifica e Interazione con i File

- **Summarization & Chat:** Possibilità di selezionare un documento e chiedere all'AI un riassunto o di estrarre dati specifici.
- **Rinominazione Massiva Intelligente:** L'AI suggerisce nuovi nomi per i file basandosi sul loro contenuto (es. trasforma `scan_001.pdf` in `Fattura_Elettricita_Gen2026.pdf`).
- **Modifica del Contenuto (Opt-in):** Possibilità di applicare formattazioni, traduzioni o correzioni direttamente sul file tramite prompt.

### 3.5. Gestione Modelli AI (Flessibilità & Privacy)

- **Bring Your Own Key (BYOK):** Inserimento sicuro di API key per OpenAI, Anthropic, o Google Gemini per l'elaborazione cloud.
- **Local AI (Offline):** Integrazione con modelli open-source eseguiti localmente sulla macchina dell'utente per garantire zero data-leak.

---

## 4. Architettura Tecnica & Stack Consigliato

L'utilizzo di Tauri e Rust è una scelta eccellente per questo tipo di applicazione: Tauri offre un footprint di memoria ridotto (rispetto a Electron), mentre Rust garantisce performance native e sicurezza nella gestione della memoria, fondamentali quando si processano migliaia di file.

### 4.1. Frontend (UI/UX)

- **Framework:** **Tauri** (Core framework).
- **UI Framework:** **React**.
- **Styling:** **Tailwind CSS** + **shadcn-ui** per componenti moderni e puliti, simili allo stile di macOS/Windows 11.

### 4.2. Backend (Core Logic - Rust)

- **File Watching:** **`notify`** (Crate Rust standard e ultra-testato per ascoltare gli eventi del file system in modo cross-platform).
- **Estrazione Testo:**
- **`pdf-extract`** o **`lopdf`** per i PDF.
- **`docx-rs`** per file Word.

- **Ricerca Full-Text (Classica):** **`tantivy`** (Motore di ricerca full-text in puro Rust, estremamente veloce, ispirato a Lucene. Perfetto per la ricerca per nome e testo esatto).

### 4.3. Database e Knowledge Graph (Graph Storage)

- **Metadati (Relazionale):** **`rusqlite`** (SQLite in Rust). Viene utilizzato come "source of truth" strutturata, deterministica e ultra-veloce. Serve a memorizzare e interrogare i dati filesystem classici: percorsi dei file, date di creazione, hash per rilevare duplicati o modifiche, e tag statici. L'utilizzo di SQLite per questi metadati garantisce prestazioni imbattibili (e basso overhead) per mostrare l'albero delle directory o filtrare i file per estensione, separando il dato "certo" dalla semantica generata dall'AI.
- **Graph Database (Conoscenza e Relazioni):**
- Sostituisce l'approccio puramente vettoriale per costruire un "Knowledge Graph" locale dei file dell'utente. Cerca di comprendere il contesto estraendo dal testo "Entità" (Persone, Progetti, Aziende) e "Connessioni" (es. "File A _cita_ Azienda B", "File C _è fattura del_ Progetto D").
- _Opzione consigliata (Embedded & Rust-native):_ **`surrealdb`**. Scritto in Rust, supporta nativamente l'esecuzione in modalità embedded locale (senza server esterni). Permette sia salvare documenti che fare query relazionali a grafo complesse e attraversamenti profondi, ottimizzando le operazioni di _GraphRAG_.

### 4.4. Integrazione AI (Inference)

- **Cloud (BYOK):** Utilizzo di **`reqwest`** (per chiamate HTTP) combinato con crate come **`async-openai`** per interfacciarsi facilmente con le API standard.
- **Local Models:**
- **Approccio Consigliato (Esterno):** **Ollama**. Interfacciati all'API REST locale di Ollama (solitamente `localhost:11434`). È l'approccio migliore per l'utente, che può gestire i modelli separatamente.
- **Approccio Integrato (In-app):** **`candle`** (di Hugging Face) o **`llm`** (basato su llama.cpp). Questo permette di scaricare ed eseguire file `.gguf` (es. Llama 3 o Mistral) _direttamente_ dentro il tuo processo Rust. Per gli embedding locali (fondamentali per non pagare API key per ogni file indicizzato), usa il crate **`ort`** (ONNX Runtime) con un modello piccolo come `all-MiniLM-L6-v2`.

### 4.5. Sicurezza e Gestione Chiavi

- Crate **`keyring`**: Per salvare in modo sicuro le API Key del BYOK nel Keychain nativo del sistema operativo (Windows Credential Manager, macOS Keychain, Linux Secret Service), evitando di salvarle in testo in chiaro nei file di configurazione.

---

## 5. Requisiti Non Funzionali

- **Performance:** L'indicizzazione iniziale non deve bloccare il thread principale (utilizzo di `tokio` per async/await in Rust). L'app deve consumare < 200MB di RAM in idle.
- **Privacy First:** Nessun dato o telemetria del contenuto dei file deve lasciare il computer a meno che l'utente non configuri esplicitamente un provider cloud (BYOK).
- **Resilienza:** Se un file è corrotto o illeggibile, il processo di indicizzazione lo deve saltare (loggando l'errore) senza crashare l'intera pipeline.

---

## 6. Roadmap di Sviluppo Suggerita

**Fase 1: Fondamenta e Ricerca Classica (MVP)**

- Setup del progetto Tauri + React + Rust.
- Implementazione del navigatore di file di base (lettura directory, icone, file system navigation).
- Implementazione di SQLite e `tantivy` per la ricerca rapida per nome e parole chiave.
- Integrazione di `notify` per aggiornare l'interfaccia quando i file cambiano.

**Fase 2: Intelligenza Artificiale e Conoscenza a Grafo**

- Implementazione del sistema BYOK e storage sicuro delle chiavi.
- Integrazione di un LLM per l'Entity e Relationship Extraction (estrazione di entità e connessioni dai file).
- Implementazione di `surrealdb` (embedded) per la costruzione del Knowledge Graph locale.
- Creazione della Natural Language Search e interrogazioni logiche sul grafo.

**Fase 3: Modelli Locali e Agenti (Advanced)**

- Integrazione con Ollama o `candle` per l'LLM execution.
- Feature di "Chat with your folder/file" (Summarization e Q&A sui documenti).
- Implementazione dei tool di Smart Sorting e Rinomina automatica.
