# Surveillance de base des clients - Lin

## Description

Cette page documente la mise en place de la surveillance du client Linux **MON-CLI-LIN**  avec **Zabbix Agent 2 version 7.0.26 LTS**.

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

Les métriques sont visibles dans **Monitoring → Hosts → MON-CLI-LIN → Latest data**.

---

### Fréquence de récupération des métriques ≤ 1 min

La fréquence est configurée à **1 minute** dans le fichier de configuration :

```bash
tail -f /var/log/zabbix/zabbix_agent2.log | grep "passive check"
```
---

## Scénario (mise en charge de la ram)

### Given
Le dashboard Zabbix affiche MON-CLI-LIN avec une consommation RAM normale. L'utilitaire `stress` est disponible sur le client :

```bash
which stress
stress --version
```

### When
La phase de stress débute :

```bash
stress --vm 1 --vm-bytes 500M --timeout 60s
```

### Then
Pour voir l'évolution en temps réel :
**Monitoring → Hosts → MON-CLI-LIN → Graphs 

---

## Critères techniques

### Protocole et ports validés

L'agent Zabbix utilise le protocole **TCP sur le port 10050**.

**Vérification que le port écoute :**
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

