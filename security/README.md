# Sécurité et accès extérieurs

[![Traefik](https://img.shields.io/badge/Reverse%20Proxy-Traefik%20v3-24A1C1?logo=traefik&logoColor=white)](#)
[![Keycloak](https://img.shields.io/badge/SSO-Keycloak%20v24-0052CC?logo=keycloak&logoColor=white)](#)
[![Vaultwarden](https://img.shields.io/badge/Password%20Manager-Vaultwarden-175DDC?logo=bitwarden&logoColor=white)](#)
[![PostgreSQL](https://img.shields.io/badge/Database-PostgreSQL-4169E1?logo=postgresql&logoColor=white)](#)

> [!NOTE] **Cette partie est en cours de préparation.**
 Son but est de gérer l'accès sécurisé à mes applications depuis l'extérieur, avec des adresses web propres et une connexion centralisée.

---

## Comment ça fonctionne ?

Quand une requête tente d'accéder à l'une des applications exposées publiquement, la demande passe d'abord par notre Reverse Proxy (Traefik). 

Traefik transmet la vérification d'authentification à OAuth2-Proxy qui interroge ensuite le fournisseur d'identité principal (Keycloak) :
- Si la session est valide, l'accès à l'application est autorisé.
- Si non, l'utilisateur est redirigé vers le portail de connexion unique (SSO).

*Vaultwarden fait exception : exposé directement via Traefik (HTTPS obligatoire), il gère sa propre cryptographie de bout en bout indépendamment de Keycloak.*

---

## Les services prévus

| Service | Port / Accès | Description | Persistance |
| :--- | :--- | :--- | :--- |
| **Traefik** | `80` et `443` | Reverse Proxy gérant le routage et les certificats SSL automatiques (HTTPS). | `/configs/traefik` |
| **Keycloak** | `sso.example.com` | Fournisseur d'identité (IdP) et portail de Single Sign-On (SSO). | Base de données Postgres |
| **Vaultwarden** | `vault.example.com` | Gestionnaire de mots de passe auto-hébergé (compatible Bitwarden). | `/configs/vaultwarden` |
| **Postgres** | *(Interne `5432`)* | Système de gestion de base de données relationnelle (SGBDR) pour Keycloak. | `/configs/postgres_sec/db` |
| **OAuth2-Proxy**| `auth.example.com` | Middleware de filtrage et redirection d'authentification (OIDC). | Fichier `.env` local |

---

## Ajouter la sécurité à une application

À l'avenir, pour protéger une application, il suffira de lui ajouter quelques lignes de configuration qui diront à Traefik de l'associer au système de connexion Keycloak.
