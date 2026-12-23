# Labo Help Desk : Active Directory, GLPI et support utilisateur

Un réseau de petite entreprise monté sur VirtualBox pour pratiquer le support informatique : domaine Windows, DHCP, DNS, partages, outil de tickets, pannes provoquées puis résolues.

**Auteur :** Mouhamed Ba (L3 Informatique, option sécurité informatique)
**Début :** novembre 2026
**Statut :** infrastructure terminée, 5 pannes traitées et documentées sur 15 prévues

## Ce que montre ce projet
- Administration Active Directory : unités d’organisation, utilisateurs, groupes, politique de verrouillage
- Services réseau : DHCP, DNS, partage de fichiers avec permissions NTFS
- Installation de GLPI sur Ubuntu Server (Apache, PHP, MariaDB)
- Diagnostic méthodique et traçabilité des interventions dans des tickets

## Exemple d’intervention
**« Impossible d’ouvrir les dossiers partagés par leur nom »** : le ping par adresse IP répond, le ping par nom échoue. La configuration du poste est correcte, le service DNS du serveur est arrêté. Après redémarrage, la résolution et l’accès au partage sont vérifiés. Détail dans le [ticket n°5](docs/04-tickets.md).

## Objectif
Reproduire l'environnement d'une petite entreprise (une vingtaine d'employés) pour pratiquer le support informatique de niveau 1 et 2 : gestion des comptes, diagnostic de pannes, traitement de tickets et documentation des interventions.

## Architecture
```mermaid
flowchart TB
    I((Internet)) --- N[NAT VirtualBox]
    N --- DC[SRV-DC01<br/>AD, DNS, DHCP<br/>192.168.10.10]
    N --- G[SRV-GLPI<br/>GLPI<br/>192.168.10.20]
    DC --- L{{Réseau interne LAB<br/>192.168.10.0/24}}
    G --- L
    L --- P[PC-COMPTA01<br/>client DHCP]
```

## Environnement
| Composant | Rôle | Version |
|---|---|---|
| HP EliteBook 745 G5 (16 Go RAM) | Machine hôte | Windows + VirtualBox |
| SRV-DC01 | Contrôleur de domaine : Active Directory, DNS, DHCP | Windows Server 2022 Standard (Desktop Experience) |
| PC-COMPTA01 | Poste utilisateur joint au domaine | Windows 11 IoT Enterprise LTSC (évaluation) |
| SRV-GLPI | Gestion de tickets et d'inventaire | Ubuntu Server 24.04 LTS, Apache, PHP 8.3, MariaDB 10.11, GLPI 12.0.1 |

Domaine : `entreprise.local`, réseau interne isolé `192.168.10.0/24`.

## Contenu du dossier
| Fichier | Contenu |
|---|---|
| [docs/01-architecture.md](docs/01-architecture.md) | Schéma réseau, machines, adressage, structure du domaine |
| [docs/02-installation.md](docs/02-installation.md) | Ordre de montage, choix techniques et validations |
| [docs/03-journal-des-problemes.md](docs/03-journal-des-problemes.md) | Problèmes rencontrés pendant le montage : symptôme, cause, solution |
| [docs/04-tickets.md](docs/04-tickets.md) | Journal des tickets traités dans GLPI |
| [docs/05-securite.md](docs/05-securite.md) | Mesures de sécurité en place et points à améliorer |
| [captures/](captures/) | Captures d'écran qui servent de preuves |

## Avancement
- [x] Infrastructure : domaine, DNS, DHCP, utilisateurs, client joint au domaine
- [x] GLPI installé et sécurisé
- [x] Catégories de tickets (7) et comptes de test créés dans GLPI, démonstration et comptes inutilisés désactivés
- [x] Instantanés de référence pris (état sain avant les pannes)
- [x] Cycle complet d'un ticket (création, assignation, résolution, clôture)
- [ ] Simulation de 15 pannes courantes (5 sur 15 terminées)
- [ ] Liaison de GLPI avec Active Directory (LDAP)
- [ ] Sauvegarde et restauration testées
- [ ] Rapport final

## Pannes simulées
| N° | Panne | État |
|---|---|---|
| 1 | Mot de passe oublié | Terminée (ticket n°1) |
| 2 | Compte verrouillé | Terminée (ticket n°2) |
| 3 | Pas d'accès à un dossier partagé | Terminée (ticket n°3) |
| 4 | Pas d'adresse IP (DHCP arrêté) | Terminée (ticket n°4) |
| 5 | DNS qui ne résout plus | Terminée (ticket n°5) |
| 6 | Poste sorti du domaine (relation de confiance rompue) | À faire |
| 7 | Profil utilisateur corrompu | À faire |
| 8 | Imprimante hors ligne | À faire |
| 9 | Poste très lent | À faire |
| 10 | Échec d'une mise à jour Windows | À faire |
| 11 | Profil Outlook cassé | À faire |
| 12 | Conflit d'adresse IP ou câble débranché | À faire |
| 13 | Heure désynchronisée (erreurs Kerberos) | À faire |
| 14 | Périphérique USB bloqué par une GPO | À faire |
| 15 | Fichier supprimé à restaurer depuis la sauvegarde | À faire |

> Aucun mot de passe réel ne figure dans cette documentation.
