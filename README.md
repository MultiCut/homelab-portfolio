# Projet Homelab Dell

[![OS](https://img.shields.io/badge/OS-Ubuntu%2024.04%20LTS-orange?logo=ubuntu&logoColor=white)](#)
[![GitOps](https://img.shields.io/badge/GitOps-Dockhand-blue?logo=git&logoColor=white)](#)
[![Docker](https://img.shields.io/badge/Engine-Docker%20Compose-2496ED?logo=docker&logoColor=white)](#)

Bienvenue sur le dépôt de mon homelab. Ce projet contient toute la configuration qui permet de faire tourner mes services sur un mini PC avec le stockage de masse sur un NAS. 

L'idée principale est simple : toutes les modifications se font ici, sur ce dépôt, et le serveur se met à jour automatiquement.

---

## Comment ça marche ?

Sur mon serveur, Dockhand surveille ce dépôt en permanence. Dès que j'ajoute ou modifie un fichier ici, il le détecte et applique les changements sur le serveur automatiquement. 

Cela m'évite de me connecter manuellement sur le serveur pour faire des modifications et me garantit que ce qui est écrit ici correspond exactement à ce qui fonctionne en vrai.

---

## Le matériel et l'infrastructure

L'infrastructure physique repose sur un Mini PC performant et silencieux. 

| Composant / Rôle      | Détails Techniques                                         | Point de Montage / Adresse                                       |
| :-------------------- | :--------------------------------------------------------- | :--------------------------------------------------------------- |
| **Serveur Host**      | Hôte physique sous **Ubuntu 24.04 LTS**                    | IP : 192.168.X.X<br>IP Tailscale : `100.X.X.X`                   |
| **Stockage Local**    | NVMe rapide pour l'OS et les configurations des conteneurs | `/home/user/configs`                                             |
| **Stockage de Masse** | NAS distant (8 To, RAID 1) monté en NFS                    | IP : 192.168.X.X<br>IP Tailscale : `100.X.X.X` (`/mnt/nas/data`) |
| **Reverse Proxy**     | NAS Reverse Proxy gérant l'accès externe                   | Services critiques accessibles via Tailscale uniquement          |

---

## Organisation du projet

Le projet est découpé en plusieurs dossiers, chacun gérant une partie spécifique du serveur :

- **[infra](./infra/README.md)** : Les outils pour gérer le serveur, surveiller son état de santé et automatiser les mises à jour.
- **[media](./media/README.md)** : Tout ce qui concerne les média de divertissement avec des outils pour télécharger et organiser les fichiers.
- **[backups](./backups/README.md)** : Le système de sauvegarde qui chiffre et envoie les données importantes sur un cloud pour ne rien perdre.
- **[security](./security/README.md)** : La gestion des accès et de la sécurité.

---

## Sécurité et sauvegardes

- **Sécurité** : Par précaution, aucune application n'a les droits d'administrateur complets sur le serveur. Tout fonctionne avec des permissions limitées pour éviter les problèmes.
- **Sauvegardes** : Toutes les configurations importantes sont regroupées dans un dossier spécifique, qui est régulièrement sauvegardé sur le cloud de manière sécurisée.

---

## To-Do List

### 1. Préparation de la migration (Phase actuelle)
- [x] Finaliser la migration de la configuration de **Dockhand** sur GitHub.
- [x] Configurer et peaufiner la supervision globale (**Grafana / Prometheus & Homarr**).
- [x] Valider l'archivage avec **Kopia** (Données transmises au cloud S3, restauration à valider).

### 2. Refonte de l'infrastructure (Hardware & OS) - Approche DevOps
- [ ] **Phase de Test Locale (Nested Virtualization / Bac à sable complet)** :
  - Installation de **Proxmox VE** dans une Machine Virtuelle sur le PC personnel pour répliquer exactement l'environnement cible.
  - Réimporter les configurations à partir des sauvegardes Kopia sur la VM locale pour valider la restauration.
  - Test de la chaîne complète **IaC** : Provisionnement de la VM CentOS Stream via **Terraform** sur le Proxmox local, puis configuration de l'OS et déploiement via **Ansible**.
- [ ] **Reset physique** complet du mini PC.
- [ ] **Installation de Proxmox VE** (hyperviseur bare-metal de Type 1) pour isoler les environnements.
- [ ] **Infrastructure as Code (IaC)** :
  - Provisionnement automatisé d'une VM de production **CentOS Stream** sur Proxmox via **Terraform**.
  - Configuration de l'OS (Pare-feu firewalld, SELinux, Docker) via **Ansible**.

### 3. Restauration & Sécurisation (Post-migration)
- [ ] **Restauration** : Réimporter les configurations applicatives à partir des sauvegardes Kopia.
- [ ] **Chiffrement des variables d'environnement** : Migrer tous les .env en .env crypté (via SOPS/Age).

### 4. Nouvelles implémentations
- [ ] **Migration Reverse Proxy** : Migration du reverse proxy sur le serveur host.
- [ ] **SSO keycloak / Authentik** : Mettre en place un portail centralisé avec authentification multifacteur (2FA) pour tous les services (Jellyfin, *Arr, Grafana, etc.) dès que le reverse proxy sera migré localement.
