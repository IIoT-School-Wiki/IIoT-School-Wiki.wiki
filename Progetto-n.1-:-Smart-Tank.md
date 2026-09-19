# Smart Tank
Lo scopo di questo progetto è quello di sfruttare un sensore ad ultrasuoni per misurare il quantitativo di un liquido (in questo caso, acqua) all'interno di un contenitore.

## Materiale utilizzato
- Arduino UNO R2 WiFi;
- 18x Jumper Maschi;
- Breadboard;
- Cavo seriale (Type-B maschio, Type-A maschio);
- Sensori Arduino:
  * LED RGB KY-016;
  * Ricevitore IR KY-022;
  * Bottone KY-004;
  * Sensore della temperatura KY-001 18B20;
  * Buzzer Passivo KY-006.
- 3x Resistenze da 220 Ohm;
- Raspberry Pi 2 Model B:
  * Ricevitore WiFi USB;
  * Case in plastica.
- Milesight Gateway LoRaWAN UG65;
- Sensori LoRa:
  * Sensore Ultrasuoni Milesight EM310-UDL.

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
- Milesight LoRaWAN Gateway
    - **Model**: UG65-L04EU-868M-EA
    - **Region**: EU868
    - **Firmware Version**: 60.0.0.45
    - **Hardware Version**: V1.3
    - **CPU**: Quad-core 1.5 GHz, 64-bit ARM Cortex-A53
    - **Memory**: 512 MB DDR4 RAM
    - **Flash**: 8 GB eMMC

