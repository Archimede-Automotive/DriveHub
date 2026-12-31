# Ford Fiesta — Retrocamera Kalakus / OSSURET NWD G5
**Checkpoint: 31/12/2026 — collaudo elettrico e video preliminare riuscito; montaggio definitivo da completare.**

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
