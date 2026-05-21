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
 
> **Note :** Le disque data héberge MySQL ainsi que les volumes Docker. Sa taille est basée sur une rétention de 90 jours pour 2 agents. Les volumes Docker sont redirigés vers ce disque via `data-root` dans `/etc/docker/daemon.json`.
 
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
 
## Installation
 
### 1. Ajout du dépôt Zabbix
 
```bash
wget https://repo.zabbix.com/zabbix/7.2/release/debian/pool/main/z/zabbix-release/zabbix-release_latest_7.2+debian12_all.deb
dpkg -i zabbix-release_latest_7.2+debian12_all.deb
apt update
```
 
### 2. Installation des composants
 
```bash
apt install -y zabbix-server-mysql zabbix-frontend-php \
  zabbix-nginx-conf zabbix-sql-scripts zabbix-agent \
  mysql-server nginx php8.2-fpm php8.2-mysql php8.2-gd \
  php8.2-xml php8.2-bcmath php8.2-mbstring
```
 
### 3. Initialisation de la base de données
 
```bash
mysql -uroot -p -e "
  CREATE DATABASE zabbix CHARACTER SET utf8mb4 COLLATE utf8mb4_bin;
  CREATE USER 'zabbix'@'localhost' IDENTIFIED BY 'motdepasse';
  GRANT ALL PRIVILEGES ON zabbix.* TO 'zabbix'@'localhost';
"
 
zcat /usr/share/zabbix/sql-scripts/mysql/server.sql.gz | mysql -uzabbix -p zabbix
```
 
### 4. Installation de Docker
 
```bash
apt install -y ca-certificates curl gnupg
install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/debian/gpg | gpg --dearmor -o /etc/apt/keyrings/docker.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/debian bookworm stable" > /etc/apt/sources.list.d/docker.list
apt update
apt install -y docker-ce docker-ce-cli containerd.io docker-compose-plugin
systemctl enable --now docker
```
 
### 5. Redirection des volumes Docker vers le disque data
 
```json
{
  "data-root": "/mnt/data/docker"
}
```
 
```bash
systemctl restart docker
```
 
### 6. Démarrage des services
 
```bash
systemctl enable --now zabbix-server zabbix-agent nginx php8.2-fpm
```
 
---
 
## Ports réseau
 
| Port | Protocole | Interface | Usage |
|---|---|---|---|
| 443 | HTTPS | WAN | Accès frontend web |
| 3306 | TCP | LAN | MySQL (interne) |
| 10050 | TCP | LAN | Zabbix Agent (écoute) |
| 10051 | TCP | LAN | Zabbix Server (collecte) |