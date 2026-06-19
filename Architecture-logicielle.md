
<img width="2142" height="1993" alt="diagram-export-19-06-2026-15_08_15" src="https://github.com/user-attachments/assets/bca74e8d-f589-40ce-8563-b99bab30a6b9" />




# Services - Monitoring & Ticketing Infrastructure
 
## ZABBIX
 
- **Zabbix Server** : C (7.0.26 LTS)
- **Zabbix Agent 2** : Go (7.0.26 LTS) — go1.24.10
- **Apache Frontend** : PHP 8.2.31 + Apache 2.4
- **MariaDB** : C/C++ (10.11.14)

---
 
## ZAMMAD
 
- **Nginx Reverse Proxy** : C (1.26.3)
- **Rails Server** : Ruby 3.4.8 / Ruby on Rails (Zammad 7.0.1)
- **Scheduler** : Ruby 3.4.8 / Ruby on Rails (Zammad 7.0.1)
- **Websocket Server** : Ruby 3.4.8 / Ruby on Rails (Zammad 7.0.1)
- **Backup** : Ruby 3.4.8 / Ruby on Rails (Zammad 7.0.1)
- **PostgreSQL** : C (17.10)
- **Redis** : C (8.6.3)
- **Elasticsearch** : Java / JVM 26.0.1 (9.4.1)
- **Memcached** : C (1.6.42)
---
 
## Sources
 
| Composant | Source |
|---|---|
| Zabbix 7.0 LTS — langages & versions | https://en.wikipedia.org/wiki/Zabbix |
| Zabbix 7.0 — PHP 8.0 minimum | https://www.zabbix.com/documentation/7.0/en/manual/introduction/whatsnew700 |
| Zabbix 7.0 — requirements officiels | https://www.zabbix.com/documentation/7.0/en/manual/installation/requirements |
| Zammad — langages & versions | https://en.wikipedia.org/wiki/Zammad |
| Zammad — prérequis logiciels | https://docs.zammad.org/en/latest/prerequisites/software.html |