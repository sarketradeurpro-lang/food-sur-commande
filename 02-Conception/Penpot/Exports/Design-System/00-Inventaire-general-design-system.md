# Inventaire général du design system — Food sur commande

Date : 1er décembre 2026. Fichier Penpot : `food sur commande` — `7d3e61e0-34c6-81f6-8009-056bf70cc4c9`. Ce document consolide les inventaires des lots sans dupliquer leur contenu détaillé.

## Fondations vérifiées

| Élément | Quantité réelle | Référence détaillée |
| --- | ---: | --- |
| Pages du fichier | 7 | Lot 3A |
| Couleurs natives | 25 | Inventaire de finalisation lot 3A + 3 couleurs de survol |
| Styles typographiques | 16 | Charte V2 et bibliothèque Penpot |
| Tokens | 16 | 8 espacements, 4 dimensions, 2 rayons, 2 largeurs de bordure |
| Icônes Lucide | 34 | Bibliothèque Penpot |
| Polices | 2 | Playfair Display SC, DM Sans |
| Logo officiel | 1 | `02-Conception/Ressources-graphiques/Logos/` |

Les 25 couleurs comprennent les 22 couleurs initiales et les trois survols validés : Bordeaux survol `#5E2229`, Vert confirmation survol `#0E4A26`, Rouge danger survol `#7A1515`.

## Familles et composants

| Lot | Familles | Groupes de variantes | Variantes actives | Variantes historiques masquées |
| --- | ---: | ---: | ---: | ---: |
| 3A | 22 | 22 | 112 | 13 |
| 3B | 26 | 16 | 50 | 0 |
| 3C | 22 | 15 | 76 | 0 |
| 3D | 56 | 21 | 68 | 0 |
| **Total** | **126** | **74** | **306** | **13** |

Le total des variantes enregistrées est 319, dont 306 actives et 13 historiques masquées. Les 13 variantes historiques appartiennent au lot 3A et restent conservées sans suppression. La bibliothèque contient 162 composants : 34 icônes, 74 groupes de variantes et composants associés, et les composants à état unique des lots 3B à 3D.

La mission demande de ne pas additionner des catégories incompatibles : une famille peut être un composant à variantes ou un composant à état unique. Le nombre de familles (126) n'est pas le nombre de composants (162), ni le nombre de variantes (319).

## Instances de démonstration

| Planche | Instances liées |
| --- | ---: |
| Lot3A / Instances | 22 |
| Lot3B / Instances liees | 26 |
| Lot3C / Instances liees | 22 |
| Lot3D / Instances liees | 56 |
| **Total** | **126** |

Toutes les instances déclarées dans les rapports sont liées à leur composant principal. Aucun détachement n'a été enregistré. Les tests de changement de variante et de restauration sont consignés dans les rapports des lots concernés.

## Planches de la page 02 — Composants

| Lot | Planches |
| --- | --- |
| 3A | Boutons, Formulaires, Instances |
| 3B | Navigation, Catalogue et personnalisation, Panier, Anti-gaspillage, Instances liees |
| 3C | Statuts métier, Suivi commandes client, Commandes et production KDS, Retrait, Notifications, Instances liees |
| 3D | Navigation administrative, Tableau de bord, Gestion du catalogue, Horaires et creneaux, Gestion des utilisateurs, Annulations et remboursements, Feedback, Instances liees |

## Deux familles rétablies du lot 3D

| Famille | Identifiant du composant | Identifiant du principal | Identifiant de l'instance | Méthode |
| --- | --- | --- | --- | --- |
| Fermeture exceptionnelle | `175627fa-23ce-80a9-8009-06f6fffa6aba` | `175627fa-23ce-80a9-8009-06f6f9e78120` | `abeb2fa2-1d17-80a9-8009-0624d6d01e9e` | Création depuis l'exemple existant puis `swapComponent()` |
| Avertissement commandes existantes | `175627fa-23ce-80a9-8009-06f702690055` | `175627fa-23ce-80a9-8009-06f700e678c9` | `abeb2fa2-1d17-80a9-8009-0624d7af8400` | Création depuis l'exemple existant puis `swapComponent()` |

Les anciens identifiants, s'ils ont existé, n'ont pas été conservés dans les rapports : ils ne sont pas reconstitués. Les instances existantes ont été reliées aux nouveaux composants sans détachement. Aucune conséquence négative sur les composants historiques n'a été observée. Leur état est correct : aucune nouvelle modification n'est effectuée.

## Exports

| Lot | Dossier | SVG validés |
| --- | --- | ---: |
| 3A | `Lot-03A/`, `Corrections-UX-UI/`, `Validation-finale/` | 22 + 22 + 22 |
| 3B | `Lot-03B/` | 21 |
| 3C | `Lot-03C/` | 21 |
| 3D | `Lot-03D/` | 29 |

Les inventaires détaillés et les empreintes SHA-256 sont conservés dans chaque dossier. Les exports précédents ne sont pas écrasés.

## Validations

- Lots 1 et 2 validés sur rapport par le chef de projet.
- Lot 3A validé après corrections UX/UI et finalisation.
- Lot 3B accepté avec réserve documentaire sur les contrastes ; réserve levée par les mesures jointes au lot 3C.
- Lot 3C validé visuellement par le chef de projet le 1er décembre 2026.
- Lot 3D validé visuellement par le chef de projet le 1er décembre 2026, réserves acceptées.
- Avis ChatGPT favorables rapportés dans la conversation ; aucune pièce signée distincte n'est reconstituée.

Les traces sont conservées dans `07-Agents-IA/Validations-ChatGPT/`.

## Réserves

- PNG natifs non enregistrables avec l'outil Penpot disponible ; captures visualisées dans la session et SVG conservés sur disque.
- Conformité WCAG complète non déclarée : seules les mesures de contraste graphique ont été effectuées.
- Tests clavier, lecteurs d'écran et comportements applicatifs à réaliser pendant le développement.
- Les 13 variantes historiques masquées du lot 3A sont conservées ; leur suppression demanderait une autorisation distincte.

## Correspondance avec les futures interfaces

| Destination | Composants fournis |
| --- | --- |
| Client C01 à C19 | Navigation lot 3B, catalogue lot 3B, panier lot 3B, statuts et suivi lot 3C, feedback lot 3D |
| Employé E01 à E10 | KDS lot 3C, retrait lot 3C, actions de production lot 3C |
| Administrateur A01 à A20 | Navigation administrative, tableaux, catalogue, horaires, utilisateurs, annulations et remboursements du lot 3D |
| Notifications | Notifications métier lot 3C et messages d'interface lot 3D |

Cette correspondance prépare le maquettage ; elle ne crée aucun écran fonctionnel et ne modifie pas le zoning validé.
