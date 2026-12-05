# TP 2 : Configuration et utilisation du protocole RDP

## Informations générales

- Etablissement : Ecole Supérieure Polytechnique de Dakar
- Département : Génie Informatique
- Formation : L3 GLSI-A
- Etudiant : Mohamadou Lamine DIOUF
- Enseignant : Dr GUEYE
- Matière : Services Réseaux Avancés
- Année académique : 2026/2027

## Introduction

RDP (Remote Desktop Protocol) est un protocole qui permet d'accéder au bureau d'un ordinateur à distance et de le contrôler depuis une autre machine.

L'objectif de ce TP est de configurer un serveur RDP sous Windows et d'étudier les différentes méthodes de connexion à distance depuis Windows, Linux et VirtualBox.

## Environnement de travail

Pour la réalisation de ce TP, nous avons utilisé :

- Windows 10 Professionnel
- Ubuntu
- VirtualBox 7.2.20
- Remmina 1.4.43
- Le client Bureau à distance de Windows

Les machines utilisent un réseau privé hôte de VirtualBox.

| Machine | Adresse IP |
|---|---|
| Windows physique | 192.168.56.1 |
| Ubuntu | 192.168.56.101 |

# Partie 1 : Activer le Bureau à distance sur le serveur Windows

## 1. Vérification de la version de Windows

Avant de configurer le serveur RDP, nous avons vérifié la version de Windows installée sur notre ordinateur.

La version utilisée est Windows 10 Professionnel, qui permet d'activer le Bureau à distance.

![Version de Windows](captures/01-version-windows.png)

## 2. Activation du Bureau à distance

Nous avons accédé aux paramètres de Windows, puis à la rubrique Système et Bureau à distance.

Nous avons ensuite activé le Bureau à distance.

![Activation du RDP](captures/02-activation-rdp.png)

Pour connaître l'adresse IP du serveur, nous avons utilisé la commande suivante dans CMD :

```cmd
ipconfig
```

L'adresse IP utilisée pour notre serveur est 192.168.56.1.

![Adresse IP du serveur](captures/03-adresse-ip-serveur.png)

## 3. Configuration de l'accès des utilisateurs

Nous avons créé un utilisateur local nommé rdp_client pour effectuer les tests de connexion à distance.

