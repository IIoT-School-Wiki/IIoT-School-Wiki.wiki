**LoRa** è un protocollo basato sulla modulazione di frequenza a spettro espanso derivata dalla tecnologia di **Chirp Spread Spectrum (CSS)**, che compete con altre **reti wireless a bassa potenza (LPWAN)** come **IoT a banda stretta (NB IoT), LTE Cat M1, SigFox e Ingenu**.\
**LoRa** utilizza bande di radiofrequenza **sub-gigahertz** _libere_ come:
- 433 MHz;
- 868 MHz (Europa);
- 915 MHz (America).

Questa tecnologia consente trasmissione a lungo raggio a basso consumo energetico. <br>
Facendo riferimento al **modello ISO/OSI**, la **tecnologia LoRa** è presentata in due parti:
- Lo **strato fisico, LoRa**;
- **LoRaWAN (Long Range Wide Area Network)**.

## Livello Fisico di LoRa
Il livello fisico di LoRa è proprietario e, pertanto, non esiste una documentazione ufficiale disponibile gratuitamente, sebbene **Semtech** abbia fornito una panoramica della _modulazione **LoRa**_, della struttura del payload che i sensori inviano al gateway LoRa (per facilitarne la programmazione) e di molte altre specifiche pertinenti.\
Come specificato in precedenza, LoRa usufruisce di una _modulazione proprietaria_ derivata dalla **Chirp Spread Spectrum (CSS)**. Ciò consente a LoRa di compensare la velocità dei dati per la sensibilità con una larghezza di banda del canale fissa selezionando il parametro radio della **quantità di diffusione utilizzata (da 7 a 12)**.\
Inoltre, LoRa utilizza una **codifica Forward Error Correction (FEC)** per migliorare, in termini di resilienza, le **interferenze**, cioè quel determinato fenomeno di degradazione del segnale causato dalla presenza di _disturbi_ di altri sistemi di telecomunicazioni, i quali emettono una **energia elettromagnetica indesiderata** che viene captato dal sistema disturbato.\
L'elevata gamma di **LoRa** è caratterizzata da _link power budget_ di **collegamento wireless** <ins>estremamente elevati</ins>, da circa **155 dB a 170 dB**.

## LoRaWAN
**LoRa** definisce solo il livello fisico inferiore che permette la _comunicazione a lungo raggio_, non i livelli superiori. Mentre, **LoRaWAN** è uno dei numerosi protocolli di comunicazione e architettura sviluppati per la definizione degli strati superiori della rete.\
**LoRaWAN** è un _protocollo_ di livello **MAC (Media Access Control)** basato sulla modulazione **LoRa e non è necessariamente vincolato al Cloud** (sebbene quest’ultimo rappresenti una delle modalità di gestione più diffuse per la sua _scalabilità_), ma funge principalmente da protocollo di livello di rete per la gestione delle comunicazioni tra **gateway LPWAN (Low Power Wide Area Network)** e dispositivi _end-node_ come protocollo di routing, gestito da **LoRa Alliance**.\
**LoRaWAN utilizza una topologia a stella** è anche responsabile della:
- gestione delle frequenze di comunicazione;
- velocità dei dati;
- alimentazione per tutti i dispositivi.\
I dispositivi nella rete **LoRaWAN, come ad esempio i sensori,** sono _asincroni_ e trasmettono quando hanno i dati disponibili per l’invio (generalmente dopo 10 minuti, o quando viene premuto il tasto fisico di accensione/spegnimento).\
Un **sensore LoRaWAN** invia direttamente i dati via radio a **qualsiasi gateway compatibile** che si trovi nel raggio di copertura, seguendo tre fondamentali fasi:
1. **Trasmissione diretta via radiofrequenza (RF):** il sensore trasmette il _pacchetto di dati_ via _frequenze libere_ rientranti nella banda **ISM (Industrial, Scientific, Medical)**, ad esempio la EU868 in Europa. Qualsiasi gateway nel raggio di copertura che ascolti sulla stessa frequenza e utilizzi gli stessi parametri di configurazione (chiave di cifratura, canale), può riceverlo;
2. **Packet Forwarding, inoltro attraverso il gateway:** il gateway capta e riceve il segnale radio e agisce come un ponte detto _Packet Forwarder_. Il gateway non decodifica il **payload applicativo finale**, bensì lo _impacchetta_ **(incapsulamento)** e lo invia tramite **Internet (tramite Ethernet, WiFi o modulo cellular SIM)** ad un **Network Server**;
3. **Network Server**: è il componente che gestisce tutta la rete, verifica la sicurezza e decodifica i dati grezzi (detti payload). Molto spesso, i **gateway Milesight** forniscono un **Network Server integrato**, oppure il dispositivo può essere configurato per inoltrare i pacchetti a **server esterni (come ChirpStack, The Things Network, piattaforme Cloud prevalentemente proprietarie oppure broker MQTT)** tramite protocolli **MQTT o HTTP**.

