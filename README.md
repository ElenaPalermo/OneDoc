# OneDoc

Visualizzatore di documenti offline per Android: PDF, DOCX, DOC, XLSX, XLS, CSV, TXT e XML — senza Internet, senza registrazione e senza pubblicità.

<a href="https://play.google.com/store/apps/details?id=io.doccraftstudio.onedoc">
  <img src="https://play.google.com/intl/en_us/badges/static/images/badges/it_badge_web_generic.png" height="80" alt="Disponibile su Google Play">
</a>

**[Scarica OneDoc da Google Play](https://play.google.com/store/apps/details?id=io.doccraftstudio.onedoc)**

<p>
  <img src="play/screenshots/it/01_library.png" width="180" alt="Libreria">
  <img src="play/screenshots/it/02_pdf.png" width="180" alt="PDF">
  <img src="play/screenshots/it/04_docx.png" width="180" alt="DOCX">
  <img src="play/screenshots/it/05_xlsx.png" width="180" alt="XLSX">
</p>

## Stato del progetto

- **Versione:** 1.0.0 (`versionCode` 1), Android 8.0+ (minSdk 26, targetSdk 37).
- **Sviluppo:** tutte le funzionalità previste sono implementate e verificate su emulatori Android 8.0, 14 e 17.
- **Pubblicazione:** disponibile su Google Play, dopo i test interni e chiusi.
- **Google Play:** https://play.google.com/store/apps/details?id=io.doccraftstudio.onedoc
- **Repository:** https://github.com/ElenaPalermo/OneDoc
- **Informativa sulla privacy:** https://elenapalermo.github.io/OneDoc/privacy.html

## Descrizione

### Obiettivi
- Aprire qualsiasi documento comune direttamente sul telefono, anche senza connessione: il 100 % delle funzioni è disponibile offline.
- Essere proposta come app di visualizzazione per gli allegati di email e app di messaggistica («Apri con» / «Condividi»).
- Aprire velocemente anche file grandi: PDF ed Excel da 50–100 MB in 2–3 secondi, senza scatti nelle tabelle grandi.
- Privacy: l'app non richiede il permesso `INTERNET` e accede solo ai file e alle cartelle scelti dall'utente.

### Funzionalità principali
- **Libreria:** cartelle e singoli file aggiunti dall'utente, scansione automatica all'avvio, schede «Libreria» e «Recenti», vista a elenco o a griglia con miniature dei PDF, ricerca istantanea per nome, filtro per tipo, ordinamento per data, nome o dimensione; rinomina, elimina, condividi, «Apri con».
- **PDF:** vai a pagina (cursore o numero), indice interattivo, ricerca nel testo con evidenziazione, PDF protetti da password, zoom nitido.
- **DOCX, DOC, TXT, XML:** testo adattato alla larghezza dello schermo, scelta di carattere, dimensione e interlinea, titoli, elenchi, tabelle e immagini, indice dai titoli. L'XML è formattato con rientri e tag colorati; un XML danneggiato si apre come testo con un avviso. Codifica rilevata automaticamente (UTF-8, UTF-16, Windows-1251).
- **XLSX, XLS, CSV:** schede dei fogli, formattazione di numeri, date e percentuali come nel file, riga di intestazione bloccata, zoom della griglia, ricerca nelle celle; i fogli grandi compaiono prima della fine del caricamento (1 milione di righe: prime righe in ~0,2 s).
- **Comune a tutti i visualizzatori:** posizione di lettura salvata automaticamente, segnalibri, temi chiaro / scuro / seppia, modalità a schermo intero (tocco al centro), pinch-to-zoom, verticale e orizzontale.
- **Lingue dell'interfaccia:** italiano, inglese e russo, con scelta della lingua nell'app.

## Architettura

- **Stack:** Kotlin, Jetpack Compose + Material 3 (Dynamic Color su Android 12+), Coroutines e Flow, Room, DataStore, Navigation Compose con route tipizzate.
- **Pattern:** MVVM + Clean Architecture, dependency injection manuale (`AppContainer`, senza Hilt).

```
app/src/main/java/io/doccraftstudio/onedoc/
├── domain/   modelli, interfacce dei repository, use case
├── data/     Room, archiviazione SAF, DataStore, miniature PDF, repository
├── reader/   motori dei formati: pdf, docx, doc, xlsx, xls, csv, txt, xmldoc
├── ui/       schermate Compose: home, library, recent, incoming, viewer, theme
└── di/       AppContainer
```

- **Lettura dei formati:**
  - PDF — Pdfium (rendering, indice, ricerca con coordinate, password), cache LRU delle pagine;
  - DOCX e XLSX — parser propri in streaming (ZIP + parser XML byte per byte), senza Apache POI completo;
  - DOC e XLS — Apache POI (HWPF / HSSF), solo per i formati binari vecchi;
  - CSV — parser proprio con rilevamento di separatore e codifica.
- **Fogli grandi:** le righe vengono scritte in un file binario temporaneo con indice degli offset; la griglia legge solo le finestre di righe visibili, quindi la memoria resta contenuta (~120 MB per 1 milione × 10 celle).
- **Documenti a scorrimento:** TXT, DOCX, DOC e XML vengono convertiti in un modello comune (`FlowDocument`: paragrafi, righe di tabella, immagini) mostrato da un `LazyColumn`.

## Interfaccia utente

- Material Design 3, schermo edge-to-edge, layout adattivo: dai 600 dp le schede passano a `NavigationRail`.
- Il visualizzatore ha barre sovrapposte al documento, che si nascondono con un tocco al centro insieme alle barre di sistema.
- I temi di lettura sono separati dal tema dell'app.
- Supporto completo del formato orizzontale e della rotazione, con conservazione della posizione.

## Gestione dei dati

- **Accesso ai file:** solo Storage Access Framework — cartelle con `OpenDocumentTree` e permessi persistenti, file singoli con `OpenMultipleDocuments`; nessun `MANAGE_EXTERNAL_STORAGE`.
- **File in arrivo:** gli URI temporanei di email e messaggistica vengono copiati nella memoria interna, così «Recenti» e la posizione di lettura funzionano anche dopo.
- **Room:** libreria, cronologia, posizioni di lettura, segnalibri, cartelle; schemi esportati in `app/schemas/`.
- **DataStore:** impostazioni dell'utente (tema, carattere, vista della libreria).
- **Backup Android:** solo le impostazioni, non il database né le copie degli allegati.
- I documenti non lasciano mai il dispositivo: nessuna raccolta né trasmissione di dati.

## Integrazione API

L'app non usa API di rete né servizi esterni. Si integra con le API della piattaforma Android:
- **Intent framework:** filtri `VIEW` e `SEND` con i tipi MIME di tutti i formati, per comparire in «Apri con» e «Condividi» di Gmail, Telegram, WhatsApp, Chrome e dei file manager;
- **Storage Access Framework** e `DocumentsContract` per leggere, rinominare ed eliminare i file;
- **`FileProvider`** per condividere le copie interne;
- **`LocaleManager`** (Android 13+) per la lingua dell'app, anche dalle impostazioni di sistema.

## Compilazione

Requisiti: Android Studio con JDK 17+, Android SDK 37.

```bash
./gradlew :app:assembleDebug        # APK di debug
./gradlew :app:testDebugUnitTest    # test unitari (JVM)
./gradlew :app:bundleRelease        # AAB di release (R8 attivo)
```

La firma di release legge le credenziali da `~/.gradle/gradle.properties` (`ONEDOC_UPLOAD_*`); senza di esse il release viene compilato non firmato. Il Baseline Profile (modulo `:baselineprofile`) riduce l'avvio a freddo di circa il 10 %.
