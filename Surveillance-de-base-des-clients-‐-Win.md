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
Get-Content "C:\Program Files\Zabbix Agent 2\zabbix_agent2.log" -Wait |
    Select-String "passive check"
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
```powershell
sudo tcpdump port 10050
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
