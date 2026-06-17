# Alertes et notifications Slack

## Prérequis

* Workspace Slack créer via [Slack](https://slack.com)
* Canal "x nom" crée dans le Workspace
* Application Slack "Zabbix" créée via [API Slack](https://api.slack.com/apps)
* Zabbix 7.0 installé et fonctionnel

## Critères techniques

> Les annonces publiées sur le réseau social sont adaptées au public cible (pas d'IP, ni de nom de machine, ni détails techniques, par contre on y apprend les impacts d'un point de vue "end-users")

| Message début panne | Message fin panne |
|:---:|:---:|
| Interruption de service Un service est actuellement indisponible Nos équipes sont informées et travaillent à la résolution. Nous vous tiendrons informés de l'évolution de la situation. | Service rétabli Le service est à nouveau disponible. Merci de votre patience. |# 

> Le protocole ainsi que les ports utilisés sont validés (lien avec le dessin architecture).

```
#tcpdump : outil analyse paquets réseau, -i any : capture toutes interfaces réseau, -n : pas résolution DNS que IP (+rapide)
sudo tcpdump -i any -n 'port 10050 or port 10051' -v
```

> Les logs mentionnant les transactions entre client et serveur données sont identifiés.

Sur le client
```
sudo tail -f /var/log/zabbix/zabbix_agent2.log
```
Sur le serveur

```
sudo tail -f /var/log/zabbix/zabbix_server.log
```

> En bloquant le pare-feu, on identifie l'erreur à l'aide des logs (côté client et ou serveur).

Sur le client
```
#Démontrer qu'il n'y a pas d'erreur
sudo tail -f /var/log/zabbix/zabbix_server.log | grep -i 'MON-CLI-LIN'
#Bloquer le port
sudo iptables -A INPUT -p tcp --dport 10050 -j DROP
#Démontrer qu'il y a une erreur
sudo tail -f /var/log/zabbix/zabbix_server.log | grep -i 'MON-CLI-LIN'
##Débloquer le port
sudo iptables -D INPUT -p tcp --dport 10050 -j DROP
```

> Le service spécifique de récupération des métriques est identifié et arrêté pour validation.
Sur le client
```
sudo systemctl stop zabbix-agent2
nc -zv localhost 10050
sudo systemctl start zabbix-agent2
```
Sur le serveur
```
sudo tail -f /var/log/zabbix/zabbix_server.log | grep -i 'error\|cannot\|unreachable'
```
> La persistance de données est comprise et démontrée (quelle table sql ou autre)

```
sudo mysql -u zabbix -p zabbix

#Pour les alertes
SELECT eventid, clock, name, severity
FROM events
ORDER BY clock DESC
LIMIT 10;

#Pour les alertes envoyées (Slack)
SELECT alertid, clock, subject, message, status, error
FROM alerts
ORDER BY clock DESC
LIMIT 10;

#Pour les valeurs collectées
SELECT itemid, clock, value
FROM history
ORDER BY clock DESC
LIMIT 10;

#Items surveillés sur le client
SELECT i.name, i.key_, h.value, FROM_UNIXTIME(h.clock)
FROM history h
JOIN items i ON h.itemid = i.itemid
JOIN hosts ho ON i.hostid = ho.hostid
WHERE ho.name = 'MON-SRV-CLI'
ORDER BY h.clock DESC
LIMIT 20;
```