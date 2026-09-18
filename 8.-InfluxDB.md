**InfluxDB** è un _sistema di gestione di database_ (**DBMS - DataBase Management System**) **open source** sviluppato dall'azienda **InfluxData, Inc** e può essere utilizzato gratuitamente. Nell'ambito del rilevamento di dati di misurazione mediante sensori, vengono raccolte in breve tempo grandi quantità di dati che devono essere elaborate insieme a un **timestamp** ossia il punto temporale della misurazione.

# Panoramica
InfluxDB è programmato nel **linguaggio di programmazione Google Go**, conosciuto anche come [**Golang**](https://go.dev/). Nella prima versione, per le interrogazioni di database esterni veniva utilizzato il linuguaggio di interrogazione **InfluxQL**, uno sviluppo proprietario del produttore.\
**InfluxDB 2.0** introduce il _nuovo linguaggio di programmazione_ **Flux**, che l'azienda _InfluxData_ pubblica come **open source** con la **licenza MIT** su **GitHub**.\
**Flux** è un linguaggio di scripting e interrogazione indipendente per **database di serie temporali (TSDB - Time Series DataBase)**. Può essere utilizzato dalla versione **InfluxDB 1.7** oppure anche in modo completamente indipendente o ancora in associazione a database di altri fornitori.\
**Flux** è ottimizzato per il processo **ETL (Extract, Transform, Load)** nei database e non è _retrocompatibile_ con il linguaggio di interrogazione **InfluxQL**, utilizzato in precedenza. Tuttavia, per i clienti preesistenti, il fornitore ha in previsione un _percorso di migrazione_ che consenta di tradurre anche il codice **InfluxQL in Flux**.

# Sintassi
La sintassi di **Flux** si basa sul flusso del linguaggio di programmazione ad alto livello e di scripting **JavaScript** ed è pertanto facile da apprendere e ampliabile con flessibilità.

# Compatibilità e casi di utilizzo
Il linguaggio **Flux** offre una compatibilità con diverse fonti di dati, ad esempio con l'utilizzo di **API** di fornitori di terze parti. Questo fa sì che Flux possa interagire con strumenti di analisi come **Jupyter** o come nel caso di [uno dei progetti](https://github.com/mrnightwatch1141/IIoT-School-Wiki/wiki/Progetto-n.1-:-Smart-Tank) di questa Wiki [Grafana](https://github.com/mrnightwatch1141/IIoT-School-Wiki/wiki/9.-Grafana). \
**InfluxDB** è concepito per i **Time Series Database (TSDB)** in cui vengono archiviate _serie temporali_. Questa tipologia di database viene impiegata per raccogliere e analizzare dati rilevati da sensori o protocolli con marche temporali (**Timestamp**) durante un determinato periodo di tempo. In questi database possono confluire milioni di record di dati, che creano un flusso di dati costante, come ad esempio l'**IoT o IIoT**.

# Caratteristiche chiave
## Bucket
I **bucket** sono una posizione denominata dove i dati delle _Time Series_ vengono conservati. Tutti i bucket possiedono un _**retention period**_, ovvero la durata di tempo durante la quale ogni punto dati viene memorizzato. InfluxDB elimina tutti i punti con timestamp precedenti al periodo di conservazione del bucket. Un bucket appartiene a un'organizzazione.

## Organization
Una organizzazione è una area di lavoro per un gruppo di utenti. Tutte le dashboard, tasks, buckets, membri ecc... appartengono ad una organizzazione.

# API Tokens
Gli **API Tokens di InfluxDB** garantiscono una transazione sicura tra InfluxDB e strumenti esterni come i client o le applicazioni. Un **token API** appartiene ad un specifico utente ed identifica i permessi InfluxDB all'interno dell'organization dell'utente.
## Initial operator Token
La prima volta che si inizializza InfluxDB, il setup crea una configurazione iniziale utente, organization, bucket e un Operator Token con accesso lettura/scrittura a tutte le organizzazioni.

# Configurazione iniziale
1. Inserire uno **Username** per l'utente iniziale;
2. Inserire una **Password** per l'utente;
3. Inserire il nome dell'**Organization** iniziale;
4. Inserire il nome del **Bucket* iniziale;
5. Cliccare **Continue**;
6. Copiare l'**Operator API Token** fornito e conservarlo in un posto sicuro come un **Password Manager**;
L'istanza di **InfluxDB** è ora pronta all'uso.