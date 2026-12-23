# 05. Sécurité

## Mesures en place
| Mesure | Détail |
|---|---|
| Réseau isolé | Le réseau LAB n'a pas de passerelle : le trafic du domaine ne sort pas |
| Comptes GLPI par défaut | Mots de passe des quatre comptes par défaut changés |
| Comptes par défaut inutilisés | `normal` et `post-only` désactivés |
| Fichier d'installation | `install.php` supprimé après l'installation |
| Racine web GLPI | Apache pointe sur le dossier `public/`, le reste des fichiers n'est pas exposé |
| Compte de base de données dédié | `glpiuser` n'a des droits que sur la base `glpi` |
| Configuration réseau Ubuntu | Fichier Netplan lisible uniquement par root |
| Réinitialisation de mot de passe | Changement obligatoire à la prochaine connexion |
| Verrouillage de compte | Après 3 mauvais mots de passe, verrouillage de 30 minutes (fenêtre d'observation de 30 minutes), appliqué à tout le domaine |
| Accès aux dossiers par groupe | Le partage `Compta` est accordé à un groupe de sécurité (`GG_Compta`), pas à des utilisateurs un par un ; héritage NTFS désactivé |
| Traçabilité des verrouillages | L'événement 4740 du contrôleur de domaine indique le compte et le poste source |
| Accès SSH | Uniquement via la redirection de port locale (127.0.0.1) |
| Documentation | Aucun mot de passe dans les documents ni dans les captures publiées |

## Commandes de sécurité
```
sudo rm -f /var/www/glpi/install/install.php
```
Supprime l'assistant d'installation de GLPI, qu'un attaquant pourrait relancer.

```
sudo chmod 600 /etc/netplan/50-cloud-init.yaml
```
Limite la lecture de la configuration réseau au seul compte root.

```
GRANT ALL PRIVILEGES ON glpi.* TO 'glpiuser'@'localhost';
```
Principe du moindre privilège : l'utilisateur applicatif n'accède qu'à sa propre base.

```
icacls C:\Shares\Compta /inheritance:r /grant "ENTREPRISE\GG_Compta:(OI)(CI)M" "BUILTIN\Administrators:(OI)(CI)F" "NT AUTHORITY\SYSTEM:(OI)(CI)F"
```
Supprime l'héritage des permissions (`/inheritance:r`) puis n'accorde l'accès qu'au groupe du service, aux administrateurs et au système : principe du moindre privilège.

```
Set-ADUser <compte> -ChangePasswordAtLogon $true
```
Après une réinitialisation, l'utilisateur choisit lui-même un mot de passe que le support ne connaît pas.

## Points à améliorer
| Point | Piste |
|---|---|
| Gestion des mots de passe des comptes de test | Un mot de passe unique par compte, gestionnaire de mots de passe |
| Partage hébergé sur le contrôleur de domaine (simplification du labo) | En production, un serveur de fichiers dédié, le contrôleur de domaine ne servant que l'annuaire |
| Un seul serveur DHCP (point de défaillance unique) | En production, deux serveurs DHCP en basculement (*failover*) |
| GLPI accessible en HTTP | Activer HTTPS avec un certificat |
| Sauvegardes non testées | Panne n°15 : restauration d'un fichier |
| Comptes GLPI locaux | Authentification via Active Directory (LDAP) |
| Un seul serveur DNS, porté par le contrôleur de domaine (panne 5 : son arrêt coupe la résolution de noms) | En production, au moins deux serveurs DNS (deux contrôleurs de domaine) et une supervision des services critiques (DNS, DHCP) |

## À savoir
- Un compte verrouillé dans Active Directory bloque les **nouvelles** ouvertures de session. Une session déjà ouverte puis déverrouillée avec les identifiants en cache peut continuer à fonctionner (voir le problème P14 du journal).
- Le DNS est une dépendance critique d'Active Directory : sans lui, les machines ne retrouvent plus le contrôleur de domaine par son nom (voir le ticket n°5). C'est une question de disponibilité plus que de confidentialité, mais elle fait partie de la sécurité de l'infrastructure.
- La politique de verrouillage s'applique à tout le domaine, y compris au compte `Administrator` : à tester sur un compte utilisateur.
