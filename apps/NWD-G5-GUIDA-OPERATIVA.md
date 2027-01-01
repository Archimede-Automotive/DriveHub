# FordFiesta | Archimede Automotive
# GUIDA OPERATIVA PERSONALE — OSSURET NWD G5
Versione 0.2 — 1 gennaio 2027
Android 13 / API 33 — Windows CMD — guida da ampliare durante il progetto

## COME USARE QUESTA GUIDA

**PC — CMD:** esegui il comando sul computer, nella finestra Prompt dei comandi.
**AUTORADIO:** azione da effettuare sul touchscreen; non è un comando.
**AUTO:** azione fisica, sempre a vettura ferma.
**MODIFICA:** cambia configurazione o dati; leggi prima l'avvertenza e scegli solo se necessario.

Ogni riquadro COMANDO contiene UNA sola riga da copiare. Non copiare titoli, esempi di risultato o testo descrittivo. Premi Invio dopo ogni riga e attendi l'esito prima di passare alla successiva. I comandi contenenti `&&` sono intenzionalmente una sola riga. Non incollare due comandi separati senza separatore.

**Segnaposto:** sostituisci IP:PORTA, NOME_PACCHETTO e i percorsi indicati prima di eseguire. `%DEVICE%` e `%DIAG%` sono variabili CMD: dopo averle impostate, lasciale esattamente così. Se apri una nuova finestra CMD, devi reimpostarle.

Questa guida consente al proprietario di gestire autonomamente l'autoradio.
PASS = eseguito con esito positivo sul dispositivo; PROCEDURA = riferimento operativo, non necessariamente collaudato in questa sessione.
Le impostazioni OEM possono variare dopo aggiornamenti firmware. Non eseguire tutti i comandi in sequenza: scegliere soltanto l'operazione desiderata.
Lavorare a vettura ferma. Non forzare riavvii con audio in riproduzione, non modificare MCU/GPIO, DSP o firmware senza una procedura verificata. Non registrare altre persone senza consenso.
Non condividere codici di pairing, chiavi ADB, indirizzi di rete privati o log con dati personali.

## 1. Preparazione del PC (CMD, non PowerShell)
Aprire Prompt dei comandi. Entrare nella cartella Platform Tools:

**COMANDO 1 — PC (copia solo la riga nel riquadro):**

```text
cd /d "%USERPROFILE%\Downloads\platform-tools-latest-windows\platform-tools"
```

**COMANDO 2 — PC (copia solo la riga nel riquadro):**

```text
adb version
```

Cartella ufficiale dei report:

**COMANDO 3 — PC (copia solo la riga nel riquadro):**

```text
set "DIAG=%USERPROFILE%\Desktop\NWD_G5_ORIGINALE\04_Diagnostica_ADB"
```

**COMANDO 4 — PC (copia solo la riga nel riquadro):**

```text
if not exist "%DIAG%" mkdir "%DIAG%"
```

Le variabili DEVICE e DIAG valgono soltanto nella finestra CMD corrente.
Usare sempre adb -s "%DEVICE%" per indirizzare i comandi all'autoradio giusta.

## 2. Individuare indirizzo IP e porta ADB wireless (PASS)
**AUTO:** vettura ferma.
**AUTORADIO:** attiva Debug wireless nelle Opzioni sviluppatore, se non già attivo.
**PC:** collega il PC alla stessa rete raggiungibile dell'autoradio.

**COMANDO 1 — PC (copia solo la riga nel riquadro):**

```text
adb mdns services
```

Cercare la riga _adb-tls-connect._tcp: l'ultimo campo e IP:PORTA.
La porta puo cambiare a ogni riaccensione; NON riutilizzare alla cieca la vecchia.
La riga _adb._tcp :5555 non e la connessione TLS utilizzata normalmente.
Se non compare nulla, controllare rete e Debug wireless, attendere e ripetere.

## 3. Connettere ADB (PASS)
**PC — Passo 1:** sostituisci IP:PORTA con quello trovato al punto 2. Esempio: se compare 192.168.1.25:39123, usa quel valore; non usare l'indirizzo di esempio.

