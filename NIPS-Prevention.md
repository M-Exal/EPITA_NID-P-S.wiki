# NIPS — Prévention & quarantaine

## Principe
Quand `NIPS_ENABLED=true`, `declencher_alerte_et_prevention()` appelle `bloquer_ip()` après l'alerte :

```bash
iptables -I INPUT -s <IP_ATTAQUANT> -j DROP
```

`-I` insère la règle en tête de la chaîne `INPUT` : le noyau jette les paquets de l'attaquant avant qu'ils n'atteignent les services de la cible (pas de RST, pas d'ICMP). Le conteneur NIDS a besoin de `NET_ADMIN` et `NET_RAW`.

## État partagé : `nips_state.json`
Le NIDS, le dashboard et l'agent de quarantaine communiquent via `data/nids/nips_state.json` :
- `enabled` : mode NIPS actif ou non ;
- IP bloquées (avec le type d'attaque) ;
- `quarantined_accounts` : comptes système à verrouiller.

Le NIDS surveille ce fichier (`_surveiller_commandes_nips`) pour appliquer les commandes envoyées depuis le dashboard (bloquer/débloquer une IP, réinitialiser).

## Quarantaine de comptes
`scripts/quarantine_agent.sh` tourne **dans** Metasploitable 2 et lit l'état chaque seconde :
- compte en quarantaine → `passwd -l <compte>` + `pkill -u <compte> -9` ;
- sinon → `passwd -u <compte>`.

Il synchronise aussi `auth.log` et `access.log` vers `data/metasploitable/log/`.

## NIDS vs NIPS

| Mode | Variable | Comportement | Usage |
| :--- | :--- | :--- | :--- |
| NIDS | `NIPS_ENABLED=false` (défaut) | Alertes seulement | Démo / soutenance : le pentest se déroule en entier |
| NIPS | `NIPS_ENABLED=true` | Blocage `iptables DROP` | Mitigation réelle |

## API du dashboard
| Endpoint | Méthode | Action |
| :--- | :--- | :--- |
| `/api/nips/status` | GET | État courant |
| `/api/nips/toggle` | POST | Activer / désactiver |
| `/api/nips/reset` | POST | Lever tous les blocages |
| `/api/nips/ip/block` | POST | Bloquer une IP |
| `/api/nips/ip/unblock` | POST | Débloquer une IP |
| `/api/nips/quarantine/lift` | POST | Lever la quarantaine |
