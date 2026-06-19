# Surveillance des conteneurs
 
## Scénarios fonctionnels
 
Les critères d'acceptation de la story sont validés :
 
- **Inventaire** : l'hôte Docker (serveur) ainsi que tous les conteneurs en cours d'exécution apparaissent comme nœuds surveillés dans Zabbix.
- **Métriques** : le CPU, la RAM et l'état des disques sont affichés à la fois pour l'hôte Docker et pour chaque conteneur.
- **Mise en charge** : une charge CPU/RAM appliquée sur un conteneur spécifique est visible sur le dashboard, qui identifie le conteneur en souffrance sans que les autres conteneurs ne soient affectés de la même manière.
---
 
## Protocoles et ports utilisés
 
**Sur le serveur Zabbix
```bash
ss -tlnp | grep 10050
```
 
**Vérification de l'accès de l'agent au socket Docker :**
```bash
sudo docker ps
```
 
---
 
## Identification des logs
 
### Logs Zabbix Server
 
```bash
sudo tail -f /var/log/zabbix/zabbix_server.log
```
 
### Logs Zabbix Agent2 (hôte Docker)
 
> **Note** : l'agent est installé nativement sur Debian 12 (et non en conteneur). Les logs se consultent donc via le fichier de log natif de l'agent et non via `docker logs`.
 
```bash
sudo docker logs -f zabbix-agent2
``` 
---
 
## Vérification des connexions en temps réel
 
### Observation du trafic réseau (tcpdump)
 
**Sur l'hôte Docker (agent) - port 10050 :**
 
```bash
sudo tcpdump -i any -n port 10050
```
 
**Sur le serveur Zabbix - port 10050, filtré sur l'IP du client :**
 
```bash
sudo tcpdump -i any -n port 10050 and host 10.0.1.13
```
 
---
 
## Validation par blocage du service de collecte
 
### Blocage réseau (pare-feu)

Depuis le serveur Zabbix
```bash
# Bloquer le trafic SORTANT vers 10.0.1.13 sur les ports 10050 et 10051
sudo iptables -I OUTPUT -p tcp -d 10.0.1.13 --dport 10050 -j DROP
sudo iptables -I OUTPUT -p tcp -d 10.0.1.13 --dport 10051 -j DROP

# Bloquer le trafic ENTRANT depuis 10.0.1.13 sur les ports 10050 et 10051
sudo iptables -I INPUT -p tcp -s 10.0.1.13 --dport 10050 -j DROP
sudo iptables -I INPUT -p tcp -s 10.0.1.13 --dport 10051 -j DROP
```
 
```bash
# Vérifier la règle ajoutée
sudo iptables -L INPUT -n -v --line-numbers
sudo iptables -L OUTPUT -n -v --line-numbers
```
 
```bash
# Supprimer la règle pour rétablir la connexion
sudo iptables -D OUTPUT -p tcp -d 10.0.1.13 --dport 10050 -j DROP
sudo iptables -D OUTPUT -p tcp -d 10.0.1.13 --dport 10051 -j DROP
sudo iptables -D INPUT -p tcp -s 10.0.1.13 --dport 10050 -j DROP
sudo iptables -D INPUT -p tcp -s 10.0.1.13 --dport 10051 -j DROP
```
 
Dans Zabbix Web : **Monitoring → Hosts**, l'hôte passe en rouge, le statut **ZBX** est grisé, une alerte "Zabbix agent is not available" est levée. Les items liés aux conteneurs (LLD Docker) passent également en "Not supported" puisque l'agent ne répond plus.
 
### Arrêt du service de collecte : simulation de blocage
 
```bash
systemctl stop zabbix-agent2
```
 
Le comportement observé est identique au blocage réseau côté Zabbix Web, mais les logs diffèrent : côté agent, plus aucune entrée n'est écrite (service arrêté) ; côté serveur, le log `zabbix_server.log` mentionne explicitement un timeout ou un refus de connexion vers l'hôte concerné.
 
### Rétablissement
 
```bash
systemctl start zabbix-agent2
```
 
---
 
## Validation par mise en charge (stress-ng)
 
Pour démontrer que le dashboard identifie correctement le conteneur en souffrance, **stress-ng** est utilisé comme outil standard de génération de charge CPU/RAM, exécuté directement à l'intérieur du conteneur ciblé.
 
### Installation et exécution dans le conteneur
 
```bash
# Lance un test de charge CPU dans le conteneur nginx-test
# - apk add --no-cache stress-ng : installe stress-ng sans garder le cache (image Alpine, paquet absent par défaut)
# - --cpu 2 : démarre 2 workers qui sollicitent le CPU à 100% chacun
# - --timeout 120s : arrête automatiquement le test après 120 secondes
sudo docker exec -it nginx-test sh -c "apk add --no-cache stress-ng && stress-ng --cpu 2 --timeout 120s"
```
---
 
## Persistance des données
 
### Base de données Zabbix (MariaDB 10.11)
 
```bash
mysql -u zabbix -p zabbix
```
 
```sql
-- Événements (alertes levées sur dépassement de seuil CPU/RAM)
SELECT eventid, clock, name, severity
FROM events
ORDER BY clock DESC
LIMIT 5;
```
 
```sql
SELECT itemid, name, key_
FROM items
WHERE key_ LIKE 'docker.cpu%'
ORDER BY itemid DESC
LIMIT 20;
```
 
Chaque dépassement de seuil sur les items CPU/RAM des conteneurs génère une entrée dans `events`, conformément à la configuration des triggers définis sur l'hôte Docker et ses conteneurs découverts.
 
> **Note** : les tables `history` / `history_uint` sont volumineuses (~20s de réponse). Pour une consultation rapide, filtrer par hôte et par clé d'item plutôt que de parcourir l'ensemble de la table.
 
### Découverte des conteneurs (LLD)
 
```sql
-- Vérifier les hôtes/éléments découverts dynamiquement (règle de découverte Docker)
SELECT itemid, name, key_, status
FROM items
WHERE key_ LIKE 'docker%'
ORDER BY itemid DESC
LIMIT 10;
```