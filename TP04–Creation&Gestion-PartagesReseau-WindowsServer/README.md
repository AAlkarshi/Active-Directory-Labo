# TP04 – Gestion des partages réseau et des permissions SMB/NTFS

## 1. Présentation du TP

Ce quatrième TP consiste à mettre en place et administrer des partages réseau sous Windows Server 2022 dans un environnement Active Directory.

L'objectif est de centraliser les ressources partagées et de contrôler leur accès en fonction de l'appartenance des utilisateurs aux groupes Active Directory.

## 2. Objectifs

- Créer et organiser des dossiers partagés.
- Configurer les autorisations de partage SMB.
- Configurer les permissions NTFS.
- Utiliser les groupes Active Directory pour gérer les accès.
- Activer l'énumération basée sur les accès (ABE).
- Tester les accès avec différents comptes utilisateurs.

## 3. Environnement technique

| Élément | Configuration |
|---|---|
| Système serveur | Windows Server 2022 |
| Contrôleur de domaine | SERVER-DC-01 |
| Domaine Active Directory | `vartup.local` |
| Adresse IP du serveur | `192.168.10.254` |
| Poste client | PC-01 |
| Stockage des partages | `C:\Partages` |
| Groupe testé | `GG_Compta` |
| Utilisateur testé | Simon Sauron |

## 4. Travaux réalisés

- Création du répertoire `C:\Partages`.
- Création des différents dossiers partagés.
- Configuration des autorisations SMB.
- Configuration des autorisations NTFS.
- Attribution des droits à l'aide des groupes Active Directory.
- Activation de l'Access-Based Enumeration (ABE).
- Vérification des accès avec le compte de Simon Sauron.

## 5. Tests et résultats

Le compte de Simon Sauron, membre du groupe `GG_Compta`, a été utilisé pour vérifier les autorisations.

Résultats obtenus :

- Accès autorisé à `Partage_Comptabilite`.
- Accès non autorisé aux autres partages selon les permissions configurées.
- Affichage des ressources conformément aux autorisations grâce à l'ABE.

## 6. Compétences développées

- Administration des partages réseau Windows.
- Gestion des permissions SMB et NTFS.
- Administration des groupes Active Directory.
- Gestion des droits d'accès aux ressources.
- Application du principe du moindre privilège.
- Configuration de l'énumération basée sur les accès.

## 7. Captures d'écran

Les captures d'écran de ce TP sont disponibles dans le dossier `Captures`.

## 8. Conclusion

Ce TP m'a permis de mettre en pratique la gestion des ressources partagées dans un environnement Active Directory.

J'ai appris à combiner les permissions SMB et NTFS, à utiliser les groupes de sécurité pour contrôler les accès et à configurer l'ABE afin de limiter la visibilité des dossiers selon les autorisations des utilisateurs.

Ces manipulations constituent une base importante pour l'administration des systèmes Windows en entreprise.