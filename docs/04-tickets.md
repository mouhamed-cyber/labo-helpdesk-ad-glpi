# 04. Journal des tickets

## Méthode appliquée à chaque ticket
1. **Symptôme** décrit par l'utilisateur, avec le contexte.
2. **Diagnostic** : vérifications effectuées et cause identifiée.
3. **Action** corrective.
4. **Test final** avec l'utilisateur.
5. **Solution** rédigée dans GLPI, puis clôture.

## Récapitulatif
| N° | Titre | Type | Catégorie | Demandeur | Assigné à | Statut |
|---|---|---|---|---|---|---|
| 1 | Impossible d'ouvrir ma session | Incident | Compte et mot de passe | Awa Diop | tech | Clôturé |
| 2 | Compte bloque apres plusieurs essais de connexion | Incident | Compte et mot de passe | Awa Diop | tech1 | Clôturé |
| 3 | Acces refuse au dossier Compta | Incident | Acces et partage | Awa Diop | non renseigné | Clôturé |
| 4 | Plus de connexion reseau sur le poste | Incident | Reseau | Awa Diop | tech1 | Clôturé |
| 5 | Impossible d'ouvrir les dossiers partages par leur nom | Incident | Reseau | Awa Diop | tech1 | Clôturé |

## Ticket n°1. Impossible d'ouvrir ma session
| Champ | Valeur |
|---|---|
| Ouverture | 2026-11-11 13:18 |
| Résolution | 2026-11-11 13:39 |
| Clôture | 2026-11-11 13:40 |
| Type / catégorie | Incident / Compte et mot de passe |

**Symptôme :** l'utilisateur n'arrive pas à se connecter à son poste.

**Diagnostic :** vérification du compte dans Active Directory : compte actif (`Enabled = True`) et non verrouillé (`LockedOut = False`). Cause retenue : mot de passe oublié.

**Action :** réinitialisation du mot de passe dans Active Directory, avec changement obligatoire à la prochaine connexion.

**Test final :** connexion vérifiée sur PC-COMPTA01 avec le compte `adiop` : Windows a demandé un nouveau mot de passe, que l'utilisateur a défini.

**Solution enregistrée dans GLPI :** mot de passe réinitialisé dans Active Directory, changement obligatoire à la prochaine connexion, connexion testée avec succès.

**Durée de traitement :** 22 minutes environ.

![Ticket créé et assigné](../captures/10_ticket-1-cree-et-assigne.png)
![Ticket clôturé](../captures/11_ticket-1-cloture.png)

## Ticket n°2. Compte bloque apres plusieurs essais de connexion
| Champ | Valeur |
|---|---|
| Ouverture | 2026-11-16 12:18 |
| Résolution | 2026-11-16 12:55 |
| Clôture | 2026-11-16 12:55 |
| Type / catégorie | Incident / Compte et mot de passe |
| Demandeur / technicien | adiop (Awa Diop) / tech1 |

**Symptôme :** l'utilisateur n'arrive plus à ouvrir sa session. Message affiché à l'écran de connexion : « The referenced account is currently locked out and may not be logged on to. »