## Software e Hardware utilizzati
- **Network Software**: Network Server integrato nel gateway Milesight (mod. UG65 ver. 60.0.0.45);
- **Broker MQTT**: Raspberry Pi 2 Model B con broker MQTT [_**mosquitto**_](https://mosquitto.org/);
- **Application**: Laptop HP TPN-C125 con sistema Docker, in esecuzione i container:
    - _Node-RED_
    - _InfluxDB_
    - _Grafana_

## Schema della rete LoRaWAN
![Rete LoRaWAN](https://github.com/mrnightwatch1141/IIoT-School-Wiki/blob/main/projects/smart-tank/res/imgs/Schema-rete.jpg)

## 1. Configurazione Arduino
![Circuito Arduino](https://github.com/mrnightwatch1141/IIoT-School-Wiki/blob/main/projects/smart-tank/res/imgs/Circuito-Arduino.jpg)
Il circuito Arduino è stato realizzato anche nella rispettiva versione **Tinkercad**.
![Circuito Tinkercad](https://github.com/mrnightwatch1141/IIoT-School-Wiki/blob/main/projects/smart-tank/res/imgs/Tinkercad.png) \
Caricare attraverso **Arduino IDE** il [codice](https://github.com/mrnightwatch1141/IIoT-School-Wiki/blob/main/projects/smart-tank/smart-tank.ino):
```cpp
/*
Angelo De Florio
IIoT School Wiki

==== smart-tank.ino ====
Programma principale dell'Arduino UNO R2 WiFi.
Il prototipo Arduino monta un totale di 5 componenti su di una Breadboard:
- LED RGB (KY-016):
  Indicherà lo stato del recipiente in base al livello dell'acqua
  (es. LEVEL:50, LEVEL:25, LEVEL:100);
- Ricevitore IR (KY-005):
  Se riceve un impulso IR mostrerà la temperatura che rileverà il sensore
  della temperatura montato su Arduino. Se la temperatura è < di 30 allora
  il LED sarà BLU altrimenti ROSSO;
- Bottone (KY-004):
  Se premuto mostrerà la temperatura che rileverà il sensore
  della temperatura montato su Arduino;
- Sensore della temperatura (KY-001):
  Rileva la temperatura in base alla posizione della scheda Arduino.
- Buzzer Passivo (KY-006):
  Componente privo di generatore interno che necessita un'onda quadra
  per emettere una frequenza. Impiegato nel segnalare il livello dell'acqua
  nel recipiente.
*/

// Librerie
#include <DallasTemperature.h>
#include <OneWire.h>
#include <IRremote.hpp>

// Costanti componenti
// Buzzer
const int BUZZER_PIN = 8;
// RGB
const int RED_LED    = 9;
const int GREEN_LED  = 10;
const int BLUE_LED   = 11;
// Temp sensor
const byte TEMP_PIN = 2;
OneWire oneWire(TEMP_PIN);
DallasTemperature sensors(&oneWire);
// Button
const int BUTTON_PIN = 13;
// IR
const int IR_RECEIVE_PIN = 7;

/*
setup()
Funzione che esegure una sola volta del codice.
In questo caso inizializza i componenti ed esegue un test
dei LED e del Buzzer per segnalare l'accensione.
*/
void setup() {
  // put your setup code here, to run once:

  // Inizializzazione Seriale e componenti
  Serial.begin(9600);
  sensors.begin();
  pinMode(BUZZER_PIN , OUTPUT);
  pinMode(RED_LED    , OUTPUT);
  pinMode(GREEN_LED  , OUTPUT);
  pinMode(BLUE_LED   , OUTPUT);
  pinMode(BUTTON_PIN, INPUT_PULLUP);
  IrReceiver.begin(IR_RECEIVE_PIN, ENABLE_LED_FEEDBACK);

  // Startup Test
  digitalWrite(RED_LED   , HIGH);
  digitalWrite(GREEN_LED , LOW);
  digitalWrite(BLUE_LED  , LOW);
  tone(BUZZER_PIN, 500);
  delay(200);
  digitalWrite(RED_LED   , LOW);
  digitalWrite(GREEN_LED , HIGH);
  digitalWrite(BLUE_LED  , LOW);
  tone(BUZZER_PIN, 1000);
  delay(200);
  digitalWrite(RED_LED   , LOW);
  digitalWrite(GREEN_LED , LOW);
  digitalWrite(BLUE_LED  , HIGH);
  tone(BUZZER_PIN, 1500);
  delay(200);
  digitalWrite(RED_LED   , LOW);
  digitalWrite(GREEN_LED , LOW);
  digitalWrite(BLUE_LED  , LOW);
  noTone(BUZZER_PIN);

  delay(500);
}

/*
checkTemp()
Funzione che rileva la temperatura dal sensore e
abilita il LED RGB di BLU o ROSSO in base al
valore rilevato
*/
void checkTemp() {
  sensors.requestTemperatures();
  float temp = sensors.getTempCByIndex(0);
  // Test temperatura
  if (temp < 30) {
    digitalWrite(RED_LED   , LOW);
    digitalWrite(GREEN_LED , LOW);
    digitalWrite(BLUE_LED  , HIGH);

    tone(BUZZER_PIN, 1000);
    delay(250);
    noTone(BUZZER_PIN);
    delay(150);
    tone(BUZZER_PIN, 1000);
    delay(250);
    noTone(BUZZER_PIN);

    digitalWrite(RED_LED   , LOW);
    digitalWrite(GREEN_LED , LOW);
    digitalWrite(BLUE_LED  , LOW);
  } else {
    digitalWrite(RED_LED   , HIGH);
    digitalWrite(GREEN_LED , LOW);
    digitalWrite(BLUE_LED  , LOW);

    tone(BUZZER_PIN, 500);
    delay(250);
    noTone(BUZZER_PIN);
    delay(150);
    tone(BUZZER_PIN, 500);
    delay(250);
    noTone(BUZZER_PIN);

    digitalWrite(RED_LED   , LOW);
    digitalWrite(GREEN_LED , LOW);
    digitalWrite(BLUE_LED  , LOW);
  }
  Serial.println(sensors.getDeviceCount());
  Serial.println(temp);
}

/*
loop()
Funzione che ripete continuamente una serie di istruzioni.
Rimane sempre in ascolto per eventuali input provenienti dal
sensore IR, bottone o dalla porta seriale
*/
void loop() {
  // put your main code here, to run repeatedly:

  // Leggi lo stato del bottone
  int buttonState = digitalRead(BUTTON_PIN);
  // Se è stato premuto...
  if (buttonState == LOW) {
    checkTemp(); // controllo la temperatura rilevata
  }

  // Se il ricevitore decodifica...
  if (IrReceiver.decode()) {
    /*
    Restituisce le informazioni sull'impulso ricevuto:
    - protocollo (String);
    - indirizzo  (esadecimale);
    - codice     (esadecimale).
    */
    Serial.print("Protocollo: ");
    Serial.println(getProtocolString(IrReceiver.decodedIRData.protocol));
    Serial.print("Indirizzo: 0x");
    Serial.println(IrReceiver.decodedIRData.address, HEX);
    Serial.print("Comando: 0x");
    Serial.println(IrReceiver.decodedIRData.command, HEX);
    Serial.print("Codice completo: 0x");
    Serial.println(IrReceiver.decodedIRData.decodedRawData, HEX);
    Serial.println();
    // Controllo da sistemare in base al telecomando
    if (IrReceiver.decodedIRData.decodedRawData == 0xC) {
      checkTemp();
    }
    IrReceiver.resume();
  }

  /*
  Ricezione della stringa dal server Node-RED:
  il server Node-RED riceve i dati formattati in JSON dal Gateway
  e in base al campo "distance" del sensore ultrasuoni invia una
  stringa LEVEL (contentente la percentuale) che l'Arduino
  interpreterà come livello dell'acqua.
  */
  String input;
  int level;
  if (Serial.available()) {
    // Leggo l'input fino all'andata a capo
    input = Serial.readStringUntil('\n');
    input.trim();

    if (input.startsWith("LEVEL:")) {
      // Prendo solo le cifre
      level = input.substring(6).toInt();

      // Livello normale: compreso tra 10 e 90
      if (level > 10 && level < 90) {
        digitalWrite(RED_LED, LOW);
        digitalWrite(GREEN_LED, HIGH);
        digitalWrite(BLUE_LED, LOW);

        tone(BUZZER_PIN, 150);
        delay(250);
        noTone(BUZZER_PIN);
        delay(150);
        tone(BUZZER_PIN, 250);
        delay(250);
        noTone(BUZZER_PIN);
      }
        
      // Trabocco: livello maggiore o uguale a 100
      else if (input >= 100) {
        digitalWrite(RED_LED, LOW);
        digitalWrite(GREEN_LED, LOW);
        digitalWrite(BLUE_LED, HIGH);
        tone(BUZZER_PIN, 1500);
        delay(1000);
        noTone(BUZZER_PIN);
      }
        
      // Insufficiente: livello minore di 10
      else {
        digitalWrite(RED_LED, HIGH);
        digitalWrite(GREEN_LED, LOW);
        digitalWrite(BLUE_LED, LOW);
        tone(BUZZER_PIN, 500);
        delay(1000);
        noTone(BUZZER_PIN);
      }
    }
  }
}
```

## 2. Configurazione Gateway
### Network Server
Per garantire l'inoltro dei pacchetti al **broker MQTT** e la decodifica del **dati Raw, grezzi (i payload)**, è necessario configurare il **Network Server** integrato nel gateway, creando una applicazione all'interno del **Network Server** e aggiungendo il **dispositivo LoRaWAN (sensore)**:
Recarsi nel pannello laterale _Network Server_, come mostrato in figura: <br>
<img width="820" height="450" alt="Milesight Homepage" src="https://github.com/mrnightwatch1141/IIoT-School-Wiki/blob/main/projects/smart-tank/res/imgs/Milesight-Home.png"/> <br>
Cliccare sulla scheda _Applications_: <br>
<img width="820" height="450" alt="Milesight Homepage" src="https://github.com/mrnightwatch1141/IIoT-School-Wiki/blob/main/projects/smart-tank/res/imgs/Milesight-Home1.png"/> <br>

### Application
Aggiungere una applicazione: <br>
<img width="820" height="450" alt="Milesight Homepage" src="https://github.com/mrnightwatch1141/IIoT-School-Wiki/blob/main/projects/smart-tank/res/imgs/Milesight-Home2.png"/> <br>
Riempire i campi con i seguenti parametri di configurazione: <br>
<img width="582" height="198" alt="Milesight Homepage" src="https://github.com/mrnightwatch1141/IIoT-School-Wiki/blob/main/projects/smart-tank/res/imgs/Milesight-Home3.png"/> <br>
Infine, aggiungere un **broker MQTT** sotto _Data Transmission_: <br>
<img width="560" height="560" alt="Milesight Homepage" src="https://github.com/mrnightwatch1141/IIoT-School-Wiki/blob/main/projects/smart-tank/res/imgs/Milesight-Home4.png"/> <br>
Per il sensore **EM310-UDL-868M** è necessario inserire i seguenti campi per il **Topic**: <br>
<img width="860" height="450" alt="Milesight Homepage" src="https://github.com/mrnightwatch1141/IIoT-School-Wiki/blob/main/projects/smart-tank/res/imgs/Milesight-Home5.png"/> <br>
<br>
Per aggiungere il sensore spostarsi sulla scheda _Device_:<br>
<img width="1440" height="100" alt="Milesight Homepage" src="https://github.com/mrnightwatch1141/IIoT-School-Wiki/blob/main/projects/smart-tank/res/imgs/Milesight-Home6.png"/> <br>
Aggiungere il dispositivo:<br>
<img width="948" height="293" alt="Milesight Homepage" src="https://github.com/mrnightwatch1141/IIoT-School-Wiki/blob/main/projects/smart-tank/res/imgs/Milesight-Home7.png"/> <br>
Inserire i seguenti parametri di configurazione:<br>
**NOTA**: selezionare l'applicazione appena creata ed il **codec del rispettivo modello** \
<img width="980" height="800" alt="Milesight Homepage" src="https://github.com/mrnightwatch1141/IIoT-School-Wiki/blob/main/projects/smart-tank/res/imgs/Milesight-Home8.png"/> <br>

## 3. Configurazione sensore
Generalmente i **sensori LoRaWAN** sono dotati di un **tag NFC** e, solo su alcuni modelli, anche una porta **USB-C** per la configurazione iniziale, spegnere/accendere il dispositivo o visualizzare le relative informazioni. \
È possibile aggiungere direttamente il dispositivo al gateway accendendo il sensore dal tasto fisico sulla scheda interna: \
Rimuovere le viti dal pannello frontale dove sono prensenti i sensori: <br>
<img width="660" height="350" alt="Sensore" src="https://github.com/mrnightwatch1141/IIoT-School-Wiki/blob/main/projects/smart-tank/res/imgs/Sensore.jpg"/> <br>
Sollevare delicatamente il pannello frontale e tenere premuto il tasto di accensione sulla sinistra per 3 secondi fin quando il LED verde sotto la batteria non si illumina: <br>
**NOTA**: _<ins>per il ripristino ai dati fabbrica, tenere premuto il tasto di accensione per 10 secondi fin quando il LED verde sotto la batteria non lampeggia ripetutamente</ins>_
<img width="660" height="350" alt="Sensore" src="https://github.com/mrnightwatch1141/IIoT-School-Wiki/blob/main/projects/smart-tank/res/imgs/Sensore1.jpg"/> <br>
Dopo l'accensione il **sensore** invierà il primo payload al gateway segnalando la corretta attivazione: <br>
<img width="1251" height="112" alt="Milesight Homepage" src="https://github.com/mrnightwatch1141/IIoT-School-Wiki/blob/main/projects/smart-tank/res/imgs/Milesight-Home9.png"/> <br>
Richiudere il pannello frontale assicurandosi che le viti siano serrate a fondo correttamente.

## 4. Configurazione Docker
L'**Application Server** è stato creato servendosi di un laptop con una installazione del sistema operativo **Debian 13 Trixe GNU/Linux**, in modo tale da centralizzare l'infrastruttura su un totale di _tre_ **container [Docker](https://github.com/mrnightwatch1141/IIoT-School-Wiki/wiki/Docker) virtuali**. \
Aprire il terminale sulla macchina Linux e creare il file [docker-compose.yml](https://github.com/mrnightwatch1141/IIoT-School-Wiki/blob/main/projects/smart-tank/res/docker/smart-tank/docker-compose.yml) con il comando **nano**, l'editor di testo CLI di Linux più diffuso, quindi eseguire:
```bash
nano docker-compose.yml
```
Il file **yaml** è strutturato come segue:
```yaml
services:
#  mosquitto:
#    image: eclipse-mosquitto:latest
#    container_name: mqtt_broker-mosquitto
#    restart: always
#    ports:
#      - "1883:1883"
#      - "9001:9001"
#    volumes:
#      - ./mosquitto/config:/mosquitto/config
#      - ./mosquitto/data:/mosquitto/data
#      - ./mosquitto/log:/mosquitto/log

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
    depends_on:
      - influxdb

  influxdb:
    image: influxdb:2.7
    container_name: influxdb
    restart: always
    ports:
      - "8086:8086"
    volumes:
      - ./influxdb-data:/var/lib/influxdb2

  grafana:
    image: grafana/grafana:latest
    container_name: grafana
    restart: always
    ports:
      - "3000:3000"
    volumes:
      - ./grafana-data:/var/lib/grafana
    depends_on:
      - influxdb
```
Una volta terminata la creazione e modifica del file, uscire dall'editor salvando le modifiche premendo la combinazione di tasti **CTRL + X**, poi il tasto **Y** e infine **INVIO**.\
### Schema delle porte
- **Broker MQTT** : http://[IP_LOCALE_DEL_PI2]:1883
- **Node-RED**    : http://[IP_LOCALE_DELL_APPLICATION_SERVER]:1880
- **InfluxDB**    : http://[IP_LOCALE_DELL_APPLICATION_SERVER]:8086
- **Grafana**     : http://[IP_LOCALE_DELL_APPLICATION_SERVER]:3000\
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
**NOTA**: _<ins>il primo avvio potrebbe richiedere un po' di tempo per il download (pulling) delle immagini.</ins>_ <br>

## 5. Configurazione InfluxDB
Per la configurazione iniziale consultare la sezione [8. InfluxDB](https://github.com/mrnightwatch1141/IIoT-School-Wiki/wiki/8.-InfluxDB#configurazione-iniziale).\
<img width="537" height="398" alt="image" src="https://github.com/user-attachments/assets/d883a9d7-4400-424c-92da-4a950141b313" /> <br>
<img width="481" height="446" alt="image" src="https://github.com/user-attachments/assets/83c257da-5474-425d-b2f4-e4121dbbd661" /> <br>

## 6. Configurazione Node-RED
![Flusso Node-RED](https://github.com/mrnightwatch1141/IIoT-School-Wiki/blob/main/projects/smart-tank/res/imgs/Flow-Node-RED.png)
Prima di procedere nella spiegazione del flusso e per garantire la ripetibilità, è necessario installare dei nodi specifici.\
Recarsi nel **menù ad hamburger in alto a sinistra > Manage palette > Install**, cercare ed installare i seguenti nodi:
![Nodi da installare](https://github.com/mrnightwatch1141/IIoT-School-Wiki/blob/main/projects/smart-tank/res/imgs/Node-RED_Nodes_to_install.png) \
Il flusso Node-RED è stato organizzato in _tre_ parti:
1. **Rilevamento dati dal sensore a ultrasuoni**:
![Prima parte](https://github.com/mrnightwatch1141/IIoT-School-Wiki/blob/main/projects/smart-tank/res/imgs/Rilevamento_dati_sensore_ultrasuoni_Node-RED.png)
    - Il sensore trasmette dei dati grezzi (**Raw**) che il gateway capta, decodifica con un decoder in JavaScript apposito per il modello del sensore ed invia il JSON ottenuto come **messaggio Uplink** al broker MQTT che lo inoltra all'**Application (Node-RED)**;
    - Il flusso Node-RED sfrutta il nodo _"mqtt in"_ per **sottoscriversi** al **topic** smarttank/uplink e ricevere il messaggio Uplink in JSON **pubblicato** dal sensore a ultrasuoni; \
<img width="485" height="535" alt="image" src="https://github.com/user-attachments/assets/f8b03496-819f-4619-a0f9-a2fb30602acc" /> <br>
È possibile aggiungere un **broker MQTT** disponibile per tutto il flow utilizzato: <br>
<img width="636" height="469" alt="image" src="https://github.com/user-attachments/assets/a3473c5b-ea40-4628-965d-f0aca59dfba3" /> <br>
    - Successivamente, inoltra il **payload JSON** al nodo _"function"_ che supporta delle funzioni scritte in JavaScript, in questo caso il nodo ha una doppia uscita per il **database InfluxDB** e la trasmissione via seriale alla **scheda Arduino**. La funzione prende il nome di _decoder_ ed il relativo codice è sotto esposto:
**NOTA**: L'array di oggetti restituito dal nodo contiene le metriche per il nodo **InfluxDB** e la stringa per il nodo **Arduino**.
```javascript
/*
Angelo De Florio
==== decoder.js ====
Script che elabora i dati inviati dal sensore a ultrasuoni (EM310-UDL),
calcola il livello dell'acqua e prepara i dati per due servizi principali:
- InfluxDB --> Database che funge da spina dorsale per la visualizzazione grafica;
- Arduino  --> Circuito Arduino che indica attraverso un Buzzer e un LED RGB
               lo stato del contenitore.

Costanti:
EMPTY_DIST  = Distanza misurata dal sensore
              quando il serbatoio è completamente vuoto
TANK_HEIGHT = L'altezza utile del contenitore
FULL_DIST   = Calcolata come differenza, rappresenta
              la distanza minima dal sensore quando il
              serbatoio è pieno
*/

// Costanti serbatoio
const EMPTY_DIST  = 322; // mm
const TANK_HEIGHT = 160; // mm
const FULL_DIST   = EMPTY_DIST - TANK_HEIGHT;

/*
Ricezione del payload ed estrazione del campo "distance"
convertendolo in un numero
*/
let distance = Number(msg.payload.distance);
// Debug del valore ricevuto
node.warn("Distanza rilevata: " + distance);

/*
Se il campo "distance" ricevuto dal JSON è valido
e se è maggiore di 0 allora...
*/
if (Number.isFinite(distance) && distance > 0) {
    /*
    Calcola l'altezza dell'acqua sottraendo la distanza attuale del
    sensore dalla distanza di serbatoio vuoto.
    Le funzioni Math.max e Math.min servono a limitare il valore dentro
    un intervallo preciso. Serve a evitare che il calcolo dia risultati
    fisicamente impossibili a causa di letture anomale
    del sensore a ultrasuoni.
    */
    let water_lvl  = Math.max(0, Math.min(TANK_HEIGHT, EMPTY_DIST - distance));
    // Converte il livello in una percentuale intera di riempimento rispetto all'altezza totale
    let percentage = Math.round((water_lvl / TANK_HEIGHT) * 100);

    /*
    Aggiorna l'interfaccia grafica del nodo in Node-RED
    mostrando un puntino verde con il testo contenente
    la distanza e la percentuale corrente
    */
    node.status(
        {
            fill: "green",
            shape: "dot",
            text: `${distance} mm - ${percentage}%`
        }
    );

    /*
    InfluxDB:
    Prepara una struttura JSON da inviare al backend
    di InfluxDB, inserendo i dati delle misurazioni
    */
    const metrics = {
        measurement: "water_tank",
        payload: {
            distance: distance,
            water_lvl: water_lvl,
            percentage: percentage
        },
        tags: {
            location: "main_tank",
            sensor: "Milesight EM310-UDL-868M"
        },
        timestamp: new Date()
    };


    /*
    Arduino:
    Crea una stringa formattata con il livello in percentuale
    intera da inviare via seriale ad Arduino
    */
    let arduinoCmd = {};
    arduinoCmd.payload = `LEVEL:${percentage}\n`;

    /*
    Restituisce un array di oggetti che corrispondono
    alle uscite per i due nodi
    */
    return [metrics, arduinoCmd];
}

return null;
```
<img width="635" height="745" alt="JS Node-RED" src="https://github.com/user-attachments/assets/988f6be2-daf3-44be-bbf5-cbae11140a2c" /> <br>
<img width="635" height="748" alt="JS Node-RED" src="https://github.com/user-attachments/assets/8730a79b-5027-4ec0-88e3-6c280928a1a2" /> <br>
Inoltre, sono disponibili due schede _"On start"_ e _"On stop"_ per chi desiderasse effettuare una o più istruzioni all'avvio o alla terminazione del flusso.

2. **Simulazione payload Arduino e InfluxDB**: <br>
![Seconda parte](https://github.com/mrnightwatch1141/IIoT-School-Wiki/blob/main/projects/smart-tank/res/imgs/Simulazione_dati_Arduino_Node-RED.png) <br>
I due nodi _"inject"_ permettono di iniettare delle stringhe via seriale che possono essere interpretate dal programma Arduino per diagnostica e verifica del corretto funzionamento del programma.
3. **Dashboard Flowfuse**:
**Flowfuse** è una piattaforma aziendale e industriale ed è un interessante set di nodi progettato per gestire, scalare e proteggere applicazioni basate su Node-RED anche a livello professionale. \
![Flowfuse](https://github.com/mrnightwatch1141/IIoT-School-Wiki/blob/main/projects/smart-tank/res/imgs/Dashboard_Flowfuse_Node-RED.png)

## 7. Configurazione Grafana
Accedere a **Grafana** sulla porta _3000_:
1. Accedere al pannello _Data sources_ sotto il menù _Connections_:
![Grafana Data Sources](https://github.com/mrnightwatch1141/IIoT-School-Wiki/blob/main/projects/smart-tank/res/imgs/Grafana.png)
2. Aggiungere una **nuova sorgente dati**:
<img width="1919" height="425" alt="image" src="https://github.com/user-attachments/assets/17941e04-1d02-4b63-859b-443c83ee1bf7" /> <br>
3. Cercare _"influxdb"_ nella barra di ricerca e aggiungerlo come sorgente:
<img width="1919" height="426" alt="image" src="https://github.com/user-attachments/assets/c3c9c333-8263-4433-847c-eaad2b496a7f" /> <br>
4. Impostare come _"Query language"_ **Flux**:
<img width="1919" height="434" alt="image" src="https://github.com/user-attachments/assets/45163714-710f-4c85-ace4-daf05d4ab203" /> <br>
5. Impostare nella sezione HTTP [l'IPv4 del container](https://github.com/mrnightwatch1141/IIoT-School-Wiki/wiki/Progetto-n.1-:-Smart-Tank#schema-delle-porte) di **InfluxDB**:
<img width="1919" height="434" alt="image" src="https://github.com/user-attachments/assets/c1cf5c65-f8d8-4c68-bd55-fa727318f7c3" /> <br>
6. Impostare la sezione **Auth** come mostrato in figura ed inserire l'[**Initial Operator Token**](https://github.com/mrnightwatch1141/IIoT-School-Wiki/wiki/8.-InfluxDB#initial-operator-token) ed il nome del [bucket](https://github.com/mrnightwatch1141/IIoT-School-Wiki/wiki/8.-InfluxDB#configurazione-iniziale) inserito nella configurazione iniziale:
<img width="1919" height="405" alt="image" src="https://github.com/user-attachments/assets/442825ff-325d-43fa-8a2e-bab6deb9059d" /> <br>

# Risultato finale
![Risultato](https://github.com/mrnightwatch1141/IIoT-School-Wiki/blob/main/projects/smart-tank/res/imgs/Risultato.jpg) <br>