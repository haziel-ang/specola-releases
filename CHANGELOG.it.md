# Cronologia delle versioni

La versione è **0.8 beta**: ogni modifica aumenta la build di 0.1. La numerazione è stata rifatta con la build 7.0; le voci precedenti hanno il nuovo numero.

## 0.8 beta build 8.4

- **Esplora file: dispositivi che condividono cartelle**. L'albero «Rete» elenca subito i PC, i NAS e le stampanti che condividono cartelle, col nome dato in rete. Chi ha già risposto si ricorda anche se cambia indirizzo.
- **Esplora file: dischi interi dei PC**. Nell'elenco di un PC compaiono anche `C$`, `D$` e simili: si aprono solo con le credenziali di amministratore di quel PC, chieste da Windows.
- **Rete: nomi dal router**. A ogni «Aggiorna» i nomi dei dispositivi sono riletti dalla FRITZ!Box, se l'accesso è salvato in Specola.
- **Rete: marchi dei provider**. Il nodo Internet mostra la scritta di TIM e il marchio di altri 13 provider; gli altri restano con le iniziali.

## 0.8 beta build 8.3

- **OSINT: cronologia nella Wayback Machine**. Nuovo controllo per i domini: prima e ultima copia della pagina principale, mesi archiviati per anno, risposte registrate e il collegamento all'ultima copia valida. Disponibile anche come interrogazione nel grafo.
- **OSINT: sottodomini verificati**. I nomi trovati nei certificati pubblici vengono controllati con il DNS del PC e segnati «risponde» o «non risponde». Se il dominio risponde a qualunque nome lo dice, senza marcare nulla.
- **OSINT: Maigret 0.6.8**. La ricerca dei nomi utente passa alla nuova versione (oltre 31.000 siti).
- **OSINT: livelli di confidenza**. Ogni profilo trovato mostra se le prove sono forti, medie o deboli, in ordine, anche nel grafo. Il livello dice quanto il controllo dimostra che la pagina esiste, non che sia la persona giusta.

## 0.8 beta build 8.2

- **Pannello del router**. La finestra si apre su un thread separato per evitare che Specola si blocchi su una pagina bianca durante il caricamento.

## 0.8 beta build 8.1

- **Pannello del router**. La finestra del router si apre in primo piano, al centro e a fuoco: prima nasceva sotto la barra e non si vedeva.

## 0.8 beta build 8.0

- **Pannello del router**. Nella mappa della rete, il nodo del router ha un pulsante che apre il pannello di amministrazione del modem in una finestra separata di Specola, senza uscire dal programma. Il programma riconosce il modello dal nome e usa l'indirizzo giusto; la finestra è isolata e può visitare solo quell'indirizzo locale. I modelli diversi dal FRITZ!Box sono ancora da verificare con modem reali.
- **FRITZ!Box: dispositivi collegati**. Per un FRITZ!Box c'è «Dispositivi FRITZ!Box»: elenco di tutti i dispositivi della rete con indirizzo, stato e indicazione degli IP fissi. L'accesso viene salvato nel Gestore credenziali di Windows e non lascia il computer; «Dimentica l'accesso» lo cancella. Serve l'opzione «Accesso per applicazioni» attiva sul FRITZ!Box.

## 0.8 beta build 7.9

- **Terminale dalla barra**. Un nuovo pulsante vicino a App e Utilità apre un terminale con la scelta fra PowerShell di questo PC e un server SSH. Anche il pannello della rete ha il pulsante «Terminale», con l'indirizzo del dispositivo già inserito.
- **Rete: IP pubblico**. Sotto il nodo Internet della mappa compare l'indirizzo IP pubblico della connessione.
- **Memoria**. Un clic sul riquadro della RAM libera subito la memoria; l'elenco dei programmi più pesanti passa al tasto destro.
- **Esplora file**. Il tasto destro su cartelle e dischi dell'albero apre un menu con glifi ed etichette, come quello dei file.
- **Utilità: finestre più ordinate**. Esc chiude sempre la finestra più in alto del pannello Utilità. Chiudere un grafo che sta ancora cercando, o la posta mentre legge un archivio, chiede conferma; cambiare pannello non interrompe nulla. La barra non si richiude più per sbaglio quando due finestre sono aperte insieme.

## 0.8 beta build 7.8

- **Utilità: grafo e posta più ordinati**. Chiudendo il pannello Utilità mentre sono aperti il grafo delle indagini o il lettore di posta, restano in vita ma nascosti: non intercettano più il tasto Esc negli altri pannelli e non animano più. Se stanno ancora lavorando, un puntino sul pulsante Utilità lo segnala. Alla riapertura li ritrovi com'erano.
- **Icona della barra senza pixel sporchi**. Alla chiusura della barra l'icona tonda viene ridisegnata per intero, così non restano pixel residui attorno al pulsante.

## 0.8 beta build 7.7

- **Rete: provider Internet**. Il nodo Internet della mappa mostra il provider che fornisce la connessione (per esempio TIM o Vodafone), con un glifo del marchio, il numero AS e l'IP pubblico nel suggerimento. Per saperlo il programma chiede il proprio IP pubblico a un servizio esterno (ipinfo.io); non invia altro.
- **Rete: dettagli del dispositivo**. Se il dispositivo li dichiara via UPnP, il dettaglio mostra numero di modello, descrizione e firmware.
- **Rete: aggiornamento**. Il pulsante «Aggiorna» mostra un'animazione di attesa durante la scansione.

## 0.8 beta build 7.6

- **Rete: elenco dei dispositivi più completo**. I telefoni e gli altri apparecchi del Wi-Fi che non rispondevano alle richieste di nome ora vengono cercati anche con una richiesta ARP diretta, così compaiono anche quando dormono.

## 0.8 beta build 7.5

