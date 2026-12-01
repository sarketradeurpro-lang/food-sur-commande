# Inventaire final — Lot 3D

Fichier Penpot : `food sur commande` — `7d3e61e0-34c6-81f6-8009-056bf70cc4c9`. Page : 02 — Composants. Contrôle final du 1er décembre 2026.

## Compteurs finaux

| Élément | Quantité |
| --- | ---: |
| Pages du fichier | 7 |
| Couleurs natives | 25 |
| Styles typographiques | 16 |
| Tokens | 16 |
| Icônes Lucide | 34 |
| Composants de bibliothèque | 162 |
| Familles cumulées lots 3A à 3C | 70 |
| Familles du lot 3D | 56 |
| Instances liées du lot 3D | 56 |
| Statuts métier | 20 |
| Écrans du zoning | 42 |
| Planches du lot 3D | 8 |
| Exports SVG valides | 29 |

## Contrôles finaux

| Critère | Résultat |
| --- | --- |
| Chevauchements involontaires sur les huit planches | 0 |
| Éléments hors cadre | 0 |
| Instances détachées | 0 |
| Instances liées | 56 / 56 |
| Changements de variante testés | 23 |
| Restaurations conformes | 56 |
| Test d'héritage | réussi |
| Validité XML des 29 SVG | 29 / 29 |

Test d'héritage : sur `Instance 3D / Carte indicateur`, la valeur « 12 480 € » a été remplacée par « 9 999 € (test) », puis restaurée par `resetOverrides()`. Le composant principal n'a pas été modifié.

Deux familles manquantes ont été rétablies sans recréation : `Fermeture exceptionnelle` et `Avertissement commandes existantes`. Leurs instances existantes ont été reliées aux nouveaux composants par `swapComponent()`, sans détachement. Le composant principal « Carte indicateur » a retrouvé son nom d'instance après le test d'héritage.

## Corrections fonctionnelles documentées

- Icône de corbeille remplacée par une icône d'interdit dans les actions contextuelles, afin de ne pas suggérer une suppression définitive interdite par les règles métier.
- Photographies WebP existantes réutilisées dans la ligne article administrateur et la zone photographie.
- État « Sélectionné » du créneau renforcé par un contour bordeaux de 2 px et un libellé explicite avec places restantes.
- Indicateurs de capacité libellés « Commandes : x / 15 ».
- Décisions validées pour les horaires consignées : J0 à J+6, créneaux de 30 minutes, 15 commandes au maximum, délai minimal de 30 minutes, fermetures par journées entières, maintien des commandes payées, remboursement intégral si la commande ne peut être honorée.
- Distinctions précisées dans la demande RGPD : suppression sur demande, désactivation réversible, anonymisation définitive sous réserve des obligations de conservation. Aucun secret ni donnée bancaire affiché.
- Titres principaux, indication du lot et titres de sections ajoutés ou réorganisés sur les huit planches.

## Contrastes calculés

| Premier plan | Arrière-plan | Ratio | Seuil |
| --- | --- | ---: | --- |
| `#666666` | `#FFFFFF` | 5,74:1 | ≥ 4,5:1 |
| `#202020` | `#F4EFE7` | 14,23:1 | ≥ 4,5:1 |
| `#FFFFFF` | `#792D35` | 9,38:1 | ≥ 4,5:1 |
| `#991B1B` | `#FEE2E2` | 6,80:1 | ≥ 4,5:1 |
| `#166534` | `#DCFCE7` | 6,49:1 | ≥ 4,5:1 |
| `#92400E` | `#FEF3C7` | 6,37:1 | ≥ 4,5:1 |
| `#1D4ED8` | `#EFF6FF` | 6,16:1 | ≥ 4,5:1 |
| `#202020` | `#E5E5E5` | 12,93:1 | ≥ 4,5:1 |
| `#FFFFFF` | `#166534` | 7,13:1 | ≥ 4,5:1 |
| `#FFFFFF` | `#991B1B` | 8,31:1 | ≥ 4,5:1 |

Valeurs des lots 3B et 3C jointes au rapport final. Aucune conformité WCAG complète n'est déclarée sur la seule base de ces contrôles graphiques.

## Exports SVG et empreintes SHA-256

Les 29 fichiers ont été analysés comme du XML valide avec une racine `{http://www.w3.org/2000/svg}svg`.

