# 01. Architecture

## Machine hôte
- HP EliteBook 745 G5, 16 Go de RAM, SSD de 256 Go (environ 63 Go libres au départ)
- Hyperviseur : VirtualBox. Virtualisation AMD-V (SVM) activée dans le BIOS.
- Contrainte principale : l'espace disque. Tous les disques virtuels sont en **allocation dynamique**.

## Schéma réseau
```
                    Internet
                       |
              [NAT VirtualBox 10.0.2.0/24]
                 |               |
             SRV-DC01         SRV-GLPI          PC-COMPTA01
                 |               |                  |
   ==================================================================
         Réseau interne « LAB » : 192.168.10.0/24 (sans passerelle)
   ==================================================================
```

## Machines
| Machine | Rôle | RAM | Disque | Réseau |
|---|---|---|---|---|
| SRV-DC01 | AD DS, DNS, DHCP | 3 Go | 50 Go (dynamique) | NAT `10.0.2.15` + LAB `192.168.10.10` (fixe) |
| SRV-GLPI | GLPI, Apache, MariaDB | 2 Go | 20 Go (dynamique) | NAT `10.0.2.15` + LAB `192.168.10.20` (fixe) |
| PC-COMPTA01 | Poste utilisateur | 3 Go | 40 Go (dynamique) | LAB uniquement, DHCP (`192.168.10.100` observée) |

Accès d'administration à SRV-GLPI depuis l'hôte : SSH via une redirection de port VirtualBox (port hôte 2222 vers port 22).

Chaque VM utilise 2 processeurs virtuels. PC-COMPTA01 est configurée en EFI avec TPM 2.0 et Secure Boot (exigences de Windows 11).

![Configuration de SRV-DC01 et liste des VM du labo](../captures/01b_virtualbox_config_srv-dc01.png)
![Configuration de SRV-GLPI](../captures/01b_virtualbox_config_srv-glpi.png)
![Configuration de PC-COMPTA01](../captures/01b_virtualbox_config_pc-compta01.png)

## Adressage et services réseau
| Élément | Valeur |
|---|---|
| Domaine | `entreprise.local` |
| Réseau LAB | `192.168.10.0/24`, sans passerelle (réseau isolé) |
| Plage DHCP | `192.168.10.100` à `192.168.10.200` |
| Options DHCP | DNS `192.168.10.10`, suffixe `entreprise.local` |
| DNS | Serveur `192.168.10.10`, redirecteur vers `8.8.8.8` |
| Serveurs | Adresses fixes hors plage DHCP (`.10` et `.20`) |

## Structure du domaine
Unités d'organisation : **IT, Compta, RH, Direction**.

| Utilisateur | Compte | OU |
|---|---|---|
| Awa Diop | `adiop` | Compta |
| Moussa Fall | `mfall` | RH |
| Ibrahima Ndiaye | `indiaye` | Direction |

## Partage de fichiers
| Élément | Valeur |
|---|---|
| Chemin réseau | `\\SRV-DC01\Compta` |
| Dossier local | `C:\Shares\Compta` sur SRV-DC01 |
| Groupe d'accès | `GG_Compta` (groupe global, OU Compta) |
| Permissions | Partage : contrôle total pour `GG_Compta`. NTFS : modification pour `GG_Compta`, contrôle total pour les administrateurs et SYSTEM, héritage désactivé |

## Choix d'architecture
- **Deux cartes réseau** sur les serveurs : le NAT donne l'accès Internet (mises à jour), le réseau LAB simule le réseau interne de l'entreprise.
- **Le client n'a que la carte LAB** : il reçoit ses paramètres du DHCP et dépend du DNS du domaine, comme un vrai poste.
- **Aucune passerelle sur LAB** : évite que le trafic du domaine parte vers Internet.
- **DNS** : le serveur à deux cartes n'enregistre que son adresse LAB et n'écoute que sur celle-ci (voir le problème P13 du journal).

![Hostname, adresses IP et ping du serveur](../captures/03_srv-dc01_hostname-ip-ping.png)

## Limites connues
- **Pas de zone de recherche inversée** : `nslookup` affiche `Server: UnKnown` (l'adresse du serveur DNS ne se résout pas en nom). Sans conséquence pour le labo, à ajouter plus tard comme exercice.