- **Barra tagliata in basso**. La barra e i pannelli si ridimensionano quando lo spazio disponibile è insufficiente, così restano visibili anche le righe sotto IP e RAM e il numero di versione.

## 0.8 beta build 7.4

- **Due monitor**. Corretta la posizione della barra quando si apre dall’icona sul bordo destro con scale diverse. I pannelli si adattano allo spazio disponibile quando si collega o scollega uno schermo.

## 0.8 beta build 7.3

- **Server via SSH (SFTP)** nell'esplora file: il pulsante «Server» salva i tuoi server (nome, indirizzo, porta, utente, chiave) e li apre in uno dei due pannelli. Si copia nei due versi con F5 o trascinando; nulla viene sovrascritto e le date restano.
- **Accesso** con Tailscale SSH, chiave (anche protetta da frase) o password. Password e frasi non si salvano.
- **Impronta del server**: si conferma al primo collegamento; se cambia, Specola non si collega.
- In questa prima versione sul server si può solo sfogliare e copiare: non si aprono, rinominano o cancellano file.
- **Terminale SSH** dentro Specola: «Terminale» su un server salvato apre la sua shell, con colori, schede, copia e incolla. Usa lo stesso accesso e la stessa impronta dei file.
- Le sessioni restano aperte anche chiudendo l'esplora file, finché Specola è in esecuzione.
- **Snippet**: un piccolo archivio dei comandi e dei testi usati spesso, con ricerca; i più usati stanno in cima. Dall'esplora file si copiano, nel terminale si inseriscono o si eseguono. Si parte con i comandi più comuni per un server Linux e due per Windows, da modificare o togliere.
- L'archivio può stare in un file dentro una cartella che scegli (un NAS, una cartella sincronizzata), così tutti i tuoi PC hanno lo stesso elenco. Se la cartella non si raggiunge, resta consultabile l'ultima copia.

## 0.8 beta build 7.0

- **Nuova numerazione**: Specola è in versione **0.8 beta**, e ogni modifica aumenta la build di 0.1. La 5.11 corrisponde alla build 6.9, questa è la 7.0. Chi ha una versione precedente vede proposta la «5.1.2»: è questo passaggio, da fare una volta.

## 0.8 beta build 6.9

- **Due pannelli, alla Norton Commander**, nell'esplora file: due elenchi affiancati, tasti da F2 a F8 (rinomina, vista, apri, copia, sposta, cartella, elimina), confronto fra le due cartelle e scambio.
- **Trascinamento** di più file e cartelle su una cartella, sull'altro pannello, sul percorso o sul disco, anche da Esplora risorse di Windows verso Specola: al rilascio si sceglie «Copia» o «Sposta».
- **Visore interno**: immagini, video, audio, PDF, testo e Markdown si aprono dentro Specola con doppio clic o Invio, sfogliabili con le frecce. Maiusc+doppio clic, o «Apri col programma», li passa a Windows.
- **Unità di rete**: i NAS mappati e le altre unità montate compaiono nella sezione Dischi e nell'esplora file.
- **Selezione con Maiusc** anche sulle caselle e con Maiusc+frecce.
- **Foto**: la pulizia può conservare il profilo colore, e fra i dati compaiono quelli dello scatto (tempo, diaframma, ISO, focale, obiettivo).

## 0.8 beta build 6.8

- **Scanner di rete più preciso**: nelle reti affollate il controllo delle porte non si tronca più in silenzio (se il tempo non basta, lo dice), e di ogni porta aperta si legge cosa dichiara di sé il servizio (per esempio la versione di SSH o del server web).
- **«Analizza porte»** su un dispositivo: le prime 1024 porte più quelle comuni, senza mai tentare accessi. Si usa solo sulla propria rete.
- La scansione della mappa interroga i servizi dei dispositivi della rete a cui il PC è collegato, anche se è un Wi-Fi pubblico.
- **Icone e riconoscimento**: nuove icone per proiettore e assistente vocale; prese, lampadine, telecamere e simili si riconoscono da nome, modello e costruttore.
- Le porte aperte compaiono anche nel rapporto della rete.
- **Esplora file**: ogni tipo di file ha la sua icona (PDF, immagine, archivio, programma, documento, foglio di calcolo e altri).
- **Dischi**: un'icona accanto a ogni barra apre l'esplora file su quel disco.
- **Corretto**: togliendo «Riserva lo spazio in alto», barra e icona tornano in cima allo schermo e le impostazioni di prima vengono ripristinate.

## 0.8 beta build 6.7

- **Metadati delle foto** nell'esplora file: posizione GPS, fotocamera, data, software, autore, copyright, profili e manifest, con il tasto «Metadati e AI» sull'anteprima.
- **Indizi di intelligenza artificiale**: Content Credentials (C2PA), etichette IPTC, nomi dei generatori e impostazioni di generazione. Si leggono solo i metadati, non i pixel.
- **Pulizia**: salva una copia senza metadati, anche per più foto insieme; si può scegliere cosa conservare, scrivere autore e posizione, e non ricomprimere. L'originale non viene toccato.
- Le foto HEIC si esaminano solo in parte e non si puliscono.

## 0.8 beta build 6.6

