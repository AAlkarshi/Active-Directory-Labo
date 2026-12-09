# TP01 – Installation et configuration d'Active Directory

## 1. Présentation du TP

Ce premier TP consiste à installer et configurer un environnement Active Directory à l'aide de Windows Server 2022.

L'objectif est de mettre en place un contrôleur de domaine, de créer un domaine Active Directory, de configurer le service DNS et de préparer l'infrastructure pour l'administration centralisée des postes et des utilisateurs.

## 2. Objectifs

- Installer Windows Server 2022 sur une machine virtuelle.
- Configurer le nom et l'adresse IP du serveur.
- Installer le rôle Active Directory Domain Services (AD DS).
- Promouvoir le serveur en contrôleur de domaine.
- Créer un nouveau domaine Active Directory.
- Configurer et vérifier le service DNS.
- Préparer un poste Windows 11 pour rejoindre le domaine.
- Vérifier le fonctionnement de l'infrastructure avec PowerShell.

## 3. Environnement technique

### Machines virtuelles

| Machine | Système d'exploitation | Nom | Adresse IPv4 |
|---|---|---|---|
| Serveur | Windows Server 2022 | SERVER-DC-01 | 192.168.10.254 |
| Client | Windows 11 | PC-01 | 192.168.10.10 |

### Configuration du domaine

| Paramètre | Valeur |
|---|---|
| Domaine DNS | vartup.local |
| Nom NetBIOS | VARTUP |
| Contrôleur de domaine | SERVER-DC-01 |
| Serveur DNS | 192.168.10.254 |
| Réseau | 192.168.10.0/24 |
| Hyperviseur | Oracle VirtualBox |

## 4. Architecture du laboratoire

```text
              LABORATOIRE ACTIVE DIRECTORY
                         |
                  Domaine VARTUP.LOCAL
                         |
                  SERVER-DC-01
                 Windows Server 2022
                 IP : 192.168.10.254
                         |
                +--------+--------+
                |                 |
              AD DS              DNS
                |                 |
                +--------+--------+
                         |
                       PC-01
                     Windows 11
                  IP : 192.168.10.10
                         |
                  Domaine VARTUP
```

## 5. Étape 1 – Configuration du serveur

### 5.1 Vérifier la configuration réseau

Commande :

```powershell
ipconfig /all
```

Afficher les interfaces réseau :

```powershell
Get-NetAdapter
```

Afficher les adresses IPv4 :

```powershell
Get-NetIPAddress -AddressFamily IPv4
```

### 5.2 Configurer une adresse IP statique

Identifier le nom de l'interface :

```powershell
Get-NetAdapter
```

Configurer l'adresse IP du serveur :

```powershell
New-NetIPAddress `
-InterfaceAlias "Ethernet" `
-IPAddress 192.168.10.254 `
-PrefixLength 24
```

Configurer le DNS local :

```powershell
Set-DnsClientServerAddress `
-InterfaceAlias "Ethernet" `
-ServerAddresses 127.0.0.1
```

Vérifier la configuration :

```powershell
ipconfig /all
```

### 5.3 Renommer le serveur

```powershell
Rename-Computer -NewName "SERVER-DC-01" -Restart
```

## 6. Étape 2 – Installation du rôle Active Directory

Installer le rôle AD DS :

```powershell
Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
```

Vérifier l'installation :

```powershell
Get-WindowsFeature AD-Domain-Services
```

## 7. Étape 3 – Création du domaine Active Directory

Promouvoir le serveur en contrôleur de domaine et créer une nouvelle forêt :

```powershell
Install-ADDSForest `
-DomainName "vartup.local" `
-DomainNetbiosName "VARTUP" `
-InstallDNS
```

Cette opération permet de :

- Créer le domaine `vartup.local`.
- Créer une nouvelle forêt Active Directory.
- Définir le nom NetBIOS `VARTUP`.
- Installer le service DNS.
- Promouvoir le serveur en contrôleur de domaine.

Un mot de passe DSRM est demandé pendant la configuration.

Le serveur redémarre automatiquement après la promotion.

## 8. Étape 4 – Vérification d'Active Directory

### 8.1 Vérifier les informations du domaine

