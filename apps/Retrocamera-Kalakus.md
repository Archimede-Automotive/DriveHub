# Ford Fiesta — Retrocamera Kalakus / OSSURET NWD G5
**Checkpoint attuale: 01/01/2027 — diagnostica ADB, verifica alimentazione radio e scelta Vtopek P069; alimentazione da retromarcia prevista, collaudo AHD e montaggio definitivo da completare.**

**Storico 31/12/2026:** collaudo elettrico e video preliminare Kalakus riuscito. Le sezioni 1–8 conservano il checkpoint originale; per le decisioni e misure attuali vedere §9.

Fonti: conversazioni «Montaggio retrocamera» (30/12) e «Prova retrocamera» (31/12), misure comunicate dall'utente, fotografie del cablaggio, portalampade, manuale autoradio, schema Amazon e immagine video sul display. Non sono state eseguite misure direttamente dall'assistente. Anno/versione precisa della Fiesta e codice esatto della camera non registrati: non generalizzare i colori dei fili ad altre vetture.

## 1. Hardware e decisioni
- Ford Fiesta con OSSURET NWD G5 Android, schermo verticale; centralina CANBUS già installata.
- Camera Kalakus sostitutiva della luce targa sinistra, con LED integrato indipendente e uscita video RCA. Alimentazione camera a 12 V indicata nello schema del venditore; formato video esatto (AHD/CVBS e risoluzione) non misurato.
- La camera non si incastra bene nell'alloggiamento originale: fissaggio, tenuta, inclinazione e posizione finale restano aperti. Non forare o modificare irreversibilmente prima di verificarli.
- Nessun alimentatore esterno acquistato. Acquistati rubacorrente T-Tap e giunti termoretraibili; portafusibile, fusibile e prolunghe da acquistare dopo collaudo positivo. Nessun APK/firmware, modifica CAN, build o CI necessari.

## 2. Identificazione dei fili originali (misure sul veicolo)
| Circuito | Filo Ford | Risultato | Stato |
|---|---|---|---|
| Luce targa sinistra, positivo | Giallo | +11,82 V tra giallo e nero con luci accese; 0 V a luci spente anche con quadro acceso e a chiavi rimosse | Verificato |
| Luce targa sinistra, negativo | Nero | Puntale COM sul nero, rosso sul giallo: +11,82 V; LED provato con successo | Verificato |
| Retromarcia, positivo | Azzurro/turchese | Contatto superiore della lampadina centrale: 12 V in R, 0 V fuori R, 12 V reinserendo R; continuità sul supporto scollegato fino al terminale corrispondente; ulteriore misura 12 V tra terminale grigio azzurro e massa carrozzeria | Verificato |
| Fanale, negativo | Viola con striscia nera | Azzurro (+) rispetto al viola-nero: 12 V; viola-nero rispetto a massa carrozzeria: 0 V | Coerente con massa; prova video riuscita secondo schema, ma caduta sotto carico del singolo filo non quantificata |
 
Non ci si è basati soltanto sul colore: lampadina centrale del supporto fanale individuata accendendo la retromarcia; contatto superiore seguito mediante continuità a connettore grigio scollegato. Multimetro: puntale nero COM, rosso VΩ, V continua scala 20 V; modalità continuità solamente su supporto disalimentato. La lampadina originale della retromarcia deve rimanere funzionante. Riconfermare la massa e il positivo con fanale collegato e sotto carico prima del cablaggio permanente; non usare un circuito di ritorno non verificato.

## 3. Identificazione completa dei connettori
### Retrocamera
| Elemento | Funzione/collegamento |
|---|---|
| Rosso corto libero | LED luce targa +: giallo Ford |
| Nero corto libero | LED luce targa -: nero Ford |
| Presa cilindrica rossa | Alimentazione camera: innestare lo spinotto rosso del cavo lungo |
| Presa RCA gialla | Video: innestare RCA giallo lato posteriore del cavo lungo |
Il LED e la camera sono due circuiti separati: il LED segue le luci di posizione, la camera segue la retromarcia.

