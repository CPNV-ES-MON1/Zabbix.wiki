# Surveillance de base des clients - Lin

## Description

Cette page documente la mise en place de la surveillance du client Linux **MON-CLI-LIN** (Debian 13) avec **Zabbix Agent 2 version 7.0.26 LTS**.

L'agent Zabbix est installé sur le client et communique avec le serveur Zabbix via le protocole TCP sur le port **10050** (mode passif). Le serveur interroge le client toutes les minutes pour récupérer les métriques (CPU, RAM, disques).

---

## Critères d'acceptation pour le serveur de monitoring

### Inventaire des noeuds surveillés

En listant les hosts dans Zabbix (**Monitoring → Hosts**), on voit bien le serveur ainsi que les deux clients :

| Hostname | IP | Template |
|---|---|---|
| Zabbix server | 127.0.0.1 | Linux by Zabbix agent |
| MON-CLI-LIN | 10.229.32.202 | Linux by Zabbix agent |
| MON-CLI-WIN | 10.229.33.58 | Windows by Zabbix agent |

---

### CPU, RAM et état des disques affichés

Les métriques sont visibles dans **Monitoring → Hosts → MON-CLI-LIN → Latest data**.

Pour vérifier que l'agent collecte bien ces métriques, on peut regarder les logs :

```bash
tail -20 /var/log/zabbix/zabbix_agent2.log
```

On voit les requêtes passives du serveur pour les métriques CPU, RAM et disques :

```
received passive check request: "vm.memory.size[available]"
received passive check request: "system.cpu.util[,idle]"
received passive check request: "vfs.fs.get"
```

---

### Fréquence de récupération des métriques ≤ 1 min

La fréquence est configurée à **1 minute** dans le fichier de configuration :

```bash
grep "UpdateInterval\|RefreshActiveChecks" /etc/zabbix/zabbix_agent2.conf
```

Les items dans Zabbix sont configurés avec `Update interval: 1m`.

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
- La RAM disponible chute visiblement sur le graphique Zabbix
- Le dashboard s'adapte en temps réel (mise à jour chaque minute)
- Après 60 secondes, la RAM remonte à sa valeur normale

Pour voir l'évolution en temps réel :
**Monitoring → Hosts → MON-CLI-LIN → Graphs → Available memory**

---

## Critères techniques

### Protocole et ports validés

L'agent Zabbix utilise le protocole **TCP sur le port 10050**.

**Vérification que le port écoute :**
```bash
ss -tlnp | grep 10050
```

**Résultat :**
```
LISTEN 0 4096 *:10050 *:* users:(("zabbix_agent2",pid=18225,fd=8))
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
tail -f /var/log/zabbix/zabbix_agent2.log
```

**Exemple de transactions visibles :**
```
[101] In refreshActiveChecks() from 10.229.32.236:10051
[101] End of refreshActiveChecks() from 10.229.32.236:10051
[101] In sendHeartbeatMsg() from 10.229.32.236:10051
received passive check request from "10.229.32.236"
executing direct exporter task for key 'system.cpu.util[,idle]'
executed direct exporter task for key 'system.cpu.util[[idle]]'
```

---

### Blocage du pare-feu et identification des erreurs

En bloquant le port 10050 via ufw, le serveur ne peut plus contacter l'agent.

**Blocage du port :**
```bash
/usr/sbin/ufw enable
/usr/sbin/ufw deny 10050/tcp
```

**Erreur visible dans Zabbix :**
Le bouton ZBX passe en **rouge** dans Monitoring → Hosts avec le message :
```
Linux: Zabbix agent is not available (for 3m)
```

**Rétablissement de la connexion :**
```bash
/usr/sbin/ufw delete deny 10050/tcp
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
+--------+------------+--------------------+
```

Les données sont stockées avec :
- **itemid** : identifiant de la métrique
- **clock** : timestamp Unix de la mesure
- **value** : valeur de la métrique collectée
