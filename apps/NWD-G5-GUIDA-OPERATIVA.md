# FordFiesta | Archimede Automotive
# GUIDA OPERATIVA PERSONALE — OSSURET NWD G5
Versione 0.1 — 31 dicembre 2026
Android 13 / API 33 — Windows CMD — guida da ampliare durante il progetto

Questa guida consente al proprietario di gestire autonomamente l'autoradio.
PASS = eseguito con esito positivo sul dispositivo; PROCEDURA = riferimento operativo, non necessariamente collaudato in questa sessione.
Le impostazioni OEM possono variare dopo aggiornamenti firmware. Non eseguire tutti i comandi in sequenza: scegliere soltanto l'operazione desiderata.
Lavorare a vettura ferma. Non forzare riavvii con audio in riproduzione, non modificare MCU/GPIO, DSP o firmware senza una procedura verificata. Non registrare altre persone senza consenso.
Non condividere codici di pairing, chiavi ADB, indirizzi di rete privati o log con dati personali.

## 1. Preparazione del PC (CMD, non PowerShell)
Aprire Prompt dei comandi. Entrare nella cartella Platform Tools:
    cd /d "%USERPROFILE%\Downloads\platform-tools-latest-windows\platform-tools"
    adb version

Cartella ufficiale dei report:
    set "DIAG=%USERPROFILE%\Desktop\NWD_G5_ORIGINALE\04_Diagnostica_ADB"
    if not exist "%DIAG%" mkdir "%DIAG%"

Le variabili DEVICE e DIAG valgono soltanto nella finestra CMD corrente.
Usare sempre adb -s "%DEVICE%" per indirizzare i comandi all'autoradio giusta.

## 2. Individuare indirizzo IP e porta ADB wireless (PASS)
PC e autoradio devono essere sulla stessa rete raggiungibile; sull'autoradio
attivare Debug wireless nelle Opzioni sviluppatore, se non gia attivo.
    adb mdns services
Cercare la riga _adb-tls-connect._tcp: l'ultimo campo e IP:PORTA.
La porta puo cambiare a ogni riaccensione; NON riutilizzare alla cieca la vecchia.
La riga _adb._tcp :5555 non e la connessione TLS utilizzata normalmente.
Se non compare nulla, controllare rete e Debug wireless, attendere e ripetere.

## 3. Connettere ADB (PASS)
Sostituire IP:PORTA con il valore trovato al punto 2; non sono parole da lasciare letterali.
    set "DEVICE=IP:PORTA"
    adb connect %DEVICE%
    adb devices -l
Risultato atteso: connected to ... e device nell'elenco. Se la porta cambia,
ripetere i punti 2 e 3 e aggiornare DEVICE.
Verifica rapida:
    adb -s "%DEVICE%" shell getprop ro.build.version.release

## 4. Associare il PC per la prima volta (PROCEDURA)
Se non gia associato, in Debug wireless scegliere Associa dispositivo con
codice di associazione. Annotare IP, PORTA_ASSOCIAZIONE e codice mostrati.
    adb pair IP:PORTA_ASSOCIAZIONE
Digitare il codice quando richiesto. Non salvarlo nei report.
La porta di associazione NON e quella di connessione. Tornare ai punti 2-3.
Se l'associazione esiste gia, non ripeterla inutilmente.
A lavoro terminato, disattivare Debug wireless se non serve e non esporre ADB a Internet.

## 5. Disconnettere, kill-server e riavvio ADB (PROCEDURA)
Disconnette soltanto questa autoradio:
    adb disconnect %DEVICE%
Se ADB e bloccato o conserva connessioni vecchie:
    adb kill-server
    adb start-server
    adb mdns services
Poi riconnettersi con il punto 3. kill-server termina il server ADB sul PC,
non spegne l'autoradio e non cancella app o dati; interrompe tutte le sessioni ADB di quel PC.
Per pulire la schermata CMD:
    cls

## 6. Microfono esterno e interno (PASS esterno, ripristino interno documentato)
Il microfono cablato era collegato ma la configurazione originale era 0.
Il servizio OEM SettingService VP4.6.7 legge Settings.System key_external_mic.
1 richiede selezione esterna; 0 ripristina la configurazione originale.
Rilevata applicazione della configurazione all'avvio del servizio e al passaggio MCU 0->1.
Fonte: SettingManager.java, righe 1170, 2787, 4579-4620. Non inviare direttamente comandi MCU o GPIO.