- **L'esplora file ora agisce**: pulsanti sempre in vista e tasto destro per aprire, creare cartelle, rinominare, copiare, spostare ed eliminare. Clic sceglie, doppio clic apre; caselle, Ctrl e Maiusc per più file.
- **Rinomina in blocco** con anteprima: trova e sostituisci, testo davanti o in coda, numerazione, nuova estensione.
- **Eliminazione nel Cestino**; dove il Cestino non c'è, eliminazione definitiva solo dopo conferma di Windows. Nulla viene mai sovrascritto.
- **Archivi**: si guarda dentro zip, 7z, rar e tar senza estrarre, si estrae tutto o solo i file scelti, si comprime in zip, 7z o tar.gz. Gli archivi protetti chiedono la password.
- **Maniglia** per allargare o restringere l'anteprima.
- **Blocco di sicurezza con l'occhio**: programmi, script, pagine web, documenti con macro e nomi ingannevoli (doppia estensione, caratteri che invertono il testo) partono bloccati e si sbloccano uno per volta. Di ogni file si vede l'estensione vera e il contenuto letto dai primi byte; un programma travestito da documento è segnalato. Non è un antivirus.
- L'estensione resta sempre visibile anche nei nomi lunghi, e copie ed estrazioni conservano l'avviso di Windows «file scaricato da Internet».
- **Cartelle condivise di NAS e PC**: «Esplora file» sul dispositivo scelto nella mappa di rete.
- L'estrazione dei RAR usa il codice UnRAR di Alexander Roshal, che può essere usato per leggere gli archivi RAR ma non per ricrearne la compressione.

## 0.8 beta build 6.5

- **Esplora file dentro Specola**: si apre da «Apri» nel pannello Disco e dai file della mappa dello spazio. Per ora si sfoglia e si guarda, senza modificare nulla.
- **Albero delle cartelle** con le Raccolte (Desktop, Documenti, Download, Immagini, Video) e le unità.
- **Filtri per nome ed estensione**, anche nelle sottocartelle, e ordine per nome, data, dimensione o tipo.
- **Anteprima interna** di immagini, PDF, video, audio e testo.
- Da lì il file si apre col suo programma o si mostra in Esplora file.

## 0.8 beta build 6.4

- **Timeline delle operazioni rifatta**: in cima un anello con «Passo 3 di 5» e il tempo del lavoro.
- **Si vede cosa manca**: i passi ancora da fare compaiono subito, tratteggiati.
- **I passi finiti si chiudono in una riga** e si riaprono con un clic; avvisi ed errori restano in vista.
- **Ogni passo mostra quanto è durato**, e i sotto-passaggi stanno dentro la loro voce.

## 0.8 beta build 6.3

- **Le attese lunghe si vedono al centro**: un quadrante con la percentuale, il radar, i file e i GB letti, il tempo trascorso e quello che manca.
- **Analisi del disco**: il quadrante copre il pannello; con «Nascondi e continua» si sposta nel riquadro della mappa e i comandi tornano liberi. La percentuale è una stima.
- **Anche per la posta (MBOX), l'immagine del disco e le operazioni sui dischi**, dove non si conosce la durata non viene mostrata nessuna percentuale.
- **Intanto**: curiosità a rotazione e comete da acchiappare con un clic, con il record.
- **Corretto**: durante l'analisi il percorso della cartella in lettura restava fermo all'inizio.

## 0.8 beta build 6.2

- **Il rapporto si apre dentro Specola**, al posto della timeline: non più nel browser. Impaginato in fogli A4, con esito in evidenza, riepilogo in numeri e piè di pagina con il monogramma, il numero di pagina, data e ora.
- **Salva PDF e Stampa** direttamente dal rapporto, in versione sintetica o completa.
- **Rapporto anche per la rete** (connessione, dispositivi, programmi raggiungibili) e per il grafo delle indagini (mappa dei legami e segnalazioni).
- **Pulsanti che cambiano con quello che stai facendo**, con «indietro» per tornare alla timeline, al grafo o alla mappa.
- **Dischi e chiavette**: le azioni sono pulsanti grandi e spiegati sotto la mappa (ingrandisci, riduci, formatta, rinomina e le altre), al posto del menu con i tre puntini; quando un'azione non si può fare, il pulsante dice perché.

## 0.8 beta build 6.1

- **Icona a barra chiusa**: un po' più piccola (32 px) e senza i pixel sporchi intorno che si vedevano la prima volta.
- **Mappa di rete e pannello Disco** si aprono a tutta altezza, come il pannello Utilità; la mappa dei file riempie lo spazio in più.
- **Timeline dei passaggi**: il flusso sul bordo dei riquadri e lungo la linea verticale si muove anche quando in Windows gli effetti di animazione sono spenti; il riquadro del passo successivo non è più schiacciato.

## 0.8 beta build 6.0

- **Icona di apertura** di 36 px, dritta sul lato che tocca il bordo dello schermo (due lati negli angoli) e tonda altrove, con il disegno meglio distanziato dal contorno.

## 0.8 beta build 5.9

- **Pannelli salvati**: cambiando menu nel pannello Utilità il lavoro a destra si salva da solo e il pannello si pulisce; «Salva» e «Salvati» tengono l'archivio di ogni pagina, con data e ora, da riaprire o da cui rifare il rapporto.
- **Timeline** con un flusso animato e in rilievo sul bordo di ogni riquadro e lungo la linea verticale.
- **Grafo OSINT**: i profili sono dischi pieni con il logo del sito, leggibili anche con il grafo tutto intero.
- **Mappa di rete piena**: la barra di scorrimento non schiaccia più la riga informazioni.
- **Icona tonda** a barra chiusa più piccola (24 px).

## 0.8 beta build 5.8

- **Schede di Utilità a gruppi**: le 16 pagine in 5 gruppi (Analisi con anche Posta, Protezione, Ottimizza, Manutenzione, Programmi) su due file sempre orizzontali; le pagine del gruppo sono icone, quella aperta una pillola in rilievo arancione con il nome.
- **Avviso di riavvio** in arancione: etichetta «Richiede il riavvio» sulle voci, riga nella conferma e riquadro a fine lavoro quando un intervento chiede di riavviare il PC.
- **Loghi dei siti** sui profili trovati nel grafo OSINT (107 siti, da Simple Icons, CC0), nel colore del progetto.
- **Nome del Wi-Fi** senza il numero che Windows aggiunge ai profili di rete ricreati («Rete 3» diventa «Rete»).

## 0.8 beta build 5.7

