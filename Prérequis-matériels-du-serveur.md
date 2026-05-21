# Prérequis Serveur Zabbix
 
## Système d'exploitation
 
- **OS :** Debian 12 "Bookworm" (x86_64)
> **Note :** Debian 13 "Trixie" n'est pas encore en version stable et n'est pas encore supporté officiellement par Zabbix. Debian 12 est la version stable recommandée.
 
---
 
## Ressources matérielles
 
Les deux environnements (dev et staging) utilisent le même schéma : Zabbix Server, 2 agents (Linux + Windows) et un environnement Docker (API-Gateway + 2 conteneurs). Les ressources sont donc identiques.
 
| Composant | Dev & Staging |
|---|---|
| CPU | 4 vCPU |
| RAM | 4 Go |
| Disque OS | 20 Go |
| Disque data | 10 Go |
| Interfaces réseau | 2 ports Ethernet |
 
### Connectique réseau
 
| Interface | Rôle | Trafic |
|---|---|---|
| Port 1 (LAN) | Réseau interne | Agents (10050/10051), MySQL, Docker, Zammad |
| Port 2 (WAN) | Réseau externe | Frontend web (443), alertes, notifications |
 
---
 
## Stack logicielle
 
| Composant | Version minimale |
|---|---|
| Nginx | 1.24+ |
| PHP-FPM | 8.2+ |
| MySQL | 8.0+ |
| Docker Engine | 24.0+ |
| Zabbix Server + Frontend + Agent | 7.2 LTS |
 
---
 
## Sources officielles
 
| Composant | URL |
|---|---|
| Zabbix | https://www.zabbix.com/download |
| Nginx | https://nginx.org/en/download.html |
| MySQL | https://dev.mysql.com/downloads/mysql/ |
| Docker Engine | https://docs.docker.com/engine/install/debian/ |
| PHP | https://www.php.net/downloads |
| Debian 12 "Bookworm" | https://www.debian.org/distrib/ |

---
 
## Ports réseau
 
| Port | Protocole | Interface | Usage |
|---|---|---|---|
| 443 | HTTPS | WAN | Accès frontend web |
| 3306 | TCP | LAN | MySQL (interne) |
| 10050 | TCP | LAN | Zabbix Agent (écoute) |
| 10051 | TCP | LAN | Zabbix Server (collecte) |