# DriveNav — Roadmap offline-first approvata

Data: 15/12/2026. Decisione utente: «Procedi, ricordiamoci che sarà tt offline. Uso dati solo per scaricare».
Baseline: 0.3.23/code31, f72aab6199fda0562e610152fc6adcf33c1d3e6a, CI 49493677478 SUCCESS, release firmata pubblicata e collaudo utente in corso. Questo documento è il piano tecnico, non un elenco di funzionalità già implementate. Le priorità e i gate seguenti sono proposta operativa; numeri versione futuri non assegnati.

## Vincolo architetturale
- Internet soltanto per download/aggiornamenti esplicitamente richiesti di mappe, routing, ricerca, voci offline e archivi stradali. Nessun traffico di rete automatico durante navigazione, ricerca, avvisi o avvio ordinario; nessun geocoding remoto, telemetria, pubblicità, dipendenza Google Maps/Waze, API cloud, aggiornamento in background. Eventuali download su Wi-Fi configurabili, iniziati con consenso; GPS GNSS locale non richiede Internet, primo fix può essere più lento. TTS deve usare voce locale verificata, senza fallback di rete.
- Dati privati dell'app, pacchetti immutabili versionati, provenienza/licenza, data e copertura documentate, HTTPS e hash/dimensione verificati, spazio disponibile, cancellazione/ripresa dove verificata, installazione atomica e rollback. Archivio precedente preservato fino a verifica; gestione area, aggiorna/elimina, nessun browser/ZIP/cartella nell'uso normale. Disinstallazione rimuove archivi privati. Separare hosting dei dati licenziati dal codice prima del ritorno di DriveNav a private; nessun token incorporato. Non cambiare visibilità o pubblicare nuovi dati senza verifica.
- Archivi locali OSM/Geofabrik e altre fonti pubbliche licenziate realmente disponibili; ogni categoria esplicita assenza, data, copertura e limiti. Nessun dato inventato. Valgono segnaletica e normative reali; orari restrizioni valutati localmente solo se completi, fuso/ora e profilo veicolo verificati. Dati ignoti non equivalgono a via libera.
- Integrazione DriveCAN/Home/Radio/Link locale, con dati reali verificati, nessun requisito DriveRoad; DriveRoad in stand-by, preservarne codice. Nessun invio automatico di posizione o percorso.

## Gate A — correzione cumulativa collaudo in corso (priorità immediata)
- NAV-03: politica generale continuità stradale, no falsi annunci su curve, preservare bivi/uscite/rotatorie/manovre necessarie; verificare disponibilità identità/topologia nei dati, test sintetici e replay. 
- NAV-11: solo numero limite nel cartello, qualità interna conservata e spiegata, non modificare soglie senza decisione.
- NAV-12: impostazioni semplificate ispirate a Maps/Waze: mappe offline, navigazione, visualizzazione, voce/suoni, avvisi, avanzate, informazioni. Migrare importazione legacy senza perdere libreria già installata. Seguire raccolta feedback prima di batch codice; NAV-01/02/04–10 restano aperte fino a test.
- Un solo batch dopo fine collaudo utente già concordata. Test, lint, manifest, firma, release esclusivamente GitHub Releases e prova fisica. Non aggiungere tutta la roadmap in questa release.

## Gate B — autonomia dati
Download mappe+routing+ricerca con un tap (prima pacchetto Italia esistente con verifica integrità, poi pacchetti regionali/internazionali), archivi per area e suggerimento GPS locale, gestione spazio/versioni/aggiornamenti/eliminazione. Verifica sostituzione hosting prima di privatizzare. Copertura reale, percorsi tra aree e preservazione mappe. Completare avvisi autovelox direzionali con sorgenti/edge matching verificati; Tutor e telecamere semaforiche solo con dati idonei e rispetto delle regole applicabili. Non inferire direzione da semplice vicinanza. Aggiungere gestione limiti senza dipendenza Road, chiudere fallback solo dopo verifica.

## Gate C — navigazione e restrizioni
NAV-13: ZTL, LEZ, zone pedonali, accessi vietati, orari e classe veicolo, zone personalizzate da evitare. Usare geometrie e accessi/direzioni verificati, validità temporale locale e profilo veicolo esplicito; non confondere assenza dati con accesso consentito. Se nessuna alternativa conforme, segnalare e non instradare silenziosamente in divieto. Verificare regole accesso già supportate da BRouter; non dichiararle gestione ZTL completa.
Corsie e cartelli direzionali (solo dati disponibili), tappe multiple, ricalcolo robusto, percorsi più economici/stima consumo solo con modello validato, pedaggi solo con tariffari offline aggiornati e applicabilità verificata (altrimenti importo ignoto).

## Gate D — avvisi e servizi offline
Dossi, zone scolastiche, passaggi a livello, confluenze, restrizioni e pericoli permanenti, semafori cartografici, lavori/chiusure solo se presenti in snapshot con data/scadenza e avviso non-live. POI lungo itinerario, parcheggi, distributori, ristoranti; preferiti Casa/Lavoro, posizione parcheggio memorizzata localmente, ricerca vocale solo con riconoscimento offline verificato, edifici 3D dove dati e prestazioni lo consentono. ETA e partenze calcolate localmente senza traffico live; condivisione ETA solo tramite azione esplicita esterna, non funzione di rete DriveNav. Percorsi abituali opzionali locali con controllo privacy. Dati DriveCAN reali in sola lettura per autonomia, consumi e suggerimento rifornimento; focus audio Radio/Link, indicazioni Home via contratto locale.

## Fuori perimetro offline
Traffico/live ETA, incidenti in tempo reale, autovelox mobili/community, meteo live, prezzi carburanti in tempo reale, chiusure/occupazione parcheggi live, sincronizzazione cloud automatica. Nessuna simulazione che li faccia sembrare attivi. Non promettere copertura ZTL totale, tariffe o restrizioni sempre attuali con dati statici.

## Criteri di accettazione trasversali
Test modalità aereo con GPS disponibile, Wi-Fi/dati mobili disabilitati: avvio a freddo, ricerca offline, percorso, deviazione/ricalcolo, manovre e TTS locale, avvisi, mappe e dati installati, preferenze, integrazioni locali. Test strumentale con monitoraggio/blocco rete per assenza di richieste fuori da download esplicito; simulare offline, errore/cancellazione download, spazio insufficiente, hash errato e ripristino; verificare permessi/manifest, funzionamento QS8 verticale e Samsung. Non dichiarare test fisici superati prima delle prove effettive.
