## Choix du produit

> Issue liée : [#2 – Choix des fonctionnalités](https://github.com/CPNV-ES-MON1/zabbix/issues/2)

Cette section est dédiée à l'analyse du produit choisi pour le projet, selon plusieurs critères définis en amont.

---
### Critères à prendre en compte

#### Qualité de la documentation vs la communauté

Zabbix dispose d'une documentation officielle complète ainsi que d'une communauté active, aussi bien sur des plateformes officielles que sur des forums externes.

- Documentation officielle : [Documentation Zabbix](https://www.zabbix.com/documentation/current/en/manual)
- Forum officiel : [Forum Zabbix](https://www.zabbix.com/forum/)
- Forum externe : [Reddit Zabbix](https://www.reddit.com/search/?q=zabbix&cId=fb931ebc-cab1-4683-b43f-14a4f55d96c7&iId=958cec6d-bf4b-481d-ba42-fc6f60992d32)

- **Surveiller des serveurs, réseaux, services et applications**
  Documentation officielle : [What is Zabbix](https://www.zabbix.com/documentation/current/en/manual/introduction/about) | [Service monitoring](https://www.zabbix.com/documentation/current/en/manual/it_services) | [Network monitoring](https://www.zabbix.com/network_monitoring)

- **Collecter des métriques (CPU, RAM, disque, trafic réseau...)**
[Monitor network traffic](https://www.zabbix.com/documentation/current/en/manual/guides/monitor_traffic) | [Monitor with active checks](https://www.zabbix.com/documentation/current/en/manual/guides/monitor_active)

- **Générer des alertes en cas d'anomalie**
[Triggers](https://www.zabbix.com/documentation/current/en/manual/config/triggers) | Forum officiel : [Anomaly Detection](https://www.zabbix.com/forum/zabbix-troubleshooting-and-problems/461381-anomaly-detection)

- **Visualiser les données via des dashboards**
[Dashboards](https://www.zabbix.com/documentation/current/en/manual/web_interface/frontend_sections/dashboards) | [Dashboard widgets](https://www.zabbix.com/documentation/8.0/en/manual/web_interface/frontend_sections/dashboards/widgets_overview)

- **Avertir les utilisateurs lors d'une panne via une application**
[Pushover](https://www.zabbix.com/integrations/pushover) | [SIGNL4](https://www.zabbix.com/integrations/signl4) | [notify.events](https://github.com/notify-events/zabbix)


#### Mise à jour récente

Zabbix comporte des versions "LTS" qui sortent tous les ans et demi, et qui sont supportés pendant 5 ans. LA version 7.0 LTS est sortie en juin 2024 donc elle reste supportée jusqu'en 2029.
[Zabbix Life cycle](https://www.zabbix.com/life_cycle_and_release_policy)

#### Popularité du produit

Zabbix est assez populaire, surtout dans les outils Open-Source. Dans pratiquement tous les sites recherchés à ce sujet, son nom apparait.
- [OpenObserve](https://openobserve.ai/blog/top-10-open-source-monitoring-tools/)
- [218Labs](https://218labs.ma/les-cinq-meilleurs-outils-de-surveillance-reseau-open-source)
- [Dotcom-Monitor](https://www.dotcom-monitor.com/blog/fr/top-25-des-outils-de-surveillance-des-serveurs/)
- [Reddit](https://www.reddit.com/r/sysadmin/comments/1s6ynoj/opensource_monitoring_for_windows_and_linux/?tl=fr)
- [Reddit r/homelab](https://www.reddit.com/r/homelab/comments/1mtttnc/comment/n9g0w9d/)
- [Geekflare](https://geekflare.com/fr/best-open-source-monitoring-software/)

#### Ergonomie des interfaces graphiques
L'interface graphique native de Zabbix est fonctionnelle et relativement complète : elle propose des tableaux de bord personnalisables, une vue synthétique des alertes, une gestion des hôtes, et des graphiques intégrés. Elle est tout à fait utilisable en production et répond aux besoins courants de supervision.
Cependant, elle peut paraître dense et complexe pour les débutants, notamment en raison du grand nombre de menus, de la terminologie propre à l'outil (items, triggers, templates…), et d'une courbe de prise en main qui demande un peu de temps. Les utilisateurs plus expérimentés apprécient en revanche sa richesse fonctionnelle.
Pour pallier cette complexité visuelle et obtenir des dashboards plus modernes et esthétiques, il est tout à fait possible d'ajouter Grafana comme couche de visualisation par-dessus Zabbix. Grafana se connecte à Zabbix via un plugin dédié, et permet de créer des graphiques bien plus personnalisables et visuellement soignés. Un tutoriel complet sur cette intégration est disponible ici :

[Tuto Zabbix & Grafana](https://mondedie.fr/d/12328-tuto-zabbix-grafana-supervision-et-dashboards)

Un autre avantage de Grafana est la possibilité de créer des alertes directement depuis les graphiques, ce qui est particulièrement pratique pour les débutants qui souhaitent une configuration rapide et intuitive. Grafana propose également une offre cloud gratuite ([Grafana Cloud](https://grafana.com/products/cloud/)), évitant ainsi d'avoir à héberger soi-même l'outil.
Des utilisateurs partagent régulièrement leurs dashboards Zabbix sur Reddit, montrant la variété des rendus possibles, aussi bien avec l'interface native qu'avec Grafana :

[Reddit zabbix](https://www.reddit.com/r/zabbix/comments/13g1c6v/zabbix_dashboard_loving_it/)

---

### Contraintes techniques

#### Self-hosting sur une distribution Linux
Zabbix est une solution de monitoring pouvant être déployée en self-hosting sur une distribution Linux, ce qui signifie que le serveur est installé directement sur une machine interne (ex: Ubuntu Server), sans dépendre d’un service externe.
[Zabbix intall from packages](https://www.zabbix.com/documentation/current/en/manual/installation/install_from_packages)

D’autres solutions existent, comme les outils SaaS (Datadog, New Relic), mais elles impliquent une externalisation des données et une dépendance à un fournisseur.

Zabbix étant conçu principalement pour fonctionner sur Linux, ce choix garantit une meilleure stabilité et une compatibilité complète avec les fonctionnalités du produit.
[Zabbix requirements](https://www.zabbix.com/documentation/current/en/manual/installation/requirements)

#### Licence complète jusqu'à la fin du module
Zabbix est un logiciel open source et gratuit, mais des tarifs s’appliquent si l’on souhaite avoir un suivi, du support technique ou des services supplémentaires.
[Zabbix – Subscriptions](https://www.zabbix.com/fr/subscriptions)

#### Agent pour Windows
Zabbix propose un agent natif pour Windows et pour Linux permettant de superviser les machines Windows.
[Comparaison - Agent 1 et 2](https://www.zabbix.com/documentation/current/en/manual/appendix/agent_comparison),
[Agent 1](https://www.zabbix.com/documentation/current/en/manual/concepts/agent),
[Agent 2](https://www.zabbix.com/documentation/current/en/manual/concepts/agent2),
[Comparaisom - Forum](https://www.reddit.com/r/zabbix/comments/1j08rj7/noob_question_zabbix_agent_and_agent2/?tl=fr)


L’agent peut fonctionner en mode actif ou passif, ce qui permet de s’adapter aux contraintes réseau et de sécurité de l’infrastructure.
[Agents Zabbix](https://www.zabbix.com/documentation/current/en/manual/config/items/itemtypes/zabbix_agent)](https://www.zabbix.com/fr/subscriptions)

#### Agent pour Linux

Zabbix propose un agent natif pour Linux permettant de superviser les serveurs (CPU, mémoire, disque, réseau, processus). Cet agent collecte automatiquement les métriques et les envoie au serveur Zabbix.
[Installation Agents Zabbix](https://www.zabbix.com/download_agents)

Comme pour l'agent de windows, il peut fonctionner en mode actif ou passif, ce qui permet de s’adapter aux contraintes réseau et de sécurité.
[Agents Zabbix](https://www.zabbix.com/documentation/current/en/manual/config/items/itemtypes/zabbix_agent)

[Comparaison Agent](https://www.zabbix.com/documentation/6.0/fr/manual/appendix/agent_comparison)

---

### Fonctionnalités

#### Gestion d'accès au niveau d'un Dashboard

Zabbix propose un tableau de bord conçu pour afficher des résumés de toutes les informations importantes. Il est composé de **widgets** qui peuvent être un résumé, une carte, un graphique, etc. Il est également possible de **grouper certains widgets** provenant de différentes sources.

Zabbix offre aussi la possibilité de créer **plusieurs Dashboards** contenant des informations différentes, permettant ainsi d'adapter la vue selon les besoins ou les équipes. Pour les widgets du Dashboard, il est possible d'en créer des personnalisables et de les implémenter sur Zabbix. Pour cela, il faut créer un répertoire via l'interface Zabbix et de soumettre le fichier en .json 

Documentation officielle : [Dashboard Zabbix](https://www.zabbix.com/documentation/4.0/fr/manual/web_interface/frontend_sections/monitoring/dashboard), [Widgets](https://www.zabbix.com/documentation/6.4/fr/devel/modules/tutorials/widget)

#### Surveillance des métriques de base

Zabbix permet de surveiller initialement les **métriques essentielles** d'une infrastructure notamment le **CPU** (charge et utilisation processeur), la **RAM** (consommation mémoire), le **Network** (trafic entrant et sortant). 

La récolte se base sur deux mécanismes : l'agent Zabbix (installé sur les machines) et l'agent SNMP (intégré nativement sur équipement réseau). L'agent SNMP va exposer les métriques sous forme d'identifiant numérique et Zabbix va interroger chaque équipement via le protocole SNMP (UDP 161) et stockera les valeurs sous forme d'items.

Documentation : [Network Monitoring](https://www.zabbix.com/fr/network_monitoring), [Agent SNMP](https://www.zabbix.com/documentation/4.0/fr/manual/config/items/itemtypes/snmp), [Type Item](https://www.zabbix.com/documentation/current/en/manual/config/items/itemtypes)

#### Capacité d'agir sur des hôtes distants

Dans le contexte de Zabbix, les hôtes représentent les périphériques à manager, comme par exemple des serveurs, des postes de travail, etc... Il est également possible de créer des groupes d'hôtes. Pour créer un hôte, ces informations sont nécessaires : Nom, son IP, le DNS, son port

Documentations : [Configuration d'un hôte](https://www.zabbix.com/documentation/4.0/fr/manual/config/hosts/host), [Hôtes et groupes d'hôtes](https://www.zabbix.com/documentation/4.0/fr/manual/config/hosts), [Guide installation Zabbix sur Linux](https://www.it-connect.fr/zabbix-le-guide-complet-pour-bien-debuter-sa-supervision-linux-windows/), [Configuration des hôtes Zabbix](https://serverspace.io/fr/support/help/creating-and-configuring-zabbix-hosts-and-items/)

#### Publication de messages sur des réseaux sociaux

Zabbix ne supporte pas la possibilité d'envoyer directement des messages (de manière native) via les réseaux sociaux, il peut cependant fonctionner avec des messageries typées "entreprises" (Telegram, Teams, WhatsApp ou Facebook). Pour cela, il faut récupérer des dépôts via une ligne de commande Git.

Documentation : [Envoi d'un message](https://www.zabbix.com/documentation/4.0/fr/manual/config/notifications/action/operation/message), [Notifications sur les événements](https://www.zabbix.com/documentation/4.0/fr/manual/config/notifications), [Monitoring et Solutions d'intégration](https://www.zabbix.com/integrations?cat=notifications_alerting),
 
#### Gestion de tickets

Zabbix propose différents outils, comme Jira ou ServiceNow. Ces solutions offrent notamment : une gestion des incidents/problèmes et la création d'alertes. Comme pour le système d'alerte, il faut récupérer des dépôts via une ligne de commande Git
[Intégration ticketing Jira](https://www.zabbix.com/integrations/jira), [Zabbix & ServiceNow](https://www.zabbix.com/integrations/servicenow), [Monitoring d'environnement conteneurisé](https://www.zabbix.com/container_monitoring)

#### Surveillance d'environnement conteneurisé

Zabbix met à disposition une Template officielle nommée "Docker by Zabbix agent 2", qui permet de surveiller le moteur principal de Docker. Il est aussi possible d'utiliser le moteur Kubernetes.

[Zabbix & Docker](https://www.zabbix.com/integrations/docker), [Kubernetes](https://www.zabbix.com/integrations/kubernetes)