Leggere il valore corrente:
    adb -s "%DEVICE%" shell settings get system key_external_mic

Attivare il microfono esterno:
    adb -s "%DEVICE%" shell "settings put system key_external_mic 1 && settings get system key_external_mic"
Risultato atteso: 1.

Ritornare al microfono interno / configurazione originale:
    adb -s "%DEVICE%" shell "settings put system key_external_mic 0 && settings get system key_external_mic"
Risultato atteso: 0. Il ripristino del valore e documentato dal sorgente; una nuova prova fisica del percorso interno non e stata svolta dopo il cambio del 31/12.

Dopo ogni cambio: fermare l'audio, spegnere normalmente il quadro, attendere
lo spegnimento dell'autoradio, riaccendere normalmente. Non forzare adb reboot.
Poi riconnettere ADB e verificare nuovamente il valore.

Test locale: aprire Audio Recorder in Freeform se ancora installato:
    adb -s "%DEVICE%" shell am start --windowingMode 5 -n com.dimowner.audiorecorder/com.dimowner.audiorecorder.v2.app.HomeActivity
Registrare a vettura ferma, parlare a voce bassa vicino al microfono selezionato,
confrontare distanza e volume della voce, riascoltare.
Il 31/12/2026, impostazione 1 persistente dopo riaccensione e registrazione positiva
riferita dal proprietario. Non abbiamo misurato sensibilita in dB o isolato
strumentalmente il trasduttore. Telefonia HFP con impostazione 1 ancora da verificare.
Durante una nuova registrazione, per diagnostica leggere:
    adb -s "%DEVICE%" shell dumpsys media.audio_policy > "%DIAG%\Microfono_Registrazione_Attiva.txt"
Il nome logico BUILTIN_MIC da solo non identifica il trasduttore fisico.

## 7. App e processi: identificare prima di intervenire
Elenco pacchetti e UID:
    adb -s "%DEVICE%" shell pm list packages -U
Cercare un nome (esempio DriveHome):
    adb -s "%DEVICE%" shell "pm list packages | grep -i drivehome"
App attualmente in primo piano:
    adb -s "%DEVICE%" shell "dumpsys window | grep mCurrentFocus"
Processi attivi:
    adb -s "%DEVICE%" shell ps -A
Pacchetto APK installato:
    adb -s "%DEVICE%" shell pm path NOME_PACCHETTO
Sostituire NOME_PACCHETTO con il nome esatto, mai con il nome visibile o un PID presunto.

## 8. Arrestare un'app (kill dell'app, distinto da kill-server)
Per una sola app non essenziale, non in uso, e a vettura ferma:
    adb -s "%DEVICE%" shell am force-stop NOME_PACCHETTO
Questo arresta l'app e i suoi servizi e puo sospenderne notifiche e funzioni in background fino al nuovo avvio. Non disinstalla e non cancella i dati.
Per tentare soltanto la rimozione dei processi in background che Android considera eliminabili:
    adb -s "%DEVICE%" shell am kill NOME_PACCHETTO
am kill puo non avere effetto su servizi attivi; non usare kill -9 sui processi di sistema.
Riavviare l'app da launcher; non eseguire force-stop su sistema, audio, CAN, retrocamera,
Bluetooth, launcher attivo, navigazione in uso o servizi essenziali.
Per verificare se un'app ha processi:
    adb -s "%DEVICE%" shell pidof NOME_PACCHETTO
Una risposta vuota indica nessun PID trovato con quel nome; non prova assenza di altri processi.
Non confondere app in cache con app che utilizzano realmente CPU: prima misurare.

## 9. Disabilitare e ripristinare app (solo dopo analisi e approvazione)
Elenco delle app disabilitate:
    adb -s "%DEVICE%" shell pm list packages -d --user 0
Controllare lo stato originale e salvarlo:
    adb -s "%DEVICE%" shell dumpsys package NOME_PACCHETTO > "%DIAG%\Pacchetto_Prima.txt"
Disabilitare solo pacchetti non essenziali gia verificati:
    adb -s "%DEVICE%" shell pm disable-user --user 0 NOME_PACCHETTO
