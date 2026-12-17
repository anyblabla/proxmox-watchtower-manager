# Proxmox Watchtower Manager 🐳

[🇫🇷 Français](#français) | [🇺🇸 English](#english)

---

<div align="center">
  <p><b>📺 Démonstration Vidéo / Video Demo :</b></p>
  <a href="https://mastodon.blablalinux.be/@blablalinux/115826788636738220" target="_blank">
    <img src="https://img.shields.io/badge/Mastodon-Video_Demo-563acc?style=for-the-badge&logo=mastodon&logoColor=white" alt="Video Demo">
  </a>
</div>

---

<a name="français"></a>
## 🇫🇷 Français

### Présentation
Une suite de scripts Bash conçus pour les administrateurs **Proxmox** souhaitant gérer Watchtower sur l'ensemble de leurs conteneurs **LXC** depuis l'hôte, sans avoir à se connecter à chaque instance.

### Scripts disponibles
- **`manage_watchtower_all.sh` (v2.2.0) :** Version complète avec filtrage strict par tag `watchtower` et gestion des LXC allumés ou éteints.
- **`manage_watchtower.sh` (v1.0.0) :** Version initiale légère ciblant uniquement les LXC allumés.

### Points forts
- **Gestion intelligente :** Démarre les LXC éteints, attend Docker, applique les changements et les éteint à nouveau.
- **Filtrage par Tags :** Utilise l'étiquette `watchtower` (mot entier) de Proxmox pour cibler précisément les conteneurs.
- **Recherche étendue :** Détecte automatiquement les fichiers `docker-compose.yml` / `.yaml` dans `/root`, `/opt` et `/home` (images `containrrr/watchtower` et `nickfedor/watchtower`).
- **Maintenance complète :** Politiques de redémarrage valides (`always`, `"no"`, `unless-stopped`, `on-failure`), planning Cron à 6 champs (fixe ou aléatoire le samedi 14h-20h), nettoyage des images (`prune -a`) et gestion de l'URL Shoutrrr (`WATCHTOWER_NOTIFICATION_URL`).
- **Migration & sécurité :** Migration intégrée Gotify legacy vers Shoutrrr avec sauvegarde `.bak`, échappement `sed` des caractères spéciaux et nettoyage des sauvegardes `*.bkp`/`*.bak`.

> **Rappel :** La commande `pct` ne voit que les LXC du nœud local. Sur un cluster, lancez le script sur chaque nœud.

### Documentation complète
Retrouvez le tutoriel détaillé sur notre wiki :
👉 [wiki.blablalinux.be/fr/script-gestion-watchtower](https://wiki.blablalinux.be/fr/script-gestion-watchtower)

---

<a name="english"></a>
## 🇺🇸 English

### Overview
A suite of Bash scripts designed for **Proxmox** administrators to manage Watchtower across all **LXC** containers directly from the host, without individual logins.

### Available Scripts
- **`manage_watchtower_all.sh` (v2.2.0):** Full version with strict `watchtower` tag filtering and support for running or stopped LXCs.
- **`manage_watchtower.sh` (v1.0.0):** Lightweight initial script targeting running LXCs only.

### Key Features
- **Smart Management:** Automatically starts stopped LXCs, waits for Docker, applies changes, and shuts them down again.
- **Tag Filtering:** Uses the Proxmox `watchtower` tag (exact word match) to target specific containers.
- **Extended Compose Discovery:** Finds `docker-compose.yml` / `.yaml` files across `/root`, `/opt`, and `/home` (`containrrr/watchtower` and `nickfedor/watchtower` images).
- **Full Maintenance:** Valid restart policies (`always`, `"no"`, `unless-stopped`, `on-failure`), 6-field Cron schedule (fixed or randomized Saturday 14:00-20:00), image cleanup (`prune -a`), and Shoutrrr notification URL management.
- **Migration & Safety:** Built-in legacy Gotify to Shoutrrr migration with `.bak` backup, safe `sed` escaping, and `*.bkp`/`*.bak` cleanup.

> **Note:** `pct` only sees LXCs on the local node. On a cluster, run the script on each node.

### Full Documentation
Check out the detailed tutorial on our wiki:
👉 [wiki.blablalinux.be/fr/script-gestion-watchtower](https://wiki.blablalinux.be/fr/script-gestion-watchtower)

---

## 📜 License
This project is licensed under the **GPL-3.0 License**.