**COMANDO 1 — PC (copia solo la riga nel riquadro):**

```text
set "DEVICE=IP:PORTA"
```

**PC — Passo 2:** connetti e controlla i dispositivi con UN SOLO comando:

**COMANDO 2 — PC (copia solo la riga nel riquadro):**

```text
adb connect %DEVICE% && adb devices -l
```

**RISULTATO ATTESO (non copiare):** connected to ... e device nell'elenco. Se compare usage: adb connect HOST[:PORT], verifica di non avere unito i comandi senza `&&`. Se la porta cambia,
ripetere i punti 2 e 3 e aggiornare DEVICE.
Verifica rapida:

**COMANDO 3 — PC (copia solo la riga nel riquadro):**

```text
adb -s "%DEVICE%" shell getprop ro.build.version.release
```

## 4. Associare il PC per la prima volta (PROCEDURA)
**AUTORADIO:** se non già associato, in Debug wireless scegli Associa dispositivo con codice di associazione. Annotare IP, PORTA_ASSOCIAZIONE e codice mostrati.
**PC:**

**COMANDO 1 — PC (copia solo la riga nel riquadro):**

```text
adb pair IP:PORTA_ASSOCIAZIONE
```

Digitare il codice quando richiesto. Non salvarlo nei report.
La porta di associazione NON e quella di connessione. Tornare ai punti 2-3.
Se l'associazione esiste gia, non ripeterla inutilmente.
A lavoro terminato, disattivare Debug wireless se non serve e non esporre ADB a Internet.

## 5. Disconnettere, kill-server e riavvio ADB (PROCEDURA)
Disconnette soltanto questa autoradio:

**COMANDO 1 — PC (copia solo la riga nel riquadro):**

```text
adb disconnect %DEVICE%
```

Se ADB e bloccato o conserva connessioni vecchie:

**COMANDO 2 — PC (copia solo la riga nel riquadro):**

```text
adb kill-server
```

**COMANDO 3 — PC (copia solo la riga nel riquadro):**

```text
adb start-server
```

**COMANDO 4 — PC (copia solo la riga nel riquadro):**

```text
adb mdns services
```

Poi riconnettersi con il punto 3. kill-server termina il server ADB sul PC,
non spegne l'autoradio e non cancella app o dati; interrompe tutte le sessioni ADB di quel PC.
Per pulire la schermata CMD:

**COMANDO 5 — PC (copia solo la riga nel riquadro):**

```text
cls
```

## 6. Microfono esterno e interno (PASS esterno, ripristino interno documentato)
Il microfono cablato era collegato ma la configurazione originale era 0.
Il servizio OEM SettingService VP4.6.7 legge Settings.System key_external_mic.
1 richiede selezione esterna; 0 ripristina la configurazione originale.
Rilevata applicazione della configurazione all'avvio del servizio e al passaggio MCU 0->1.
Fonte: SettingManager.java, righe 1170, 2787, 4579-4620. Non inviare direttamente comandi MCU o GPIO.

Leggere il valore corrente:

**COMANDO 1 — PC (copia solo la riga nel riquadro):**

```text
adb -s "%DEVICE%" shell settings get system key_external_mic
```

Attivare il microfono esterno:

**COMANDO 2 — PC (copia solo la riga nel riquadro):**

```text
adb -s "%DEVICE%" shell "settings put system key_external_mic 1 && settings get system key_external_mic"
```

Risultato atteso: 1.

Ritornare al microfono interno / configurazione originale:

**COMANDO 3 — PC (copia solo la riga nel riquadro):**

```text
adb -s "%DEVICE%" shell "settings put system key_external_mic 0 && settings get system key_external_mic"
```

Risultato atteso: 0. Il ripristino del valore e documentato dal sorgente; una nuova prova fisica del percorso interno non e stata svolta dopo il cambio del 31/12.

**AUTO — Dopo ogni cambio:** fermare l'audio, spegnere normalmente il quadro, attendere lo spegnimento dell'autoradio, riaccendere normalmente. Non forzare adb reboot.
Poi riconnettere ADB e verificare nuovamente il valore.

Test locale: aprire Audio Recorder in Freeform se ancora installato:

**COMANDO 4 — PC (copia solo la riga nel riquadro):**

```text
adb -s "%DEVICE%" shell am start --windowingMode 5 -n com.dimowner.audiorecorder/com.dimowner.audiorecorder.v2.app.HomeActivity
```

Registrare a vettura ferma, parlare a voce bassa vicino al microfono selezionato,
confrontare distanza e volume della voce, riascoltare.
Il 31/12/2026, impostazione 1 persistente dopo riaccensione e registrazione positiva
riferita dal proprietario. Non abbiamo misurato sensibilita in dB o isolato
strumentalmente il trasduttore. Telefonia HFP verificata successivamente con esito soggettivo positivo dopo la regolazione del guadagno BT (sezione 14).
Durante una nuova registrazione, per diagnostica leggere:

**COMANDO 5 — PC (copia solo la riga nel riquadro):**

```text
adb -s "%DEVICE%" shell dumpsys media.audio_policy > "%DIAG%\Microfono_Registrazione_Attiva.txt"
```

Il nome logico BUILTIN_MIC da solo non identifica il trasduttore fisico.

## 7. App e processi: identificare prima di intervenire
Elenco pacchetti e UID:

**COMANDO 1 — PC (copia solo la riga nel riquadro):**

```text
adb -s "%DEVICE%" shell pm list packages -U
```

Cercare un nome (esempio DriveHome):

**COMANDO 2 — PC (copia solo la riga nel riquadro):**

```text
adb -s "%DEVICE%" shell "pm list packages | grep -i drivehome"
```

App attualmente in primo piano:

**COMANDO 3 — PC (copia solo la riga nel riquadro):**

```text
adb -s "%DEVICE%" shell "dumpsys window | grep mCurrentFocus"
```

Processi attivi:

**COMANDO 4 — PC (copia solo la riga nel riquadro):**

```text
adb -s "%DEVICE%" shell ps -A
```

Pacchetto APK installato:

**COMANDO 5 — PC (copia solo la riga nel riquadro):**

```text
adb -s "%DEVICE%" shell pm path NOME_PACCHETTO
```

Sostituire NOME_PACCHETTO con il nome esatto, mai con il nome visibile o un PID presunto.

## 8. Arrestare un'app (kill dell'app, distinto da kill-server)
Per una sola app non essenziale, non in uso, e a vettura ferma:

**COMANDO 1 — PC (copia solo la riga nel riquadro):**

```text
adb -s "%DEVICE%" shell am force-stop NOME_PACCHETTO
```

Questo arresta l'app e i suoi servizi e puo sospenderne notifiche e funzioni in background fino al nuovo avvio. Non disinstalla e non cancella i dati.
Per tentare soltanto la rimozione dei processi in background che Android considera eliminabili:

**COMANDO 2 — PC (copia solo la riga nel riquadro):**

```text
adb -s "%DEVICE%" shell am kill NOME_PACCHETTO
```

am kill puo non avere effetto su servizi attivi; non usare kill -9 sui processi di sistema.
Riavviare l'app da launcher; non eseguire force-stop su sistema, audio, CAN, retrocamera,
Bluetooth, launcher attivo, navigazione in uso o servizi essenziali.
Per verificare se un'app ha processi:

**COMANDO 3 — PC (copia solo la riga nel riquadro):**

```text
adb -s "%DEVICE%" shell pidof NOME_PACCHETTO
```

Una risposta vuota indica nessun PID trovato con quel nome; non prova assenza di altri processi.
Non confondere app in cache con app che utilizzano realmente CPU: prima misurare.

## 9. Disabilitare e ripristinare app (solo dopo analisi e approvazione)
Elenco delle app disabilitate:

**COMANDO 1 — PC (copia solo la riga nel riquadro):**

```text
adb -s "%DEVICE%" shell pm list packages -d --user 0
```

Controllare lo stato originale e salvarlo:

**COMANDO 2 — PC (copia solo la riga nel riquadro):**

```text
adb -s "%DEVICE%" shell dumpsys package NOME_PACCHETTO > "%DIAG%\Pacchetto_Prima.txt"
```

