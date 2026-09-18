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
- Milesight LoRaWAN Gateway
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

# 1. Configurazione Arduino


# 2. Configurazione Gateway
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
<img width="820" height="450" alt="Milesight Homepage" src="https://github.com/mrnightwatch1141/IIoT-School-Wiki/blob/main/projects/auto-energy-saver/res/imgs/Milesight-Home.png"/> <br>
Infine, aggiungere un **broker MQTT** sotto _Data Transmission_: <br>
<img width="560" height="560" alt="Milesight Homepage" src="https://github.com/mrnightwatch1141/IIoT-School-Wiki/blob/main/projects/auto-energy-saver/res/imgs/Milesight-Home3.png"/> <br>
In questo progetto verranno sfruttati i messaggi di **Uplink** e **Downlink** di _due_ sensori. Perciò conviene impostare una variabile di ambiente sui percorsi gerarchici del **Topic** che associa il proprio **devEUI univoco** al sensore: <br>
<img width="860" height="450" alt="Milesight Homepage" src="https://github.com/mrnightwatch1141/IIoT-School-Wiki/blob/main/projects/auto-energy-saver/res/imgs/Milesight-Home1.png"/> <br>
<br>
Per aggiungere il sensore spostarsi sulla scheda _Device_:<br>
<img width="1440" height="100" alt="Milesight Homepage" src="https://github.com/mrnightwatch1141/IIoT-School-Wiki/blob/main/projects/smart-tank/res/imgs/Milesight-Home6.png"/> <br>
Aggiungere il dispositivo:<br>
<img width="860" height="450" alt="Milesight Homepage" src="https://github.com/mrnightwatch1141/IIoT-School-Wiki/blob/main/projects/smart-tank/res/imgs/Milesight-Home7.png"/> <br>
Inserire i seguenti parametri di configurazione:<br>
**NOTA**: selezionare l'applicazione appena creata ed il **codec del rispettivo modello** \
<img width="860" height="450" alt="Milesight Homepage" src="https://github.com/mrnightwatch1141/IIoT-School-Wiki/blob/main/projects/auto-energy-saver/res/imgs/Milesight-Home2.png"/> <br>

## 3. Configurazione sensore
Generalmente i **sensori LoRaWAN** sono dotati di un **tag NFC** e, solo su alcuni modelli, anche una porta **USB-C** per la configurazione iniziale, spegnere/accendere il dispositivo o visualizzare le relative informazioni. \
Sul sensore, svitare la vite sul pannello posteriore e sfilarlo delicatamente: <br>
<img width="660" height="850" alt="Sensore" src="https://github.com/mrnightwatch1141/IIoT-School-Wiki/blob/main/projects/auto-energy-saver/res/imgs/Sensore.jpg"/> <br>
Inserire il cavo USB-C nella porta sul lato destro del compartimento batterie facendo passare il cavo per condotto del lato sinistro. <br>
<img width="660" height="850" alt="Sensore" src="https://github.com/mrnightwatch1141/IIoT-School-Wiki/blob/main/projects/auto-energy-saver/res/imgs/Sensore1.jpg"/> <br>
Richiudere il pannello serrando a fondo la vite. \
Inserire il il cavo USB-A alla porta dell'alimentatore in dotazione: \
<img width="297" height="434" alt="Sensore" src="https://github.com/user-attachments/assets/6257be2d-42b6-4b65-94f1-7ac61dea4274" /> <br>
Se necessario, premere il tasto di accensione posto sul lato superiore del sensore: \
<img width="515" height="924" alt="Sensore" src="https://github.com/user-attachments/assets/2ab811da-824b-46c0-b91b-d9e52fd83458" /> <br>
Dopo l'accensione il **sensore** invierà il primo payload al gateway segnalando la corretta attivazione: <br>
<img width="1264" height="329" alt="Milesight Homepage" src="https://github.com/user-attachments/assets/eb7a5c9e-7441-46dd-9257-b50cb1445139" /> <br>

## 4. Configurazione Docker
L'**Application Server** è stato creato servendosi di un laptop con una installazione del sistema operativo **Debian 13 Trixe GNU/Linux**, in modo tale da centralizzare l'infrastruttura su _un solo_ **container [Docker](https://github.com/mrnightwatch1141/IIoT-School-Wiki/wiki/Docker) virtuale**. \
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
**NOTA**: _<ins>il primo avvio potrebbe richiedere un po' di tempo per il download (pulling) dell'immagine.</ins>_ <br>

## 5. Configurazione Node-RED
![Flusso Node-RED](https://github.com/mrnightwatch1141/IIoT-School-Wiki/blob/main/projects/auto-energy-saver/res/imgs/Flow-Node-RED.png)
Prima di procedere nella spiegazione del flusso e per garantire la ripetibilità, è necessario installare dei nodi specifici.\
Recarsi nel **menù ad hamburger in alto a sinistra > Manage palette > Install**, cercare ed installare i seguenti nodi:\
<img width="846" height="717" alt="image" src="https://github.com/user-attachments/assets/302e9b08-0d9d-45cc-a8f1-63f0a2425963" /> <br>
Il flusso Node-RED è stato organizzato in _tre_ parti:
1. **Spegnimento remoto Smart Socket con sensore montato su Arduino**:
<img width="961" height="132" alt="image" src="https://github.com/user-attachments/assets/1dff795e-ceda-4278-892f-9c33dfa767b6" /> <br>

