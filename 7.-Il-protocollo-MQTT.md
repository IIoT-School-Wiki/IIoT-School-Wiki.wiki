**MQTT (Message Queuing Telemetry Transport)** è un protocollo di **messaggistica** leggero basato sul paradigma _publish-subscribe_, progettato per dispositivi **IoT** con risorse e larghezza di banda limitate e posizionato in cima alla **pila TCP/IP**.\
Il protocollo è stato inventato nel 1999 da **Andy Stanford-Clark** di **IBM**, e **Arlen Nipper** di **Cirrus Link Solutions**.

# Funzionamento
- **Publisher (mittente)**: dispositivo o sensore che genera o invia i dati a un argomento (**topic**) specifico;
- **Subscriber (destinatario)**: applicazione o il dispositivo che si iscrive a un argomento per ricevere i relativi messaggi di interesse;
- **Broker (server intermediario)**: riceve, gestisce e smista tutti i messaggi pubblicati dal **Publisher** e li smista selettivamente ai rispettivi **Subscriber** in base agli argomenti (_topic_).
![Schema MQTT](https://github.com/mrnightwatch1141/IIoT-School-Wiki/blob/main/gfx/imgs/MQTT_protocol_example_without_QoS.svg.webp)

# Caratteristiche principali
- **Leggerezza**: richiede pochissima memoria ed energia;
- **QoS (Quality of Service)**: offre _tre_ livelli di qualità del servizio **(0, 1 e 2)**;
- **Indipendenza**: disaccoppia mittente e destinatario nel tempo e nello spazio;
- **Porte TCP e UDP**: secondo lo _IANA (Internet Assigned Numbers Authority)_ le porte TCP e UDP ufficiali per comunicare ad un **server MQTT** sono la porta _8883_ per i collegamenti **TLS (Transport Layer Security)** e la porta _1883_ per i collegamenti **in chiaro**.

# Livelli di QoS
I **livelli di QoS** in MQTT definiscono l'accordo tra il **client** e il **broker** per garantire la consegna di un messaggio. Più è alto il livello, maggiore è la certezza della consegna, ma aumentano anche il traffico di rete e il lavoro per i dispositivi.
- **QoS 0, _At most one_**: il messaggio viene inviato una sola volta. Può andare perduto se la connessione si interrompe. L'**overhead** di rete è _minimo_ poiché non vi è nessun flag di conferma. Il mittente invia il messaggio e NON riceve conferma di ricezione. I casi d'uso ideali sono per i dati relativi ai **sensori frequenti** e non critici (es. temperatura ogni minuto);
- **QoS 1, _At least once_**: il messaggio viene consegnato sicuramente, ma potrebbero verificarsi dei duplicati se la conferma di ricezione originale è andata persa nella rete. L'**overhead** è _medio_ poiché richiede una conferma **PUBACK (PUBlisher ACKnowledgement)**. Il mittente invia il messaggio e aspetta una risposta **PUBACK** dal ricevente e se non la riceve entro un certo tempo, invia di nuovo il messaggio. I casi d'uso ideali sono per le notifiche di stato importanti dove il duplicato non crea problemi;
- **QoS 2, _Exactly once_**: il messaggio viene consegnato una e una sola volta, senza duplicati. In questo caso, l'**overhead** è _massimo_ in quanto richiede un **Handshake a 4 passaggi PUBLISH -> PUBREC -> PUBREL -> PUBCOMP** per garantire la corretta ricezione del messaggio e che il mittente e il destinatario sappiano che la transazione è completata. I casi di impiego sono i sistemi di pagamento, automazioni critiche o comandi di accensione/spegnimento.

# Four-Step Handshake in MQTT
1. **PUBLISH**: il mittente trasmette un **pacchetto PUBLISH** contenente il messaggio e un identificatore univoco del pacchetto al destinatario e poi attende per una conferma di ricezione;
2. **PUBREC (PUBlish RECeived)**: il destinatario riceve il messaggio, conserva l'identificatore del pacchetto e risponde con un **pacchetto PUBREC** per confermare l'avvenuta ricezione. Il mittente può successivamente scartare il **pacchetto PUBLISH** originale;
3. **PUBREL (PUBlish RELease)**: il mittente risponde con un **pacchetto PUBREL**, segnalando che ha ricevuto il **PUBREC** e che è pronto per completare la transazione. Il record dell'identificativo del pacchetto del destinatario può essere rilasciato;
4. **PUBCOMP (PUBlish COMplete)**: il destinatario finalizza il processo inviando un **pacchetto PUBCOMP** al mittente, confermando che il messaggio è stato pienamente processato è che l'handshake è stato completato.

# Connessione MQTT
I client e i broker iniziano a comunicare utilizzando una connessione MQTT:
- I client iniziano la **connessione** inviando un messaggio **CONNECT** al **broker MQTT**;
- Il broker conferma che è stata stabilita una connessione rispondendo con un messaggio **CONNACK**;

# Argomento o Topic MQTT
Il **Topic** si riferisce alle parole chiave che il **broker MQTT** utilizza per filtrare i messaggi per i client **MQTT**. Gli argomenti sono organizzati in modo gerarchico, come una directory di file o cartelle, dei veri e propri canali testuali organizzati.\
Esempi:\
casamia/primopiano/soggiorno\
oppure\
**milesight/uplink/$deveui** --> in questo caso specifico **$deveui** indica un identificatore univoco a 64-bit assegnato dal produttore per identificare univocamente il dispositivo o sensore.

# Pubblicazione MQTT
I client MQTT pubblicano messaggi che contengono l'argomento e i dati in formato **byte**. Il client determina il formato dei dati, ad esempio **dati di testo, dati binari, XML (Extensible Markup Language) o file JSON (JavaScript Object Notation)**.

# Sottoscrizione MQTT
I client MQTT inviano un messaggio **SUBSCRIBE** al **broker MQTT**, per ricevere messaggi sugli argomenti (o topic) di interesse. Ogni messaggio contiene un identificatore **unico** e un **elenco di sottoscrizioni**.

# Sicurezza MQTT
La comunicazione MQTT utilizza il protocollo **SSL (Secure Sockets Layer)** per proteggere i dati sensibili trasmessi dai dispositivi **IoT**. È possibile implementare l'**identità**, l'**autenticazione** e l'**autorizzazione** tra i client e i broker utilizzando **certificati SSL e/o password**.\
Il broker MQTT in genere autentica i client utilizzano le loro password e gli identificatori unici che assegna a ciascun client. Nella maggior parte delle implementazioni, il client autentica il server con certificati o ricerche DNS. È inoltre possibile implementare protocolli di crittografia con MQTT. 