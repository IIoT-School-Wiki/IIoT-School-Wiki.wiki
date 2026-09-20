**ChirpStack** è un server di rete **LoRaWAN** _open source_ che consente di creare e gestire reti IoT (Internet of Things) private o pubbliche.

# Componenti
## ChirpStack Concentratord
È un _LoRa concentrator deamon open source_. Espone una **API basata su ZeroMQ** che può essre impiegata per una o più **Forwarder Applications** per interagire con l'hardware del gateway.
## ChirpStack MQTT Forwarder
È un **Packet Forwarder** _open source_ basato su **Protobuf** o su **JSON MQTT**, che può essere impiegato sia come **Packet Forwarder Semtech UDP** o come **ChirpStack Concentratord** come backend del gateway.
## ChirpStack Gateway Bridge
È un **bridge** (_ponte_) che converte i messaggi ricevuti dal **Semtech UDP Packet Forwarder** o dal **Semtech Basics Station** in MQTT. Può essere installaro sul gateway o nel Cloud.
## ChirpStack
È un **LoRaWAN Network Server** _open source_. Fornisce una interfaccia web per la gestione dei gateway, dispositivi ed i _"Tenats"_, può impostare delle **integrazioni dati** con la maggior parte dei fornitori Cloud, database e servizi comunemente usati per la gestione dei dati del dispositivo. **ChirpStack** fornisce una API basata su **gRPC** che può essere impiegata per integrare o estendere **ChirpStack**.

# Istanza di Docker
Per poter installare ChirpStack su un container Docker è necessario clonare la repository tramite il comando **git**:
```bash
git clone https://github.com/chirpstack/chirpstack-docker.git
cd chirpstack-docker
sudo docker compose up
```
## Configurazione
Di default la regione **EU868** è configurata, ma può essere convertita in una qualsiasi regione supportata.
## (Opzionale) Importare i profili dispositivo ChirpStack
Per clonare i profili dispositivo da GitHub basta eseguire:
```bash
make import-device-profiles
```

