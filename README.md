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

Les éléments disponibles montrent la création du compte `admin-valmont`, avec `valmont-admin` comme groupe principal, ainsi que la création des comptes `staff1` et `staff2`. La sortie lisible de la commande `id` confirme l’appartenance de `staff1` au groupe `valmont-staff`. 
Le dossier `/srv/valmont` a été créé et des commandes de configuration des permissions et des ACL ont été exécutées. La sortie complète de `getfacl` et des tests des droits avec chaque compte ne sont pas disponibles. 
## Mise à jour et journaux

La commande `apt update` a abouti et le paquet `acl` a été installé. 
Au moment du contrôle, `/var/log/syslog` était absent et `rsyslog` n’était pas installé. Le nombre de 1 503 lignes observé correspondait à une commande utilisant `journalctl` : ce n’est pas le nombre de lignes de `/var/log/syslog`.

## Sauvegarde

Une archive nommée `valmont_20261125_161208.tar.gz` a été créée et son contenu listé comprend `valmont/test.txt`. La sauvegarde se trouvait dans `/var/backups/valmont/`. Le chemin attendu dans le script de référence était `/srv/valmont/backups`


## Monitoring et planification

Deux relevés manuels apparaissent dans `monitor.txt`, aux heures `16:31:07` et `16:35:32`. Ils comprennent des informations sur l’espace disque et la charge système.

Une modification de crontab est visible, mais les éléments disponibles ne permettent pas de confirmer que la tâche automatique est correctement installée et qu’elle s’est exécutée périodiquement. Les valeurs de charge système représentent des moyennes sur 1, 5 et 15 minutes ; ce ne sont pas des pourcentages d’utilisation du processeur.

## Connexion SSH à GitHub

J’ai ajouté une capture montrant le test de connexion SSH à GitHub. Elle prouve l’authentification SSH auprès de GitHub.
![Capture du test de connexion SSH à GitHub](preuve-ssh-github.png)

Je ne publie aucune clé privée, aucun mot de passe ni aucune phrase secrète.

## Récapitulatif des manipulations

| Commande | Utilisation |
|---|---|
| `git clone git@github.com:lilianhvt/mission5-aeroport.git` | Cloner le dépôt GitHub sur mon ordinateur |
| `git add README.md` | Ajouter le README aux fichiers du commit |
| `git commit -m "Ajouter le tableau récapitulatif"` | Enregistrer la modification dans un commit |
| `git push` | Envoyer le commit sur GitHub |
| `git pull` | Récupérer sur mon ordinateur la modification faite sur GitHub |

| Domaine | Manipulation réalisée  | État |
|---|---|---|
| Système | Debian GNU/Linux 12 et nom d’hôte `debianAP` | Confirmé |
| SSH | Service SSH démarré et à l’écoute sur le port 22 | Confirmé côté serveur |
| Comptes | Création de `admin-valmont`, `staff1` et `staff2` | Réalisée ; vérifications des groupes incomplètes |
| Droits et ACL | Création de `/srv/valmont` et commandes de permissions/ACL | 
| Mises à jour | `apt update` et installation du paquet `acl` | Confirmé |
| Journaux | Consultation du journal avec `journalctl` | Confirmé ; `rsyslog`  |
| Sauvegarde | Création de `valmont_20261125_161208.tar.gz` | Archive observée ;  |
| Monitoring | Deux relevés ajoutés à `monitor.txt` | Confirmé ; automatisation cron  |


- Modification réalisée directement depuis le site GITHUB pour la tâche 6.