- **Lettore di posta**: l'avanzamento mentre si legge un archivio usa la stessa timeline animata dei passaggi degli altri strumenti (apro il file, leggo i messaggi, preparo la ricerca), con i colori del pannello.

## 0.8 beta build 5.6

- **Lettore di posta più completo**: la ricerca vuole tutte le parole (senza ordine), accetta frasi tra virgolette e `da:nome` per cercare solo tra i mittenti; ordine per data (più recenti prima di partenza), intervallo «dal / al»; **Esporta elenco (CSV)** di tutti i messaggi trovati, pronto per Excel, e **Salva come .eml** per il singolo messaggio.
- **Grafica**: avatar con iniziali e colore per mittente, etichette e allegati colorati per tipo, righe che entrano in sequenza, messaggio e finestre che sfumano, barra di avanzamento animata. Con «Riduci movimento» tutto resta fermo.
- L'indice del lettore cambia formato: gli archivi già letti con la build 5.4 si rileggono una volta (circa 2 secondi ogni 400 MB).

## 0.8 beta build 5.5

- **Modalità provvisoria**: se Windows è avviato in modalità provvisoria, le voci che dipendono da Defender, Windows Update, Store, Windows Installer o dall'ora di rete (e tutta la scheda «Installa app») si disattivano con l'etichetta «Non in mod. provvisoria», invece di fallire. Senza rete si disattivano anche Safety Scanner, AdwCleaner e DISM, che devono scaricare.

## 0.8 beta build 5.4

- **Lettore di posta (MBOX)**, scheda «Posta» del pannello Utilità: apre un archivio MBOX (Google Takeout e simili) senza modificarlo. Elenco a pagine di 200, ricerca che guarda oggetto, mittenti, destinatari, testo, allegati ed etichette, filtro per etichetta di Gmail, lettura con mittenti e destinatari, allegati da leggere (immagini, PDF, testo, HTML) o salvare, stampa o salvataggio in PDF.
- Messaggi in una cornice isolata, senza script, con regole di contenuto e HTML ripulito; le immagini incorporate si vedono, quelle da internet solo con «Mostra immagini remote»; i link chiedono conferma prima di aprirsi nel browser.
- L'ultimo archivio si riapre subito se il file non è cambiato; «Dimentica archivio» cancella l'indice (il file MBOX non si tocca). Archivio di 400 MB con 5000 messaggi letto in circa 2 secondi.

## 0.8 beta build 5.3

- **Grafo OSINT esplorabile**: glifo per ogni tipo di entità e flusso animato sui legami; nessuna sovrapposizione tra entità ed etichette; clic per dettaglio e percorso dal bersaglio, Ctrl+clic per i collegamenti tra più entità; trascinando un'entità la seguono quelle che dipendono da lei; ricerca con elenco dei risultati (Ctrl+F).
- **Approfondisci** con un clic (tutte le interrogazioni valide, in fila, con «Ferma»), **Annulla** (Ctrl+Z, fino a 30 passi) e **Togli dal grafo** (Canc), con «Rimetti».
- **Elenchi**: domini, IP o nomi utente incollati, scritti o importati da CSV/TXT, in un solo lavoro e un solo grafo; si spengono e accendono i bersagli e si vede solo ciò che hanno in comune.
- **Nomi utente come entità**: varianti del nome, domini con lo stesso nome, profili sui siti.
- **Segnalazioni sulle entità**: 21 controlli su posta (SPF, DMARC, MTA-STS, DNSSEC), DNS (CAA, alias verso nomi che non esistono), certificato, sito (HSTS, CSP, intestazioni, versione dichiarata, security.txt) e registrazione. Bollino colorato per gravità sui nodi, elenco e vista «solo segnalate»; nel dettaglio il codice cliccabile (CWE, RFC, OWASP, CVE noti su NVD) e la spiegazione in italiano e in inglese. Nuova interrogazione «Sito web».

## 0.8 beta build 5.2

- **Pannello Utilità a tutta altezza**: si apre fino in fondo allo schermo, e la colonna di lavoro (a destra) è più larga della lista.
- **Maniglia tra le due colonne** per allargare o restringere (con il mouse o le frecce; doppio clic ripristina; la larghezza si ricorda) e **pulsante massimizza/ripristina** che dà tutto lo spazio alla colonna di lavoro.

## 0.8 beta build 5.1

- **Grafo delle indagini OSINT**, in stile Maltego: pulsante «Grafo» su ogni lavoro dell'archivio e «Grafo di tutte le indagini». I collegamenti partono da chi li ha trovati (dominio, server dei nomi e della posta, indirizzo, rete, organizzazione, certificato e nomi che serve). Un nome, un indirizzo o un certificato in comune tra due ricerche è un solo nodo, con bordo arancio.
- Doppio clic o tasto destro su un nodo: nuove interrogazioni sulle fonti pubbliche, il cui risultato si lega al nodo. Ricerca, filtri per tipo, tre disposizioni.
- Tutto resta sul PC (`archivio.db`), si cancella insieme al lavoro. Disegno con Cytoscape.js (MIT), incluso nel programma.
- Il controllo del certificato non si collega più a indirizzi privati.

## 0.8 beta build 5.0

- **Passaggi del pannello Utilità con la grafica dei fascicoli di PEC Nexus**, per le ricerche OSINT e per tutte le voci: un riquadro per ogni passo, bordo che gira sul passo in corso, binario con la luce, intestazione con stato, conti, avviso se per 12 secondi non arriva nulla, barre del segnale e sinapsi sullo sfondo. Con «Riduci movimento» tutto resta fermo.

## 0.8 beta build 4.9

