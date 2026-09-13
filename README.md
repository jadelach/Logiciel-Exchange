# Logiciel Exchange

---

## Cours1
#### Installation et Configuration de Microsoft Exchange Server 2019


## Prérequis Systèmes & Logiciels

* **Machines virtuelles requises :**
  * 2x Windows Server 2019 (pour le contrôleur de domaine et le serveur Exchange)
  * 1x Windows 10 ou Windows 11 (Poste client)
* **Logiciels & ISOs :**
  * ISO Microsoft Exchange Server 2019
  * VMware Tools (installé sur toutes les VMs)


## Architecture Réseau et Infrastructure Active Directory

### 1. Plan d'adressage IP & Topologie

* Domaine Active Directory : **SD6.com**
* Lier **winEX** et **winClient** au domaine.
* DNS Principal : Doit pointer vers l'adresse IP de **winAD** (`10.168.151.1`) sur tous les hôtes du lab.

| Nom de la machine | Adresse IP / Masque | Rôle / Description |
| :--- | :--- | :--- |
| winAD | `10.168.151.1/24` | Contrôleur de Domaine (DC) & Serveur DNS |
| winEX | `10.168.151.2/24` | Serveur Microsoft Exchange 2019 |
| winClient | `10.168.151.3/24` | Poste client (Windows 10/11) |

> **Note Réseau :** Ajoutez une seconde carte réseau en mode NAT sur winEX pour garantir l'accès à Internet et renommez vos interfaces (Private et Internet) afin de les différencier facilement.


### 2. Comptes Utilisateurs Active Directory

Les comptes utilisateurs suivants doivent être créés dans le domaine SD6.com :

* **Brent Smith** (bsmith) : Doit être ajouté au groupe Administrateurs locaux sur la machine **winClient** (via la console *mmc* -> *Utilisateurs et groupes locaux* -> *Groupes* -> *Administrateurs* -> *Ajouter bsmith*).
* **Eric Bass** (ebass)
* **Zach Myers** (zmyers)


### 3. Concepts Clés Exchange Server 2019

**Que signifie "CU14" dans `ExchangeServer2019-x64-cu14.iso` ?**
CU signifie **Cumulative Update**. Il s'agit d'une mise à jour cumulative regroupant tous les correctifs de sécurité, d'erreurs et d'améliorations publiés jusqu'à sa date de sortie.

**Quelle est la différence entre CU14 et CU15 ?**
* **CU14** est l'une des dernières mises à jour cumulatives traditionnelles pour Exchange 2019.
* **CU15** prépare Exchange Server 2019 à la transition vers **Exchange Subscription Edition (Exchange SE)**, qui remplace les versions *on-premises* basées sur des CU vers un modèle de mises à jour continues.

**Pourquoi installer Exchange avec un compte Domain Admin ?**
L'installation d'Exchange Server doit obligatoirement être exécutée par un Administrateur du domaine, car le processus d'installation modifie la structure du schéma d'AD. Un simple administrateur local n'a pas les privilèges requis dans AD pour exécuter ces modifications.


### 4. Prérequis logiciels pour Exchange Server 2019

Avant de lancer le programme d'installation d'Exchange 2019, téléchargez et installez les composants suivants :

