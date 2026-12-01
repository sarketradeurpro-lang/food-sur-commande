# Inventaire actualisé — Corrections UX/UI — Lot 3A

Fichier Penpot : `food sur commande` — `7d3e61e0-34c6-81f6-8009-056bf70cc4c9`. Page autorisée : 02 — Composants. Contrôle du 30 novembre 2026.

## Fondations préservées

- 7 pages du fichier.
- 22 couleurs de bibliothèque.
- 16 styles typographiques.
- 16 tokens.
- 34 composants d'icônes Lucide.
- Polices Playfair Display SC (titres) et DM Sans (interfaces).
- Logo officiel non modifié.
- 58 composants de bibliothèque : 34 icônes, 22 groupes de variantes, 2 composants autonomes archivés.
- 125 variantes au total ; 112 variantes actives, 13 variantes historiques conservées et masquées.

## Planches

| Planche | x | y | Largeur | Hauteur | Observations |
| --- | ---: | ---: | ---: | ---: | --- |
| Lot3A / Boutons | 0 | 0 | 1700 | 1800 | 7 familles, annotations hors composant, 0 chevauchement |
| Lot3A / Formulaires | 1800 | 0 | 2000 | 4900 | 15 familles, 0 chevauchement, 0 élément hors cadre |
| Lot3A / Instances | 3900 | 0 | 1400 | 1400 | Hauteur portée de 1200 à 1400 pour les cartes de 170 px ; 22 instances liées, 0 chevauchement |

## Boutons — 7 familles, 35 variantes, 35 actives

États conservés : Normal, Survol, Focus, Désactivé, Chargement.

| Famille | Couleurs appliquées | Libellé |
| --- | --- | --- |
| Principal | `#D0AC70` / `#202020`, survol `#BC985C` | Commander |
| Secondaire | `#792D35` / `#FFFFFF`, survol proposé `#5E2229` | Ajouter au panier ; désactivé « Créneau complet » |
| Tertiaire | `#FFFFFF` / `#792D35`, survol `#F4EFE7` | Voir la carte |
| Confirmation | `#166534` / `#FFFFFF`, survol proposé `#0E4A26` | Confirmer le retrait |
| Danger | `#991B1B` / `#FFFFFF`, survol proposé `#7A1515` | Supprimer |
| Avec icône | `#D0AC70` / `#202020`, icône panier | Commander |
| Icône seule | carré 48 × 48 `#D0AC70`, icône panier 24 px | Libellé accessible « Panier », annotation « Chargement » en chargement |

Focus : contour anthracite `#202020` de 2 px, visible sur le fond clair des planches. Chargement : icône Lucide `loader-circle` et texte « Chargement… » pour les boutons textuels.

## Formulaires — 15 familles, 90 variantes, 77 actives

Chaque carte active contient un libellé, une zone de saisie ou un contrôle, une valeur, une icône utile et un message. Les anciens textes détachés de la planche sont conservés mais masqués.

| Famille | Variantes actives | Détail |
| --- | --- | --- |
| Champ Texte | 6 | Vide, Rempli, Focus, Erreur, Succès, Désactivé |
| Champ Email | 6 | Idem, adresse fictive |
| Champ Téléphone | 6 | Idem, numéro fictif |
| Champ Mot de passe | 6 | Caractères masqués et commande « Afficher » |
| Champ Numérique | 6 | Valeur 3 |
| Champ Recherche | 5 | Succès conservé comme « Historique — Succès » ; icône de recherche |
| Zone de texte | 6 | Vraie zone multiligne 268 × 96 |
| Liste déroulante | 5 | Valeur et chevron ; historique masqué |
| Case à cocher | 5 | Non sélectionné, Sélectionné, Focus, Requis, Désactivé ; carré 24 px, coche, zone tactile 48 px |
| Bouton radio | 5 | Non sélectionné, Sélectionné, Focus, Requis, Désactivé ; cercle et indicateur |
| Interrupteur | 4 | Inactif, Actif, Focus, Désactivé ; piste 48 × 28 et curseur 22 px |
| Sélecteur de date | 6 | Date et icône calendrier |
| Sélecteur de créneau | 4 | Disponible, Sélectionné, Focus, Indisponible ; horaire, icône horloge et trois pastilles d'état |
| Texte d'aide | 3 | Info, Attention, Désactivé ; accent et icône, sans zone de saisie |
| Message d'erreur | 4 | Erreur, Info, Bloqué, Désactivé ; accent rouge et icône d'alerte, sans zone de saisie |

13 variantes devenues inutiles ont été renommées « Historique — … » et masquées. Aucune suppression définitive.

## Instances liées

22 instances : 7 boutons et 15 champs. Toutes sont liées à un composant principal, portent un libellé et une valeur ou un contrôle visible. Un test de changement de variante a été effectué pour chaque famille puis l'état initial a été restauré : 22 changements, 22 restaurations conformes.

## Contrastes calculés