Disabilitare solo pacchetti non essenziali gia verificati:

**COMANDO 3 — PC (copia solo la riga nel riquadro):**

```text
adb -s "%DEVICE%" shell pm disable-user --user 0 NOME_PACCHETTO
```

Ripristinare stato predefinito SOLO se lo stato precedente era default (enabled=0):

**COMANDO 4 — PC (copia solo la riga nel riquadro):**

```text
adb -s "%DEVICE%" shell pm default-state --user 0 NOME_PACCHETTO
```

Se era esplicitamente enabled, il ripristino appropriato e pm enable --user 0.
Esempio documentato: com.quicinc.voice.activation, disabilitato il 31/12/2026;
rollback a default-state (stato iniziale enabled=0). Audio e chiamata funzionavano
dopo disabilitazione; non confondere con com.nwd.media.scanner o com.nwd.activation.
Supporto USB Material Files verificato (sezione 15). Non disabilitare OEM FileManager finché le dipendenze non sono state valutate.
Non usare pm uninstall per semplice ottimizzazione.

## 10. Screenshot, UI e log (PASS)
Salvare SEMPRE nella cartella diagnostica, non sul Desktop sciolto.
Screenshot:

**COMANDO 1 — PC (copia solo la riga nel riquadro):**

```text
adb -s "%DEVICE%" exec-out screencap -p > "%DIAG%\Screenshot.png"
```

Aprire il file:

**COMANDO 2 — PC (copia solo la riga nel riquadro):**

```text
start "" "%DIAG%\Screenshot.png"
```

Estrarre testi da UI senza screenshot:

**COMANDO 3 — PC (copia solo la riga nel riquadro):**

```text
adb -s "%DEVICE%" shell uiautomator dump /sdcard/Archimede_UI.xml
```

**COMANDO 4 — PC (copia solo la riga nel riquadro):**

```text
adb -s "%DEVICE%" pull /sdcard/Archimede_UI.xml "%DIAG%\Archimede_UI.xml"
```

**COMANDO 5 — PC (copia solo la riga nel riquadro):**

```text
powershell -NoProfile -Command "$x=[xml](Get-Content -Raw '%DIAG%\Archimede_UI.xml'); $x.SelectNodes('//node') | ForEach-Object {$_.text; $_.'content-desc'} | Where-Object {$_} | Select-Object -Unique"
```

Log completo:

**COMANDO 6 — PC (copia solo la riga nel riquadro):**

```text
adb -s "%DEVICE%" shell logcat -b main -b system -d -v threadtime > "%DIAG%\Logcat.txt"
```

Non pubblicare log integrali; possono contenere dati personali.

## 11. Prestazioni: RAM e CPU (PASS)

**COMANDO 1 — PC (copia solo la riga nel riquadro):**

```text
adb -s "%DEVICE%" shell "cat /proc/meminfo | grep -E 'MemTotal|MemAvailable|MemFree|Cached|SwapTotal|SwapFree'"
```

**COMANDO 2 — PC (copia solo la riga nel riquadro):**

```text
adb -s "%DEVICE%" shell dumpsys meminfo > "%DIAG%\Performance_Memoria.txt"
```

**COMANDO 3 — PC (copia solo la riga nel riquadro):**

```text
adb -s "%DEVICE%" shell dumpsys cpuinfo > "%DIAG%\Performance_CPU.txt"
```

**COMANDO 4 — PC (copia solo la riga nel riquadro):**

```text
adb -s "%DEVICE%" shell top -b -n 3 -d 2 -m 15 > "%DIAG%\Performance_Top.txt"
```

MemAvailable e piu utile di MemFree; RSS include memoria condivisa, PSS la ripartisce.
800% CPU indica 8 core nella scala di top; 100% circa un core, non tutta la CPU.
Per i processi in cache:

**COMANDO 5 — PC (copia solo la riga nel riquadro):**

```text
adb -s "%DEVICE%" shell dumpsys activity oom > "%DIAG%\Performance_OOM.txt"
```

Non arrestare app soltanto perche compaiono fra processi cached.