Ripristinare stato predefinito SOLO se lo stato precedente era default (enabled=0):
    adb -s "%DEVICE%" shell pm default-state --user 0 NOME_PACCHETTO
Se era esplicitamente enabled, il ripristino appropriato e pm enable --user 0.
Esempio documentato: com.quicinc.voice.activation, disabilitato il 31/12/2026;
rollback a default-state (stato iniziale enabled=0). Audio e chiamata funzionavano
dopo disabilitazione; non confondere con com.nwd.media.scanner o com.nwd.activation.
Non disabilitare OEM FileManager finche non verificato il supporto USB e le dipendenze.
Non usare pm uninstall per semplice ottimizzazione.

## 10. Screenshot, UI e log (PASS)
Salvare SEMPRE nella cartella diagnostica, non sul Desktop sciolto.
Screenshot:
    adb -s "%DEVICE%" exec-out screencap -p > "%DIAG%\Screenshot.png"
Aprire il file:
    start "" "%DIAG%\Screenshot.png"
Estrarre testi da UI senza screenshot:
    adb -s "%DEVICE%" shell uiautomator dump /sdcard/Archimede_UI.xml
    adb -s "%DEVICE%" pull /sdcard/Archimede_UI.xml "%DIAG%\Archimede_UI.xml"
    powershell -NoProfile -Command "$x=[xml](Get-Content -Raw '%DIAG%\Archimede_UI.xml'); $x.SelectNodes('//node') | ForEach-Object {$_.text; $_.'content-desc'} | Where-Object {$_} | Select-Object -Unique"
Log completo:
    adb -s "%DEVICE%" shell logcat -b main -b system -d -v threadtime > "%DIAG%\Logcat.txt"
Non pubblicare log integrali; possono contenere dati personali.

## 11. Prestazioni: RAM e CPU (PASS)
    adb -s "%DEVICE%" shell "cat /proc/meminfo | grep -E 'MemTotal|MemAvailable|MemFree|Cached|SwapTotal|SwapFree'"
    adb -s "%DEVICE%" shell dumpsys meminfo > "%DIAG%\Performance_Memoria.txt"
    adb -s "%DEVICE%" shell dumpsys cpuinfo > "%DIAG%\Performance_CPU.txt"
    adb -s "%DEVICE%" shell top -b -n 3 -d 2 -m 15 > "%DIAG%\Performance_Top.txt"
MemAvailable e piu utile di MemFree; RSS include memoria condivisa, PSS la ripartisce.
800% CPU indica 8 core nella scala di top; 100% circa un core, non tutta la CPU.
Per i processi in cache:
    adb -s "%DEVICE%" shell dumpsys activity oom > "%DIAG%\Performance_OOM.txt"
Non arrestare app soltanto perche compaiono fra processi cached.

## 12. File, APK e aggiornamenti (PROCEDURE)
Copiare un file dal PC all'autoradio:
    adb -s "%DEVICE%" push "C:\percorso\file.txt" /sdcard/Documents/file.txt
Copiare da autoradio a PC:
    adb -s "%DEVICE%" pull /sdcard/Documents/file.txt "%DIAG%\file.txt"
Installare aggiornamento di una nostra app solo da GitHub Releases ufficiali,
controllando versione, firma e hash previsti (mai Actions Artifacts):
    certutil -hashfile "C:\percorso\app.apk" SHA256
    adb -s "%DEVICE%" install -r "C:\percorso\app.apk"
Se firma incompatibile o errore di installazione, fermarsi; non disinstallare
per forzare un aggiornamento. Conservare APK e dati importanti.
Material Files: apertura/salvataggio file e gestione locale provati; supporto
OPEN_DOCUMENT_TREE assente e USB da verificare.

## 13. Aggiornamento continuo della guida
Aggiungere nuove procedure solo quando sono state documentate; indicare
data, scopo, esito atteso, baseline, eventuali limiti e rollback.
Tenere sincronizzati il file Google Drive e la copia tecnica DriveHub.
Non duplicare le istruzioni in file diversi senza rinviare alla guida.
Riferimenti tecnici:
- DriveHub/apps/NWD-G5-integration-2026-12-25.md
- DriveHub/apps/NWD-G5-PIANO-OPERATIVO.md
- Google Drive > FordFiesta > Hardware > NWD-G5-integration-2026-12-25.txt
- Checkpoint microfono esterno: e8eb71fcfce7dc31ead869fa75025fd7fc7829ed