| Combinaison | Ratio | Usage | Seuil AA |
| --- | ---: | --- | --- |
| `#202020` sur `#D0AC70` | 7,62:1 | Texte du primaire | ≥ 4,5:1 |
| `#202020` sur `#BC985C` | 6,04:1 | Texte du survol primaire | ≥ 4,5:1 |
| `#FFFFFF` sur `#792D35` | 9,38:1 | Secondaire | ≥ 4,5:1 |
| `#FFFFFF` sur `#5E2229` | 12,09:1 | Survol secondaire proposé | ≥ 4,5:1 |
| `#792D35` sur `#FFFFFF` | 9,38:1 | Tertiaire | ≥ 4,5:1 |
| `#792D35` sur `#F4EFE7` | 8,19:1 | Survol tertiaire | ≥ 4,5:1 |
| `#FFFFFF` sur `#166534` | 7,13:1 | Confirmation | ≥ 4,5:1 |
| `#FFFFFF` sur `#0E4A26` | 10,36:1 | Survol confirmation proposé | ≥ 4,5:1 |
| `#FFFFFF` sur `#991B1B` | 8,31:1 | Danger | ≥ 4,5:1 |
| `#FFFFFF` sur `#7A1515` | 10,79:1 | Survol danger proposé | ≥ 4,5:1 |
| `#666666` sur `#E5E5E5` | 4,56:1 | États désactivés | ≥ 4,5:1, exception AA pour les contrôles inactifs |
| `#202020` sur `#FFFFFF` | 16,29:1 | Texte courant sur carte | ≥ 4,5:1 |
| `#991B1B` sur `#FFFFFF` | 8,31:1 | Messages d'erreur | ≥ 4,5:1 |
| `#166534` sur `#FFFFFF` | 7,13:1 | Messages de succès | ≥ 4,5:1 |

Les couleurs `#5E2229`, `#0E4A26` et `#7A1515` ne sont pas dans la bibliothèque validée. Elles sont proposées comme adaptations graphiques à valider et n'ont pas été ajoutées aux fondations.

## Exports SVG et empreintes

| Fichier | Octets | SHA-256 |
| --- | ---: | --- |
| 01-Vue-ensemble.svg | 1413383 | `e6e3272cfa9e4889e9f6df294bd41b284cec23044d092c9637fc128260d3efe0` |
| 02-Boutons.svg | 226819 | `03908819706e511f644705f4928663442688c51714daf480628462fbcacb755d` |
| 03-Formulaires.svg | 999001 | `0fe94140bf2239354dffb41c9eb4643f22efcbc614d66649c1ae687d10bf4710` |
| 04-Instances.svg | 187834 | `f8e3ebd0f4620454462ba695621e3b97ebbac0aa302893f705916b928a125c6b` |
| 05-Bouton-Principal.svg | 20811 | `c2f340020eb65bac8187c0f80b333057851cfdef414ac50e9f26ef94eb2703ae` |
| 06-Bouton-Secondaire.svg | 20717 | `b23262d638b7f5b8490afac01f271ae5f3c5e5bb528e3566f305987e65bba907` |
| 07-Bouton-Tertiaire.svg | 22062 | `1b0ecf9314ee84d4971ae23a20c607673eb9d4d6789daf48d77752c4f99c6829` |
| 08-Bouton-Confirmation.svg | 20616 | `713e73a51d00af04b1aa70e8f542e96c739a1aeeb477a13003007bac12cfae19` |
| 09-Bouton-Danger.svg | 20617 | `95c866eeeaf08aea180b61a29177067b6f9bf57e196113b243df2607ef41ac26` |
| 10-Bouton-Avec-icone.svg | 42418 | `b4dabe1b760492ed01ab5a235d78366ee5a57b4c129b341be6509b7359e7fbb8` |
| 11-Bouton-Icone-seule.svg | 35818 | `409a1b54447b769ec93ebaa18a770bf299da4042bf0c8d12cb23c5e744810992` |
| 12-Champ-Texte.svg | 33281 | `76244321533f4b1d6acd33947e5123b1abdc3897ae5d01f4ac6b7d7953316025` |
| 13-Champ-Mot-de-passe.svg | 38589 | `9fa48f6cc2199ffacf83361cb6705e65d44e8137f1bf160d870d41c838943d07` |
| 14-Zone-de-texte.svg | 49797 | `84f33cf6b904cc5b5b0097596717ff28dfb5fed8aa8828c8573a7e0e527e7839` |
| 15-Liste-deroulante.svg | 58140 | `6c25259f988b89b98ffb3f83d6b35fedd8d6b535fde3b2bb1172a4aa327f3517` |
| 16-Case-a-cocher.svg | 48690 | `baa2f213a251494d757cee9702e826751562adb4970fe41c53fa5eb7a37a41fd` |
| 17-Bouton-radio.svg | 47308 | `0a8148bf54d1ffc36b9f420b969303a8e32780bb020ae92ff508f39b5ba71132` |
| 18-Interrupteur.svg | 46462 | `852827dafe6508c7d4d96e2426094b33910d9815f70091f7fb351f66424e50df` |
| 19-Selecteur-de-date.svg | 91345 | `d594873fb8ac5eef4c7cb644b2ec1acd05a84d472783dcb6c520a124ae55ad08` |
| 20-Selecteur-de-creneau.svg | 77661 | `fa487434d093632e78027cafd9e1897fd882ab10cc97dc8a879a0141bcbeb9f6` |
| 21-Texte-daide.svg | 71238 | `d908e143aade4823666299386b544ff9c277a85a823cc3ec63a7e3e4fc1e6860` |
| 22-Message-derreur.svg | 90131 | `3ebe3e53002fe05a629cccb5debb6f7b25e4c2527dddbf1006bf29c73cb83351` |

Les 22 SVG ont été analysés comme du XML valide. Les captures PNG ont été visualisées dans la session ; l'outil Penpot ne fournit pas de chemin d'enregistrement local pour le PNG, donc aucun PNG natif n'a été écrit.

## Éléments historiques préservés

- Deux composants autonomes `Normal` et `Survol` conservés en bas de la planche Boutons.
- 114 anciens textes détachés de la planche Formulaires conservés et masqués.
- 9 anciens titres de famille masqués au profit des nouveaux titres.
- 13 variantes historiques renommées « Historique — … » et masquées.
- Exports du lot précédent conservés dans `Lot-01`, `Lot-02`, `Preuves-visuelles-finales` et à la racine de `Lot-03A`.
