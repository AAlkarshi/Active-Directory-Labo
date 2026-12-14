# TP – Délégation de la réinitialisation des mots de passe Active Directory

## 1. Présentation

Ce TP consiste à mettre en place une délégation d'administration dans Active Directory afin de permettre aux membres du groupe `GG_Techniciens` de réinitialiser les mots de passe des utilisateurs du domaine `vartup.local`.

L'objectif est de confier une tâche d'administration précise à un groupe de techniciens, sans leur accorder les privilèges d'administrateur du domaine.

## 2. Environnement technique

| Élément | Configuration |
|---|---|
| Domaine | vartup.local |
| Contrôleur de domaine | SERVER-DC-01 |
| Système serveur | Windows Server 2022 |
| Poste client | PC-01 – Windows 11 |
| Groupe concerné | GG_Techniciens |
| Technicien de test | Monique (mm) |
| Utilisateur cible | Simon Sauron (ss) |

## 3. Objectifs du TP

- Mettre en place une délégation de contrôle dans Active Directory.
- Autoriser le groupe `GG_Techniciens` à réinitialiser les mots de passe.
- Vérifier l'appartenance de Monique au groupe des techniciens.
- Effectuer une réinitialisation de mot de passe.
- Vérifier que le nouveau mot de passe permet l'authentification de l'utilisateur.

## 4. Mise en place de la délégation

Depuis la console **Utilisateurs et ordinateurs Active Directory** :

1. Sélectionner l'OU contenant les utilisateurs concernés.
2. Ouvrir l'assistant de délégation de contrôle.
3. Ajouter le groupe `GG_Techniciens`.
4. Sélectionner la tâche de délégation :
   - Réinitialiser les mots de passe utilisateur et forcer le changement de mot de passe à la prochaine ouverture de session.
5. Terminer l'assistant.

## 5. Vérification des permissions

Vérifier l'appartenance de Monique au groupe :

```powershell
Get-ADGroupMember -Identity "GG_Techniciens"
```

Vérifier les groupes de sécurité de Monique depuis PC-01 :

```powershell
whoami /groups | findstr /i "GG_Techniciens"
```

## 6. Réinitialisation du mot de passe

La réinitialisation du mot de passe de Simon Sauron a été réalisée depuis PowerShell sur le contrôleur de domaine.

Résultat obtenu :

```text
Réinitialisation réussie !
```

## 7. Vérification du résultat

Contrôler la date de modification du mot de passe :

```powershell
Get-ADUser -Identity ss -Properties PasswordLastSet |
Format-List SamAccountName, Enabled, PasswordLastSet
```

Tester le nouveau mot de passe depuis PC-01 :

```powershell
runas /user:VARTUP\ss cmd
```

Puis vérifier l'identité :

```cmd
whoami
```

Résultat attendu :

```text
vartup\ss
```

## 8. Conclusion

Ce TP permet de mettre en pratique la délégation d'administration dans Active Directory.

Il illustre le principe du moindre privilège : accorder aux techniciens uniquement les autorisations nécessaires à leurs missions, sans leur donner des droits d'administration complets sur le domaine.

Les vérifications réalisées permettent de contrôler la modification du mot de passe et l'authentification avec les nouveaux identifiants.