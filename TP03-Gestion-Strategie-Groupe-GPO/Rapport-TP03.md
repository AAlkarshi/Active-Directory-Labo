# Rapport technique – TP03
## Gestion et sécurisation des stratégies de groupe (GPO)

**Technologie :** Windows Server 2022 – Active Directory  
**Domaine :** `vartup.local`  
**Contrôleur de domaine :** `SERVER-DC-01`  
**Poste client :** `PC-01`

---

## 1. Objectif du TP

L'objectif de ce TP est d'apprendre à administrer les stratégies de groupe (Group Policy Objects ou GPO) dans un environnement Active Directory.

Les stratégies de groupe permettent de configurer et de contrôler de manière centralisée les paramètres des utilisateurs et des ordinateurs appartenant à un domaine.

Ce TP vise à mettre en place différentes restrictions et configurations de sécurité, puis à vérifier leur application sur un poste client.

## 2. Présentation des stratégies de groupe

Une stratégie de groupe (GPO) est un ensemble de paramètres permettant de gérer le comportement des utilisateurs et des ordinateurs dans un environnement Windows.

Les GPO peuvent notamment être utilisées pour :

- Restreindre l'accès à certaines fonctionnalités Windows.
- Configurer les paramètres de sécurité.
- Contrôler l'environnement des utilisateurs.
- Appliquer des configurations aux postes clients.
- Centraliser l'administration des paramètres du domaine.

Les stratégies peuvent être liées à un site, un domaine ou une unité d'organisation (OU).

## 3. Accès à la console GPMC

L'administration des stratégies de groupe est effectuée depuis la console Gestion de stratégie de groupe (Group Policy Management).

Cette console permet de :

- Consulter les GPO existantes.
- Créer de nouvelles stratégies.
- Modifier les paramètres des stratégies.
- Lier les GPO aux unités d'organisation.
- Vérifier leur état et leur périmètre d'application.

## 4. Création et configuration des GPO

Une ou plusieurs stratégies de groupe sont créées selon les objectifs de sécurité et d'administration.

Les paramètres configurés doivent être documentés individuellement avec leur emplacement dans l'éditeur de gestion des stratégies de groupe.

Exemples de configurations étudiées :

### 4.1 Restriction du Panneau de configuration

Objectif : empêcher les utilisateurs ciblés d'accéder au Panneau de configuration Windows.

Cette restriction permet de limiter la modification de certains paramètres système par les utilisateurs.

### 4.2 Configuration des paramètres de session

Objectif : renforcer la sécurité des sessions utilisateurs en configurant des paramètres adaptés à l'environnement du domaine.

### 4.3 Configuration des paramètres de sécurité

Objectif : appliquer des règles de sécurité centralisées sur les utilisateurs ou les ordinateurs concernés.

Les paramètres effectivement configurés sont présentés dans les captures d'écran du laboratoire.

## 5. Liaison des GPO aux unités d'organisation

Après leur création et leur configuration, les stratégies sont associées aux unités d'organisation concernées.

Cette étape permet de déterminer les utilisateurs et les ordinateurs auxquels les stratégies peuvent s'appliquer.

Une attention particulière est portée aux éléments suivants :

- Activation du lien GPO.
- Unité d'organisation ciblée.
- Filtrage de sécurité.
- Héritage des stratégies.
- Ordre de priorité des stratégies.

## 6. Actualisation des stratégies sur le poste client

Après la configuration des GPO, une actualisation des stratégies est effectuée depuis le poste client `PC-01`.

Commande utilisée :

```powershell
gpupdate /force
```

Cette commande force l'actualisation des stratégies utilisateur et ordinateur.

## 7. Vérification de l'application des GPO

Plusieurs commandes permettent de contrôler les stratégies reçues par le poste client.

### 7.1 Vérification avec GPRESULT

```powershell
gpresult /r
```

Cette commande affiche les informations relatives aux stratégies de groupe appliquées à l'utilisateur et à l'ordinateur.

### 7.2 Génération d'un rapport HTML

```powershell
gpresult /h C:\Temp\Rapport-GPO.html
```

Cette commande génère un rapport HTML permettant d'examiner les stratégies appliquées et certains éléments de diagnostic.

### 7.3 Vérification des stratégies refusées

Les stratégies non appliquées doivent être analysées afin d'identifier leur cause.

Les points de contrôle comprennent :

- Le lien entre la GPO et l'OU.
- Le filtrage de sécurité.
- Les autorisations de lecture et d'application.
- L'héritage des stratégies.
- Le ciblage utilisateur ou ordinateur.

Une GPO présente dans la console GPMC n'est pas nécessairement appliquée au poste client.

## 8. Tests fonctionnels

Des tests sont effectués sur `PC-01` afin de vérifier les paramètres configurés.

Pour chaque stratégie, il convient de documenter :

1. Le paramètre configuré.
2. L'utilisateur ou l'ordinateur ciblé.
3. La GPO concernée.
4. Le résultat attendu.
5. Le résultat réellement observé.

Les captures d'écran constituent les preuves des résultats obtenus.

## 9. Résultats et observations

Cette section présente les résultats réellement constatés pendant les tests.

Les stratégies correctement appliquées sont identifiées à partir de `gpresult /r` et des tests fonctionnels.

Les stratégies refusées ou non appliquées font l'objet d'une analyse afin de comprendre leur comportement et de corriger les éventuelles erreurs de configuration.

## 10. Compétences acquises

Ce TP permet de développer les compétences suivantes :

- Création et configuration des GPO.
- Administration de la console GPMC.
- Liaison des stratégies aux unités d'organisation.
- Gestion du filtrage de sécurité.
- Compréhension de l'héritage des stratégies.
- Vérification des stratégies appliquées.
- Diagnostic des problèmes de déploiement.
- Utilisation des commandes PowerShell et GPRESULT.

## 11. Conclusion

La gestion des stratégies de groupe constitue un élément essentiel de l'administration d'un domaine Active Directory.

Ce TP permet de comprendre comment centraliser les configurations et appliquer des restrictions de sécurité aux utilisateurs et aux postes clients.

La maîtrise des GPO contribue à renforcer la sécurité d'une infrastructure Windows et constitue une compétence importante pour les métiers de l'administration systèmes et de la cybersécurité.

---

**Projet réalisé dans le cadre de mon laboratoire Active Directory sous Windows Server 2022.**