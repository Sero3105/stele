<p align="center">
  <img src="docs/assets/stele-banner.svg" alt="Stele — documenti in Markdown, sul tuo Mac" width="100%">
</p>

<p align="center">
  <a href="README.md">English</a> · <strong>Italiano</strong>
</p>

<p align="center">
  <strong>PDF, scansioni, Office e immagini in Markdown pulito.</strong><br>
  Su Apple Silicon, completamente offline.
</p>

<p align="center">
  <a href="https://github.com/Sero3105/stele/actions/workflows/ci.yml"><img alt="CI" src="https://github.com/Sero3105/stele/actions/workflows/ci.yml/badge.svg"></a>
  <a href="https://github.com/Sero3105/stele/releases/latest"><img alt="Release" src="https://img.shields.io/github/v/release/Sero3105/stele?style=flat-square&color=3fb7a6"></a>
  <img alt="macOS · Apple Silicon" src="https://img.shields.io/badge/macOS-Apple%20Silicon-0d1117?style=flat-square&logo=apple&logoColor=white">
  <img alt="Python 3.12" src="https://img.shields.io/badge/python-3.12-0d1117?style=flat-square&logo=python&logoColor=white">
  <img alt="MLX · Metal" src="https://img.shields.io/badge/MLX-Metal-0d1117?style=flat-square">
  <img alt="100% locale" src="https://img.shields.io/badge/100%25-locale-3fb7a6?style=flat-square">
</p>

**Stele** converte PDF, scansioni, documenti Office e immagini in un unico documento
Markdown per file, con immagini, tabelle e metadati. Il risultato è pronto per Obsidian,
VS Code o una pipeline RAG.

Ogni pagina viene letta con il motore più adatto: testo esatto per i PDF digitali, Apple
Vision per le scansioni semplici, modelli visione-linguaggio per tabelle, formule e
scansioni difficili. Niente cloud e niente API: il server ascolta solo su `127.0.0.1`,
i modelli si scaricano una volta e l'app lavora offline entro un budget di memoria definito.

<p align="center">
  <img src="docs/assets/demo.gif" alt="Una cartella trascinata in Stele: cinque documenti convertiti e l'anteprima di un grafico con la sua tabella dei dati" width="100%">
</p>
<p align="center"><em>Una cartella con PDF, scansioni, slide e immagini: conversione in modalità automatica e anteprima del risultato.</em></p>

## Indice

