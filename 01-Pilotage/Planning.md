# Planning de Food sur commande — PLANNING-02

Mise à jour du 29 novembre 2026. Source unique : [Planning-source.json](Planning-source.json). Les anciens livrables PLANNING-01 sont conservés dans [Archives/PLANNING-01/](Archives/PLANNING-01/).

## Paramètres validés

- Début : 29 novembre 2026.
- Fin prévisionnelle : **28 décembre 2026**, soit 30 jours calendaires.
- Charge de développement : **31 jours-personne**.
- Fenêtre de développement : 9 au 17 décembre 2026 inclus, soit 9 jours calendaires.
- Capacité : 4 développeurs × 9 jours = 36 jours-personnes ; marge de 5 jours-personnes.
- 25 décembre : journée de réserve, intégralement libre.
- 12 phases et toutes les fonctionnalités métier maintenues.
- Quatre chevauchements autorisés : F1, F2, F3, F4.

## Chevauchements autorisés

| Code | Chevauchement | Effet |
|---|---|---|
| F1 | Inventaire des 42 écrans en parallèle du cadrage V2 | 1 jour |
| F2 | Écrans responsive dès le deuxième jour du Design System | 1 jour |
| F3 | Dossier progressif en parallèle du déploiement | 2 jours |
| F4 | Front-end dynamique dès le deuxième jour du front-end statique | 1 jour |

## Chemin critique

```
Validation zoning (29/11)
→ cadrage (30/11)
→ inventaire (30/11)
→ Design System fondations (01/12)
→ Design System composants (02/12)
→ 42 écrans (02-03/12)
→ prototype (04/12)
→ validation maquettes (04/12)
→ choix technologies (05-06/12)
→ installation (07/12)
→ architecture (08/12)
→ environnement (09/12)
→ front statique (09-10/12)
→ front dynamique (10-11/12)
→ back-end (10-12/12)
→ modules métier (10-17/12)
→ intégration (18/12)
→ tests (19-20/12)
→ sécurité/accessibilité (21/12)
→ correction (22/12)
→ procédure (23/12)
→ déploiement (24/12)
→ dossier (23-24/12)
→ support (26-27/12)
→ oral (28/12)
→ revue finale (28/12)
```

Marges : 0 jour sur la chaîne principale ; 1 à 22 jours sur les audits et la documentation. Le 25 décembre reste libre.

## Répartition des agents

| Agent | Rôle | Tâches principales |
|---|---|---|
| AGY | Figma et front-end statique | Design System, écrans, front statique, catalogue, tableau de bord |
| OpenCode | Back-end et composants métier | Back-end, comptes, retrait, annulations, notifications, intégration, déploiement |
| DeepSeek | Architecture, base de données et back-end | Modélisation, architecture, base, KDS, remboursements, anti-gaspillage, guide |
| Copilot | Front-end dynamique et tests | Front dynamique, panier, créneaux, paiement, tests, dossier |
| HY4 | Ressources graphiques et contrôles visuels | Vérification polices et inventaire |
| ChatGPT | Pilotage, pédagogie et validation | Validations METIER-02, maquettes, modèle, revue finale |
| Chef de projet | Décisions, apprentissage et validation finale | Cadrage, support, oral, apprentissage |

## 12 phases

| Phase | Travail | Dates |
|---|---|---|
| 1 | Validation métier et zoning V2 | 29/11-01/12 |
| 2 | Conception fonctionnelle | 30/11-01/12 |
| 3 | Design System et maquettes | 01-05/12 |
| 4 | Prototype et validation UX | 04-05/12 |
| 5 | Choix technologiques et environnement | 05-09/12 |
| 6 | Modélisation et architecture | 05-09/12 |
| 7 | Développement front-end et back-end | 09-17/12 |
| 8 | Intégration et fonctionnalités | 18/12 |
| 9 | Tests et audits | 19-22/12 |
| 10 | Correction et déploiement | 22-26/12 |
| 11 | Documentation progressive | 30/11-27/12 |
| 12 | Dossier, présentation et oral | 23-28/12 |

## Association des 36 règles métier

| Tâche | Règles |
|---|---|
| Catalogue/disponibilités | RM-01 à RM-04 |
| Panier/capacité | RM-09, RM-10, RM-34 |
| Créneaux/réservations | RM-05 à RM-08 |
| Paiement | RM-11 à RM-14 |
| Statuts/KDS | RM-15, RM-16 |
| Retrait | RM-17, RM-33 |
| Annulations | RM-18 |
| Remboursements | RM-19, RM-23, RM-24 |
| Anti-gaspillage | RM-20, RM-21, RM-22, RM-35 |
| Authentification/comptes | RM-25, RM-26, RM-27, RM-36 |
| Notifications | RM-28 |
| Tableau de bord admin | RM-29 |
| Gestion employés/clients | RM-30, RM-31 |
| Horaires et fermetures | RM-32 |

## Deux versions issues de la même source

| Version | Fichiers | Affectations |
|---|---|---|
| Interne | [Planning.mmd](Planning.mmd), [Planning.gan](Planning.gan), [Planning.svg](Planning.svg), [Planning.pdf](Planning.pdf) | Agents IA nommés |
| Jury DWWM | [Planning-jury.mmd](Planning-jury.mmd), [Planning-jury.gan](Planning-jury.gan), [Planning-jury.svg](Planning-jury.svg), [Planning-jury.pdf](Planning-jury.pdf) | Rôles fonctionnels, sans équipe humaine fictive |

Les tâches, dates, durées et dépendances sont identiques dans les deux versions. Seuls les libellés d'affectation changent.

## Audits croisés

| Audit | Agent | Indépendance |
|---|---|---|
| Audit maquettes | Copilot | N'a pas réalisé les maquettes |
| Audit modèle de données | AGY | N'a pas réalisé la modélisation |
| Audit sécurité | AGY | N'a pas implémenté la sécurité |
| Audit déploiement | DeepSeek | N'a pas déployé |

## Vérifications effectuées

- Source unique de 58 tâches, 7 ressources, 36 règles et 12 phases.
- GAN interne et jury ouverts dans GanttProject, puis sauvegardés : 58 tâches, 7 ressources, 58 allocations, fin au 28/12/2026.
- Dates, durées et dépendances identiques entre la source, les deux GAN et les deux Mermaid.
- SVG : 58 barres + repère du 25/12 ; aucune tâche ne couvre le 25/12.
- PDF : 1 page, 58 libellés présents.
- Aucune dépendance circulaire.
- `03-Developpement` vide.

## Prochaine étape

Audit indépendant par OpenCode, puis validation finale de ChatGPT et du chef de projet. Aucun développement ne doit démarrer.
