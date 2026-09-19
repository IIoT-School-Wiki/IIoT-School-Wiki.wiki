Definisce e aiuta a capire _<ins>come i dati vengono trasferiti da un computer all’altro all’interno di una rete di computer</ins>_.\
Una **rete** è una combinazione di **hardware, software e cablaggio** che, insieme, permettono a più dispositivi di elaborazione di _comunicare_ tra loro.
**NIC - Network Interface Card**: scheda che connette **fisicamente** il dispositivo finale alla rete.\
Per poter comunicare correttamente tra dispositivi di diversi produttori/architettura (esempio: **Windows - Mac, x86-64 - armhf/arm64**) viene introdotto il modello ISO - OSI a 7 strati (1984):\
![Modello ISO/OSI](https://github.com/mrnightwatch1141/IIoT-School-Wiki/blob/main/gfx/imgs/OSI_Model.png)

Ogni _layer_ (strato) contiene una serie di protocolli che permettono lo sviluppo di **applicazioni network**.

# Layer Applicativo
Le applicazioni network come i **browser web** usano i protocolli di questo layer (come **HTTPS** o **HTTPS**) per navigare nel web. Nello specifico contiene i **protocolli** utilizzati per le comunicazioni processo a processo.\
esempi:\
**Sistema di nomi: DNS**\
**Configurazione host: DHCPv4, DHCPv6, SLAAC**\
**E-mail: SMTP, POP3, IMAP**\
**Trasferimento file: FTP, SFTP, TFTP**\
**Web e servizi web: HTTP, HTTPS, REST**\
**Terminali virtuali: SSH, TELNET**\
**Altri settori: FMTP, NFS, SNMP, IRC, NNTP**\

# Layer di presentazione
Riceve i dati dal livello applicativo, sotto forma di caratteri e numeri, e li converte in **linguaggio binario comprensibile alla macchina** _<ins>(linguaggio macchina)</ins>_. \
Ad esempio, una stringa che viene codificata in _**ASCII**_ viene convertita in **EBCDIC (Extended Binary Coded Decimal Interchange Code)**, che indica un sistema di codifica dell’informazione a 8 bit usato in numerosi sistemi operativi di produzione _**IBM**_.

## Compressione dei dati
Prima di trasmettere il dato, il livello di presentazione riduce il _**numero di bits**_ che vengono usati per rappresentare il dato nella forma originale effettuando quindi l'operazione di compressione del dato.\
Esempi di **algoritmi di compressione**: **DEFLATE** e **BZIP2** vengono adoperati per ridurre il consumo di banda della rete e migliorare la velocità di trasferimento dati poiché _“riducono”_ la dimensione del file.

La **compressione del dato** può essere:
1. _**Lossy**_: detta anche _**compressione dati con perdita**_ indica una classe di algoritmi di compressione dei dati che porta alla perdita di parte dell’informazione originale durante la fase di _**compressione o decompressione**_ dei dati che lo rappresentano.\
Utilizzata nello _**streaming dei media, telefonia**_;

2. _**Lossless**_: detta anche **compressione dati senza perdita** indica una classe di algoritmi che **<ins>non</ins>** porta alla perdita di alcuna parte dell’informazione originale durante la fase di _**compressione o decompressione**_ dei dati stessi.\
Applicabile e conveniente per le immagini che contengono ampie aree di colori puri come **PNG, GIF, MNG e TIFF, testi o programmi**.\
(esempi: **Zip, Gzip, Bzip2, Rar, 7z**).\
![Lossy vs Lossless](https://github.com/mrnightwatch1141/IIoT-School-Wiki/blob/main/gfx/imgs/lossy-lossless.png)

## Crittografia
Per garantire l’integrità del dato, prima della sua trasmissione, viene crittografato.\
_**<ins>La crittografia migliora la sicurezza dei dati sensibili, in modo tale che non siano visibili a terzi durante la loro trasmissione.</ins>**_ \
![Crittografia](https://github.com/mrnightwatch1141/IIoT-School-Wiki/blob/main/gfx/imgs/crittografia.png)

Come mostrato in figura, la sorgente invia il dato, al centro viene crittografato e il destinatario lo decifra.\
**Esempio di protocollo: SSL (Secure Sockets Layer)**

# Layer di sessione
È il livello mediante il quale gli utenti possono stabilire dei _**<ins>collegamenti logici o sessioni di lavoro</ins>**_ che consentono il corretto **trasferimento di informazioni**. In particolare, in questo livello vengono definite le **regole** per _<ins>aprire e chiudere</ins>_ una connessione logica.\
Rientrano nel layer di sessione:
- **API (Application Programming Interface)**: insieme di procedure che consentono la comunicazione tra diversi computer o tra diversi componenti software/hardware;
- **NetBIOS (Network Basic Input/Output System)**: protocollo sviluppato da **IBM e Sytec**, riferito ad un **API** per _**comunicazioni sulla rete locale**_.\

Prima di stabilire una connessione o una sessione con il **server Web**, quest’ultimo effettua una procedura di _**autenticazione**_ ovvero una verifica dell’identità dell’utente tramite _**Username e Password**_.\
Se l’_**utente riesce ad autenticarsi con successo**_ subentra la **autorizzazione**, usata dal **server Web** per determinare i permessi necessari per accedere a una determinata pagina o file.\

## Gestione delle sessioni
Quando il nostro **browser Web** effettua una richiesta al **server Web**, esso apre una _sessione separata_ dove può scaricare testi e immagini del sito, ricevuti **separatamente** sotto forma di DATI, poiché ci troviamo ancora nel layer applicativo dove la **PDU (Protocol Data Unit)** prende il nome di **DATO**.

# Layer di trasporto
È responsabile delle comunicazioni logiche tra le applicazioni in esecuzione su host diversi. Fornisce i servizi per _segmentare, trasferire e riassemblare_ i **dati** per le singole comunicazioni tra **nodi**.

## 1. Segmentazione
Processo di divisione di un flusso di dati in unità più piccole **(genericamente PDU)** per trasmissioni attraverso la rete.
Ogni unità contiene:
- un **numero di sequenza (sequenziamento)** utile per riassemblare nell’ordine corretto il messaggio da parte del destinatario;
- un **numero di porta** che _direziona ogni unità alla corretta applicazione_ **(esempi: Porta 80 - Web Server, 22 - SSH, 21 - FTP e così via…)**.

## 2. Controllo del flusso
Assicura che i dati _fluiscano_ ad una velocità efficiente tra due dispositivi di comunicazione.

## 3. Rilevamento errori
Determina se i **dati** sono stati **danneggiati durante la trasmissione**. Grazie anche alla **segmentazione** se una delle unità viene danneggiata o corrotta verrà ritrasmessa solo quella parte tramite la rilevazione **ARQ (Automatic Repeat-reQuest)**.\
L’**ARQ** aggiunge un _gruppo di bit_ ad (detto **checksum**) ad ogni parte del dato.\
I due **protocolli principali** del **layer di trasporto** sono:
- **TCP (Transmission Control Protocol, Connection-Oriented)**: più lento perché fornisce un **feedback** di risposta che conferma l’avvenuta consegna del messaggio.
<ins>**(World Wide Web, Email, FTP)**</ins>;
- **UDP (User Datagram Protocol, Connectionless)**: più veloce perché **NON** fornisce un **feedback** di risposta che conferma l’avvenuta consegna del messaggio.\
<ins>**(streaming online, VoIP - Voice over Internet Protocol, TFTP, DNS)**</ins>.

# Layer di rete
Fornisce i _servizi_ per consentire ai dispositivi finali di scambiarsi i dati attraverso le reti. Si occupa della **traduzione** dell’indirizzo _**logico**_ dell’host destinatario in indirizzo _**fisico**_, quindi stabilisce il **miglior percorso possibile** tra due computer di una rete.\
<ins>_Le **PDU** prendono il nome di **pacchetti**_</ins>.\
Infatti, le tre funzioni principali svolte dal layer di rete:
- **Logical Addressing**:
    - **IPv4 e IPv6 + NetMask** -> suddivide l’**Indirizzo IP** in due parti:
        - un componente che corrisponde alla **rete**;
        - un componente che corrisponde all’**host**.
- **Routing**: processo che permette di direzionare il pacchetto tra **host** di reti **differenti**:
    - Alcuni esempi di **protocolli di routing** del livello di rete includono:
        - **OSPF (Open Shortest Path First)**;
        - **ICMP (Internet Control Message Protocol)**.
- **Path Determination**: stabilisce il **miglior percorso possibile** tra due computer di una rete.

## Caretteristiche dell’IP (Internet Protocol)
**IP** è stato progettato come un protocollo a _basso overhead_, fornendo solo le funzioni che sono necessarie per consegnare il pacchetto dalla sorgente alla destinazione su un sistema di reti interconnesse.\
Il protocollo **non** è stato progettato per il tracciamento e la gestione il flusso dei pacchetti, in quanto se necessari vengono effettuati da altri protocolli, come il **TCP al livello di trasporto**. Quindi, **IP è un protocollo inaffidabile**.\
1. **Connectionless**: nessuna connessione end-to-end dedicata viene creata dal protocollo IP prima che i dati vengano inviati;
2. **Best Effort**: la consegna del pacchetto non è garantita in quanto **IP** non richiede campi aggiuntivi nell’header per mantenere la connessione stabile, riducendo l’_overhead_;
3. **Media Indipendent**: l’operazione è indipendente dal tipo di mezzo di comunicazione impiegato per il trasporto dei dati ai livelli sottostanti dello **stack protocollare**.\
Tuttavia, il livello di rete considera una caratteristica fondamentale del mezzo: la **dimensione massima della PDU che ogni mezzo può trasportare riferita come MTU (Maximum Transmission Unit)**.\
Infatti, parte della comunicazione di controllo tra il livello **Data Link** ed il livello di **Rete** è lo _stabilimento_ della **dimensione massima** del pacchetto che si divide in due fasi:
- Il livello **Data Link** passa il valore **MTU** al livello di **Rete**;
- Successivamente, il livello di **Rete** determina quanto deve essere grande il pacchetto.

# Layer data link
È responsabile nella preparazione del pacchetto per la trasmissione sul mezzo trasmissivo. Descrive i **metodi** per lo _scambio di **dati**_ tra dispositivi connessi **fisicamente** tramite un **supporto comune (cavo in rame, fibra ottica o onde radio)**.\
<ins>_Le **PDU** prendono il nome di **frame**_</ins>.\
Per formare il **frame** oltre agli **indirizzi IP dell’origine e del destinatario**, le interfacce di rete NIC dispongono di una **sequenza alfanumerica cablata (di 48 bit)** detta **MAC (Media Access Control)**, informazione protocollare che viene aggiunta al **pacchetto (livello di rete)**.\

Fornisce tre funzioni fondamentali:
- **Data Framing**:  incapsula il pacchetto proveniente dallo strato superiore in un frame al quale aggiunge un **header (intestazione) e un tail (coda)**;
- **Media Access Control**: previene le collisioni tramite la tecnica di **multiplazione CSMA (Carrier Sense Multiple Access)**;
- **Controllare gli errori**: tramite **checksum**.

# Layer fisico
Converte il **frame** in **bits (sequenze di 1 e 0)** e successivamente in **segnali (elettrici, ottici, radio - etere)**.\
Durante il **passaggio** dei **dati** dell’_applicazione_ lungo lo **stack protocollare** per la _trasmissione_ sui **supporti di rete**, ciascun **livello** aggiunge diverse _**informazioni protocollari**_. Questo processo è noto come **incapsulamento**. Il processo _inverso_ invece, è noto come **deincapsulamento**.





