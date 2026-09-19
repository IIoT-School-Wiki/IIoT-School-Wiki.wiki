Il **protocollo HTTP (HyperText Transfer Protocol)** è il protocollo applicativo che permette la trasmissione di informazioni e pagine web su **Internet**. Le specifiche sul protocollo sono gestite dal **World Wide Web Consortium (W3C)**.

# Funzionamento
L'**HTTP** è un protocollo che lavora con una architettura di tipo _client/server_.

## Modello Client-Server
Il **client** (come ad esempio il browser Chrome o Firefox) invia una _richiesta_ (**HTTP _requests_**) al **server** dove si trova il sito web. Il **server** elabora la _richiesta_ e restituisce una _risposta_ (**HTTP _responses_**), come una pagina **HTML** o un contenuto **ipermediale**. Un **server HTTP** generalmente resta in ascolto delle richieste dei client sulla **porta TCP** _80_.

## Stateless
**HTTP** differisce da altri protocolli di **livello 7 (modello ISO/OSI)** come **FTP (File Transfer Protocol)** vengano generalmente _chiuse_ una volta che una o più richieste siano state soddisfatte.\
Questo comportamento rende il **protocollo HTTP** ideale per il **World Wide Web**, in cui le pagine molto spesso contengono dei _collegamenti (link)_ a pagine ospitate da altri **server** diminuendo il quantitativo di connessioni attive limitandole a quelle effettivamente necessarie con un conseguente aumento di efficienza (minor carico e occupazione) sia sul client che sul server. \
Talvolta però, pone dei problemi agli sviluppatori web, perché la natura **stateless (senza stato)** della sessione di navigazione costringe a utilizzare dei metodi alternativi tipicamente basati sui **cookie** per conservare lo stato (valori di sessione) dell'utente.

## HTTP Request
Il messaggio di richiesta è composto da _quattro parti_:
- **request line**: composta da un _metodo_, **URI (Universal Resource Identifier, l'oggetto della richiesta)** e versione del protocollo. Il metodo può essere uno dei seguenti:
    - **GET** --> per ottenere il contenuto della risorsa indicata come **URI**;
    - **POST** --> per inviare informazioni al server (come ad esempio i dati di un **form**. In questo caso l'**URI** indica cosa si sta inviando e il **body** ne indica il contenuto;
    - **HEAD** --> restituisce solo i campi dell'header;
    - **PUT**;
    - **DELETE**;
    - **PATCH**;
    - **TRACE**;
    - **OPTIONS**;
    - **CONNECT**.
- **header** (informazioni aggiuntive);
- **riga vuota** (**CRLF** --> _Carriege Return e Line Feed_);
- **body** (corpo del messaggio).
### Gli header della request
I più comuni sono:
- **Host**: nome del **server** a cui si riferisce l'**URL**;
- **User-Agent**: identificazione del tipo di client;
- **Cookie**: utilizzati dalle applicazioni web per archiviare e recuperare informazioni a lungo termine sul lato client. Spesso usati per memorizzare **token di autenticazione** o per **tracciare le attività dell'utente**.

## HTTP Response
Il messaggio di risposta è composto da _quattro parti_:
- **riga di stato**: riporta un codice a tre cifre catalogato come segue:
   - _1xx_: Informational (messaggi informativi);
   - _2xx_: Successful (la richiesta è stata soddisfatta);
   - _3xx_: Redirection;
   - _4xx_: Client error;
   - _5xx_: Server error.
- **sezione header**;
- **riga vuota** (**CRLF** --> _Carriege Return e Line Feed_);
- **body** (corpo del messaggio).
### Gli header della response
I più comuni sono:
- **Server**: Indica il tipo e la versione del server. Equivalente dell'header di richiesta **User-Agent**;
- **Content-Type**: Indica il tipo di contenuto restituito.
**NOTA**: in genere i browser aggiungono l'_header_ **Accept-Encoding** per specificare la possibilità i ricevere la risposta in formato compresso (es. **gzip, deflate**).
