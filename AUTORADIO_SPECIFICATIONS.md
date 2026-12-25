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

## Misurazioni ADB del 25 dicembre 2026
Display 768x1024 px, mdpi 160, 60 Hz, area app dichiarata 768x864 dp, cutout inferiore 160 px, angoli 20 px, HDR non supportato. Insets dinamici da rispettare; dimensioni fisiche non verificate. Android 13 API 33; SoC SM6115; ABI arm64-v8a, armeabi-v7a, armeabi. MemTotal 4194304 KiB, MemAvailable 1716996 KiB (snapshot), swap zram circa 2.5 GiB. Partizione dati 48 GiB, liberi circa 43 GiB. Dispositivo mmcblk0 61071360 KiB (62.54 GB, classe 64 GB). Ordine QS8 dichiarato 8/128 GB, Android 15 nel titolo: discrepanze rispetto ai dati kernel, da chiarire con venditore. Baseline sviluppo: valori rilevati, non quelli pubblicitari.

### Riscontro schermata OEM
Foto utente del 25/12/2026, About car device: modello G5, Android 15, RAM 8GB, Storage 128GB. Valori discordanti dalle misure ADB precedenti. Causa e intenzionalità non accertate; verifica con applicazione indipendente proposta.

### Riscontro AIDA64
System: 8192 MB RAM, 6125 MB disponibili, storage 128 GB e 123.60 GB liberi. Android: versione 15, API 35, fingerprint NWD/NWD_G5/G5:13/TKQ1.230627.001/MP000106:user/release-keys, patch 2023-06-05, kernel 4.19.157. Discrepanza interna e rispetto ad ADB; possibile personalizzazione dei valori esposti alle app, meccanismo non accertato. Mantenere baseline prudenziale API 33 e 4 GiB.

### Verifica RAM sul display
AIDA64 > System Files > /proc/meminfo, foto utente: MemTotal 4194304 kB, MemAvailable 1590672 kB, SwapTotal 2621436 kB. MemTotal coincide con ADB e contraddice gli 8192 MB della schermata System. RAM riconosciuta dal kernel 4 GiB; capacità fisica dei chip non ispezionata.

### Verifica storage sul display
Foto AIDA64 > System Files > /proc/partitions: mmcblk0 61071360 KiB, coincidente con ADB, classe commerciale 64 GB. Contraddice i 128 GB dichiarati nella schermata OEM e AIDA64 System. Capacità fisica del chip non ispezionata.

### Verifica conclusiva versione Android
AIDA64 System Files /system/build.prop mostra finestra vuota (causa non accertata). Lettura ADB dello stesso file: ro.build.version.sdk=33, ro.build.version.release=13, ro.build.version.release_or_codename=13, ro.build.version.release_or_preview_display=13. Conferma baseline Android 13/API 33. Evidenze concordanti RAM 4 GiB e storage classe 64 GB; consigliata contestazione di conformità. Nessuna modifica al dispositivo durante queste misurazioni.
