# Analyse forensique

`analysis/analyze.py` (classe `LogAnalyzer`) croise trois sources :

1. **NIDS** — `data/nids/nids_alerts.json` : répartition par type, sévérité, IP source.
2. **Honeypot** — `auth.log` (connexions SSH échouées/réussies) et `access.log` (requêtes HTTP avec empreintes SQLi/XSS/traversal).
3. **Pentest** — `data/pentest/pentest_results.json` : attaques réellement lancées.

La **matrice de corrélation** (`analyser_correlation`) vérifie pour chaque attaque si elle laisse une trace sur la cible et si le NIDS l'a détectée, puis calcule le **taux de détection global**.

## Usage
```bash
python3 analysis/analyze.py               # synthèse texte
python3 analysis/analyze.py --json        # sortie JSON
python3 analysis/analyze.py --graphs      # graphiques PNG
python3 analysis/analyze.py --sync-docker # récupère les logs du conteneur metasploitable2
```

## Graphiques (`data/analysis/`)
| Fichier | Contenu |
| :--- | :--- |
| `alertes_par_type.png` | Détections par catégorie |
| `timeline_alertes.png` | Chronologie des alertes |
| `top_sources_ips.png` | IP attaquantes et statut NIPS |
| `activite_cible_metasploitable.png` | Traces SSH et web côté cible |
| `matrice_detection_pentest.png` | Corrélation et taux de détection |

Le dashboard expose la même analyse via `/api/analyse` et les graphiques via `/api/analysis/graphs`.
