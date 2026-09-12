# Introduzione: i concetti fondamentali
L’**Industrial IoT (IIoT)** rappresenta _l’applicazione delle tecnologie IoT_ nei contesti industriali, abilitando il monitoraggio e l’ottimizzazione di processi produttivi, asset e infrastrutture.\
L’**Internet of Things (IoT)** consiste nella connessione a **Internet** di milioni di sensori e dispositivi intelligenti, i quali raccolgono e condividono dati destinati all’analisi di aziende e organizzazioni (aziende, città, governi, ospedali e individui).\
Più tecnicamente, per **Industrial IoT** ci si riferisce all’applicazione di tecnologie di connettività e sensori in ambito industriale, con l’obiettivo di raccogliere dati in tempo reale, monitorare le prestazioni, ottimizzare i processi e consentire una maggiore automazione e controllo dei processi di produzione e logistica.\
Mentre l’**IIoT** è specificatamente rivolto al settore industriale, l’**IoT** riguarda anche tutti i dispositivi connessi utilizzati nel contesto quotidiano, come i dispositivi della **Smart Home, Smart Metering, Smart City e la Smart Mobility**.\
Un **sensore** è un dispositivo che rileva cambiamenti o proprietà fisiche, chimiche o biologiche nell’ambiente circostante e li converte in un segnale comprensibile, di solito di tipo elettrico. Alcuni esempi di sensori smart connessi sono: campanelli, porte da garage, termostati, dispositivi indossabili, semafori, parcheggi e molti altri.\
Un **sensore** deve essere collegato a una rete in modo che i dati raccolti possano essere archiviati e condivisi. Ciò richiede una connessione **Ethernet cablata** o una connessione **Wireless** a un _controller_. Sebbene sia possibile impiegare l’**Ethernet** o il **Wireless**, sono più praticabili alternative a basso consumo come **Bluetooth LE, Zigbee o LoRa**.\
I **controller** sono i componenti responsabili della raccolta dei dati dai sensori e devono garantire la connettività di rete o di Internet. Essi possono avere la possibilità di prendere decisioni immediate oppure inviare dati a un computer più potente per le analisi. Tale computer può trovarsi nella stessa **LAN** del **controller** o può essere accessibile soltanto tramite connessione Internet.\
I **sensori** spesso lavorano insieme ad un altro dispositivo chiamato **attuatore**. Gli attuatori prendono in input un segnale elettrico e lo trasformano in una azione fisica.

# Big Data
> _“I Big Data rappresentano una raccolta di dati così estesa in termini di volume, velocità e varietà da richiedere tecnologie e metodi analitici specifici per l’estrazione di valore”_ ⁓ **Dan Ariely**