```powershell
Get-ADDomain
```

### 8.2 Vérifier les informations de la forêt

```powershell
Get-ADForest
```

### 8.3 Identifier le contrôleur de domaine

```powershell
Get-ADDomainController -Filter *
```

### 8.4 Vérifier les services

```powershell
Get-Service NTDS
```

```powershell
Get-Service DNS
```

## 9. Étape 5 – Configuration et vérification DNS

Afficher les zones DNS :

```powershell
Get-DnsServerZone
```

Vérifier la résolution du domaine :

```powershell
nslookup vartup.local
```

Vérifier la résolution du serveur :

```powershell
nslookup SERVER-DC-01.vartup.local
```

Vérifier les enregistrements SRV :

```powershell
nslookup -type=SRV _ldap._tcp.dc._msdcs.vartup.local
```

## 10. Étape 6 – Préparation du poste client Windows 11

### 10.1 Configurer le DNS du poste client

Le poste Windows 11 doit utiliser l'adresse IP du contrôleur de domaine comme serveur DNS.

```powershell
Set-DnsClientServerAddress `
-InterfaceAlias "Ethernet" `
-ServerAddresses 192.168.10.254
```

Vérifier :

```powershell
ipconfig /all
```

### 10.2 Tester la communication avec le serveur

```powershell
ping 192.168.10.254
```

Tester la résolution DNS :

```powershell
nslookup vartup.local
```

### 10.3 Joindre le poste au domaine

Sur PC-01, ouvrir PowerShell en administrateur :

```powershell
Add-Computer `
-DomainName "vartup.local" `
-Credential "VARTUP\Administrateur" `
-Restart
```

Saisir les identifiants d'un compte autorisé à joindre un ordinateur au domaine.

### 10.4 Vérifier l'intégration au domaine

Après le redémarrage :

```powershell
whoami
```

Afficher le domaine :

```powershell
(Get-CimInstance Win32_ComputerSystem).Domain
```

Afficher le serveur d'authentification :

```cmd
echo %LOGONSERVER%
```

Vérifier le canal sécurisé :

```powershell
Test-ComputerSecureChannel -Verbose
```

## 11. Étape 7 – Diagnostic et vérification

Vérifier l'état général du contrôleur de domaine :

```powershell
dcdiag
```

Tester le DNS :

```powershell
dcdiag /test:dns
```

Vérifier la découverte du contrôleur de domaine :

```powershell
nltest /dsgetdc:vartup.local
```

Vérifier les services Active Directory :

```powershell
Get-Service NTDS,DNS,Netlogon,KDC
```

## 12. Captures d'écran et preuves

Les captures d'écran permettent de démontrer les différentes étapes de configuration et les résultats obtenus.

Captures à intégrer :

1. Configuration IP de SERVER-DC-01.
2. Installation du rôle AD DS.
3. Création du domaine `vartup.local`.
4. Gestionnaire de serveur avec AD DS installé.
5. Console Utilisateurs et ordinateurs Active Directory.
6. Configuration du serveur DNS.
7. Résultat de `Get-ADDomain`.
8. Résultat de `Get-ADForest`.
9. Résultat de `dcdiag`.
10. Poste PC-01 intégré au domaine (si réalisé).

## 13. Résultats attendus

À la fin de ce TP, l'environnement doit disposer :

- D'un serveur Windows Server 2022 configuré.
- D'un contrôleur de domaine fonctionnel.
- D'un domaine Active Directory `vartup.local`.
- D'un service DNS opérationnel.
- D'une infrastructure réseau permettant la communication entre le serveur et le client.
- D'un poste Windows 11 intégré au domaine, si cette étape a été réalisée.

## 14. Compétences développées

- Installation et administration de Windows Server 2022.
- Déploiement d'Active Directory Domain Services.
- Création d'un domaine et d'une forêt.
- Configuration du service DNS.
- Configuration réseau IPv4.
- Administration avec PowerShell.
- Diagnostic et vérification d'un contrôleur de domaine.

---

**Projet :** Laboratoire Active Directory  
**TP :** TP01 – Installation et configuration d'Active Directory  
**Environnement :** VirtualBox / Windows Server 2022 / Windows 11