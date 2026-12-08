# Dashboard SIEM

Application Flask (`dashboard/app.py`) servie sur **http://localhost:5050**, avec mise à jour temps réel par **Server-Sent Events** (`/api/stream`).

## Pages
| URL | Vue |
| :--- | :--- |
| `/` | SOC : KPI (alertes, IP uniques, critiques), matrice kill-chain IP × vecteur, flux live, modale « Rapport forensique » |
| `/attaques` (alias `/attack`) | Panneau de lancement des 8 attaques avec console en streaming |
| `/terminal` | Terminal web vers la cible |

## API principale
| Endpoint | Méthode | Rôle |
| :--- | :--- | :--- |
| `/api/alerts` | GET | Liste des alertes |
| `/api/alerts/reset` (`/api/reset`) | POST | Purge des alertes |
| `/api/stats` | GET | Statistiques agrégées |
| `/api/stream` | GET | Flux SSE |
| `/api/analyse` | GET | Rapport forensique JSON |
| `/api/analysis/graphs` | GET | Liste des graphiques |
| `/api/analysis/graphs/<fichier>` | GET | Image d'un graphique |
| `/api/analysis/generer-graphiques` | POST | Régénère les graphiques |
| `/api/attaques/lancer` (`/api/attack/launch`) | POST | Lance une attaque |
| `/api/attaques/status` | GET | État de l'attaque en cours |
| `/api/attaques/reset` | POST | Réinitialise les résultats de pentest |
| `/api/attaques/acces`, `/ports_ouverts`, `/services` | GET | Accès obtenus, ports et services découverts |
| `/api/attaques/ssh_connect` | POST | Connexion SSH avec identifiants trouvés |
| `/api/rapport/texte` | GET | Rapport texte |
| `/api/rapport/envoyer-mail` | POST | Envoi du rapport chiffré par e-mail |
| `/api/nips/*` | — | Pilotage NIPS (voir [[NIPS-Prevention]]) |
