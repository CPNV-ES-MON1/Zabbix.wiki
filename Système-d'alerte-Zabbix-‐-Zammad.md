# Monitoring Docker via Zabbix Agent2

## Installation de Zammad

Suivez ces instructions avec Docker Compose : https://docs.zammad.org/en/latest/install/docker-compose.html 

## Intégration de Zammad à Zabbix

Il est necessaire de créer un nouveau role qui ne peux que créer/modifier/fermer les tickets sur Zammad.
Créez ensuite un Zammad Bot et ajoutez lui ce role.
Suivez ensuite ces instructions avec le client Zammad : https://www.zabbix.com/integrations/zammad
 
## Scénarios fonctionnels
 
Les critères d'acceptation de la story sont validés :
 
- **Inventaire** : l'hôte Docker (serveur) ainsi que tous les conteneurs en cours d'exécution apparaissent comme nœuds surveillés dans Zabbix.
- **Métriques** : le CPU, la RAM et l'état des disques sont affichés à la fois pour l'hôte Docker et pour chaque conteneur.
- **Mise en charge** : une charge CPU/RAM appliquée sur un conteneur spécifique est visible sur le dashboard, qui identifie le conteneur en souffrance sans que les autres conteneurs ne soient affectés de la même manière.
---
 
## Protocoles et ports utilisés
Vérification des ports ouverts :
 
**Sur la machine Debian 12 hébergeant Docker (agent) :**
```bash
ss -tlnp | grep 10050
```
 
**Sur le serveur Zabbix :**
```bash
ss -tlnp | grep 10051
```
 
**Vérification de l'accès de l'agent au socket Docker :**
```bash
sudo -u zabbix docker ps
```
 
---
 
## Identification des logs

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
 
### Logs Zabbix Server
 
```bash
sudo tail -f /var/log/zabbix/zabbix_server.log
```
 
### Logs Zabbix Agent2 (hôte Docker, Debian 12)
 
> **Note** : l'agent est installé nativement sur Debian 12 (et non en conteneur). Les logs se consultent donc via le fichier de log natif de l'agent et non via `docker logs`.
 
```bash
sudo tail -f /var/log/zabbix/zabbix_agent2.log
```
 
### Logs du plugin Docker de l'agent
 
Le plugin Docker journalise ses erreurs de connexion au daemon (permissions, socket inaccessible, etc.) dans le même fichier `zabbix_agent2.log`. Filtrer sur le mot-clé `docker` :
 
```bash
sudo grep -i docker /var/log/zabbix/zabbix_agent2.log
```
 
---
 
## Validation par blocage du service de collecte
 
### Blocage réseau (pare-feu)
 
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
# Charge CPU (2 workers) pendant 120 secondes
docker exec -it <nom_du_conteneur> stress-ng --cpu 2 --timeout 120s
 
# Charge mémoire (allocation de 512 Mo) pendant 120 secondes
docker exec -it <nom_du_conteneur> stress-ng --vm 1 --vm-bytes 512M --timeout 120s
```
 
> **Note** : si l'image du conteneur ne dispose pas de `stress-ng`, l'installer au préalable (`apt-get install stress-ng` ou équivalent selon la distribution de base de l'image), ou utiliser une image dédiée de test montée temporairement avec les mêmes limites de ressources que le conteneur ciblé.
 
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
-- Dernières valeurs collectées pour un item donné (ex : CPU d'un conteneur)
SELECT itemid, clock, value
FROM history_uint
ORDER BY clock DESC
LIMIT 5;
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
 