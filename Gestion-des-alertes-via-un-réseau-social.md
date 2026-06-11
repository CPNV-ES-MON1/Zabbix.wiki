# Alertes et notifications Slack

## Prérequis

* Workspace Slack créer via [Slack](https://slack.com)
* Canal "x nom" crée dans le Workspace
* Application Slack "Zabbix" créée via [API Slack](https://api.slack.com/apps)
* Zabbix 7.0 installé et fonctionnel
***
## Critères techniques

> Les annonces publiées sur le réseau social sont adaptées au public cible (pas d'IP, ni de nom de machine, ni détails techniques, par contre on y apprend les impacts d'un point de vue "end-users")

| Message début panne | Message fin panne |
|:---:|:---:|
| Interruption de service Un service est actuellement indisponible Nos équipes sont informées et travaillent à la résolution. Nous vous tiendrons informés de l'évolution de la situation. | Service rétabli Le service est à nouveau disponible. Merci de votre patience. |

> Le protocole ainsi que les ports utilisés sont validés (lien avec le dessin architecture).

Zabbix utilise le protocole TCP sur le port `10050` pour la communication entre le serveur et l'agent, et le port `10051` pour la réception des données.
```
#Input
sudo ss -tlnp | grep -E '10050|10051'
#Output
LISTEN 0      4096               *:10050            *:*    users:(("zabbix_agent2",pid=128244,fd=7))
LISTEN 0      4096            [::]:10051         [::]:*    users:(("zabbix_server",pid=48723,fd=11)
LISTEN 0      4096         0.0.0.0:10051      0.0.0.0:*    users:(("zabbix_server",pid=48723,fd=10)
```
> Les logs mentionnant les transactions entre client et serveur données sont identifiés.

Les échanges entre le serveur et les agents sont visibles dans `/var/log/zabbix/zabbix_server.log`. On y retrouve les connexions, déconnexions et erreurs réseau par host.
```
sudo tail -f /var/log/zabbix/zabbix_server.log
```
> En bloquant le pare-feu, on identifie l'erreur à l'aide des logs (côté client et ou serveur).

En bloquant le port `10050` via `iptables`, le serveur détecte l'indisponibilité de l'agent et le log `temporarily disabling Zabbix agent checks` apparaît.

```
Avant le blocage l'agent est joignable, collecte normale

#Input
sudo iptables -A OUTPUT -p tcp --dport 10050 -j DROP

#Input
sudo tail -20 /var/log/zabbix/zabbix_server.log
#Output
temporarily disabling Zabbix agent checks on host "Zabbix server": interface unavailable

Après déblocage du port

#Input
sudo iptables -D OUTPUT -p tcp --dport 10050 -j DROP

#Input
sudo tail -20 /var/log/zabbix/zabbix_server.log
#Output
enabling Zabbix agent checks on host "MON-SRV-LIN": interface became available
```

> Le service spécifique de récupération des métriques est identifié et arrêté pour validation.

Le service `zabbix-agent2` est responsable de la collecte des métriques. Son arrêt déclenche une alerte dans Zabbix et une notification sur Slack.

```
#Input
sudo systemctl stop zabbix-agent2
sudo systemctl start zabbix-agent2
#Output
Linux: Zabbix agent is not available (for 3m)

Host : Zabbix server
IP : 127.0.0.1
Severity : Average
Problem : Linux: Zabbix agent is not available (for 3m)
Time : 12:22:26 2026.06.10 
```

> La persistance de données est comprise et démontrée (quelle table sql ou autre)

Les alertes sont stockées dans la base MariaDB `zabbix`, principalement dans la table `events` qui contient tous les événements déclenchés.

```
#Input
mysql -uzabbix -p zabbix -e "SELECT * FROM events ORDER BY clock DESC LIMIT 10;"
#Output
+---------+--------+--------+----------+------------+-------+--------------+-----------+------------------------------------------------------------------------------------------------+----------+
| eventid | source | object | objectid | clock      | value | acknowledged | ns        | name                                                                                           | severity |
+---------+--------+--------+----------+------------+-------+--------------+-----------+------------------------------------------------------------------------------------------------+----------+
|     635 |      0 |      0 |    25365 | 1781097424 |     1 |            0 | 290982266 | Test réseaux sociaux                                                                           |        4 |
|     636 |      0 |      0 |    25366 | 1781097424 |     1 |            0 | 290982266 | test n02 rezo                                                                                  |        4 |
|     634 |      0 |      0 |    25365 | 1781097375 |     0 |            0 | 684187509 | Test réseaux sociaux                                                                           |        0 |
|     633 |      0 |      0 |    25366 | 1781097370 |     0 |            0 | 604907237 | test n02 rezo                                                                                  |        0 |
|     632 |      0 |      0 |    25370 | 1781097364 |     1 |            0 | 292679885 | Test Slack                                                                                     |        4 |
|     631 |      0 |      0 |    25370 | 1781097360 |     0 |            0 | 544828373 | Test Slack                                                                                     |        0 |
|     629 |      0 |      0 |    25311 | 1781095320 |     1 |            0 | 292039174 | Windows: "AppXSvc" (AppX Deployment Service (AppXSVC)) is not running (startup type automatic) |        3 |
|     628 |      0 |      0 |    25311 | 1781094900 |     0 |            0 | 297558329 | Windows: "AppXSvc" (AppX Deployment Service (AppXSVC)) is not running (startup type automatic) |        0 |
|     627 |      0 |      0 |    25311 | 1781088720 |     1 |            0 | 294196479 | Windows: "AppXSvc" (AppX Deployment Service (AppXSVC)) is not running (startup type automatic) |        3 |
|     626 |      0 |      0 |    25311 | 1781088300 |     0 |            0 | 297070181 | Windows: "AppXSvc" (AppX Deployment Service (AppXSVC)) is not running (startup type automatic) |        0 |
+---------+--------+--------+----------+------------+-------+--------------+-----------+------------------------------------------------------------------------------------------------+----------+
```