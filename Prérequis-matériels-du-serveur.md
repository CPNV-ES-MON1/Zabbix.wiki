# Prérequis Serveur Zabbix
 
## Système d'exploitation
 
- **OS :** Debian 12 "Bookworm" (x86_64)
> **Note :** Debian 13 "Trixie" n'est pas encore en version stable et n'est pas encore supporté officiellement par Zabbix. Debian 12 est la version stable recommandée.
 
**Sources :**
- Zabbix Official Repository – paquets Debian 12 disponibles : https://repo.zabbix.com/zabbix/7.2/release/debian/pool/main/z/zabbix-release/
- Zabbix Download page (sélecteur OS) : https://www.zabbix.com/download
---
 
## Ressources matérielles
 
Les deux environnements (dev et staging) utilisent le même schéma : Zabbix Server, 2 agents (Linux + Windows) et un environnement Docker (API-Gateway + 2 conteneurs). Les ressources sont donc identiques.
 
| Composant | Dev & Staging |
|---|---|
| CPU | 4 vCPU |
| RAM | 8 Go |
| Disque OS | 20 Go |
| Disque data | 10 Go |
| Interfaces réseau | 2 ports Ethernet |
 
### Connectique réseau
 
| Interface | Rôle | Trafic |
|---|---|---|
| Port 1 (LAN) | Réseau interne | Agents (10050/10051), MySQL, Docker, Zammad |
| Port 2 (WAN) | Réseau externe | Frontend web (443), alertes, notifications |
 
**Sources :**
- Zabbix Documentation – Hardware requirements (tableau des configurations types) : https://www.zabbix.com/documentation/current/en/manual/installation/requirements
- Calcul de l'espace disque data (formule officielle : nb valeurs/sec × durée de rétention × ~90 octets/valeur) : https://www.zabbix.com/documentation/current/en/manual/installation/requirements#database-size
> **Note sur le dimensionnement RAM/CPU :** La documentation officielle Zabbix indique qu'une installation "Small" (~1 000 métriques) nécessite 2 vCPU et 8 Go de RAM, une installation "Medium" (~10 000 métriques) 4 vCPU et 16 Go de RAM. Les 4 vCPU / 4 Go retenus ici constituent un dimensionnement volontairement allégé, adapté à des environnements dev/staging à faible charge, mais en-dessous des recommandations officielles pour une installation de taille moyenne.
 
---
 
## Stack logicielle
 
| Composant | Version minimale |
|---|---|
| Nginx | 1.24+ |
| PHP-FPM | 8.2+ |
| MySQL | 8.0+ |
| Docker Engine | 24.0+ |
| Zabbix Server + Frontend + Agent | 7.2 LTS |
 
**Sources :**
- Zabbix 7.2 – versions PHP et serveur web supportées (PHP 8.0+ requis, Nginx supporté) : https://www.zabbix.com/documentation/7.2/en/manual/installation/requirements
- Zabbix 7.2 – MySQL 8.0.X requis (InnoDB obligatoire) : https://www.zabbix.com/documentation/7.2/en/manual/installation/requirements
- Docker Engine – prérequis officiels pour Debian : https://docs.docker.com/engine/install/debian/
- PHP versions supportées : https://www.php.net/supported-versions.php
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
 
**Sources :**
- Zabbix Documentation – Default port numbers (10050 agent passif, 10051 serveur) : https://www.zabbix.com/documentation/current/en/manual/installation/requirements#default-port-numbers
- MySQL – port par défaut 3306 : https://dev.mysql.com/doc/refman/8.0/en/server-options.html

# Prérequis Serveur Zammad

- **OS :** Debian 13 "Trixie" (x86_64)
.
 
**Sources :**
- Zammade System Documentation – Software : https://docs.zammad.org/en/pre-release/prerequisites/software.html
---

## Ressources matérielles
 
L’environnement Zammad est destiné à une petite infrastructure avec peu d’utilisateurs et une faible charge.

 
| Composant | Dev & Staging |
|---|---|
| CPU | 2 vCPU |
| RAM | 6 Go |
| Disque OS | 20 Go |
| Disque data | 10 Go |
| Interfaces réseau | 2 ports Ethernet |

**Sources :**
-  Zammade System Documentation – Hardware : https://docs.zammad.org/en/latest/prerequisites/hardware.html
-  Zammade System Documentation – Package Manager : https://docs.zammad.org/en/latest/install/package.html

### Connectique réseau
 
| Interface | Rôle | Trafic |
|---|---|---|
| Port 1 (LAN) | Réseau interne | Accès agents (80, 443), base de données |
| Port 2 (WAN) | Réseau externe | Frontend web (443), notifications email |

**Sources :**
-  Zammade System Documentation – Installation par paquet : https://docs.zammad.org/en/latest/prerequisites/hardware.html

## Stack logicielle
 
| Composant | Version minimale |
|---|---|
| Nginx | 1.3+ |
| PostgreSQL | 13+ |
| Redis | 6+ |
| Elasticsearch | 7.8+ |

**Sources :**
- Zammade System Documentation – software : https://docs.zammad.org/en/latest/prerequisites/software.html


