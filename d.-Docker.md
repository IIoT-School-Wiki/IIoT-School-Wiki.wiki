**Docker** è un popolare _software libero (open source)_ che usufruisce la **virtualizzazione a livello di sistema operativo** per eseguire applicazioni in ambienti isolati chiamati **container**.

# Container
I **container Docker** sono una estensione del _sistema operativo_. Sono paragonabili a delle _"scatole"_ leggere che racchiudono una applicazione insieme a tutto ciò di cui ha bisogno (codice, librerie, file di configurazione).
## Immagini
I container possono basarsi sulle **immagini** ossia dei _modelli immutabili_ che fungono da progetti base per creare i **container**.

# Docker vs Macchine virtuali
A differenza delle macchine virtuali tradizionali, i **container** non duplicano l'intero sistema operativo, ma condividono il **kernel (il nucleo del sistema operativo)** del sistema host, risultando molto più veloci ed efficienti.

# Installazione su sistemi Debian GNU/Linux e simili
**NOTA**: Identificare prima la distrubuzione Linux in utilizzo con uno dei seguenti comandi:
```bash
$ cat /proc/version
$ uname -a
```
Per installare **Docker** ed il relativo plugin **docker compose** è possibile seguire i seguenti passaggi:
1. Impostare la repository **apt** di Docker:
```bash
# Add Docker's official GPG key:
sudo apt update
sudo apt install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# Add the repository to Apt sources:
sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/debian
Suites: $(. /etc/os-release && echo "$VERSION_CODENAME")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF

sudo apt update
```
2. Installare i pacchetti Docker:
```bash
$ sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```
3. Verificare lo stato del servizio Docker:
```bash
$ sudo systemctl status docker
```
**Se non è attivo:**
```bash
$ sudo systemctl enable docker
```
4. Testare il funzionamento attraverso l'immagine _hello-world_:
```bash
$ sudo docker run hello-world
```

# Subnet Docker
Per impostazione predefinita, i **container Docker** hanno la rete abilitata e possono stabilire connessioni in uscita. Tuttavia, i container **non** possiedono informazioni sulla tipologia di rete a cui è associata. Un container visualizza soltanto una **interfaccia di rete con un indirizzo IP, un gateway, una tabella di routing, un server DNS, e altre informazioni relative al networking**.\
Quando l'**engine Docker** si avvia su Linux per la prima volta, possiede una rete integrata chiamata rete _"default bridge"_. Le reti Docker possono usare una subnet configurata esplicitamente dall'utente o usufruire di una allocata automaticamente dalle pool predefinite.