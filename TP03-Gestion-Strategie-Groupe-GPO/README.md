# TP03 – Gestion et sécurisation des stratégies de groupe (GPO)

## 1. Présentation du TP

Ce troisième TP consiste à administrer et sécuriser un environnement Active Directory à l'aide des stratégies de groupe (GPO) sous Windows Server 2022.

L'objectif est de créer, configurer et déployer des stratégies de groupe afin de contrôler certains paramètres de sécurité et de personnalisation des utilisateurs et des postes clients du domaine.

Les GPO permettent d'appliquer des configurations de manière centralisée sur les utilisateurs et les ordinateurs d'un domaine Active Directory.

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
| Outil d'administration | Gestion de stratégie de groupe (GPMC) |

## 3. Objectifs du TP

- Comprendre le fonctionnement des stratégies de groupe.
- Créer et configurer des GPO.
- Lier les GPO aux unités d'organisation (OU).
- Appliquer des restrictions aux utilisateurs.
- Configurer des paramètres de sécurité Windows.
- Vérifier l'application des stratégies sur un poste client.
- Diagnostiquer les problèmes d'application des GPO.

## 4. Travaux pratiques réalisés

### 4.1 Création des stratégies de groupe

Création de nouvelles stratégies de groupe depuis la console Gestion de stratégie de groupe (GPMC).

### 4.2 Configuration des paramètres

Configuration de différents paramètres destinés à contrôler l'environnement utilisateur et renforcer la sécurité du domaine.

Exemples de configurations étudiées :

- Restriction de l'accès au Panneau de configuration.
- Configuration des paramètres de session.
- Gestion des paramètres de sécurité Windows.
- Personnalisation de l'environnement utilisateur.

### 4.3 Liaison des GPO aux unités d'organisation

Association des stratégies de groupe aux unités d'organisation concernées afin de cibler les utilisateurs et les ordinateurs appropriés.

### 4.4 Application et vérification des GPO

Actualisation des stratégies sur le poste client et vérification des paramètres appliqués.

Commandes utilisées :

```powershell
gpupdate /force
```

```powershell
gpresult /r
```

```powershell
gpresult /h C:\Temp\Rapport-GPO.html
```

## 5. Vérifications et tests

Les vérifications portent notamment sur :

- La présence des GPO dans la console GPMC.
- L'activation des liens vers les OU.
- Le périmètre d'application des stratégies.
- L'application effective des GPO sur PC-01.
- Le fonctionnement des restrictions configurées.
- L'identification des éventuels refus d'application.

## 6. Résultats attendus

À l'issue de ce TP, l'environnement Active Directory doit permettre :

- D'administrer les paramètres utilisateurs de manière centralisée.
- D'appliquer des restrictions selon les unités d'organisation.
- De renforcer la configuration de sécurité des postes clients.
- De contrôler l'application des stratégies de groupe.

## 7. Compétences développées

- Administration des stratégies de groupe (GPO).
- Utilisation de la console GPMC.
- Gestion des liens entre GPO et OU.
- Configuration des paramètres de sécurité Windows.
- Déploiement centralisé des configurations.
- Diagnostic des stratégies non appliquées.
- Utilisation de PowerShell pour contrôler les GPO.


## 8. Conclusion

Ce TP permet de mettre en pratique l'administration centralisée des environnements Windows à travers les stratégies de groupe.

La maîtrise des GPO constitue une compétence importante pour l'administration systèmes, la gestion des identités et des accès ainsi que la sécurisation d'une infrastructure Active Directory.

---

**Projet réalisé dans le cadre de mon apprentissage de l'administration systèmes et réseaux et de ma préparation aux métiers de la cybersécurité.**