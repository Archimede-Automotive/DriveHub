# DrivePhone — progettazione e fattibilità 0.1.0

**Aggiornato:** 2027-01-02. **Stato:** progettazione; nessuna implementazione, build, test, CI o release. Application ID proposto `com.archimede.drivephone`, versione proposta 0.1.0. V1 resta preservata; V2 è un concept grafico in attesa di valutazione e non autorizza lo sviluppo.

## Direttiva strategica

DrivePhone deve evolvere verso indipendenza dal software telefonico OEM, non limitarsi a rimpiazzarne la UI. Backend Archimede modulare e multi-produttore è il percorso primario. HFP Client e PBAP Client, con API Android pubbliche/autorizzate, sono le verifiche di fattibilità prioritarie. `com.bt.bc03` e ogni servizio OEM correlato vanno preservati intatti e isolati come fallback transitorio, non assunti come dipendenza finale.

## Fattibilità verificata / non verificata

- NWD G5 di riferimento: OSSURET, Ford Fiesta 2010, 768×1024 px/160 dpi, Android 13/API 33, RAM esposta 4 GiB; Freeform 768×816 sperimentale; inset e barre OEM dinamiche da preservare.
- HFP Client e PBAP Client sono profili distinti; pairing e Bluetooth pubblico non provano controllo chiamate, route SCO o accesso alla rubrica remota. Telecom/`InCallService` gestiscono chiamate locali ammesse dal framework e non sono un bridge generico allo smartphone associato.
- Le fonti DriveHub/DriveLink non dimostrano API HFP/PBAP pubbliche/autorizzate sulla build NWD G5 né espongono il contratto di `com.bt.bc03`. Nessun SDK OEM, manifest/perms del dispositivo o chiamata reale è stato verificato. La documentazione Android developer non era raggiungibile per `ERR_NAME_NOT_RESOLVED`; analisi preliminare, non certificazione.
- DriveLink 0.2.1 copre diagnostica profili/media pubblici, non un backend telefonico HFP/PBAP. DriveHome offre già un accesso Telefono al dialer di sistema; nessuna app sorella viene modificata in questa fase.

## Architettura proposta

Un APK iniziale con confini `domain`, `platform`, `bluetooth-hfp`, `bluetooth-pbap`, `telecom-local`, `oem-fallback`, `integration` e `ui`. `PhoneBackend`/`BackendRegistry` e report di capability isolano protocolli, UI e vendor adapter. Ordine: (1) backend Archimede su interfacce Android autorizzate; (2) adapter pubblici/documentati per altri produttori; (3) adapter OEM NWD G5 come fallback temporaneo; (4) Telecom locale separato solo se una chiamata locale/SIM esiste. Nessun failover silenzioso durante una chiamata. Se la capability non c'è, la UI dichiara sconosciuto/non disponibile.

Le API HFP/PBAP possono essere System API/non-SDK o richiedere privilegi/allowlist di sistema. `BLUETOOTH_CONNECT`/`SCAN` da soli non li concedono. Non usare reflection, protocolli raw come scorciatoia, root, firmware/MCU modificati o privilegi OEM non autorizzati. Per altri marchi serve una matrice per modello/build di profili, permessi, stack e route audio; Android generico non certifica compatibilità.

Dipendenze fisiche non eliminabili: radio/controller e stack/firmware Bluetooth con ruoli HFP HF/PBAP Client esposti; route SCO/codec, microfono, altoparlanti/amplificatore; decoder/interfaccia e contratto autorizzato per comandi volante; pipeline display/MCU per la priorità della retrocamera. Un APK non può creare API/privilegi hardware mancanti. Se il NWD non espone interfacce legittime, la piena indipendenza richiede una piattaforma o un modulo radio documentato compatibile, non una modifica a questa unità.

## Design, roadmap e gate

Direzione GT originale DrivePhone coerente con DriveHome/DriveCAN; palette Sport Red/Ice Blue, giorno/notte, grandi controlli, gear per impostazioni, sole/luna solo per tema. Landscape e Freeform si adattano a `WindowInsets`; retromarcia/camera OEM hanno priorità. V1 è conservata invariata con 15 schermate. V2 propone 21 schermate statiche, quattro combinazioni tema, tastierino, rubrica vuota/popolata, contatto, preferiti vuoti/popolati, cronologia, chiamate entrante/uscente/attiva, seconda chiamata, DTMF, gestione telefoni, Bluetooth disconnesso, errori/capability, impostazioni, landscape, Freeform, backend multi-produttore e popup DriveHome con priorità retromarcia.

V1: [mockup HTML](https://github.com/Archimede-Automotive/DrivePhone/blob/main/docs/mockups/drivephone-proposta.html). V2: [mockup HTML nel commit `d97b2a6`](https://github.com/Archimede-Automotive/DrivePhone/blob/d97b2a6/docs/mockups/drivephone-proposta-v2.html) · [anteprima grafica V2](https://htmlpreview.github.io/?https://github.com/Archimede-Automotive/DrivePhone/blob/d97b2a6/docs/mockups/drivephone-proposta-v2.html). DrivePhone `main` commit `d97b2a6`.

Il popup chiamata proposto è una card host-owned di DriveHome, alimentata da un evento locale autenticato; nessun `SYSTEM_ALERT_WINDOW` o overlay forzato da DrivePhone. Va mostrato solo per chiamate entranti reali, mai sopra la retrocamera o con risposta automatica; dopo la retromarcia può apparire solo se la chiamata è ancora entrante. Contratto, evento retromarcia e fallback restano da approvare/verificare, senza modificare DriveHome ora.

Prossimo gate: valutazione e approvazione utente dei mockup V2; poi ottenere SDK/API e autorizzazione per verifica hardware read-only di HFP/PBAP, permessi e ruolo del servizio OEM, e definire compatibilità e protocollo DriveHome. Nessun codice Android, build, CI o release prima dell'autorizzazione. Permessi minimi, nessuna rete/cloud/analytics/ads; dati locali protetti. Future APK: chiave permanente, SHA-256 e GitHub Releases soltanto, mai Actions Artifacts.

## Istruzioni operative permanenti

Per DrivePhone usare esclusivamente le repository `Archimede-Automotive/DrivePhone` e `Archimede-Automotive/DriveHub`; Google Drive e la cartella FordFiesta sono esclusi e non vanno contattati. Dopo ogni attività significativa aggiornare documentazione/roadmap/checkpoint in DrivePhone e questa scheda in DriveHub, quindi verificare su GitHub i commit e rileggere i contenuti. Non modificare altre applicazioni; non avviare build, CI o release senza autorizzazione. L'implementazione resta in attesa di approvazione esplicita dei mockup.
