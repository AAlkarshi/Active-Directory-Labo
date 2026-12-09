# Laboratoire Active Directory – Windows Server 2022

## Présentation du projet

Ce dépôt GitHub présente la mise en place d'un laboratoire Active Directory virtualisé avec Oracle VirtualBox.

L'objectif est de développer mes compétences en administration systèmes Windows, gestion des identités, services réseau et sécurisation d'une infrastructure informatique.

## Environnement technique

| Composant | Configuration |
|---|---|
| Hyperviseur | Oracle VirtualBox |
| Serveur | Windows Server 2022 |
| Client | Windows 11 |
| Domaine | vartup.local |
| Contrôleur de domaine | SERVER-DC-01 |
| Adresse IP serveur | 192.168.10.254 |
| Adresse IP client | 192.168.10.10 |
| DNS | 192.168.10.254 |

## Architecture du laboratoire

```text
              ACTIVE DIRECTORY LAB
                       |
                 vartup.local
                       |
                 SERVER-DC-01
                Windows Server 2022
                192.168.10.254
                       |
                 Active Directory
                       |
                      DNS
                       |
                     PC-01
                   Windows 11
                 192.168.10.10
```

## Travaux pratiques

| TP | Intitulé | Description | Statut |
|---|---|---|---|
| TP01 | Déploiement d'une infrastructure Active Directory | Installation de Windows Server, AD DS, création du domaine et configuration DNS. | En cours de documentation |
| TP02 | Organisation des unités organisationnelles | Création et organisation des OU. | À documenter |
| TP03 | Gestion des utilisateurs | Création, modification et administration des comptes. | À documenter |
| TP04 | Gestion des groupes | Création des groupes et attribution des membres. | À documenter |
| TP05 | Intégration d'un poste client au domaine | Jonction et vérification d'un poste Windows 11. | À documenter |
| TP06 | Configuration des stratégies de groupe (GPO) | Création, liaison et vérification des GPO. | À documenter |

## Détail des travaux pratiques

### TP01 – Déploiement d'une infrastructure Active Directory

**Objectif :** installer et configurer un contrôleur de domaine Windows Server 2022, créer le domaine `vartup.local` et configurer le service DNS.

Compétences abordées :
- Installation du rôle AD DS.
- Création d'une forêt et d'un domaine.
- Configuration du contrôleur de domaine.
- Configuration DNS.
- Vérification avec PowerShell.

## Technologies et outils

- Windows Server 2022
- Windows 11
- Active Directory Domain Services (AD DS)
- DNS
- Group Policy Management (GPMC)
- PowerShell
- Oracle VirtualBox

## Compétences développées

- Administration Windows Server.
- Gestion des utilisateurs et des groupes.
- Gestion des identités et des accès.
- Administration Active Directory.
- Configuration DNS et réseau.
- Gestion des stratégies de groupe.
- Diagnostic et dépannage avec PowerShell.

---

**Auteur :** Abdullrahman Al Karshi

**Projet personnel :** Laboratoire Active Directory