| Fichier | SHA-256 |
| --- | --- |
| 01-Navigation-administrative.svg | `d2399d58f8cf6f9ab9504c60b2dbaf59c68660bc844092ab4db929a29e3255ad` |
| 02-Tableau-de-bord.svg | `99609af757859987ebf5633bfde96f85936d277f59b008fd9d7cdf8744ec09b4` |
| 03-Gestion-catalogue.svg | `ccfc900005add42adf282c576f1dcc98c018c4bf1fe20bf4c242901e77181c0b` |
| 04-Horaires-creneaux.svg | `8552fafe9031c90a9b205b2e77b0bfda652ff2a2e739fd5ffabe6f6ee326182e` |
| 05-Gestion-utilisateurs.svg | `5e5c3a1833edce0c157bfaa1cf135df61853d54aa68424936d6e826fab39cac4` |
| 06-Annulations-remboursements.svg | `820088ba840bd19ac6d9e0ad36244109d8b1896b41eb4334cbfed3e9646c5b5e` |
| 07-Feedback-etats.svg | `01663a97984aa81c6a0270aba70fecf67cf57fb8a684bf6aa5980781e1afbb0d` |
| 08-Instances-liees.svg | `49ded6db70c4e55632b2227b2b74f3028dbbf40660c11329df4fa684578b1ca9` |
| 09-En-tete-colonne.svg | `d0b0b5529e81ccebc31f1cfca6990614d9fb5f1cc4a001f5b56c8fcdc4ede3b1` |
| 10-Ligne-tableau.svg | `053d766d8da07b2106b8e736ba663628df360fafb00939f2449af94c339f26bc` |
| 11-Selection-element.svg | `c8b43dcdbc63e100f807caf327e4c7c740ac96b7f0c085cecb6fff0ec2b022f0` |
| 12-Filtre-administratif.svg | `f27ff61530fd6e8419097eae4cc9d2c61a12a4eda649e2973a5e5e12631cf2b6` |
| 13-Carte-indicateur.svg | `ad13d81bb1c21731e49aa2fcba6d7be8ab0cca0727eaa81ffa59dcb26aa3be8c` |
| 14-Selecteur-periode.svg | `07c0ecd335b7bd1f2ea573233b3902f61ae8d90525b233c569d483ffff2caaad` |
| 15-Graphique-indicateur.svg | `1120a34100133069a448108e71f6a540f1e0706dd1a470a612c677c709e5793a` |
| 16-Evolution-indicateur.svg | `f441acc98d0bb9094af87b433fb8b19f4465bcb3e2f8f8cfc181829ccafc8a31` |
| 17-Ligne-article.svg | `ddbc7585994debeaf9d86ce04141d4353eea0e58cdecc966f0290b6938a0c6d5` |
| 18-Indicateur-activation.svg | `5bdd54da84d2b8515f1409833426495e57883e7ac8f07e89205292c7a6b5cd68` |
| 19-Action-catalogue.svg | `bb0598d008471f125dd7f427a69d64bccbaad2d1a9412abaeb653ce76e6e6eaa` |
| 20-Jour-semaine.svg | `e4880f2c1ab22dcf8403e7b59c2bde81ecf5bc2deae3ad51d3e9bfa4ed954289` |
| 21-Creneau.svg | `81ff732eea7cde8260b5274b5c63243f44bd968081cf1971e7468aee1b8045bf` |
| 22-Capacite.svg | `476f131252224c532c1d0e37efd044bbbb2a615d4c50539163c3312a0934872b` |
| 23-Ligne-employe.svg | `160e51e016ea33a29eda040e44e1f1023623796f637250904e9d02a3253b7799` |
| 24-Ligne-client.svg | `45380a0f907dacd093690349f0c934311594229cc04c02d0889ec180ca7d7ef8` |
| 25-Indicateur-compte.svg | `d15f10c57869e59d04e147dc4fe5936446eb8172d52447ceb598d66aab831e4c` |
| 26-Action-compte.svg | `b1574a8aa6430f832ac3299edd19dbc4e4d29b76e7771cbdf6f09c8c8f51a96a` |
| 27-Demande-annulation.svg | `e1c3f31263f7ea92281264701a3784983dcd081f0fb30ac96f2b5f6576335ceb` |
| 28-Action-decision.svg | `9055c176fe2dda3a065b769869b6b8896e55e6c7f4415d99c695e0bebd281002` |
| 29-Message-retour.svg | `e5e66af15974afda1c19214101f191d5750d5a38f8c26942d272bfbfda6bb319` |

Les fichiers 01 à 08 sont les planches complètes. Les fichiers 09 à 29 sont des vues détaillées ; pour les fichiers 23 à 29, l'export a été réalisé depuis le composant principal de la famille lorsque le conteneur de variantes ne pouvait pas être exporté.

## Réserve technique

L'outil Penpot disponible permet de visualiser les PNG dans la session mais ne fournit pas de chemin d'enregistrement local. Aucun PNG natif n'a été écrit ni simulé. Les huit aperçus corrigés ont été présentés dans la conversation et les SVG constituent les preuves conservées sur disque.
