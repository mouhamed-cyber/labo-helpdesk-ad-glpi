# 03. Journal des problèmes rencontrés

Chaque entrée suit le même format : symptôme, cause, solution, leçon.

## P01. Windows Server installé en mode Core
- **Symptôme :** après l'installation, seul un menu texte (`sconfig`) s'affiche, sans interface graphique.
- **Cause :** l'installation automatique de VirtualBox (fichier de disquette « Unattended ») a choisi l'édition sans interface graphique.
- **Solution :** suppression de la VM et du disque, recréation avec l'option « Skip Unattended Installation », choix manuel de l'édition **Desktop Experience**.
- **Leçon :** toujours vérifier l'édition choisie à l'installation.

![sconfig en mode Core](../captures/P01_windows-server-installe-en-core.png)

## P02. L'installation redémarre en boucle sur le CD
- **Symptôme :** la VM relance l'installateur après un redémarrage.
- **Cause :** une touche pressée au message « Press any key to boot from CD or DVD », ou ordre de démarrage avec le lecteur optique en premier.
- **Solution :** ne rien presser après le premier redémarrage, ou placer le disque dur en premier dans l'ordre de démarrage.
- **Leçon :** une installation Windows redémarre plusieurs fois, c'est normal.

## P03. Commande PowerShell non reconnue
- **Symptôme :** `Get-DhcpServer4Scope` et `Get -ADUser` renvoient « term not recognized ».
- **Cause :** faute de frappe (`v4` manquant, espace en trop).
- **Solution :** `Get-DhcpServerv4Scope` et `Get-ADUser`. La complétion avec la touche Tab évite ces erreurs.
- **Récurrence (panne 2) :** `Unlock -ADAccount`, `Unlock-ADAcount`, `SamAccount` au lieu de `SamAccountName`, et l'ID d'événement `7440` au lieu de `4740` (aucun résultat, car cet ID n'existe pas). Penser à relire la commande avant de la lancer.

## P04. Commandes collées sur une seule ligne dans PowerShell
- **Symptôme :** le prompt devient `>>` et rien ne se passe.
- **Cause :** plusieurs commandes collées d'un coup, fusionnées en une seule.
- **Solution :** `Ctrl+C` pour annuler, puis exécuter les commandes une par une.

## P05. Volume Ubuntu trop petit
- **Symptôme :** `Usage of /: 45.6% of 9.75GB` alors que le disque fait 20 Go.
- **Cause :** l'installateur LVM n'alloue par défaut que la moitié du disque.
- **Solution :** extension du volume logique à 100 % de l'espace libre, avec redimensionnement du système de fichiers.

## P06. Nom d'hôte erroné
- **Symptôme :** le prompt affiche `srv-gpli` au lieu de `srv-glpi`.
- **Cause :** faute de frappe à l'installation.
- **Solution :** correction avec `hostnamectl`.

## P07. Apache ne démarre pas (module `rewrite`)
- **Symptôme :** `Invalid command 'RewriteEngine'`, puis `Couldn't connect to server` sur le port 80.
- **Cause :** le module `rewrite` n'était pas activé alors que le site GLPI l'utilise.
- **Solution :** activation du module, test de syntaxe de la configuration, redémarrage d'Apache.
- **Leçon :** tester la configuration avant de redémarrer.

![Erreur du module rewrite](../captures/P02_apache-erreur-module-rewrite.png)

## P08. GLPI : « Unable to write in the files/_cache directory »
- **Symptôme :** message d'erreur à la place de l'assistant d'installation.
- **Cause :** les fichiers de GLPI n'appartenaient pas à l'utilisateur du serveur web (`www-data`).
- **Solution :** changement du propriétaire et des permissions sur `/var/www/glpi`, puis redémarrage d'Apache.

![Erreur de permissions](../captures/P03_glpi-erreur-permissions-cache.png)

## P09. Extinction d'une VM pendant l'installation de GLPI
- **Symptôme :** une machine virtuelle s'éteint après le clic sur « Continue » de l'assistant.
- **Cause :** non confirmée. Hypothèse : manque de mémoire de l'hôte avec trois VM allumées. Le journal d'Ubuntu ne contenait aucune trace de saturation mémoire.
- **Mesures :** fermer les applications inutiles, réduire la RAM de SRV-DC01 et PC-COMPTA01 à 3 072 Mo (SRV-GLPI reste à 2 048 Mo), démarrer dans l'ordre serveur de domaine, serveur GLPI, poste client.
- **Leçon :** garder le Gestionnaire des tâches visible pendant les opérations lourdes et ne pas conclure sans preuve.

## P10. Accès refusé à la base de données
- **Symptôme :** `Access denied for user 'glpiuser'@'localhost'`.
- **Cause :** mot de passe erroné ou compte mal créé (la création s'était faite pendant un collage de commandes mélangées). Cause exacte non déterminée.
- **Solution :** réinitialisation du mot de passe de l'utilisateur, plugin d'authentification `mysql_native_password`, droits limités à la base `glpi`. L'installation a ensuite abouti.
- **Leçon :** vérifier chaque compte créé avant de continuer.

![Accès refusé à la base](../captures/P04_glpi-acces-refuse-base-de-donnees.png)

## P11. Commandes perdues pendant un collage multiligne
- **Symptôme :** des commandes ne s'exécutent pas ou se mélangent dans le terminal SSH.
- **Cause :** collage de plusieurs lignes d'un coup.
- **Solution :** coller un bloc court à la fois et vérifier le résultat de chaque commande. Ce problème est à l'origine de P07 et P08.

## P12. Alerte « Post-deployment configuration » du DHCP
- **Symptôme :** drapeau jaune dans le Server Manager : « Configuration required for DHCP Server at SRV-DC01 », alors que le DHCP distribuait déjà des adresses.
- **Cause :** l'assistant de post-installation du rôle DHCP n'avait pas été terminé (création des groupes de sécurité `DHCP Administrators` et `DHCP Users`, autorisation du serveur).
- **Solution :** assistant « Complete DHCP configuration » lancé depuis le drapeau, avec le compte Administrator du domaine. Vérification : les deux groupes existent dans Active Directory et l'alerte a disparu.
- **Leçon :** une alerte se traite, elle ne se masque pas. Un service qui fonctionne peut avoir une configuration incomplète.

## P13. Le contrôleur de domaine s'enregistre dans le DNS avec l'adresse de sa carte NAT
- **Symptôme :** dans la zone `entreprise.local`, `srv-dc01` avait trois enregistrements : `A 192.168.10.10`, `A 10.0.2.15` et un `AAAA` (IPv6 du NAT). Aucun dysfonctionnement visible, mais un client pouvait recevoir une adresse injoignable. `10.0.2.15` est aussi l'adresse NAT de SRV-GLPI : une future liaison LDAP aurait résolu le contrôleur de domaine vers le serveur GLPI lui-même.
- **Cause :** serveur à deux cartes (NAT et LAB). Les enregistrements créés à la promotion du contrôleur de domaine incluaient toutes ses adresses, et le serveur DNS écoutait sur toutes les interfaces.
- **Solution :**
  1. suppression des deux enregistrements en trop dans la console DNS ;
  2. vérification que la carte NAT n'enregistre pas son adresse (`RegisterThisConnectionsAddress` à `False`) ;
  3. serveur DNS limité à l'adresse `192.168.10.10` (onglet **Interfaces** des propriétés du serveur) ;
  4. réinscription forcée avec `ipconfig /registerdns` et `nltest /dsregdns`.
- **Vérification :** quatre minutes après la réinscription, la zone ne contient que l'adresse `192.168.10.10` pour `srv-dc01`, et `nslookup srv-dc01.entreprise.local` depuis PC-COMPTA01 ne renvoie que cette adresse.
- **Leçon :** un serveur à plusieurs cartes enregistre toutes ses adresses. Il faut vérifier le contenu du DNS, pas seulement que « ça marche ». En production, un contrôleur de domaine n'a en général qu'une seule carte ; ici la carte NAT ne sert qu'aux mises à jour.

Avant correction :
![Zone DNS avant correction](../captures/P05_dns-enregistrement-nat-avant-correction.png)

Serveur DNS limité à l'adresse du réseau LAB :
![Interfaces du serveur DNS](../captures/P05d_dns-interfaces-limitees.png)

Réinscription forcée du contrôleur de domaine :
![Vérification de l'enregistrement DNS](../captures/P05c_dns-verification-enregistrement.png)

Après correction :
![Résolution depuis le client](../captures/P05b_nslookup-apres-correction.png)

## P14. Compte verrouillé dans Active Directory, mais une session s'ouvre quand même
- **Symptôme :** après 3 mauvais mots de passe puis le bon, le poste s'ouvre sans aucun message, alors que `Get-ADUser` montre `LockedOut = True` (`BadLogonCount = 3`, dernière mauvaise tentative à 3:56:02).
- **Cause probable :** déverrouillage d'une session déjà ouverte à l'aide des identifiants mis en cache sur le poste, sans que le contrôleur de domaine ne refuse quoi que ce soit.
- **Vérification :** après une **déconnexion** (*Sign out*) et une nouvelle ouverture de session, le message « The referenced account is currently locked out and may not be logged on to » apparaît.
- **Leçon :** un compte verrouillé bloque les **nouvelles** connexions au domaine. Pour reproduire ou diagnostiquer un verrouillage, il faut fermer la session, pas seulement verrouiller l'écran.

## P15. Le verrouillage disparaît tout seul
- **Symptôme :** `Search-ADAccount -LockedOut` ne renvoie plus rien alors que le compte était verrouillé quelques minutes plus tôt.
- **Cause :** la durée de verrouillage est de 30 minutes. Dernière mauvaise tentative à 3:56, déverrouillage automatique vers 4:26, et la vérification a eu lieu à 4:29.
- **Solution :** refaire la panne, puis enchaîner diagnostic et déverrouillage manuel sans traîner.
- **Leçon :** le support déverrouille à la main pour ne pas faire attendre l'utilisateur. Pour tracer un verrouillage, l'événement 4740 reste dans le journal après le déverrouillage.

## P16. Arrêt de la VM du poste pendant la panne 2
- **Symptôme :** `PC-COMPTA01` s'est éteinte pendant la manipulation.
- **Cause :** non confirmée. Hypothèse : manque de mémoire de l'hôte avec trois VM allumées (même hypothèse que P09).
- **Mesures :** fermer les applications de l'hôte, ne garder dans les VM que les outils nécessaires, redémarrer la VM (l'état du domaine est sur SRV-DC01, il n'est pas perdu).
- **Leçon :** le verrouillage est enregistré dans Active Directory, pas dans le poste, mais il expire : après un incident, vérifier l'état du compte avant de continuer.

## P17. Date de début de bail aberrante dans `ipconfig /all` (panne 5)
- **Symptôme :** sur PC-COMPTA01, `ipconfig /all` affiche « Lease Obtained : Monday, October 13, 1890 », alors que « Lease Expires » est le 27 novembre 2026 (soit 8 jours, la durée du bail configurée).
- **Cause :** non confirmée. Il s'agit probablement d'un affichage erroné de la date de début de bail sur ce poste virtuel ; la date d'expiration et l'adresse (`192.168.10.100`, serveur DHCP `192.168.10.10`) sont cohérentes.
- **Conséquence :** aucune. Le poste est joignable et a une configuration correcte.
- **Leçon :** pour juger l'état d'un bail, se fier à l'adresse reçue, au serveur DHCP et à la date d'**expiration**. Une valeur étrange d'un champ isolé ne prouve pas une panne.
