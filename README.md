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

## Cours 2

### 1. Preparer Active Directory and domains pour Exchange Server

1. Monter l'image ISO d'Exchange Server (clic droit sur l'ISO > Mount ISO)
2. Ouvrez l'invite de commande (CTRL + R > cmd)
```cmd
D:
```
>Remplacez 'D:' par la lettre attribuée à votre lecteur

2. Préparation du schéma Active Directory
```cmd
Setup.exe /IAcceptExchangeServerLicenseTerms_DiagnosticDataOff /PrepareSchema
```

3. Préparation de l'organisation Active Directory et de la forêt
```cmd
Setup.exe /IAcceptExchangeServerLicenseTerms_DiagnosticDataOff /PrepareAD /OrganizationName:"Shinedown"
```

4. Installation du rôle Mailbox
```cmd
Setup.exe /mode:Install /role:Mailbox /IAcceptExchangeServerLicenseTerms_DiagnosticDataOff /restart
```