Da aggiungere quando collaudato: selezione sorgenti CAN e popup Archimede,
gestione launcher/barre, installazione app di progetto, retrocamera protetta,
USB, diagnostica completa audio e telefonia HFP, ripristino dispositivo.

## 14. Regolazione guadagno microfono Bluetooth (UI OEM, collaudo in corso)
Percorso verificato il 01/01/2027: Car Settings > Factory setting (accesso OEM abituale) > Customized Setting > bt mic gain. Valore originale 6; opzioni visibili -1, 0..7. Non alterare altre impostazioni o importare/reset configurazioni. A vettura ferma, dopo autorizzazione, selezionare un solo valore e premere Save: attenzione, il dispositivo si riavvia automaticamente. Fermare audio prima, non interrompere alimentazione durante il riavvio. Dopo avvio riconnettere ADB (punti 2-3) e verificare:
    adb -s "%DEVICE%" shell "getprop | grep -Ei 'btmic|double.mic|blinkbt.*aec'; settings get system key_external_mic"
Prova 6 -> 5 eseguita: gain/gain2 88 -> 86 verificati, AEC Bluetooth/CarPlay 10, double mic 1 e microfono esterno 1 invariati. I numeri sono codici OEM e non dB. Qualita telefonica ancora da verificare: non considerare il valore 5 come soluzione definitiva. Ripristino: stesso menu, selezionare 6, Save, attendere riavvio naturale del servizio e verificare 88/88. Non usare setprop o comandi MCU/EEPROM diretti. Se il problema persiste, confrontare voce e rumore durante chiamata con interlocutore consenziente, ripristinare se peggiora. 

Aggiornamento collaudo 01/01/2027: dopo prova telefonica con livello 5 il proprietario riferisce esito positivo ("perfetto adesso"). Configurazione consigliata per questa unita sulla base del collaudo personale: microfono esterno 1, bt mic gain 5 (codici 86/86), AEC 10/10 e doppio microfono 1 invariati. Mantenere il valore; non ridurre ulteriormente senza bisogno. Valutazione soggettiva, non misura acustica calibrata o prova in ogni condizione. Ripristino 6 (88/88) sempre disponibile come sopra.

## 15. Chiavette USB: collaudo e rimozione sicura (01/01/2027)
- Prova verificata con chiavetta 4 GB MBR/FAT32 ARCHIMEDE: USB 1 -> /mnt/media_rw/udisk3; USB 2 -> /mnt/media_rw/udiskh; USB singola senza etichetta -> /mnt/media_rw/udisk. Mappatura osservata collegando una chiavetta alla volta; non garantita con piu dispositivi simultanei. Material Files: cartella creata e file di prova copiato/letto. Tutte le porte montano e mostrano il file.
- Da CMD con ADB connesso: adb -s IP:PORTA shell "sm list-disks; sm list-volumes all; ls -l /mnt/media_rw". Sostituire IP:PORTA con il device attuale da adb devices. Individuare il volume public corretto, non usare private/emulated.
- Chiudere file e trasferimenti, poi: adb -s IP:PORTA shell "sm unmount public:8,1 && sm list-volumes all". Sostituire public:8,1 con l'identificativo effettivo rilevato. Solo dopo unmounted scollegare fisicamente. Se fallisce, non forzare; chiudere app e riprovare.
- Se il disco e rilevato ma manca il volume, verificare su Windows in PowerShell Get-Disk (BusType USB), Get-Partition e Get-Volume. Nel caso osservato offset 0 e tipo MBR 4 non coerente con FAT32: ripartizionamento MBR/FAT32 risolutivo. Non formattare come primo tentativo. Prima di ogni cancellazione backup, consenso esplicito, identificazione univoca del disco USB per nome/capacita, verifica che non sia disco di sistema/avvio. DiskPart: list disk, select disk N (N verificato), detail disk, fermarsi e verificare; solo se autorizzato clean, convert mbr, create partition primary, format fs=fat32 quick label=ARCHIMEDE, assign, exit, un comando per volta. Tutti i dati preesistenti vengono persi. Verificare nuovamente offset, tipo MBR e filesystem. Espellere da Windows prima di collegarla all'autoradio.
