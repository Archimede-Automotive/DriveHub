# DriveVideo — avvio (2026-12-30)

Stato: pianificato; l'utente ha scelto Claude quale sviluppatore. Repository prevista Archimede-Automotive/DriveVideo, non presente nella lista accessibile verificata; nessun codice, firma, CI o release. Proposta iniziale applicationId com.archimede.drivevideo e versione 0.1.0, da confermare nel progetto. Fonte: [audit Video OEM](NWD-G5-integration-2026-12-25.md), [specifiche autoradio](../AUTORADIO_SPECIFICATIONS.md), [protocollo](../AGENTS.md).

## Specifiche iniziali proposte
- App Android originale, Kotlin, Media3/ExoPlayer, Gradle wrapper, UI adattiva; Android 13 API 33 reale, 768×1024 mdpi, RAM 4 GiB/storage 64 GB, layout runtime con barre/insets/resize, giorno/notte, grandi controlli e identità Archimede. Usare componenti e design originali; mockup da sottoporre a utente. Non riprodurre codice, asset o UI OEM.
- MVP video locali/USB via SAF e URI content, libreria/cartelle, miniature locali, riproduzione, pausa, seek, durata, velocità, sottotitoli se supportati, resume posizione su scelta utente, errori formato e USB disconnessa; gestione lifecycle, audio focus/chiamate/navigazione, niente autoplay e nessun playback in background di default. Formati/codec da testare, non promettere supporto universale.
- Privacy offline: niente INTERNET, analytics, account, cloud, pubblicità, microfono, camera, posizione, contatti, SMS o permessi privilegiati; storage minimo con selezione esplicita, niente MANAGE_EXTERNAL_STORAGE; non pubblicare media personali, firmware, APK OEM, codice JADX, log, segreti o chiavi.
- Sicurezza veicolo: video visibile solo con stato fermo affidabile; stato assente/obsoleto/disconnesso o marcia => blocco/pausa, nessuna scorciatoia; DriveCAN futuro tramite IPC autenticato, nessun accesso CAN diretto/scrittura, niente dati simulati in produzione; test synthetic distinti. Retrocamera/dashcam e servizi OEM intatti; nessuna disattivazione prima dell'alternativa verificata.
- DriveHome integrazione modulare con intent espliciti e ACTION_VIEW video/* content URI con grant temporaneo; nessuna dipendenza obbligatoria da app OEM, DriveFiles eventuale. Definire contratto, validare input; non assumere accesso a servizi privilegiati.
- CI lint/test/build e controlli oggettivi layout, privacy, sicurezza, regressioni; firma permanente con secret autorizzati e certificato verificato, checksum SHA256; APK solo GitHub Releases (mai Artifacts), prerelease per prova. Collaudo fisico/grafico esclusivamente utente. Nessun bypass o risultato inventato. Aggiornare DriveHub e DriveVideo.txt dopo milestone, link run diretto; segnalare eventuali accessi mancanti.

## Prossimo passo
Creare repository privata preferibilmente (pubblica solo scelta utente per costi/visibilità), README, CLAUDE.md/AGENTS.md, docs, .gitignore e progetto Android da Claude. Non aggiungere dump OEM. Audit riferimenti esterni Video ancora pendente. Nessuna modifica dispositivo.

## 2026-12-30 — 0.1.0: prima implementazione integrata in main
- Repository Archimede-Automotive/DriveVideo (pubblica; la nota precedente «non presente» è superata). [PR #1](https://github.com/Archimede-Automotive/DriveVideo/pull/1), merge ffd7332b5b4927661242ca0cca95539e23c486fa.
- Completato: libreria SAF/USB, miniature, ricerca/ordinamento, preferiti, cronologia, playlist, ripresa su scelta, velocità, proporzioni, audio/sottotitoli, italiano/inglese, blocco video fail-closed, nessuna rete.
- CI: [PR verde 52855070325](https://github.com/Archimede-Automotive/DriveVideo/actions/runs/52855070325), [main verde 52856161231](https://github.com/Archimede-Automotive/DriveVideo/actions/runs/52856161231): test unitari, lint, build release non firmata, controllo permessi, 2 test strumentali su emulatore API 33. Run falliti precedenti: 52852928496 e 52853975386 (lint sulle miniature, corretto).
- NON eseguito: firma, release (0 pubblicate, secret non configurati, vedi docs/RELEASE_SETUP.md), installazione e collaudo su NWD G5, prova codec/USB/audio.
- Blocco funzionale: il video resta sempre bloccato finché non esiste una fonte autenticata della velocità. Il contratto porte DriveCAN v2 non la contiene e ammette solo DriveHome.
- Grafica: provvisoria. [Mockup proposti, NON approvati](https://claude.ai/artifact/Vc5RsNtYqsLXiMjCH3UwE8) (privati dell'utente).
- Fonti Google Drive (01_PROTOCOLLO.txt, DriveVideo.txt) non accessibili: TXT NON aggiornato.
- Prossimo: scelta utente sui mockup; configurazione firma; contratto velocità in DriveCAN (attività coordinata).


## 2026-12-31 — Decisione utente: blocco video configurabile, DriveCAN facoltativo
Prevale sulle note precedenti «blocco sempre, nessuna scorciatoia» e «DriveCAN necessario».
- Audio, libreria e comandi sempre disponibili. DriveCAN è integrazione facoltativa, non blocca lo sviluppo.
- Display conducente: predefinito solo con veicolo fermo verificato; opzione in Impostazioni per confermare «auto parcheggiata» (per video, decade uscendo dal primo piano). Una fonte di velocità che fornisce dati prevale sempre; nessuna opzione mostra video con movimento rilevato.
- Video su display Android secondario dichiarato dall'utente come riservato ai passeggeri.
- Limite: senza fonte di velocità la conferma non rileva la partenza del veicolo. GPS facoltativo NON implementato (richiederebbe il permesso posizione, da decidere).
- Norma: l'art. 173 CdS vieta al conducente l'uso di tablet e dispositivi analoghi in marcia; nessuna verifica legale di conformità dell'app eseguita.
- [PR #2](https://github.com/Archimede-Automotive/DriveVideo/pull/2), merge 99a55f190752f52ebef765fae5d73c90b362528b; [CI PR 52953995962](https://github.com/Archimede-Automotive/DriveVideo/actions/runs/52953995962) e [CI main 52955138050](https://github.com/Archimede-Automotive/DriveVideo/actions/runs/52955138050) SUCCESS. Release: nessuna (firma non configurata).
- NON eseguito: collaudo NWD G5, verifica uscita schermo secondario, mockup aggiornati di Impostazioni/conferma; DriveVideo.txt su Drive non accessibile, non aggiornato.

## 2027-01-02 — GPS facoltativo, firma standard, mockup Premium
- Decisione utente: GPS opzionale come fonte supplementare (supera il divieto iniziale di posizione, solo per questa funzione). Spento in origine, solo GPS_PROVIDER in primo piano, può solo bloccare; blocco mantenuto senza segnale. Non rileva movimento molto lento o senza segnale. Nessuna rete. DriveCAN resta facoltativo.
- [PR #3](https://github.com/Archimede-Automotive/DriveVideo/pull/3), merge 6a7eaea279f1bc13f8a8d38cfbd5d32747bce8c8 con [skip ci]; [CI 53232694267](https://github.com/Archimede-Automotive/DriveVideo/actions/runs/53232694267) SUCCESS sul candidato 4fc98969.
- Firma: 4 secret DRIVEVIDEO_* e variabile DRIVEVIDEO_CERT_SHA256; [procedura da telefono/Codespaces](https://github.com/Archimede-Automotive/DriveVideo/blob/main/docs/RELEASE_SETUP.md). Chiave NON ancora generata; poi avvio manuale del workflow su main. Release: nessuna.
- [Mockup Premium](https://claude.ai/artifact/Vc5RsNtYqsLXiMjCH3UwE8): 768×1024 con barre 48/120 e Freeform 768×816; PROPOSTI, non approvati, non implementati nell'app, non controllati con rendering.
- Non eseguito: collaudo NWD G5, prova GPS reale. DriveVideo.txt su Drive NON aggiornato (Drive non collegato).

## 2027-01-02 — Mockup completi in attesa di approvazione
- Checkpoint di partenza: main 6a7eaea, DriveHub d169172. Nessuna modifica al repo app, nessuna CI o release.
- [Mockup](https://claude.ai/artifact/Vc5RsNtYqsLXiMjCH3UwE8) aggiornati: 40 tavole (10 schermate, notte/giorno, 768×1024 e Freeform 768×816); aggiunti ordinamento, menu del video, dialoghi riprendi/opzioni/tracce/codec, schermo passeggeri, GPS. Controllo overflow del rendering senza errori; ispezione visiva di due fogli su quattro. NON approvati, NON implementati.
- Proposta da approvare: «Dimentica cartelle» e «Codec» spostati dalla libreria in Impostazioni.
- Dopo approvazione: riproduzione fedele, senza reinterpretazioni.
- Standard firma verificato sui workflow di DriveHome, DriveNav, DriveCAN, DriveSecurity, DriveLink: secret <APP>_* e variabile <APP>_CERT_SHA256, PKCS12. DriveVideo conforme; manca la copia privata su Drive presente in alcune app. DriveWave e DriveRoad non leggibili.
- Chiave e secret non ancora configurati (attività dell'utente); release: 0. DriveVideo.txt su Drive non aggiornato (Drive non collegato).

## 2027-01-02 — Firma: tentativo diretto e comando unico
- Richiesta utente di configurare direttamente: impossibile dalla sessione, API secret/variabili Actions HTTP 403 dal proxy (lettura di secret, chiave pubblica e variabili). Nessuna chiave generata, nessun secret, workflow non avviato, release 0.
- Aggiunto `scripts/configure-signing.sh` (PR #4, main 1370435, [skip ci]): il proprietario lo esegue in Codespaces; crea chiave, fa scaricare il backup fuori dal repo, salva e verifica secret e impronta, avvia il workflow. Provato con gh simulato; non provato su Codespaces/GitHub reali.
- DriveVideo.txt su Drive non aggiornato (Drive non collegato).

## 2027-01-02 — Firma configurata dall'utente, release in attesa di autorizzazione
- Dichiarato dall'utente: 4 secret DRIVEVIDEO_*, variabile DRIVEVIDEO_CERT_SHA256 configurati a mano; drivevideo.p12 scaricato e conservato. Chiave permanente: NON rigenerare né sostituire.
- Non verificabile dalla sessione (API secret/variabili HTTP 403). Verifica effettiva nel job release: firma, confronto impronta prima di pubblicare, ricontrollo dell'APK scaricato. Con valori mancanti il run resta verde ma NON pubblica.
- Pronto: main 13704350d0d85002ee6e9794daf28d5f7109d855, versione 0.1.0 (code 1), nessun tag v0.1.0, release 0. Workflow NON avviato: attende autorizzazione utente.
- ATTENZIONE: un push su main senza [skip ci] avvierebbe la release.
- Grafica provvisoria (mockup non approvati). DriveVideo.txt su Drive non aggiornato (Drive non collegato).

## 2027-01-02 — Release 0.1.0 autorizzata e workflow avviato
- Autorizzazione utente ricevuta; avvio manuale su main 13704350d0d85002ee6e9794daf28d5f7109d855: [run 53304483499](https://github.com/Archimede-Automotive/DriveVideo/actions/runs/53304483499), stato in_progress all'unico controllo. Esito NON verificato, nessun monitoraggio.
- Release attesa: v0.1.0 prerelease. Un run verde senza release indica secret/variabile mancanti.
