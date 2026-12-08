# Architecture

```
          Pentest (8 scénarios) ──► trafic d'attaque
                                        │
┌────────────── réseau Docker bridge « honeynet » ───────────────┐
│  Metasploitable 2 (honeypot)  ◄══ pile réseau partagée ══►  NIDS/NIPS  │
│  SSH 22 · Telnet 23 · FTP 21 · HTTP 80 (DVWA, Mutillidae)   Scapy + iptables │
└────────────────────────────────────────────────────────────────┘
          │                                   │
   Alertes (JSON/log, Discord, mail)   Logs cible (auth.log, access.log)
          └──────────── volume data/ ─────────┘
                          │
                 Dashboard SIEM :5050
```

## Services Docker (`docker-compose.yml`)

| Service | Conteneur | Points clés |
| :--- | :--- | :--- |
| `metasploitable` | `metasploitable2` | Image `tleemcjr/metasploitable2`. Ports hôte : `2222→22`, `2223→23`, `8080→80`, `2121→21`. Lance aussi `quarantine_agent.sh`. |
| `nids` | `nids_service` | `network_mode: service:metasploitable`, `cap_add: NET_ADMIN, NET_RAW`. |
| `pentest` | `pentest_runner` | Profil `attaque` (lancé à la demande). |
| `dashboard` | `siem_dashboard` | Port `5050`, monte `data/`, `pentest/`, `analysis/`, `mail/`, `scripts/`. |

## Couplage NIDS ↔ honeypot

Avec `network_mode: "service:metasploitable"`, le NIDS partage le **même network namespace** que la cible :
- même IP et même interface `eth0` → il voit tout le trafic de la cible ;
- les règles `iptables` qu'il pose s'appliquent directement à la cible.

## Données partagées (`data/`)

| Chemin | Contenu |
| :--- | :--- |
| `data/nids/` | `nids_alerts.json`, `nids_alerts.log`, `nips_state.json`, `secret.key`, `nids_alerts.enc` |
| `data/pentest/` | `pentest_results.json` |
| `data/metasploitable/log/` | `auth.log`, `access.log` synchronisés depuis la cible |
| `data/analysis/` | Graphiques PNG générés |

## Arborescence

```
analysis/   analyse forensique (analyze.py)
dashboard/  SIEM Flask (app.py, templates/, static/)
docs/       bilans de séance, support de soutenance
mail/       chiffrement Fernet + envoi de rapports
nids/       moteur de détection (nids.py, detectors.py, alerting.py, config.py)
pentest/    attaquant automatisé (pentest.py, config.py)
scripts/    lanceurs unitaires run_*.py, quarantine_agent.sh
tests/      suite pytest
```
