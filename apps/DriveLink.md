# DriveLink
Snapshot 2026-12-11 — dati GitHub verificati.
- [Repository](https://github.com/Archimede-Automotive/DriveLink) — main, HEAD e5aebc8e4d1dc8f3faba56f980819e7fa6adf24a.
- [Release v0.2.1](https://github.com/Archimede-Automotive/DriveLink/releases/tag/v0.2.1) — APK presente: DriveLink-0.2.1-test.apk.
- [Ultimo run rilevato](https://github.com/Archimede-Automotive/DriveLink/actions/runs/48566522815) — success, SHA 19b634767a8d5ffde7caacb9ff43c2a8a29c2c6f. Non assumere che coincida con HEAD o tag.

## Requisiti, decisioni e attività da verificare
Bluetooth e telefonia; app autonoma, non duplicare launcher. Integrare stato telefono e musica Bluetooth in DriveHome/DriveWave; verificare effettivo supporto QS8 e gestione chiamate.

Fonte: contesto chat accessibile 8–11 dicembre 2026; verificare stato attuale del codice e integrare informazioni dalle chat originali. Test fisico, firma e backup non verificati in questa sessione. Aggiornare con prossima attività, test e commit dopo ogni modifica.

## 27/12/2026 — NWD G5, candidato adattivo 0.2.2
Baseline verificata [AUTORADIO_SPECIFICATIONS.md](../AUTORADIO_SPECIFICATIONS.md): OSSURET NWD G5 768×1024 mdpi, Android 13 API33, RAM 4 GB, storage 64 GB; task Freeform sperimentale 768×816 [0,48][768,864], non viewport garantito. Design GT Premium B 0.1.2 congelato; Bluetooth, Musica, Telefono, Impostazioni, niente Home. Pause funzionale del 09/12 invariata: Samsung S25 FE A2DP uscita/headset locali e refresh al resume verificati, foreground e profili riceventi non verificati.
IMPLEMENTATO su [PR #2](https://github.com/Archimede-Automotive/DriveLink/pull/2), branch feature/nwd-g5-adaptive-20261227, commit 13fd29cb937768d1b5b0c24c451f0ab5acdee024 (0.2.2/code6): viewport Compose dopo safeDrawingPadding, breakpoint dp/font scale, header e dock scrollabili solo quando necessario, dock reflow, titoli/stati/righe/segmenti e player adattivi, testo dialoghi scrollabile, resizeableActivity/adjustResize, stato tab/scroll/segmento salvato, nessun restore report o sessioni diagnostiche. Nessun nuovo permesso runtime, comando/profilo Bluetooth, modifica palette/icone/firma/segreti o app sorelle. PR #1 privacy draft separata, non integrata.
CI [52091654551](https://github.com/Archimede-Automotive/DriveLink/actions/runs/52091654551) FAILURE sul candidato, job 161071654407 senza steps, log 404 BlobNotFound; browser non autenticato restituisce 404. Causa non determinabile; nessun rerun alla cieca, nessun gate rimosso. Aggiunti test policy e smoke UI API33 per due dimensioni logiche (non Freeform OEM), non attestati eseguiti. Main e5aebc8e e [v0.2.1](https://github.com/Archimede-Automotive/DriveLink/releases/tag/v0.2.1) con APK/checksum rimangono invariati. Nessun merge, nuova release, collaudo grafico o prestazionale.
PROSSIMO: acquisire annotazione/errore del run, correggere causa verificata, CI verde prima di merge e release firmata via pipeline esistente. Poi utente testa fullscreen/Freeform effettivo, resize, font, touch, dialoghi, stato/IME e performance, Samsung regressione; report anonimo e verifica audio OEM a veicolo fermo prima di 0.3.0. Nessuna approvazione grafica implicita.
