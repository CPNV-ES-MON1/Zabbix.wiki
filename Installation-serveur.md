# Logs
> Afin d'éviter d'afficher dix-mille lignes, il est préférable d'ajouter sudo tail -n "x", "x" étant le nombre de lignes que l'on veut.
## Emplacement des logs des dépendances
| Service | Fichier |
|---|---|
| Zabbix Server | `/var/log/zabbix/zabbix_server.log` |
| Zabbix Agent2 | `/var/log/zabbix/zabbix_agent2.log` |
| Apache (accès) | `/var/log/apache2/access.log` |
| Apache (erreurs) | `/var/log/apache2/error.log` |
| MariaDB | `sudo journalctl -u mariadb` |

### Contenu des logs des dépendances

- **Zabbix Server** : démarrage/arrêt, connexions BDD, erreurs de collecte, alertes
- **Zabbix Agent2** : métriques collectées, connexions serveur, erreurs d'items
- **Apache access.log** : requêtes HTTP vers l'interface web (IP, URL, code réponse)
- **Apache error.log** : erreurs PHP, pages introuvables, problèmes de config
- **MariaDB** : démarrage/arrêt, erreurs de requêtes, problèmes de connexion
## Emplacement des logs du système
Se situent : **"Menu > Reports > Audit log"**
### Contenu des logs du système - [Audit log](https://www.zabbix.com/documentation/current/en/manual/web_interface/frontend_sections/reports/audit_log)
* Par exemple, si un utilisateur entre le mauvais mot de passe, le système enregistre cette entrée dans les logs, lorsqu'un utilisateur modifie un quelconque élément d'un hôte, d'un groupe etc..., le système l'enregistre également dans les logs. Tout ce qui touche de loin ou de près au système, c'est inscrit dans les logs.
### Rotation des logs
```bash
# Vérifier la config de rotation l'agent Zabbix 2
cat /etc/logrotate.d/zabbix-agent2
# Vérifier la config de rotation Apache
cat /etc/logrotate.d/apache2
# Vérifier la config de rotation MariaDB
cat /etc/logrotate.d/mariadb
# Tester que logrotate fonctionne
sudo logrotate --debug /etc/logrotate.conf
```
# Niveau de verbosité
**Zabbix Server** - `/etc/zabbix/zabbix_server.conf` - [Debug Level Zabbix](https://www.zabbix.com/documentation/7.0/en/manual/appendix/config/zabbix_server)
```
# 0=désactivé, 1=critique, 2=erreur, 3=warning, 4=debug, 5=trace
DebugLevel=3
```
```bash
sudo systemctl restart zabbix-server
```
**Apache** - `/etc/apache2/apache2.conf` - [Apache](https://httpd.apache.org/docs/2.4/mod/core.html#loglevel)
```
# emerg / alert / crit / error / warn / notice / info / debug
LogLevel warn
```
```bash
sudo systemctl restart apache2
```
**MariaDB** - `/etc/mysql/mariadb.conf.d/50-server.cnf` - [Log Warnings MariaDB](https://mariadb.com/docs/server/server-management/variables-and-modes/server-system-variables#log_warnings)
```
# 1=erreurs, 2=warnings, 3=infos
log_warnings = 2
```
```bash
sudo systemctl restart mariadb
```