- **Riconoscimento dei dispositivi** nella mappa: costruttore dal MAC (tabella incorporata nel programma), nomi e modelli da mDNS/Bonjour, UPnP e NetBIOS, tipo da servizi, modello, porte e pagina web. Il nodo dice da dove ha capito il tipo; il solo costruttore dà una stima.
- Pulsante **Tabella** nel pannello della rete: tutti i dispositivi visti, con costruttore, modello, tipo, servizi e ultima volta visto; ricerca, «solo in linea», «Dimentica» e «Svuota». Un dispositivo che dorme riprende nome e tipo dall'ultima volta.
- Tutto resta sul PC (`rete.db` nei dati del programma): nessun indirizzo, nome o MAC va a servizi esterni. I nomi dati a mano vincono sempre.

## 0.8 beta build 4.8

- Mappa di rete: i dispositivi **mai confermati** sono in arancio con «NUOVO»; si riconoscono dalla matita o con «Conferma tutti».
- **VPN** nella mappa: di Tailscale un riquadro con i dispositivi della rete, i loro nomi e IP, chi è in linea e il nodo di uscita.
- Tasto **In ascolto** (orecchio): porte aperte e collegamenti di ogni programma, con ricerca; in arancio quelle raggiungibili dalla rete.
- L'avviso «Amministratore attivo» è arancio.
- Colonna dello stato rifatta: ingranaggio accanto agli altri tasti, versione a sinistra in una pillola che, cliccata, cerca e installa l'aggiornamento. Controllo automatico ogni ora.

## 0.8 beta build 4.7

- **Un solo stile** per barra, mappa di rete e pannelli App, Dischi e Utilità: vetro blu notte nel tema scuro, azzurro ghiaccio in quello chiaro, con celeste per le informazioni, lilla per il secondario, arancio per le azioni e giallo per gli avvisi.
- Corretti i pannelli App, Dischi e Utilità opachi con la barra in basso.

## 0.8 beta build 4.6

- Ogni operazione mostra **che sta lavorando** (glifo che pulsa, passo in corso, tempo) e alla fine **che ha finito**, con il tasto **Apri il rapporto**. Anche le ricerche OSINT hanno ora il loro rapporto.
- **Archivio dei lavori** OSINT in un database sul PC: si rilegge una ricerca, se ne rifà il rapporto, si **riprende** quella interrotta dai controlli mancanti, si cancella una voce o tutto.
- Il **DNS** ha una colonna propria nel pannello principale, più grande e con l'indicazione del filtro per i minori.
- Il nome della rete **Wi-Fi** compare anche quando Windows non lo dà a `netsh` (posizione spenta).

## 0.8 beta build 4.5

- La voce **DNS** del pannello principale è una pillola cliccabile: Google, Cloudflare, Quad9, OpenDNS, quattro DNS **per i minori** (Cloudflare Famiglie, OpenDNS FamilyShield, AdGuard Famiglia, CleanBrowsing), DNS scritti a mano, ritorno agli automatici e ai precedenti. Cambia i DNS di questo PC (IPv4 e IPv6), con la conferma di Windows.
- Mappa di rete: **nome e categoria** per ogni dispositivo (matita o doppio clic), 28 categorie con il loro glifo, salvati per indirizzo MAC.

## 0.8 beta build 4.4

- Nuova scheda **OSINT** (pannello Utilità): registrazione di un dominio (RDAP e WHOIS), DNS, protezione della posta, proprietario degli indirizzi IP, certificato TLS, intestazioni del sito, sottodomini dai certificati pubblici.
- Ricerca di un nome utente con **Maigret 0.6.7**, scaricato al primo uso e controllato.
- Nulla parte da solo, nessun privilegio di amministratore, risultati fuori dal rapporto per il cliente.

## 0.8 beta build 4.3

- Pannello Disco: **creazione ed eliminazione di partizioni** sui dischi GPT, con protezioni per Windows, le partizioni speciali e quelle in uso.
- Pannello Disco: **immagine RAW** di un disco (offline o in sola lettura) con verifica SHA-256 e rapporto.

## 0.8 beta build 4.2

- Corretto l'aggiornamento automatico: dopo il messaggio non succedeva nulla. Le versioni precedenti vanno aggiornate una volta a mano, con l'installer.
- **Manutenzione completa** e **Analisi del PC** (scheda Diagnosi): la prima esegue in sequenza le voci consigliate e la rimozione del bloatware noto, con una sola conferma e il punto di ripristino; la seconda raccoglie salute, scheda tecnica e driver senza modifiche.
- **Trova file bloccato** (Strumenti tecnici): quali programmi tengono aperto un file. Non chiude nulla.
- **Riavvia nel firmware UEFI** (Strumenti tecnici).

## 0.8 beta build 4.1

- Pulsante **Rapporto**: pagina tecnica e riepilogo per il cliente delle operazioni fatte da quando il programma e' aperto. Il riepilogo non contiene dettagli del computer; i codici prodotto non compaiono per intero.
- **Esporta diagnosi** (scheda Diagnosi): zip sul Desktop con sistema, errori recenti di Windows e registri, con o senza i minidump.

## 0.8 beta build 4.0

- Scheda **Programmi**: elenco dei programmi desktop installati, ricerca e disinstallazione di quelli scelti, con il disinstallatore di ciascuno e il punto di ripristino prima.
- Scheda **Avvio**: programmi che partono con Windows, da disattivare e riattivare come in Gestione attivita'.

## 0.8 beta build 3.9

- Punto di ripristino automatico: prima della prima modifica (impostazioni, riparazioni, driver, installazioni, rimozione di app) Specola ne crea uno e controlla che Windows lo elenchi; se la protezione del disco di sistema e' spenta, la attiva. Si disattiva con la casella nel pannello; c'e' anche la voce per crearlo a mano.
- Pannello Disco: formattazione, ridimensionamento, lettera ed etichetta non passano piu' da uno script temporaneo eseguito come amministratore.
- App indesiderate e scansione offline di Defender: non danno piu' errore quando Defender risponde alla richiesta.

## 0.8 beta build 3.8

