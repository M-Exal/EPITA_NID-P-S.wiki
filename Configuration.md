# Configuration

Toute la configuration passe par des variables d'environnement (fichier `.env` en local, section `environment` dans `docker-compose.yml`). En local, `nids/config.py` charge automatiquement le `.env` à la racine.

## NIDS / NIPS (`nids/config.py`)

| Variable | Défaut | Description |
| :--- | :--- | :--- |
| `NIDS_IFACE` | `eth0` (sinon `lo`/`lo0`) | Interface écoutée |
| `NIDS_BPF_FILTER` | `ip` | Filtre BPF de capture |
| `NIDS_DATA_DIR` | `/app/data` ou `data/nids` | Dossier des alertes et de l'état |
| `NIPS_ENABLED` | `false` | Active le blocage actif |
| `NIPS_BLOCK_CMD` | `iptables -I INPUT -s {ip} -j DROP` | Commande de blocage |
| `NIDS_SCAN_THRESHOLD` / `NIDS_SCAN_WINDOW` | `15` ports / `10` s | Scan de ports |
| `NIDS_DOS_THRESHOLD` / `NIDS_DOS_WINDOW` | `200` paquets / `5` s | DoS |
| `NIDS_BRUTE_THRESHOLD` / `NIDS_BRUTE_WINDOW` | `10` SYN / `30` s | Brute-force |
| `NIDS_MONITORED_PORTS` | `22,2222,23,2223` | Ports d'authentification surveillés |
| `NIDS_ALERT_COOLDOWN` | `30` s | Anti-spam par (IP, type) |

## Notifications et chiffrement

| Variable | Description |
| :--- | :--- |
| `DISCORD_WEBHOOK_URL` | Webhook Discord des alertes temps réel |
| `RESEND_API_KEY` | Clé API Resend (envoi recommandé) |
| `ALERT_EMAIL_TO` / `ALERT_EMAIL_FROM` | Destinataire / expéditeur des alertes |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASSWORD` | SMTP de secours (TLS, défaut `smtp.gmail.com:587`) |
| `REPORT_SENDER` / `REPORT_RECEIVER` | Expéditeur / destinataire du rapport chiffré |
| `NIDS_FERNET_KEY` | Clé Fernet partagée (sinon générée dans `secret.key`) |

## Pentest (`pentest/config.py`)

| Variable | Défaut | Description |
| :--- | :--- | :--- |
| `TARGET_HOST` | `metasploitable` si résolvable, sinon `127.0.0.1` | Cible |
| `SSH_PORT`, `TELNET_PORT`, `HTTP_PORT`, `FTP_PORT` | `22/23/80/21` (ou `2222/2223/8080/2121` en local) | Ports cibles |
| `PENTEST_DATA_DIR` | `/app/data` ou `data/pentest` | Sortie des résultats |
| `PENTEST_TIMEOUT` | `2.0` | Timeout réseau (s) |
| `DOS_COUNT` / `DOS_PORT` | `250` / port HTTP | Paramètres du flood |
| `IP_POOL_ENABLED` | `true` | Pool d'IP source `10.66.10-14.2-5` |
| `SSH_IP_ROTATION_ENABLED` / `SSH_MAX_IP_RETRIES` | `true` / `3` | Rotation d'IP si bloqué (SSH) |
| `HTTP_IP_ROTATION_ENABLED` / `HTTP_MAX_IP_RETRIES` | `true` / `3` | Rotation d'IP si bloqué (SQLi/XSS/Traversal) |

> ⚠️ Ne jamais commiter le fichier `.env` : il contient des secrets.
