# Changelog 📝

## [2.2.0] - 2026-12-17
### Ajouté
- Garde-fous au démarrage (vérification `root` et présence de la commande `pct`).
- Échappement des caractères spéciaux `sed` (`&`, `|`, `\`, `#`, `/`) via `_sed_escape` pour les URLs Shoutrrr et les noms d'images.
- Option `[12]` pour modifier `WATCHTOWER_NOTIFICATION_URL` (Shoutrrr).
- Option `[15]` pour migrer les anciennes variables Gotify legacy vers `WATCHTOWER_NOTIFICATION_URL` avec sauvegarde `.bak`.
- Option `[16]` pour nettoyer les anciennes sauvegardes `*.bkp` et `*.bak`.
- Affichage de `WATCHTOWER_DISABLE_CONTAINERS`, `TZ` et des variables de notification dans l'option `[5]`.
- Prompt précisé pour l'option `[10]` (cron à 6 champs).

### Modifié
- Filtrage strict par mot entier sur le tag Proxmox `watchtower`.
- Recherche des fichiers Compose étendue à `/root`, `/opt` et `/home`, avec repli par contenu limité aux `docker-compose.y*ml` (ignore les `.bak`/`.bkp`) et support de `containrrr/watchtower` et `nickfedor/watchtower`.
- Planification aléatoire passée au samedi (`0 $minute $hour ? * 6`).
- Pause de stabilisation après le démarrage d'un LXC éteint.
- Migration Gotify ancrée uniquement sur les lignes `- CLE=` (ignore les lignes commentées).

### Corrigé
- Politique de redémarrage Docker valide (`always`, `no`, `unless-stopped`, `on-failure`) avec écriture de `"no"` entre guillemets en YAML.
- Détection des clés absentes dans `_modify_key` et `_set_policy` (plus de faux message de mise à jour ni de redémarrage inutile).

## [1.1.0] - 2026-01-05
### Ajouté
- Nouveau script `manage_watchtower_all.sh`.
- Filtrage par étiquettes (Tags) Proxmox.
- Boucle d'attente (wait-loop) pour l'initialisation de Docker au démarrage du LXC.

## [1.0.0] - 2025-12-XX
### Ajouté
- Script initial `manage_watchtower.sh` pour LXC allumés.
- Fonctions de base (start/stop/restart/config).
