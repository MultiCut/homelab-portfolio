# Sauvegardes

[![Kopia](https://img.shields.io/badge/Backup-Kopia-00A86B?logo=backblaze&logoColor=white)](#)
[![Docker](https://img.shields.io/badge/Container-Docker-2496ED?logo=docker&logoColor=white)](#)

Ce dossier gère la sauvegarde sécurisée de toutes les configurations du serveur vers le cloud.

---

## Les services installés

| Service | Port | Description | Dossier de configuration |
| :--- | :--- | :--- | :--- |
| **Kopia** | `51515` | Outil de sauvegarde incrémentale, dédupliquée et chiffrée. | `/configs/kopia` |

---

## Le fonctionnement des sauvegardes

J'utilise un outil appelé **Kopia** pour gérer mes sauvegardes. Ses principaux avantages techniques sont :
- **Incrémentiel & Dédupliqué** : Il n'envoie que les nouveaux blocs de données (chunks) modifiés, ce qui économise de l'espace de stockage et de la bande passante.
- **Chiffrement local** : Toutes mes données sont chiffrées localement (AES-256) sur mon serveur avant même d'être envoyées sur internet.
- **Restauration granulaire** : Il permet de naviguer dans les snapshots pour retrouver et restaurer un fichier ou un dossier précis.

---

## Ce qui est sauvegardé

L'idée est de ne sauvegarder que l'essentiel :
- **Ce que je garde précieusement** : Toutes les configurations des applications et les fichiers qui décrivent l'architecture de mon serveur.
- **Ce que j'ignore volontairement** : Les images (comme les affiches de films), les fichiers temporaires, ou tout ce qui peut être retéléchargé automatiquement. Cela évite d'encombrer le stockage cloud et réduire les coûts.

Pour plus de sécurité, l'outil de sauvegarde n'a qu'un droit de "lecture" sur mes données importantes. Il ne peut rien effacer par erreur.

---

## En cas de gros problème

Si mon serveur tombe complètement en panne, voici le plan pour tout réparer rapidement :
1. J'installe un système vierge sur l'ordinateur.
2. Je télécharge ce dépôt (qui contient les plans de mon serveur).
3. J'allume uniquement l'outil de sauvegarde (Kopia).
4. Je me connecte au cloud et je restaure tous mes fichiers de configuration.
5. Je relance le reste du serveur, et tout redémarre exactement comme avant !
