# DrivePhone — progettazione e fattibilità 0.1.0

**Aggiornato:** 2027-01-02. **Stato:** progettazione; nessuna implementazione, build, test, CI o release. Application ID proposto `com.archimede.drivephone`, versione proposta 0.1.0. V1 e V2 sono preservate; V3 è un concept grafico in attesa di valutazione e non autorizza lo sviluppo.

## Direttiva strategica

DrivePhone deve evolvere verso indipendenza dal software telefonico OEM, non limitarsi a rimpiazzarne la UI. Backend Archimede modulare e multi-produttore è il percorso primario. HFP Client, PBAP Client e MAP Client, con API Android pubbliche/autorizzate, sono verifiche distinte di fattibilità. `com.bt.bc03` e ogni servizio OEM correlato vanno preservati intatti e isolati come fallback transitorio, non assunti come dipendenza finale.

## Fattibilità verificata / non verificata

- NWD G5 di riferimento: OSSURET, Ford Fiesta 2010, 768×1024 px/160 dpi, Android 13/API 33, RAM esposta 4 GiB; Freeform 768×816 sperimentale; inset e barre OEM dinamiche da preservare.
- HFP Client e PBAP Client sono profili distinti; pairing e Bluetooth pubblico non provano controllo chiamate, route SCO o accesso alla rubrica remota. Telecom/`InCallService` gestiscono chiamate locali ammesse dal framework e non sono un bridge generico allo smartphone associato.
- MAP è distinto da HFP/PBAP: supporto al profilo, lettura/notifiche e operazione di invio sono capability separate di entrambi gli endpoint. La presenza di `BluetoothMapClient`, la visibilità dell'API e i permessi richiesti dipendono da SDK/build/OEM e non sono verificati sul NWD G5. Nessun invio SMS remoto è attestato.
- `SmsManager`/`SEND_SMS`, se autorizzati, usano la subscription/SIM locale e non danno accesso alla SIM del telefono Bluetooth associato; non sono un fallback silenzioso per MAP.
- Le fonti DriveHub/DriveLink non dimostrano API HFP/PBAP/MAP pubbliche/autorizzate sulla build NWD G5 né espongono il contratto di `com.bt.bc03`. Nessun SDK OEM, manifest/perms del dispositivo o chiamata reale è stato verificato. La documentazione Android developer non era raggiungibile per `ERR_NAME_NOT_RESOLVED`; analisi preliminare, non certificazione.
- DriveLink 0.2.1 copre diagnostica profili/media pubblici, non un backend telefonico HFP/PBAP/MAP. DriveHome offre già un accesso Telefono al dialer di sistema; nessuna app sorella viene modificata in questa fase.

## Architettura proposta

Un APK iniziale con confini `domain`, `platform`, `bluetooth-hfp`, `bluetooth-pbap`, `bluetooth-map`, `telecom-local`, `oem-fallback`, `integration` e `ui`. `PhoneBackend`/`BackendRegistry` e report capability isolano protocolli, UI e vendor adapter. SMS remoto usa `MessageBackend` separato e non deduce capacità da HFP/PBAP. Ordine: (1) backend Archimede su interfacce Android autorizzate; (2) adapter pubblici/documentati per altri produttori; (3) adapter OEM NWD G5 come fallback temporaneo; (4) Telecom locale solo se esiste una chiamata locale/SIM. Nessun failover silenzioso durante una chiamata o tra MAP remoto e SMS locale.

Le API HFP/PBAP/MAP possono essere System API/non-SDK o richiedere privilegi/allowlist di sistema. `BLUETOOTH_CONNECT`/`SCAN` da soli non li concedono. Non usare reflection, protocolli raw come scorciatoia, root, firmware/MCU modificati o privilegi OEM non autorizzati. Per altri marchi serve una matrice per modello/build di ruoli, profili, permessi, stack e route audio; Android generico non certifica compatibilità.

Risposta rapida: rifiuto con testo predefinito o personalizzabile e invio soltanto con conferma esplicita e MAP send capability verificata. `SMS automatico dopo rifiuto manuale` resta opt-in e OFF di default. Promemoria di richiamata locale, separato dall'invio. Nessuno stato "inviato" senza conferma del backend; capability sconosciuta/negata mantiene l'azione indisponibile.

