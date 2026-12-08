# Installation et démarrage

## Prérequis
- Docker Engine 20.10+ et Docker Compose v2+
- Python 3.10+ (tests et scripts en local)

## 1. Configuration
```bash
cp .env.example .env
```
Remplir au besoin `DISCORD_WEBHOOK_URL`, les identifiants SMTP / Resend et `NIDS_FERNET_KEY` (voir [[Configuration]]).

## 2. Lancer l'environnement
```bash
docker compose up -d
docker compose ps
```

| Interface | URL |
| :--- | :--- |
| SIEM (SOC) | http://localhost:5050/ |
| Panneau d'attaques | http://localhost:5050/attaques |
| Terminal web | http://localhost:5050/terminal |
| DVWA (cible) | http://localhost:8080/ |

## 3. Lancer le pentest
```bash
# Campagne complète dans le conteneur dédié
docker compose --profile attaque run --rm pentest

# Ou attaque par attaque
python3 scripts/run_scan_ports.py
python3 scripts/run_xmas_scan.py
python3 scripts/run_null_scan.py
python3 scripts/run_brute_force_ssh.py
python3 scripts/run_sql_injection.py
python3 scripts/run_xss.py
python3 scripts/run_path_traversal.py
python3 scripts/run_dos.py
python3 scripts/run_all_attacks.py
```
`scripts/simulate_attacks.py` génère des alertes factices pour une démo sans trafic réel.

## 4. Activer le mode NIPS
```bash
NIPS_ENABLED=true docker compose up -d nids
```
Le mode peut aussi être basculé depuis le dashboard (`/api/nips/toggle`).

## 5. Analyser
```bash
python3 analysis/analyze.py --sync-docker --graphs
```

## Arrêt
```bash
docker compose down
```
