# Mission 5 — Aéroport de Valmont

## Étude et mise en œuvre d’un système Linux

Ce dépôt rassemble les constats techniques consignés dans le compte rendu du 25 novembre 2026, des scripts de référence et des commandes de contrôle liées à la mission. Les scripts et procédures présentés comme exemples sont à adapter à l’environnement réel avant utilisation.

## Environnement et constats techniques

- La console indique Debian GNU/Linux 12 et le nom d’hôte `debianAP`.
- Le service `ssh` est actif côté serveur et écoute sur le port 22 en IPv4 et IPv6. Lors d’une tentative depuis Windows vers `[localhost]:2222`, le client a signalé un changement de clé d’hôte. Avant toute mise à jour de `known_hosts`, confirmer l’empreinte du serveur auprès d’une source de confiance.
- `apt update` a abouti et le paquet `acl` a été installé. La mise à niveau des paquets doit être effectuée selon les consignes de l’exercice et avec l’autorisation requise.
- Le compte `admin-valmont` a pour groupe principal `valmont-admin`. Les comptes `staff1` et `staff2` ont été créés et des commandes d’ajout au groupe `valmont-staff` figurent dans le compte rendu. La sortie `id` lisible confirme le groupe supplémentaire `valmont-staff` pour `staff1`.
- Le répertoire `/srv/valmont` a été créé. Le compte rendu montre l’attribution du propriétaire et du groupe, le mode `2770` (setgid) et des commandes de configuration d’ACL d’accès et par défaut. Le bit setgid conserve le groupe du répertoire pour les nouveaux éléments; il ne détermine pas à lui seul les droits de lecture et d’écriture effectifs.
- Au moment du contrôle rapporté, `/var/log/syslog` était absent et `rsyslog` n’était pas installé. Le nombre `1 503` correspond à la sortie de `journalctl --no-pager | wc -l`, et non au nombre de lignes de `/var/log/syslog`.
- Une archive horodatée `valmont_20261125_161208.tar.gz` a été listée avec `valmont/test.txt`. Elle se trouvait sous `/var/backups/valmont/`; le chemin de sauvegarde demandé dans la procédure est `/srv/valmont/backups`.
- Deux relevés manuels de monitoring sont consignés dans `monitor.txt` (horodatages visibles : `16:31:07` et `16:35:32`). Ils contiennent l’espace disque et les moyennes de charge. Le compte rendu montre également une édition de crontab avec la commande `/bin/bash /home/nonroot/monitor-valmont.sh`; les instructions ci-dessous utilisent un chemin stable sous `/usr/local/sbin`.

## Commandes système

`apt update` actualise les index des paquets; cette commande seule ne met pas à niveau les paquets installés. Pour examiner les mises à jour disponibles :

```bash
apt list --upgradable
```

Les commandes ci-dessous enregistrent la liste des processus et recherchent les fichiers modifiés au cours des dernières 24 heures :

```bash
ps auxww > /tmp/processus_$(date +%Y%m%d_%H%M%S).txt
find / -type f -mmin -1440 -print 2>/dev/null > /tmp/fichiers_modifies_24h.txt
```

Si l’exercice demande précisément `/var/log/syslog`, installer et configurer `rsyslog`, vérifier son service puis compter les lignes de ce fichier. Le journal systemd consulté par `journalctl` est une source distincte :

```bash
systemctl status rsyslog
wc -l /var/log/syslog
```

## Comptes, groupes et droits d’accès

Ces commandes permettent de consulter les groupes et les identités :

```bash
getent group valmont-admin valmont-staff sudo
id admin-valmont
id staff1
id staff2
getfacl -p /srv/valmont
namei -l /srv/valmont
```

Contrôler l’appartenance de `admin-valmont` au groupe `sudo` et vérifier que les comptes `staff` n’en font pas partie. Pour évaluer les droits effectifs, créer un fichier de test maîtrisé, tester lecture et écriture avec chaque compte, puis retirer le fichier :

```bash
runuser -u admin-valmont -- /chemin/vers/commande-de-test
runuser -u staff1 -- /chemin/vers/commande-de-test
runuser -u staff2 -- /chemin/vers/commande-de-test
```

Remplacer `<commande-de-test>` par les opérations de lecture/écriture retenues pour le fichier de test. Examiner également les ACL, leur masque et les permissions sur un fichier représentatif.

