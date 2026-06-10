# Surveillance de base des clients - Win

## Description

Cette page documente la mise en place de la surveillance du client Windows **MON-CLI-WIN** (Windows Server 2025 Core) avec **Zabbix Agent 2 version 7.0.26 LTS**.

L'agent Zabbix est installé sur le client et communique avec le serveur Zabbix via le protocole TCP sur le port **10050** (mode passif). Le serveur interroge le client toutes les minutes pour récupérer les métriques (CPU, RAM, disques).

---

## Critères d'acceptation pour le serveur de monitoring

### Inventaire des noeuds surveillés

En listant les hosts dans Zabbix (**Monitoring → Hosts**), on voit bien le serveur ainsi que les deux clients :

| Hostname | IP |
|---|---|
| Zabbix server | 127.0.0.1 |
| MON-CLI-LIN | 10.229.32.202 |
| MON-CLI-WIN | 10.229.33.58 |

---

### CPU, RAM et état des disques affichés

Les métriques sont visibles dans **Monitoring → Hosts → MON-CLI-WIN → Latest data**.

---

### Fréquence de récupération des métriques ≤ 1 min

La fréquence est configurée à **1 minute**. Pour le vérifier depuis le client Windows :

```powershell
Get-Content "C:\Program Files\Zabbix Agent 2\zabbix_agent2.log" | Select-String "passive check" | Select-Object -Last 20
```

---

## Scénario (mise en charge de la ram)

### Given

Le dashboard Zabbix affiche MON-CLI-WIN avec une consommation RAM normale. On vérifie depuis le client :

```powershell
Get-WmiObject Win32_OperatingSystem | Select-Object FreePhysicalMemory, TotalVisibleMemorySize
```

### When

La phase de stress débute via PowerShell :

```powershell
$mem = [System.Runtime.InteropServices.Marshal]::AllocHGlobal(500MB)
Start-Sleep -Seconds 60
[System.Runtime.InteropServices.Marshal]::FreeHGlobal($mem)
```

### Then

Pour voir l'évolution en temps réel :
**Monitoring → Hosts → MON-CLI-WIN → Graphs → Memory usage**

---

## Critères techniques

### Protocole et ports validés

L'agent Zabbix utilise le protocole **TCP sur le port 10050**.

**Vérification que le port écoute :**
```powershell
netstat -an | findstr 10050
```

**Résultat :**
```
 TCP    10.229.33.58:10050     10.229.32.236:58940    TIME_WAIT
 TCP    [::]:10050             [::]:0                 LISTENING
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
/usr/sbin/ufw deny out to 10.229.33.58 port 10050
```

**Erreur visible dans Zabbix :**
Le bouton ZBX passe en **rouge** dans Monitoring → Hosts avec le message :
```
Windows: Zabbix agent is not available 

**Erreur visible dans le serveur :**
tail -50 /var/log/zabbix/zabbix_server.log
```

**Rétablissement de la connexion :**
```powershell
/usr/sbin/ufw delete deny out to 10.229.33.58 port 10050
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
mysql -u zabbix -p zabbix -e "SELECT itemid, clock, value FROM history LIMIT 5;"
```

**Résultat :**
```
+--------+------------+--------------------+
| itemid | clock      | value              |
+--------+------------+--------------------+
|  10073 | 1779358253 |  1.098721007844379 |
|  10073 | 1779358313 | 1.2651660969759626 |
|  10073 | 1779358373 | 1.2867387021829084 |
|  10073 | 1779358433 | 1.2651814260358114 |
|  10073 | 1779358493 | 1.2651378582013362 |
+--------+------------+--------------------+
```
