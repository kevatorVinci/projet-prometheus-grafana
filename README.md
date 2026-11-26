# Supervision avec Prometheus et Grafana — Groupe 09

Projet d'infrastructure réalisé sur trois machines virtuelles Debian 13 sous VirtualBox. Il met en place une chaîne de supervision complète : collecte des métriques système, vérification de la disponibilité d'un serveur web, tableau de bord et notifications d'alerte sur Discord.

## Objectif

La disponibilité d'une machine ne garantit pas celle de l'application qu'elle héberge. Le projet associe donc deux types de supervision :

- **supervision système** avec Node Exporter (processeur, mémoire, disque, réseau) ;
- **sonde HTTP** avec blackbox_exporter, qui vérifie qu'Apache répond réellement.

On peut ainsi distinguer une panne de la machine d'une panne du service web.

## Architecture

| VM | IP host-only | Composants | Ports |
|---|---|---|---|
| `prometheus` | `192.168.56.10` | Prometheus, Node Exporter, Alertmanager | 9090, 9100, 9093 |
| `grafana` | `192.168.56.11` | Grafana | 3000 |
| `cible` | `192.168.56.12` | Apache, Node Exporter, blackbox_exporter | 80, 9100, 9115 |

Chaque VM a deux cartes réseau : une carte NAT pour l'accès Internet et une carte host-only (`192.168.56.0/24`) pour les échanges entre les VM et avec la machine hôte.

Fonctionnement :

1. Prometheus interroge (mode pull) les deux Node Exporter et blackbox_exporter toutes les 15 secondes.
2. blackbox_exporter envoie une requête HTTP à Apache et renvoie le résultat (`probe_success`).
3. Grafana interroge Prometheus pour afficher le tableau de bord `Supervision du laboratoire`.
4. Prometheus évalue les règles d'alerte et transmet les alertes déclenchées à Alertmanager.
5. Alertmanager envoie les notifications de panne et de rétablissement dans un salon Discord, via un webhook.

## Éléments inédits

- **blackbox_exporter** : détection de l'arrêt d'Apache alors que la machine reste en bonne santé.
- **Notifications Discord via Alertmanager**, avec une URL de webhook stockée dans un fichier protégé (`webhook_url_file`). Elle n'apparaît ni dans la configuration ni dans l'API d'Alertmanager.

## Contenu du dépôt

Branche de remise `rapport-final-groupe09` :

| Fichier / dossier | Contenu |
|---|---|
| `projet_groupe09_prometheus_grafana.qmd` | Rapport final : architecture, installation pas à pas, tests, problèmes rencontrés, améliorations |
| `01_validation_groupe09.qmd` | Fiche de validation du sujet |
| `images/` | Captures d'écran utilisées dans le rapport |
| `.gitignore` | Exclusion des fichiers générés (`*.html`, dossiers `*_files/`) |

Branche `main` (travail préparatoire) : elle contient en plus les guides rédigés étape par étape, dont le contenu a été fusionné dans le rapport final.

| Fichier | Contenu |
|---|---|
| `02_architecture.qmd` | Architecture du projet |
| `03_creation_vms.qmd` | Création des VM, réseau host-only et NAT |
| `04_prometheus_node_exporter.qmd` | Installation de Prometheus et de Node Exporter |
| `05_apache_black_exporter.qmd` | Installation d'Apache et de blackbox_exporter |
| `06_grafana.qmd` | Installation de Grafana et création du tableau de bord |
| `07_alertmanager.qmd` | Installation d'Alertmanager et notifications Discord |

## Générer le rapport

Prérequis : [Quarto](https://quarto.org/) installé sur la machine.

```bash
quarto render projet_groupe09_prometheus_grafana.qmd
```

Le fichier `projet_groupe09_prometheus_grafana.html` est créé à côté du `.qmd`. Le dossier `images/` doit se trouver au même niveau pour que les captures s'affichent. Les fichiers HTML générés ne sont pas versionnés (voir `.gitignore`).

## Reproduire l'infrastructure

La procédure complète se trouve dans la section **Installation et déploiement** du rapport. Dans l'ordre :

1. Créer le réseau host-only et les trois VM Debian 13, puis configurer les IP statiques.
2. Installer Prometheus et Node Exporter.
3. Installer Apache et blackbox_exporter, puis ajouter le job `blackbox_apache` dans Prometheus.
4. Installer Grafana, le connecter à Prometheus et créer le tableau de bord.
5. Installer Alertmanager, créer le webhook Discord et les règles d'alerte, puis relier Prometheus à Alertmanager.

Un snapshot VirtualBox est pris après chaque étape importante (`01-vm-de-base` à `06-grafana`).

> **Attention :** l'URL du webhook Discord est un secret. Ne jamais la mettre dans le dépôt, le rapport ou une capture.

## Équipe

| Membre | Contributions principales |
|---|---|
| Kévin Akator | Organisation du dépôt, architecture, VM et réseau, validation Prometheus, documents Quarto |
| Marouane Aarrass | Guide Grafana et tableau de bord |
| Fodé Bangura | VM cible, Apache et blackbox_exporter |
| Jordi van Cuijlenborg | Alertmanager et notifications Discord, tests, problèmes rencontrés, relecture de la branche de remise |
