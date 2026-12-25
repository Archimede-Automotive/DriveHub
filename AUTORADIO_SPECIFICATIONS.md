# Standard tecnico autoradio — OSSURET NWD G5
Stato: baseline approvata come iniziativa; misure e criteri quantitativi da rilevare e approvare. 2026-12-25.
## Hardware di riferimento
Ford Fiesta 2010; OSSURET NWD G5 verticale, MCU V6.5-JT01-20250306-A02, base G5_NWD_S212851.20260729.101827 (checkpoint riferito). Decoder FORD-RZ-11-00014.212.04-HSE. Non assumere equivalenza con QS8 o Samsung.
## Scheda display da completare
Risoluzione fisica e override: DA RILEVARE (adb shell wm size).
Densità fisica e override: DA RILEVARE (adb shell wm density).
Dimensioni fisiche in mm, area utile in px/dp, insets, barre NWD, font scale, orientamento effettivo: DA RILEVARE. Non dedurre dimensioni fisiche dalla densità logica. Misurare anche con tastiera, navigazione e modalità giorno/notte.
## Requisiti comuni
- Layout verticale adattivo per autoradio, preservare supporto agli altri dispositivi già approvati. Nessun clipping, sovrapposizione o scroll involontario; rispettare insets e barre OEM. Fullscreen solo se approvato e reversibile.
- Mockup originali congelati; leggibilità diurna/notturna, contrasto, touch target raccomandato almeno 48dp, niente interazioni complesse durante la guida. Approvazione grafica esclusivamente utente.
- Misurare avvio freddo/caldo, RAM, CPU, fluidità, consumi in sospensione e ripresa; soglie da definire dopo baseline reale. Nessun polling o servizio permanente non necessario.
- Audio focus, ducking navigazione, chiamate e ripresa, Bluetooth, FM/DAB/streaming e USB: usare soltanto interfacce realmente verificate. Nessun autoplay non autorizzato. Preservare radio OEM fino a collaudo antenna reale della sostituta.
- CANBUS e GPS: dati reali, unità e timestamp, stato indisponibile/obsoleto esplicito. Nessuna simulazione presentata come reale. Preservare comandi volante, portiere e trigger retromarcia; video camera non ancora collaudato.
- Wi-Fi/hotspot, Bluetooth, USB, proiezione Android Auto/CarPlay: verificare coesistenza, perdita connessione e riconnessione. Nessun cambio a Z-Link/GOC o servizi critici senza autorizzazione.
- Ciclo ACC, sleep/wake, reboot e perdita alimentazione: preservare dati, preferenze, sessioni e configurazioni; evitare avvii o riproduzioni indesiderate.
- Permessi minimi, niente telemetria non autorizzata, niente segreti nei log; IPC autenticato e fail-closed. Nessuna modifica firmware, rimozione APK di sistema o modifica irreversibile. Diagnostica ADB in lettura prima di ogni intervento; chiudere accesso diagnostico a fine sessione secondo piano verificato.
## Gate per app
DriveHome: launcher e ritorno Home, dock, widget e sorgenti reali. DriveRadio/DriveDAB/DriveWave: distinguere FM OEM, DAB tuner USB e streaming; test antenna, scansione, audio e assenza rete. DriveLink: chiamate, microfono, musica, proiezione e disconnessione. DriveNav: GPS, ricalcolo, geometria e indicazioni solo a manovre pertinenti. DriveRoad: archivi reali, avvisi direzionali, integrazione Nav. DriveCAN: dati ECU/CAN reali e indisponibilità esplicita.
## Collaudo e pubblicazione
Test automatici, lint, build, firma permanente, integrità e regressioni; APK esclusivamente GitHub Releases. Collaudo fisico/grafico esclusivamente utente; non equiparare CI verde a prova reale. Registrare versione, SHA, dispositivo, condizioni, esito e anomalie. Preservare funzionalità e mockup approvati. Aggiornare DriveHub e TXT pertinente su Google Drive, verificare entrambi.
## Baseline funzionale riferita dall'utente
Wi-Fi/Internet, Play Store, FM, Bluetooth musica e chiamate/microfono, volante, GPS posizione, portiere CAN, trigger retromarcia, Android Auto wireless e audio funzionanti. Camera fisica assente; velocità OEM non aggiornata; disconnessione Android Auto dal telefono non persistente, uscita da Z-Link da verificare. Non attribuire a questa baseline un collaudo delle nostre app.
