# Stato verificato — 2026-12-11
Tutte le repository ufficiali accessibili in lettura/scrittura; branch predefinito main. Snapshot, non garanzia di stato futuro.

| App | Release non draft | APK presente | HEAD main | Ultimo run rilevato |
|---|---|---|---|---|
| DriveHome | [v0.5.27](https://github.com/Archimede-Automotive/DriveHome/releases/tag/v0.5.27) | DriveHome-0.5.27-test.apk | [87c2006b](https://github.com/Archimede-Automotive/DriveHome/commit/87c2006be1f64b6fea3bac95bdb73bf8a36535ad) | [success](https://github.com/Archimede-Automotive/DriveHome/actions/runs/48796292680) |
| DriveNav | [v0.3.21](https://github.com/Archimede-Automotive/DriveNav/releases/tag/v0.3.21) | DriveNav-0.3.21-test.apk | [4ab9d692](https://github.com/Archimede-Automotive/DriveNav/commit/4ab9d6926d6e48e6ebd5166c0ff97c6d417ddaa9) | [success](https://github.com/Archimede-Automotive/DriveNav/actions/runs/48814603729) |
| DriveWave | [v0.3.12-debug](https://github.com/Archimede-Automotive/DriveWave/releases/tag/v0.3.12-debug) | DriveWave-v0.3.12-debug.apk | [e7c19cfe](https://github.com/Archimede-Automotive/DriveWave/commit/e7c19cfe5096095cc8ed2a5fab2b424b4d97c0a9) | [success](https://github.com/Archimede-Automotive/DriveWave/actions/runs/48742520226) |
| DriveRoad | [v0.1.5](https://github.com/Archimede-Automotive/DriveRoad/releases/tag/v0.1.5) | DriveRoad-0.1.5-test.apk | [c509f961](https://github.com/Archimede-Automotive/DriveRoad/commit/c509f961d2f753b7548d3d81c300dc97a1ce6193) | [success](https://github.com/Archimede-Automotive/DriveRoad/actions/runs/48814574307) |
| DriveLink | [v0.2.1](https://github.com/Archimede-Automotive/DriveLink/releases/tag/v0.2.1) | DriveLink-0.2.1-test.apk | [e5aebc8e](https://github.com/Archimede-Automotive/DriveLink/commit/e5aebc8e4d1dc8f3faba56f980819e7fa6adf24a) | [success](https://github.com/Archimede-Automotive/DriveLink/actions/runs/48566522815) |
| DriveCAN | [v0.2.1](https://github.com/Archimede-Automotive/DriveCAN/releases/tag/v0.2.1) | DriveCAN-0.2.1-test.apk | [20fba91a](https://github.com/Archimede-Automotive/DriveCAN/commit/20fba91a6c80ae24fb1ce8343d6537e37ae25544) | [success](https://github.com/Archimede-Automotive/DriveCAN/actions/runs/48819424181) |

CI verde indica esito dell'esecuzione riportata, non collaudo fisico né equivalenza con HEAD/tag. Vedi schede per SHA CI. Non verificati firma binaria, installabilità, backup effettivo, associazione release/commit e test QS8. DriveEcosystem HEAD da1957fb63d0a36ed6bb15110e92899fc4e84156; messaggio docs: record fast rerouting, portrait PiP and audio candidates. Priorità e anomalie nelle schede app.

## Aggiornamento di continuità — 2026-12-11, 17:19 CET
Verifica live: HEAD main e ultime release non draft con APK di tutte le sei app confermano la tabella precedente. Per Home/Nav/Road verificati anche i run esatti di release e le note pubblicate:
| App | Branch della build | SHA della release | CI |
|---|---|---|---|
| Home 0.5.27 | release/0.5.27-central-road | b9b0e53c0a321aa50a1f7e15caf66c5812d2076c | [48796292680 success](https://github.com/Archimede-Automotive/DriveHome/actions/runs/48796292680) |
| Nav 0.3.21 | feature/viewport-points-20261211 | e5aa69e9788676024b00ec535e33ceca9483ec81 | [48814603729 success](https://github.com/Archimede-Automotive/DriveNav/actions/runs/48814603729) |
| Road 0.1.5 | audit/releases-only-20261211 | 40ae565265f02a697f7cddb3919db7c8f581cd8e | [48814574307 success](https://github.com/Archimede-Automotive/DriveRoad/actions/runs/48814574307) |
Le 0.3.21/0.1.5, pubblicate dopo il precedente test coordinato 0.3.20/0.1.4, aggiungono interrogazione cartografica per area visibile indipendente dal GPS, con archivi preservati, secondo le note di release; non sono un collaudo fisico. Home rimane 0.5.27. Confermati target release Wave 0.3.12-debug d68c75dda3ffb8a9cb3f53acc85f7e2798a76d75, Link 0.2.1 ba1b4f5493a534a554a7303935a74e8277a99d5a, CAN 0.2.1 20fba91a6c80ae24fb1ce8343d6537e37ae25544; i loro run già censiti non sono stati rieseguiti. Non dedurre merge su main da una release. Nessuna conferma di installazione delle release coordinate da parte dell'utente. Dettagli tecnici e storico nelle schede app; retest in TESTING.

## Avanzamento sviluppo post-collaudo — 11/12/2026
Release installabili già pubblicate invariate: Home 0.5.27, Road 0.1.5, Nav 0.3.21. Candidati nuovi su branch separati dalle release e da main:
| App | Branch | HEAD candidato | CI al momento della verifica |
|---|---|---|---|
| DriveRoad | feature/road-diagnostics-20261211 | b0b00b0dbc14656e07c1142587fd8324e2194e33 | [Foundation 48830172239 success](https://github.com/Archimede-Automotive/DriveRoad/actions/runs/48830172239), [Android 48830172204 in corso](https://github.com/Archimede-Automotive/DriveRoad/actions/runs/48830172204) |
| DriveNav | feature/road-diagnostics-reroute-20261211 | 4c61c759233ac9d200957a901e3bc2b967a12353 | [Android 48830815526 pending](https://github.com/Archimede-Automotive/DriveNav/actions/runs/48830815526) |
| DriveHome | feature/road-diagnostics-20261211 | fa4d45acec1cf405f7fc7ad8877465eb42ca3550 | [Android 48830007220 success](https://github.com/Archimede-Automotive/DriveHome/actions/runs/48830007220) |
Nessuna nuova APK/release ancora autorizzata. Verificare esiti esatti HEAD prima di release coordinate. Nessun merge main, modifica chiavi o segreti. Priorità problemi collaudo; grafica originale Nav/Road non acquisita.

### DriveCAN aggiornamento 2026-12-11
HEAD main [e760f927](https://github.com/Archimede-Automotive/DriveCAN/commit/e760f927308543573aa9884ca9f3aa04921ed5f9), candidato 0.2.2 dashboard GT, [CI in_progress](https://github.com/Archimede-Automotive/DriveCAN/actions/runs/48833658227); ultima release APK verificata v0.2.1 al momento di questo aggiornamento. Non dichiarare 0.2.2 pubblicata prima di verificare release e asset. QA fisica aperta.

### DriveCAN — verifica successiva 11/12/2026
[Release v0.2.2](https://github.com/Archimede-Automotive/DriveCAN/releases/tag/v0.2.2) pubblicata con APK e checksum, main/tag e760f927308543573aa9884ca9f3aa04921ed5f9, [CI success](https://github.com/Archimede-Automotive/DriveCAN/actions/runs/48833658227); QA QS8 aperta. Candidato OBD su branch fix/obd-complete-response-20261211, a68dddc463b86db87db04dc58c2814c70a3890d9, [PR #1](https://github.com/Archimede-Automotive/DriveCAN/pull/1), CI non ancora rilevata; non mergiato, nessuna nuova release.

### DriveCAN — ripresa 2026-12-11 19:55 CET
v0.2.2 ancora ultima prerelease con APK e checksum, CI/tag confermati. PR #1 OBD CI success e mergiata su main c63486c1def0bb24328429c69ab2207c96d3ba3a, [CI main 48852894725](https://github.com/Archimede-Automotive/DriveCAN/actions/runs/48852894725) in_progress. Candidato 0.2.3 UI compatta, [PR #2](https://github.com/Archimede-Automotive/DriveCAN/pull/2) branch fix/gt-portrait-layout-20261211 HEAD 1297aae4489b18471406e8a7180950c4c43a9ab0, [CI 48853062244](https://github.com/Archimede-Automotive/DriveCAN/actions/runs/48853062244) pending; nessun merge #2 o release 0.2.3. Vedi apps/DriveCAN.md e TESTING.md. Nessuna modifica alle altre app.

### DriveCAN — aggiornamento 2026-12-12
v0.2.2 ultima prerelease verificata con APK/checksum; main c63486c1 CI 48852894725 success; PR #2 precedente HEAD 1297aae4 CI 48853062244 success. Nuove richieste utente implementate su branch fix/gt-portrait-layout-20261211, HEAD bfce1df994019a0cd8ea8322a113e0b75d951e0f (0.2.3, code 5), [CI 48965339352](https://github.com/Archimede-Automotive/DriveCAN/actions/runs/48965339352) in_progress. Non ancora mergiata/pubblicata. QA fisica e visiva aperta; dettagli apps/DriveCAN.md. Nessuna modifica altre app.

## DriveCAN — 2026-12-12, integrazione 0.2.3
PR #2 mergiata in main [merge 7964b2a5](https://github.com/Archimede-Automotive/DriveCAN/commit/7964b2a581ff5b28a007bd61f5b938131ccad199), candidato bfce1df994019a0cd8ea8322a113e0b75d951e0f, 0.2.3/code 5; CI candidato 48965339352 success. IN CORSO/DA VERIFICARE: [CI main 48969395061](https://github.com/Archimede-Automotive/DriveCAN/actions/runs/48969395061) sul commit 7964b2a581ff5b28a007bd61f5b938131ccad199, stato in_progress/non concluso; test/lint/build non ancora confermati, firma/pin non ancora confermati, release e tag/asset 0.2.3 non ancora verificati. Non dichiarare APK 0.2.3 disponibile prima del readback.
QA fisica non chiusa; v0.2.2 preservata. Dettagli apps/DriveCAN.md e TESTING.md.

## DriveCAN — 2026-12-12, release 0.2.3 pubblicata
COMPLETATO: prerelease firmata [v0.2.3](https://github.com/Archimede-Automotive/DriveCAN/releases/tag/v0.2.3) non draft, pubblicata 2026-12-12T11:38:02Z; tag e main di integrazione 7964b2a581ff5b28a007bd61f5b938131ccad199, APK DriveCAN-0.2.3-test.apk 8776998 byte e checksum DriveCAN-0.2.3-test.apk.sha256 presenti; digest GitHub sha256:09e64cab5006302f3179985ee88e73718e7cc9290ed40c3ce20fbaf1fad7837a. [CI 48969395061](https://github.com/Archimede-Automotive/DriveCAN/actions/runs/48969395061) completed/success; test unitari, lint, assembleRelease, permessi, firma permanente/pin, checksum e pubblicazione tutti success. Actions Artifacts: 0. PASS: mirror privato Google Drive verificato dal log CI (12/12/2026 12:38:50 CET), SHA256 09e64cab5006302f3179985ee88e73718e7cc9290ed40c3ce20fbaf1fad7837a identico al digest APK GitHub; nessuna verifica indipendente via account Drive eseguita. Nessuna verifica binaria locale indipendente o collaudo hardware eseguiti. v0.2.2 non sovrascritta.
Prossimo: installazione in-place senza cancellare dati, screenshot QS8 da fermi, verificare fascia assente, assenza scroll, nove card uniformi, Chilometraggio intero, unità/valori, stato, dock, impostazioni, altre sezioni, proporzioni e font scale, misure non disponibili. Mantenere anomalia grafica APERTA fino all'accettazione; CAN/OBD fisico, ODO, DTC, IPC e display originale ancora aperti.
