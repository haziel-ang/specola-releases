# Specola

[English](README.md)

Specola e' un'utilita' per Windows che resta sempre a portata di mano e mostra a colpo d'occhio lo stato del computer: memoria, dischi, rete e indirizzo IP. Con un clic permette alcune operazioni di supporto, come liberare memoria o vedere tutti i dispositivi collegati alla rete locale.

Il nome viene dal latino *specula*, la torre di guardia: da li' si controlla tutto quello che succede intorno.

Versione corrente: **0.8 beta build 7.9** (numero tecnico 0.8.79: l'ultima parte è la build per dieci). Cronologia in [CHANGELOG.it.md](CHANGELOG.it.md).

## Scaricare

Link permanenti, sempre all'ultima versione:

- Installer (consigliato; installa in Programmi e chiede la conferma di amministratore): https://github.com/haziel-ang/specola-releases/releases/latest/download/Specola-setup.exe
- Eseguibile portatile: https://github.com/haziel-ang/specola-releases/releases/latest/download/Specola.exe (si aggiorna da sola; va tenuta in una cartella scrivibile)
- Tutte le versioni: https://github.com/haziel-ang/specola-releases/releases

Requisiti: Windows 10 o 11 a 64 bit con WebView2 (gia' presente su Windows 11 e sulle installazioni aggiornate di Windows 10).

## Cosa fa

### La barra

Una striscia in alto sullo schermo, sempre in primo piano, con:

| Sezione | Cosa mostra |
| --- | --- |
| Indirizzo IP | IP del computer, nome del Wi-Fi e segnale (o dell'adattatore), icona del tipo di dispositivo; accanto, la pillola dei DNS per cambiarli; nel tooltip anche canale e server DNS |
| RAM | Percentuale e quantita' di memoria usata, con avviso quando e' alta o critica |
| Dischi | Ogni disco fisico con le sue partizioni in scala: lettera, file system, dimensione, spazio usato e spazio non allocato. Un clic apre il pannello del disco |
| Rete | Velocita' di download e upload e grafico a onda degli ultimi minuti |
| Stato | Se i dati sono in diretta o di esempio |

I dati si aggiornano circa ogni 2 secondi.

### Pannello App

Scorciatoie alle applicazioni che si usano piu' spesso. Si copia un collegamento in Esplora file (Ctrl+C) e si incolla nel pannello (Ctrl+V o pulsante Incolla collegamenti), oppure lo si trascina dentro. Il pannello mostra l'icona dell'applicazione, non quella del collegamento. Clic su una tile per avviarla; clic destro per aprire, mostrare in Esplora file, spostare o rimuovere. L'elenco e' salvato nel profilo di Specula.

### Pannello Utilita'

Le operazioni di supporto, scritte in Rust dentro il programma. Schede: Diagnosi, Sicurezza, Hardening e privacy, Debloat, Pulizia, Riparazione, Prestazioni, Driver, Backup, Installa app, Strumenti tecnici, OSINT, Posta, Ripristina. Si esegue una voce o piu' voci selezionate; prima si chiede conferma. Windows chiede l'autorizzazione di amministratore una volta per sessione. L'output compare in diretta; registri e backup restano in una cartella di Specola in `%LOCALAPPDATA%`. Microsoft Safety Scanner, AdwCleaner, winget e le app da installare si scaricano al momento. La scheda OSINT interroga fonti pubbliche su domini, indirizzi IP e nomi utente, solo quando lo si chiede e senza privilegi di amministratore; le ricerche restano in un archivio sul PC, da cui si rileggono e si completano. Durante ogni operazione una riga mostra che sta lavorando e alla fine si puo' aprire il rapporto. La scheda Posta e' il lettore di archivi MBOX (come quello di Google Takeout): ricerca, etichette di Gmail, allegati e stampa in PDF, senza mai modificare il file; il testo delle email non esce dal PC e i contenuti remoti si caricano solo su richiesta.

### Posizione dell'icona

Quando la barra e' nascosta resta un'icona tonda. Dal menu ingranaggio, Posizione dell'icona: angoli, centro dei quattro bordi, oppure Sposta con il mouse per metterla in un punto qualsiasi di uno dei quattro bordi.

### Il pannello del disco

Un clic sulla sezione Dischi apre un pannello che si dimensiona sul contenuto:

- Mappa grande delle partizioni del disco scelto, con legenda dei file system.
- Tabella con unita', etichetta, file system, tipo, dimensione, usato e libero.
- Analisi dei file della partizione selezionata come mappa ad aree: l'area e' proporzionale alla dimensione. Clic su un file: lo mostra in Esplora file; clic su una cartella: ci entra (Ctrl+clic la apre).
- Sotto la mappa, un pulsante per ogni azione sulla partizione scelta: apri, che cosa occupa spazio, ingrandisci e riduci (NTFS), rinomina, cambia lettera, controlla errori (sola lettura), formatta o cambia file system (NTFS, exFAT, FAT32, cancella tutto), elimina, immagine del disco, Gestione disco di Windows. Un'azione non possibile resta visibile e dice perché.
- **Crea partizione**: si sceglie lo spazio non allocato (mappa o elenco) e si indicano dimensione, file system, nome e lettera.
- **Immagine RAW** di un disco offline o in sola lettura su un altro disco, con rilettura, impronta SHA-256 e rapporto.

Le operazioni che modificano il disco chiedono l'autorizzazione di amministratore; la formattazione richiede di digitare la lettera dell'unita'. L'unita' di sistema non si puo' formattare ne' cambiare di lettera. Le operazioni di modifica vanno provate prima su una chiavetta.

### Rapporto

Il rapporto delle operazioni, della ricerca OSINT, del grafo e della rete si apre dentro Specola, impaginato in fogli A4 con monogramma, numero di pagina, data e ora a piè di pagina. «Salva PDF» chiede dove salvare; «Stampa» apre l'anteprima di stampa nella stessa finestra. I codici prodotto completi non compaiono.

### Operazioni di supporto

- **Libera memoria** (clic sulla RAM): riduce la memoria occupata dai programmi aperti senza chiuderli, poi mostra quanta ne e' stata liberata. Dal menu si vedono anche i 5 programmi che usano piu' memoria. L'effetto e' spesso temporaneo, perche' Windows rioccupa la memoria quando serve.
- **Server via SSH (SFTP)** (pulsante «Server» nell'esplora file): si collega a un proprio server e copia i file nei due versi fra i due pannelli. L'impronta del server si conferma la prima volta. Dallo stesso server si apre un terminale a schede.
- **Snippet**: i comandi e i testi usati spesso, da copiare o mandare al terminale. Restano in chiaro sul PC, o in un file nella cartella che scegli per condividerli fra i PC.
- **Mappa della rete** (clic sull'IP): un pannello grafico mostra questo PC, il router, Internet e tutti i dispositivi trovati nella rete locale, collegati da cavi sottili. Lungo i cavi scorrono particelle animate: azzurre per il download, viola per l'upload, verdi per le connessioni attive tra questo PC e un dispositivo. Un clic su un dispositivo ne mostra nome, IP, MAC, tipo, costruttore, modello e come si e' capito il tipo. Il pulsante **Elenco** mostra in tabella tutti i dispositivi visti (anche quelli che non rispondono adesso) con ricerca, filtro «solo in linea», «Dimentica» e «Svuota»; la tabella resta sul PC in `rete.db` e fa ricordare nome e tipo di un dispositivo che dorme. **Programmi in rete** mostra le porte in ascolto di ogni programma. **Rapporto** apre il rapporto della rete, da salvare in PDF o stampare.

### Comportamento della finestra

- **Maniglia**: a barra chiusa resta solo un piccolo riquadro con l'icona. Passandoci sopra con il mouse la barra si apre; quando il mouse si allontana si richiude.
- **Riserva di spazio**: opzionale, fa in modo che le altre finestre non coprano la barra (funziona con la barra in alto).
- **Ancoraggio** in alto o in basso, **icona nella tray** (Mostra, Nascondi, Esci), **avvio con Windows**.

## Foto: metadati e AI

Dall'esplora file, sull'anteprima di una foto: «Metadati e AI» mostra i dati nascosti (posizione, fotocamera, data, autore…) e gli indizi di origine artificiale, e salva una copia pulita. Anche per più foto insieme. Si leggono solo i metadati, non i pixel.

## Aggiornamenti automatici

Specola controlla da sola, all'avvio e ogni 6 ore, se esiste una release piu' recente nel repository pubblico degli installer (`haziel-ang/specola-releases`). Se c'e', nel menu compare "Aggiorna a ...": un clic scarica l'installer, verifica l'impronta SHA-256 pubblicata nelle note, lo installa in silenzio e riapre il programma. Il menu ha anche "Controlla aggiornamenti".

## Impostazioni

Si aprono dall'ingranaggio in alto a destra della barra.

- Nascondi automaticamente al bordo, riserva lo spazio, ancoraggio in alto o in basso.
- Maniglia: posizione (destra, centro, sinistra) e icona (Specola, onda, quadrante, chip, rete, fulmine, oppure un'immagine tua).
- Aspetto: tema automatico (come il dispositivo), chiaro o scuro; effetto vetro acceso o spento.
- Lingua: automatica (come il dispositivo), italiano o inglese.
- Avvio con Windows, ricarica, esci.

Le preferenze restano salvate sul computer.

## Come ottiene i dati

| Dato | Fonte |
| --- | --- |
| RAM, processi, dischi, byte di rete | Libreria `sysinfo`, che usa le API di Windows |
| IP, gateway, adattatore | Libreria `default-net` (interfaccia di rete predefinita) |
| Nome del Wi-Fi, segnale, canale | `netsh wlan show interfaces` |
| Server DNS | PowerShell `Get-DnsClientServerAddress` |
| Partizioni e file system | PowerShell `Get-Disk`, `Get-Partition`, `Get-Volume` |
| File e cartelle di una partizione | Visita parallela delle cartelle (non segue i collegamenti) |
| Formatta, ridimensiona, lettera, etichetta, controllo | `Format-Volume`, `Resize-Partition`, `Set-Partition`, `Set-Volume`, `Repair-Volume -Scan`, con elevazione UAC |
| Connessioni verso la rete locale | Tabella delle connessioni TCP del sistema (`netstat2`) |
| Dispositivi della rete | Interrogazione NetBIOS dei 254 indirizzi della sottorete (riempie la tabella ARP, letta con `arp -a`), mDNS/Bonjour, SSDP/UPnP, DNS inverso, 19 porte tipiche (stampa, telecamere, iPhone, Chromecast, condivisioni, pagina web) e titolo della pagina web del dispositivo |
| Costruttore dal MAC | Tabella dei prefissi IEEE incorporata nel programma (`src-tauri/data/oui.tsv`), nessuna ricerca in linea |
| Dispositivi visti | Database SQLite locale `rete.db` (una riga per MAC) |
| Pulizia della memoria | Chiamata `EmptyWorkingSet` di Windows su ogni processo, con misura prima e dopo |
| Batteria (per l'icona portatile) | `GetSystemPowerStatus` |
| Riserva di spazio | AppBar di Windows (`SHAppBarMessage`) |
| Effetto vetro | Acrylic di Windows tramite `window-vibrancy`, angoli arrotondati con DWM |

## Privacy

Tutto resta sul computer. Specola non ha telemetria, non invia dati a server propri e non richiede un account. Se si usa «Server» nell'esplora file, i file scelti viaggiano fra il PC e il server indicato dall'utente; password e frasi delle chiavi non si salvano. La scansione della rete e' locale: invia piccoli pacchetti (NetBIOS, mDNS, SSDP, collegamenti a poche porte) ai dispositivi della stessa sottorete e legge la tabella ARP di Windows. Nessun MAC, nome o indirizzo va a servizi esterni: il costruttore si legge da una tabella dentro il programma. La tabella `rete.db` contiene nomi e MAC dei dispositivi di casa, in chiaro, e non lascia il PC; disinstallando l'app puo' restare.

## Limiti noti

- Si vede solo il traffico di questo PC: quello tra gli altri dispositivi della rete non e' osservabile da qui.
- Il tipo di un dispositivo (smartphone, tablet, TV, stampante e cosi' via) viene da servizi annunciati, modello, porte e pagina web; se manca, e' una stima dal nome o dal costruttore (indicata come tale), altrimenti compare come "dispositivo". I telefoni con MAC casuale non hanno costruttore e cambiano MAC: il nome va rimesso.
- Alcuni dispositivi non rispondono ai sondaggi e possono non comparire (la tabella li ricorda finche' non si tolgono).
- La scansione copre la sottorete /24 del computer.
- Il nome del Wi-Fi puo' mancare su Windows 11 24H2 se il sistema non concede il permesso di posizione.
- L'analisi dei file di un disco grande puo' richiedere minuti; senza diritti di amministratore le cartelle protette vengono saltate e il totale puo' essere inferiore a quello reale.
- Il ridimensionamento funziona solo su NTFS e solo con spazio libero o non allocato contiguo.
- Il guadagno della pulizia della memoria dipende da cosa sta facendo Windows in quel momento.

## Versioni

La versione è **0.8 beta**: ogni modifica rilasciata aumenta la build di 0.1 (dalla build 7.0, 13/12/2026). La corrispondenza con i vecchi numeri è in [knowledge/wiki/numerazione.md](knowledge/wiki/numerazione.md).
