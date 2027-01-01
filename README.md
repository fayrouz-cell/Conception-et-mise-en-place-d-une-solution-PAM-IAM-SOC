
# Conception et mise en place d'une solution PAM / IAM / SOC

![IAM](https://img.shields.io/badge/IAM-Keycloak-blue)
![PAM](https://img.shields.io/badge/PAM-Teleport-purple)
![Firewall](https://img.shields.io/badge/Firewall-FortiGate-red)
![SIEM](https://img.shields.io/badge/SIEM-Wazuh-informational)
![Docker](https://img.shields.io/badge/Conteneurs-Docker-2496ED)

Plateforme de sécurité intégrée couvrant la gestion des identités, le contrôle des accès privilégiés, la protection réseau et la supervision des événements.

Projet académique, TEK-UP, année universitaire 2026–2027.

---

## Sommaire

1. [Contexte](#1-contexte)
2. [Problématique et risques](#2-problématique-et-risques)
3. [Architecture](#3-architecture)
4. [Stack technique](#4-stack-technique)
5. [Gestion des identités (Keycloak)](#5-gestion-des-identités-keycloak)
6. [Gestion des accès privilégiés (Teleport)](#6-gestion-des-accès-privilégiés-teleport)
7. [Serveurs conteneurisés (Docker)](#7-serveurs-conteneurisés-docker)
8. [Sécurité réseau (FortiGate)](#8-sécurité-réseau-fortigate)
9. [Supervision (Wazuh)](#9-supervision-wazuh)
10. [Ordre de déploiement](#10-ordre-de-déploiement)
11. [Tests et validation](#11-tests-et-validation)
12. [Limites et perspectives](#12-limites-et-perspectives)
13. [Compétences mobilisées](#13-compétences-mobilisées)
14. [Références](#14-références)

---

## 1. Contexte

La multiplication des services et des comptes à privilèges complique la protection des infrastructures. Ce projet réunit trois domaines complémentaires :

- **IAM** (Identity and Access Management) : qui est l'utilisateur ?
- **PAM** (Privileged Access Management) : à quelles ressources sensibles peut-il accéder, et qu'y fait-il ?
- **SOC / SIEM** : que se passe-t-il dans l'infrastructure, et qu'est-ce qui est suspect ?

## 2. Problématique et risques

> Comment mettre en place une solution intégrée permettant de renforcer la gestion des identités et des accès, de sécuriser les accès privilégiés, de protéger le réseau et d'améliorer la supervision des événements de sécurité ?

| Risque | Niveau | Réponse apportée |
|---|---|---|
| Compromission de comptes | Élevé | MFA TOTP et SSO |
| Élévation de privilèges | Critique | RBAC et moindre privilège |
| Accès non autorisé aux serveurs | Élevé | Teleport, comptes système dédiés |
| Attaques réseau | Élevé | Pare-feu et IPS |
| Sites Web malveillants ou non autorisés | Élevé | Filtrage par liste d'URL |
| Détection tardive des incidents | Élevé | Centralisation dans Wazuh |
| Manque de traçabilité | Moyen | Audit et enregistrement des sessions |

## 3. Architecture

La solution applique le principe de **défense en profondeur** : si une couche est contournée, les autres continuent de protéger l'infrastructure.

![Architecture globale PAM IAM SOC](architecture-pam-iam-soc.png)

```mermaid
flowchart TB
    U[Bob, Alice, Ahmed, Auditeur] --> T
    subgraph Identite_et_acces
        K[Keycloak<br/>IdP, MFA, groupes]
        T[Teleport Cloud<br/>RBAC, audit]
    end
    T <-->|OIDC via Tailscale Funnel| K
    subgraph Hote_Ubuntu_pam_linux_02
        W1[pam-web-01]
        F1[pam-ftp-01]
        D1[pam-db-01]
    end
    T --> W1
    T --> F1
    T --> D1
    FG[FortiGate<br/>Web Filter, IPS]
    Hote_Ubuntu_pam_linux_02 <--> FG
    FG <--> Internet
    Kali[Kali Linux<br/>tests] --> FG
    T -->|Event Handler| FD[Fluentd]
    FD --> WZ[Wazuh]
    FG -->|Syslog UDP 514| WZ
```

### Plan d'adressage du laboratoire

| Élément | Adresse | Zone |
|---|---|---|
| VM Ubuntu `pam-linux-02` | 192.168.119.10 | LAN |
| FortiGate, interface LAN (`port2`) | 192.168.119.2 | LAN |
| Serveur Wazuh | 192.168.119.129 | LAN |
| Kali Linux | 192.168.187.141 | WAN (`port1`) |

## 4. Stack technique

| Composant | Domaine | Rôle |
|---|---|---|
| Keycloak | IAM | Utilisateurs, groupes, SSO, MFA |
| Teleport Cloud | PAM | Accès SSH, RBAC, audit des sessions |
| Agent Teleport | PAM | Enregistrement des serveurs auprès du cluster |
| Tailscale Funnel | Réseau | Exposition HTTPS de Keycloak |
| FortiGate | Sécurité réseau | Politiques, filtrage Web, IPS |
| Teleport Event Handler | Journalisation | Export des événements d'audit |
| Fluentd | Journalisation | Réception et stockage des événements |
| Wazuh | SIEM | Analyse, règles, alertes |
| Docker, Ubuntu 24.04 | Infrastructure | Hébergement des services |
| Apache, vsftpd, MariaDB | Services | Serveurs cibles |
| Kali Linux | Tests | Simulation d'attaque |

Le projet associe des outils open source à des produits ou services commerciaux (FortiGate, Teleport Cloud, Tailscale).

## 5. Gestion des identités (Keycloak)

Realm utilisé : `PAM-LAB`.

| Groupe | Utilisateur |
|---|---|
| `Linux-Admins` | Bob |
| `Security-Admins` | Alice |
| `Windows-Admins` | Ahmed |
| `Auditors` | Auditor |

Configuration réalisée :

- **MFA TOTP** : code temporaire généré par Google Authenticator.
- **Client OIDC** `teleport`, de type confidentiel, avec une URL de redirection autorisée.
- **Mapper `Group Membership`** : ajoute la revendication `groups` aux jetons. Teleport s'en sert pour attribuer les rôles.

### Flux d'authentification

```mermaid
sequenceDiagram
    actor U as Utilisateur
    participant T as Teleport
    participant K as Keycloak
    U->>T: Connexion avec Keycloak
    T->>K: Redirection OIDC
    U->>K: Identifiants et code TOTP
    K->>T: Code d'autorisation
    T->>K: Échange du code
    K->>T: ID Token avec les groupes
    T->>U: Session avec le rôle correspondant
```

## 6. Gestion des accès privilégiés (Teleport)

### 6.1 Matrice des accès

| Rôle | Label du nœud | Compte système | TTL max. | Inactivité |
|---|---|---|---|---|
| `linux-admin` | `server: web` | `webadmin` | 2 h | 15 min |
| `security-admin` | `server: Valueftp` | `ftpadmin` | 1 h | 15 min |
| `database-admin` | `server: database` | `dbadmin` | 1 h | 15 min |
| `pam-auditor` | Aucun | Aucun | 1 h | 15 min |

### 6.2 Exemple de rôle (extrait)

```yaml
kind: role
metadata:
  name: linux-admin
  description: Administration du serveur Web par Linux-Admins
spec:
  allow:
    logins: [webadmin]
    node_labels:
      server: web
    rules:
      - resources: [node]
        verbs: [read, list]
  options:
    max_session_ttl: 2h0m0s
    client_idle_timeout: 15m0s
    disconnect_expired_cert: true
    require_session_mfa: true
    forward_agent: false
    ssh_file_copy: true
    enhanced_recording: [command, network]
    record_session:
      default: best_effort
```

### 6.3 Rôle d'audit

`pam-auditor` consulte les événements (`event`), rejoue les sessions (`session`) et suit les sessions actives (`session_tracker`), sans droit d'administration sur les serveurs.

### 6.4 Connecteur OIDC

Les valeurs entre chevrons sont à remplacer. Le secret ne doit jamais être publié.

```yaml
kind: oidc
version: v2
metadata:
  name: keycloak
spec:
  client_id: teleport
  client_secret: <CLIENT_SECRET>
  issuer_url: https://<HOTE_KEYCLOAK>/realms/PAM-LAB
  redirect_url: https://<CLUSTER_TELEPORT>/v1/webapi/oidc/callback
  scope: [openid, email, profile]
  claims_to_roles:
    - claim: groups
      value: Linux-Admins
      roles: [linux-admin]
    - claim: groups
      value: Security-Admins
      roles: [security-admin]
    - claim: groups
      value: Windows-Admins
      roles: [database-admin]
    - claim: groups
      value: Auditors
      roles: [pam-auditor]
```

### 6.5 Exposition de Keycloak

Teleport Cloud doit pouvoir joindre Keycloak depuis Internet. **Tailscale Funnel** publie le service local en HTTPS, sans ouverture de port manuelle.

## 7. Serveurs conteneurisés (Docker)

Trois conteneurs indépendants, basés sur Ubuntu 24.04, chacun avec son propre agent Teleport :

| Conteneur | Service |
|---|---|
| `pam-web-01` | Apache |
| `pam-ftp-01` | vsftpd |
| `pam-db-01` | MariaDB |

Script de démarrage du serveur Web (`entrypoint.sh`) :

```bash
#!/bin/bash
set -e

apachectl start

exec teleport start --config=/etc/teleport.yaml
```

`exec` place Teleport au premier plan comme processus principal du conteneur.

Vérification :

```bash
sudo docker exec pam-web-01 pgrep -a teleport
sudo docker exec pam-web-01 pgrep -a apache2
```

## 8. Sécurité réseau (FortiGate)

### 8.1 Politiques

| Politique | Sens | Profil | Journalisation |
|---|---|---|---|
| `LAN-to-WAN` | `port2` vers `port1` | Web Filter | All |
| `PAM-WAN-TO-UBUNTU-SSH` | `port1` vers `port2` | IPS | All |

### 8.2 Filtrage Web

URL bloquées (type Wildcard) : `facebook.com`, `tiktok.com`, `snapchat.com`, `x.com`, `instagram.com`, `pinterest.com`.

### 8.3 Prévention des intrusions

Signature `SSH.Connection.Brute.Force` avec l'action **Block** et la journalisation des paquets activée.

## 9. Supervision (Wazuh)

### 9.1 Chaîne de collecte Teleport

```mermaid
flowchart LR
    A[Teleport Cloud] -->|API / TLS| B[Event Handler]
    B -->|HTTPS mTLS| C[Fluentd]
    C --> D["/var/log/teleport/"]
    D --> E[Logcollector]
    E --> F[Moteur d'analyse]
    F --> G[Dashboard]
```

L'Event Handler utilise un compte technique dédié, `teleport-event-handler`, limité à la lecture des événements et des sessions.

Configuration de collecte (`ossec.conf`) :

```xml
<localfile>
  <log_format>json</log_format>
  <location>/var/log/teleport/audit.*.log</location>
</localfile>

<localfile>
  <log_format>json</log_format>
  <location>/var/log/teleport/session.*.log</location>
</localfile>
```

### 9.2 Réception Syslog de FortiGate

```xml
<remote>
  <connection>syslog</connection>
  <port>514</port>
  <protocol>udp</protocol>
  <allowed-ips>192.168.119.2</allowed-ips>
</remote>
```

### 9.3 Règles personnalisées

| ID | Événement | Niveau |
|---|---|---|
| 100500 | Ouverture d'une session SSH | 5 |
| 100501 | Échec d'authentification | 8 |
| 100502 | Validation MFA réussie | 3 |
| 100503 | Fermeture d'une session SSH | 3 |

## 10. Ordre de déploiement

1. Préparer les machines virtuelles et le plan d'adressage.
2. Configurer Keycloak : realm, groupes, utilisateurs, MFA, client OIDC, mapper.
3. Publier Keycloak avec Tailscale Funnel.
4. Créer les rôles puis le connecteur OIDC dans Teleport.
5. Construire les conteneurs et enregistrer les agents Teleport.
6. Configurer les interfaces, les politiques, le Web Filter et l'IPS sur FortiGate.
7. Déployer Wazuh, puis configurer Syslog, Fluentd et l'Event Handler.
8. Exécuter les scénarios de validation.

## 11. Tests et validation

| Scénario | Résultat observé |
|---|---|
| Connexion avec TOTP | Second facteur vérifié par Keycloak |
| SSO OIDC | Redirection vers Keycloak depuis Teleport |
| Accès par rôle | Chaque administrateur atteint son serveur |
| Audit | Consultation des enregistrements de sessions |
| Accès aux URL interdites | Blocage depuis les trois serveurs, événements journalisés |
| Accès à un site autorisé (GitHub) | Réponse HTTP 200 |
| Force brute SSH simulée (Kali) | Trafic détecté et rejeté par l'IPS |
| Supervision | Alertes FortiGate et Teleport visibles dans Wazuh |

> La simulation d'attaque a été réalisée uniquement dans un laboratoire isolé. Ne testez jamais un système sans autorisation.

## 12. Limites et perspectives

**Limites**

- Environnement de laboratoire, sans haute disponibilité.
- Dépendance à des services externes (cluster Teleport d'essai, Tailscale).
- Syslog en UDP, sans chiffrement ni garantie de livraison.
- Les tests portent surtout sur les accès autorisés ; les refus d'accès entre rôles restent à documenter.

**Perspectives**

- Automatiser la réponse aux incidents avec un SOAR.
- Enrichir la détection avec la Threat Intelligence.
- Assister l'analyse des alertes par l'intelligence artificielle.

## 13. Compétences mobilisées

- Administration Linux et conteneurisation
- Fédération d'identité (OpenID Connect, MFA)
- Contrôle d'accès basé sur les rôles
- Sécurité réseau (pare-feu, filtrage Web, IPS)
- Ingénierie de détection et supervision SIEM

## 14. Références

- [Keycloak](https://www.keycloak.org/documentation)
- [Teleport](https://goteleport.com/docs/)
- [Fortinet](https://docs.fortinet.com/)
- [Wazuh](https://documentation.wazuh.com/)
- [Fluentd](https://docs.fluentd.org/)
- [Docker](https://docs.docker.com/)
- [MITRE ATT&CK](https://attack.mitre.org/)

  ## 📄 Rapport du projet

[Consulter le rapport complet (PDF)](Rapport_PAM_IAM_SOC.pdf)


---

## 📄 Rapport du projet

[Consulter le rapport complet (PDF)](Rapport_PAM_IAM_SOC.pdf)

## Auteure

**Jbeli Fayrouz**

Encadrant académique : M. Hdijii Tarek
