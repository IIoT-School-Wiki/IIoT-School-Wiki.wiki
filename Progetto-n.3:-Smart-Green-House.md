# Smart Green House
Lo scopo di questo di progetto è quello di sfruttare _tre_ sensori di monitoraggio ambientale per rilevare la qualità dell'aria, l'umidità del terreno e la temperatura esterna. L'infrastruttura di questo progetto si baserà sulle **API RESTful** invece del protocollo MQTT.

## Materiale utilizzato
- Arduino UNO R2 WiFi;
- 13x Jumper Maschi;
- Breadboard;
- Cavo seriale (Type-B maschio, Type-A maschio);
- Sensori Arduino:
  * LED RGB KY-016;
  * Buzzer Passivo KY-006.
  * Rotay Encoder KY-040.
- Un computer per reggere l'infrastruttura ChirpStack;
- Milesight Gateway LoRaWAN UG65;
- Sensori LoRa:
  * Sensore Interno Milesight AM319-HCHO;
  * Sensore Esterno Milesight EM300-SLD;
  * Sensore Esterno Ursalink EM500-SWT.

## Specifiche Hardware
- **PC Desktip**
    - **OS**: Debian 13 Trixie
    - **CPU**: Intel Core i5-9600
    - **Memory**: 16 GB RAM
    - **Storage**: M2 NVME 256 GB
- **Milesight LoRaWAN Gateway**
    - **Model**: UG65-L04EU-868M-EA
    - **Region**: EU868
    - **Firmware Version**: 60.0.0.45
    - **Hardware Version**: V1.3
    - **CPU**: Quad-core 1.5 GHz, 64-bit ARM Cortex-A53
    - **Memory**: 512 MB DDR4 RAM
    - **Flash**: 8 GB eMMC

## Schema della rete LoRaWAN
<img width="1882" height="1288" src="https://github.com/user-attachments/assets/5d35812d-669d-44c8-8d7a-f3d0d35f0acd" />

