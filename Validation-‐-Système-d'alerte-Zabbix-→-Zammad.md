# Validation — Système d'alerte Zabbix → Zammad
 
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
 
**Sur la machine cliente (agent) :**
```
root@MON-CLI-LIN:/home/cpnv# ss -tlnp | grep 10050
LISTEN 0      4096               *:10050            *:*    users:(("zabbix_agent2",pid=657,fd=8))
```
 
**Sur le serveur Zabbix :**
```
cpnv@MON-SRV-LIN:~$ ss -tlnp | grep 10051
LISTEN 0      4096         0.0.0.0:10051      0.0.0.0:*
LISTEN 0      4096            [::]:10051         [::]:*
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
| `Executing command:'systemctl is-active cron'` | Exemple de check système : l'agent exécute une commande locale et retourne le résultat |
 
### Logs Zammad (réception du webhook)
 
> **Note** : le nom du conteneur railsserver est `zammad-docker-compose-zammad-railsserver-1`.
 
```bash
docker logs zammad-docker-compose-zammad-railsserver-1 --follow
```
 
Liste complète des conteneurs Zammad observée :
 
```
CONTAINER ID   IMAGE                              NAMES
ee341d9b8428   ghcr.io/zammad/zammad:7.0.1-0048   zammad-docker-compose-zammad-nginx-1
c657ee53243e   ghcr.io/zammad/zammad:7.0.1-0048   zammad-docker-compose-zammad-railsserver-1
4bd6a7f41cd9   ghcr.io/zammad/zammad:7.0.1-0048   zammad-docker-compose-zammad-scheduler-1
3065f9c734e0   ghcr.io/zammad/zammad:7.0.1-0048   zammad-docker-compose-zammad-websocket-1
dc7e86254948   ghcr.io/zammad/zammad:7.0.1-0048   zammad-docker-compose-zammad-backup-1
0f2a2772a1ed   postgres:17.10-alpine               zammad-docker-compose-zammad-postgresql-1
9eed1ce08afc   memcached:1.6.42-alpine             zammad-docker-compose-zammad-memcached-1
3627236f07e9   redis:8.6.3-alpine                  zammad-docker-compose-zammad-redis-1
75c28152be30   elasticsearch:9.4.1                 zammad-docker-compose-zammad-elasticsearch-1
```
 
Extrait observé lors de la création et résolution d'un ticket via Zabbix :
 
```
I, [2026-06-11T11:14:55.003391#1]  INFO -- : Execute trigger
    (Zabbix - Résoudre ticket sur Resolved/4) for this object (Ticket:173/Loop:1)
I, [2026-06-11T11:14:55.211733#1]  INFO -- : Completed 201 Created in 425ms
    (ActiveRecord: 279.4ms (158 queries, 26 cached))
```
 
| Ligne de log | Signification |
|---|---|
| `Execute trigger (Zabbix - Résoudre ticket sur Resolved/4)` | Le trigger Zammad détecte la résolution et change l'état du ticket |
| `Ticket:173` | Identifiant du ticket mis à jour |
| `Completed 201 Created` | Réponse HTTP 201 — le ticket a bien été créé par le webhook Zabbix |
 
---
 
## Validation par blocage du service de collecte
 
> **Note** : `iptables` n'est pas disponible sur cette machine. La validation se fait en arrêtant directement le service **zabbix-agent2**, ce qui produit le même comportement observable côté serveur.
 
### Arrêt de l'agent — simulation de blocage
 
```bash
systemctl stop zabbix-agent2
```
 
Côté agent, la collecte s'arrête immédiatement — plus aucune ligne `received passive check request` ni `refreshActiveChecks` n'apparaît dans le log.
 
Côté serveur Zabbix, les logs confirment la perte de connexion en plusieurs étapes :
 
```
821:20260611:114543.390 Zabbix agent item "system.swap.size[,free]" on host "MON-CLI-LIN" failed: first network error, wait for 15 seconds
821:20260611:114558.392 Zabbix agent item "vm.memory.size[pavailable]" on host "MON-CLI-LIN" failed: another network error, wait for 15 seconds
821:20260611:114613.390 Zabbix agent item "vm.memory.size[total]" on host "MON-CLI-LIN" failed: another network error, wait for 15 seconds
821:20260611:114628.390 temporarily disabling Zabbix agent checks on host "MON-CLI-LIN": interface unavailable
```
 
| Ligne de log | Signification |
|---|---|
| `first network error, wait for 15 seconds` | Première tentative échouée, Zabbix attend 15s |
| `another network error, wait for 15 seconds` | Échecs suivants, retente toutes les 15s |
| `temporarily disabling Zabbix agent checks` | L'agent est déclaré indisponible après plusieurs échecs |
 
Dans Zabbix Web : **Monitoring → Hosts**, la machine passe en rouge, le statut **ZBX** est grisé, une alerte "Zabbix agent is not available" est levée.
 
### Rétablissement
 
```bash
systemctl start zabbix-agent2
```
 
Les logs confirment la reprise automatique :
 
```
821:20260611:114728.391 enabling Zabbix agent checks on host "MON-CLI-LIN": interface became available
821:20260611:114732.400 Zabbix agent item "system.cpu.util[,steal]" on host "MON-CLI-LIN" failed: first network error, wait for 15 seconds
821:20260611:114747.392 resuming Zabbix agent checks on host "MON-CLI-LIN": connection restored
```
 
| Ligne de log | Signification |
|---|---|
| `interface became available` | Zabbix détecte le retour de l'agent |
| `first network error` | Délai de reconnexion normal au redémarrage |
| `connection restored` | La collecte est entièrement reprise |
 
---
 
## Persistance des données
 
### Base de données Zabbix (MariaDB 10.11)
 
```bash
mysql -u zabbix -p zabbix
```
 
```sql
-- Événements (alertes levées)
SELECT eventid, clock, name, severity
FROM events
ORDER BY clock DESC
LIMIT 5;
```
 
Résultat observé :
 
```
+---------+------------+--------------------------------------------------------------------------+----------+
| eventid | clock      | name                                                                     | severity |
+---------+------------+--------------------------------------------------------------------------+----------+
|     723 | 1781169294 | Linux: Zabbix agent is not available (for 3m)                            |        0 |
|     720 | 1781169240 | Windows: "AppXSvc" is not running (startup type automatic)               |        3 |
|     719 | 1781168967 | Windows: "StateRepository" is not running (startup type automatic)       |        3 |
|     717 | 1781168820 | Windows: "AppXSvc" is not running (startup type automatic)               |        0 |
|     716 | 1781168787 | Windows: "StateRepository" is not running (startup type automatic)       |        0 |
+---------+------------+--------------------------------------------------------------------------+----------+
```
 
L'**eventid 723** correspond directement à l'arrêt du service `zabbix-agent2` effectué lors du test. L'indisponibilité de l'agent Linux a bien été enregistrée en base.
 
Chaque alerte Zabbix génère une entrée dans `events` correspondant à l'envoi du webhook vers Zammad.
 
> **Note** : la table `history` est volumineuse (~20s de réponse). Pour une consultation rapide, filtrer par hôte et par clé d'item.
 
Extrait observé sur la table `history` :
 
```
+--------+------------+----------------------+
| itemid | clock      | value                |
+--------+------------+----------------------+
|  50986 | 1781171686 |             0.039558 |
|  23266 | 1781171686 |                    0 |
|  23625 | 1781171685 |   21.355084158881994 |
|  50985 | 1781171685 |             0.000197 |
|  23264 | 1781171684 |                    0 |
|  50804 | 1781171684 |                  100 |
|  50866 | 1781171683 |   2.0800004983681197 |
|  50864 | 1781171683 | 0.021350005115461226 |
+--------+------------+----------------------+
10 rows in set (20.513 sec)
```
 
Chaque ligne représente une valeur collectée par un item Zabbix à un instant donné (`clock` = timestamp Unix).
 
Extrait observé sur la table `alerts` :
 
```
+---------+------------+--------------------------------------------------------------+--------+
| alertid | clock      | subject                                                      | status |
+---------+------------+--------------------------------------------------------------+--------+
|     594 | 1781169294 | Service rétabli                                              |      1 |
|     593 | 1781169294 | Problem resolved: Linux: Zabbix agent is not available (for 3m) |   1 |
|     592 | 1781169240 | Interruption de service                                      |      1 |
|     591 | 1781169240 | Windows: "AppXSvc" is not running (startup type automatic)   |      1 |
|     590 | 1781168967 | Interruption de service                                      |      1 |
+---------+------------+--------------------------------------------------------------+--------+
```
 
| Champ | Signification |
|---|---|
| `alertid 593` | Webhook de résolution envoyé à Zammad pour l'indisponibilité de l'agent Linux |
| `alertid 594` | Notification "Service rétabli" envoyée au même moment |
| `status 1` | Alerte envoyée avec succès (0 = échec, 1 = succès) |
 
Les alertids 593 et 594 correspondent exactement au même `clock` que l'eventid 723, preuve que l'événement Zabbix, l'alerte et le ticket Zammad sont tous liés au même incident.
 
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
```
 
Résultat observé :
 
```
 id  | title                                                                       | state_id | created_at
-----+-----------------------------------------------------------------------------+----------+-------------------------
 179 | Windows: "AppXSvc" is not running (startup type automatic)                  |        1 | 2026-06-11 09:14:00.516
 178 | Windows: "StateRepository" is not running (startup type automatic)          |        1 | 2026-06-11 09:09:27.575
 177 | Windows: "AppXSvc" is not running (startup type automatic)                  |        7 | 2026-06-11 08:40:00.853
 176 | Windows: "StateRepository" is not running (startup type automatic)          |        7 | 2026-06-11 08:36:28.071
 175 | Windows: "StateRepository" is not running (startup type automatic)          |        7 | 2026-06-11 07:42:27.647
```
 
| `state_id` | Signification |
|---|---|
| `1` | Ticket ouvert (Problem) |
| `7` | Ticket résolu (Resolved) |
 
```sql
-- Articles contenus dans les tickets (messages)
SELECT id, ticket_id, subject, created_at
FROM ticket_articles
ORDER BY created_at DESC
LIMIT 5;
```
 
Résultat observé :
 
```
 id  | ticket_id | subject                                                                                    | created_at
-----+-----------+--------------------------------------------------------------------------------------------+-------------------------
 446 |       173 | Problem resolved: Linux: Zabbix agent is not available (for 3m)                            | 2026-06-11 09:14:54.858
 445 |       179 | Windows: "AppXSvc" is not running (startup type automatic)                                 | 2026-06-11 09:14:00.599
 444 |       178 | Windows: "StateRepository" is not running (startup type automatic)                         | 2026-06-11 09:09:27.669
 443 |       177 | Problem resolved: Windows: "AppXSvc" is not running (startup type automatic)               | 2026-06-11 09:07:00.530
 442 |       176 | Problem resolved: Windows: "StateRepository" is not running (startup type automatic)       | 2026-06-11 09:06:27.844
```
 
L'article **id 446** confirme la résolution automatique du ticket Linux (ticket_id 173), l'article `Problem resolved: Linux: Zabbix agent is not available` a été créé automatiquement par le webhook de résolution Zabbix. Les `state_id 7` dans la table `tickets` et les articles `Problem resolved:` dans `ticket_articles` prouvent que la chaîne complète ouverture → résolution fonctionne et est persistée en base.
 
---
 
## Résumé de la chaîne complète
 
```
Machine cliente (MON-CLI-LIN / docker-zabbix)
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
                    railsserver → 201 Created ✅
                          │
              (résolution de l'incident)
                          │
                   Trigger: Zabbix - Résoudre ticket sur Resolved
                          │
                          ▼
                   Ticket mis à jour (état : Resolved) ✅
```