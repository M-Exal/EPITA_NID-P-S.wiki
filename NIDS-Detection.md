# NIDS — Détection

Point d'entrée : `nids/nids.py` (`NIDSService`). La capture se fait avec `scapy.sniff()` ; chaque paquet passe dans `MoteurDetection.analyser()` (`nids/detectors.py`).

## Détection comportementale (fenêtres glissantes `deque`)

| Alerte | Détecteur | Règle par défaut |
| :--- | :--- | :--- |
| `SCAN_PORTS` | `detecte_scan` | > 15 ports distincts en 10 s depuis une même IP |
| `DOS` | `detecte_dos` | > 200 paquets en 5 s depuis une même IP |
| `BRUTE_FORCE` | `detecte_brute_force` | > 10 SYN en 30 s vers les ports surveillés (22, 23…) |

## Détection par signatures (DPI)

| Alerte | Détecteur | Indices |
| :--- | :--- | :--- |
| `NULL_SCAN` | `detecte_flags_anormaux` | TCP sans aucun flag (`flags == 0`) |
| `XMAS_SCAN` | `detecte_flags_anormaux` | FIN + PSH + URG (`0x29`) |
| `SQL_INJECTION` | `detecte_signatures_payload` | `UNION`, `SELECT`, `' OR '1'='1`, `1=1--`, `EXEC(`… |
| `XSS` | `detecte_signatures_payload` | `<script`, `javascript:`, `onerror=`, `onload=`, `<img src=` |
| `PATH_TRAVERSAL` | `detecte_signatures_payload` | `../`, `..\`, `%2e%2e%2f`, `..%2f`, `/etc/passwd` |

Les listes de signatures sont dans `nids/config.py` (`SIGNATURES_SQL`, `SIGNATURES_XSS`, `SIGNATURES_TRAVERSAL`).

## Anti-spam (cooldown)
Une alerte identique `(IP, type)` n'est réémise qu'après `NIDS_ALERT_COOLDOWN` secondes (30 par défaut).

## Format d'une alerte

`AlertManager.log_alert()` (`nids/alerting.py`) écrit dans `nids_alerts.log` et `nids_alerts.json` :

```json
{
  "timestamp": "2026-11-16T10:42:01+01:00",
  "type": "SQL_INJECTION",
  "src_ip": "172.18.0.5",
  "details": "payload: ' OR '1'='1"
}
```

Puis : notification Discord pour toute alerte, et e-mail pour les alertes critiques (DoS, SQLi, brute-force, traversal) avec un cooldown de 60 s.

Voir aussi : [[NIPS — Prévention|NIPS-Prevention]].
