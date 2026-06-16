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

L'agent Zabbix utilise le protocole **TCP sur le port 10050** pour les checks passifs.

**Vérification :**
```bash
ss -tlnp | grep 10050
```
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

Les transactions sont visibles dans les logs de l'agent avec DebugLevel=4.

**Visualisation des logs :**
```bash
tail -f /var/log/zabbix/zabbix_agent2.log | grep "passive check\|system.run"
```

**Exemple de transaction montrant le redémarrage automatique de cron :**
```
received passive check request from "10.229.32.236": "system.run[systemctl is-active cron]"
[SystemRun] Executing command:'systemctl is-active cron'
[SystemRun] command:'systemctl is-active cron' length:6 output:'active'
```

---

### Blocage du pare-feu et identification des erreurs

**Blocage depuis le serveur Zabbix :**
```bash
/usr/sbin/ufw enable
/usr/sbin/ufw deny 10050/tcp
```

**Erreur visible dans Zabbix :**
Le bouton ZBX passe en **rouge** dans Monitoring → Hosts avec le message :
```
Linux: Zabbix agent is not available (for 3m)
```

**Erreur visible dans les logs du serveur :**
```bash
tail -50 /var/log/zabbix/zabbix_server.log
```

**Rétablissement :**
```bash
/usr/sbin/ufw delete deny 10050/tcp
```

---

### Service de récupération des métriques arrêté

En arrêtant `zabbix-agent2`, le serveur ne peut plus récupérer les métriques ni exécuter les remote commands.

**Arrêt du service :**
```bash
systemctl stop zabbix-agent2
systemctl status zabbix-agent2
```

**Vérification que le port n'écoute plus :**
```bash
ss -tlnp | grep 10050
```

**Rétablissement :**
```bash
systemctl start zabbix-agent2
systemctl status zabbix-agent2
```

---

### Persistance des données

Les métriques et l'historique des triggers sont stockés dans la base de données **MySQL** du serveur Zabbix.

**Vérification depuis le serveur Zabbix :**
```sql
mysql -u zabbix -p zabbix -e 'SELECT itemid, FROM_UNIXTIME(clock) as datetime, value FROM history ORDER BY clock DESC LIMIT 5;'
```

**Résultat :**
```
+--------+---------------------+---------------------+
| itemid | datetime            | value               |
+--------+---------------------+---------------------+
|  50794 | 2026-06-12 09:23:34 |            0.116959 |
|  50793 | 2026-06-12 09:23:33 |                   0 |
|  23253 | 2026-06-12 09:23:33 | 0.28706518068220194 |
|  51033 | 2026-06-12 09:23:33 |           99.510908 |
|  51037 | 2026-06-12 09:23:33 |  0.4890919999999994 |
+--------+---------------------+---------------------+
```
