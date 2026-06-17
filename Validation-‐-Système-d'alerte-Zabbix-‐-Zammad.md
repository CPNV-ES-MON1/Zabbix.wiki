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
 
**Sur la machine cliente (agent) :**
```
 ss -tlnp | grep 10050
```
 
**Sur le serveur Zabbix :**
```
ss -tlnp | grep 10051
```
 
---
 
## Identification des logs
 
### Logs Zabbix Server
 
```bash
sudo tail -f /var/log/zabbix/zabbix_server.log
``` 
### Logs Zabbix Agent 2 (machine cliente)
 
> **Note** : le service installé est **zabbix-agent2**, le fichier de log est donc `zabbix_agent2.log` et non `zabbix_agentd.log`.
 
```bash
sudo docker logs -f zabbix-agent2
```

### Logs Zammad (réception du webhook)
 
> **Note** : le nom du conteneur railsserver est `zammad-docker-compose-zammad-railsserver-1`.
 
```bash
docker logs zammad-docker-compose-zammad-railsserver-1 --follow
```

---
 
## Vérification des connexions en temps réel
 
### Observation du trafic réseau (tcpdump)
 
**Sur la machine cliente (agent) - port 10050 :**
 
```bash
sudo tcpdump -i any -n port 10050
```
 
**Sur le serveur Zabbix - port 10050 :**
 
```bash
sudo tcpdump -i any -n port 10050 and host 10.0.1.13
```
 
---
 
## Validation par blocage du service de collecte
 
```bash
# Bloquer toutes les connexions passantes sur le port 10050 et 10051 (depuis le docker)
sudo iptables -I DOCKER-USER -p tcp --dport 10050 -j DROP
sudo iptables -I DOCKER-USER -p tcp --dport 10051 -j DROP
```
 
```bash
# Vérifier la règle ajoutée
sudo iptables -L DOCKER-USER -n -v --line-numbers
```
 
```bash
# Supprimer la règle pour rétablir la connexion
sudo iptables -D DOCKER-USER 1
sudo iptables -D DOCKER-USER 1
```
 
### Arrêt de l'agent : simulation de blocage
 
```bash
systemctl stop zabbix-agent2
```

Dans Zabbix Web : **Monitoring → Hosts**, la machine passe en rouge, le statut **ZBX** est grisé, une alerte "Zabbix agent is not available" est levée.
 
### Rétablissement
 
```bash
systemctl start zabbix-agent2
```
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

Chaque alerte Zabbix génère une entrée dans `events` correspondant à l'envoi du webhook vers Zammad.
 
> **Note** : la table `history` est volumineuse (~20s de réponse). Pour une consultation rapide, filtrer par hôte et par clé d'item.
 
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

```sql
-- Articles contenus dans les tickets (messages)
SELECT id, ticket_id, subject, created_at
FROM ticket_articles
ORDER BY created_at DESC
LIMIT 5;
```
 