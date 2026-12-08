# Chiffrement & notifications

## Chiffrement Fernet
Bibliothèque `cryptography` (`nids/crypto_utils.py`, `mail/crypto_utils.py`) :
- **AES-128-CBC** pour la confidentialité ;
- **HMAC-SHA256** pour l'intégrité et l'authenticité.

La clé vient de `NIDS_FERNET_KEY`, sinon elle est générée dans `data/nids/secret.key`. À l'arrêt du NIDS (ou sur demande depuis le dashboard), le rapport est chiffré dans `nids_alerts.enc`.

Générer une clé :
```bash
python3 -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())"
```

Déchiffrer un rapport :
```bash
python3 mail/decrypt_report.py data/nids/nids_alerts.enc -o rapport.json
# --key <clé> si ni secret.key ni NIDS_FERNET_KEY ne sont disponibles
```

## E-mail
`mail/send_report.py` : envoi via **Resend API** (recommandé, contourne les blocages SMTP) ou **SMTP TLS** en secours. Les alertes critiques (DoS, SQLi, brute-force, traversal) déclenchent aussi un e-mail immédiat, avec un cooldown de 60 s par (IP, type).

## Discord
`nids/discord_notifier.py` envoie chaque alerte vers `DISCORD_WEBHOOK_URL` avec sa sévérité et ses tags. Pour créer le webhook : *Paramètres du serveur → Intégrations → Webhooks*.
