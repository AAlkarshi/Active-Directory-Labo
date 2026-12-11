# Rapport TP04 – Gestion des partages réseau et des permissions SMB/NTFS

## 1. Contexte et présentation

Dans ce TP, j'ai mis en place un système de partage de fichiers sur Windows Server 2022 intégré au domaine Active Directory `vartup.local`.

L'objectif est de permettre aux utilisateurs d'accéder uniquement aux ressources correspondant à leurs fonctions dans l'organisation.

La gestion des accès repose sur les groupes de sécurité Active Directory, les autorisations SMB et les permissions NTFS.

## 2. Environnement technique

| Élément | Configuration |
|---|---|
| Serveur | Windows Server 2022 |
| Nom du serveur | SERVER-DC-01 |
| Domaine | vartup.local |
| Adresse IP | 192.168.10.254 |
| Poste client | PC-01 |
| Dossier principal | C:\Partages |
| Groupe de sécurité | GG_Compta |
| Utilisateur de test | Simon Sauron |

## 3. Création de l'arborescence

J'ai commencé par créer un répertoire principal destiné à centraliser les ressources partagées.

Emplacement :

`C:\Partages`

Ce répertoire contient les différents dossiers destinés aux services de l'organisation.

L'organisation des dossiers permet de séparer les ressources selon les besoins des utilisateurs.

## 4. Création des partages réseau

J'ai créé les différents partages réseau afin de rendre les ressources accessibles depuis les postes clients du domaine.

Chaque partage possède ses propres paramètres d'accès.

Les utilisateurs peuvent accéder aux ressources depuis le réseau en utilisant le chemin UNC correspondant.

Exemple :

`\\SERVER-DC-01\Partage_Comptabilite`

## 5. Configuration des autorisations SMB

Les autorisations SMB permettent de contrôler l'accès aux dossiers lorsqu'ils sont consultés via le réseau.

J'ai configuré les permissions de partage afin de limiter l'accès aux utilisateurs autorisés.

Ces permissions sont combinées avec les permissions NTFS pour déterminer les droits effectifs des utilisateurs.

## 6. Configuration des permissions NTFS

Les permissions NTFS permettent de définir précisément les opérations autorisées sur les dossiers et fichiers.

Elles permettent notamment de contrôler :

- La lecture des fichiers.
- L'écriture et la modification.
- La création de fichiers et dossiers.
- La suppression des éléments.
- Le contrôle total lorsque cela est nécessaire.

Les droits ont été organisés en utilisant les groupes de sécurité Active Directory plutôt qu'en attribuant individuellement des permissions à chaque utilisateur.

Cette méthode facilite l'administration et la maintenance des autorisations.

## 7. Utilisation des groupes Active Directory

Pour gérer les accès aux ressources, j'ai utilisé les groupes de sécurité déjà créés dans Active Directory.

Exemple :

| Groupe | Utilisation |
|---|---|
| GG_Compta | Accès aux ressources de comptabilité |
| GG_Info | Gestion des accès aux ressources informatiques |
| GG_Techniciens | Gestion des accès des techniciens |

L'utilisation des groupes permet de centraliser la gestion des droits et de simplifier l'ajout ou le retrait des utilisateurs.

## 8. Activation de l'énumération basée sur les accès (ABE)

J'ai activé la fonctionnalité Access-Based Enumeration (ABE) sur les partages réseau.

Cette fonctionnalité permet de masquer aux utilisateurs les fichiers et dossiers pour lesquels ils ne disposent pas des autorisations nécessaires.

L'objectif est d'améliorer la lisibilité des ressources partagées et de limiter l'affichage des dossiers non accessibles.

## 9. Tests de fonctionnement

Pour vérifier le fonctionnement des autorisations, j'ai utilisé le compte de Simon Sauron, membre du groupe `GG_Compta`.

### Résultats des tests

| Test | Résultat |
|---|---|
| Accès à `Partage_Comptabilite` | Autorisé |
| Accès aux autres partages non autorisés | Refusé |
| Application des permissions SMB | Vérifiée |
| Application des permissions NTFS | Vérifiée |
| Fonctionnement de l'ABE | Vérifié |

Les tests ont confirmé que Simon Sauron pouvait accéder au partage destiné à la comptabilité sans disposer des autorisations nécessaires pour accéder aux autres ressources.

## 10. Bilan des manipulations

| Élément | État |
|---|---|
| Création du dossier `C:\Partages` | Réalisé |
| Création des dossiers partagés | Réalisé |
| Configuration des autorisations SMB | Réalisé |
| Configuration des autorisations NTFS | Réalisé |
| Utilisation des groupes Active Directory | Réalisé |
| Activation de l'ABE | Réalisé |
| Test avec Simon Sauron | Réalisé |

## 11. Compétences acquises

Ce TP m'a permis de développer les compétences suivantes :

- Création et administration de partages réseau sous Windows Server.
- Configuration des autorisations SMB.
- Gestion des permissions NTFS.
- Administration des groupes de sécurité Active Directory.
- Application du principe du moindre privilège.
- Configuration de l'Access-Based Enumeration.
- Vérification des accès aux ressources réseau.

## 12. Conclusion

Ce TP m'a permis de comprendre comment administrer et sécuriser les ressources partagées dans un environnement Windows Server avec Active Directory.

J'ai notamment appris à combiner les permissions SMB et NTFS pour contrôler les accès, à utiliser les groupes de sécurité pour simplifier l'administration et à activer l'ABE pour adapter la visibilité des ressources aux autorisations des utilisateurs.

Ces compétences sont essentielles pour assurer une gestion centralisée et sécurisée des fichiers dans un environnement professionnel.