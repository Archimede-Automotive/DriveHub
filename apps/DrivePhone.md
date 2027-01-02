# DrivePhone — progettazione e fattibilità 0.1.0

**Aggiornato:** 2027-01-02. **Stato:** progettazione; nessuna implementazione, build, test, CI o release. Application ID proposto `com.archimede.drivephone`, versione proposta 0.1.0. Il mockup non è approvato e non autorizza lo sviluppo.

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

Direzione GT originale DrivePhone coerente con DriveHome/DriveCAN; palette di partenza Sport Red/Ice Blue, giorno/notte, grandi controlli, gear per impostazioni, sole/luna solo per tema. Landscape e Freeform si adattano a `WindowInsets`; retromarcia/camera OEM hanno priorità. Sono stati preparati 15 mockup statici (tastierino, rubrica/empty, preferiti, cronologia, chiamate entrante/uscente/attiva, Bluetooth disconnesso, errori, temi, backend Archimede/fallback, landscape e Freeform), non simulazioni operative: [tavola HTML](https://github.com/Archimede-Automotive/DrivePhone/blob/087ff1aafd73dc6f50508a25c9a5bc09de7f624e/docs/mockups/drivephone-proposta.html), DrivePhone `main` commit `087ff1aafd73dc6f50508a25c9a5bc09de7f624e`.

Prossimo gate: ottenere SDK/API e autorizzazione per verifica hardware read-only di HFP/PBAP, permessi e ruolo del servizio OEM; definire compatibilità e protocollo DriveHome; sottoporre i mockup all'approvazione utente. Solo dopo tale gate, implementazione e collaudo per backend/modello autorizzato. Permessi minimi, nessuna rete/cloud/analytics/ads; dati locali protetti. Future APK: chiave permanente, SHA-256 e GitHub Releases soltanto, mai Actions Artifacts.

## Istruzioni operative permanenti

Per DrivePhone usare esclusivamente le repository `Archimede-Automotive/DrivePhone` e `Archimede-Automotive/DriveHub`; Google Drive e la cartella FordFiesta sono esclusi e non vanno contattati. Dopo ogni attività significativa aggiornare documentazione/roadmap/checkpoint in DrivePhone e questa scheda in DriveHub, quindi verificare su GitHub i commit e rileggere i contenuti. Non modificare altre applicazioni; non avviare build, CI o release senza autorizzazione. L'implementazione resta in attesa di approvazione esplicita dei mockup.