- Tolti dal programma gli script PowerShell di gli script di supporto, che nessuna voce usava piu': l'eseguibile non li contiene e non puo' piu' eseguirli.
- La finestra di conferma non promette piu' un punto di ripristino: Specola non ne crea.

## 0.8 beta build 3.7

- Tutto il pannello Utilita' e' integrato nel programma: le ultime 43 voci (diagnosi, sicurezza, riparazione, driver, backup, installazione app, strumenti tecnici) non usano piu' script PowerShell (+0.01 ciascuna).
- Anche queste voci chiedono l'autorizzazione di amministratore una sola volta per sessione.
- Gli scanner e winget scaricati vengono eseguiti solo se la firma digitale e' quella del produttore.

## 0.8 beta build 3.6

- Prestazioni e Ripristina senza script (13 voci, +0.01 ciascuna). Ottimizza i dischi e Libera la memoria RAM girano con una sola autorizzazione; App in background, Effetti visivi, Piano Prestazioni elevate e Ibernazione mostrano se sono applicati e si ripristinano dalla stessa riga.
- La scheda Ripristina ora annulla anche le modifiche fatte dalle voci native (prima leggeva solo i salvataggi dei vecchi script, che continua a riconoscere) ed e' spenta quando non c'e' nulla da annullare.
- "Rollback: ripristina gli originali del centro" annulla solo le voci di Hardening, come dice la descrizione.
- Le operazioni integrate che girano come amministratore cercano i programmi di Windows in System32 e non accanto a Specola.

## 0.8 beta build 3.5

- Pannello Utilita': tolte le etichette "Nativa" e la nota in basso sulle voci integrate.

## 0.8 beta build 3.4

- La versione installata ora va in Programmi (`C:\Program Files\Specola`) e non piu' in AppData: i file del programma si possono modificare solo con i permessi di amministratore. Windows chiede la conferma all'installazione e a ogni aggiornamento. La vecchia copia per utente viene rimossa dall'installer; dati, backup e impostazioni restano dove sono. La portable non cambia.

## 0.8 beta build 3.3

- La versione portable ora si aggiorna da sola: scarica il nuovo `Specola.exe`, ne verifica l'impronta, sostituisce il proprio file dov'e' e si riapre. Prima installava una seconda copia in `%LOCALAPPDATA%\Specola` e il file portable restava vecchio. Chi usa la portable build 3.1 o build 3.2 deve scaricare a mano la build 3.3 una volta.

## 0.8 beta build 3.2