1. **Visual C++ Redistributable Package for Visual Studio 2013**  
   [Télécharger Microsoft Visual C++ 2013](https://www.microsoft.com/en-ca/download/details.aspx?id=40784)
2. **Unified Communications Managed API 4.0 Runtime**  
   [Télécharger UCMA 4.0](https://www.microsoft.com/en-us/download/details.aspx?id=34992)
3. **IIS URL Rewrite Module 2.1**  
   [Télécharger IIS URL Rewrite](https://www.iis.net/downloads/microsoft/url-rewrite)
4. **.NET Framework 4.8 Runtime**  
   [Télécharger .NET Framework 4.8](https://dotnet.microsoft.com/en-us/download/dotnet-framework/net48)


### 5. Commandes d'installation PowerShell

Ouvrez une session **PowerShell en mode Administrateur** sur le serveur `winEX` et exécutez les commandes suivantes pour installer les fonctionnalités Windows Server nécessaires.

**Outils d'administration Active Directory (RSAT)**
```powershell
Add-WindowsFeature RSAT-ADDS-Tools
```
> RSAT‑ADDS‑Tools installe tous les outils nécessaires pour administrer AD depuis un poste Window sans devoir se connecter directement au contrôleur de domaine.

**Rôles et fonctionnalités Windows Server pour Exchange 2019**
``` powershell
Install-WindowsFeature RPC-over-HTTP-proxy, RSAT-Clustering, RSAT-Clustering-CmdInterface, RSAT-Clustering-Mgmt, RSAT-Clustering-PowerShell, Web-Mgmt-Console, WAS-Process-Model, Web-Asp-Net45, Web-Basic-Auth, Web-Client-Auth, Web-Digest-Auth, Web-Dir-Browsing, Web-Dyn-Compression, Web-Http-Errors, Web-Http-Logging, Web-Http-Redirect, Web-Http-Tracing, Web-ISAPI-Ext, Web-ISAPI-Filter, Web-Lgcy-Mgmt-Console, Web-Metabase, Web-Mgmt-Console, Web-Mgmt-Service, Web-Net-Ext45, Web-Request-Monitor, Web-Server, Web-Stat-Compression, Web-Static-Content, Web-Windows-Auth, Web-WMI, Windows-Identity-Foundation, NET-WCF-HTTP-Activation45
```

---

### 6. Installer Office sur winClient**

1. Rendez-vous sur le site de [Microsoft Office 365](https://www.microsoft.com/fr-fr/microsoft-365/download-office).
2. Installez le logiciel.
3. Connectez-vous avec vos identifiants.


Sur WinEX: dans Edge:
https://winex/ecp
Ajouter un CNAME dans votre serveur DNS qui va pointer vers le serveur Exchange nommé mail.
Essayer maintenant: https://mail.sd5.com

Sur votre serveur DNS (généralement votre contrôleur de domaine ou le rôle DNS), ouvrez le gestionnaire DNS Manager.

Déroulez votre zone de recherche directe (ex: sd5.com).

Faites un clic droit sur la zone et choisissez Nouvel alias (CNAME)... (New Alias).

Remplissez les champs :

Nom de l'alias (Alias name) : mail

Nom de domaine complet (FQDN) de l'hôte cible : Entrez le nom de votre serveur Exchange (ex: WinEX.SD6.com ou le nom d'hôte complet de votre machine Exchange).

https://www.petenetlive.com/KB/Article/0000862
probleme: To use Microsoft Outlook Web App, browser settings must allow scripts to run. For information about how to allow scripts, consult the Help for your browser. If your browser doesn’t support scripts, you can download Microsoft Internet Explorer for access to Outlook Web App.
## Cours 2

### 1. Préparer Active Directory et les domaines pour Exchange Server

1. Monte l'image ISO d'Exchange Server (clic droit sur l'ISO > *Mount*).
2. Ouvre l'invite de commande (`CTRL + R` > `cmd`) :
```cmd
D:
```
> Remplace « D: » par la lettre attribuée à ton lecteur.

3. Prépare le schéma Active Directory :
```cmd
Setup.exe /IAcceptExchangeServerLicenseTerms_DiagnosticDataOff /PrepareSchema
```

4. Prépare l'organisation Active Directory et la forêt :
```cmd
Setup.exe /IAcceptExchangeServerLicenseTerms_DiagnosticDataOff /PrepareAD /OrganizationName:"Shinedown"
```

5. Installe le rôle *Mailbox* :
```cmd
Setup.exe /mode:Install /role:Mailbox /IAcceptExchangeServerLicenseTerms_DiagnosticDataOff /restart
```

**Je ne me fie jamais uniquement au message « Setup completed successfully ».** 
Comment prouver qu'une installation Exchange est réellement saine et opérationnelle ?

* **Vérifier l'Observateur d'événements (Event Viewer) :** `Windows + R`, puis tape `eventvwr.msc`. 
  * *Journaux Windows > Application :* C'est ici que se trouvent la majorité des événements Exchange.
  * *Journaux des applications et des services > MSExchange Management :* Contient les détails des exécutions de commandes.
* **Vérifier le fichier `ExchangeSetup.log` :** Situé dans `C:\ExchangeSetupLogs\ExchangeSetup.log`.
* **Vérifier l'état des services Exchange :** Je m'assure qu'ils fonctionnent (en sachant que certains sont arrêtés par défaut et que c'est tout à fait normal) :
  * *IMAP4 et IMAP4 Backend*
  * *POP3 et POP3 Backend*
  Ces services sont arrêtés par défaut car ce sont des protocoles de messagerie hérités qui ne sont pas nécessaires au fonctionnement normal d'Exchange.
  * *Extension for Windows Server Backup :* Utilisé seulement lorsqu'on effectue des sauvegardes Exchange compatibles avec Windows Server Backup.

---

### 2. Installer les dernières CU (Cumulative Updates)

1. Je vérifie la version actuelle dans l'**Exchange Management Shell** :
   ```powershell
   Get-ExchangeServer | Format-List Name,AdminDisplayVersion
   ```
2. Je télécharge la dernière CU.
3. Je monte l'ISO et lance la mise à niveau :
   ```powershell
   Mount-DiskImage Exchange2019-x64-CU15.iso
   Install-WindowsFeature NET-WCF-Pipe-Activation45
   F:\Setup.exe /Mode:Upgrade /IAcceptExchangeServerLicenseTerms_DiagnosticDataoff
   Restart-Computer
   ```
4. Je vérifie à nouveau l'Observateur d'événements et le fichier `ExchangeSetup.log`.

---

### 3. Durcissement réseau et Dual Home (Multirésidence)

Lorsque j'utilise Exchange en *Dual Home* (avec deux cartes réseaux), le problème ne vient pas d'IPv6 en soi, mais d'un routage IPv4/IPv6 mal maîtrisé. 

Sur la carte **« Internet »**, je désactive les éléments suivants pour isoler hermétiquement l'interface publique des protocoles de partage et de découverte internes :
* *Client for Microsoft Networks*
* *File and Printer Sharing for Microsoft Networks*
* *LMHosts lookup*
* *NetBIOS over TCP/IP*
* *Register this connection's addresses in DNS* (dans les propriétés TCP/IPv4 de la carte réseau).

Pour désactiver ces derniers sous Windows Server :
1. Dans la liste des protocoles, je double-clique sur **Protocole Internet version 4 (TCP/IPv4)** puis sur **Avancé**.
2. **Pour LMHosts lookup**: Je vais dans l'onglet **WINS** et je décoche **Activer la recherche LMHOSTS** (Enable LMHOSTS lookup).
2. **Pour NetBIOS :** Je vais dans l'onglet **WINS** et je coche **Désactiver NetBIOS sur TCP/IP**.
3. **Pour l'enregistrement DNS :** Je vais dans l'onglet **DNS** et je décoche **Enregistrer les adresses de cette connexion dans le DNS**.

---

### 4. Commandes utiles (Exchange Management Shell)

Pour lister les informations essentielles sur tous les serveurs Microsoft Exchange de mon organisation :
```powershell
Get-ExchangeServer | FT Name, ServerRole, admindisplayversion, edition -auto
```

---

### 5. Résolution du problème d'accès Web et CNAME

Lorsque j'essaie d'accéder à `https://winex/ecp`, je peux rencontrer le problème suivant :

> *To use Microsoft Outlook Web App, browser settings must allow scripts to run. For information about how to allow scripts, consult the Help for your browser. If your browser doesn’t support scripts, you can download Microsoft Internet Explorer for access to Outlook Web App.* ([Solution sur PeteNetLive](https://www.petenetlive.com/KB/Article/0000862))

Utiliser un nom propre :
1. Sur mon serveur DNS, j'ouvre le gestionnaire **DNS Manager**.
2. Je déroule ma zone de recherche directe (`sd6.com`).
3. Je fais un clic droit sur la zone et je choisis **Nouvel alias (CNAME)...**.
4. Je configure l'alias :
   * **Nom de l'alias :** `mail`
   * **Nom de domaine complet (FQDN) de l'hôte cible :** Je pointe vers le nom de mon serveur Exchange (`WinEX.sd6.com`).
5. J'essaie ensuite d'accéder à l'adresse : `https://mail.sd5.com/ecp` (ou `/owa`).
6. Créer un MX record dans la zone `sd6.com` pour `WinEX.sd6.com`