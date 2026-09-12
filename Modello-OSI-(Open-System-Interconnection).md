Definisce e aiuta a capire _<ins>come i dati vengono trasferiti da un computer all’altro all’interno di una rete di computer</ins>_.\
Una **rete** è una combinazione di **hardware, software e cablaggio** che, insieme, permettono a più dispositivi di elaborazione di _comunicare_ tra loro.
**NIC - Network Interface Card**: scheda che connette **fisicamente** il dispositivo finale alla rete.\
Per poter comunicare correttamente tra dispositivi di diversi produttori/architettura (esempio: **Windows - Mac, x86-64 - armhf/arm64**) viene introdotto il modello ISO - OSI a 7 strati (1984):\
![Modello ISO/OSI](https://github.com/mrnightwatch1141/IIoT-School-Wiki/blob/main/gfx/imgs/OSI_Model.png)

Ogni _layer_ (strato) contiene una serie di protocolli che permettono lo sviluppo di **applicazioni network**.

# Layer Applicativo
Le applicazioni network come i **browser web** usano i protocolli di questo layer (come **HTTPS** o **HTTPS**) per navigare nel web. Nello specifico contiene i **protocolli** utilizzati per le comunicazioni processo a processo.\
esempi:\
**Sistema di nomi: DNS**\
**Configurazione host: DHCPv4, DHCPv6, SLAAC**\
**E-mail: SMTP, POP3, IMAP**\
**Trasferimento file: FTP, SFTP, TFTP**\
**Web e servizi web: HTTP, HTTPS, REST**\
**Terminali virtuali: SSH, TELNET**\
**Altri settori: FMTP, NFS, SNMP, IRC, NNTP**\

# Layer di presentazione
Riceve i dati dal livello applicativo, sotto forma di caratteri e numeri, e li converte in **linguaggio binario comprensibile alla macchina** _<ins>(linguaggio macchina)</ins>_. \
Ad esempio, una stringa che viene codificata in _**ASCII**_ viene convertita in **EBCDIC (Extended Binary Coded Decimal Interchange Code)**, che indica un sistema di codifica dell’informazione a 8 bit usato in numerosi sistemi operativi di produzione _**IBM**_.

## Compressione dei dati
Prima di trasmettere il dato, il livello di presentazione riduce il _**numero di bits**_ che vengono usati per rappresentare il dato nella forma originale effettuando quindi l'operazione di compressione del dato.\
Esempi di **algoritmi di compressione**: **DEFLATE** e **BZIP2** vengono adoperati per ridurre il consumo di banda della rete e migliorare la velocità di trasferimento dati poiché _“riducono”_ la dimensione del file.\

La **compressione del dato** può essere:\
1. _**Lossy**_: detta anche _**compressione dati con perdita**_ indica una classe di algoritmi di compressione dei dati che porta alla perdita di parte dell’informazione originale durante la fase di _**compressione o decompressione**_ dei dati che lo rappresentano.\
Utilizzata nello _**streaming dei media, telefonia**_;\

2. _**Lossless**_: detta anche **compressione dati senza perdita** indica una classe di algoritmi che **<ins>non</ins>** porta alla perdita di alcuna parte dell’informazione originale durante la fase di _**compressione o decompressione**_ dei dati stessi.\
Applicabile e conveniente per le immagini che contengono ampie aree di colori puri come **PNG, GIF, MNG e TIFF, testi o programmi**.\
(esempi: **Zip, Gzip, Bzip2, Rar, 7z**)

