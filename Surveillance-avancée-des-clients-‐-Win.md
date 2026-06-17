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

L'agent Zabbix utilise le protocole **TCP sur le port 10050**.

**Vérification que le port écoute :**
```powershell
netstat -an | findstr 10050
```
```powershell
while ($true) {
    Clear-Host
    Get-NetTCPConnection | Where-Object {$_.LocalPort -eq 10050 -or $_.RemotePort -eq 10050}
    Start-Sleep -Seconds 1
}
```

**Résultat :**
```
 TCP    10.229.33.58:10050     10.229.32.236:58940    TIME_WAIT
 TCP    [::]:10050             [::]:0                 LISTENING
```
```
 ::                                  10050     ::                                  0          Listen
10.229.33.58                        10050     10.229.32.236                       48312      TimeWait
10.229.33.58                        10050     10.229.32.236                       52346      TimeWait
10.229.33.58                        10050     10.229.32.236                       34792      TimeWait
```
---

### Logs des transactions client-serveur

Les transactions entre MON-CLI-WIN et le serveur 10.229.32.236 sont visibles dans les logs.

**Visualisation des logs en temps réel :**
```powershell
Get-Content "C:\Program Files\Zabbix Agent 2\zabbix_agent2.log" -Wait -Tail 20
```

---

### Blocage du pare-feu et identification des erreurs

En bloquant le port 10050 via le pare-feu Windows, le serveur ne peut plus contacter l'agent.

**Blocage du port :**
```
sudo iptables -A OUTPUT -d 10.0.1.11 -p tcp --dport 10050 -j DROP
```

**Erreur visible dans Zabbix :**
Le bouton ZBX passe en **rouge** dans Monitoring → Hosts avec le message :
```
tail -50 /var/log/zabbix/zabbix_server.log
```

**Rétablissement de la connexion :**
```powershell
sudo iptables -D OUTPUT -d 10.0.1.11 -p tcp --dport 10050 -j DROP
```

---

### Service de récupération des métriques arrêté

En arrêtant le service `Zabbix Agent 2`, le serveur ne peut plus récupérer les métriques.

**Arrêt du service :**
```powershell
Stop-Service "Zabbix Agent 2"
Get-Service "Zabbix Agent 2"
```

**Vérification que le port n'écoute plus :**
```powershell
netstat -an | findstr 10050
```

Le bouton ZBX passe en rouge dans Zabbix. Pour rétablir :

```powershell
Start-Service "Zabbix Agent 2"
Get-Service "Zabbix Agent 2"
```

---

### Persistance des données

Les métriques collectées sont stockées dans la base de données **MySQL** du serveur Zabbix dans la table `history`.

**Vérification depuis le serveur Zabbix :**
```sql
mysql -u zabbix -pzabbix zabbix -e "SELECT h.host, i.name, FROM_UNIXTIME(hi.clock) as datetime, hi.value FROM history hi JOIN items i ON hi.itemid=i.itemid JOIN hosts h ON i.hostid=h.hostid WHERE h.host='MON-CLI-WIN' ORDER BY hi.clock DESC LIMIT 5;"
```

**Résultat :**
```
+-------------+-------------------------------------+---------------------+-------------------+
| host        | name                                | datetime            | value             |
+-------------+-------------------------------------+---------------------+-------------------+
| MON-CLI-WIN | Memory utilization                  | 2026-06-17 12:04:46 | 60.58806354761338 |
| MON-CLI-WIN | FS [Windows(C:)]: Space: Used, in % | 2026-06-17 12:04:43 | 54.10763479848042 |
| MON-CLI-WIN | 0 C:: Disk write rate               | 2026-06-17 12:04:34 |          1.733208 |
| MON-CLI-WIN | CPU utilization                     | 2026-06-17 12:04:34 |          1.526583 |
| MON-CLI-WIN | 0 C:: Disk read rate                | 2026-06-17 12:04:33 |                 0 |
+-------------+-------------------------------------+---------------------+-------------------+
```