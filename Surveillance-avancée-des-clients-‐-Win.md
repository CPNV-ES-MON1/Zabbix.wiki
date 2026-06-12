# Surveillance avancée des clients - Lin

## Description

Cette page documente la mise en place d'actions à distance sur le client Windows MON-CLI-WIN (Windows Server 2025 Core) via Zabbix. Après avoir récupéré les métriques de base, il s'agit de réaliser des actions automatiques sur le client, comme le redémarrage d'un service.

---

## Prérequis

Le service surveillé est W32Time (Windows Time Service), un service de synchronisation de l'heure disponible sur Windows Server 2025.

**Commandes pour manipuler le service :**

```bash
# Démarrer le service
Start-Service W32Time

# Arrêter le service
Stop-Service W32Time

# Redémarrer le service
Restart-Service W32Time

# Vérifier l'état du service
Get-Service W32Time
```

---

## Scénario (Redémarrage d'un service à distance)

### Given

Le dashboard Zabbix affiche le service W32Time comme up sur MON-CLI-WIN.

**Vérification côté client :**
```bash
Get-Service W32Time
```

**Résultat attendu :**
```
Status   Name               DisplayName
------   ----               -----------
Running  W32Time            Windows Time
```

### When

Le service est arrêté manuellement sur le client :

```bash
Stop-Service W32Time
```

### Then

**Côté serveur :**
Côté serveur :

L'état du service change et passe en "down" dans Zabbix
Le trigger W32Time service is down on MON-CLI-WIN se déclenche
Le serveur exécute automatiquement le script Restart W32Time via l'action configurée
Le dashboard repasse en "up"

**Côté client :**
```bash
Get-Service W32Time
```

**Résultat :**
```
Status   Name               DisplayName
------   ----               -----------
Running  W32Time            Windows Time
```

---

## Critères techniques

### Protocole et ports validés

L'agent Zabbix utilise le protocole TCP sur le port 10050 pour les checks passifs et le port 10051 pour les checks actifs.

**Vérification :**
```bash
netstat -an | findstr 10050
```

**Résultat :**
```
LISTEN 0      4096               *:10050            *:*
```

---

### Logs des transactions client-serveur

Les transactions sont visibles dans les logs de l'agent.

**Visualisation des logs :**
```bash
Get-Content "C:\Program Files\Zabbix Agent 2\zabbix_agent2.log" -Wait -Tail 20
```

**Exemple de transaction montrant le redémarrage automatique de cron :**
```
received passive check request from "10.229.32.236": "service.info[W32Time,state]"
executing direct exporter task for key 'service.info[W32Time,state]'
executed direct exporter task for key 'service.info[[W32Time state]]'
```

---

### Blocage du pare-feu et identification des erreurs

**Blocage depuis le serveur Zabbix :**
```bash
/usr/sbin/ufw deny out to 10.229.33.58 port 10050
```

**Erreur visible dans Zabbix :**
Le bouton ZBX passe en **rouge** dans Monitoring → Hosts avec le message :
```
Linux: Zabbix agent is not available 
```

**Erreur visible dans les logs du serveur :**
```bash
tail -50 /var/log/zabbix/zabbix_server.log
```

**Rétablissement :**
```bash
/usr/sbin/ufw delete deny out to 10.229.33.58 port 10050
```

---

### Service de récupération des métriques arrêté

En arrêtant `zabbix-agent2`, le serveur ne peut plus récupérer les métriques ni exécuter les remote commands.

**Arrêt du service :**
```bash
Stop-Service "Zabbix Agent 2"
Get-Service "Zabbix Agent 2"
```

**Vérification que le port n'écoute plus :**
```bash
netstat -an | findstr 10050
```

**Rétablissement :**
```bash
Start-Service "Zabbix Agent 2"
Get-Service "Zabbix Agent 2"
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
