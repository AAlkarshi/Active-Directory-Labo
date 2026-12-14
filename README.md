# Laboratoire Active Directory – Windows Server 2022

![Windows Server](https://img.shields.io/badge/Windows%20Server-2022-0078D4?logo=windows)
![Active Directory](https://img.shields.io/badge/Active%20Directory-AD%20DS-4479A1)
![VirtualBox](https://img.shields.io/badge/VirtualBox-Hypervisor-183A61?logo=virtualbox)
![PowerShell](https://img.shields.io/badge/PowerShell-Automation-5391FE?logo=powershell)
![Statut](https://img.shields.io/badge/Projet-En%20cours-success)

## Présentation du projet

Ce dépôt présente un laboratoire pratique d'administration, de configuration et de sécurisation d'une infrastructure Active Directory, déployée avec Windows Server 2022 et Oracle VirtualBox.

L'objectif de ce projet est de développer et de mettre en pratique des compétences en administration systèmes Windows, gestion des identités et des accès, services réseau, stratégies de groupe et sécurisation des ressources informatiques.

Ce laboratoire évolue progressivement à travers plusieurs travaux pratiques (TP), documentés avec des procédures, des commandes PowerShell, des configurations et des captures d'écran.

## Objectifs du laboratoire

- Déployer et administrer un contrôleur de domaine Active Directory.
- Organiser les utilisateurs, les groupes et les unités organisationnelles (OU).
- Gérer les identités et les autorisations d'accès.
- Configurer et appliquer des stratégies de groupe (GPO).
- Administrer les partages réseau et les permissions SMB/NTFS.
- Appliquer le principe du moindre privilège.
- Automatiser et vérifier certaines opérations avec PowerShell.

## Environnement technique

| Composant | Configuration |
|---|---|
| Hyperviseur | Oracle VirtualBox |
| Serveur | Windows Server 2022 |
| Poste client | Windows 11 |
| Service d'annuaire | Active Directory Domain Services |
| Domaine | `vartup.local` |
| Contrôleur de domaine | `SERVER-DC-01` |
| Adresse IP serveur | `192.168.10.254` |
| Adresse IP client | `192.168.10.10` |
| Serveur DNS | `192.168.10.254` |
| Stockage des partages | `C:\Partages` |

## Architecture du laboratoire


<img width="782" height="402" alt="Architecture" src="https://github.com/user-attachments/assets/b41f86e4-d180-4441-998f-b67cbd6f9212" />

### Organisation de l'infrastructure

| Machine | Rôle | Adresse IP |
|---|---|---|
| SERVER-DC-01 | Contrôleur de domaine, AD DS et DNS | `192.168.10.254` |
| PC-01 | Poste client Windows 11 membre du domaine | `192.168.10.10` |

**Domaine Active Directory :** `vartup.local`

## Travaux pratiques réalisés

Les travaux pratiques sont organisés de manière progressive afin de présenter les différentes étapes de déploiement et d'administration d'une infrastructure Active Directory.

| TP | Intitulé | Principales compétences | Statut |
|---|---|---|---|
| TP01 | Déploiement d'une infrastructure Active Directory | Installation AD DS, création du domaine, contrôleur de domaine et DNS | Terminé |
| TP02 | Gestion des utilisateurs, groupes et unités organisationnelles | Création des comptes, organisation des OU, gestion des groupes et membres | Terminé |
| TP03 | Gestion des stratégies de groupe (GPO) | Création, liaison et application des GPO, restrictions utilisateurs | Terminé |
| TP04 | Création et gestion des partages réseau | Permissions SMB, NTFS, groupes AD et énumération basée sur les accès (ABE) | Terminé |
| TP05 | Administration avancée et automatisation AD | Délégation de contrôle, gestion des droits, réinitialisation des mots de passe et vérifications PowerShell | Terminé |

## Détail des travaux pratiques

### TP01 – Déploiement d'une infrastructure Active Directory

**Objectif :** installer et configurer un contrôleur de domaine sous Windows Server 2022.

Travaux réalisés :
- Installation et configuration de Windows Server 2022.
- Installation du rôle Active Directory Domain Services (AD DS).
- Création du domaine `vartup.local`.
- Promotion du serveur en contrôleur de domaine.
- Configuration du service DNS.
- Vérification de l'infrastructure avec PowerShell.

Dossier : `TP01-Deploiement-Infrastructure-AD`

Lien : https://github.com/AAlkarshi/Active-Directory-Labo/tree/main/TP01-Deploiement-Infrastructure-AD

### TP02 – Gestion des utilisateurs, groupes et unités organisationnelles

**Objectif :** organiser et administrer les objets Active Directory afin de centraliser la gestion des identités.

Travaux réalisés :
- Création et organisation des unités organisationnelles (OU).
- Création et gestion des comptes utilisateurs.
- Création des groupes de sécurité.
- Affectation des utilisateurs aux groupes.
- Activation et désactivation des comptes.
- Vérification des appartenances avec PowerShell.

Dossier : `TP02 – Gestion des utilisateurs, groupes et unités d'organisation (OU)`

Lien : https://github.com/AAlkarshi/Active-Directory-Labo/tree/main/TP02-Gestion-Utilisateurs-Groupes-OU

### TP03 – Gestion des stratégies de groupe (GPO)

**Objectif :** centraliser l'application des règles de sécurité et des restrictions sur les utilisateurs et les postes du domaine.

Travaux réalisés :
- Création et configuration d'une stratégie de groupe.
- Configuration d'une politique de mots de passe.
- Définition de la longueur minimale et de la complexité des mots de passe.
- Configuration de l'historique et de la durée de validité des mots de passe.
- Mise en place de restrictions sur le panneau de configuration.
- Vérification de l'application des GPO.

Dossier : `TP03–Gestion-des-stratégies-de-groupe(GPO)`

Lien : https://github.com/AAlkarshi/Active-Directory-Labo/tree/main/TP03-Gestion-Strategie-Groupe-GPO

### TP04 – Création et gestion des partages réseau

**Objectif :** mettre en place des ressources partagées et contrôler les accès en fonction des groupes Active Directory.

Travaux réalisés :
- Création du répertoire `C:\Partages`.
- Création des différents dossiers partagés.
- Configuration des autorisations SMB.
- Configuration des permissions NTFS.
- Utilisation des groupes de sécurité Active Directory.
- Activation de l'énumération basée sur les accès (ABE).
- Tests d'accès avec Simon Sauron, membre de `GG_Compta`.

Dossier : `TP04–Creation&Gestion-PartagesReseau-WindowsServer`

Lien : https://github.com/AAlkarshi/Active-Directory-Labo/tree/main/TP04%E2%80%93Creation%26Gestion-PartagesReseau-WindowsServer

### TP05 – Administration avancée et automatisation Active Directory

**Objectif :** approfondir l'administration Active Directory en mettant en place une délégation de contrôle et en permettant à un utilisateur autorisé de réinitialiser les mots de passe d'autres comptes.

Travaux réalisés :
- Vérification de l'appartenance des utilisateurs aux groupes de sécurité Active Directory.
- Mise en place d'une délégation de contrôle sur les comptes utilisateurs.
- Attribution des droits de réinitialisation des mots de passe à un groupe autorisé.
- Vérification des autorisations accordées.
- Utilisation de PowerShell pour contrôler l'appartenance aux groupes.
- Réalisation d'un test réel de réinitialisation de mot de passe avec un compte délégué.
- Vérification du rejet de l'ancien mot de passe.
- Vérification de la connexion avec le nouveau mot de passe.

Dossier : `TP05-AdministrationAvancee_AutomatisationAD`

Lien : https://github.com/AAlkarshi/Active-Directory-Labo/tree/main/TP05-AdministrationAvancee_AutomatisationAD

## Technologies et outils utilisés

| Technologie / Outil | Utilisation |
|---|---|
| Windows Server 2022 | Administration du serveur |
| Windows 11 | Poste client du domaine |
| Active Directory DS | Gestion des identités et des ressources |
| DNS | Résolution des noms du domaine |
| Group Policy Management (GPMC) | Gestion des stratégies de groupe |
| SMB | Partage des ressources réseau |
| NTFS | Gestion des permissions sur les fichiers et dossiers |
| PowerShell | Administration et automatisation |
| Oracle VirtualBox | Virtualisation de l'infrastructure |

## Compétences développées

### Administration systèmes
- Installation et configuration de Windows Server.
- Déploiement d'un contrôleur de domaine.
- Administration d'Active Directory.
- Gestion des services DNS.

### Gestion des identités et des accès
- Gestion des utilisateurs et des groupes.
- Organisation des unités organisationnelles.
- Gestion des stratégies de groupe (GPO).
- Gestion des permissions et des accès aux ressources.
- Application du principe du moindre privilège.
- Gestion des droits de réinitialisation des mots de passe.

### Réseau et sécurité
- Administration des partages réseau SMB.
- Configuration des permissions NTFS.
- Gestion des accès aux ressources partagées.
- Configuration de l'énumération basée sur les accès (ABE).
- Vérification des autorisations et des accès utilisateurs.

### Automatisation et diagnostic
- Utilisation de PowerShell.
- Vérification des configurations Active Directory.
- Diagnostic des problèmes d'accès et d'authentification.
- Contrôle de l'appartenance aux groupes.
- Vérification des opérations d'administration.

## Organisation du dépôt

```text
Active-Directory-Labo/
│
├── Architecture.png
├── README.md
│
├── TP01-Deploiement-Infrastructure-AD/
│
├── TP02-Gestion-Utilisateurs-Groupes-OU/
│
├── TP03–Gestion-des-stratégies-de-groupe(GPO)/
│
└── TP04–Creation&Gestion-PartagesReseau-WindowsServer/
```

Chaque dossier de TP contient une documentation dédiée, un rapport détaillé et des captures d'écran illustrant les manipulations réalisées.

## Perspectives d'évolution

Le laboratoire pourra être enrichi avec de nouveaux travaux pratiques autour de :

- La délégation de l'administration Active Directory.
- L'audit des événements de sécurité Windows.
- La sauvegarde et la restauration d'Active Directory.
- La gestion des stratégies de sécurité avancées.
- La supervision et la détection des événements de sécurité.

## Conclusion

Ce laboratoire constitue un environnement pratique d'apprentissage et de mise en situation autour de l'administration des systèmes Windows.

À travers ces différents travaux pratiques, je développe mes compétences en administration Windows Server, gestion des identités, contrôle des accès, services réseau et sécurisation d'une infrastructure informatique.

Ce projet personnel me permet de consolider mes connaissances techniques et de construire un portfolio concret orienté administration systèmes et cybersécurité.

---

**Auteur :** Abdullrahman Al Karshi

**Projet personnel :** Laboratoire Active Directory – Windows Server 2022

**GitHub :** [AAlkarshi](https://github.com/AAlkarshi)
