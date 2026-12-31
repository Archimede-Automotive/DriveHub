# FordFiesta | Archimede Automotive — Piano operativo master NWD G5

**Data di consolidamento:** 31 dicembre 2026  
**Ambito:** integrazione dell'autoradio OSSURET NWD G5 nella Ford Fiesta 2010 e transizione progressiva all'ecosistema Archimede.  
**Registro tecnico dei risultati:** [NWD-G5-integration-2026-12-25.md](NWD-G5-integration-2026-12-25.md).  
**Checkpoint di partenza:** [28c8328](https://github.com/Archimede-Automotive/DriveHub/commit/28c83280175bbaf3e475c808b0ef4692f8313c01).  
**Protocollo permanente:** [AGENTS.md](../AGENTS.md), [istruzioni Drive](https://drive.google.com/file/d/1JtFiAz0UG7QPFZlsssJmo27foPbjq9dO/view), [cartella FordFiesta](https://drive.google.com/drive/folders/10GISXaP-zcn9SkTRuOJUNMU5EcbnAeMJ), [registro TXT NWD](https://drive.google.com/file/d/18z6cFGGngFQ-5CYQX1KkJ_Em5TFs0Ytf/view).

## 1. Mandato permanente e metodo

- Questo è l'indice operativo unico per le chat NWD G5. Leggerlo integralmente all'avvio, insieme al protocollo, alla sezione pertinente del registro tecnico, alle specifiche hardware, al TXT e alla repository dell'app interessata.
- Preservare decisioni, mockup, dati e progressi; distinguere fatto verificato, dichiarazione utente, ipotesi, proposta e collaudo mancante. Una nuova scelta esplicita dell'utente prevale su una precedente; registrarla qui e nel registro tecnico. Un risultato diagnostico non è una decisione progettuale.
- Obiettivo: azzerare le **app OEM sostituibili**, ridurre i **servizi OEM** al minimo indispensabile, migliorare privacy, sicurezza, prestazioni e coerenza grafica. Non significa rimuovere firmware, MCU, HAL, driver o backend necessari. Conservare funzioni originali e alternative OEM di emergenza fino a collaudo e rollback.
- Lavoro tecnico indipendente dalla contestazione AliExpress/PayPal; non inserire dati commerciali/personali nei repository tecnici.
- Ridurre consumo risorse ChatGPT: analisi mirate, non ripetere test conclusi, leggere i checkpoint pertinenti invece di ripetere audit, nessun polling Actions (utente comunica Verde/Fail), niente job/compilazioni ridondanti. Raccogliere correzioni cumulative; non pubblicare nuove APK/release senza autorizzazione esplicita. APK firmate esclusivamente via GitHub Releases, mai Artifacts.
- Collaudi con auto ferma; Windows CMD, un comando per volta. Output lunghi nel PC in `%USERPROFILE%\Desktop\NWD_G5_ORIGINALE\04_Diagnostica_ADB`, mostrare soltanto estratti utili. Prima riconnettere ADB e verificare stato reale; non memorizzare indirizzi o seriali sensibili nel repository pubblico. Quando serve accedere all'auto segnalarlo chiaramente; preferire offline quando possibile.
- Nessun comando di scrittura CAN, attuazione, abuso di privilegi, credenziali OEM, bypass o invio di dati personali. Nessuna disattivazione collettiva, reset, root, flash, rimozione definitiva o modifica licenze. Ogni modifica OEM separata, autorizzata, reversibile, con baseline/test/rollback. Se un test regredisce, ripristinare lo stato esatto e fermarsi.
- Dopo ogni checkpoint significativo: aggiornare e verificare DriveHub e il TXT su Drive. Aggiornare questo piano se cambia ordine, decisione o stato sostanziale; il registro conserva le prove e i dettagli. Non fingere lavoro in background o salvataggi non verificati.

## 2. Baseline e condizioni di accettazione

Hardware di riferimento osservato: NWD G5 verticale 768×1024 px, 160 dpi, Android 13/API 33, RAM esposta 4 GiB, storage classe 64 GB. Area Freeform sperimentale 768×816 ([0,48][768,864]); non vincolare layout a coordinate rigide perché le barre sono in ottimizzazione. Adattarsi agli inset effettivi. Ford Fiesta 2010; configurazione originale e CAN specifici del veicolo da preservare.

Funzioni non negoziabili: CAN/MCU/HAL, portiere e segnalazioni originali durante transizione, climatizzazione, comandi volante, vivavoce e musica BT, GPS, FM/DSP, audio, USB, ACC/sonno/risveglio, retromarcia e futura dashcam, OBD, sicurezza Android e ripristino OEM. Vietato promettere che una sostituzione funzioni prima del collaudo.

## 3. Stato attuale consolidato

| Area | Stato al checkpoint | Mancante |
|---|---|---|
| Backup e inventario OEM | Inventario APK con hash acquisito (290 righe, 207 package distinti); backup/documentazione disponibili nel PC secondo registro | Verificare recuperabilità di ogni componente modificato; non equivale a backup completo del firmware |
| Privacy OEM | Prima fase audit offline conclusa, 10 package disabilitati storicamente | Ricontrollare persistenza e funzioni; ulteriori disattivazioni solo singolarmente e con consenso |
| DriveHome | 0.6.1-dev installata e versione verificata; leggibilità migliorata, confronto V6 FAIL | Hash APK installata, collaudo task/avvio/integrazioni, fedeltà grafica da correggere |
| DriveCAN | 0.2.7 installata e versione verificata | Hash APK installata, leggibilità, letture IPC autenticate, sorgente CAN reale |
| IPC | Bind, unbind, rebind DriveHome→DriveCAN verificati | Dati reali e freshness NON validati; provider OEM disattivato |
| Tasti HOME | NEW_TASK provato con successo con DriveWave e DriveCAN, casetta funzionante | Collaudo correzione in release, tutte app, stack Back, post-ACC |
| Cold boot | DriveHome resta HOME predefinita; OEM avviato prima di USER_UNLOCKED; DriveHome assente in query HOME Direct Boot | Correzione pre/post-unlock in DriveHome (prevista 0.6.2), nuova release solo autorizzata |
| Popup porte OEM | Ciclo conducente chiusa/aperta/richiusa PASS, cinque aperture osservate; globale anche con DriveWave in primo piano e motore spento, autoradio accesa (conferma utente) | Popup **Archimede originale** da sviluppare; payload CAN reale, marker e priorità camera da validare |
| Cofano | Nessun feedback segnalato anche sul display Ford originale | Stato UNKNOWN finché non verificato |
| Retrocamera | Camera ricevuta; montaggio/cablaggio non validati | Identificare modello, tensione, ingresso e standard video prima di collegare |
| Prestazioni | Alcune baseline ADB disponibili | Confronto ripetibile dopo interventi |
| Firmware proprio | Soltanto prospettiva futura | Nessuna autorizzazione a flash o sostituzione firmware |

Non ripetere i test fisici OEM delle quattro porte e portellone solo per dimostrare la comparsa del popup. Ripeterli soltanto per misurare un nuovo requisito (es. payload autorizzato o popup Archimede).

## 4. Fase immediata — collaudi 0.6.1 / 0.2.7

1. A vettura ferma: verificare ADB e versioni realmente installate; verificare nome file, hash SHA-256 e firma rispetto alle release GitHub ufficiali. In caso di discordanza non installare; non disinstallare app per aggirare conflitto firma.
2. Installare una per volta come aggiornamento, senza perdita di dati; verificare versione/hash dell'APK installata e conservare rollback. Nessuna release nuova richiesta.
3. DriveHome: confronto fotografico con **mockup V6 approvato Sport Red/Ice Blue**, proporzioni e posizioni della mappa, pulsanti integrati, Fiesta, tachimetro, RPM, dati veicolo, trip, media, preferiti, icone, dock, spazi e caratteri. Non inventare un nuovo modello grafico. Verificare leggibilità diurna/notturna su schermo reale; tema solare opzionale e compatibilità in chat DriveHome.
4. DriveCAN: leggibilità di tutti i testi su fondi scuri, dimensioni coerenti, stati non disponibili chiari, font, scroll, navigazione. Non mostrare valori simulati come reali.
5. HOME: audit lanci esterni (app/favorites, media/nav/telefono/settings), task separati dove appropriato, casette OEM top/bottom, Home interna e Back. Cambio launcher senza riemersione indebita del precedente; evitare cancellazione globale dei task o dati.
6. IPC: leggere dati autenticati con source/support/freshness, separare bind dal dato. Provare background/rebind, restart, perdita fonte, UNKNOWN e recovery. Verificare che DriveWave possa continuare in background.
7. Raccolta anomalie in DriveHub e TXT, prompt cumulativi alle rispettive chat; attendere autorizzazione alla pubblicazione. Direct Boot resta in backlog della 0.6.2; non dichiararlo risolto prima del test cold boot.

## 5. DriveHome, barre e popup Archimede — requisiti VINCOLANTI

- DriveHome launcher primario, avvio diretto senza comparsa preliminare OEM quando tecnicamente possibile; pre-unlock minimale Direct Boot con dati device-protected limitati, inizializzazione reale dopo USER_UNLOCKED; audit di dipendenze/IPC/widget/prefs/database, niente copia di dati sensibili o lancio forzato UI da background. Test cold boot senza premere Home, verifica query 0x80000, focus, crash/log, ACC.
- Dock OEM idealmente solo quando launcher OEM è in uso; recupero area inferiore (~120 px) in DriveHome senza rimuovere barra superiore o funzioni necessarie. Non disabilitare SystemUI/barra OEM indiscriminatamente. Misurare inset effettivi, verificare comportamento su app, Freeform, ritorno Home e rollback.
- **L'utente vuole il popup portiere Archimede originale, non il popup OEM.** Grafica coerente con mockup DriveHome e propria Fiesta: porta singola o più porte evidenziate, incluso bagagliaio, visibile nella Home e sopra tutte le app compatibili, anche a motore spento con autoradio accesa. Aggiornamento e scomparsa alla chiusura, dati reali, nessuna segnalazione inventata. Cofano non supportato/UNKNOWN finché validato. Grafica e dettagli da concordare.
- DriveCAN = fonte normalizzata; DriveHome = UI e gestione popup globale con lifecycle appropriato, permessi minimi e metodi Android supportati. Priorità retrocamera, sicurezza, interazioni essenziali, notifiche; nessuna duplicazione stabile. Mantenere OEM popup come fallback **transitorio**, solo sostituirlo con metodo supportato e reversibile dopo collaudo completo. Non utilizzare modalità finestra privilegiata OEM mediante bypass.
- La rettifica del 31/12 prevale sulle precedenti frasi di conservazione permanente del popup OEM. Non reinterpretare il fatto che l'originale funziona come rinuncia al progetto.

## 6. Acquisizione CAN e integrazione applicazioni

- OEM: il percorso statico CAN è stato analizzato nel registro, compresa distinzione frame Ford Raise raw / IPC normalizzato (header 0x6E tipo 0x03, byte indice 3). È un'ipotesi di integrazione da convalidare, non autorizzazione né misura runtime. Verificare SDK/API OEM documentati e autorizzati, framing, campioni autentici, provenienza, supporto dei singoli segnali e permessi; provider sperimentale hard-disabled fino a prova autorizzata.
- Vietato scrivere sul CAN, utilizzare funzioni attuatrici o credenziali/privilegi OEM, fermare servizi CAN o bypassare controlli. Se fonte non accessibile, mantenere UNKNOWN o usare fonte alternativa compatibile e autorizzata (OBD non implica supporto portiere).
- Contratto IPC locale autenticato con snapshot, sequenza, supporto distinto da stato, source, timestamp/freshness; una sottoscrizione per consumer, cleanup, gestione disconnessione e reset. Dati event-driven non diventano falsamente freschi via heartbeat; liveness distinta da freshness. Nessun dato inventato. Fixture solo test.
- Dopo prova autorizzata: portiere tutte, bagagliaio, chiusura, combinazioni, background, cold start, ACC, perdita dati e marker. Provare display globale con DriveWave/DriveNav/altre app compatibili e verificare non interferenza retromarcia. Progredire a velocità, RPM, temperatura, carburante, odometro e altri dati solo se fonte specifica verificata; non inferire dati dal nome del campo.
- DriveLink/OBD: preservare collegamento e compatibilità adattatore; verificare dati disponibili separatamente. DriveNav: GPS/mappe/percorsi reali, su problemi dedicati; DriveWave/DriveMusic: media, radio e audio focus; DrivePhone: telefono/BT con backend autorizzato; DriveVideo: libreria/audio e video sicuro (configurazione da chat, nessuna visione del conducente in movimento; verificare fonte velocità o uscita passeggeri compatibile). DriveSecurity: privacy e sicurezza. DriveRoad e altre app seguono le loro specifiche e checkpoint: non presumere funzioni o versioni non documentate. Ogni app segue il proprio TXT/repo, nessuna duplicazione dei dati o release non coordinate.

## 7. Privacy e sostituzione OEM

**Obiettivo:** minimizzare traffico non necessario, microfono, posizione, camera, servizi cloud e app preinstallate, con prove reali e senza inferenze basate sul solo nome. Conservare funzionalità essenziali e protezioni.
- Disabilitati storicamente (10): `com.nwd.n.remote`, `com.ivicar.avm`, `com.nwd.usb2cvbs`, `com.nwd.toolallinone.app`, `com.nwd.appmall`, `com.txz.radio`, `com.ucloudlink.uservice`, `com.ucloudlink.cloudsim`, `com.nwd.btemission`, `com.nwd.thememall2`. Verificare stato e funzioni dopo avvio, non ripetere disable senza necessità.
- Candidati condizionati: QualcommVoiceActivation (wakeword, preservare vivavoce); TraversalFile (riferimenti CAN → stop finché non chiarito); CheckAppVersion e InstallExService (dipendenze installazione/aggiornamenti/riattivazione); NWDActivation sospeso per dipendenze/attivazione legittima, non modificare licenze. FileManager non ancora disattivato: attendere alternativa e USB validati.
- Sostituire UI OEM progressivamente: Music, BTMusic, Video, FileManager, BT Phone, launcher OEM. MediaScanner è dipendenza diretta di Music, Video e FileManager: disabilitazione solo ultima, dopo sostituzioni e verifica USB/DVR. Non dedurre ascolto dalla denominazione Voice Analyze Scanner.
- Preservare `com.bt.bc03` (BTService), CAN, SystemCore, CameraCore/App/DVR, audio/DSP, HAL/MCU, GPS, GMS/Play Store e protezioni Android, barra OEM e launcher come fallback fino a transizione validata. Eventuali altri componenti richiedono audit mirato.
- Workflow: inventario/stato read-only, relazione permessi/dipendenze/UID/traffico senza dati personali, autorizzazione puntuale, baseline/backup, singolo intervento reversibile, test immediato e post-ACC/cold boot, rollback in caso di regressione. Offline: usare APK estratti e JADX locale; evitare nuove decompilazioni generalizzate se già fatte. Registro tecnico contiene analisi dei singoli servizi.

## 8. Bonifica firmware, telecamera e prestazioni (fasi successive)

- Bonifica informazioni hardware: preservare evidenze originali, distinguere proprietà Android/kernel/config OEM, verificare meccanismi di override e dipendenze. Proporre correzione dei valori visualizzati a quelli realmente accessibili solo con backup, permessi legittimi, compatibilità e rollback. Non alterare licenze, bootloader o partizioni per aggirare protezioni; nessuna azione ora.
- Retrocamera: raccogliere foto di etichette, connettori, istruzioni e modello; verificare tensione, AHD/CVBS e ingresso radio prima di collegare. Test a vettura ferma senza compromettere cablaggio, CAN o retromarcia; conservare CameraCore/DVR. Valutare futura dashcam e priorità video retromarcia; nessuna promessa di interoperabilità non collaudata.
- Performance: baseline ripetibile di boot/ACC, app/task, RAM/CPU, storage, traffico, Bluetooth/audio, launcher e stabilità prima/dopo ciascuna modifica. Evitare ottimizzazioni che interrompono backend essenziali, standby o sicurezza. Ridurre app/processi inutili solo con consenso e regressioni verificate.
- Firmware Archimede proprio: solo studio futuro dopo inventario completo, compatibilità hardware e recupero verificato. Nessun flash previsto/autorizzato.

## 9. Ordine operativo e passaggio tra chat

**Ora:** collaudo 0.6.1/0.2.7 → raccolta correzioni cumulative → validazione fonte CAN/IPC → popup Archimede e collaudo → correzioni avvio/barre → transizione OEM controllata → retrocamera/dashcam e performance → eventuale studio firmware. Le fasi possono essere riordinate dall'utente o per disponibilità hardware, documentando il motivo. I test su auto sono prioritari quando utente è in auto; audit offline quando è a casa. Nessun automatismo di pubblicazione.

**Definizione di completato:** test locale o sul dispositivo registrato, criteri di accettazione verificati, regressioni dichiarate, rollback disponibile se necessario, DriveHub/TXT sincronizzati. Una build verde da sola non è collaudo reale. Ogni nuova chat recupera il piano e l'ultimo checkpoint, non ricomincia da zero.

**Aggiornamento collaudo 31/12:** [registro foto DriveHome 0.6.1-dev](https://github.com/Archimede-Automotive/DriveHub/commit/9d82a88c6c0ab1d52feea5a5b5080b29232af50c). Versioni installate 0.6.1-dev e 0.2.7 verificate; leggibilità Home migliorata ma fedeltà V6 non superata. I pulsanti mappa Casa/Lavoro/Naviga sono UI DriveHome (MainActivity.kt V6NavigationCard/CockpitPlacesPanel, tag v0.6.1-dev); correggere forma, posizione, contrasto e proporzioni secondo mockup V6, non attribuire il layout a DriveNav. Nessuna nuova pubblicazione autorizzata.

**Decisione utente 31/12 — variazione vincolante al mockup V6:** rimuovere dalla card mappa il pulsante generico Naviga (e il relativo selettore generico Maps/Waze/DriveNav nel flusso della mappa). L'utente aprirà Waze e gli altri navigatori esterni dalla pagina App; DriveNav nei preferiti resta una scorciatoia configurabile, senza sovrascrivere preferenze. Conservare Casa/Lavoro e funzioni di destinazione già approvate salvo ulteriore scelta esplicita, con allineamento e leggibilità; non confondere eventuale percorso attivo con il lancio generico di app esterne. È una deroga mirata alla tavola originale, non autorizzazione a ridisegnare il resto o pubblicare una nuova APK. Raggruppare nell'aggiornamento 0.6.2 con le altre correzioni.

**Collaudo popup Archimede 31/12 — rifiuto grafico utente:** simulazione anteriore sinistra sulla 0.6.1 produce sia popup sopra la mappa sia riquadro di avviso nella zona Fiesta; l'utente li percepisce come doppio popup. Nella 0.6.2 richiede un solo avviso grafico per evento, centrato, senza duplicazione Home/overlay, palette coerente con Sport Red/Ice Blue, tipografia e contrasto premium, niente bordo rosso indiscriminato. Riprodurre la Fiesta 2010 blu metallizzato scuro del riferimento ufficiale v6_door_ajar_reference.png (non azzurro), sia vista 3/4 sia top-down; rappresentare fisicamente ogni porta/portellone aperti con asset/grafica di apertura validati, non un rettangolo rosso su porta chiusa; segnalazione rossa mirata e testo leggibile, aperture multiple e UNKNOWN. Preservare tachimetro, sicurezza/retrocamera, fallback OEM temporaneo, simulazione dichiarata soltanto da fermi e acquisizione reale da validare. Progettare un unico avviso in Home e nelle app compatibili, evitando sovrapposizioni; approvazione grafica esclusivamente utente. Nessuna nuova pubblicazione autorizzata.

**DriveCAN 0.2.7 — approvazione grafica utente 31/12:** dashboard e tutte le schermate esaminate sulla NWD G5 approvate, contrasto e leggibilità migliorati. Correzioni cumulative: ogni nuova sezione dal dock parte dall'inizio (scroll non ereditato); distinguere dispositivi Bluetooth generici da adattatori OBD verificati, senza tentativi di connessione automatici; rimuovere «Assente» duplicato; distinguere Impostazioni dal menu Diagnosi, evitare scorciatoie ridondanti. Convenzione globale approvata dall'utente: configurazione/settings sempre ingranaggio; sole/luna/Auto solo cambio tema, se funzione implementata. Registrata in DESIGN_SYSTEM.md ec835166bda9bfd829cefd8ef43c085f9a8f6375. Fonte OEM e IPC reale, DTC, adattatore e grafici con dati reali ancora da validare; nessuna nuova pubblicazione autorizzata.