- Pannello Utilita' con lo stesso linguaggio della barra: sezioni piane divise da filetti, spazi allineati, pulsanti e etichette uguali. Chiusura con una X tonda.
- Linea temporale delle operazioni: linea continua da un'operazione all'altra, con un flusso che scorre verso il basso (piu' veloce mentre l'operazione e' in corso).
- Caselle di selezione piu' grandi e leggibili; il segno di spunta sulle operazioni concluse ora e' disegnato per intero.
- Icona tonda: il cerchio e' disegnato 3 px dentro la finestra, cosi' il bordo non risulta piu' scalettato ed e' staccato dal bordo dello schermo.

## 0.8 beta build 3.1

- Aggiornamento automatico piu' affidabile: dopo l'installazione silenziosa Specola riapre la copia installata piu' recente (cerca sia nella cartella Specola sia in quella Specula delle versioni precedenti) e scrive i passaggi in `update.log` nella cartella `update` dei dati, utile per capire cosa e' successo.
- La voce di avvio automatico con Windows viene riallineata ad ogni avvio alla copia in esecuzione, cosi' dopo un aggiornamento o uno spostamento non parte piu' la versione vecchia.

## 0.8 beta build 3.0

- Autorizzazione di amministratore una sola volta per sessione. Alla prima operazione nativa che la richiede, Windows chiede la conferma e Specola avvia un assistente con privilegi alti; le operazioni successive (Pulizia, Diagnosi e Sicurezza, Hardening, Debloat, rimozione app) non la richiedono piu' finche' Specola resta aperta. L'assistente ascolta solo su 127.0.0.1, risponde soltanto a Specola con un gettone segreto casuale (tenuto in memoria), esegue solo l'elenco chiuso di operazioni integrate (mai comandi o script a piacere), tocca solo file dentro la cartella dati di Specola e si chiude da solo quando Specola termina. In alto compare "Amministratore attivo per questa sessione" con il pulsante Revoca. I moduli ancora a script chiedono l'autorizzazione a ogni esecuzione. Se l'assistente non parte, si torna al comportamento precedente.

## 0.8 beta build 2.9

- Pannello Utilita' rifatto. Le pagine sono tab con un glifo ciascuna (sottolineatura luminosa che scorre sulla tab attiva), ogni voce ha il suo glifo contestuale in una scheda con effetto luce che segue il mouse, casella di selezione personalizzata, entrata a scaglioni e sfondo ad aurora lenta.
- Il registro non e' piu' un terminale ma una linea temporale delle operazioni: ogni operazione ha un glifo, l'argomento e il risultato. Le operazioni sono collegate da una linea verticale che scorre verso il basso mentre quella successiva e' in esecuzione e diventa verde quando finisce (ambra se ci sono avvisi, rossa se ci sono errori); il glifo si illumina con un anello rotante, poi si chiude con un segno disegnato e scintille. A fine lavoro senza problemi parte una pioggia di coriandoli. Gli effetti si spengono se Windows chiede di ridurre le animazioni.
- Il programma si chiama Specola in tutti i testi.

## 0.8 beta build 2.8

- Diagnosi e Sicurezza in modo nativo, con una sola autorizzazione di amministratore per tutte le voci scelte e output in tempo reale: riparazione dell'immagine di Windows (DISM, scansione e ripristino), controllo dei file di sistema (SFC), controllo online dei volumi NTFS (con correzione rapida al riavvio se servono errori da sistemare), stato della batteria (salute, usura, cicli e rapporto HTML) e scansioni di Defender rapida e completa (aggiornamento firme, minacce trovate). Restano a script: rapporto salute, scheda tecnica, chiavi, diagnosi di rete, blocco app indesiderate, controllo post infezione, scanner esterni e scansione offline di Defender.

## 0.8 beta build 2.7

- Maniglia rotonda di 48 px reali sullo schermo (prima 44 px logici, quindi piu' grande con la scala di Windows al 125% o piu'). Spento il filo di bordo quadrato che Windows 11 disegnava attorno al cerchio: si toglie finche' la finestra e' una maniglia e torna con la barra aperta.

## 0.8 beta build 2.6

- Il programma si chiama Specola (titolo, menu, installer `Specola-setup.exe`, eseguibile `Specola.exe`, repository pubblico `specola-releases`). Restano invariati la cartella dei dati e dei backup in `%LOCALAPPDATA%\Specula`, la voce di avvio automatico, l'identificativo dell'app e il nome della regola di isolamento, cosi' non si perdono backup e impostazioni. Chi ha installato la versione precedente trova la nuova installazione in una cartella Specola accanto alla vecchia: la vecchia si puo' disinstallare da "App installate".

## 0.8 beta build 2.5

- Aggiornamento automatico. All'avvio (dopo 6 secondi) e poi ogni 6 ore Specula controlla l'ultima release nel repository pubblico degli installer; se ce n'e' una piu' recente lo scrive accanto alla versione e mette nel menu la voce "Aggiorna a ...". Il menu ha anche "Controlla aggiornamenti" per il controllo a mano. L'aggiornamento scarica l'installer, ne verifica l'impronta SHA-256 pubblicata nelle note della release (se manca o non coincide, non installa), lo esegue in silenzio e riapre Specula. Il download e' ammesso solo dall'indirizzo del repository degli installer.

## 0.8 beta build 2.4

- Icona del programma, dell'installer e del collegamento rifatta con lo stesso monogramma del pulsante (S a due colori, senza sfondo): prima i file icona contenevano una versione diversa, a linee sottili su sfondo scuro. Se Windows mostra ancora quella vecchia dopo l'installazione, e' la cache delle icone: riavvia Esplora risorse o il PC.

## 0.8 beta build 2.3

- Hardening completo in modo nativo: audit di sola lettura (valori di privacy, firewall su tutti i profili, profili di rete, isolamento, Defender dedotto dal registro, BitLocker, UAC, SmartScreen, servizio Windows Update), isolamento di rete esplicito con regola di blocco in uscita su tutti i profili (si crea solo se il firewall e' attivo; riconosce) e "ripristina tutti gli originali" che rimette a posto ogni voce con backup, Hardening e Debloat. L'audit di BitLocker richiede l'amministratore: senza, la riga risulta non disponibile.
- Pulizia completa in modo nativo, con una sola autorizzazione di amministratore per esecuzione e output in tempo reale: file temporanei e cache (temp di tutti i profili, WER, minidump, log CBS, cache font, shader, miniature, Ottimizzazione recapito, cestino, cache DNS), cache di Windows Update, cache dei browser (Chrome, Edge, Brave, Opera, Firefox: solo cache, mai password, cookie o cronologia; se il browser e' aperto lo salta), archivio componenti WinSxS (DISM) e registri eventi. Si svuota solo il contenuto delle cartelle di cache.

## 0.8 beta build 2.2

- Rimozione delle app di Windows riscritta con le API WinRT (`PackageManager`): niente piu' PowerShell. L'elenco legge i pacchetti dell'utente; la rimozione parte con una sola autorizzazione di amministratore, toglie ogni pacchetto per tutti gli utenti, prova a toglierlo anche dai nuovi profili e verifica che sia sparito. Esito riga per riga in tempo reale.
- Debloat completo in modo nativo (quattro voci): Telemetria, Pubblicita' e app suggerite, Ricerca Bing nel menu Start, Disinstalla OneDrive. Valori di registro, servizi (DiagTrack e dmwappushservice) e attivita' pianificate di raccolta dati sono gestiti senza script; prima di ogni modifica si salva lo stato originale in `%LOCALAPPDATA%\Specula\tweaks`, poi si verifica. Ogni voce mostra Applicata o Non applicata e si ripristina dal pulsante. OneDrive viene disinstallato (i file restano); il ripristino toglie solo il criterio, la reinstallazione e' manuale.
- Nota: la telemetria del Debloat (livello 0) e quella dell'Hardening (livello 1, dati obbligatori) toccano lo stesso valore. Ognuna ripristina il proprio backup: se le usi entrambe, ripristina in ordine inverso.
- Il riavvio del PC non e' richiesto; alcune modifiche valgono dal nuovo accesso.

## 0.8 beta build 2.1

- Mappa di rete: con molti dispositivi la riga di stato in basso non copre piu' le etichette dell'ultima fila; la mappa riserva uno spazio fisso sotto i nodi.

## 0.8 beta build 2.0

- Icona ripiegata: intorno al cerchio non resta piu' il riquadro. Mentre l'icona e' ripiegata l'effetto vetro viene spento, perche' lo sfondo sfocato non seguiva il ritaglio tondo, e il ritaglio e' un cerchio centrato di diametro pari al lato minore della finestra. L'effetto vetro torna quando la barra si apre.

## 0.8 beta build 1.9

- Debloat, selettore nativo delle app (due voci, +0.01 ciascuna: app preinstallate note e app Xbox e giochi): elenco delle app di Windows installate con ricerca, segnalazione di bloatware e giochi, caselle da spuntare e rimozione di quelle scelte per tutti gli utenti con una sola autorizzazione di amministratore. Prima si chiede conferma con l'elenco.
- La rimozione usa ancora il modulo `33_RimuoviApp.ps1`: la gestione dei pacchetti Appx senza PowerShell richiede le API WinRT e non e' stata riscritta. Restano come script Telemetria, Pubblicita', Ricerca Bing e OneDrive.

## 0.8 beta build 1.8

- Hardening nativo (quattro voci, +0.01 ciascuna): pubblicita', esperienze personalizzate, telemetria, appunti cloud. Il pannello mostra se ogni impostazione e' applicata, salva il valore originale in `%LOCALAPPDATA%\Specula\hardening` prima di scrivere e permette di ripristinarlo con verifica. La telemetria gia' a 0 non viene mai alzata. Per la voce in HKLM Specula si rilancia con la richiesta di amministratore solo se serve. Nessuno script PowerShell per queste voci.

## 0.8 beta build 1.7

- Maniglia ripiegata tonda (la finestra e' ritagliata a cerchio). Menu Posizione dell'icona: quattro angoli, centro in alto, in basso, a sinistra e a destra, oppure "Sposta con il mouse" per fissarla dove serve lungo uno dei quattro bordi dello schermo (clic per fissare, Esc per annullare).
- Dischi: le partizioni compaiono subito all'avvio grazie a una copia salvata dell'ultima lettura, poi vengono aggiornate.
- Rete: mappa a dorsale con una barra per riga e un ramo per ogni dispositivo, senza curve incrociate. Nome del Wi-Fi e DNS sono visibili sempre nella sezione IP della barra.
- Nuovo pannello App: scorciatoie alle applicazioni usate di frequente. Si aggiungono copiando i collegamenti in Esplora file (Ctrl+C) e incollandoli (Ctrl+V o pulsante) o trascinandoli. Mostra l'icona dell'applicazione e non quella del collegamento. Clic destro: apri, mostra, sposta, rimuovi.
- Nuovo pannello Utilita': i moduli di gli script di supporto (diagnosi, sicurezza, hardening e privacy, debloat, pulizia, riparazione, prestazioni, driver, backup, installazione app, strumenti tecnici, ripristino) incorporati nell'eseguibile. Esecuzione singola o multipla con conferma, una sola richiesta di amministratore per esecuzione, output in diretta e registro salvato.

## 0.8 beta build 1.6

- Maniglia ripiegata ben visibile: tessera scura opaca con bordo azzurro e viola e monogramma piu' spesso.
- Rete: nome del Wi-Fi (con intensita' del segnale) e server DNS in uso, nella sezione IP, nel suo tooltip e nel pannello di rete. Su Windows 11 24H2 il nome puo' mancare se il sistema non concede il permesso di posizione.
- Dischi: ogni disco fisico e' disegnato con le sue partizioni in scala (colore per file system, riempimento per lo spazio usato, tratteggio per lo spazio non allocato) con lettera, file system e dimensione.
- Clic sulla sezione dischi: si apre un pannello con la mappa grande delle partizioni, la tabella (unita', etichetta, file system, tipo, dimensione, usato, libero) e la mappa ad aree dei file della partizione scelta. Clic su un file: lo mostra in Esplora file; clic su una cartella: ci entra. Le cartelle profonde si rileggono al volo.
- Menu azioni per ogni partizione: apri, analizza, rinomina etichetta, cambia lettera, ridimensiona (solo NTFS), formatta (NTFS, exFAT, FAT32, con conferma digitando la lettera), controlla errori in sola lettura, apri Gestione disco. Le operazioni che modificano il disco chiedono l'autorizzazione di amministratore. L'unita' di sistema non si puo' formattare ne' cambiare di lettera.
- Il pannello si adatta al contenuto e si chiude da solo se si apre quello di rete, e viceversa.

## 0.8 beta build 1.5

- Pannello a vetro smerigliato: tinta piu' scura e opaca (il colore del desktop non domina piu'), grana fine, riflesso diagonale e leggeri bagliori azzurro e viola.
- Bordi a rilievo piu' marcati: luce in alto a sinistra, ombra in basso a destra, separatori incisi tra le sezioni.
- Corretta una variabile di colore che lasciava il fondo del pannello di rete senza sfumatura.

## 0.8 beta build 1.4

- Nuova icona: il monogramma S di Specula per eseguibile, installer, tray e maniglia (e' l'icona predefinita della maniglia, le altre restano a scelta).

## 0.8 beta build 1.3

- Mappa di rete: riconoscimento piu' preciso dei dispositivi. Le stampanti si individuano dalle porte di stampa (9100, 631, 515) oltre che dal nome, compresi i nomi tipici HP come NPI123456.
- Smartphone e tablet hanno ora glifi e descrizioni separati.

## 0.8 beta build 1.2

- Il programma si chiama Specula (prima "Barra di sistema"). Cambiano nome dell'eseguibile, dell'installer e dei link di download.
- Documentazione: README completo e questa cronologia.

## 0.8 beta build 1.1

- Maniglia: quando la barra e' chiusa resta un piccolo riquadro con l'icona, che apre la barra al passaggio del mouse. Cinque glifi o immagine personalizzata, posizione a scelta.
- Effetto vetro: pannelli traslucidi con sfondo sfocato (acrylic di Windows), disattivabile.
- Tema automatico, chiaro o scuro.
- Lingua italiano o inglese, automatica o a scelta.
- Mappa di rete: pannello piu' alto, clic su un dispositivo per vederne i dettagli.
- Release pubblicata in automatico a ogni versione, con link di download fissi.

## 0.8 beta build 1.0

- Prima versione nativa (Tauri, Rust e WebView2) nata dall'artefatto di Claude.
- RAM, dischi, traffico di rete con onda, indirizzo IP.
- Clic sulla RAM per liberare memoria; clic sull'IP per la mappa della rete con flussi di dati animati.
- Riserva di spazio in alto, nascondimento automatico al bordo, icona nella tray, avvio con Windows.