### Cavo lungo in dotazione
| Estremità | Elemento | Collegamento |
|---|---|---|
| Posteriore | Terminale rosso | Presa rossa camera |
| Posteriore | Terminale giallo RCA | Presa gialla camera |
| Posteriore | Filo rosso libero | Positivo azzurro/turchese retromarcia tramite protezione a fusibile sul nuovo ramo |
| Posteriore | Filo nero libero | Massa fanale verificata (viola-nero candidato da confermare sotto carico) oppure punto massa carrozzeria idoneo verificato |
| Posteriore | Ponticello/cavetto bianco | Lasciarlo integro; funzione precisa non confermata (potrebbe configurare linee guida o formato). Non tagliare: immagine già funzionante |
| Anteriore | RCA giallo | Presa RCA CAMERA sul cablaggio dedicato NWD G5 |
| Anteriore | Filo sottile giallo | Isolato singolarmente, non collegato; probabile trigger, funzione elettrica non misurata. CANBUS già gestisce commutazione |

### Cablaggio OSSURET NWD G5
- Cablaggio dedicato Rear camera RCA & BT Antenna, connettore bianco 10 pin nella presa A e RCA giallo CAMERA.
- Lettura del manuale in chat: A8 segnale video, A9 massa, A10 antenna Bluetooth, A2 CAM 12V OUT; D indicata come CANBUS, G5 come ingresso reverse. Piedinatura non testata elettricamente: controllare il manuale esatto prima di interventi sui pin.
- Un filo rosso libero e due blu sul cablaggio radio già isolati dall'utente; mantenere scollegati. Rosso presumibile uscita CAM 12V OUT (non confermata la corrispondenza fisica); blu presumibili antenne, non collegare ad alimentazione, non tagliare o schermare con metallo.
- Non unire il rosso del cablaggio radio al giallo sottile del cavo lungo: possibile conflitto fra alimentazioni. Non serve trigger esterno poiché CANBUS già attiva retrocamera.

## 4. Schema funzionale definitivo previsto
```text
FORD FIESTA — POSTERIORE
Circuito LUCE TARGA                     RETROCAMERA KALAKUS
  giallo (+11,82 V a luci accese) ------> rosso corto LED (+)
  nero (negativo) ---------------------> nero corto LED (-)
Circuito RETROMARCIA                     CAVO LUNGO (lato posteriore)
  azzurro (+12 V in R) -- [fusibile] ---> rosso libero -- spinotto rosso == presa rossa CAMERA
  massa verificata --------------------> nero libero  -- stesso spinotto DC
  lampadina retro originale: resta collegata in parallelo
  CAMERA presa RCA gialla == RCA giallo ------------------+
  cavetto bianco: NON TAGLIARE                           |
                                                         | CAVO VIDEO LUNGO
FORD FIESTA — ANTERIORE                                  |
  OSSURET presa A / RCA CAMERA <== RCA giallo -------------+
  cavetto giallo sottile: ISOLATO (nessun collegamento)
  rosso libero autoradio: ISOLATO; due blu: non modificare
  CANBUS: commutazione automatica in R già funzionante
```
Schema funzionale, non indica una specifica posizione dei pin sul connettore Ford. Le giunzioni LED e alimentazione camera rimangono distinte.

