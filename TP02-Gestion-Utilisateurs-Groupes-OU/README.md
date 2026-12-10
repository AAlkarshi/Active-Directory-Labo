# TP02 – Gestion des utilisateurs, groupes et unités d'organisation (OU)

## 1. Présentation du TP

Ce deuxième TP consiste à organiser et administrer un environnement Active Directory sous Windows Server 2022.

L'objectif est de structurer le domaine `vartup.local`, de créer des unités d'organisation (OU), de gérer les comptes utilisateurs et de mettre en place des groupes de sécurité afin de faciliter l'administration centralisée des ressources du domaine.

## 2. Environnement technique

| Élément | Configuration |
|---|---|
| Système serveur | Windows Server 2022 |
| Service | Active Directory Domain Services |
| Domaine | `vartup.local` |
| Contrôleur de domaine | `SERVER-DC-01` |
| Adresse IP serveur | `192.168.10.254` |
| Poste client | `PC-01` |
| Adresse IP client | `192.168.10.10` |
| Outil d'administration | Utilisateurs et ordinateurs Active Directory |

## 3. Organisation des unités d'organisation

Les unités d'organisation ont été créées afin de structurer les objets Active Directory selon leur fonction et leur localisation.

Structure mise en place :

```text
vartup.local
│
├── Groupes
│
├── Ordinateurs
│
├── Utilisateurs
│
├── Paris
│   ├── IT
│   ├── Marketing
│   └── RH
│
└── Strasbourg
    └── Siège
```

## 4. Création des groupes de sécurité

Des groupes de sécurité globaux ont été créés dans l'OU `Groupes`.

| Groupe | Fonction |
|---|---|
| GG_Utilisateurs | Regroupement des utilisateurs |
| GG_Administateurs | Regroupement des administrateurs |
| GG_Techniciens | Regroupement des techniciens |
| GG_Compta | Regroupement du personnel comptable |
| GG_Info | Regroupement du personnel informatique |

Ces groupes permettent de centraliser la gestion des utilisateurs et de préparer l'attribution des droits d'accès aux ressources du domaine.

## 5. Création des comptes utilisateurs

Les comptes utilisateurs suivants ont été créés :

| Nom complet | Identifiant |
|---|---|
| Yasin Yohnou | `yy` |
| Philippe Polo | `pp` |
| Monique Monon | `mm` |
| Simon Sauron | `ss` |
| Aymen Aliou | `aa` |

Les comptes sont destinés à représenter différents utilisateurs de l'organisation.

## 6. Gestion et administration des comptes

Les opérations suivantes ont été réalisées :

- Création des comptes utilisateurs.
- Organisation des objets dans les unités d'organisation.
- Création des groupes de sécurité.
- Gestion de l'appartenance aux groupes.
- Désactivation et réactivation d'un compte utilisateur.
- Vérification de l'état des comptes.

## 7. Vérifications

Plusieurs vérifications ont été effectuées à l'aide des outils d'administration Active Directory et de PowerShell.

Exemples de commandes utilisées :

### Afficher les utilisateurs

```powershell
Get-ADUser -Filter * -Properties Enabled |
Select-Object Name, SamAccountName, Enabled
```

### Afficher les groupes

```powershell
Get-ADGroup -Filter * |
Select-Object Name, GroupScope, GroupCategory
```

### Afficher les unités d'organisation

```powershell
Get-ADOrganizationalUnit -Filter * |
Select-Object Name, DistinguishedName
```

### Vérifier les membres d'un groupe

```powershell
Get-ADGroupMember -Identity "GG_Techniciens"
```

### Vérifier l'état d'un compte

```powershell
Get-ADUser -Identity "yy" -Properties Enabled
```

## 8. Résultats obtenus

À l'issue de ce TP, l'environnement Active Directory dispose :

- D'une structure organisationnelle composée de plusieurs OU.
- De cinq comptes utilisateurs.
- De cinq groupes de sécurité globaux.
- D'une organisation permettant de distinguer les utilisateurs selon leurs services.
- De fonctionnalités d'administration des comptes utilisateurs.

## 9. Compétences acquises

- Administration des comptes Active Directory.
- Création et gestion des unités d'organisation.
- Création et administration des groupes de sécurité.
- Gestion de l'appartenance aux groupes.
- Activation et désactivation des comptes.
- Utilisation des commandes PowerShell pour administrer Active Directory.

## 10. Captures d'écran

Les captures d'écran suivantes présentent les différentes étapes de réalisation du TP :

| Capture | Description |
|---|---|
| 01 | Structure des unités d'organisation |
| 02 | Liste des comptes utilisateurs |
| 03 | Groupes de sécurité créés |
| 04 | Membres des groupes |
| 05 | Désactivation d'un compte utilisateur |
| 06 | Vérification de l'état du compte |

---

**Projet réalisé dans le cadre de mon apprentissage de l'administration systèmes et réseaux et de la préparation aux métiers de la cybersécurité.**