## 12. File, APK e aggiornamenti (PROCEDURE)
Copiare un file dal PC all'autoradio:

**COMANDO 1 — PC (copia solo la riga nel riquadro):**

```text
adb -s "%DEVICE%" push "C:\percorso\file.txt" /sdcard/Documents/file.txt
```

Copiare da autoradio a PC:

**COMANDO 2 — PC (copia solo la riga nel riquadro):**

```text
adb -s "%DEVICE%" pull /sdcard/Documents/file.txt "%DIAG%\file.txt"
```

Installare aggiornamento di una nostra app solo da GitHub Releases ufficiali,
controllando versione, firma e hash previsti (mai Actions Artifacts):

**COMANDO 3 — PC (copia solo la riga nel riquadro):**

```text
certutil -hashfile "C:\percorso\app.apk" SHA256
```

**COMANDO 4 — PC (copia solo la riga nel riquadro):**

```text
adb -s "%DEVICE%" install -r "C:\percorso\app.apk"
```

Se firma incompatibile o errore di installazione, fermarsi; non disinstallare
per forzare un aggiornamento. Conservare APK e dati importanti.
Material Files: apertura/salvataggio file e gestione locale provati; supporto
OPEN_DOCUMENT_TREE assente; USB verificata (sezione 15).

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
diagnostica audio avanzata e ripristino dispositivo. USB e telefonia HFP già documentate nelle sezioni 14–15.

## 14. Regolazione guadagno microfono Bluetooth (UI OEM, PASS soggettivo)
**AUTORADIO — Percorso verificato il 01/01/2027:** Car Settings > Factory setting (accesso OEM abituale) > Customized Setting > bt mic gain. Valore originale 6; opzioni visibili -1, 0..7. Non alterare altre impostazioni o importare/reset configurazioni. A vettura ferma, dopo autorizzazione, selezionare un solo valore e premere Save: attenzione, il dispositivo si riavvia automaticamente. Fermare audio prima, non interrompere alimentazione durante il riavvio. Dopo avvio riconnettere ADB (punti 2-3) e verificare:

**COMANDO 1 — PC (copia solo la riga nel riquadro):**

```text
adb -s "%DEVICE%" shell "getprop | grep -Ei 'btmic|double.mic|blinkbt.*aec'; settings get system key_external_mic"
```

Prova 6 -> 5 eseguita: gain/gain2 88 -> 86 verificati, AEC Bluetooth/CarPlay 10, double mic 1 e microfono esterno 1 invariati. I numeri sono codici OEM e non dB. Qualità telefonica poi collaudata positivamente dal proprietario (vedi esito seguente); non garantita in ogni situazione. Ripristino: stesso menu, selezionare 6, Save, attendere riavvio naturale del servizio e verificare 88/88. Non usare setprop o comandi MCU/EEPROM diretti. Se il problema persiste, confrontare voce e rumore durante chiamata con interlocutore consenziente, ripristinare se peggiora. 

Aggiornamento collaudo 01/01/2027: dopo prova telefonica con livello 5 il proprietario riferisce esito positivo ("perfetto adesso"). Configurazione consigliata per questa unita sulla base del collaudo personale: microfono esterno 1, bt mic gain 5 (codici 86/86), AEC 10/10 e doppio microfono 1 invariati. Mantenere il valore; non ridurre ulteriormente senza bisogno. Valutazione soggettiva, non misura acustica calibrata o prova in ogni condizione. Ripristino 6 (88/88) sempre disponibile come sopra.

## 15. Chiavette USB: collaudo e rimozione sicura (PASS — 01/01/2027)

| Porta fisica | Percorso Android osservato | Montaggio |
|---|---|---|
| USB 1 | /mnt/media_rw/udisk3 | PASS |
| USB 2 | /mnt/media_rw/udiskh | PASS |
| USB singola senza etichetta | /mnt/media_rw/udisk | PASS |

Mappatura osservata con una chiavetta alla volta, non garantita con dispositivi simultanei. Material Files: cartella creata, file copiato e riletto su una porta; tutte le porte montano e mostrano il file.

### 15A. Rilevare una chiavetta (SOLA LETTURA)

**AUTO:** collega la chiavetta.

