# Mission 5 — Aéroport de Valmont

## Étude et mise en œuvre d’un système Linux

J’ai réalisé un compte rendu de la Mission 5 à partir des manipulations et des preuves disponibles. Je distingue les résultats observés des vérifications qui restent à faire.

## Sommaire

- [Environnement et SSH](#environnement-et-ssh)
- [Comptes, groupes et droits](#comptes-groupes-et-droits)
- [Mise à jour et journaux](#mise-à-jour-et-journaux)
- [Sauvegarde](#sauvegarde)
- [Monitoring et planification](#monitoring-et-planification)
- [Connexion SSH à GitHub](#connexion-ssh-à-github)
- [Vérifications restantes](#vérifications-restantes)

## Environnement et SSH

La console utilisée indique Debian GNU/Linux 12 et le nom d’hôte `debianAP`. Le journal système montre que le service `ssh` a démarré et qu’il écoute sur le port 22. Cela confirme le fonctionnement du service côté serveur, mais ne prouve pas qu’une connexion à la machine par clé SSH a réussi.

Une tentative de connexion depuis Windows a signalé un changement de clé d’hôte. Avant de modifier les clés enregistrées, je dois confirmer l’empreinte du serveur par une source fiable.

## Comptes, groupes et droits

Les éléments disponibles montrent la création du compte `admin-valmont`, avec `valmont-admin` comme groupe principal, ainsi que la création des comptes `staff1` et `staff2`. La sortie lisible de la commande `id` confirme l’appartenance de `staff1` au groupe `valmont-staff`. Cette vérification reste à faire pour `staff2`.

Le dossier `/srv/valmont` a été créé et des commandes de configuration des permissions et des ACL ont été exécutées. La sortie complète de `getfacl` et des tests des droits avec chaque compte ne sont pas disponibles. Je ne peux donc pas confirmer les droits effectifs de tous les utilisateurs.

## Mise à jour et journaux

La commande `apt update` a abouti et le paquet `acl` a été installé. Je n’ai pas de preuve qu’une mise à niveau des paquets avec `apt upgrade` a été effectuée.

Au moment du contrôle, `/var/log/syslog` était absent et `rsyslog` n’était pas installé. Le nombre de 1 503 lignes observé correspondait à une commande utilisant `journalctl` : ce n’est pas le nombre de lignes de `/var/log/syslog`.

## Sauvegarde

Une archive nommée `valmont_20261125_161208.tar.gz` a été créée et son contenu listé comprend `valmont/test.txt`. La sauvegarde se trouvait dans `/var/backups/valmont/`. Le chemin attendu dans le script de référence était `/srv/valmont/backups` : ce point reste à vérifier ou à corriger.

Je n’ai pas de preuve d’un test de restauration ni d’une suppression effective des anciennes archives.

## Monitoring et planification

Deux relevés manuels apparaissent dans `monitor.txt`, aux heures `16:31:07` et `16:35:32`. Ils comprennent des informations sur l’espace disque et la charge système.

Une modification de crontab est visible, mais les éléments disponibles ne permettent pas de confirmer que la tâche automatique est correctement installée et qu’elle s’est exécutée périodiquement. Les valeurs de charge système représentent des moyennes sur 1, 5 et 15 minutes ; ce ne sont pas des pourcentages d’utilisation du processeur.

## Connexion SSH à GitHub

J’ai ajouté une capture montrant le test de connexion SSH à GitHub. Elle prouve l’authentification SSH auprès de GitHub, mais pas la connexion par clé à la machine Linux.

![Capture du test de connexion SSH à GitHub](preuve-ssh-github.png)

Je ne publie aucune clé privée, aucun mot de passe ni aucune phrase secrète.

## Récapitulatif des manipulations

| Domaine | Manipulation réalisée ou observée | État |
|---|---|---|
| Système | Debian GNU/Linux 12 et nom d’hôte `debianAP` | Confirmé |
| SSH | Service SSH démarré et à l’écoute sur le port 22 | Confirmé côté serveur |
| Comptes | Création de `admin-valmont`, `staff1` et `staff2` | Réalisée ; vérifications des groupes incomplètes |
| Droits et ACL | Création de `/srv/valmont` et commandes de permissions/ACL | Résultats complets à vérifier |
| Mises à jour | `apt update` et installation du paquet `acl` | Confirmé |
| Journaux | Consultation du journal avec `journalctl` | Confirmé ; `rsyslog` reste à vérifier |
| Sauvegarde | Création de `valmont_20261125_161208.tar.gz` | Archive observée ; restauration à vérifier |
| Monitoring | Deux relevés ajoutés à `monitor.txt` | Confirmé ; automatisation cron à vérifier |

## Vérifications restantes

Les éléments disponibles ne permettent pas encore de confirmer :

- la connexion par clé SSH à la machine Linux ;
- les groupes et les droits effectifs de tous les comptes ;
- les résultats complets des contrôles des ACL ;
- l’installation et le fonctionnement de `rsyslog`, si `/var/log/syslog` est demandé ;
- le chemin final de sauvegarde, un test de restauration et la purge des anciennes archives ;
- le fonctionnement automatique de la tâche cron.

- Modification réalisée directement depuis le site GITHUB pour la tâche 6.
