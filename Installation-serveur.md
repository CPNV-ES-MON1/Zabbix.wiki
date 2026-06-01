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

Rotation des logs de Zabbix :

/var/log/zabbix/zabbix_server.log {
    weekly -> daily
    rotate 12
    compress
    delaycompress
    missingok
    notifempty
    create 0640 zabbix zabbix
}
Test rotation des logs de Zabbix :
#Comme la définition de la rotation des logs ne peux pas etre définie moins que "daily", on peut forcer la rotation avec cette commande :
sudo logrotate --force /etc/logrotate.conf
#Il est possible de vérifier la rotations, en confirmant l'apparition des fichiers .gz
#Input
ls -la /var/log/zabbix/
#Output
-rw-r----- 1 zabbix zabbix 27524 May 30 23:45 zabbix_server.log.2.gz
-rw-r----- 1 zabbix zabbix  8340 May 23 23:52 zabbix_server.log.3.gz
#Input
sudo logrotate --force /etc/logrotate.conf
#Input
ls -la /var/log/zabbix/
#Output
-rw-r----- 1 zabbix zabbix  1572 Jun  1 12:00 zabbix_server.log.2.gz
-rw-r----- 1 zabbix zabbix 27524 May 30 23:45 zabbix_server.log.3.gz
**-rw-r----- 1 zabbix zabbix  8340 May 23 23:52 zabbix_server.log.4.gz**
```
# Niveau de verbosité
**Zabbix Server** - [Debug Level Zabbix](https://www.zabbix.com/documentation/7.0/en/manual/appendix/config/zabbix_server)
```
*Pour modifier le niveau de debug : sudo nano /etc/zabbix/zabbix_server.conf. Il y a la liste des niveaux de debug expliquée au meme endroit que l'option
### Option: DebugLevel
#       Specifies debug level:
#       0 - basic information about starting and stopping of Zabbix processes
#       1 - critical information
#       2 - error information
#       3 - warnings
#       4 - for debugging (produces lots of information)
#       5 - extended debugging (produces even more information)
Niveau définit : DebugLevel=3
```
```
#Pour redémarrer afin de prendre en compte le changement d'option
sudo systemctl restart zabbix-server
```

**Apache** - [Apache](https://httpd.apache.org/docs/2.4/mod/core.html#loglevel)
```
Pour modifier le niveau de debug : sudo nano /etc/apache2/apache2.conf

# Available values: trace8, ..., trace1, debug, info, notice, warn,
Niveau définit : LogLevel warn
```
```
#Pour redémarrer
sudo systemctl restart apache2
```
**MariaDB** - [Log Warnings MariaDB](https://mariadb.com/docs/server/server-management/variables-and-modes/server-system-variables#log_warnings)
```
Pour modifier le niveau de debug : sudo nano /etc/mysql/mariadb.conf.d/50-server.cnf
```
```
1=erreurs, 2=warnings, 3=infos
Niveau définit : log_warnings = 2
```
```
#Pour redémarrer
sudo systemctl restart mariadb
```
# Changer la vitesse de récolte

Cette donnée se trouve dans : **/etc/zabbix/zabbix_agent2.conf**, sous "RefreshActiveChecks"
```
### Option: RefreshActiveChecks
#       How often list of active checks is refreshed, in seconds.
#
# Mandatory: no
# Range: 1-86400
# Default:
RefreshActiveChecks=5
```
Redémarrer le tout
```
sudo systemctl restart zabbix-agent2
```