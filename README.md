# 🐕 BloodHound — Audit de sécurité Active Directory

Projet Epitech réalisé avec Gaspard Bry : audit offensif d'un domaine Active Directory volontairement vulnérable (`HOUNDLABS.EPI`), avec un rapport de pentest professionnel rédigé pour chaque compromission.

> Les rapports PDF de ce dépôt ont été caviardés : les identifiants, hashes, adresses IP et flags de l’environnement de lab sont masqués.

## 🎯 Objectif

Partir d'un simple compte de domaine à bas privilège et, en cartographiant le domaine avec BloodHound, enchaîner les erreurs de configuration jusqu'à compromettre des machines et des comptes à privilèges.

Chaque investigation a donné lieu à un rapport structuré : **résumé exécutif**, **périmètre et méthodologie**, **analyse technique**, **impact** et **recommandations de remédiation**.

## 🧰 Outils

`bloodhound-python` · `BloodHound` · `jq` · `netexec (nxc)` · `Impacket` (GetNPUsers, GetUserSPNs) · `hashcat` · `evil-winrm` · `bloodyAD` · `certipy` · `smbclient` · `faketime` · `nmap`

## 🔓 Vulnérabilités exploitées

| # | Investigation | Technique | Remédiation principale |
|---|---|---|---|
| 01 | No preauth needed | **AS-REP Roasting** : compte sans pré-authentification Kerberos, hash cracké hors-ligne | Réactiver la pré-authentification, politique de mots de passe robuste |
| 02 | Dangerous services | **Kerberoasting** : ticket de service d'un compte à SPN cracké hors-ligne | Comptes de service gérés (gMSA), mots de passe longs et aléatoires |
| 03 | Instructions unclear | **Password spraying** : mot de passe par défaut jamais changé | Changement obligatoire à la première connexion |
| 04 | Catastrophic failure | Mots de passe en clair dans l'attribut `description`, mémo RH sur un partage SMB, **dump des secrets LSA** | Audit des attributs AD, restriction des partages |
| 05 | Baton passer | **Pass-the-Hash** : même mot de passe administrateur local sur plusieurs machines | Déployer LAPS |
| 06 | A verbose description | Identifiants lisibles par tout le domaine via **LDAP** | Ne jamais stocker de secrets dans les attributs AD |
| 07 | Rise of the machines | Abus d'**ACL** depuis un compte machine (`WriteOwner` → `GenericAll`), puis **Targeted Kerberoasting** via `WriteSPN` | Auditer les ACE des comptes machine |
| 12 | Reversible encryption | **GPP / cpassword** dans SYSVOL (MS14-025), déchiffrable avec la clé AES publiée par Microsoft | Supprimer les fichiers GPP contenant des mots de passe |
| 14 | That's not my password | Abus du droit **ForceChangePassword** | Revue des droits étendus délégués |
| 15 | Service changer | Droit d'écriture sur un utilisateur → ajout d'un SPN → **Targeted Kerberoasting** | Corriger les DACL trop permissives |
| 16 | Shadowy technique | **Shadow Credentials** (`AddKeyCredentialLink`) puis authentification PKINIT | Surveiller `msDS-KeyCredentialLink` |
| 17 | Dark Kerberos magic | `MachineAccountQuota` + **RBCD** (S4U2Self / S4U2Proxy) → impersonation de l'administrateur, shell SYSTEM | Passer `ms-DS-MachineAccountQuota` à 0, auditer la délégation |

## 📚 Ce que j'en retiens

- Lire un domaine AD comme un **graphe d'attaque** : un droit anodin sur un objet devient un chemin vers l'administration.
- Les comptes **machine** et les **groupes** portent des droits aussi dangereux que les utilisateurs et sont souvent moins audités.
- Rédiger un rapport utile pour un client : expliquer l'impact métier et proposer une remédiation concrète, pas seulement montrer l'exploit.