La definizione riportata in alto consente di mettere in luce le quattro componenti fondamentali del concetto di Big Data, ovvero:
- **Informazione**: In quanto per Big Data si intende un numero (inesatto) che indica una notevole quantità di dati, organizzati allo scopo di estrarne il contenuto informativo;
- **Tecnologia**: data l’esigenza di dotarsi di strumenti tecnologici specifici per l’utilizzo di questi dati;
- **Metodi**: visto il bisogno di usare metodologie analitiche particolari, spesso non tradizionali, per la loro analisi;
- **Impatto**: i Big Data impattano, attraverso prodotti e servizi, sulla vita dell’essere umano e sul suo modo di lavorare, creando (o proponendosi di creare) del valore.\
![Modello ITMI](https://github.com/mrnightwatch1141/IIoT-School-Wiki/blob/main/gfx/imgs/modello-itmi.jpg)

Le **tre caratteristiche** fondamentali dei **Big Data** possono essere riassunte con le 3V:
- **Volume**: si dispone di una grande quantità di dati che richiede spazio di archiviazione sempre crescente;
- **Velocità**: possiedono una quantità di dati che sta incrementando ad una velocità sempre maggiore;
- **Varietà**: si hanno dati che vengono generati in diversi formati.

# L'archivio dei Big Data
Generalmente, i **Big Data** vengono generati su più **server**, solitamente ospitati all’interno dei **Data Center**. Per la _sicurezza, accessibilità e ridondanza_, i dati vengono solitamente distribuiti e/o replicati su molteplici server in molti _Data Center_ tutti diversi tra loro, adottando il **Cluster Computing**. Un **Cluster di calcolo (o di computer)** è un insieme di computer indipendenti (chiamati “nodi”) connessi tramite una rete che lavorano insieme, attraverso **macchine omogenee e vicine tra loro**, per apparire come unico sistema centralizzato.\
![Grid Computing vs Grid Computing](https://github.com/mrnightwatch1141/IIoT-School-Wiki/blob/main/gfx/imgs/cluster-vs-grid-computing.png)

Il **Grid Computing** è un modello di calcolo distribuito che collega **macchine eterogenee (computer e un server) geograficamente distanti tra loro**, facendoli funzionare come un unico grande supercomputer virtuale e per condividere risorse inutilizzate.

# Edge Computing
Architettura o modello di calcolo in cui l’**elaborazione** e l’**archiviazione** dei dati avvengono il più vicino possibile al luogo in cui vengono generati, anziché essere inviati a un **server centralizzato** o al **Cloud**. Il modello sfrutta i **client** o i dispositivi degli utenti finali ai _“margini”_ della rete per eseguire una parte essenziale della pre-elaborazione e dello storage richiesto. Per **pre-elaborazione (o preprocessing)** si intende l’insieme delle operazioni preliminari eseguite su dati grezzi, codice sorgente o immagine (es. **Raw, Bytes**) per pulirli, standardizzarli e adattarli alle fasi successive come l’analisi o, nel caso della programmazione, la compilazione.\
In particolare, i dati di un **sensore** possono essere pre-elaborati _“più vicino”_ al luogo in cui sono stati raccolti. Le informazioni ottenute da tale analisi pre-elaborata possono essere riportate nei sistemi aziendali per modificare i processi, se necessario.\
Poiché i dati rilevati dal sensore vengono pre-elaborati dai dispositivi finali all’interno dei sistemi aziendali, la comunicazione tra **server** e **client** è notevolmente più veloce, richiedendo meno **larghezza di banda** rispetto all’invio di dati grezzi al **Cloud**.

# Cloud
Il **Cloud (o letteralmente “nuvola”)** è una raccolta di **Data Center** o gruppi di **server** connessi. Nel linguaggio tecnologico, è un sistema che permette di archiviare ed elaborare dati o usare programmi tramite **Internet (solitamente tramite un’interfaccia web accessibile via browser)**, sfruttando server remoti anziché la memoria locale del proprio dispositivo (in poche parole, <ins>il computer di un altro</ins>).

# L'Open Source ed il Free Software
> _“A me e un altro gruppetto non piacque quando all’MIT furono inserite le password in una delle macchine… volli tentare una specie di azione informatica sovversiva… scoprii come decifrare le password e fui in grado di individuare ciò che ogni persona doveva digitare per entrare nel sistema operativo. Allora, inviai messaggi dicendo: ‘Salve! So che hai scelto la password Pippo, cosa ne dici di fare come me e digitare solo ENTER come password, è molto più breve e facile da scrivere…’. Implicitamente con questo messaggio dicevo loro che la sicurezza era solo una buffonata!”_ ⁓ **Richard Stallman**

L’**Open Source** è un software il cui codice sorgente è pubblico o accessibile a chiunque in modo completamente gratuito. I termini **Free Software (software libero) e Open Source (sorgente libera)** indicano quasi sempre lo stesso identico programma o codice, ma entrambi si basano su due concetti filosofici e punti di vista differenti.
- **Free Software**: si concentra più sugli aspetti _etici, morali e sociali_. Sottolinea il diritto dell’utente di controllare il software, studiarlo, modificarlo e condividerlo. Nasce negli anni ottanta grazie a _Richard Stallman_ e alla **Free Software Foundation (FSF)**. Il **Copyleft** è la tecnica legale generica per rendere un programma libero ed imporre che tutte le modifiche e versioni estese del programma siano anch’esse **software libero**.\
![Copyleft](https://github.com/mrnightwatch1141/IIoT-School-Wiki/blob/main/gfx/imgs/copyleft.webp)

L’idea **Copyleft (o permesso d’autore)** è quello del _“Copyright al contrario”_ consentendo la libera distribuzione di una moltitudine tipologie di opere che spaziano dal software fino alle opere letterarie, dai video alle opere musicali, dalle banche dati alle fotografie;
- **Open Source**: si concentra su aspetti tecnici e pragmatici. Pone l’enfasi sulla metodologia di sviluppo aperta, ovvero sul fatto che il codice sorgente sia accessibile a tutti per collaborare, migliorarlo e distribuirlo. Nasce alla fine degli anni novanta con l’**Open Source Initiative (OSI)**.

# Cloud Computing and Software Freedom
Il movimento **Free Software** vede il **Cloud Computing** tradizionale con una profonda _preoccupazione etica_, considerando i server proprietari remoti come una minaccia alla libertà dell’utente.\
Pionieri come **Richard Stallman** hanno sostenuto che qualcuno usando il web server di qualcun’altro possa lasciare gli utenti completamente indifesi e privati del controllo sui propri dati.\
Infatti, maggior parte dei fornitori **Cloud** usano e modificano il proprio software internamente, ma poiché non distribuiscono i file binari agli utenti, aggirano le clausole di distribuzione **Copyleft** come la **GNU GPL (GNU Public License)**, il che significa che le modifiche raramente vengono restituite alla comunità.\
Per questo la **GNU Affero General Public License** o **GNU AGPL** è una licenza di software libero e **Copyleft** pensata per risolvere questa falla **ASP loophole**.\
![AGPL](https://github.com/mrnightwatch1141/IIoT-School-Wiki/blob/main/gfx/imgs/AGPL.webp)

La **GNU AGPL** è simile alla **GNU GPL versione 3**, eccetto per il fatto che ha una sezione aggiuntiva _(nr. 13)_ per quanto riguarda la rete di calcolatori. Questa sezione richiede che il codice sorgente, se modificato, sia reso disponibile a chiunque utilizzi il prodotto sulla rete.
Infine, il codice sarà solo quello coperto da **AGPL**, ma anche tutti i moduli e librerie da esso utilizzate, escluse quelle di sistema. Come quasi tutte le _licenze_, la **AGPL** proibisce la rimozione della stessa licenza.

# Unix
Unix è uno storico _sistema operativo_ **multiutente e multitasking**, originariamente sviluppato in linguaggio di programmazione **C** alla fine degli anni ’60 dai laboratori _Bell di AT&T_ da **Ken Thompson e Dennis Ritchie**. **Unix** è nato come la evoluzione del sistema **Multics (Multiplexed Information and Computing Service)**, uno dei primi sistemi operativi a _condivisione di tempo_.

# GNU ("GNU's Not Unix!")
**GNU** è una ampia collezione di software libero che può essere sfruttato come _sistema operativo_ o come parti per altri _sistemi operativi_.\
_**“GNU’s Not Unix!”**_ è un _acronimo ricorsivo_ e sta ad indicare che la progettazione di **GNU** è _simil-Unix_, ma differisce da **Unix** essendo software libero e privo di codice **Unix**.\
![GNU Debian](https://github.com/mrnightwatch1141/IIoT-School-Wiki/blob/main/gfx/imgs/GNU_Debian.png)

Prima degli anni ’80 esisteva una pratica molto diffusa di diffondere e condividere codice in modi molto simili al software libero moderno dove i partecipanti (spesso chiamati anche _“contributors”_) sono liberi di condividere copie del software.\
**Richard Stallman** faceva parte di un gruppo di sviluppatori ai laboratori dell’Intelligenza Artificiale del **MIT (MIT Artificial Intelligence Laboratory)** che lavorava all’**Incompatible Timesharing System**, un sistema operativo sviluppato a tutti gli effetti come un odierno software libero.\
Secondo **Stallman** ciò che lo ha spinto a sviluppare il Progetto **GNU** era stata una esperienza precedente con _Xerox_ che si rifiutava di fornire di fornire l’accesso al codice sorgente di una stampante laser al laboratorio **MIT**. Con la consapevolezza che la pratica di diffondere software in modo gratuito alla community stava per giungere al termine e con la sempre crescente prevalenza del software proprietario, **Richard Stallman** si rifiutò di adattarsi al software proprietario e quindi decise di iniziare lo sviluppo di un nuovo _sistema operativo libero_ **(GNU)** e di riportare alla luce la condivisione del software con la community.\
![GNU](https://github.com/mrnightwatch1141/IIoT-School-Wiki/blob/main/gfx/imgs/GNU.webp(

# Linux
Linux è una vera propria grande famiglia di sistemi operativi liberi ed open source simil-Unix basata sul kernel Linux, la cui prima pubblicazione risale al 17 Settembre 1991 da Linus Torvalds.\
Molti membri di questa grande famiglia sono tipicamente forniti come distribuzioni (o distro), i quali includono software di sistema e librerie sviluppate da terze parti come GNU, Red Hat e X.Org, per poter creare molteplici sistemi operativi.\
Tuttavia, non tutti i sistemi operativi basati su Linux sono considerati distro, Android ne è un esempio. \
Inizialmente, Linux fu progettato come clone di Unix e distribuito sotto la licenza GPL Copyleft.\
![Tux, la mascotte di Linux](https://github.com/mrnightwatch1141/IIoT-School-Wiki/blob/main/gfx/imgs/Tux.webp)

