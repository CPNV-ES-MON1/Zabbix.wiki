# Validation - Système d'alerte Zabbix → Zammad
 
## Scénarios fonctionnels
 
Les deux scénarios décrits dans la story sont validés :
 
- **Ouverture** : une alerte Zabbix crée automatiquement un ticket Zammad avec les informations de la machine (nom, IP, sévérité, détails).
- **Résolution** : la résolution de l'alerte dans Zabbix passe le ticket Zammad en statut **Resolved**.
---
 
## Protocoles et ports utilisés
 
| Flux | Protocole | Port | Direction |
|---|---|---|---|
| Zabbix Server → Agent | TCP | 10050 | Serveur contacte le client |
| Agent → Zabbix Server (mode actif) | TCP | 10051 | Client contacte le serveur |
| Zabbix Server → Zammad (webhook) | HTTP / TCP | 8080 | Serveur contacte Zammad |
 
Vérification des ports ouverts :
 
```bash
# Sur la machine cliente (agent)
ss -tlnp | grep 10050
 
# Sur le serveur Zabbix
ss -tlnp | grep 10051
```
 
---
 
## Identification des logs
 
### Logs Zabbix Server
 
```bash
sudo tail -f /var/log/zabbix/zabbix_server.log
```
 
Extrait observé lors des tests :
 
```
48719:20260610:121907.293 resuming Zabbix agent checks on host "Zabbix server": connection restored
48719:20260610:121937.288 Zabbix agent item "vfs.fs.get" on host "Zabbix server" failed: first network error, wait for 15 seconds
48719:20260610:121952.290 Zabbix agent item "system.localtime" on host "Zabbix server" failed: another network error, wait for 15 seconds
48719:20260610:122007.290 Zabbix agent item "system.swap.size[,total]" on host "Zabbix server" failed: another network error, wait for 15 seconds
48719:20260610:122022.290 temporarily disabling Zabbix agent checks on host "Zabbix server": interface unavailable
48719:20260610:122322.294 enabling Zabbix agent checks on host "Zabbix server": interface became available
48719:20260610:122326.300 Zabbix agent item "system.cpu.util[,guest_nice]" on host "Zabbix server" failed: first network error, wait for 15 seconds
48719:20260610:122341.292 resuming Zabbix agent checks on host "Zabbix server": connection restored
48668:20260610:131210.738 executing housekeeper
48668:20260610:131210.785 housekeeper [deleted 172 hist/trends, 0 items/triggers, 0 events, 1 problems, 0 sessions, 0 alarms, 0 audit, 0 autoreg_host, 0 records in 0.045397 sec, idle for 1 hour(s)]
```
 
### Logs Zabbix Agent 2 (machine cliente)
 
> **Note** : le service installé est **zabbix-agent2**, le fichier de log est donc `zabbix_agent2.log` et non `zabbix_agentd.log`.
 
```bash
sudo tail -f /var/log/zabbix/zabbix_agent2.log
```
 
Extrait observé lors des tests (collecte passive depuis le serveur `10.229.32.236`) :
 
```
2026/06/10 14:33:20.300885 received passive check request from "10.229.32.236"
2026/06/10 14:33:20.301006 [1] processing update request (1 requests)
2026/06/10 14:33:20.301037 [1] adding new request for key: 'proc.num[,,run]'
2026/06/10 14:33:20.301058 [1] created direct exporter task for plugin 'ProcExporter'
2026/06/10 14:33:20.306149 executed direct exporter task for key 'proc.num[[ run]]'
2026/06/10 14:33:23.001658 [101] In refreshActiveChecks() from 10.229.32.236:10051
2026/06/10 14:33:23.005271 [101] End of refreshActiveChecks() from 10.229.32.236:10051
2026/06/10 14:33:49.001118 [101] In sendHeartbeatMsg() from 10.229.32.236:10051
2026/06/10 14:33:49.003405 [101] End of sendHeartbeatMsg() from 10.229.32.236:10051
2026/06/10 14:33:52.304153 [SystemRun] Executing command:'systemctl is-active cron'
2026/06/10 14:33:52.319926 [SystemRun] command:'systemctl is-active cron' length:6 output:'active'
```
 
| Ligne de log | Signification |
|---|---|
| `received passive check request from "10.229.32.236"` | Le serveur Zabbix interroge le client sur TCP 10050 |
| `refreshActiveChecks() from 10.229.32.236:10051` | L'agent récupère la liste des checks actifs depuis le serveur sur TCP 10051 |
| `sendHeartbeatMsg() from 10.229.32.236:10051` | L'agent envoie un heartbeat au serveur toutes les ~60s |
| `Executing command:'systemctl is-active cron'` | Exemple de check système — l'agent exécute une commande locale et retourne le résultat |
 
### Logs Zammad (réception du webhook)
 
> **Note** : le nom du conteneur est `zammad-docker-compose-zammad-railsserver-1`.
 
```bash
docker logs zammad-docker-compose-zammad-railsserver-1 --follow
```
 
Pour lister tous les conteneurs Zammad disponibles :
 
```bash
docker ps --filter name=zammad
```
 
Extrait observé au démarrage du conteneur websocket :
 
```
I, [2026-06-05T17:22:17.273362#1]  INFO -- : Using memcached as Rails cache store.
I, [2026-06-05T17:22:17.273602#1]  INFO -- : Using the Redis back end for Zammad's web socket session store.
I, [2026-06-05T17:22:20.522132#1]  INFO -- : ActionCable is configured to accept requests from http://10.229.33.49:8080.
```
 