**PC:** esegui il comando seguente con ADB già connesso.

**COMANDO 1 — PC (copia solo la riga nel riquadro):**

```text
adb -s "%DEVICE%" shell "sm list-disks; sm list-volumes all; ls -l /mnt/media_rw"
```

**RISULTATO ATTESO (non copiare):** una riga public:... mounted. Prendi nota del valore public:... effettivo. Non usare private o emulated.

### 15B. Espellere la chiavetta

**AUTORADIO:** chiudi tutti i file aperti e attendi la fine delle copie.

**PC — MODIFICA:** sostituisci public:8,1 se il volume effettivo ha un altro identificativo.

**COMANDO 1 — PC (copia solo la riga nel riquadro):**

```text
adb -s "%DEVICE%" shell "sm unmount public:8,1 && sm list-volumes all"
```

**RISULTATO ATTESO (non copiare):** public:... unmounted.

**AUTO:** soltanto dopo unmounted scollega fisicamente la chiavetta. Se il comando fallisce, non forzare: chiudi eventuali app che usano la memoria e riprova.

### 15C. Chiavetta rilevata ma non montata

**PC — SOLA LETTURA:** espelli la chiavetta dall'autoradio e collegala al PC. In CMD:

**COMANDO 1 — PC (copia solo la riga nel riquadro):**

```text
powershell -NoProfile -Command "Get-Disk | Where-Object BusType -eq 'USB' | Format-Table Number,FriendlyName,PartitionStyle,OperationalStatus,Size -AutoSize"
```

Individua il numero N effettivo del disco USB. Sostituiscilo al segnaposto N nel comando seguente:

**COMANDO 2 — PC (copia solo la riga nel riquadro):**

```text
powershell -NoProfile -Command "Get-Partition -DiskNumber N | Format-List DriveLetter,Offset,Size,MbrType; Get-Partition -DiskNumber N | Get-Volume | Format-Table DriveLetter,FileSystemLabel,FileSystem,HealthStatus"
```

Nel caso verificato: offset 0, tipo MBR 4 (FAT16) ma filesystem FAT32. Ricreazione MBR/FAT32 risolutiva (nuovo offset non zero, tipo 12).

### 15D. Ricreare la partizione (CANCELLAZIONE COMPLETA — solo se necessario)

**ATTENZIONE:** tutti i dati della chiavetta verranno persi. Non farlo come primo tentativo. Prima salva i dati, verifica il backup e conferma esplicitamente la cancellazione. Scollega gli altri dischi USB. Identifica la chiavetta per nome, capacità e tipo USB. Non selezionare il disco di sistema.

**PC:** apri CMD come amministratore.

**COMANDO 1 — PC (copia solo la riga nel riquadro):**

```text
diskpart
```

Attendi il prompt DISKPART>. Se compare Select nella barra del titolo, premi Esc.

**COMANDO 2 — PC (copia solo la riga nel riquadro):**

```text
list disk
```

Individua N dal risultato appena ottenuto. Non indovinare.

**COMANDO 3 — PC (copia solo la riga nel riquadro):**

```text
select disk N
```

Verifica il disco selezionato prima di qualsiasi modifica.

**COMANDO 4 — PC (copia solo la riga nel riquadro):**

```text
detail disk
```

**FERMATI:** controlla identità, tipo USB, capacità, Boot Disk: No, Pagefile Disk: No e volume atteso. In caso di qualsiasi dubbio, non continuare. Non copiare tutti i comandi insieme.

**Solo dopo conferma della cancellazione del disco USB corretto:**

**COMANDO 5 — PC (copia solo la riga nel riquadro):**

```text
clean
```

Attendi conferma di successo.

**COMANDO 6 — PC (copia solo la riga nel riquadro):**

```text
convert mbr
```

Attendi conferma di successo.

**COMANDO 7 — PC (copia solo la riga nel riquadro):**

```text
create partition primary
```

Attendi conferma di successo.

**COMANDO 8 — PC (copia solo la riga nel riquadro):**

```text
format fs=fat32 quick label=ARCHIMEDE
```

Attendi 100% e conferma di successo.

