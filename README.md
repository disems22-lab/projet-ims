# Projet IMS – Déploiement d'un cœur IMS sous Ubuntu

## Présentation du projet

Ce projet consiste à étudier et à mettre en place un environnement de test autour du cœur IMS (IP Multimedia Subsystem) sous Ubuntu, avec Kamailio 6.1 (P-CSCF, I-CSCF, S-CSCF) et le HSS PyHSS. Il a été réalisé à l'ESMT (Dakar), dans le cadre d'un TP encadré par le Pr Boudal Niang.

L'objectif est de comprendre l'architecture IMS, les mécanismes de signalisation SIP et les échanges entre les différentes entités du réseau.

![Architecture](schemas/architecture_ims.png)

## Objectifs

- Comprendre le fonctionnement du cœur IMS.
- Étudier le protocole SIP et les échanges Diameter (interface Cx) avec le HSS.
- Configurer et tester les échanges de signalisation.
- Utiliser SIPp pour réaliser un test d'enregistrement avec authentification AKA.
- Documenter les différentes étapes de déploiement.

## Environnement technique

- Système d'exploitation : Ubuntu 22.04 (VM VMware, adresse 192.168.87.152)
- Protocole de signalisation : SIP, avec Diameter (Cx) vers le HSS
- Serveur SIP : Kamailio 6.1.5 (compilé avec les modules IMS), en trois instances : P-CSCF (5060), I-CSCF (4060), S-CSCF (6060)
- HSS : PyHSS (Python 3.11, Redis 8.12)
- DNS : bind9 — domaine `ims.mnc001.mcc001.3gppnetwork.org` ; bases de données : MariaDB
- Outils de test : SIPp et tshark

## Fichiers du projet

| Fichier / dossier | Description |
|---|---|
| `sipp/reg401.xml` | Scénario SIPp : REGISTER sans clés AKA, jusqu'au 401 |
| `docs/Compte_rendu_TP_IMS_Kamailio_final.pdf` | Compte rendu complet (version Word dans le même dossier) |
| `docs/Commandes_TP_IMS_Ubuntu.md` | Commandes du TP, étape par étape |
| `captures/` | Captures d'écran classées par étape |
| `schemas/` | Architecture IMS et flux d'enregistrement AKA |

## Tests réalisés

Le scénario `reg401.xml` envoie un REGISTER pour l'abonné Alice (IMSI 001010000010001). La capture tshark montre la chaîne P-CSCF → I-CSCF → HSS → S-CSCF : échanges Diameter UAR/UAA puis MAR/MAA, et réponse `401 Unauthorized` avec `algorithm=AKAv1-MD5`. Résultat SIPp : 1 appel réussi, 0 échec.

![Flux d'enregistrement](schemas/flux_enregistrement_aka.png)

## Limites

- Sans client ou SIM IMS-AKA, l'enregistrement s'arrête au 401 : le second REGISTER, le 200 OK et l'établissement d'un appel (INVITE) ne sont pas testés.
- RTPEngine n'est pas installé (paquet indisponible sur Ubuntu 22.04).

## Auteur

Pape Semou DIOUF — Master professionnel Télécommunications et Multimédia, ESMT Dakar.

Projet pédagogique – Télécommunications et réseaux.

## Fichiers de configuration

| Dossier | Contenu |
|---|---|
| `config/kamailio/` | Configurations des trois CSCF (`/etc/kamailio_pcscf`, `/etc/kamailio_icscf`, `/etc/kamailio_scscf`) |
| `config/bind/` | Zone DNS `ims.mnc001.mcc001.3gppnetwork.org` et `named.conf.local` |
| `config/systemd/` | Unité systemd `kamailio-ims@.service` |
| `config/pyhss/` | Configuration de PyHSS (`config.yaml`) |
| `sipp/` | Scénario SIPp `reg401.xml` |

## Fichiers de configuration

| Dossier | Contenu |
|---|---|
| `config/kamailio/` | Configurations des trois CSCF (`/etc/kamailio_pcscf`, `/etc/kamailio_icscf`, `/etc/kamailio_scscf`) |
| `config/bind/` | Zone DNS `ims.mnc001.mcc001.3gppnetwork.org` et `named.conf.local` |
| `config/systemd/` | Unité systemd `kamailio-ims@.service` |
| `config/pyhss/` | Configuration de PyHSS (`config.yaml`) |
| `sipp/` | Scénario SIPp `reg401.xml` |
