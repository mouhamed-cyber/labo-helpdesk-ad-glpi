# 02. Installation : ordre de montage

Chaque étape se termine par un **test de validation** et un **instantané VirtualBox**.

## Phase 0. Préparation
- Virtualisation activée dans le BIOS, VirtualBox installé, Hyper-V et WSL2 désactivés.
- Création d'un réseau interne VirtualBox nommé `LAB`.
- Disques virtuels créés en allocation dynamique pour économiser le SSD.

## Phase 1. SRV-DC01 (contrôleur de domaine)
1. Installation de Windows Server 2022 Standard **Desktop Experience** (le mode Core a d'abord été installé par erreur, voir le [journal des problèmes](03-journal-des-problemes.md)).
2. Installation des Guest Additions.
3. Renommage des cartes réseau (`NAT`, `LAB`), adresse fixe `192.168.10.10/24` sur LAB, DNS pointant sur lui-même.
4. Désactivation de l'enregistrement DNS de la carte NAT, pour que les clients ne reçoivent pas l'adresse `10.0.2.15`.
5. Renommage du serveur en `SRV-DC01`.
6. Installation des rôles AD DS, DNS et DHCP, création de la forêt `entreprise.local`.
7. Configuration du DHCP (étendue `192.168.10.100-200`, options DNS et domaine), autorisation du serveur DHCP dans Active Directory, puis fin de l'assistant de post-installation (création des groupes `DHCP Administrators` et `DHCP Users`).
8. Ajout d'un redirecteur DNS vers Internet.
9. Création des OU (IT, Compta, RH, Direction) et de trois utilisateurs.

**Validation :** résolution de `entreprise.local`, étendue DHCP active, utilisateurs présents dans AD. Instantané `DC-OK`.

![Étendue DHCP et utilisateurs AD](../captures/04_srv-dc01_scope-dhcp-et-utilisateurs-ad.png)
![Rôles AD DS, DHCP et DNS installés sur SRV-DC01](../captures/02b_srv-dc01_roles.png)
![Groupes DHCP créés dans Active Directory](../captures/04e_srv-dc01_groupes-dhcp.png)
![OU et utilisateurs dans Active Directory](../captures/04b_srv-dc01_utilisateurs-ad.png)
![Bail DHCP du poste client](../captures/04c_srv-dc01_dhcp-baux.png)
![Zone DNS entreprise.local après correction](../captures/04d_srv-dc01_dns.png)

## Phase 2. PC-COMPTA01 (poste utilisateur)
1. Installation de Windows 11 sur la carte LAB uniquement, création d'un compte local (pas d'Internet sur ce réseau).
2. Contrôle de la configuration obtenue par DHCP (adresse `192.168.10.100`, DNS `192.168.10.10`, suffixe `entreprise.local`).
3. Renommage du poste et jonction au domaine `entreprise.local`.
4. Première connexion avec un compte du domaine (`adiop`).

**Validation :** ouverture de session avec un compte du domaine. Instantané `Client-joint-domaine`.

![Configuration IP du client](../captures/05_pc-compta01_ipconfig-dhcp.png)
![Session ouverte avec adiop](../captures/06_pc-compta01_session-domaine-adiop.png)
![Poste, domaine et serveur d'ouverture de session](../captures/06b_pc-compta01_domaine.png)

## Phase 3. SRV-GLPI (outil de tickets)
1. Installation d'Ubuntu Server 24.04 LTS avec OpenSSH, réseau NAT + LAB.
2. Adresse fixe `192.168.10.20/24` sur LAB via Netplan.
3. Extension du volume logique (l'installateur n'avait alloué que 10 Go sur 20).
4. Correction du nom d'hôte, mises à jour système.
5. Installation d'Apache, PHP 8.3 (extensions requises par GLPI) et MariaDB.
6. Création de la base `glpi` et d'un utilisateur dédié avec droits limités à cette base.
7. Téléchargement de GLPI, Apache configuré avec le dossier `public/` comme racine web.
8. Assistant d'installation web lancé depuis le poste client : prérequis tous validés, tables créées.
9. Sécurisation : mots de passe des comptes par défaut changés, fichier `install.php` supprimé.

**Validation :** connexion à GLPI depuis PC-COMPTA01. Instantané de SRV-GLPI.

![Prérequis GLPI, partie 1](../captures/07a_glpi-prerequis-1.png)
![Prérequis GLPI, partie 2](../captures/07b_glpi-prerequis-2.png)
![Prérequis GLPI, partie 3](../captures/07c_glpi-prerequis-3.png)
![Installation terminée](../captures/08_glpi-installation-terminee.png)

## Phase 4. Premier cycle de ticket
Configuration de GLPI comme un vrai helpdesk :
- **Catégories de tickets (7)** : Compte et mot de passe, Reseau, Materiel, Logiciel, Messagerie, Imprimante, Acces et partage.
- **Comptes de test** : `adiop` et `mfall` (profil Self-Service), `tech1` (profil Technician), en plus des comptes par défaut et du compte système `glpi-system`. Les comptes par défaut inutilisés `normal` et `post-only` sont **désactivés**.
- **Données de démonstration** désactivées : le tableau de bord reflète l'état réel de GLPI.
- Ouverture du ticket n°1 par l'utilisateur, traitement et clôture par le technicien. Détail dans le [journal des tickets](04-tickets.md).

![Comptes GLPI](../captures/13_glpi_utilisateurs.png)
![Catégories de tickets](../captures/14_glpi_categories.png)
![État de SRV-GLPI et version de GLPI](../captures/12_srv-glpi_etat-et-version.png)
![Tableau de bord après désactivation de la démonstration](../captures/09_glpi-tableau-de-bord.png)

## Choix techniques
| Choix | Raison |
|---|---|
| Windows Server en Desktop Experience | Les consoles graphiques (AD, DHCP, DNS) sont celles d'un vrai support |
| Disques dynamiques | Le SSD n'avait que 63 Go libres |
| Instantané après chaque étape | Retour en arrière rapide après un échec ou une panne simulée |
| GLPI utilisé depuis le client | Un technicien utilise l'outil de tickets depuis un poste du réseau |

## Instantanés VirtualBox
| VM | Instantanés (du plus ancien au plus récent) | Rôle |
|---|---|---|
| SRV-DC01 | `DC-OK`, `Avant-pannes` | Domaine, DNS et DHCP configurés, puis état sain avant les simulations (groupes DHCP créés, DNS corrigé). L'instantané `Reseau-OK` a été supprimé pour économiser de l'espace |
| PC-COMPTA01 | `Client-joint-domaine`, `Avant-pannes` | Client joint au domaine, puis état sain avant les simulations |
| SRV-GLPI | `Ubuntu-OK`, `GLPI-Config-OK` | Système de base, puis GLPI installé et configuré (catégories, comptes, ticket n°1). L'instantané intermédiaire `GLPI-OK` a été supprimé pour économiser de l'espace |

**Règle appliquée :** un instantané « Avant-pannes » par machine permet de revenir à un état sain après chaque panne simulée. Un instantané n'est refait que si l'état de la VM a changé depuis le précédent.

![Instantanés de SRV-GLPI](../captures/01c_virtualbox_instantanes_srv-glpi.png)
![Instantanés de SRV-DC01](../captures/01c_virtualbox_instantanes_srv-dc01.png)
![Instantanés de PC-COMPTA01](../captures/01c_virtualbox_instantanes_pc-compta01.png)
