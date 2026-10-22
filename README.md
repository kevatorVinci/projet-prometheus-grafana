# Supervision avec Prometheus et Grafana

Projet du cours **Administration & Infrastructure** (BINV3180), Groupe 9.

L'objectif est de produire une documentation technique **reproductible** : toute personne disposant de VirtualBox et de nos instructions doit pouvoir remonter l'infrastructure de zéro, sans deviner ni improviser.

## Sujet

Mise en place d'une infrastructure de supervision avec **Prometheus** et **Grafana**, entièrement réalisée dans des machines virtuelles **Debian** sous **VirtualBox**.

Technologies : Prometheus, Grafana, Node Exporter, Apache, SSH.

## Membres du groupe

- Marouane Aarrass
- Kévin Akator
- Fodé Bangura
- Jordi van Cuijlenborg

## Structure du dépôt

```
projet-supervision/
├── 00_README.qmd                                 ← présentation du projet
├── 01_project_validation_form.qmd                ← fiche de validation du sujet
├── 02_installation_getstarted.qmd                ← guide Quarto + VS Code
├── 03_template_project.qmd                       ← notre documentation finale
├── 04_sample_project_haproxy_reverseproxy.qmd    ← exemple fourni (référence)
└── images/                                       ← captures et schémas
```

Le document à remettre est `03_template_project.qmd`, accompagné du dossier `images/`.

## Prérequis pour travailler sur la documentation

- [Quarto](https://quarto.org/docs/get-started/)
- VS Code avec l'extension Quarto (voir `02_installation_getstarted.qmd`)
- Git

Pour générer le rendu HTML :

```bash
quarto render 03_template_project.qmd
```

## Règles de travail

- Une branche par personne ou par brique (`feature/prometheus`, `feature/grafana`, ...), puis merge vers `main`
- Pas de commit direct sur `main`
- Tous les fichiers en **UTF-8**
- Documenter au fur et à mesure : commandes, erreurs rencontrées, solutions
- Chaque commande documentée doit avoir été testée dans nos VMs
- Aucun mot de passe, token ou clé dans le dépôt (utiliser des placeholders comme `<MOT_DE_PASSE>`)
- Images référencées avec un chemin relatif (`images/nom.png`)
- Le rendu HTML (`*.html`, `_site/`) n'est pas versionné

## Répartition des tâches

| Membre | Responsabilité |
|---|---|
| À définir | VM Prometheus (serveur, scraping) |
| À définir | VM Grafana (datasource, dashboards) |
| À définir | VM(s) supervisée(s) (Apache, Node Exporter, SSH) |
| À définir | Alerting, tests, relecture |

## Avancement

- [ ] Plan d'adressage et dimensionnement des VMs
- [ ] Création des VMs Debian
- [ ] Prometheus + Node Exporter
- [ ] Grafana + dashboards
- [ ] Tests et captures
- [ ] Problèmes rencontrés, améliorations, conclusion
## Élément différenciant

> À définir en groupe. Le formateur a signalé qu'un autre groupe travaille sur un sujet très proche : nous devons donc ajouter au moins un élément qui nous distingue.

Pistes proposées par le formateur :

- Alertmanager avec notification (mail, Discord, Telegram...)
- blackbox_exporter (surveillance de la disponibilité d'Apache)
- Plusieurs machines supervisées

Choix retenu : **à décider** (voir la section « Décisions à prendre » ci-dessous).
