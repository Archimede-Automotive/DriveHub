# Collaudi e anomalie
Riferimento tecnico: [testing DriveEcosystem](https://github.com/Archimede-Automotive/DriveEcosystem/tree/main/testing).

Verificato 2026-12-11: ultime esecuzioni CI riportate success per tutte e sei app; APK presente nelle release elencate in PROJECT_STATUS. Non effettuati test fisici, verifica firma o installazione in questa sessione.

Anomalie da mantenere aperte fino a retest: DriveNav v17 PiP larga/bassa, ricalcolo >10 s, mancato ducking, frasi italiane e testo segnale visivo; DriveHome proporzioni/mockup, limiti discordanti, scritte OpenMaps/source, ODO reale, mini-player Bluetooth; DriveRoad interfaccia e icona, coerenza limiti; DriveCAN disponibilità segnali reali e fedeltà icona; DriveLink/Wave compatibilità Bluetooth/audio. Stato delle correzioni nelle release più recenti non confermato. Testare solo in condizioni sicure, non interagire manualmente durante guida. Registrare dispositivo, versione, procedura, esito ed evidenza.