- [Caratteristiche](#caratteristiche)
- [Avvio rapido](#avvio-rapido)
- [Modalità](#modalità)
- [Risultato](#risultato)
- [Formati supportati](#formati-supportati)
- [Come funziona](#come-funziona)
- [Decisioni tecniche](#decisioni-tecniche)
- [Motori e modelli](#motori-e-modelli)
- [Memoria e prestazioni](#memoria-e-prestazioni)
- [Dati, privacy e configurazione](#dati-privacy-e-configurazione)
- [Sviluppo](#sviluppo)
- [Limiti noti](#limiti-noti)
- [Risoluzione dei problemi](#risoluzione-dei-problemi)

## Caratteristiche

- **Routing per pagina** — Un PDF misto (pagine digitali, scansioni e tabelle) usa motori
  diversi pagina per pagina e restituisce comunque un documento unico, in ordine e senza
  duplicati.
- **Il modello grande solo quando serve** — Una scansione di prosa da 12 pagine richiede
  **6 s** in modalità automatica contro i 33 s della lettura completa con il modello più
  accurato, a parità di qualità.
- **Nessun contenuto inventato** — I dati di un grafico vengono estratti solo se ogni valore
  è stampato nell'immagine. I metadati compaiono solo se presenti nel file. Il testo non
  viene mai riscritto.
- **Ripresa automatica** — Ogni pagina completata viene salvata subito: dopo un crash la
  conversione riparte dalla prima pagina mancante. Un errore su un file non blocca gli altri.
- **Memoria sotto controllo** — Budget predefinito di 20 GB, rispettato anche con 900 pagine
  in parallelo (picco misurato: 7,7 GB).

## Avvio rapido

**Requisiti:** Mac con Apple Silicon, [uv](https://docs.astral.sh/uv/) e Command Line Tools
di Xcode (`xcode-select --install`).

```bash
git clone https://github.com/Sero3105/stele.git && cd stele
make install   # ambiente Python 3.12, dipendenze bloccate e helper nativo Apple Vision
make models    # download e verifica dei modelli in ./models (~2,0 GB, unico passo online)
make run       # avvia il server, poi apri http://127.0.0.1:8000
make app       # facoltativo: Stele.app nella barra dei menu, senza terminale
make quick-action  # facoltativo: Finder → clic destro → Azioni rapide → "Converti con Stele"
```

**Stele.app** è un'icona nella barra dei menu: all'avvio fa partire il server e apre il
browser, dal menu apri l'interfaccia, la cartella dei dati o il log, e con *Esci* il server si
ferma. Puoi trascinarla in Applicazioni; se sposti la cartella del progetto, rifai `make app`.

Trascina file o cartelle nella pagina, scegli la modalità e premi **Converti**. Al termine
puoi scaricare l'intero **ZIP** oppure aprire l'anteprima e scaricare il singolo documento.

Da terminale, senza l'app web (stessa struttura dello ZIP):

```bash
.venv/bin/python -m app.convert cartella/ file.pdf --out risultati/ --mode auto [--rag] [--split] [--pages 1-5]
```

L'azione rapida del Finder esegue lo stesso comando sui file selezionati: i risultati vanno in
`Markdown (Stele)` accanto a loro, e dopo non resta nulla in esecuzione.

<details>
<summary><strong>Nota per Safari</strong></summary>

Safari decomprime automaticamente gli ZIP scaricati: in Download può comparire la cartella
al posto dell'archivio. Per conservare il file `.zip`: Safari → Impostazioni → Generali →
disattiva *Apri i file "sicuri" dopo il download*. Per scegliere ogni volta dove salvarlo:
*Posizione download* → *Chiedi per ogni download*.

</details>

## Modalità

| Modalità | Pagine digitali | Pagine scansionate e immagini | Uso consigliato |
|---|---|---|---|
| **Automatica** *(default)* | Docling; PaddleOCR-VL legge le formule in evidenza come LaTeX | Apple Vision → OvisOCR3 per tabelle, formule o testo dubbio → PaddleOCR-VL come seconda lettura se il testo resta scorretto | Uso generale |
| **Veloce** | Docling | Apple Vision; Docling + OcrMac solo se la pagina esce vuota. Mai modelli VLM | Molti documenti semplici |
| **Avanzata** | Docling; PaddleOCR-VL legge le formule in evidenza come LaTeX | OvisOCR3 su tutte le pagine; PaddleOCR-VL come seconda lettura se il testo resta scorretto | Scansioni con molte tabelle o formule |

Benchmark sulle stesse 31 pagine di prova (dataset sintetico, MacBook Pro M4 Pro 24 GB):

| Modalità | Tempo | CER medio | Picco memoria |
|---|---:|---:|---:|
| Veloce | 19 s | 2,12% | 2,3 GB |
| **Automatica** | **43 s** | **0,02%** | 4,9 GB |
| Avanzata | 67 s | 0,01% | 4,9 GB |

## Risultato

<p align="center">
  <img src="docs/assets/screenshot-preview.png" alt="Anteprima del documento convertito con grafico e tabella dei dati" width="88%">
</p>
<p align="center"><em>Anteprima del documento: grafico originale e tabella dei dati estratti dall'immagine.</em></p>

```text
conversione.zip
├── README.txt                  elenco dei documenti ed eventuali errori
├── relazione/
│   ├── relazione.md            un documento per file sorgente
│   ├── assets/grafico_001.png  immagini collegate con percorsi relativi
│   ├── assets/tabella_001.csv  ogni tabella anche in CSV
│   ├── metadata.json           sorgente, formato, pagine, modalità, lingua, durata
│   └── chunks.jsonl            sezioni con le pagine di origine (solo con l'opzione RAG)
└── archivio/scansione/…        le cartelle caricate mantengono la loro struttura
```

- **Markdown uniforme** con qualsiasi motore: titoli senza salti di livello, paragrafi e
  tabelle spezzati tra pagine ricomposti, numeri di pagina e intestazioni ripetute rimossi,
  elenchi, tabelle e formule `$$…$$` in un'unica forma. Titolo, autore e data diventano
  front matter YAML (le "proprietà" di Obsidian) solo se presenti nel file. I file Markdown
  vengono pubblicati così come sono: front matter, callout e checkbox restano intatti.
- **Tabelle** — Le tabelle scansionate vengono lette intere da OvisOCR3, struttura e testo in
  un solo passaggio (10 tabelle di prova su 10 esatte, scansioni degradate a 100 dpi comprese).
- **Formule** — Le formule in evidenza dei PDF digitali vengono ritagliate dalla pagina e
  lette come LaTeX da PaddleOCR-VL; il testo intorno resta lo strato di testo esatto del PDF.
- **Opzione RAG** — `<!-- pagina N -->` dove inizia ogni pagina (invisibile nella resa) e
  `chunks.jsonl`: una riga per sezione con il percorso dei titoli, il testo, le pagine di
  origine e i motori che le hanno lette, pronta per un indice di ricerca senza rifare il
  chunking.
- **Grafici** — L'immagine viene sempre conservata; la tabella dei dati compare solo quando
  ogni valore è leggibile nel grafico.
- **Office** — PPTX: una sezione per slide con le note del relatore. XLSX: una sezione per
  foglio, formule con i valori calcolati e celle unite in `metadata.json`.
- **ZIP in streaming** — L'archivio viene generato nella risposta HTTP: nessun file
  intermedio su disco e nessun archivio da ripulire.

Nell'interfaccia:

- **Pagine da controllare** — L'anteprima elenca le pagine il cui testo resta dubbio o che
  sono state rilette, con il motivo; un clic mostra la pagina originale accanto al Markdown.
- **Pagina originale a fianco** — Per PDF e immagini, l'immagine della pagina accanto al
  testo convertito (allineati pagina per pagina con l'opzione RAG).
- **Riprova e riconverti** — Riprova un file in errore o riconverti in Avanzata un file
  completato partendo dall'originale caricato, senza caricarlo di nuovo.
- **Già convertito** — Un file identico a uno già convertito con le stesse opzioni (stesso
  SHA-256) riceve una copia di quel risultato invece di una nuova conversione.
- **Ricerca** — Ricerca full-text (SQLite FTS5, accenti ignorati) in tutti i documenti
  convertiti; *Conserva* esclude una conversione dalla pulizia dopo 7 giorni.
- **Correzione a mano** — *Modifica* apre il Markdown accanto alla pagina originale; il
  salvataggio aggiorna indice di ricerca, CSV delle tabelle e chunk. *Copia* copia tutto il
  documento.
- **Giudizio sul risultato** — *Buono* lo conferma; *Così così* rilegge le pagine dubbie (tutte,
  se non ce ne sono) con il motore successivo più forte, riusando le altre pagine dai
  checkpoint; *Da rifare* riconverte in Avanzata, o con il motore successivo su tutte le pagine se era già
  Avanzata. La versione sostituita resta: *Confronta* mostra le differenze riga per riga e
  permette di tornare indietro. Se la riconversione fallisce, resta il risultato precedente.
- **Opzioni** — *Dividi in capitoli*: una nota per capitolo in `capitoli/` più una nota indice
  con i `[[wiki-link]]`; *Solo alcune pagine*: per esempio `1-5, 8`. Ogni documento riceve le
  proprietà per Obsidian e Synapse (`source`, `pages`, `language`, `converted`, `tags: [stele]`).
- **Notifica** — Quando una conversione finisce mentre la scheda è in secondo piano.

## Formati supportati

| Categoria | Formati |
|---|---|
| PDF | Digitali, scansionati, misti, multipagina, con tabelle, formule, grafici o due colonne |
| Office | DOCX, PPTX, XLSX · DOC, RTF, ODT tramite `textutil` di macOS |
| Testo | HTML, CSV, TXT, Markdown (incluse le immagini collegate accanto al file) |
| Libri e posta | EPUB senza DRM (capitoli in ordine di lettura, con le immagini) · EML (intestazione, testo, allegati convertiti come documenti a parte) |
| Immagini | PNG, JPG, TIFF (anche multipagina), BMP |

> PPT, XLS, ODP e ODS richiedono LibreOffice (`brew install --cask libreoffice`).
> Senza LibreOffice, l'app segnala chiaramente il formato non disponibile.

## Come funziona

```mermaid
flowchart LR
    F([file]) --> A{analisi<br>per pagina}
    A -- digitale --> D[Docling<br>testo esatto]
    A -- scansione --> V[Apple Vision]
    V -- tabelle · formule ·<br>testo dubbio --> O[OvisOCR3]
    O -- testo ancora<br>scorretto --> P[PaddleOCR-VL 1.6<br>seconda lettura]
    D --> M[assemblaggio e<br>normalizzazione]
    V --> M
    O --> M
    P --> M
    M --> Z([nome.md · assets/ · metadata.json])
```

Una pagina viene riletta solo se il controllo qualità lo richiede, al massimo una volta
per motore. Il controllo analizza il testo prodotto — dizionario italiano/inglese di macOS,
caratteri spazzatura e cicli di ripetizione tipici dei VLM — invece di fidarsi della
"confidence" dichiarata dai motori: Docling, ad esempio, assegnava 1,0 a una pagina con
il 20% di caratteri sbagliati.

I file vengono distribuiti a turno tra i caricamenti: un file inviato dopo una cartella di 25
parte al primo worker libero, invece di aspettare l'intera cartella.

## Decisioni tecniche

Ogni scelta è stata misurata, non presunta: stessa macchina (M4 Pro, 24 GB), stesso dataset.
Metodo e tabelle complete in [benchmarks/REPORT.md](benchmarks/REPORT.md).

| Decisione | Al posto di | Misura |
|---|---|---|
| Controllo qualità sul testo prodotto | Fidarsi della confidence dei motori | Docling dichiarava `ocr_score` 1,0 su una pagina con il 20% di caratteri sbagliati |
| Modello grande solo sulle pagine che ne hanno bisogno | VLM su ogni pagina | Scansione di prosa da 12 pagine: **6,0 s invece di 32,9 s** (5,5×), CER 0 in entrambi i casi |
| OvisOCR3 come VLM principale per le scansioni (ott. 2026) | Prima PaddleOCR-VL, ultimo GLM-OCR | 12 file di prova: CER **0–0,14%** contro 0–6,7% (PaddleOCR-VL) e 0,1–3,8% sulle scansioni (GLM-OCR), tabelle 10/10 contro 9/10 e 4/10, stessi ~2,2 s/pagina, metà del disco di GLM-OCR |
| Pesi MLX 4-bit | Modelli originali | CER entro ±0,5 punti, −1,1 GB (PaddleOCR-VL), OvisOCR3 da 1,7 GB a 0,6 GB, 20–40% più veloci |
| Budget sul *phys_footprint* del kernel | RSS | L'RSS non vede i buffer Metal/MLX; così 900 pagine in parallelo restano a 7,7 GB su 20 |

## Motori e modelli

| Motore | Ruolo | Runtime | Disco |
|---|---|---|---:|
| [Docling](https://github.com/docling-project/docling) 2.145 (layout Heron + TableFormer) | PDF digitali, Office, HTML | torch / MPS | 505 MB |
| Apple Vision (`RecognizeDocumentsRequest`, helper Swift) | Scansioni semplici | Neural Engine | di sistema |
| OcrMac (Apple Vision via pyobjc) | Testo nelle immagini dentro Docling | Neural Engine | di sistema |
| [PaddleOCR-VL 1.6](https://huggingface.co/PaddlePaddle/PaddleOCR-VL-1.6) 4-bit + PP-DocLayoutV3 | Seconda lettura, dati dei grafici, formule dei PDF digitali | [MLX](https://github.com/ml-explore/mlx) / Metal | 936 MB |
| [OvisOCR3](https://huggingface.co/ATH-MaaS/OvisOCR3) 4-bit (convertito in locale), pagina a 1600 px | Tabelle, formule, scansioni difficili | MLX / Metal | 622 MB |

Le versioni quantizzate sono state scelte dopo una misurazione contro gli originali:
stessa qualità, circa 1 GB in meno e maggiore velocità. Tutti i pesi stanno in `models/`
con revisioni fissate.

```bash
.venv/bin/python -m app.models status           # modelli installati, dimensioni e integrità
.venv/bin/python -m app.models download [key]   # scarica i mancanti (verifica prima lo spazio)
.venv/bin/python -m app.models prune [--yes]    # rimuove i modelli non necessari (default: solo elenco)
```

## Memoria e prestazioni

Ogni motore dichiara il proprio costo misurato e richiede un *lease* prima di lavorare.
Parte solo se il **phys_footprint** reale — che, a differenza dell'RSS, include i buffer
Metal/MLX — più il costo del lavoro resta sotto l'85% del budget e macOS ha memoria libera
sufficiente; altrimenti il lavoro attende in coda. I modelli inattivi vengono scaricati per
liberare spazio e ogni motore mantiene un solo set di pesi: Docling serve fino a 3 lavori
dalla stessa istanza.

| Scenario (budget 20 GB) | Tempo | Picco con processi figli |
|---|---:|---:|
| PDF da 100 pagine | 60 s | 6,2 GB |
| PDF da 500 pagine | 277 s | 6,2 GB |
| 100 + 300 + 500 pagine in parallelo | 305 s | 7,7 GB |

Il pannello **Risorse** mostra memoria del processo e dei processi figli, uso MLX e
Docling, picco, budget, CPU e GPU (dal registro IOKit, senza privilegi). Ciò che non è
misurabile viene indicato come "Non disponibile", mai stimato.

## Dati, privacy e configurazione

Nulla viene scritto nella cartella del progetto. I dati si trovano in
`~/Library/Application Support/Stele` (oppure nella cartella indicata da `STELE_STORAGE`):

| Cartella | Contenuto |
|---|---|
| `uploads/` | File originali caricati |
| `work/` | Checkpoint per pagina e report interni (mai inclusi nello ZIP) |
| `results/` | Documenti finali |
| `jobs.sqlite3` | Stato dei lavori |

Ogni pagina completata viene salvata con scrittura atomica. Le conversioni più vecchie
di 7 giorni vengono eliminate automaticamente, mai mentre sono in corso o in download, e mai
se conservate.

| Variabile | Default | Descrizione |
|---|---|---|
| `STELE_MEMORY_BUDGET_GB` | `20` | Tetto di memoria dell'intera app |
| `STELE_WORKERS` | `4` | File elaborati in parallelo (limite superiore; decide la memoria) |
| `STELE_PORT` | `8000` | Porta del server locale |
| `STELE_STORAGE` | `~/Library/Application Support/Stele` | Cartella dei dati |
| `STELE_RETENTION_DAYS` | `7` | Giorni di conservazione delle conversioni |

## Sviluppo

```text
app/
  main.py          API FastAPI e frontend statico
  convert.py       conversione batch da riga di comando (usata anche dall'azione rapida del Finder)
  jobs.py          lavori su SQLite, scheduler, ripresa, riuso, indice di ricerca, pulizia
  pipeline.py      un file: analisi → routing → motori → qualità → assemblaggio → pubblicazione
  router.py        politica di routing (funzioni pure)
  markdown.py      assemblaggio delle pagine e normalizzazione del Markdown
  charts.py        dati dei grafici, solo se verificabili
  checkpoint.py    checkpoint per pagina, scritture atomiche, lock
  export.py        ZIP in streaming
  resources.py     budget di memoria, lease, residenza dei modelli
  models.py        registro, download, verifica e pulizia dei modelli
  engines/         Docling, Apple Vision, VLM su MLX
native/            helper Swift per Apple Vision, app nella barra dei menu, azione rapida del Finder
frontend/          HTML, CSS e JS senza dipendenze esterne
benchmarks/        dataset generato, benchmark, REPORT.md
tests/             231 test: unit, router, Markdown, grafici, pipeline, API/ZIP,
                   kill -9 e ripresa, browser (Chrome e WebKit)
```

```bash
make test                                          # suite completa
.venv/bin/python -m pytest tests/test_browser.py   # interfaccia in Chrome e WebKit (Playwright)
make bench                                         # benchmark di motori, modelli e scheduler
```

La CI esegue l'intera suite, modelli compresi, su un runner GitHub con Apple Silicon
(`macos-26`).

Scelte tecniche, misure e limiti sono documentati in
[benchmarks/REPORT.md](benchmarks/REPORT.md).

## Limiti noti

- Le misure di qualità provengono da un **dataset sintetico** (pagine generate e degradate
  artificialmente, in italiano e inglese): servono a confrontare motori e configurazioni,
  non a garantire la qualità su documenti reali.
- Dai grafici senza valori stampati non vengono estratti dati, perché le barre andrebbero
  stimate.
- Le formule nel testo dei PDF digitali restano testo; quelle in evidenza e quelle nelle
  scansioni diventano LaTeX.
- Il livello dei titoli dipende dal motore che legge la pagina: il normalizzatore elimina
  i salti, ma non promuove titoli.
- Per DOCX, PPTX e XLSX la ripresa dopo un crash avviene per file, non per pagina.
- L'interfaccia è testata su Chrome e WebKit (il motore di Safari), non sull'app Safari.

## Risoluzione dei problemi

| Problema | Soluzione |
|---|---|
| Avviso "alcuni modelli non sono installati" | `make models`, oppure `make -C native` per l'helper Apple Vision |
| "Il formato .xls richiede LibreOffice" | `brew install --cask libreoffice`, poi riavvia l'app |
| Conversioni in coda che non partono | Memoria occupata da altre app: la coda riparte automaticamente |
| "Spazio su disco insufficiente" | Servono almeno 2 GB liberi; elimina le conversioni vecchie |
| Porta già in uso | `STELE_PORT=8010 make run` |
| Test browser saltati | `.venv/bin/playwright install webkit` (Chrome di sistema viene usato direttamente) |

## Ringraziamenti

Stele si appoggia a [Docling](https://github.com/docling-project/docling),
[PaddleOCR-VL](https://github.com/PaddlePaddle/PaddleOCR),
[OvisOCR3](https://huggingface.co/ATH-MaaS/OvisOCR3), [MLX](https://github.com/ml-explore/mlx),
[mlx-vlm](https://github.com/Blaizzy/mlx-vlm) e al framework Vision di Apple.
I modelli mantengono le rispettive licenze (Apache-2.0).
