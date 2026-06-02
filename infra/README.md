# Infrastructure

[![Supervision](https://img.shields.io/badge/Supervision-Prometheus%20%2F%20Grafana-F46424?logo=grafana&logoColor=white)](#)
[![Portal](https://img.shields.io/badge/Portal-Homarr-000000)](#)
[![Docker network](https://img.shields.io/badge/Docker%20Network-infra__net-blue)](#)

Ce dossier gère l'administration du serveur, les portails d'accès, la surveillance et la maintenance automatique.

---

## Le réseau

Toutes les applications de ce dossier communiquent entre elles via un réseau privé et sécurisé dédié. 

---

## Les services installés

Voici les différents outils qui tournent en arrière-plan pour gérer le serveur :

| Service | Port | Description | Dossier de configuration |
| :--- | :--- | :--- | :--- |
| **Homarr** | `7575` | Dashboard centralisé servant de portail d'accès aux autres services. | `/configs/homarr` |
| **Grafana** | `3030` | Plateforme de visualisation des métriques (Supervision/Monitoring). | `/configs/grafana` |
| **Prometheus** | `9090` | Base de données temporelle (TSDB) gérant la collecte des métriques. | `/configs/prometheus` |
| **Dashdot** | `3002` | Dashboard de monitoring système simplifié fonctionnant en temps réel. | *(Aucune configuration requise)* |
| **cAdvisor** | `8081` | Agent d'extraction de métriques pour les conteneurs Docker. | *(Accès système privilégié)* |
| **Node Exporter** | *(Réseau hôte)* | Agent d'extraction de métriques matérielles (Hardware et OS). | *(Accès système privilégié)* |
| **Flaresolverr** | `8191` | Proxy permettant le contournement des protections anti-bot (Cloudflare). | `/configs/flaresolverr` |
| **Watchtower** | *(Aucun)* | Agent d'automatisation pour la mise à jour des images Docker. | *(Automatique à 4h00)* |

---

## Surveillance détaillée

Pour accéder aux graphiques de santé (Grafana) :
- Adresse : http://<IP_ADDRESS>:3030

Si jamais je dois tout réinstaller, les tableaux de bord sont automatiquement sauvegardés et rechargés au démarrage, pour ne jamais perdre mes réglages.

De plus, la configuration SMTP est active sur Grafana (serveur Gmail). Les alertes sont envoyées par email en cas d'anomalie critique sur les services.

### Configuration de Prometheus (Scrape Configs)

Prometheus, Node Exporter et cAdvisor ont des comportements réseaux différents. Voici comment Prometheus doit être configuré (dans le fichier `/home/user/configs/prometheus/config/prometheus.yml`) pour qu'il puisse communiquer avec ces agents :

- **Prometheus** : Il s'interroge lui-même sur `localhost:9090` puisqu'il se trouve dans le même conteneur.
- **Node Exporter** : Afin d'avoir accès aux métriques réelles du serveur, il tourne en `network_mode: host`. Il n'est donc **pas** sur le réseau Docker `infra_net`. Pour le joindre, Prometheus doit utiliser l'IP de la passerelle du sous-réseau Docker de l'hôte, c'est-à-dire `<Gateway infra_net>:9100`.
- **cAdvisor** : Ce service se trouve dans le même réseau Docker (`infra_net`) que Prometheus. On peut donc l'interroger directement via son nom de conteneur et son port interne : `cadvisor:8080`.

**Configuration requise (`prometheus.yml`) :**

```yaml
global:
  scrape_interval: 15s # Fréquence de récupération des données

scrape_configs:
  # 1. Prometheus se monitore lui-même
  - job_name: 'prometheus'
    static_configs:
      - targets: ['localhost:9090']

  # 2. Les métriques du serveur Dell (via Node Exporter)
  - job_name: 'node-exporter'
    static_configs:
      - targets: ['<Gateway infra_net>:9100'] 

  # 3. Les métriques des conteneurs Docker (via cAdvisor)
  - job_name: 'cadvisor'
    static_configs:
      - targets: ['cadvisor:8080']
```
