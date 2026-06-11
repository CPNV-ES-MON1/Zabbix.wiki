# Surveillance des environnements Docker
 
## Vue d'ensemble
 
La surveillance des environnements Docker dans Zabbix repose sur **Zabbix Agent 2** installé sur l'hôte Docker, combiné au **Template officiel "Docker by Zabbix Agent 2"**. Ce template permet de collecter automatiquement les métriques de l'hôte ainsi que celles de chaque conteneur en cours d'exécution.
 
---
 
## Inventaire des nœuds surveillés
 
Dans **Monitoring > Hosts**, l'hôte Docker apparaît avec deux niveaux de métriques :
 
- **L'hôte Docker lui-même** — CPU, RAM, disques, réseau de la VM/machine physique
- **Chaque conteneur** — CPU, RAM, état (running/stopped/paused), réseau par conteneur
Les conteneurs sont découverts automatiquement via la **règle de découverte "Docker: Containers discovery"** incluse dans le template. Chaque conteneur détecté génère ses propres items, triggers et graphiques sans configuration manuelle.
 
---
 
## Métriques collectées
 
### Hôte Docker
 
| Métrique | Item Zabbix | Description |
|---|---|---|
| CPU | `system.cpu.util` | Utilisation CPU globale de l'hôte (%) |
| RAM | `vm.memory.size[used]` | Mémoire utilisée / disponible |
| Disque | `vfs.fs.size[/,used]` | Espace disque utilisé sur chaque partition |
 
### Conteneurs (par conteneur découvert)
 
| Métrique | Item Zabbix | Description |
|---|---|---|
| CPU | `docker.container_stats[{#NAME},cpu_percent]` | % CPU consommé par le conteneur |
| RAM | `docker.container_stats[{#NAME},mem_usage]` | RAM utilisée par le conteneur |
| État | `docker.container_info[{#NAME},State.Status]` | running / stopped / paused |
 
---
 
## Protocole et ports utilisés
 
| Composant | Protocole | Port | Direction |
|---|---|---|---|
| Zabbix Server → Agent 2 | TCP | **10050** | Passive check (Server interroge l'Agent) |
| Agent 2 → Zabbix Server | TCP | **10051** | Active check (Agent envoie vers Server) |
| Docker socket | Unix socket | `/var/run/docker.sock` | Agent 2 → Docker (local) |
 
Zabbix Agent 2 communique avec le daemon Docker via le **socket Unix local** `/var/run/docker.sock` — aucun port réseau supplémentaire n'est nécessaire entre l'Agent et Docker.
 
---
 
## Scénario de mise en charge RAM d'un conteneur
 
### Prérequis
 
L'utilitaire `stress` doit être disponible dans le conteneur cible. Pour l'installer dans un conteneur en cours d'exécution :
 
```bash
# Exemple sur un conteneur Debian/Ubuntu
docker exec -it <nom_conteneur> apt-get install -y stress
```
 
### Déroulement du test
 
**État initial — dashboard Zabbix**
 
Avant le stress, la consommation CPU de l'hôte et de tous les conteneurs est basse. Le dashboard affiche les graphiques par conteneur avec des valeurs stables.
 
**Lancement du stress**
 
```bash
# Depuis l'intérieur du conteneur
docker exec -it <nom_conteneur> stress --vm 1 --vm-bytes 512M --timeout 60s
```
 
**Observation sur le dashboard**
 
- La RAM du conteneur stressé monte (graphique `mem_usage` du conteneur concerné)
- La RAM de l'hôte augmente légèrement en parallèle
- Le CPU de l'hôte augmente modérément (allocation mémoire = activité CPU)
- Zabbix identifie **quel conteneur** consomme via le nom `{#NAME}` dans les items
**Retour à la normale**
 
À la fin du timeout, les métriques redescendent. Si un trigger est configuré sur un seuil RAM, une alerte est générée puis résolue automatiquement.
 
---
 
## Logs — identification des transactions
 
### Côté Agent 2 (hôte Docker)
 
```bash
# Logs de l'Agent 2
tail -f /var/log/zabbix/zabbix_agent2.log
```
 
Les lignes de collecte Docker ressemblent à :
 
```
agent2: #started plugin scheduler for "Docker"
agent2: collecting metrics for "docker.container_stats[zammad-railsserver,mem_usage]"
```
 
### Côté Zabbix Server
 
```bash
tail -f /var/log/zabbix/zabbix_server.log
```
 
Chaque échange Agent → Server est loggé avec l'IP source, le nom de l'item et la valeur reçue.
 
---
 
## Validation par blocage du pare-feu
 
Pour simuler une coupure réseau entre le Server et l'Agent :
 
```bash
# Sur l'hôte Docker — bloquer le port 10050 entrant
iptables -A INPUT -p tcp --dport 10050 -j DROP
```
 
**Côté Server** — après le timeout configuré (défaut : 30s), les items passent en état **NOTSUPPORTED** ou **UNAVAILABLE**. Le log affiche :
 
```
zabbix_server: cannot connect to agent: connection timed out
```
 
**Côté Agent** — si les active checks sont utilisés, le log affiche :
 
```
zabbix_agent2: cannot send data to server: connection refused
```
 
Pour rétablir :
 
```bash
iptables -D INPUT -p tcp --dport 10050 -j DROP
```
 
---
 
## Validation par arrêt du service Agent
 
```bash
# Arrêter l'Agent 2
systemctl stop zabbix-agent2
 
# Observer Zabbix Server — les items passent en UNAVAILABLE
# Redémarrer
systemctl start zabbix-agent2
```
 
Zabbix détecte l'indisponibilité via le trigger **"Zabbix agent is not available"** inclus dans le template de base.
 
---
 
## Persistance des données
 
### Où sont stockées les métriques
 
Zabbix stocke l'historique des métriques dans sa base de données **PostgreSQL** (ou MySQL selon l'installation). Les tables principales :
 
| Table | Contenu |
|---|---|
| `history` | Valeurs numériques flottantes (CPU %, RAM bytes) |
| `history_uint` | Valeurs entières (état conteneur, compteurs) |
| `history_str` | Valeurs texte (noms, statuts) |
| `trends` | Agrégats horaires (min/max/avg sur 1h) |
| `trends_uint` | Agrégats horaires pour entiers |
 
### Démonstration
 
```sql
-- Se connecter à la base Zabbix
psql -U zabbix -d zabbix
 
-- Voir les dernières valeurs collectées pour un item Docker
SELECT h.clock, h.value
FROM history h
JOIN items i ON i.itemid = h.itemid
WHERE i.name LIKE '%mem_usage%'
ORDER BY h.clock DESC
LIMIT 10;
```
 
La colonne `clock` contient un timestamp Unix. La valeur `value` correspond aux bytes RAM utilisés par le conteneur au moment de la collecte.
 
### Durée de rétention
 
La durée de conservation est configurable dans **Administration > Housekeeping** :
 
- **Historique** : 90 jours par défaut
- **Tendances** : 365 jours par défaut
Passé ce délai, Zabbix supprime automatiquement les anciennes valeurs via le processus `housekeeper`.
 