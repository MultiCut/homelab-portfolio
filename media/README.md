# Divertissement (Média)

[![Jellyfin](https://img.shields.io/badge/Media%20Server-Jellyfin-00A4E4?logo=jellyfin&logoColor=white)](#)
[![ProtonVPN](https://img.shields.io/badge/VPN-ProtonVPN%20(Gluetun)-6D4AFF?logo=protonvpn&logoColor=white)](#)
[![Arr Ecosystem](https://img.shields.io/badge/Arr-Sonarr%20%2F%20Radarr%20%2F%20Prowlarr-informational)](#)

Ce dossier contient toutes les applications liées aux films, séries, musiques et livres, ainsi que les outils pour les télécharger automatiquement et de manière sécurisée.

---

## Un réseau protégé par VPN

Pour garantir ma vie privée, l'outil de téléchargement (qBittorrent) est forcé de passer par un VPN (ProtonVPN via Gluetun). Si le VPN se coupe, la connexion internet de l'outil de téléchargement est immédiatement bloquée. Cela empêche toute fuite d'information.

---

## Les services installés

| Service         | Port        | Description                                                      | Spécificités / Accès                                              |
| :-------------- | :---------- | :--------------------------------------------------------------- | :---------------------------------------------------------------- |
| **Jellyfin**    | `8096`      | Media Server pour le streaming de contenus vidéo (VOD).          | Accès au processeur graphique (GPU) pour le transcodage matériel. |
| **Navidrome**   | `4533`      | Serveur de streaming musical auto-hébergé léger.                 | Accès en lecture seule au NAS.                                    |
| **Jellyseerr**  | `5055`      | Portail de requêtes de médias interconnecté aux autres services. |                                                                   |
| **Kavita**      | `5000`      | Serveur de lecture dédié aux Ebooks et Mangas.                   | Accès en lecture seule au NAS. En test de comparaison avec Stump. |
| **Stump**       | `10801`     | Serveur de lecture dédié aux Comics et Mangas.                   | Accès complet au NAS. En test de comparaison avec Kavita.         |
| **Prowlarr**    | `9696`      | Gestionnaire d'indexeurs (agrégateur de sources torrents).       | Gère les sources pour les outils Arr.                             |
| **Radarr**      | `7878`      | Gestionnaire automatisé pour la recherche de films.              | Accès complet au NAS.                                             |
| **Sonarr**      | `8989`      | Gestionnaire automatisé pour la recherche de séries.             | Accès complet au NAS.                                             |
| **Lidarr**      | `8686`      | Gestionnaire automatisé pour la recherche de musiques.           | Accès complet au NAS.                                             |
| **Bazarr**      | `6767`      | Gestionnaire automatisé pour la recherche de sous-titres.        | Accès complet au NAS.                                             |
| **Gluetun**     | `8080`      | Client VPN (ProtonVPN) agissant comme routeur sécurisé.          | Intègre un Kill-Switch réseau pour bloquer les fuites d'IP.       |
| **qBittorrent** | *(via VPN)* | Client de téléchargement BitTorrent.                             | Routé obligatoirement via Gluetun.                                |

---

## Fonctionnement des accès et des données

Pour que tout fonctionne bien ensemble, les applications ont des droits bien précis :
- La plupart des applications peuvent lire et écrire sur le NAS (où sont stockés les fichiers) pour pouvoir organiser la bibliothèque.
- Les applications de lecture (comme Jellyfin ou Navidrome) n'ont qu'un droit de lecture (`Read-Only`). Elles ne peuvent pas altérer les fichiers.
- Jellyfin possède une directive spéciale pour accéder au périphérique graphique (`/dev/dri`) afin d'accélérer la lecture vidéo (transcodage matériel).
