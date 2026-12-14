# Rapport de TP – Délégation de la réinitialisation des mots de passe Active Directory

## 1. Contexte et objectif

Dans une infrastructure Active Directory, les techniciens du support informatique doivent pouvoir répondre aux demandes des utilisateurs, notamment lorsqu'ils oublient leur mot de passe.

L'objectif de ce TP est de déléguer au groupe `GG_Techniciens` le droit de réinitialiser les mots de passe des utilisateurs, sans leur accorder les droits d'administrateur du domaine.

Le scénario repose sur deux comptes :
- **Monique (`mm`)** : technicienne appartenant au groupe `GG_Techniciens`.
- **Simon Sauron (`ss`)** : utilisateur dont le mot de passe doit être réinitialisé.

## 2. Environnement de travail

| Élément | Valeur |
|---|---|
| Domaine Active Directory | vartup.local |
| Serveur | SERVER-DC-01 |
| Système serveur | Windows Server 2022 |
| Client | PC-01 |
| Système client | Windows 11 |
| Groupe de sécurité | GG_Techniciens |
| Technicien | Monique (mm) |
| Utilisateur cible | Simon Sauron (ss) |

## 3. Vérification de l'appartenance au groupe

Avant de réaliser la délégation, il faut vérifier que Monique appartient bien au groupe `GG_Techniciens`.

Commande exécutée :

<img width="751" height="220" alt="CMDVerificationUserDansGroupe" src="https://github.com/user-attachments/assets/1ce2182b-2651-4681-b7ec-8c8f264d765e" />

Vérification complémentaire depuis PC-01 :

```powershell
whoami /groups | findstr /i "GG_Techniciens"
```

Résultat constaté : le groupe `GG_Techniciens` apparaît dans les groupes de sécurité de la session de Monique.

Cette vérification confirme que son compte possède bien l'appartenance au groupe attendu.

## 4. Configuration de la délégation

Depuis le serveur `SERVER-DC-01`, la console **Utilisateurs et ordinateurs Active Directory** a été utilisée.

Les opérations réalisées :

1. Accéder à l'unité d'organisation contenant les comptes utilisateurs.
2. Ouvrir l'assistant de délégation de contrôle.
3. Ajouter le groupe `GG_Techniciens`.
4. Sélectionner la tâche de délégation de réinitialisation des mots de passe.
5. Valider la configuration.

<img width="942" height="527" alt="Groupes_UserCible" src="https://github.com/user-attachments/assets/1e9814dc-6fa7-420d-a5ab-e9570df645a7" />


### Autorisation sélectionnée

**Réinitialiser les mots de passe utilisateur et forcer le changement de mot de passe à la prochaine ouverture de session.**

Seule cette autorisation a été sélectionnée pour cette délégation

<img width="940" height="532" alt="ActiverReinitialisationMDPUser" src="https://github.com/user-attachments/assets/c5fa0714-3bd7-46ac-bae4-ff8e832ee0ec" />

<img width="1912" height="245" alt="DroitAccorderGroupes" src="https://github.com/user-attachments/assets/aea9dee7-21c4-4406-b819-642b9ca60304" />



## 5. Réinitialisation du mot de passe de Simon Sauron

La réinitialisation a été effectuée à l'aide de PowerShell et de l'interface ADSI.

### Commandes exécutées

```powershell
$dn = "CN=Simon Sauron,OU=Utilisateurs,DC=vartup,DC=local"

$u = [ADSI]("LDAP://SERVER-DC-01/" + $dn)

$pwd = Read-Host "Nouveau mot de passe" -AsSecureString

$bstr = [Runtime.InteropServices.Marshal]::SecureStringToBSTR($pwd)

try {
    $plain = [Runtime.InteropServices.Marshal]::PtrToStringBSTR($bstr)
    $u.Invoke("SetPassword", $plain)
    Write-Host "Réinitialisation réussie !" -ForegroundColor Green
}
catch {
    Write-Host $_.Exception.Message -ForegroundColor Red
}
finally {
    [Runtime.InteropServices.Marshal]::ZeroFreeBSTR($bstr)
}
```

### Résultat obtenu

```text
Nouveau mot de passe : *************

Réinitialisation réussie !
```

La commande s'est exécutée sans erreur et a retourné un message de réussite.

## 6. Vérification de la modification du mot de passe

Sur `SERVER-DC-01`, la commande suivante a été exécutée :

```powershell
Get-ADUser -Identity ss -Properties PasswordLastSet |
Format-List SamAccountName, Enabled, PasswordLastSet
```

### Résultat obtenu

```text
SamAccountName  : ss
Enabled         : True
PasswordLastSet : 14/12/2026 11:41:43
```

### Interprétation

- `SamAccountName : ss` : le compte de Simon Sauron est identifié.
- `Enabled : True` : le compte est actif.
- `PasswordLastSet` : la date et l'heure de modification du mot de passe sont enregistrées.

Cette vérification confirme que la modification du mot de passe a bien été enregistrée dans Active Directory.

## 7. Test d'authentification depuis PC-01

Pour vérifier que le nouveau mot de passe fonctionne, un test d'authentification a été réalisé depuis le poste client `PC-01`.

PC-01 utilise bien le contrôleur de domaine SERVER-DC-01.

### Test avec l'ancien mot de passe

<img width="1916" height="732" alt="AncienMDPincorrect" src="https://github.com/user-attachments/assets/d06a473b-fbc9-40b2-9ee6-3327153daca4" />

### Test avec le nouveau mot de passe

Commande exécutée :

```powershell
runas /user:VARTUP\ss cmd
```

Le nouveau mot de passe a été saisi.

Résultat attendu et obtenu :

<img width="557" height="201" alt="ConnexionAvecNouveauMDPReussi" src="https://github.com/user-attachments/assets/a839b24b-93b9-4133-95c5-72e5afacbc22" />


Ce test confirme que le nouveau mot de passe permet d'authentifier le compte Simon Sauron.

## 8. Bilan des vérifications

| Vérification | Résultat |
|---|---|
| Appartenance de Monique à GG_Techniciens | Vérifiée |
| Délégation de réinitialisation configurée | Effectuée |
| Exécution de la commande de réinitialisation | Réussie |
| Date de modification du mot de passe | Vérifiée |
| Contrôleur de domaine utilisé par PC-01 | SERVER-DC-01 |
| Authentification avec le nouveau mot de passe | Réussie |

## 9. Point de vigilance

Pour démontrer que la délégation fonctionne réellement, la commande de réinitialisation doit être exécutée avec la session ou les identifiants de Monique, et non avec un compte administrateur du domaine.

La réussite de la commande ADSI prouve la réinitialisation, mais ne prouve pas à elle seule que les droits délégués à `GG_Techniciens` ont été utilisés.

Il faut également noter que l'ancien mot de passe avait initialement permis une ouverture de session sur PC-01. Ce comportement n'a pas été expliqué définitivement dans ce TP et ne doit pas être présenté comme une validation de l'invalidation de l'ancien mot de passe.

## 10. Conclusion

Ce TP a permis de découvrir et de mettre en pratique la délégation de contrôle dans Active Directory.

La configuration réalisée permet de donner au groupe `GG_Techniciens` une autorisation ciblée de réinitialisation des mots de passe.

La réinitialisation du compte Simon Sauron a été effectuée avec succès et le nouveau mot de passe a été testé depuis PC-01.

Cette manipulation illustre une bonne pratique d'administration système : appliquer le principe du moindre privilège afin de limiter les droits accordés aux utilisateurs et aux équipes de support informatique.