**COMANDO 9 — PC (copia solo la riga nel riquadro):**

```text
assign
```

Attendi conferma di successo.

**COMANDO 10 — PC (copia solo la riga nel riquadro):**

```text
exit
```

Ora torna al controllo in sola lettura della sezione 15C. Espelli la chiavetta da Windows prima di ricollegarla all'autoradio. Non usare cls dentro DiskPart: per pulire CMD esci prima da DiskPart.

## 16. Capacità memoria fisica (SOLA LETTURA)

**PC:** con ADB connesso, salva la diagnostica:

**COMANDO 1 — PC (copia solo la riga nel riquadro):**

```text
adb -s "%DEVICE%" shell "cat /sys/block/mmcblk0/size; cat /sys/block/mmcblk0/device/name; cat /proc/partitions; df -h /data /sdcard" > "%DIAG%\AliExpress_Storage_128GB.txt"
```

**AUTORADIO:** apri Material Files e mostra la memoria interna condivisa.
**PC:** salva lo screenshot:

**COMANDO 2 — PC (copia solo la riga nel riquadro):**

```text
adb -s "%DEVICE%" exec-out screencap -p > "%DIAG%\AliExpress_Storage.png"
```

Verifica 01/01/2027: 122142720 settori da 512 B = 62.537.072.640 byte (62,54 GB decimali). Memoria condivisa 51,24 GB (42,61 GB disponibili al momento). Il proprietario riferisce di aver ordinato la versione 128 GB; conservare anche la prova dell'ordine, non ancora visionata. Non confondere capacità fisica rilevata e spazio utilizzabile; non concludere frode senza verifica completa.

## 17. File manager OEM e Material Files (decisione 01/01/2027)

**AUTORADIO:** usa Material Files per file e chiavette. Mantieni com.nwd.filemanager abilitato per compatibilità con notifiche USB, accessi OEM, screenshot e sfondi. Il codice OEM richiama esplicitamente sue attività; Material Files non intercetta automaticamente questi richiami. Non disabilitarlo finché queste funzioni non saranno sostituite e collaudate. Non risulta attivo in background al momento dell'analisi. Nessuna modifica richiesta.


## Riavvio volontario Android e prevenzione rumori audio (prova 01/01/2027)

**AUTO —** Solo da fermi, con alimentazione stabile; non durante guida o manovre. Non interrompere alimentazione durante il riavvio.

**AUTORADIO —** Arrestare la musica/radio (DriveWave o altre app), terminare eventuale chiamata, chiudere normalmente le app utente in uso e mantenere volume moderato. Non arrestare forzatamente tutte le app o servizi OEM. Con DriveWave in riproduzione, un riavvio ha causato colpi dagli altoparlanti; nel secondo senza audio non si sono sentiti. Causa non dimostrata; non ripetere il test se rumore forte o persistente.

**PC — RIAVVIO ANDROID VOLONTARIO (non ciclo ACC, da eseguire solo se necessario e dopo connessione ADB verificata):**

```cmd
adb -s "%DEVICE%" reboot
```

**AUTORADIO —** Attendere avvio completo senza premere Home. Non interrompere alimentazione.

**PC — RILEVA NUOVA PORTA:**

```cmd
adb devices & adb mdns services
```

Leggere la nuova porta `_adb-tls-connect._tcp`, seguire punti 2-3 per impostare DEVICE e connettere. Se la vecchia connessione e gia scomparsa, non concatenare `adb disconnect` con `&&` prima della connessione nuova.

**PC — VERIFICA POST-BOOT (SOLA LETTURA):**

```cmd
adb -s "%DEVICE%" shell "getprop sys.boot_completed; getprop persist.nwd.launcher.default; cmd package resolve-activity --brief -a android.intent.action.MAIN -c android.intent.category.HOME"
```

Atteso: boot completato 1, package com.archimede.drivehome e MainActivity. Verificare visivamente Home e minimappa; questo non prova Direct Boot prima dello sblocco. Per modifiche microfono/configurazione OEM resta valida la procedura specifica del relativo capitolo. Nessun comando di arresto MCU, GPIO o servizi hardware.