## Sauvegarde

Le script de référence ci-dessous crée une archive horodatée de `/srv/valmont`, place les archives sous `/srv/valmont/backups` et supprime les archives correspondantes datant de plus de sept jours. Le répertoire des sauvegardes est exclu de l’archive afin d’éviter une sauvegarde récursive.

### `backup-valmont.sh`

```bash
#!/bin/bash
# Archive horodatée de /srv/valmont et purge des archives de plus de 7 jours.
# Le répertoire backups est exclu pour éviter une sauvegarde récursive.
set -euo pipefail

SOURCE="/srv/valmont"
BACKUP_DIR="${SOURCE}/backups"
TIMESTAMP="$(date +%Y%m%d_%H%M%S)"
ARCHIVE="${BACKUP_DIR}/valmont_${TIMESTAMP}.tar.gz"

[[ -d "$SOURCE" ]] || { echo "Source absente : $SOURCE" >&2; exit 1; }
install -d -m 2770 -o admin-valmont -g valmont-admin "$BACKUP_DIR"

tar -czf "$ARCHIVE" --exclude='valmont/backups' -C /srv valmont
# Le motif limite la purge à nos archives horodatées.
find "$BACKUP_DIR" -maxdepth 1 -type f -name 'valmont_*.tar.gz' -mtime +7 -delete

echo "Sauvegarde terminée : $ARCHIVE"
```

Installation et contrôles d’exemple :

```bash
install -m 0750 backup-valmont.sh /usr/local/sbin/backup-valmont.sh
bash -n /usr/local/sbin/backup-valmont.sh
/usr/local/sbin/backup-valmont.sh
ls -lht /srv/valmont/backups
tar -tzf /srv/valmont/backups/valmont_<horodatage>.tar.gz | head
```

Remplacer `<horodatage>` par le nom de l’archive créée. Vérifier une restauration dans un répertoire temporaire et comparer les fichiers. Pour la purge, commencer par simuler le repérage des anciennes archives en retirant temporairement `-delete`; vérifier les cibles avant toute suppression. Une archive conservée sur le même système de fichiers ne constitue pas une copie hors machine.

## Monitoring et planification

Le script de référence ajoute à un journal l’espace disque et les moyennes de charge système sur 1, 5 et 15 minutes. Les valeurs de `/proc/loadavg` sont des moyennes de charge, pas un pourcentage instantané d’utilisation du processeur.

### `monitor-valmont.sh`

```bash
#!/bin/bash
# Ajoute un relevé horodaté de l'espace disque et de la charge système.
set -euo pipefail
LOG_FILE="/var/log/monitor-valmont.txt"

{
  echo "=== $(date '+%Y-%m-%d %H:%M:%S %z') ==="
  echo "Espace disque :"
  df -h /
  echo "Charge système (moyennes 1, 5 et 15 min) :"
  awk '{print $1, $2, $3}' /proc/loadavg
  echo
} >> "$LOG_FILE"
```

Installer le script à un emplacement stable, puis contrôler sa syntaxe et les permissions d’accès au journal. Pour une exécution toutes les cinq minutes depuis la crontab root, placer cette entrée seule sur sa propre ligne :

```cron
*/5 * * * * /usr/local/sbin/monitor-valmont.sh
```

Contrôler la crontab installée, attendre plus de cinq minutes, puis vérifier les nouvelles entrées du journal. Les journaux de cron peuvent aussi être consultés ainsi :

```bash
crontab -l
journalctl -u cron --since "15 minutes ago" --no-pager
```

## Connexion SSH par clé

Confirmer l’empreinte du serveur par un canal de confiance avant de traiter l’alerte de clé d’hôte. Depuis un client Unix/Linux, les commandes suivantes créent une clé Ed25519, installent la clé publique et testent la connexion :

```bash
ssh-keygen -t ed25519 -a 64 -C "admin-valmont@poste-client"
ssh-copy-id -i ~/.ssh/id_ed25519.pub -p 2222 admin-valmont@localhost
ssh -i ~/.ssh/id_ed25519 -p 2222 admin-valmont@localhost
```

Adapter l’hôte et le port au réseau réel. Ne pas désactiver la vérification de clé d’hôte et ne jamais transmettre la clé privée.
