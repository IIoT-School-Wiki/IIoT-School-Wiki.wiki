# Auto Energy Saver
Lo scopo di questo progetto è quello di sfruttare un sensore Arduino per l'accensione/spegnimento remoto della presa e un sensore Indoor Milesight per rilevare la presenza di un soggetto all'interno della stanza.

## Materiale utilizzato
- Arduino UNO R3 (NO WiFi);
- 8x Jumper Maschi;
- Breadboard;
- Cavo seriale (Type-B maschio, Type-A maschio);
- Sensori Arduino:
  * Sensore di tracciamento ad infrarossi (KY-033);
  * Fotoresistor (KY-018).
- 1x Resistenze da 10kOhm;
- Raspberry Pi 2 Model B:
  * Ricevitore WiFi USB;
  * Case in plastica.
- Milesight Gateway LoRaWAN UG65;
- Sensori LoRa:
  * Sensore Indoor Ambience Monitoring AM319-HCHO.

## Specifiche Hardware
- **Laptop HP TPN-C125**
    - **OS**: Debian 13 Trixie
    - **CPU**: Intel Core i7-7500U
    - **Memory**: 16 GB RAM
    - **Storage**: HDD 1 TB
- **Raspberry Pi 2 Model B**
    - **OS**: Raspbian
    - **CPU**: 900MHz Arm Cortex-A7 quad-core processor (revision 1.1), 900MHz Arm Cortex-A53 quad-core 64-bit processor (revisions 1.2 and 1.3)
    - **Memory**: 1GB RAM
    - **Ethernet**: 100 Base
    - **USB**: 4 USB ports
    - **GPIO**: 40 GPIO pins
    - **HDMI**: Full HDMI port
    - **Audio**: Combined 3.5mm audio jack and composite video
    - **Camera**: Camera interface (CSI)
    - **Display**: Display interface (DSI)
    - **Micro SD**: Micro SD card slot
    - **Graphics**: VideoCore IV 3D graphics core
- **Milesight LoRaWAN Gateway**
    - **Model**: UG65-L04EU-868M-EA
    - **Region**: EU868
    - **Firmware Version**: 60.0.0.45
    - **Hardware Version**: V1.3
    - **CPU**: Quad-core 1.5 GHz, 64-bit ARM Cortex-A53
    - **Memory**: 512 MB DDR4 RAM
    - **Flash**: 8 GB eMMC

## Software e Hardware utilizzati
- **Network Software**: Network Server integrato nel gateway Milesight (mod. UG65 ver. 60.0.0.45)
- **Broker MQTT**: Raspberry Pi 2 Model B
- **Application**: Laptop HP TPN-C125 con sistema Docker, in esecuzione il container _Node-RED_