Dipendenze fisiche non eliminabili: radio/controller e stack/firmware Bluetooth con ruoli HFP HF/PBAP/MAP Client esposti e servizi remoti supportati dal telefono; route SCO/codec, microfono, altoparlanti/amplificatore; decoder/interfaccia e contratto autorizzato per comandi volante; pipeline display/MCU per la priorità della retrocamera. Un APK non può creare API/privilegi hardware mancanti. Se il NWD non espone interfacce legittime, la piena indipendenza richiede una piattaforma o un modulo radio documentato compatibile, non una modifica a questa unità.

## Design, roadmap e gate

Direzione Executive Premium originale, coerente con DriveHome/DriveCAN: grafite e titanio satinato con luce ambientale, Sport Red/Ice Blue giorno/notte, grandi controlli, gear per impostazioni, sole/luna solo per tema. Landscape e Freeform si adattano a `WindowInsets`; retromarcia/camera OEM hanno priorità. V1 resta invariata (15 schermate), V2 resta invariata (21 schermate). V3 conserva le 21 schermate e le funzionalità V2, con preferiti a griglia/foto, rubrica e chiamate rifinite, popup DriveHome coordinato, tema giorno ad alto contrasto, tastierino landscape a 12 tasti e Freeform 768×816 rivisto. La V3 integra visualmente Risposta rapida, messaggi personalizzabili, promemoria e SMS automatico OFF; invio MAP non verificato, nessun invio simulato. Browser: 21 schermate × 4 temi = 84 combinazioni verificate senza overflow verticale; verifica grafica soltanto, nessuna prova di funzioni telefoniche.

- V1: [mockup HTML](https://github.com/Archimede-Automotive/DrivePhone/blob/main/docs/mockups/drivephone-proposta.html).
- V2: [mockup HTML](https://github.com/Archimede-Automotive/DrivePhone/blob/d97b2a6/docs/mockups/drivephone-proposta-v2.html).
- V3: [pagina HTML](https://github.com/Archimede-Automotive/DrivePhone/blob/85bd4fc/docs/mockups/drivephone-proposta-v3.html) · [scarica HTML V3](https://raw.githubusercontent.com/Archimede-Automotive/DrivePhone/main/docs/mockups/drivephone-proposta-v3.html). DrivePhone `main` commit `85bd4fc`.

Il popup proposto appartiene alla superficie DriveHome (card host-owned alimentata da un evento locale autenticato), non a `SYSTEM_ALERT_WINDOW` né a un overlay imposto da DrivePhone. La host mostra controlli chiamata solo per uno stato entrante reale; con retromarcia attiva non renderizza né intercetta il popup. Risposta rapida apre scelta/conferma template e si abilita solo con invio MAP autorizzato; altrimenti resta indisponibile. Nessun SMS automatico dal popup. Dopo la retromarcia la card può riapparire solo se la chiamata è ancora entrante. Contratto, evento retromarcia e fallback restano da approvare/verificare, senza modificare DriveHome ora.

Prossimo gate: valutazione e approvazione utente dei mockup V3; poi ottenere SDK/API e autorizzazione per verifica hardware read-only di HFP/PBAP/MAP, permessi e ruoli; definire compatibilità e protocollo DriveHome. Nessun codice Android, build, CI o release prima dell'autorizzazione. Permessi minimi, nessuna rete/cloud/analytics/ads; dati locali protetti.

## Distribuzione APK — vincolo permanente

Ogni APK può essere distribuito esclusivamente come asset di GitHub Releases e solo dopo autorizzazione esplicita dell'utente; mai Actions Artifacts e mai `actions/upload-artifact`. Firma sempre con la chiave permanente protetta e mai committata; verificare certificato, firma, package ID, versione e permessi; calcolare/verificare SHA-256 dell'esatto asset e pubblicare il checksum insieme all'APK. Gate obbligatori: verifiche codice/sicurezza e test pertinenti superati, firma/certificato validati, hash ricalcolato, metadati/release review e approvazione esplicita. Evitare build ridondanti; nessun controllo autorizza da sé una release.

## Istruzioni operative permanenti

Per DrivePhone usare esclusivamente le repository `Archimede-Automotive/DrivePhone` e `Archimede-Automotive/DriveHub`; Google Drive e la cartella FordFiesta sono esclusi e non vanno contattati. Dopo ogni attività significativa aggiornare documentazione/roadmap/checkpoint in DrivePhone e questa scheda in DriveHub, quindi verificare su GitHub i commit e rileggere i contenuti. Non modificare altre applicazioni; non avviare build, CI o release senza autorizzazione. L'implementazione resta in attesa di approvazione esplicita dei mockup.