![Création de l'utilisateur](captures/04-creation-utilisateur-rdp.png)

Nous avons ensuite ajouté cet utilisateur à la liste des utilisateurs autorisés à accéder au Bureau à distance.

![Utilisateur autorisé](captures/05-utilisateur-rdp-autorise.png)

## 4. Configuration du pare-feu

Nous avons vérifié que les règles du Bureau à distance étaient activées dans le pare-feu Windows.

Les règles TCP et UDP permettent les communications nécessaires au fonctionnement de RDP.

![Configuration du pare-feu](captures/06-pare-feu-rdp.png)

Nous avons également vérifié le fonctionnement du service RDP avec les commandes suivantes :

```cmd
sc query TermService
qwinsta
netstat -ano | findstr :3389
```

Le serveur est en écoute sur le port 3389.

![Vérification du service RDP](captures/07-bis-verification-service-rdp.png)

# Partie 2 : Connexion au serveur RDP depuis un client Windows

## 1. Préparation du client Windows

Pour disposer d'un deuxième environnement Windows, nous avons créé une machine virtuelle dans VirtualBox.

La configuration de cette machine est la suivante :

- Nom : Windows-Client-RDP
- Système : Windows 10 Professionnel
- Mémoire RAM : 3072 Mo
- Nombre de processeurs : 2
- Disque dur virtuel : 50 Go

![Création de la machine virtuelle](captures/25-creation-vm-windows.png)

Nous avons configuré deux interfaces réseau :

- Une interface NAT.
- Une interface en réseau privé hôte pour communiquer avec le serveur Windows.

![Configuration réseau](captures/26-configuration-reseau-windows.png)

Nous avons ensuite lancé l'installation de Windows 10 dans la machine virtuelle.

![Installation de Windows](captures/27-installation-windows10.png)

## 2. Procédure de connexion au serveur

Pour ouvrir le client RDP de Windows, on utilise la commande suivante :

```cmd
mstsc
```

Dans le champ Ordinateur, on renseigne l'adresse du serveur :

```text
192.168.56.1
```

On utilise ensuite les identifiants du compte rdp_client pour effectuer la connexion.

## 3. Options de connexion

Le client Bureau à distance propose plusieurs paramètres dans la rubrique Afficher les options.

- Affichage : modification de la résolution et de la qualité des couleurs.
- Ressources locales : partage du presse-papiers, du son et des lecteurs.
- Expérience : adaptation de la qualité de connexion au réseau.

## 4. Contrôle à distance

Une fois la connexion établie, le client peut accéder au bureau du serveur et utiliser ses applications et ses fichiers.

L'installation de notre machine virtuelle Windows étant restée bloquée, ce test reste à valider. Le client Bureau à distance de Windows a cependant été utilisé avec succès dans la partie 4.

# Partie 3 : Connexion au serveur RDP depuis un client Linux

## 1. Installation de Remmina

Pour effectuer une connexion RDP depuis Ubuntu, nous avons utilisé Remmina.

Son installation a été réalisée avec les commandes suivantes :

```bash
sudo apt update
sudo apt install remmina remmina-plugin-rdp
```

![Installation de Remmina](captures/07-installation-remmina.png)

Nous avons vérifié la version installée avec la commande :

```bash
remmina --version
```

![Version de Remmina](captures/007-installation-remmina.png)

## 2. Test de connectivité

Avant de lancer la connexion, nous avons vérifié si le port RDP du serveur Windows était accessible depuis Ubuntu.

```bash
nc -vz -w 5 192.168.56.1 3389
```

Le test de connexion au port 3389 a réussi.

![Test de connectivité](captures/08-test-connectivite.png)

## 3. Configuration de Remmina

Nous avons lancé Remmina avec la commande suivante :

```bash
remmina
```

Nous avons créé un profil de connexion avec les paramètres suivants :

- Nom : Serveur Windows RDP
- Protocole : RDP
- Serveur : 192.168.56.1
- Utilisateur : rdp_client

![Configuration de Remmina](captures/09-configuration-remmina.png)

Lors de la connexion, Remmina a affiché le certificat du serveur Windows.

![Certificat RDP](captures/10-certificat-rdp.png)

## 4. Connexion au serveur Windows

Nous avons renseigné les identifiants de l'utilisateur rdp_client. Après l'authentification, Windows nous a demandé de confirmer le changement de session.

![Connexion RDP](captures/11-connexion-rdp-linux.png)

Nous avons également effectué des manipulations dans la session Windows de l'utilisateur rdp_client.

Les commandes suivantes permettent de vérifier l'identité de l'utilisateur et le nom de la machine :

```cmd
whoami
hostname
qwinsta
```

![Vérification de l'utilisateur](captures/12-verification-utilisateur.png)

Nous avons vérifié la configuration réseau avec :

```cmd
ipconfig
```

![Configuration IP](captures/12-bis-configuration-ip.png)

Nous avons utilisé le Bloc-notes pour créer un fichier de test.

![Test d'une application](captures/13-test-application.png)

Nous avons ensuite vérifié la présence du fichier dans le dossier TP_RDP.

![Manipulation des fichiers](captures/14-manipulation-fichiers.png)

Voici le bureau Windows de l'utilisateur rdp_client.

![Bureau Windows](captures/14-bis-bureau-windows.png)

Ces dernières manipulations ont été effectuées dans la session Windows de rdp_client. Elles ne permettent pas à elles seules de confirmer le contrôle du bureau depuis Remmina.

## 5. Vérification de l'authentification

Pour vérifier le résultat de la connexion, nous avons consulté les journaux du serveur Windows avec la commande suivante :

```cmd
wevtutil qe "Microsoft-Windows-TerminalServices-RemoteConnectionManager/Operational" /q:"*[System[(EventID=1149)]]" /c:3 /rd:true /f:text
```

![Authentification RDP](captures/16-authentification-rdp-reussie.png)

![Suite du résultat](captures/16-bis-biauthentification-rdp-reussie.png)

Les journaux indiquent que l'authentification de l'utilisateur rdp_client a réussi depuis l'adresse IP 192.168.56.101, qui correspond à notre machine Ubuntu.

L'authentification distante est donc confirmée. Le contrôle complet du bureau dans Remmina reste à vérifier.

# Partie 4 : Activation du service RDP sous VirtualBox

## 1. Installation de l'Extension Pack

Nous avons installé Oracle VirtualBox Extension Pack pour utiliser la fonctionnalité de Bureau à distance de VirtualBox.

Nous avons vérifié son installation avec la commande suivante :

```cmd
"C:\Program Files\Oracle\VirtualBox\VBoxManage.exe" list extpacks
```

![Installation de l'Extension Pack](captures/17-installation-extension-pack.png)

## 2. Configuration du serveur VRDP

Dans VirtualBox, nous avons sélectionné la machine Ubuntu2026, puis accédé à Configuration, Affichage et Bureau à distance.

Les paramètres utilisés sont :

- Serveur de bureau à distance : activé
- Port : 3390
- Méthode de sécurité : TLS
- Authentification : aucune

![Configuration du VRDP](captures/18-configuration-vrdp.png)

Nous avons choisi le port 3390 pour éviter un conflit avec le serveur RDP de Windows qui utilise le port 3389.

Comme aucune authentification n'est configurée, nous avons limité l'accès à la machine physique avec l'adresse 127.0.0.1.

```cmd
"C:\Program Files\Oracle\VirtualBox\VBoxManage.exe" modifyvm "Ubuntu2026" --vrde-address=127.0.0.1
```

Nous avons vérifié la configuration avec la commande suivante :

```cmd
"C:\Program Files\Oracle\VirtualBox\VBoxManage.exe" showvminfo "Ubuntu2026" | findstr /i VRDE
```

![Vérification de la configuration VRDP](captures/19-verification-configuration-vrdp.png)

## 3. Vérification du port

Après le démarrage de la machine Ubuntu, nous avons vérifié que le serveur était en écoute sur le port 3390.

```cmd
netstat -ano | findstr :3390
```

![Vérification du port 3390](captures/20-port-vrdp-ecoute.png)

Le résultat montre que le serveur est en écoute sur l'adresse 127.0.0.1 et le port 3390.

## 4. Connexion depuis Windows

Nous avons lancé le client Bureau à distance de Windows avec la commande :

```cmd
mstsc
```

Dans le champ Ordinateur, nous avons renseigné l'adresse suivante :

```text
127.0.0.1:3390
```

![Configuration du client Windows](captures/21-configuration-client-rdp-windows.png)

Lors de la connexion, Windows a affiché un avertissement concernant le certificat de sécurité de VirtualBox.

Nous avons accepté le certificat pour effectuer notre test local.

![Certificat VRDP](captures/22-certificat-vrdp.png)

La connexion nous a permis d'accéder au bureau de la machine virtuelle Ubuntu depuis le client RDP de Windows.

![Connexion à Ubuntu](captures/23-connexion-rdp-windows-vers-ubuntu.png)

## 5. Manipulation à distance

Pour vérifier le fonctionnement de la connexion, nous avons exécuté plusieurs commandes dans le terminal Ubuntu.

```bash
whoami
hostname
ip a
```

Nous avons ensuite créé un dossier et un fichier de test.

```bash
mkdir -p ~/TP_RDP
cd ~/TP_RDP
echo "Connexion RDP depuis Windows reussie" > test-rdp.txt
cat test-rdp.txt
ls -l
```

![Manipulation à distance](captures/24-manipulation-distante-ubuntu.png)

La création et la lecture du fichier ont réussi depuis le client Bureau à distance de Windows.

# Conclusion

Ce TP nous a permis de comprendre le fonctionnement du protocole RDP, de configurer un serveur Windows et de gérer les utilisateurs autorisés à accéder au Bureau à distance.

Nous avons également utilisé Remmina sous Linux et configuré le service VRDP de VirtualBox.

Les tests ont permis de confirmer l'authentification RDP depuis Ubuntu ainsi que le contrôle à distance de la machine virtuelle Ubuntu depuis Windows.
