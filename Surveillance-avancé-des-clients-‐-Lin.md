# Surveillance avancée des clients - Lin

## Description

Cette page documente la mise en place d'actions à distance sur le client Linux **MON-CLI-LIN** (Debian 13) via Zabbix. Après avoir récupéré les métriques de base, il s'agit de réaliser des actions automatiques sur le client, comme le redémarrage d'un service.

---

## Prérequis

Le service surveillé est **cron**, un service de planification de tâches disponible sur Debian 13.

**Commandes pour manipuler le service :**

```bash
# Démarrer le service
systemctl start cron

# Arrêter le service
systemctl stop cron

# Redémarrer le service
systemctl restart cron

# Vérifier l'état du service
systemctl status cron
```

---

## Scénario (Redémarrage d'un service à distance)

### Given

Le dashboard Zabbix affiche le service cron comme **up** sur MON-CLI-LIN.

**Vérification côté client :**
```bash
systemctl status cron
```

**Résultat attendu :**
```
● cron.service - Regular background program processing daemon
     Active: active (running)
```

### When

Le service est arrêté manuellement sur le client :

```bash
systemctl stop cron
```

### Then

**Côté serveur :**
- L'état du service change et passe en **"down"** dans Zabbix
- Le trigger `Cron service is down on MON-CLI-LIN` se déclenche
- Le serveur exécute automatiquement le script `Restart cron` via l'action configurée
- Le dashboard repasse en **"up"**

**Côté client :**
```bash
systemctl status cron
```

**Résultat :**
```
● cron.service - Regular background program processing daemon
     Active: active (running) since ...
```

---

## Critères techniques

### Protocole et ports validés

L'agent Zabbix utilise le protocole **TCP sur le port 10050**.

**Vérification que le port écoute :**

```bash
tcpdump port 10050
```
**Résultat :**
```
LISTEN 0      4096               *:10050            *:*
```
```
listening on ens18, link-type EN10MB (Ethernet), snapshot length 262144 bytes
10:46:48.390307 IP mon-srv-lin.cpnv.ch.34154 > mon-cli-lin.cpnv.ch.zabbix-agent: Flags [S], seq 4180969768, win 64240, options [mss 1460,sackOK,TS val 3778959974 ecr 0,nop,wscale 7], length 0
10:46:48.390337 IP mon-cli-lin.cpnv.ch.zabbix-agent > mon-srv-lin.cpnv.ch.34154: Flags [S.], seq 2002706340, ack 4180969769, win 65160, options [mss 1460,sackOK,TS val 4214266448 ecr 3778959974,nop,wscale 7], length 0
```
---

### Logs des transactions client-serveur

Les transactions entre MON-CLI-LIN et le serveur 10.229.32.236 sont visibles dans les logs avec DebugLevel=4.

**Activation du debug dans la config :**
```bash
grep "DebugLevel" /etc/zabbix/zabbix_agent2.conf
# DebugLevel=4
```

**Visualisation des logs en temps réel :**
```bash
sudo tail -f /var/log/zabbix/zabbix_agent2.log
```

---

### Blocage du pare-feu et identification des erreurs

En bloquant le port 10050 via ufw, le serveur ne peut plus contacter l'agent.

**Blocage du port :**
```bash
sudo iptables -A INPUT -p tcp --dport 10050 -j DROP
```

**Erreur visible dans Zabbix :**
Le bouton ZBX passe en **rouge** dans Monitoring → Hosts avec le message :
```
sudo tail -f /var/log/zabbix/zabbix_server.log | grep "MON-CLI-LIN"
```
```bash
ss -tlnp | grep 10050
```
```bash
tcpdump port 10050
```
**Rétablissement de la connexion :**
```bash
sudo iptables -D INPUT -p tcp --dport 10050 -j DROP
```

---

### Service de récupération des métriques arrêté

En arrêtant le service `zabbix-agent2`, le serveur ne peut plus récupérer les métriques.

**Arrêt du service :**
```bash
systemctl stop zabbix-agent2
systemctl status zabbix-agent2
```

**Vérification que le port n'écoute plus :**
```bash
ss -tlnp | grep 10050
```
```powershell
sudo tcpdump port 10050
```

Le bouton ZBX passe en rouge dans Zabbix. Pour rétablir :

```bash
systemctl start zabbix-agent2
systemctl status zabbix-agent2
```

---

### Persistance des données

Les métriques collectées sont stockées dans la base de données **MySQL** du serveur Zabbix dans la table `history`.

**Vérification depuis le serveur Zabbix :**
```sql
mysql -u zabbix -pzabbix zabbix -e "SELECT h.host, i.name, FROM_UNIXTIME(hi.clock) as datetime, hi.value FROM history hi JOIN items i ON hi.itemid=i.itemid JOIN hosts h ON i.hostid=h.hostid WHERE h.host='MON-CLI-LIN' ORDER BY hi.clock DESC LIMIT 5;"
```

**Résultat :**
```
+-------------+------------------+---------------------+----------+
| host        | name             | datetime            | value    |
+-------------+------------------+---------------------+----------+
| MON-CLI-LIN | CPU user time    | 2026-06-17 14:09:55 | 0.041698 |
| MON-CLI-LIN | CPU system time  | 2026-06-17 14:09:54 | 0.016679 |
| MON-CLI-LIN | CPU steal time   | 2026-06-17 14:09:53 |  0.00834 |
| MON-CLI-LIN | CPU softirq time | 2026-06-17 14:09:52 |        0 |
| MON-CLI-LIN | CPU nice time    | 2026-06-17 14:09:51 |        0 |
+-------------+------------------+---------------------+----------+
```