## 5. Collaudi eseguiti il 31/12/2026
1. LED: collegamento temporaneo ai contatti del portalampada targa con due cavetti disponibili (puntali/cavetti del multimetro utilizzati per la prova): giallo Ford → rosso LED; nero Ford → nero LED. LED acceso, PASS. Non utilizzare i puntali come cablaggio definitivo.
2. Attivazione CANBUS: prima della connessione video, inserendo R la radio commuta sulla schermata retrocamera con “No signal”. PASS della commutazione senza trigger giallo.
3. Video: collegamento temporaneo secondo schema, senza fusibile aggiuntivo; l'utente conferma “Funziona” e fornisce foto del display con immagine posteriore e linee guida. PASS preliminare della compatibilità camera/radio, alimentazione e ricezione RCA. Nessun taglio del ponticello bianco richiesto.
4. La prova senza fusibile NON è un montaggio approvato. È stato indicato di spegnere il quadro e scollegare l'alimentazione provvisoria; esecuzione di tale scollegamento non confermata. Non lasciare collegamenti non protetti in esercizio.
5. Non verificati: assorbimento nominale/spunto, formato video preciso, caduta massa sotto carico, funzionamento a motore acceso, stabilità e interferenze, tenuta all'acqua, angolo reale con camera fissata, copertura visiva e taratura linee guida. Non considerare la camera sostitutiva degli specchi o dei controlli diretti.

