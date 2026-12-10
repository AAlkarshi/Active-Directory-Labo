# Rapport technique – TP02
## Gestion des utilisateurs, groupes et unités d'organisation Active Directory

**Technologie :** Windows Server 2022 – Active Directory Domain Services  
**Domaine :** `vartup.local`  
**Contrôleur de domaine :** `SERVER-DC-01`  
**Poste client :** `PC-01`

---

## 1. Objectif du TP

L'objectif de ce TP est de mettre en pratique l'administration des objets Active Directory en organisant les utilisateurs et les groupes au sein d'une structure adaptée à une entreprise.

Ce travail permet de comprendre comment centraliser la gestion des comptes, organiser les utilisateurs par service et préparer l'administration des autorisations.

## 2. Création de la structure organisationnelle

J'ai créé plusieurs unités d'organisation afin de séparer les différents types d'objets et les services de l'entreprise.

La structure comprend :

- Groupes : stockage des groupes de sécurité.
- Ordinateurs : organisation des postes informatiques.
- Utilisateurs : organisation des comptes utilisateurs.
- Paris : organisation des services IT, Marketing et RH.
- Strasbourg : organisation du Siège.

Cette organisation facilite l'administration du domaine et permettra notamment d'appliquer ultérieurement des stratégies de groupe (GPO) à des périmètres précis.

## 3. Création des groupes de sécurité

J'ai créé cinq groupes de sécurité globaux :

- `GG_Utilisateurs`
- `GG_Administateurs`
- `GG_Techniciens`
- `GG_Compta`
- `GG_Info`

Leur objectif est de regrouper les comptes selon leurs fonctions et leurs responsabilités.

L'utilisation des groupes permet d'éviter de gérer individuellement les autorisations pour chaque utilisateur.

**Vérification PowerShell :**

```powershell
Get-ADGroup -Filter * |
Format-Table Name, GroupScope, GroupCategory
```

## 4. Création des comptes utilisateurs

Cinq comptes utilisateurs ont été créés :

| Utilisateur | Identifiant |
|---|---|
| Yasin Yohnou | yy |
| Philippe Polo | pp |
| Monique Monon | mm |
| Simon Sauron | ss |
| Aymen Aliou | aa |

Ces comptes permettent de simuler un environnement professionnel avec plusieurs utilisateurs.

Les comptes sont administrés depuis la console Utilisateurs et ordinateurs Active Directory.

## 5. Gestion des groupes et des utilisateurs

Les utilisateurs ont été associés aux groupes de sécurité correspondant à leur organisation.

Cette opération permet de préparer une gestion centralisée des droits et des accès.

Pour contrôler les appartenances :

```powershell
Get-ADGroupMember -Identity "GG_Utilisateurs"
```

La commande peut être adaptée aux autres groupes.

## 6. Test de désactivation et de réactivation d'un compte

J'ai réalisé un test de gestion du cycle de vie d'un compte utilisateur avec le compte `yy` (Yasin Yohnou).

### Étape 1 – Désactivation

Le compte utilisateur a été désactivé depuis Active Directory.

Vérification :

```powershell
Get-ADUser -Identity "yy" -Properties Enabled |
Select-Object Name, SamAccountName, Enabled
```

Résultat observé :

```text
Name          SamAccountName Enabled
Yasin Yohnou  yy             False
```

La valeur `False` confirme que le compte est désactivé dans Active Directory.

### Étape 2 – Test de connexion

Un test de connexion a été effectué depuis le poste client `PC-01`.

Malgré la désactivation du compte, une connexion a encore été possible dans les conditions du test.

Ce résultat ne permet pas de conclure que la désactivation a échoué. Il faut notamment distinguer une session déjà ouverte d'une nouvelle authentification auprès du contrôleur de domaine, et vérifier si Windows utilise des identifiants mis en cache.

### Étape 3 – Réactivation

Le compte a ensuite été réactivé depuis Active Directory.

La vérification de son état permet de confirmer sa réactivation.

```powershell
Enable-ADAccount -Identity "yy"

Get-ADUser -Identity "yy" -Properties Enabled |
Select-Object Name, SamAccountName, Enabled
```

**Bilan du test :** les opérations de désactivation et de réactivation ont été effectuées. Le comportement de connexion après désactivation nécessite un contrôle complémentaire avec une nouvelle ouverture de session authentifiée auprès du contrôleur de domaine.

## 7. Bilan technique

Ce TP m'a permis de mettre en pratique les principales opérations d'administration des objets Active Directory.

J'ai notamment appris à :

- Structurer un domaine avec des unités d'organisation.
- Créer et administrer des groupes de sécurité.
- Créer et organiser des comptes utilisateurs.
- Gérer les appartenances aux groupes.
- Désactiver et réactiver des comptes.
- Contrôler les objets Active Directory avec PowerShell.

## 8. Améliorations et perspectives

Pour approfondir ce laboratoire, les prochaines étapes pourront inclure :

- La mise en place de stratégies de groupe (GPO) par OU.
- La gestion des permissions et des ressources partagées.
- La configuration de règles de sécurité pour les comptes utilisateurs.
- La vérification des connexions et des événements de sécurité Windows.
- L'automatisation de certaines opérations avec PowerShell.

## 9. Conclusion

Ce deuxième TP constitue une étape importante dans l'apprentissage de l'administration Active Directory.

La mise en place d'une structure organisationnelle, la création de groupes de sécurité et la gestion des comptes utilisateurs permettent de comprendre les principes fondamentaux de l'administration centralisée d'un environnement Windows.

Ces compétences constituent une base pour des activités d'administration systèmes, de gestion des identités et des accès (IAM) et de cybersécurité.