# DriveCAN
Snapshot 2026-12-11 — dati GitHub verificati.
- [Repository](https://github.com/Archimede-Automotive/DriveCAN) — main, HEAD 20fba91a6c80ae24fb1ce8343d6537e37ae25544.
- [Release v0.2.1](https://github.com/Archimede-Automotive/DriveCAN/releases/tag/v0.2.1) — APK presente: DriveCAN-0.2.1-test.apk.
- [Ultimo run rilevato](https://github.com/Archimede-Automotive/DriveCAN/actions/runs/48819424181) — success, SHA 20fba91a6c80ae24fb1ce8343d6537e37ae25544. Non assumere che coincida con HEAD o tag.

## Requisiti, decisioni e attività da verificare
OBD/CAN e dati veicolo. Icona ufficiale approvata: D argento metallizzato, carbonio nero grafite, cornice cromata con riflessi rossi, diagonale rossa GT, microchip verde luminoso in basso a destra, effetto 3D premium, nessuna scritta. HEAD dichiara implementazione artwork/adaptive icons; CI verde e APK presente; fedeltà visiva e installazione da verificare. Configurazione secret/rclone riferita completata in chat, non verificata direttamente. Priorità: acquisizione sola lettura, validazione ODO reale e altri segnali, pubblicazione dati verificati a DriveHome; non presumere disponibilità PID/CAN.

Fonte: contesto chat accessibile 8–11 dicembre 2026; verificare stato attuale del codice e integrare informazioni dalle chat originali. Test fisico, firma e backup non verificati in questa sessione. Aggiornare con prossima attività, test e commit dopo ogni modifica.

## 2026-12-11 — Nuova dashboard GT approvata
L'utente ha segnalato che l'interfaccia installata non corrispondeva al precedente mockup; 0.2.1 non supera la verifica grafica. Nuova approvazione esplicita nella chat: variante rosso GT, non la variante blu. Riferimento vincolante [PNG originale](../assets/DriveCAN/dashboard-GT-approved-2026-12-11.png), 941×1672; nessuna reinterpretazione. Layout: marchio, testata DriveCAN, due strumenti circolari (RPM e refrigerante), velocità centrale, Fiesta frontale, nove schede in tre colonne, stato veicolo, dock Dashboard/Dati live/Diagnosi/Errori (DTC)/Grafici. Impostazioni accessibili dalla testata. Valori nel mockup esclusivamente dimostrativi: mostrare — e stato non verificato quando non esistono misure valide; non affermare assenza DTC. Conservare le funzioni sorgenti, profilo, report, sola lettura. Implementazione nuova release in corso; verifica visiva reale QS8 obbligatoria prima di chiudere l'anomalia.