## 6. Materiale e montaggio definitivo
- Portafusibile volante automobilistico 12 V stagno, formato ATO standard (Gebildet portata 20 A mostrato dall'utente; 20 A NON è il valore del fusibile per la camera); fusibile ATO 1 A proposto come valore preliminare, da confermare con specifiche/assorbimento e sezione reale di tutti i conduttori. Protezione del nuovo ramo sul positivo, vicino al punto di prelievo. Verificare anche la protezione del nuovo LED/derivazione e compatibilità elettrica col circuito originale.
- Prolunga automobilistica flessibile in rame multifilo FLRY-B rossa e nera, 0,75 mm², proposta 5 m per colore; misurare percorso e verificare compatibilità dei terminali e protezione prima di acquistare. Cavo RCA lungo già presente.
- Kit T-Tap già acquistato: rosso probabilmente adatto ai fili sottili, ma misurare sezione reale e consultare range del produttore del kit, senza presumere che il colore garantisca la misura. Per derivazioni permanenti preferire connettori/adattatori automotive idonei e protetti; T-Tap perfora l'isolante e può favorire ossidazione. Giunti termoretraibili già disponibili: usare solo misura e metodo adatti (crimpatura o saldatura secondo tipo effettivo).
- Per il LED preferire adattatore del portalampada (T10/W5W soltanto se compatibile) così non si rompe il portalampada e non si tagliano fili Ford.
- A quadro spento disalimentare secondo manuale vettura prima di modificare cablaggio. Tenere connessioni isolate, fissate, protette da abrasione e umidità; non alterare lampadina retro né lasciare la targa senza illuminazione.

## 7. Posizione fisica e passaggio cavi — prossimo lavoro
Camera prevista sopra targa, lato sinistro in sostituzione luce targa, il più vicino possibile al centro compatibilmente con montaggio originale. Verificare incastro stabile, targa illuminata, inclinazione e visibilità; provare visuale e riferimenti a vettura ferma. Se il supporto Kalakus è incompatibile, valutare un supporto/camera con dimensioni corrette prima di forare.
Percorso solo proposto: foro luce targa → interno portellone (se targa sul portellone) → soffietto/passacavi originale → interno bagagliaio → lungo battitacco verso cruscotto → RCA CAMERA. Ramo alimentazione dal fanale posteriore alla camera lungo passaggio protetto. Se targa non sul portellone, individuare passaggio originale adatto a quella carrozzeria. Non interferire con airbag, cerniere, cablaggi di sicurezza, parti mobili o bordi taglienti. Foto posteriore completo e bagagliaio aperto necessarie per definire un percorso reale. Non forare, schiacciare o lasciare cavi esterni.
Tutorial da cercare (non ancora verificati per modello esatto): [posa cavo Fiesta MK7](https://www.youtube.com/results?search_query=Ford+Fiesta+MK7+reverse+camera+installation+wiring), [passaggio portellone](https://www.youtube.com/results?search_query=Ford+Fiesta+rear+camera+cable+routing+tailgate).
 
## 8. Stato di consegna
Collaudo preliminare LED, CANBUS e video positivo. Montaggio definitivo NON effettuato/validato. Nessun cambiamento software o release; nessuna CI avviata per documentazione. Prossimo: verificare compatibilità meccanica, protezione del nuovo ramo, massa e percorso cavi; installare poi collaudare a veicolo fermo a motore spento e acceso, verificando luci, commutazione e immagine. Aggiornare questo registro con esiti e decisioni, senza perdere le misure di oggi.


## 9. Checkpoint 01/01/2027 — diagnostica NWD G5 e nuova camera AHD

**Stato attuale:** Kalakus funzionante in CVBS-NTSC, qualità video insoddisfacente e incastro meccanico problematico. Scelta utente: Vtopek P069 come sostituta, alimentazione definitiva dal positivo della lampada di retromarcia (non dall'uscita radio). Acquisto, installazione e prova AHD non ancora confermati. Le sezioni 1–8 conservano lo storico del 31/12; le nuove misure e decisioni qui sotto prevalgono sui punti non più attuali (in particolare sul presunto trigger giallo).

### 9.1 Evidenze ADB (lettura, nessuna modifica firmware)
- Piattaforma OEM NWD G5, build `G5_NWD_S212851.20260729.101827`, dimensioni logiche 768×1024, Android 13 rilevato nel contesto diagnostico precedente.
- Proprietà iniziali: `persist.camera.early.preview.format=CVBS-NTSC`, `persist.vendor.sensor.tp9951.format=CVBS-NTSC`, `persist.sys.nwd.hacamera.ctrl=tp2850`. Log: probe riuscito di `tp9951_csi1` (camera id 1), FactorySettingManager restituisce TP9951, CameraUtils/CameraManager riportano CVBS-NTSC. TP9951 è il decoder rilevato; il riferimento tp2850 nella configurazione non prova la presenza fisica di un secondo decoder.
- Database impostazioni: `backcar_camera_standard=CVBS-NTSC`, `aux_camera_standard=CVBS-NTSC`, `key_new_avm_camera_std=AHD1080P-25Hz` (quest'ultima è impostazione AVM, non prova del formato effettivo della retrocamera). Il segnale della Kalakus è coerente con CVBS-NTSC; la risoluzione del buffer di elaborazione non dimostra la risoluzione nativa del sensore.
- Retromarcia disinserita: `sys.nwd.camera.core.state=0`; inserita: `=1`; uscita da R: ritorno a 0. Le proprietà persist.camera.rvc.status e persist.nativecamera.rvc.status risultano off anche con R inserita, quindi non sono indicatori affidabili dello stato operativo in questa configurazione. Il canale del sensore è BACKCAR. Cambio schermata automatico via CANBUS già verificato.
- Nodi osservati: `/sys/class/cam_sensor_ctrl/cam_sensor_id1`, `/sys/class/nwd/nwd_uevent/nwd_os_msg`, `/sys/class/nwd_camera/format_uevent/status`; il percorso ipotetico /sys/kernel/tp2850 non esiste. Non scrivere nei nodi di sistema.
- Backup APK OEM effettuato sul PC utente nella cartella Desktop/NWD_G5_ORIGINALE/05_Retrocamera: CameraAllInOne_VP1.2.8.apk (3.389.896 byte), CameraCoreService_VP1.2.0.apk (1.678.656 byte), New_Factory_Setting_VP3.8.8.apk (3.479.934 byte). Nessuna reinstallazione, root, modifica APK o configurazione persistente necessaria. Dump UI e log numerati conservati sul PC, non pubblicare eventuali credenziali/ubicazioni presenti nei log.
- ADB wireless: _adb._tcp porta classica 5555 e _adb-tls-connect._tcp porta TLS dinamica (42333 nell'ultima rilevazione). Preferire la connessione TLS laddove associata; verificare ad ogni sessione con adb mdns services e adb devices -l, senza fissare la porta dinamica. Connessione TLS dell'ultima sessione ancora da confermare.

### 9.2 Formati video realmente mostrati dal menu OEM
Accesso a veicolo immobilizzato: inserire R in condizioni sicure, pressione prolungata circa 2 s al centro dell'immagine, aprire impostazioni retrocamera, scorrere la lista dei formati. Coordinate di riferimento sulla UI logica 768×1024: pressione (384,226), impostazioni (221,365); verificare UI corrente prima di ripetere.
Dump UI 19_Reverse_Settings.txt, 20_Reverse_Formats.txt e 21_Reverse_Formats_End.txt: lista di otto modalità abilitate osservate:
- CVBS-NTSC; CVBS-PAL.
- AHD720P-25Hz; AHD720P-30Hz; AHD1080P-25Hz.
- TVI720P-25Hz; TVI720P-30Hz; TVI1080P-25Hz.
Non risultano disponibili nel menu osservato AHD1080P-30Hz o 2K; eventuali stringhe presenti negli APK non equivalgono a supporto effettivo. Il menu prova la selezionabilità di AHD1080P-25Hz, non la ricezione video fisica, che sarà collaudata con la nuova camera. Conservare CVBS-NTSC come riferimento di test della Kalakus; non cambiare formato finché non necessario.

### 9.3 Scelta della nuova retrocamera
- Confrontate AUTO-VOX CAM7-U e Vtopek P069. Preferita Vtopek P069 (prezzo mostrato 39,99 €, spedizione Amazon da confermare al checkout) per supporto dichiarato AHD1080P/720P e CVBS, montaggio regolabile e prezzo. AUTO-VOX alternativa (60,09 € indicativi).
- Vtopek: 12–24 V, RCA video 6 m, spina intermedia mini 4 pin, rotazione dichiarata 360° e inclinazione ±/fino a 45° secondo descrizione commerciale, fissaggio adesivo o viti. Supporto AHD1080P 25 fps dichiarato nelle risposte del venditore/assistente Amazon, NON confermato da manuale o test fisico; verificare prima del montaggio. Non interpretare la mini-spina come ingresso reverse: è un connettore del cablaggio camera, pinout effettivo da verificare.
- Assorbimento nominale, massimo e spunto Vtopek non comunicati dal produttore. Non trasferire al modello Vtopek il consumo pubblicizzato per AUTO-VOX.
- Obiettivo: montaggio discreto sopra la targa verso il centro/sotto maniglia del portellone, senza sostituire le luci targa e senza forare se possibile. Verificare spazio, angolo, adesione, passaggio dello spinotto, tenuta e soffietto prima di decidere un eventuale foro. Nessuna foratura effettuata; nessun percorso definitivo certificato.

### 9.4 Misure elettriche aggiuntive e correzione della funzione del giallo
| Misura/prova riferita dall'utente | Esito |
|---|---|
| Continuità tra giallo sottile anteriore del cavo lungo Kalakus e rosso libero posteriore | Sì |
| Continuità dello stesso giallo con contatto centrale della presa/spina DC rossa posteriore (puntale inserito) | Sì |
| Continuità fra giallo anteriore e nero posteriore | No |
| Continuità fra nero posteriore e contatto esterno DC | Sì |
| Giallo del cavo connesso al rosso uscente dal cablaggio radio | Kalakus funziona |
| Tensione sul ramo posteriore, riferimento a punto massa iniziale inadeguato | 0,5 V in R; 0,016 V fuori R (misure superate dalla massa migliore) |
| Tensione sul rosso posteriore dopo collegamento radio, riferimento serratura bagagliaio su metallo non verniciato | 11,84 V in R; 0,055 V fuori R |

Conclusione: nel cavo Kalakus in esame il giallo sottile è elettricamente collegato al positivo posteriore DC, non un conduttore di trigger indipendente. L'uscita rossa radio ha alimentato la Kalakus in prova e segue R; portata elettrica e protezione dell'uscita NON note. La tensione non dimostra capacità di corrente. Una protezione sul ramo esterno non garantisce protezione dell'elettronica radio. La serratura è stata usata come riferimento di misura, non approvata come massa permanente. Collegamento provvisorio radio ancora da scollegare (non attestare scollegamento non comunicato).

### 9.5 Decisione aggiornata: usare la retromarcia per l'alimentazione
L'utente ha scelto di non rischiare sovraccarico dell'uscita radio. Schema funzionale previsto (verificare pinout del kit Vtopek quando disponibile; non applicare il pinout Kalakus alla nuova camera):
```text
FORD FIESTA — POSTERIORE
  positivo lampada R azzurro/turchese (12 V in R, 0 V off)
          +-- lampada retromarcia originale (invariata)
          +-- [fusibile nuovo ramo, vicino al prelievo] --> + camera
  punto massa idoneo verificato -----------------------> - camera
  camera Vtopek -- cablaggio di fabbrica/mini-spina -- RCA video 6 m
                                                       |
  OSSURET NWD G5 presa A / RCA CAMERA <------------------+
  rosso uscita radio e eventuale filo ausiliario: isolati separatamente
  CANBUS: attivazione automatica della schermata in R
```
Non collegare insieme alimentazione radio e positivo retromarcia. Prima del cablaggio definitivo confermare compatibilità del ramo lampada con il carico aggiuntivo, assorbimento della camera (incluso spunto), sezione effettiva dei cavi e stabilità del segnale/alimentazione; se non verificabili, fare valutare il circuito da un elettrauto prima di derivarlo. Isolare i cavi a circuito disalimentato, mantenere il circuito luce originale integro. Non considerare ancora approvato un collegamento permanente.
- Portafusibile ATO stagno previsto: Gebildet oppure equivalente automotive; kit esaminato con fusibili a partire da 3 A, da procurare separatamente il valore appropriato. 1 A resta proposta preliminare, non valore definitivo. Il fusibile protegge il nuovo ramo e deve essere dimensionato anche sul conduttore più debole.
- Cavo proposto DCSk FLRY-B 0,75 mm² rosso/nero 2×10 m, circa 18,42 € mostrati, rame dichiarato ECu (non CCA), ISO 6722, -40/+105 °C secondo informazioni commerciali. Non adottare la corrente pubblicizzata di 48 A come portata utile. Idoneità a flessione ripetuta nel soffietto, caratteristiche effettive e lunghezza del percorso da verificare; prevedere adeguato scarico di trazione e protezione.
- T-Tap e giunti termoretraibili già disponibili; preferire connessione automotive compatibile e resistente a vibrazioni/umidità, senza alterare la lampada. Il cavo RCA da 6 m in dotazione evita acquisto di una prolunga video salvo misura del percorso.

### 9.6 Prossimo collaudo
1. Confermare disponibilità/acquisto della P069 e verificare manuale, connettori, alimentazione, formato e assorbimento effettivi. Non forare in questa fase.
2. Scollegare e isolare l'alimentazione provvisoria radio con impianto disalimentato; predisporre alimentazione protetta solo dopo verifica del ramo e della massa definitiva.
3. Provare la camera a veicolo fermo e immobilizzato, selezionando AHD1080P-25Hz sia lato camera sia nel menu radio; confrontare stabilità/qualità con AHD720P-25Hz e CVBS se necessario. Verificare formato realmente ricevuto, immagine giorno/notte, linee guida, assenza di artefatti, funzionamento della lampada R e delle due luci targa.
4. Definire percorso reale, passacavo, tenuta e fissaggio; procedere al montaggio permanente solo dopo collaudo elettrico e meccanico. Nessuna prova AHD reale, montaggio definitivo, modifica software, CI o release effettuati in questa sessione.