![Message à l'écran de connexion](../captures/T02_ecran-connexion-compte-verrouille.png)

**Diagnostic :**
1. `Search-ADAccount -LockedOut` : le compte `adiop` apparaît avec `LockedOut = True`.
2. Événement **4740** (« A user account was locked out ») dans le journal de sécurité du contrôleur de domaine : compte `adiop`, **Caller Computer Name : PC-COMPTA01**. Les mauvais mots de passe viennent donc bien du poste de l'utilisateur.

![Compte verrouillé dans Active Directory](../captures/T02_search-adaccount-compte-verrouille.png)
![Événement 4740](../captures/T02_evenement-4740-caller-computer.png)

**Action :** `Unlock-ADAccount -Identity adiop`.

![Déverrouillage](../captures/T02_unlock-adaccount.png)

**Test final :** `LockedOut = False` dans Active Directory, et ouverture de session réussie sur PC-COMPTA01 (`whoami` renvoie `entreprise\adiop`).

![Vérification dans Active Directory](../captures/T02_verification-compte-deverrouille.png)
![Session ouverte sur PC-COMPTA01](../captures/T02_pc-compta01_whoami-adiop.png)

**Solution enregistrée dans GLPI :** account locked out after 3 failed sign-in attempts (domain lockout policy). Verified in Active Directory, unlocked the account, user able to sign in. User reminded to contact support after two failed attempts.

![Ticket clôturé](../captures/T02_ticket-2-cloture.png)

**À améliorer :** les étapes de diagnostic n'ont pas été notées en suivis avant la solution. Pour les prochains tickets, chaque vérification est consignée dans un suivi au fur et à mesure.

## Ticket n°3. Acces refuse au dossier Compta
| Champ | Valeur |
|---|---|
| Ouverture | 2026-11-17 11:03 environ (heure GLPI) |
| Solution acceptée | 2026-11-17 11:14 |
| Type / catégorie | Incident / Acces et partage |
| Demandeur / technicien | adiop (Awa Diop) / ticket ouvert par tech1, champ « Assigned To » non renseigné |

**Contexte :** le dossier `\\SRV-DC01\Compta` est partagé. L'accès est accordé au seul groupe de sécurité `GG_Compta` (permissions du partage et permissions NTFS). L'utilisateur, nouveau dans le service, n'a pas été ajouté au groupe.

![Préparation du partage](../captures/T03_preparation-partage-srv-dc01.png)

**Symptôme :** en ouvrant `\\SRV-DC01\Compta`, Windows affiche : « You do not have permission to access \\SRV-DC01\Compta. Contact your network administrator to request access. »

![Message d'erreur](../captures/T03_erreur-acces-refuse.png)

**Diagnostic :**
1. `whoami /groups` sur le poste : le groupe `ENTREPRISE\GG_Compta` ne figure pas dans la liste.
2. Le groupe `GG_Compta`, créé pour ce service, ne contenait aucun membre.

![Groupes de l'utilisateur avant correction](../captures/T03_whoami-groups-avant-correction.png)

**Action :** `Add-ADGroupMember -Identity GG_Compta -Members adiop`, puis vérification avec `Get-ADGroupMember GG_Compta`.

![Ajout au groupe](../captures/T03_ajout-au-groupe-gg-compta.png)

**Test final :** après fermeture et réouverture de la session, `\\SRV-DC01\Compta` s'ouvre (le dossier est vide, ce qui est normal).

![Accès rétabli](../captures/T03_acces-reussi.png)

**Solution enregistrée dans GLPI :** user was not a member of the security group GG_Compta, which grants access to the Compta share. Added the user to the group in Active Directory. After signing out and back in, the user can access the share.

![Ticket clôturé avec ses suivis](../captures/T03_ticket-3-cloture.png)

**Point à retenir :** un droit obtenu par appartenance à un groupe ne s'applique qu'à la **prochaine ouverture de session** : le jeton de sécurité de l'utilisateur est créé à la connexion.

**À améliorer :** renseigner le technicien dans « Assigned To » dès la création du ticket, et relire la solution avant de la valider.

## Ticket n°4. Plus de connexion reseau sur le poste
| Champ | Valeur |
|---|---|
| Ouverture | 2026-11-18 11:50 |
| Résolution | 2026-11-18 12:07 |
| Clôture | 2026-11-18 12:07 |
| Type / catégorie | Incident / Reseau |
| Demandeur / technicien | adiop (Awa Diop) / tech1 (assigné) |

**Contexte :** le DHCP de SRV-DC01 est la seule source d'adresses du réseau LAB. Le poste n'a pas d'adresse fixe. Le ticket est ouvert **avant** la panne, depuis SRV-DC01, car le poste perd l'accès à GLPI quand le réseau tombe.

**Provocation :** arrêt du service DHCP sur SRV-DC01, puis `ipconfig /release` sur le poste pour libérer le bail tout de suite.

![Arrêt du service DHCP](../captures/T04_stop-service-dhcpserver.png)
![Libération du bail](../captures/T04_ipconfig-release.png)

**Symptôme :** `ipconfig /renew` échoue : « An error occurred while renewing interface Ethernet : unable to contact your DHCP server. Request has timed out. »

![Échec du renouvellement](../captures/T04_ipconfig-renew-echec.png)

**Diagnostic**, consigné en trois suivis avant la solution :
1. `ipconfig /all` : adresse **APIPA `169.254.151.126`** (masque `255.255.0.0`), aucun serveur DHCP indiqué, serveurs DNS factices `fec0:0:0:ffff::1` à `::3`. Suivi : *ipconfig shows an APIPA address (169.254.x.x): the client received no answer from a DHCP server.*
2. Câble virtuel : adaptateur réseau activé dans VirtualBox. Suivi : *Network cable is connected (virtual adapter enabled). The problem is not the cable.*
3. Sur SRV-DC01, `Get-Service DHCPServer` : état **Stopped**. Suivi : *DHCP server service is stopped on SRV-DC01.*

![ipconfig /all avec l'adresse APIPA](../captures/T04_ipconfig-all-apipa.png)
![Service DHCP arrêté](../captures/T04_get-service-dhcp-stopped.png)

**Action :** `Start-Service DHCPServer` (le service met quelques secondes à démarrer : les messages « Waiting for service... to start » sont normaux), puis `Get-Service DHCPServer` : état **Running**.

![Redémarrage du service DHCP](../captures/T04_start-service-dhcp.png)

**Test final :**
- `ipconfig /renew` : adresse `192.168.10.100`, masque `255.255.255.0`, suffixe DNS `entreprise.local`.
- `ping 192.168.10.10` : 4 réponses, 0 % de perte.
- `nslookup entreprise.local` : répond `192.168.10.10`.

![Adresse récupérée](../captures/T04_ipconfig-renew-succes.png)
![Ping et résolution DNS](../captures/T04_ping-nslookup-apres-correction.png)

**Solution enregistrée dans GLPI :** the DHCP Server service was stopped on SRV-DC01, so the client could not get an IP address (APIPA 169.254.x.x). Restarted the service, the client renewed its lease and got 192.168.10.100. Network access verified (ping and DNS).

![Ticket clôturé avec ses suivis](../captures/T04_ticket-4-cloture.png)

**Points à retenir :**
- Une adresse en **`169.254.x.x`** (APIPA) signifie que le client n'a reçu aucune réponse DHCP : première piste, le câble, puis le service DHCP, puis l'étendue.
- Dans la réalité, un client garde son adresse jusqu'à la fin du bail (8 jours ici) : l'arrêt du DHCP ne se voit qu'au renouvellement ou pour un nouvel appareil. Ici, `ipconfig /release` a accéléré le symptôme pour la simulation.
- Il n'y a pas de passerelle par défaut : c'est voulu, le réseau LAB est isolé.
- `Server: UnKnown` dans `nslookup` est normal : il n'existe pas de zone de recherche inversée.

## Ticket n°5. Impossible d'ouvrir les dossiers partages par leur nom
| Champ | Valeur |
|---|---|
| Ouverture | 2026-11-19 11:55 |
| Résolution | 2026-11-19 12:15 |
| Clôture | 2026-11-19 12:15 (solution acceptée) |
| Type / catégorie | Incident / Reseau |
| Demandeur / technicien | adiop (Awa Diop) / tech1 (assigné) |

**Contexte :** SRV-DC01 est le seul serveur DNS du réseau LAB et Active Directory en dépend. Le ticket est ouvert **avant** la panne, depuis SRV-DC01, car le poste ne doit pas dépendre du réseau pour joindre GLPI (GLPI est atteint par son adresse IP).

![Ticket créé et assigné](../captures/T05_ticket-5-cree.png)

**Provocation :** arrêt du service DNS sur SRV-DC01, puis vidage du cache DNS du poste pour que le symptôme soit immédiat.

![Arrêt du service DNS](../captures/T05_stop-service-dns.png)

**Symptôme :**
- `ping 192.168.10.10` répond (0 % de perte) : le réseau fonctionne.
- `ping srv-dc01.entreprise.local` échoue : « Ping request could not find host srv-dc01.entreprise.local. Please check the name and try again. »
- `nslookup srv-dc01.entreprise.local` : « DNS request timed out » (délai de 2 secondes, plusieurs essais), puis « Request to UnKnown timed-out ».
- Ouverture de `\\srv-dc01.entreprise.local\Compta` (nom complet) : « Windows cannot access \\srv-dc01.entreprise.local\Compta. Check the spelling of the name. Otherwise, there might be a problem with your network. »
- Ouverture de `\\192.168.10.10\Compta` (adresse IP) : le dossier s'ouvre. Le serveur et le partage fonctionnent, seule la résolution de noms est en cause.

![Ping par adresse IP et par nom](../captures/T05_ping-ip-ok-ping-nom-echec.png)
![nslookup : délai dépassé](../captures/T05_nslookup-timeout.png)
![Accès par le nom complet : échec](../captures/T05_acces-partage-nom-complet-echec.png)
![Accès par l'adresse IP : réussi](../captures/T05_acces-partage-ip-ok.png)

**Diagnostic**, consigné en quatre suivis avant la solution :
1. `ping 192.168.10.10` répond : réseau et DHCP fonctionnent, le partage s'ouvre par l'adresse IP. Suivi : *ping 192.168.10.10 replies: the network and DHCP are working. The share opens with the IP address (\\192.168.10.10\Compta).*
2. `ipconfig /all` : adresse `192.168.10.100`, serveur DNS `192.168.10.10`. Suivi : *ipconfig /all: IP address is correct and the DNS server is 192.168.10.10. The client configuration is correct.*
3. `nslookup srv-dc01.entreprise.local` : délai dépassé. Suivi : *nslookup srv-dc01.entreprise.local: DNS request timed out. ping by name fails (could not find host). The DNS server does not answer.*
4. Sur SRV-DC01, `Get-Service DNS` : état **Stopped**. Suivi : *Get-Service DNS on SRV-DC01: status is Stopped. The DNS Server service is not running, so the client cannot resolve names.*

![ipconfig /all : configuration correcte](../captures/T05_ipconfig-all-dns.png)
![Service DNS arrêté](../captures/T05_get-service-dns-stopped.png)

**Action :** démarrage du service DNS sur SRV-DC01, puis vérification de son état : **Running**.

![Redémarrage du service DNS](../captures/T05_start-service-dns.png)

**Test final :**
- Cache DNS du poste vidé, puis `nslookup srv-dc01.entreprise.local` renvoie `192.168.10.10`.
- `ping srv-dc01.entreprise.local` : 4 réponses depuis `192.168.10.10`, 0 % de perte.
- `\\srv-dc01.entreprise.local\Compta` s'ouvre (dossier vide, normal).

![Résolution de noms rétablie](../captures/T05_nslookup-apres-correction.png)
![Accès au partage par le nom complet](../captures/T05_acces-partage-reussi.png)

**Solution enregistrée dans GLPI :** the DNS Server service was stopped on SRV-DC01: the client could reach the server by IP address but could not resolve names. Restarted the service and flushed the client DNS cache. Name resolution and access to the share verified. (Solution relue avant validation, sans faute.)

![Suivis du ticket](../captures/T05_ticket-5-suivis.png)
![Ticket clôturé avec ses suivis et la solution](../captures/T05_ticket-5-cloture.png)

**Durée de traitement :** 20 minutes environ.

**Points à retenir :**
- **Ping par adresse IP qui répond et ping par nom qui échoue = problème de résolution de noms (DNS)**, pas de réseau. C'est le réflexe de diagnostic à connaître.
- Différence avec la panne 4 : sans DHCP, le poste n'a **aucune adresse** (APIPA `169.254.x.x`) ; sans DNS, le poste a une adresse correcte mais **ne retrouve plus les machines par leur nom**.
- Le serveur DNS configuré sur le poste était le bon (`192.168.10.10`) : le problème était donc côté serveur, pas côté poste.
- Pour la simulation, le test se fait avec le nom **complet** : avec un nom court, Windows peut retrouver le serveur par NetBIOS ou LLMNR et masquer la panne.
- Dans un vrai domaine, un DNS arrêté a d'autres effets : ouverture de session et stratégies de groupe dépendent de lui. Ici l'utilisateur déjà connecté ne perd que les accès par nom.

## Notes sur GLPI 12
- Le bouton **Answer** crée un **suivi** (*followup*). La flèche à côté propose les autres actions : tâche, **solution**, document, demande d'approbation.
- Après l'ajout d'une solution, GLPI ajoute « Solution Approved » et passe le ticket en **Closed** lorsque la solution est acceptée.
- Sur un ticket clôturé, il faut cliquer sur **Reopen** avant d'ajouter un suivi.
