# Alertes et notifications Slack

## Prérequis
* Workspace Slack créer via [Slack](https://slack.com)
* Canal "x nom" crée dans le Workspace
* Application Slack "Zabbix" créée via [API Slack](https://api.slack.com/apps)
* Zabbix 7.0 installé et fonctionnel

## Critères techniques

- [ ] Les annoncent publiées sur le réseau social sont adaptées au public cible (pas d'ip, ni de nom de la machine, ni détails techniques, par contre on y apprend les impacts d'un point de vue "end-users")

- [ ] Le protocole ainsi que les ports utilisés sont validés (lien avec le dessin architecture).

- [ ] Les logs mentionnant les transactions entre client et serveur données sont identifiés.
- [ ] En bloquant le pare-feu, on identifie l'erreur à l'aide des logs (côté client et ou serveur).
- [ ] Le service spécifique de récupération des métriques est identifiés et arrêtés pour validation.
- [ ] La persistance de données est comprise et démontrée (quelle table sql ou autre)