# Tests & CI

## Tests unitaires
```bash
pip install scapy cryptography pytest pytest-cov paramiko flask flask-socketio requests matplotlib
python3 -m pytest -v
```

| Fichier | Couverture |
| :--- | :--- |
| `test_detectors.py` | Détecteurs comportementaux et signatures |
| `test_nips_prevention.py` | Blocage / déblocage, état NIPS |
| `test_alerting.py` | Journalisation des alertes |
| `test_discord_notifier.py` | Webhook Discord |
| `test_crypto.py`, `test_mail.py` | Fernet et envoi de rapports |
| `test_analyze.py` | Analyse forensique et corrélation |
| `test_dashboard.py` | Routes Flask |
| `test_pentest.py`, `test_pentest_config.py` | Pentester et configuration |

## Pipeline GitHub Actions (`.github/workflows/ci.yml`)
Déclenché sur chaque push et pull request :

1. **Lint** — `flake8` (erreurs bloquantes `E9,F63,F7,F82`, style en avertissement).
2. **Tests** — `pytest` + couverture sur Python 3.10 et 3.11 (rapport `coverage.xml` en artefact).
3. **Sécurité** — audit statique `bandit`.
4. **Docker** — `docker compose config` + build des images NIDS, pentest et dashboard.