## Schema della rete LoRaWAN
![Schema della rete LoRaWAN](https://github.com/mrnightwatch1141/IIoT-School-Wiki/blob/main/projects/auto-energy-saver/res/imgs/Schema-della-rete.jpg)

## 1. Configurazione Arduino
![Circuito Arduino](https://github.com/mrnightwatch1141/IIoT-School-Wiki/blob/main/projects/auto-energy-saver/res/imgs/Circuito-Arduino.jpg)
Il circuito Arduino facsimile è stato realizzato anche nella rispettiva versione **Tinkercad**. <br>
![Circuito Tinkercad](https://github.com/mrnightwatch1141/IIoT-School-Wiki/blob/main/projects/auto-energy-saver/res/imgs/Tinkercad.png)

Caricare attraverso **Arduino IDE** il [codice](https://github.com/mrnightwatch1141/IIoT-School-Wiki/blob/main/projects/auto-energy-saver/auto-energy-saver.ino):
```cpp
/*
Angelo De Florio
IIoT School Wiki

==== auto-energy-saver.ino ====
Programma principale per l'Arduino UNO R3 (NO WiFi):
Il prototipo Arduino monta 2 componenti su di una Breadboard:
- Sensore di tracciamento ad infrarossi (KY-033):
  Traccerà il movimento ravvicinato, segnalerà la presenza
  con l'accensione del LED integrato ed invierà l'INPUT;
- Fotoresistor (KY-018):
  Rileva il livello di luminosità nella stanza.
*/

// Costanti componenti
// IR Tracker
const byte TRACKING_PIN       = 8;
// Fotoresistor
const byte PHOTORESISTOR_PIN  = A0;

/*
Costante delay:
per evitare un sovraccarico generale
a causa dell'immediatezza della misurazione
*/
const unsigned long INTERVALLO_INVIO  = 250; // ms

/*
Variabile globale per l'ultimo invio delle misurazioni:
memorizza i millisecondi trascorsi tra un invio e l'altro.
*/
unsigned long ultimoInvio = 0;

/*
setup()
Funzione che esegure una sola volta del codice.
Inizializzazione dei componenti.
*/
void setup() {
  // Inizializzazione Seriale e componenti
  Serial.begin(9600);
  /*
  Inizializzazione IR Tracker con INPUT_PULLUP:
  INPUT_PULLUP --> internamente, connette un resistore tra il PIN
                   e i 5V mantenendo il PIN a 5V finchè non viene
                   rilevato un valore che lo colleghi a MASSA.
                   Senza di esso, il PIN "fluttuerebbe" agendo come
                   un'antenna che capta tutti i segnali nelle vicinanze
                   restituendo misurazioni errate.
  */
  pinMode(TRACKING_PIN, INPUT_PULLUP);
  // Inizializzazione LED integrato nell'IR Tracker
  pinMode(LED_BUILTIN, OUTPUT);
  digitalWrite(LED_BUILTIN, LOW);

  // Inizializzazione Fotoresistor
  pinMode(PHOTORESISTOR_PIN, INPUT);
}

/*
loop()
Funzione che ripete continuamente una serie di istruzioni.
Rimane sempre in ascolto per eventuali input provenienti
dall'IR Tracker o dal Fotoresistor.
*/
void loop() {
  // put your main code here, to run repeatedly:

  // Dichiarazione variabili
  int valoreLuce, trackingState, ostacolo;
  // Millisecondi attuali
  unsigned long now = millis();

  // Se è trascorso abbastanza tempo
  if (now - ultimoInvio >= INTERVALLO_INVIO) {
    // Registra i millisecondi attuali
    ultimoInvio = now;

    // Leggi il valore della luce
    valoreLuce = analogRead(PHOTORESISTOR_PIN);

    // Leggi lo stato dell'IR Tracker
    trackingState = digitalRead(TRACKING_PIN);
    // Se il sensore restituisce LOW...
    if (trackingState == LOW) {
      // Ha rilevato l'ostacolo, quindi l'oggetto vicino
      ostacolo = 1;
    } else {
      // Altrimenti la strada del sensore è libera (HIGH)
      ostacolo = 0;
    }

    // Invio di un JSON via seriale con i valori misurati
    Serial.print("{\"motion\":"); // motion: 1 o 0
    Serial.print(ostacolo);
    Serial.print(",\"light\":"); // light: valore della luce 
    Serial.print(valoreLuce);
    Serial.println("}");
  }
}
```

## 2. Configurazione Gateway
### Network Server
Per garantire l'inoltro dei pacchetti al **broker MQTT** e la decodifica del **dati Raw, grezzi (i payload)**, è necessario configurare il **Network Server** integrato nel gateway, creando una applicazione all'interno del **Network Server** e aggiungendo il **dispositivo LoRaWAN (sensore)**:
- Accedere tramite browser web all'indirizzo IPv4 del **LoRaWAN Default Gateway**;
- Recarsi nel pannello laterale _Network Server_, come mostrato in figura: <br>
<img width="820" height="450" alt="Milesight Homepage" src="https://github.com/mrnightwatch1141/IIoT-School-Wiki/blob/main/projects/smart-tank/res/imgs/Milesight-Home.png"/> <br>
- Cliccare sulla scheda _Applications_: <br>
<img width="820" height="450" alt="Milesight Homepage" src="https://github.com/mrnightwatch1141/IIoT-School-Wiki/blob/main/projects/smart-tank/res/imgs/Milesight-Home1.png"/> <br>
### Application
- Aggiungere una applicazione: <br>
<img width="1718" height="637" alt="Milesight Homepage" src="https://github.com/mrnightwatch1141/IIoT-School-Wiki/blob/main/projects/smart-tank/res/imgs/Milesight-Home2.png"/> <br>
- Riempire i campi con i seguenti parametri di configurazione: <br>
<img width="632" height="195" alt="Milesight Homepage" src="https://github.com/mrnightwatch1141/IIoT-School-Wiki/blob/main/projects/auto-energy-saver/res/imgs/Milesight-Home.png"/> <br>
- Infine, aggiungere un **broker MQTT** sotto _Data Transmission_: <br>
<img width="592" height="550" alt="Milesight Homepage" src="https://github.com/mrnightwatch1141/IIoT-School-Wiki/blob/main/projects/auto-energy-saver/res/imgs/Milesight-Home3.png"/> <br>
- In questo progetto verranno sfruttati i messaggi di **Uplink** e **Downlink** di _due_ sensori. Perciò conviene impostare una variabile di ambiente sui percorsi gerarchici del **Topic** che associa il proprio **devEUI univoco** al sensore: <br>
**NOTA**: _poichè si tratta di un comando di **accensione/spegnimento** della presa smart è opportuno impostare il **QoS a 2**. Per ulteriori informazioni consultare la [sezione 7](https://github.com/mrnightwatch1141/IIoT-School-Wiki/wiki/7.-Il-protocollo-MQTT#livelli-di-qos) rigurdante il **protocollo MQTT**_ <br>
<img width="1225" height="627" alt="Milesight Homepage" src="https://github.com/mrnightwatch1141/IIoT-School-Wiki/blob/main/projects/auto-energy-saver/res/imgs/Milesight-Home1.png"/> <br>
- Per aggiungere il sensore spostarsi sulla scheda _Device_:<br>
<img width="1918" height="228" alt="Milesight Homepage" src="https://github.com/mrnightwatch1141/IIoT-School-Wiki/blob/main/projects/smart-tank/res/imgs/Milesight-Home6.png"/> <br>
- Aggiungere il dispositivo:<br>
<img width="860" height="450" alt="Milesight Homepage" src="https://github.com/mrnightwatch1141/IIoT-School-Wiki/blob/main/projects/smart-tank/res/imgs/Milesight-Home7.png"/> <br>
- Inserire i seguenti parametri di configurazione:<br>
**NOTA**: selezionare l'applicazione appena creata ed il **codec del rispettivo modello**
<img width="741" height="726" alt="Milesight Homepage" src="https://github.com/mrnightwatch1141/IIoT-School-Wiki/blob/main/projects/auto-energy-saver/res/imgs/Milesight-Home2.png"/> <br>

## 3. Configurazione sensore
Generalmente i **sensori LoRaWAN** sono dotati di un **tag NFC** e, solo su alcuni modelli, anche una porta **USB-C** per la configurazione iniziale, spegnere/accendere il dispositivo o visualizzare le relative informazioni. \
- Sul sensore, svitare la vite sul pannello posteriore e sfilarlo delicatamente: <br>
<img width="660" height="850" alt="Sensore" src="https://github.com/mrnightwatch1141/IIoT-School-Wiki/blob/main/projects/auto-energy-saver/res/imgs/Sensore.jpg"/> <br>
- Inserire il cavo USB-C nella porta sul lato destro del compartimento batterie facendo passare il cavo per condotto del lato sinistro. <br>
<img width="660" height="850" alt="Sensore" src="https://github.com/mrnightwatch1141/IIoT-School-Wiki/blob/main/projects/auto-energy-saver/res/imgs/Sensore1.jpg"/> <br>
- Richiudere il pannello serrando a fondo la vite. 
- Inserire il il cavo USB-A alla porta dell'alimentatore in dotazione: \
<img width="297" height="434" alt="Sensore" src="https://github.com/user-attachments/assets/6257be2d-42b6-4b65-94f1-7ac61dea4274" /> <br>
- Se necessario, premere il tasto di accensione posto sul lato superiore del sensore: \
<img width="515" height="924" alt="Sensore" src="https://github.com/user-attachments/assets/2ab811da-824b-46c0-b91b-d9e52fd83458" /> <br>
- Dopo l'accensione il **sensore** invierà il primo payload al gateway segnalando la corretta attivazione: <br>
<img width="1264" height="329" alt="Milesight Homepage" src="https://github.com/user-attachments/assets/eb7a5c9e-7441-46dd-9257-b50cb1445139" /> <br>

## 4. Configurazione Docker
L'**Application Server** è stato creato servendosi di un laptop con una installazione del sistema operativo **Debian 13 Trixe GNU/Linux**, in modo tale da centralizzare l'infrastruttura su _un solo_ **container [Docker](https://github.com/mrnightwatch1141/IIoT-School-Wiki/wiki/5.-Docker) virtuale**. \
Aprire il terminale sulla macchina Linux e creare il file [docker-compose.yml](https://github.com/mrnightwatch1141/IIoT-School-Wiki/blob/main/projects/auto-energy-saver/res/docker/auto-energy-saver/docker-compose.yml) con il comando **nano**, l'editor di testo CLI di Linux più diffuso, quindi eseguire:
```bash
nano docker-compose.yml
```
Il file **yaml** è strutturato come segue:
```yaml
services:
  nodered:
    image: nodered/node-red:latest
    container_name: node-red
    restart: always
    privileged: true
    ports:
      - "1880:1880"
    volumes:
      - ./node-red-data:/data
    devices:
      - "/dev/ttyACM0:/dev/ttyACM0" # Arduino
```
Una volta terminata la creazione e modifica del file, uscire dall'editor salvando le modifiche premendo la combinazione di tasti **CTRL + X**, poi il tasto **Y** e infine **INVIO**.\
### Schema delle porte
- **Broker MQTT** : http://[IP_LOCALE_DEL_PI2]:1883
- **Node-RED**    : http://[IP_LOCALE_DELL_APPLICATION_SERVER]:1880
Per accertarsi dell'IPv4 del **broker MQTT/Application**, eseguire il comando tramite **SSH**:
```bash
$ ip a
```
oppure 
```bash
$ ifconfig
```
Per verificare i vari indirizzi IPv4 della subnet Docker, eseguire il comando tramite terminale o **SSH** nella stessa cartella del **docker-compose.yml**:
```bash
$ docker inspect smart-tank_default
```
Per evitare problemi di permessi all'accesso USB - Seriale dell'Arduino, digitare sul terminale o **SSH** dell'**Application**:
```bash
$ sudo chmod 666 /dev/ttyACM0
```
Per avviare i container:
```bash
$ sudo docker compose up -d
```
**NOTA**: _il primo avvio potrebbe richiedere un po' di tempo per il download (pulling) dell'immagine._ <br>

## 5. Configurazione Node-RED
![Flusso Node-RED](https://github.com/mrnightwatch1141/IIoT-School-Wiki/blob/main/projects/auto-energy-saver/res/imgs/Flow-Node-RED.png)
Prima di procedere nella spiegazione del flusso e per garantire la ripetibilità, è necessario installare dei nodi specifici.\
Recarsi nel **menù ad hamburger in alto a sinistra > Manage palette > Install**, cercare ed installare i seguenti nodi:\
<img width="846" height="717" alt="image" src="https://github.com/user-attachments/assets/302e9b08-0d9d-45cc-a8f1-63f0a2425963" /> <br>
Il flusso Node-RED è stato organizzato in _quattro_ parti:
1. **Spegnimento remoto Smart Socket con sensore montato su Arduino**:
<img width="961" height="132" alt="image" src="https://github.com/user-attachments/assets/1dff795e-ceda-4278-892f-9c33dfa767b6" /> <br>
- Questo circuito Arduino è dotato di _due_ sensori:
    - Il **modulo line tracking sensor module KY-033**, utilizza una **luce infrarossi** per rilevare se una superficie è **riflettente (bianco)** o **opaca (nera)**. Perciò questo sensore è utilizzabile anche come un pulsante;
    - Il **modulo fotoresistor KY-018**, noto anche come **LDR (Light-Dependent Resistor)** misura l'intensità della luce ambientale in base alla collocazione del circuito Arduino.
- I valori misurati (_motion_ e _light_) vengono inviati tramite seriale all'**Application** a cui è collegato in formato **JSON**;
- Il nodo _json node_ denominato _"JSON Parser"_ interpreta il JSON e lo invia al nodo _"function"_;
- Il nodo _"function"_ contiene la funzione **JavaScript** _"remote_power"_ che sfrutta il metodo **parse** della classe **JSON** per recuperare i campi _motion_ e _light_ ricevuti come riportato nel [codice](https://github.com/mrnightwatch1141/IIoT-School-Wiki/blob/main/projects/auto-energy-saver/res/sources/remote_power.js) qui sotto esposto:
```javascript
/*
Angelo De Florio
remote_power.js

Funzione che serve per accendere/spegnere
la Smart Socket da remoto, tramite interfaccia
seriale
*/
// Costanti
const motion  = Number(JSON.parse(msg.payload.motion));
const light   = Number(JSON.parse(msg.payload.light));
/*
Cooldown in millisecondi:
L'implementazione del cooldown è fondamentale per
assicurarsi che la Smart Socket non riceva
comandi di accensione/spegnimento ripetutamente
*/
const COOLDOWN = 5000; // 5 secondi

// Stato precedente del sensore
const previousMotion = context.get("previousMotion") || 0;

// Istante dell'ultimo comando
const lastAction = context.get("lastAction") || 0;
const now = Date.now();

/*
Funzione createDownlink(hex):
Funzionamento:
    Permette di creare un payload Downlink
    in JSON per inviare determinati
    comandi come l'accensione e lo spegnimento

Parametri:
    - hex:   valore esadecimale del payload
    - topic: specifica l'argomento MQTT su cui pubblicare il messaggio
*/
function createDownlink(hex, topic) {
    let out = {};
    out.topic = topic;
    out.payload = {
        "confirmed": false,
        "fPort": 85,
        "data": Buffer.from(hex, "hex").toString("base64")
    };
    return out;
}

// Rilevamento automatico ambiente in base ai lumens
if (light < 150 && light > 100) {
    node.status(
        {
            fill:"brown",
            shape:"ring",
            text:"Stanza: soggiorno " + light + " lumens"
        }
    );
} else if (light < 300 && light > 200) {
    node.status(
        {
            fill:"blue",
            shape:"ring",
            text: "Stanza: bagno " + light + " lumens"
        }
    );
} else {
    node.status(
        {
            fill:"red",
            shape:"ring",
            text: "Stanza: non definita " + light + " lumens"
        }
    )
}

/*
Memorizza lo stato attuale del sensore memorizzando il contesto.
Il contesto in Node-RED serve a memorizzare dati e condividere
informazioni tra i nodi al di fuori del normale flusso dei messaggi
*/
context.set("previousMotion", motion);

// Esegui il comando solo sul passaggio 0 -> 1
const newMotionEvent = (motion === 1 && previousMotion === 0);

if (!newMotionEvent) {
    return null;
}

// Controllo cooldown
if (now - lastAction < COOLDOWN) {
    node.warn("Comando ignorato: cooldown attivo");
    return null;
}

// Memorizza il momento dell'azione
context.set("lastAction", now);

// Variabile che riceve lo stato globale della presa
let socketState = global.get("socketState") || 0;
let downlinkHex;

if (socketState !== 1) {
    downlinkHex = "080100ff";
    node.warn("Accensione remota della presa...");
    global.set("socketState", 1);
} else {
    downlinkHex = "080000ff";
    node.warn("Spegnimento remoto della presa...");
    global.set("socketState", 0);
}

// Creazione del payload downlink
return createDownlink(
    downlinkHex,
    "energysaver/downlink/24e124148c400670"
);
```
- L'uscita di questo nodo _"function"_ porta al nodo _"mqtt out"_ con topic **energysaver/downlink/[devEUI della Smart Socket]**. <br>
<img width="794" height="719" alt="image" src="https://github.com/user-attachments/assets/b9e147eb-d0aa-4d9c-8a95-dddbf2a45afe" /> <br>
<img width="632" height="538" alt="image" src="https://github.com/user-attachments/assets/6432e82f-cfe0-4b95-9406-fc7cc8b026c4" /> <br>
**NOTA**: _<ins>poichè si tratta di un comando di **accensione/spegnimento** della presa smart è opportuno impostare il **QoS a 2**. Per ulteriori informazioni consultare la [sezione 7](https://github.com/mrnightwatch1141/IIoT-School-Wiki/wiki/7.-Il-protocollo-MQTT#livelli-di-qos) rigurdante il **protocollo MQTT**</ins>_ <br>

2. **Rilevemento del movimento con l'Indoor Ambience Monitor Sensor AM319-HCHO**
<img width="1192" height="143" alt="image" src="https://github.com/user-attachments/assets/1d2a5adb-ebfd-478a-b3b2-3681a5ee07b6" /> <br>
- Il sensore **Indoor AM319** trasmette dei dati grezzi (**Raw**) che il gateway capta, decodifica con un decoder in JavaScript apposito per il modello del sensore ed invia il JSON ottenuto come **messaggio Uplink** al broker MQTT che lo inoltra all'**Application (Node-RED)**;
- In questa parte del flusso il nodo _"function"_ è denominato _"indoor_motion_parser"_ ed interpreta i campi JSON **pir** e **light_level** generati dalla presa. In base al valore (1 = luce/movimento presente o 0 = luce/movimento assente) di questi due campi numerici si eseguono delle istruzioni come mostrato nel [codice](https://github.com/mrnightwatch1141/IIoT-School-Wiki/blob/main/projects/auto-energy-saver/res/sources/indoor_motion_parser.js):
```javascript
/*
Angelo De Florio
indoor_motion_parser.js

Rileva la presenza/assenza di
movimento e luce (NON l'intensità)
*/
// Costanti
const timeout = 0.1; // minuti
const motion  = Number(JSON.parse(msg.payload).pir);
const light   = Number(JSON.parse(msg.payload).light_level);
node.warn(motion);

/*
Funzione createDownlink(hex):
Funzionamento:
    Permette di creare un payload Downlink
    in JSON per inviare determinati
    comandi come l'accensione e lo spegnimento

Parametri:
    - hex: valore esadecimale del payload
*/
function createDownlink(hex) {
    let out = {};
    out.topic = "energysaver/downlink/24e124148c400670";
    out.payload = {
        "confirmed": false,
        "fPort": 85,
        "data": Buffer.from(hex, "hex").toString("base64")
    };
    return out;
}

// Variabile globale Node-RED per memorizzare l'ultimo movimento
let lastMotion = global.get("lastMotion") || Date.now();
// Variabile che contiene il valore esadecimale del payload
let downlinkHex;
/*
Se la persona è presente
o la luce è accesa...
*/
if (motion === 1 || light === 1) {
    // ...allora procedo a verificare lo stato della presa
    // Valore esadecimale di accensione
    downlinkHex = "080100ff"; 
    // Movimento attuale
    global.set("lastMotion", Date.now());
    
    // Invio lo stato del nodo a Node-RED
    node.status({
        fill: "green",
        shape: "ring",
        text: "Rilevato movimeto! Presa: " + (global.get("socketState") === 1 ? "ON" : "OFF")
    });

    // Se la presa è spenta...
    if (global.get("socketState") !== 1) {
        // ...effettuo l'accensione
        node.warn("Accensione...");
        // aggiorno lo stato globale della presa
        global.set("socketState", 1);
        // chiamo la funzione per creare il payload JSON
        return createDownlink(downlinkHex);
    }

    // Esco dalla funzione
    return null;
}
// ...altrimenti
// calcolo il tempo trascorso in minuti
let elapsed = (Date.now() - lastMotion) / 60000;
// Aggiorno lo stato del nodo in Node-RED segnalando l'assenza
node.status({
    fill: "yellow",
    shape: "ring",
    text: "Assente da " + elapsed.toFixed(3) + " minuti. Presa: " + (global.get("socketState") === 1 ? "ON" : "OFF")
});

// Se il tempo è scaduto e la presa è accesa...
if (elapsed >= timeout && global.get("socketState") !== 0) {
    // ...allora effettuo lo spegnimento
    node.warn("Tempo scaduto! Spegnimento presa in corso...");

    // valore esadecimale di accensione
    downlinkHex = "080000ff";
    // aggiorno lo stato globale della presa
    global.set("socketState", 0);
    // chiamo la funzione per creare il payload JSON
    return createDownlink(downlinkHex);
}

// Esco dalla funzione
return null;
```
- Anche in questo caso, il nodo _"function"_ porta al nodo _"mqtt out"_ con topic **energysaver/downlink/[devEUI della Smart Socket]**.

3. **Rilevamento dello stato della presa**
<img width="781" height="149" alt="image" src="https://github.com/user-attachments/assets/5bcef937-6c3f-43e7-a146-9da2fb001ca5" /> <br>
La Smart Socket invia periodicamente un payload che ne indica lo stato di alimentazione. Lo stato viene memorizzato in una **variabile globale del flusso**:
```javascript
/*
Angelo De Florio
status_parser.js

Interpreta lo stato della presa ricevendo
un payload periodico dal Network Server
tramite broker MQTT
*/
let payload;

// Provo ad effettuare il parsing del payload
try {
    payload = JSON.parse(msg.payload);
} catch (err) {
    node.error("Payload JSON non valido", msg);
return null;

}

/*
Aggiorno lo stato della presa con
una variabile globale del flusso
Node-RED
*/
let state = Number(payload.socket_status);
node.warn("Stato presa: " + state);
if (state === 1 || state === 0) {
    global.set("socketState", state);
}
return null;
```

4. **Test payload accensione/spegnimento Smart Socket**
<img width="728" height="220" alt="image" src="https://github.com/user-attachments/assets/8b7cf164-1c7d-4e6b-ba0c-005a8a4238cd" /> <br>
Due semplici nodi _"inject"_ che inviano un valore _true_ o _false_ per accendere o spegnere la presa. Il codice JavaScript è il seguente:
```javascript
/*
Angelo De Florio
socket_power.js
*/
let out;
if (msg.payload) {
    out = {};
    out.topic = "energysaver/downlink/24e124148c400670";
    out.payload = {
        "confirmed" : false,
        "fPort"     : 85,
        "data"      : Buffer.from("080100ff", "hex").toString("base64")
    };
    return out;
}

out = {};
out.topic = "energysaver/downlink/24e124148c400670";
out.payload = {
    "confirmed" : false,
    "fPort"     : 85,
    "data"      : Buffer.from("080000ff", "hex").toString("base64")
};
return out;
```

# Risultato finale