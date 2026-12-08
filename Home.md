# CyBear — NIDS / NIPS & Honeypot Metasploitable 2

Projet EPITA (ING3 — Python pour la sécurité) : une architecture conteneurisée de **détection d'intrusion (NIDS)**, de **prévention active (NIPS)**, de **pentest automatisé**, d'**analyse forensique** et de **supervision SIEM**, autour d'un honeypot **Metasploitable 2**.

## Composants

| Module | Rôle | Dossier |
| :--- | :--- | :--- |
| Honeypot | Cible vulnérable réelle (SSH, Telnet, FTP, HTTP/DVWA, MySQL…) | `docker-compose.yml` |
| NIDS / NIPS | Sniffing Scapy, 7 détecteurs, blocage `iptables` | [`nids/`](https://github.com/M-Exal/EPITA_NID-P-S/blob/main/nids) |
| Pentest | 8 scénarios d'attaque automatisés | [`pentest/`](https://github.com/M-Exal/EPITA_NID-P-S/blob/main/pentest) |
| Analyse | Corrélation NIDS ↔ logs cible ↔ pentest, graphiques | [`analysis/`](https://github.com/M-Exal/EPITA_NID-P-S/blob/main/analysis) |
| Dashboard | SIEM web temps réel (Flask + SSE) + panneau d'attaques | [`dashboard/`](https://github.com/M-Exal/EPITA_NID-P-S/blob/main/dashboard) |
| Mail / Crypto | Rapports chiffrés Fernet, envoi SMTP / Resend | [`mail/`](https://github.com/M-Exal/EPITA_NID-P-S/blob/main/mail) |

## Pages du wiki

1. [[Architecture]]
2. [[Installation et démarrage|Installation-et-demarrage]]
3. [[Configuration]]
4. [[NIDS — Détection|NIDS-Detection]]
5. [[NIPS — Prévention & quarantaine|NIPS-Prevention]]
6. [[Pentest automatisé|Pentest]]
7. [[Analyse forensique|Analyse-forensique]]
8. [[Dashboard SIEM|Dashboard-SIEM]]
9. [[Chiffrement & notifications|Chiffrement-et-notifications]]
10. [[Tests & CI|Tests-et-CI]]

## Démarrage express

```bash
cp .env.example .env
docker compose up -d
# SIEM : http://localhost:5050  —  Attaques : http://localhost:5050/attaques
docker compose --profile attaque run --rm pentest
```

## Équipe

Léa Bonet · Alexis Blanc-Feuillet · Antoine Goetschy · Maximilien Brunet