## Caratteristiche di LoRa
- **Lungo raggio**: le reti **LoRaWAN** può fornire una copertura per più di **10 km** nelle aree rurali e di **2-5 km** negli ambienti urbani;
- **Bassa consumazione energetica**: i dispositivi possono operare dai 5 ai 10 e più anni su una singola batteria;
- **Comunicazione sicura**: crittografia End-to-end con AES;
- **Comunicazione bidirezionale**: Supporta messaggi downstream e upstream attraverso **frequenze di downlink e uplink**;
- **Fattore di diffusione**: è un parametro che bilancia la **portata di trasmissione con la velocità di trasmissione dei dati**: <ins>fattori di diffusione più elevati consentono di raggiungere distanze maggiori, ma trasmettono i dati più lentamente</ins>;\

**NOTA**: sebbene **LoRaWAN** sia progettato per una comunicazione a bassa velocità dati, le dimensioni del payload e la sua relativa velocità dipende dalle normative regionali e dal **fattore di diffusione**.
- **Dimensioni del payload**: 51 – 242 bytes per messaggio;
- **Velocità dati**: 0.3 – 50 kbps;
- **Messaggi giornalieri**: tipicamente dagli 1 ai 100 messaggi al giorno.

## Tipico schema di una rete LoRa
- **Dispositivi finali**: sensori o attuatori inviano _messaggi wireless_ modulati in **LoRa** ai **gateway** o ricevono _messaggi wireless_ dai **gateway**;
- **Gateway**: _dispositivi specializzati_ che ricevono messaggi dai **dispositivi finali** e li inoltrano al **server di rete**, nonché inoltrano messaggi dal **server di rete** ai **dispositivi finali**;
- **Network Software**: software in esecuzione su un server che gestisce l'intera rete. Denominato anche **LoRaWAN Network Server/LNS** o semplicemente _software di rete_;
- **Applicazione**: <ins>software in esecuzione su un server responsabile dell'elaborazione sicura dei dati dell'applicazione</ins>. È il **software finale** che utilizza i dati (esempio: **Node-RED**).

## Flusso di messaggistica
### Frequenze di Uplink
I messaggi che genera un dispositivo finale vengono inviati al **server** attraverso i **gateway** vengono chiamati _Uplink_. Ogni dispositivo finale comunica con i **gateway raggiungibili nelle vicinanze** ed ognuno di essi è connesso al **Network Server**.\
Le reti **LoRaWAN** usufruiscono un protocollo basato su **ALOHA**, in modo tale che i dispositivi finali non necessitino di associarsi ad uno specifico gateway:
- Il messaggio viaggia attraverso tutti i gateway nel raggio di azione;
- I messaggi vengono ricevuti dal **Network Server**:
    - Se il **Network Server** ha ricevuto molteplici copie dello stesso messaggio, mantiene una singola copia e scarta le altre, effettuando il processo di _**Message Deduplication**_;
- Il **Network Server** suddivide i dati relativi alle impostazioni di rete dai dati dell'applicazione (**sensore**) _crittografati_ separatamente e inoltra questi ultimi al server dell'applicazione;
- Il **server dell’applicazione** decifra i dati ricevuti e li rende disponibili all’utente attraverso delle opzioni.

### Frequenze di Downlink
I messaggi che genera il **server (che sia il Network Server o il server dell’applicazione)** e vengono inviati al dispositivo finale attraverso i gateway vengono chiamati _Downlink_.

## Sicurezza di LoRaWAN
Tutti i dati **LoRaWAN** vengono cifrati usando _chiavi simmetriche_. Tutti i dispositivi possiedono una o due **chiavi uniche associate** denominate _“root keys”_, in base alla versione di **LoRaWAN** che utilizzano.\
Successivamente, le _root keys_ vengono usate per derivare chiavi separate per i dati dell’**applicazione** e del **Network Software**.
- I dati dell’**applicazione** vengono cifrati usando una di queste chiavi derivate. Questa chiave è nota solo al **Server dell’Applicazione** e al **dispositivo finale**.
- I **dati relativi alle impostazioni di rete** sono cifrati usando chiavi differenti. Queste chiavi sono note solo al **Network Server** e al **dispositivo finale**.

## LoRa Alliance
**LoRa Alliance** è un'associazione creata nel 2015 per supportare il **protocollo LoRaWAN (rete a lungo raggio)** e garantire l'interoperabilità di tutti i prodotti e tecnologie **LoRaWAN**. È di tipo aperto, senza scopo di lucro e conta oltre _500 membri_.