| Ligne de log | Signification |
|---|---|
| `Using memcached as Rails cache store` | Zammad utilise Memcached pour le cache applicatif |
| `Using the Redis back end` | Les sessions websocket sont stockées dans Redis |
| `ActionCable is configured to accept requests from http://10.229.33.49:8080` | Zammad accepte les connexions sur l'IP et le port configurés |
 
---
 
## Validation par blocage du pare-feu
 
### Côté client — bloquer le port de l'agent
 
```bash
# Bloquer le port 10050
iptables -A INPUT -p tcp --dport 10050 -j DROP
```
 
Les logs Zabbix Server confirment la perte de connexion en plusieurs étapes :
 
| Ligne de log | Signification |
|---|---|
| `failed: first network error, wait for 15 seconds` | Première tentative échouée, Zabbix attend 15s |
| `failed: another network error, wait for 15 seconds` | Deuxième échec, retente toutes les 15s |
| `temporarily disabling Zabbix agent checks on host` | L'agent est déclaré indisponible |
 
### Rétablissement
 
```bash
iptables -D INPUT -p tcp --dport 10050 -j DROP
```
 
Les logs confirment la reprise automatique :
 
| Ligne de log | Signification |
|---|---|
| `enabling Zabbix agent checks on host: interface became available` | Zabbix détecte le retour de l'agent |
| `resuming Zabbix agent checks on host: connection restored` | La collecte reprend normalement |
 
---
 
## Arrêt du service de collecte des métriques
 
> **Note** : le service installé est **zabbix-agent2**, pas `zabbix-agent`.
 
```bash
# Vérifier le statut
systemctl status zabbix-agent2
 
# Arrêter pour démonstration
systemctl stop zabbix-agent2
```
 
Côté agent, la collecte s'arrête immédiatement — plus aucune ligne `received passive check request` ni `refreshActiveChecks` n'apparaît dans le log.
 
Côté serveur, le comportement dans les logs est identique au blocage pare-feu :
`first network error` → `another network error` → `interface unavailable`
 
Dans Zabbix Web : **Monitoring → Hosts** — la machine passe en rouge, le statut **ZBX** est grisé, une alerte "Zabbix agent is not available" est levée.
 
```bash
# Relancer le service
systemctl start zabbix-agent2
```
 
---
 
## Persistance des données
 
### Base de données Zabbix (PostgreSQL / MySQL)
 
```bash
docker exec -it zabbix-mysql mysql -u zabbix -p zabbix
# ou PostgreSQL selon le déploiement
```
 
```sql
-- Événements (alertes levées)
SELECT eventid, clock, name, severity
FROM events
ORDER BY clock DESC
LIMIT 5;
 
-- Historique des valeurs collectées
SELECT itemid, clock, value
FROM history
ORDER BY clock DESC
LIMIT 10;
 
-- Alertes envoyées (dont le webhook Zammad)
SELECT alertid, clock, subject, status
FROM alerts
ORDER BY clock DESC
LIMIT 5;
```
 
Chaque alerte Zabbix génère une entrée dans `events` et une entrée dans `alerts` correspondant à l'envoi du webhook vers Zammad.
 
Le **housekeeper** confirme la gestion de la persistance. Extrait observé :
 
```
housekeeper [deleted 172 hist/trends, 0 items/triggers, 0 events, 1 problems, 0 sessions,
0 alarms, 0 audit, 0 autoreg_host, 0 records in 0.045397 sec, idle for 1 hour(s)]
```
 
| Champ | Signification |
|---|---|
| `172 hist/trends` | 172 entrées d'historique/tendances supprimées selon la politique de rétention |
| `1 problems` | 1 problème résolu purgé de la table active |
| `idle for 1 hour(s)` | Le housekeeper tourne toutes les heures |
 
Cela prouve que les données sont bien persistées en base SQL et gérées par le moteur de rétention de Zabbix.
 
### Base de données Zammad (PostgreSQL)
 
```bash
docker exec -it zammad-docker-compose-zammad-postgresql-1 \
  psql -U zammad -d zammad_production
```
 
```sql
-- Tickets créés par Zabbix
SELECT id, title, state_id, created_at
FROM tickets
ORDER BY created_at DESC
LIMIT 5;
 
-- Articles contenus dans les tickets (messages)
SELECT id, ticket_id, subject, created_at
FROM ticket_articles
ORDER BY created_at DESC
LIMIT 5;
```
 
Chaque événement Zabbix correspond à un ticket dans la table `tickets` de Zammad, avec ses articles dans `ticket_articles`.
 
---
 
## Résumé de la chaîne complète
 
```
Machine cliente (MON-CLI-LIN)
    │  (métrique anormale détectée par zabbix-agent2)
    │
    ├──TCP 10050──► Zabbix Server (checks passifs)
    └──TCP 10051──► Zabbix Server (checks actifs + heartbeat)
                          │
                          │  (trigger déclenché → action → webhook)
                          ▼
                   HTTP POST :8080/api/v1/tickets
                          │
                          ▼
                    Zammad (10.229.33.49:8080)
                          │  railsserver → postgresql
                          ▼
                   Ticket créé (état : Problem)
                          │
              (résolution de l'incident)
                          │
                   HTTP PUT :8080/api/v1/tickets/{id}
                          │
                          ▼
                   Ticket mis à jour (état : Resolved)
```
 