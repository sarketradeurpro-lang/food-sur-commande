# Inventaire — C01 Accueil — Lot 4A

Date : 1er décembre 2026. Page Penpot : 03 — Maquettes Client. Fichier : `food sur commande` — `7d3e61e0-34c6-81f6-8009-056bf70cc4c9`.

## Planches

| Planche | Identifiant | Dimensions |
| --- | --- | --- |
| C01 — Accueil — Desktop | `175627fa-23ce-80a9-8009-0700a91d4783` | 1440 × 2200 px |
| C01 — Accueil — Mobile | `175627fa-23ce-80a9-8009-0700a9494f8a` | 390 × 2280 px |

La largeur desktop respecte la référence 1440 px ; le contenu utile reste dans 1280 px avec des marges de 80 px. La grille desktop est à 12 colonnes, la grille mobile à 4 colonnes avec marges de 16 px.

## Sections desktop

1. En-tête : logo, Carte, Anti-gaspillage, Connexion, panier avec badge.
2. Hero : surtitre, H1 « Commandez. Retirez. Dégustez. », texte court, bouton « Voir la carte », bouton « Anti-gaspillage », photographie principale.
3. Comment commander : Choisir, Réserver, Payer, Retirer, selon la section C01 du zoning V2 corrigé.
4. Nos catégories : Burgers, Sandwichs, Accompagnements, Boissons, Desserts, Menus.
5. À la carte : trois cartes produit avec photographies, noms, description, prix TTC, disponibilité et action.
6. Anti-gaspillage : principe, disponibilité des offres, action vers C17.
7. Horaires et informations pratiques : commande en ligne, retrait, paiement par carte, horaires à confirmer.
8. Pied de page : marque, liens, slogan.

## Sections mobile

Mêmes informations essentielles, réorganisées en une colonne : en-tête compact, photographie, H1, texte, deux boutons, quatre étapes verticales, six catégories sur deux colonnes, une carte produit, bandeau anti-gaspillage, informations pratiques et pied de page compact.

## Composants réutilisés

| Famille | Variante utilisée | Usage |
| --- | --- | --- |
| En-tête desktop | Visiteur | En-tête desktop |
| En-tête mobile | Compact | En-tête mobile |
| Bouton Principal | Normal | Voir la carte |
| Bouton Secondaire | Normal | Anti-gaspillage, Voir les offres |
| Groupe de catégories | Six catégories | Catégories desktop |
| Carte de produit | Disponible | Trois cartes desktop, une carte mobile |
| Pied de page | Desktop / Mobile | Pieds de page |

Aucune instance n'a été détachée. Les textes et images modifiés sont des surcharges limitées au nécessaire. Les cartes et indicateurs non fournis par la bibliothèque sont des compositions natives spécifiques à C01.

## Ressources graphiques utilisées

- Logo officiel : copie réduite à 120 px importée depuis `Logo_principal.png` pour respecter la limite de taille MCP. Fichier d'origine inchangé.
- Photographies WebP existantes : `burger-classic.webp`, `burger-gourmet.webp`, `frites-maison.webp`.
- Icônes Lucide de la bibliothèque : Couverts, Calendrier, Carte, Retrait, Anti-gaspillage, Panier, Utilisateur.
- Aucune image téléchargée ni générée.

## Styles et tokens

H1.Desktop 40 px, H2.Desktop 32 px, H3.Desktop 24 px, H4.Desktop 20 px, Corps.Desktop 16 px, Legende.Desktop 14 px ; H1.Mobile 28 px, H2.Mobile 24 px, H4.Mobile 18 px, Corps.Mobile 16 px, Legende.Mobile 14 px. Toutes les familles Playfair Display et DM Sans proviennent des 16 styles natifs. Les espacements 8, 12, 16, 24, 32, 48 et 64 px sont utilisés ; boutons 48 px, rayons 8 px et 12 px, bordures 1 px, focus 2 px prévu dans les composants source.

## Destinations prévues

| Action | Destination |
| --- | --- |
| Carte / Voir la carte | C02 — Carte et catégories |
| Anti-gaspillage / Voir les offres | C17 — Offres anti-gaspillage |
| Connexion | C06 — Connexion client |
| Panier | C04 — Panier |
| Inscription non affichée sur C01 | C05 — inscription, accessible depuis C06 |

Aucun écran de destination n'a été créé.

## Contrast vérifiés

| Combinaison | Ratio |
| --- | ---: |
| `#202020` sur `#D0AC70` | 7,62:1 |
| `#202020` sur `#F4EFE7` | 14,23:1 |
| `#FFFFFF` sur `#792D35` | 9,38:1 |
| `#666666` sur `#FFFFFF` | 5,74:1 |
| `#792D35` sur `#FFFFFF` | 9,38:1 |
| `#202020` sur `#FFFFFF` | 16,29:1 |

Le blanc sur champagne n'est pas utilisé ; sur le survol `#BC985C`, le texte restant anthracite donne 6,04:1. Aucune conformité WCAG complète déclarée.

## Contrôles

- Chevauchements involontaires : 0 sur les deux planches. Les superpositions internes des cartes et des boutons sont intentionnelles.
- Éléments hors cadre : 0 après correction des boutons mobiles.
- Textes tronqués involontairement : 0.
- Débordement horizontal mobile : 0.
- Aperçus desktop et mobile transmis dans la conversation.

## Exports

| Fichier | Dimensions SVG | Octets | SHA-256 |
| --- | --- | ---: | --- |
| 01-C01-Accueil-Desktop.svg | 1440 × 2200 | 133937 | `3e8618ff2a5bc96bb8d9f045119fa620d05d1a4e872747a723d7cbe3e207d05b` |
| 02-C01-Accueil-Mobile.svg | 390 × 2280 | 78795 | `73b73dd17490c67df934210380e78126d7c8443c2096f11559dd8a36f64a7d05` |

Les deux SVG ont été contrôlés comme du XML valide. Aucun PNG natif n'a été simulé.

## Réserves et statut

- Zoning C01 : la mention « Comment commander » comporte quatre étapes, dont « Réserver ». La maquette suit le zoning, pas la formulation en trois étapes de l'ordre de mission ; cet écart est documenté.
- Horaires détaillés non inventés : mention « à confirmer ».
- Sections catégories et sélection de repas : le zoning C01 ne les décrit pas explicitement ; elles sont traitées comme prolongement de la carte selon RM-01 et RM-02, sans nouvelle fonctionnalité.
- Aucun test clavier, lecteur d'écran ou prototype interactif.
- Statut : desktop et mobile réalisés, en attente de validation de la direction artistique.