## 1. Configurazione Arduino
![Circuito Arduino](https://github.com/mrnightwatch1141/IIoT-School-Wiki/blob/main/projects/smart-green-house/res/imgs/Circuito-Arduino.jpg) <br>
Effettuare l'upload del seguente [codice](https://github.com/mrnightwatch1141/IIoT-School-Wiki/blob/main/projects/smart-green-house/smart-green-house.ino)
```cpp
/*
Angelo De Florio
IIoT School Wiki
==== smart-green-house.ino ====
L'Arduino agisce come client che interroga
(servendosi del WiFi) periodicamente Node-RED
per ricevere i dati aggiornati dei sensori
Il prototipo Arduino monta un totale di 3 componenti su di una Breadboard:
- LED RGB (KY-016):
  Indica l'umidità del terreno e se c'è una fuga d'acqua
- Buzzer Passivo (KY-006):
  Componente privo di generatore interno che necessita un'onda quadra
  per emettere una frequenza. Impiegato nel segnalare se il terreno è
  troppo secco o se c'è una fuga d'acqua.
- Rotay Encoders (KY-040):
  Potenziometro che consente di modificare/resettare la soglia di segnalazione.int
*/

// Librerie
#include <WiFiNINA.h>    // Funzioni WiFi generali
#include <HttpClient.h>  // Client HTTP
#include <ArduinoJson.h> // JSON
#include <string.h>

// Costanti
// WiFi
const char* SSID = "SSID_UTENTE";
const char* PASSWORD = "PASSWORD_UTENTE";
// Server Node-RED
char serverAddr[] = "192.168.1.13";
int port = 1880;

WiFiClient wifiClient;
HttpClient client = HttpClient(wifiClient, serverAddr, port);

// Componenti
// LED RGB
const int RED_LED   = 13;
const int GREEN_LED = 12;
const int BLUE_LED  = 11;
// BUZZER
const int BUZZER    = 8;
// Trimmer Encoder
const int CLK_PIN   = 2;
const int DT_PIN    = 3;
const int SW_PIN    = 4;

// Variabili globali
volatile int  threshold     = 30;
unsigned long lastClickTime = 0;

/*
setup()
Funzione che esegure una sola volta del codice.
In questo caso inizializza i componenti LED e Buzzer.
*/
void setup() {
  // Inizializzazione Seriale
  Serial.begin(9600);

  // Inizializzazione LED RGB
  pinMode(RED_LED, OUTPUT);
  pinMode(GREEN_LED, OUTPUT);
  pinMode(BLUE_LED, OUTPUT);

  // Inizializzazione Buzzer
  pinMode(BUZZER, OUTPUT);

  // Inizializzazione poteziometro
  pinMode(CLK_PIN, INPUT);
  pinMode(DT_PIN,  INPUT);
  pinMode(SW_PIN,  INPUT_PULLUP);

  digitalWrite(RED_LED   , LOW);
  digitalWrite(GREEN_LED , LOW);
  digitalWrite(BLUE_LED  , LOW);
  digitalWrite(BUZZER    , LOW);

  // Interrupt per impostare la soglia
  /*
  https://docs.arduino.cc/language-reference/en/functions/external-interrupts/attachInterrupt/
  Gli interrupts aiutano a risolvere i problemi di timing con Arduino
  Sintassi consigliata:
  attachInterrupt(digitalPinToInterrupt(pin), ISR, mode)
  mode: FALLING = quando il PIN passa da HIGH a LOW
  */
  attachInterrupt(digitalPinToInterrupt(CLK_PIN), readTrimmerEncoder, FALLING);

  while (WiFi.begin(SSID, PASSWORD) != WL_CONNECTED) {
    delay(1000);
  }
}

/*
Funzione che legge lo stato del
Trimmer, modifica la soglia o la
resetta
*/
void readTrimmerEncoder() {
  int dtState;
  // Leggo lo stato attuale del Trimmer
  dtState = digitalRead(CLK_PIN);
  // Senso orario
  if (dtState == HIGH) {
    threshold++;
  } else {
    // Senso antiorario
    threshold--;
  }

  // Limite soglia
  if (threshold < 0)   threshold = 0;
  if (threshold > 100) threshold = 100;
}

/*
loop()
Funzione che ripete continuamente una serie di istruzioni.
Rimane sempre in ascolto sull'endpoint arduino-status (sola
lettura). Effettua una richiesta GET per prelevare l'ultimo stato 
dei sensori.
*/
void loop() {
  // put your main code here, to run repeatedly:
  // Dichiarazione variabili
  int http_status, statusCode;
  float remoteValue;
  String leakStatus;

  // Dichiarazione oggetti
  String response;
  StaticJsonDocument<200> doc;
  DeserializationError error; // oggetto che indica l'errore di deserializzazione

  // Reset della soglia
  if (
    digitalRead(SW_PIN) == LOW &&
    millis() - lastClickTime > 300 // Cooldown
  ) {
    threshold = 30;
    // DEBUG
    Serial.println("Soglia riportata a 30");
    lastClickTime = millis();
  }

  // Prelevo lo stato dell'endpoit
  http_status = client.get("/arduino-status");
  if (http_status == 0) {
    // Codice di stato
    statusCode = client.responseStatusCode();
    // Corpo della risposta
    response   = client.responseBody();

    // DEBUG
    Serial.println(response);

    // Se è Successful
    if (statusCode == 200) {
      // Inizializzazione oggetto
      error = deserializeJson(doc, response);

      // Non ci sono errori
      if (!error) {
        /*
        Prelevo il tipo di sensore dal JSON
        e lo inserisco in un puntatore mutabile
        ad una stringa immutabile
        */
        const char* sensorType = doc["sensor"];
        // Prelevo il valore decimale dell'umidità
        remoteValue = doc["value"];

        // DEBUG
        Serial.print("Sensore: ");
        Serial.println(sensorType);
        Serial.print("Valore remoto: ");
        Serial.println(remoteValue);
        Serial.print("Soglia impostata: ");
        Serial.println(threshold);

        if (
          // Se il puntatore non è vuoto/NULL (best practice)
          sensorType != nullptr && 
          // Se è il sensore dell'umidità del terreno
          strcmp(sensorType, "Ursalink EM500-SWL | Terreno") == 0 && 
          // Se il valore è minore della soglia
          remoteValue < threshold
          ) {
          // Segnala l'umidità bassa
          digitalWrite(RED_LED   , HIGH);
          digitalWrite(GREEN_LED , LOW);
          digitalWrite(BLUE_LED  , LOW);
          tone(BUZZER, 1000);
          delay(2000);
          noTone(BUZZER);
        } else if( // Altrimenti controllo...
          sensorType != nullptr &&
          // Se si tratta della fuga d'acqua...
          strcmp(sensorType, "Milesight EM300-SDL | Leakage Status") == 0
        ) {
          /*
          Prelevo lo stato della fuga d'acqua
          effettuando un casting esplicito ed eliminando
          delle ambiguità che potrebbe mandare
          il compilatore in errore.

          In questo modo, indico ad ArduinoJson di estrarre il valore
          come stringa C e la classe String di Arduino accetterà
          un const char* tramite il suo operatore di assegnazione
          */
          leakStatus = doc["value"].as<const char*>();
          // Se il valore è normale...
          if (leakStatus == "normal") {
            // Segnala l'assenza della fuga d'acqua
            digitalWrite(RED_LED   , LOW);
            digitalWrite(GREEN_LED , HIGH);
            digitalWrite(BLUE_LED  , LOW);
            tone(BUZZER, 500);
            delay(2000);
            noTone(BUZZER);
          } else { // Altrimenti
            // Ne segnalo la presenza
            digitalWrite(RED_LED   , HIGH);
            digitalWrite(GREEN_LED , LOW);
            digitalWrite(BLUE_LED  , LOW);
            tone(BUZZER, 1000);
            delay(2000);
            noTone(BUZZER);
          }
        } else { // Se una o NESSUNA delle condizioni non dovessero essere soddisfatte
          // La stato è normale
          digitalWrite(RED_LED   , LOW);
          digitalWrite(GREEN_LED , HIGH);
          digitalWrite(BLUE_LED  , LOW);
          noTone(BUZZER);
        }
      }
    }
  } else {
    client.stop();
    digitalWrite(RED_LED   , LOW);
    digitalWrite(GREEN_LED , LOW);
    digitalWrite(BLUE_LED  , LOW);
    noTone(BUZZER);
  }

  // Interrogo l'endpoint ogni 5 secondi
  delay(5000);
}
```
**NOTA**: sostituire l'**SSID** e la **PASSWORD** nel codice con quelle proprie.

## 2. Configurazione Sensori
Requisiti per la configurazione dei sensori:
- Installazione dell'app per dispositivi Android "Milesight ToolBox" per la comunicazione con tag NFC;
- Installazione del software per Windows "ToolBox" per la comunicazione via USB-C
- Linux con il comando "openssl" installato
### AM319-HCHO
- Sul sensore, svitare la vite sul pannello posteriore e sfilarlo delicatamente: <br>
<img width="660" height="850" alt="Sensore" src="https://github.com/mrnightwatch1141/IIoT-School-Wiki/blob/main/projects/auto-energy-saver/res/imgs/Sensore.jpg"/> <br>
- Inserire il cavo USB-C nella porta sul lato destro del compartimento batterie facendo passare il cavo per condotto del lato sinistro. <br>
<img width="660" height="850" alt="Sensore" src="https://github.com/mrnightwatch1141/IIoT-School-Wiki/blob/main/projects/auto-energy-saver/res/imgs/Sensore1.jpg"/> <br>
- Se necessario, premere il tasto di accensione posto sul lato superiore del sensore: \
<img width="515" height="924" alt="Sensore" src="https://github.com/user-attachments/assets/2ab811da-824b-46c0-b91b-d9e52fd83458" /> <br>
- Richiudere il pannello serrando a fondo la vite. 
- Inserire il cavo USB-A nella porta del PC e aprire ToolBox: \
    - Inserire la password di default "123456" e premere "Save": <br>
<img width="852" height="603" src="https://github.com/user-attachments/assets/61300e34-adf0-412c-81c0-2e1048487719" /> <br>
    - Selezionare "LoRaWAN Settings" e segnarsi il DeviceEUI e lo JoinEUI, modificare l'Application Key ed inserire quella restituita dal comando Linux:
```bash
$ openssl rand -hex 16
```
    - Segnarsi l'Application Key. <br>
<img width="1217" height="772" src="https://github.com/user-attachments/assets/f0d205e6-763b-4284-9056-4e2146c26c81" /> <br>
### EM500-SWT
- Se presente, rimuovere le viti del supporto a muro dal sensore e sfilarlo delicatamente: <br>
<img width="342" height="228" src="https://github.com/user-attachments/assets/bf540cc9-2447-4740-bd02-e078a442db2c" /> <br>
<img width="318" height="462" src="https://github.com/user-attachments/assets/b97260eb-f558-484a-9ef2-029f168ef25b" /> <br>
- Rimuovere le restanti quattro viti, svitare la boccola del sensore e sfilare delicatamente la scheda madre del sensore dal case cilindrico: <br>
<img width="284" height="416" src="https://github.com/user-attachments/assets/08262df6-553d-4d89-8d54-98c46f803197" /> <br>
- Tenere premuto il tasto di accensione per 3 secondi fino a quando il LED verde non si accende: <br>
<img width="574" height="402" src="https://github.com/user-attachments/assets/d2ae89fa-5c14-4331-8ec2-40ddc8da7ed2" /> <br>
- Ripetere le stesse operazioni con il software ToolBox come mostrato in precedenza e staccare il cavo dalla porta USB-C;
- Reinserire delicatamente la scheda madre nel case cilindrico **dal lato del tag NFC**, serrare a fondo le quattro viti: <br>
<img width="428" height="368" src="https://github.com/user-attachments/assets/0ae63226-1dcb-4481-8eac-761dd25ed9f3" /> <br>
- Reinserire il supporto a muro serrando le due viti.
### EM300-SLD
- Rimuovere le quattro viti e sfilare il pannello posteriore del sensore: <br>
<img width="434" height="515" alt="image" src="https://github.com/user-attachments/assets/1a9c675d-ddbb-46be-827c-f0622e9d9f61" /> <br>
- Tenere premuto il tasto di accensione per 3 secondi fino a quando il LED verde non si accende: <br>
<img width="382" height="447" alt="image" src="https://github.com/user-attachments/assets/6468ec85-4c72-4e99-b3c9-f06753153587" /> <br>
- Con un telefono Android avviare l'app Milesight ToolBox, cliccare il tasto di scansione NFC centrale e avvicinare il retro del telefono al tag NFC del sensore;
- Ripetere le stesse operazioni con l'app ToolBox come mostrato in precedenza, salvare e scrivere le modifiche via NFC al sensore;
- Reinserire il pannello e serrare a fondo le quattro viti.

## 3. Configurazione Gateway
- Disabilitare il **Network Server** integrato in Milesight: <br>
<img width="789" height="544" alt="image" src="https://github.com/user-attachments/assets/3034c471-9577-4e19-84c9-edd98560b93a" /> <br>
<img width="1030" height="396" alt="image" src="https://github.com/user-attachments/assets/522e6841-f44e-4cba-8fb9-444316ffea45" /> <br>
- Aggiungere un altro Network Server ChirpStack sostituendo il rispettivo l'indirizzo IPv4 (mostrato in figura) con quello presente nella vostra rete locale: <br>
<img width="978" height="472" alt="image" src="https://github.com/user-attachments/assets/2ac3c5e8-71a1-433e-b3fc-a8ff06c77878" /> <br>
- Salvare e applicare: <br>
<img width="1556" height="827" alt="image" src="https://github.com/user-attachments/assets/89494924-897a-4224-9847-3824c17163bf" /> <br>
- Attendere che il gateway si aggiunga al server ChirpStack:

## 4. Configurazione ChirpStack
- Accedere via browser web all'indirizzo IPv4 locale del server ChirpStack sulla porta _8080_:
- Accedere con le credenziali di default:
```text
Username: admin
Password: admin
```
### Aggiungere un Gateway LoRaWAN
- Spostarsi sulla sezione _"Tenant"_ e selezionare _"Gateways"_: <br>
<img width="616" height="334" alt="image" src="https://github.com/user-attachments/assets/31a943bb-ab25-43c4-8425-e0c43dd9a087" /> <br>
- Aggiungere un Gateway: <br>
<img width="618" height="336" alt="image" src="https://github.com/user-attachments/assets/6d553620-5bb6-45ed-bf27-ad2ce57d66c4" /> <br>
- Inserire il nome del Gateway e il devEUI: <br>
<img width="600" height="331" alt="image" src="https://github.com/user-attachments/assets/ebbfe5fe-6679-4cb5-bf07-230cb7142ed4" /> <br>
- Cliccare "Submit" e attendere che il Gateway venga rilevato: <br>
<img width="616" height="334" alt="image" src="https://github.com/user-attachments/assets/2f40329b-b3de-44aa-8766-6aa870a70c37" /> <br>
<img width="619" height="341" alt="image" src="https://github.com/user-attachments/assets/87f501b5-ac64-4dbc-9cb8-3584e160b3c2" /> <br>
### Aggiungere i tre sensori
Per ogni sensore è necessario aggiungere i rispettivi **Codec JavaScript**: <br>
- Cliccare sotto la sezione _"Tenants"_ la voce _"Device Profiles"_ e selezionare _"Add device profile"_: <br>
<img width="618" height="337" alt="image" src="https://github.com/user-attachments/assets/53ebff3c-57fe-4442-b300-7ddc748e25e2" /> <br>
- Per esempio, per il sensore interno AM319-HCHO è necessario inserire quanto segue: <br>
<img width="856" height="716" alt="image" src="https://github.com/user-attachments/assets/53a19bd8-7219-4850-82c1-1b32192b0ac3" /> <br>
**NOTA**: _lasciare i **parametri di revisione regionali** e il resto con i valori di default._ <br>
- Cliccare _"Submit"_ in basso;
- Spostarsi sulla scheda _"Payload codec"_ e selezionare dal menù a tendina _"JavaScript functions"_: <br>
<img width="900" height="791" alt="image" src="https://github.com/user-attachments/assets/2c45bede-301f-46b9-b558-4314833238db" /> <br>
- Incollare nel riquadro _"Codec function"_ il decoder JavaScript del rispettivo modello reperibile alla pagina ufficiale GitHub di Milesight. Ad esempio per il sensore interno AM319-HCHO, il codec da copiare e incollare su ChirpStack sarà quello mostrato in figura: <br>
<img width="1861" height="823" alt="image" src="https://github.com/user-attachments/assets/807a13a3-44cb-488d-9930-a8b2c107a107" /> <br>
<img width="1484" height="761" alt="image" src="https://github.com/user-attachments/assets/dbafe1e1-557d-48bd-97eb-003713faa74e" /> <br>
- Cliccare nuovamente _"Submit"_ in basso;
- Ripetere la stessa procedura per i sensori restanti;
- Una volta terminata la creazione dei profili per tutti e tre i sensori, spostarsi su _"Applications"_ e aggiungere una applicazione: <br>
<img width="900" height="833" src="https://github.com/user-attachments/assets/71680330-ee74-4850-bb7f-d88012558f5e" /> <br>
- Inserire il nome dell'applicazione: <br>
<img width="919" height="839" src="https://github.com/user-attachments/assets/a8bf8d7b-38e6-4e1f-a29e-2abbf8efd8f5" /> <br>
- Aggiungere i rispettivi tre dispositivi, inserendo tutti i valori richiesti segnati [in precedenza](https://github.com/mrnightwatch1141/IIoT-School-Wiki/wiki/Progetto-n.3:-Smart-Green-House#2-configurazione-sensori): <br>
<img width="919" height="785" src="https://github.com/user-attachments/assets/c69eb407-7a29-42e6-a843-d67cd97f7d74" /> <br>
<img width="900" height="810" src="https://github.com/user-attachments/assets/efef4291-33bf-4aa7-a2a9-c517e3b93a24" /> <br>
<img width="919" height="788" src="https://github.com/user-attachments/assets/8902f8dc-621d-4acd-ad85-787e307b3151" /> <br>
- Ripetere la stessa procedura per i sensori restanti e attendere che spediscano i primi payload.
### Integrazione HTTP
- Sulla schermata principale dell'applicazione spostarsi sulla scheda _"Integrations"_ e selezionare **HTTP**: <br>
<img width="1890" height="828" alt="image" src="https://github.com/user-attachments/assets/f47dce0d-56ca-4722-9913-71f0ed36d71c" /> <br>
- Inserire il la codifica del payload in JSON e l'indirizzo IP locale dell'istanza di Node-RED:
<img width="1890" height="823" alt="image" src="https://github.com/user-attachments/assets/62957772-7bfc-4ab0-972b-1daf6acdfa7a" /> <br>
- Cliccare _"Submit"_ per salvare le modifiche.

## 4. Configurazione Node-RED
<img width="1185" height="256" alt="image" src="https://github.com/user-attachments/assets/63ccae7b-5c37-490f-b7ec-4bf31bb94696" /> <br>
Il flusso Node-RED è responsabile della gestione e archiviazione delle richieste del server ChirpStack e dell'invio dei dati ad Arduino attraverso una semplice architettura basata sulle API RESTful. Nello specifico sfrutta **due endpoint HTTP** distinti:
- **Endpoint di scrittura (Metodo POST /chirpstack-data)**: funziona come un webhook in ricezione. ChirpStack invia tramite metodo POST i dati dei sensori LoRaWAN al server Node-RED che li elabora e li memorizza nello stato globale; <br>
<img width="597" height="722" alt="image" src="https://github.com/user-attachments/assets/faba2163-f3fa-4acd-a7cf-c6e46bb3aa98" /> <br>
<img width="596" height="722" alt="image" src="https://github.com/user-attachments/assets/b8147315-e697-4fad-a6e5-fb316f1ff679" /> <br>
```javascript
/*
Angelo De Florio
extract_data.js

Funzione che estrae i dati JSON di ChirpStack
*/
let payload = msg.payload;
let devEUI;
// Estrazione del devEUI
if (payload.deviceInfo) {
    devEUI = payload.deviceInfo.devEui;
} else {
    devEUI = "Sconosciuto";
}
let data = payload.object;

let sensorType     =  "Unknown";
let extractedValue =  null;
let metricName     =  "";

// Controllo per il sensore Ursalink EM500-SWL (Umidità del terreno)
if (data && data.moisture !== undefined) {
    sensorType     = "Ursalink EM500-SWL | Terreno";
    extractedValue = data.moisture;
    metricName     = "% Umidità suolo";
}
// Controllo per il sensore Milesight AM319-HCHO (HCHO)
else if (data && data.hcho !== undefined) {
    sensorType     = "Milesight AM319-HCHO | HCHO";
    extractedValue = data.hcho;
    metricName     = "mg/m^3 HCHO";
}
// Controllo per il sensore Milesight EM300-SDL (Leak)
else if (data && data.leakage_status !== undefined) {
    sensorType     = "Milesight EM300-SDL | Leakage Status";
    extractedValue = data.leakage_status;
}

// Creazione del payload JSON con tutti i dati
msg.payload = {
    devEUI : devEUI,
    sensor : sensorType,
    value  : extractedValue,
    unit   : metricName,
    raw    : data
};

return msg;
```
<img width="636" height="723" alt="image" src="https://github.com/user-attachments/assets/55861e3b-f867-4489-bcb6-f889f9582683" /> <br>
- **Endpoint di lettura (Metodo GET /arduino-status)**: Funziona come risorsa in _sola lettura_. Un client esterno **Arduino** effettua una richiesta GET per prelevare l'ultimo stato dei sensori sotto forma di **oggetto JSON**.
<img width="599" height="726" alt="image" src="https://github.com/user-attachments/assets/42a6b85e-13f1-499d-b936-ea5369da326a" /> <br>
```javascript
/*
Angelo De Florio
recover_sensor_value.js

Funzione che recupera l'ultimo
valore salvato dai sensori
*/
let val = global.get("sensor_value") || 0;
let sensorName = global.get("sensor_name") || "Unknown";

// Risposta JSON da inviare all'Arduino
msg.payload = {
    sensor : sensorName,
    value  : val
};

return msg;
```










