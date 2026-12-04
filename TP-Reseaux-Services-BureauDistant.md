# TP Réseaux - Mise en place des protocoles

- SSH (Secure Shell)
- RDP (Remote Desktop Protocol)
- VNC et noVNC

**Réalisé par :** Mouhamadou Makhtar Diaw
**Classe :** L3-GLSI C

---

## Service n°1 : SSH (Secure Shell)

**Objectifs :**

- Installation de SSH (Client / Serveur)
- Connexion SSH
- Conception des clés de connexion
- Conception d'un tunnel de connexion

**Rappel :**

SSH (Secure Shell) est un protocole qui permet d'administrer à distance et d'établir un canal réseau chiffré et sécurisé entre deux machines (l'une cliente et l'autre serveur) à travers un réseau non sécurisé.

### Installation de SSH

L'installation du protocole SSH se fait principalement sur la machine serveur (la plupart des systèmes d'exploitation ont aujourd'hui OpenSSH client).

Pour ce TP, l'installation se fait sur une machine Linux qui joue le rôle de serveur.

- Après avoir mis à jour les paquets, installer OpenSSH server avec la commande ci-dessous :

```bash
sudo apt install openssh-server -y
```

*[Capture d'écran : sortie du terminal confirmant que openssh-server est déjà à la version la plus récente (1:9.6p1-3ubuntu13.20).]*

- Vérification de l'installation avec `apt policy` :

```bash
apt policy openssh-server
```

*[Capture d'écran : résultat de `apt policy openssh-server`, avec la version installée 1:9.6p1-3ubuntu13.20.]*

- Lancement d'OpenSSH serveur :

```bash
sudo systemctl enable ssh
sudo systemctl start ssh
sudo systemctl status ssh
```

*[Capture d'écran : statut du service ssh, `active (running)`, avec le message « Server listening on 0.0.0.0 port 22 » et « Server listening on :: port 22 ».]*

- Vérification du port 22 au niveau du serveur :

```bash
sudo ss -tlnp | grep 22
```

*[Capture d'écran : `sshd` écoute sur 0.0.0.0:22 et [::]:22.]*

### Connexion SSH

Pour la connexion entre la machine cliente et le serveur, celle-ci se fait en saisissant cette commande au niveau du client :

```bash
ssh nom_machine_serveur@adresse_ip_serveur
```

- Adresse IP du serveur (ici Linux) :

```bash
ip a
```

*[Capture d'écran : sortie de `ip a` affichant les interfaces réseau de la machine serveur.]*

- Connexion SSH :

*[Capture d'écran : connexion SSH réussie depuis le client.]*

### Conception des clés de connexion

Les clés de connexion SSH représentent un moyen d'authentification par cryptographie qui remplace les mots de passe traditionnels pour se connecter à un serveur distant.

Le concept est simple : sur la machine cliente, on génère une paire de clés composée d'une clé privée et d'une clé publique. On partage ensuite la clé publique avec le serveur. À chaque fois que l'on établit la connexion SSH, le serveur ne demande plus de mot de passe, et la connexion se fait instantanément.

- Génération de la paire de clés (ici la machine cliente est Ubuntu) :

Pour générer la paire de clés, on utilise la commande :

```bash
ssh-keygen -t ed25519
```

*[Capture d'écran : connexion SSH depuis un client Windows (OpenSSH) vers le serveur Ubuntu, avec l'empreinte de la clé du serveur acceptée.]*

- Partage de la clé publique :

> **NB :** Ici, comme la machine serveur sera Windows, le partage de la clé publique ne pourra pas se faire avec la commande `ssh-copy-id nom_serveur@IPserveur`. On utilise donc une autre commande appropriée :

```bash
cat ~/.ssh/id_ed25519.pub | ssh nom_serveur@IPserveur "more >> C:\ProgramData\ssh\administrators_authorized_keys"
```

*[Capture d'écran : tentatives de partage de la clé publique, dont certaines échouent avec « Accès refusé » avant la réussite de la commande.]*

### Conception du tunnel SSH

Un **tunnel SSH** (ou *SSH Port Forwarding*) consiste à faire passer un flux réseau classique (qui n'est pas forcément chiffré, comme une connexion à une base de données ou un site web interne) **à l'intérieur d'une connexion SSH déjà chiffrée**.

Pour la mise en place, on utilise la commande :

```bash
ssh -L port_locale:cible:port_serveur nom_serveur@IP_serveur
```

Exemple utilisé dans le TP :

```bash
ssh -L 3305:127.0.0.1:3307 "bmd tech"@192.168.1.4
```

*[Capture d'écran : établissement du tunnel SSH depuis un terminal Ubuntu vers le serveur Windows.]*

---

## Service n°2 : RDP (Remote Desktop Protocol)

**Objectifs :**

- Configuration du Bureau à distance sur Windows
- Connexion au serveur RDP depuis un client Windows
- Connexion à un serveur RDP depuis un client Linux

**Rappel :**

Le **service RDP** (*Remote Desktop Protocol*) est un protocole réseau développé par Microsoft qui permet de **prendre le contrôle graphique complet d'une machine distante** (un poste ou un serveur) à travers un réseau, comme si vous étiez assis devant son écran, avec votre clavier, votre souris et l'affichage de son bureau.

*[Capture d'écran : connexion à une base MariaDB depuis Windows, pour illustrer l'accès distant au serveur.]*

### Configuration du Bureau à distance sur le serveur Windows

- Spécifications du système : Windows 10 Professionnel, version 22H2, build 19045.6466, installé le 01/12/2024.
- Activation du Bureau à distance : option **Activé**.

*[Captures d'écran : spécifications Windows et page « Bureau à distance » des paramètres.]*

### Configuration de l'accès aux utilisateurs

- Le groupe « Utilisateurs du Bureau à distance » contient l'utilisateur `bmd tech`, qui dispose de l'accès.
- Les applications et fonctionnalités autorisées dans le pare-feu incluent « Bureau à distance » et « Bureau à distance (WebSocket) » sur les profils Privé et Public.

*[Captures d'écran : fenêtre « Utilisateurs du Bureau à distance » et liste des applications autorisées.]*

### Connexion au serveur RDP depuis un client Linux

*[Capture d'écran : session de Bureau à distance ouverte depuis une machine Ubuntu vers la machine Windows, à côté de la session Ubuntu locale.]*

---

## Service n°3 : VNC et noVNC

**Protocole VNC**

**Rappel :**

**VNC** (*Virtual Network Computing*) et **noVNC** sont des solutions d'accès et de contrôle **graphique** à distance, particulièrement utilisées sous Linux, dans la virtualisation, les environnements cloud ou les plateformes de TP.

### Partie 1 : Installation et configuration

- Mise à jour de la machine :

```bash
sudo apt update && sudo apt upgrade -y
```

*[Capture d'écran : mise à jour des paquets Ubuntu.]*

- Installation du serveur VNC :

```bash
sudo apt install tigervnc-standalone-server -y
```

- Initialisation et arrêt du serveur VNC :

```bash
vncserver :2
vncserver -kill :2
```

- Personnalisation du fichier de configuration :

```bash
nano ~/.config/tigervnc/xstartup
```

Contenu utilisé dans le TP :

```sh
#!/bin/sh
unset SESSION_MANAGER
unset DBUS_SESSION_BUS_ADDRESS
exec dbus-launch --exit-with-session gnome-session
```

Rendre le fichier exécutable :

```bash
chmod +x ~/.config/tigervnc/xstartup
```

- Relancement du serveur :

```bash
vncserver :2
```

*[Capture d'écran : sortie de la commande, indiquant le serveur « Xtigervnc » sur le port 5902 pour le display :2, puis les journaux de démarrage de la session.]*

### Partie 2 : Connexion depuis une machine cliente (Windows)

- Installation du client VNC : TigerVNC Viewer, téléchargé depuis SourceForge (version 1.16.2).

*[Capture d'écran : page de téléchargement de TigerVNC sur SourceForge.]*

- Connexion au serveur :

*[Capture d'écran : connexion au serveur `makhtar-Ubuntu1:2` depuis TigerVNC Viewer, avec affichage de la configuration réseau (`ip a`) et du journal `/var/log/auth.log` côté serveur.]*

- Sécurisation avec un tunnel SSH (*Local Port Forwarding*) :

```bash
ssh -L 5901:127.0.0.1:5902 makhtardiaw@172.25.110.174
```

Cette commande redirige le port local 5901 vers le port 5902 du serveur, à travers la connexion SSH chiffrée. Le client VNC se connecte ensuite à `127.0.0.1::5901`.

*[Capture d'écran : fenêtre TigerVNC Viewer avec le serveur `127.0.0.1::5901`, puis le bureau distant ouvert.]*

### Protocole noVNC

**Rappel :**

noVNC n'est pas un protocole différent de VNC : c'est un **client VNC écrit en HTML5 / JavaScript** qui fonctionne directement dans un navigateur web.

### Partie 3 : Installation et lancement de noVNC

- Clonage du dépôt Git :

```bash
sudo git clone https://github.com/novnc/noVNC.git
```

*[Capture d'écran : sortie du clonage du dépôt noVNC dans `/opt`.]*

- Installation de Websockify :

```bash
sudo apt install python3-pip -y
sudo apt install websockify novnc
```

*[Captures d'écran : installation des paquets `python3-pip`, `websockify` et `novnc`.]*

- Lancement de Websockify :

```bash
websockify --web /usr/share/novnc/ 6080 localhost:5902
```

Résultat attendu :

```
WebSocket server settings:
  - Listen on :6080
  - Web server. Web root: /usr/share/novnc
  - No SSL/TLS support (no cert file)
  - proxying from :6080 to localhost:5902
```

- Sécurisation du trafic avec un tunnel SSH :

```bash
ssh -L 6081:127.0.0.1:6080 makhtardiaw@172.25.110.174
```

- Connexion depuis le navigateur via localhost :

Ouvrir dans le navigateur l'adresse suivante, puis cliquer sur **Connecter** :

```
http://localhost:6081/vnc.html
```

*[Captures d'écran : page d'accueil de noVNC avec le bouton « Connecter », puis le bureau de la machine Ubuntu affiché dans le navigateur.]*
