# Inventaire final — Validation du lot 3A

Fichier Penpot : `food sur commande` — `7d3e61e0-34c6-81f6-8009-056bf70cc4c9`. Page de design system : 02 — Composants. Intervention exceptionnelle sur la page 01 — Fondations pour le composant maître.

## Références graphiques natives

| Référence | Avant | Après | Détail |
| --- | ---: | ---: | --- |
| Pages | 7 | 7 | Aucune page ajoutée ou supprimée |
| Couleurs | 22 | 25 | 22 couleurs conservées + 3 couleurs de survol validées |
| Styles typographiques | 16 | 16 | Inchangés |
| Tokens | 16 | 16 | Inchangés |
| Icônes Lucide | 34 | 34 | Inchangées |
| Composants de bibliothèque | 58 | 58 | Identifiants conservés |
| Groupes de variantes | 22 | 22 | 7 boutons + 15 formulaires |
| Variantes | 125 | 125 | 112 actives, 13 historiques masquées |
| Instances liées | 22 | 22 | Aucune détachement |

Nouvelles couleurs de bibliothèque :

| Nom | Valeur | Identifiant | Usage vérifié |
| --- | --- | --- | --- |
| Bordeaux survol | `#5E2229` | `5d5dd085-5850-80ea-8009-05e7f81421eb` | Bouton Secondaire / Survol |
| Vert confirmation survol | `#0E4A26` | `5d5dd085-5850-80ea-8009-05e7f902a8d3` | Bouton Confirmation / Survol |
| Rouge danger survol | `#7A1515` | `5d5dd085-5850-80ea-8009-05e7f92b57a3` | Bouton Danger / Survol |

Les trois fills des rectangles de survol portent désormais un `fillColorRefId` vers ces références natives.

## Composant maître Bouton Principal

Identifiant du groupe : `82b28bdc-d30d-80f6-8009-057b2a4aff45`, sur la page 01 — Fondations. Cinq variantes conservées avec leurs identifiants natifs.

| État | Fond | Référence liée | Texte | Focus | Détail |
| --- | --- | --- | --- | --- | --- |
| Normal | `#D0AC70` | Champagne | Commander | — | Texte anthracite `#202020` |
| Survol | `#BC985C` | Champagne survol | Commander | — | Texte anthracite |
| Focus | `#D0AC70` | Champagne | Commander | `#202020`, 2 px | Visible sur fond clair |
| Désactivé | `#E5E5E5` | Gris désactivé | Créneau complet | — | Texte `#666666` |
| Chargement | `#D0AC70` | Champagne | Chargement… | — | Icône loader-circle anthracite |

Les noms d'états intégrés au composant ont été masqués. Les annotations restent sur la page 02.

Test d'héritage : une instance temporaire a été créée depuis la variante Normal, puis successivement passée en Survol et Chargement. Les couleurs, références, libellés et couleurs d'icône ont été relevés à chaque étape, puis l'instance de test a été retirée. Six instances existantes ont ensuite été remises à zéro par `resetOverrides()` : cinq sur la planche Boutons et une sur la planche Instances. Toutes restent liées et héritent du maître corrigé.

## Planches

| Planche | Coordonnées | Taille | Chevauchements | Hors cadre |
| --- | --- | --- | ---: | ---: |
| Lot3A / Boutons | 0, 0 | 1700 × 1800 | 0 | 0 |
| Lot3A / Formulaires | 1800, 0 | 2000 × 4900 | 0 | 0 |
| Lot3A / Instances | 3900, 0 | 1400 × 1400 | 0 | 0 |

## Exports SVG et empreintes

22 SVG exportés dans ce dossier. Tous ont été analysés comme du XML valide.

| Fichier | Octets | SHA-256 |
| --- | ---: | --- |
| 01-Vue-ensemble.svg | 1413405 | `9f8fc880880f1d09a0dcc281f35de6538a90bee9b2a044d80c8cb9b743aaa40d` |
| 02-Boutons.svg | 226819 | `d16889d0b1db31d7d7c406230e24be11739e530d72187dca37db10730d8e161e` |
| 03-Formulaires.svg | 999001 | `377555f56bcd4d1aa0efa93af2a615087b178d4165544866828b6afb437eaea5` |
| 04-Instances.svg | 187856 | `f5037c034063f402acb9b8c7d802dbfb8b0f50dcf33f2628ff5731fda98a4edb` |
| 05-Bouton-Principal.svg | 20963 | `2245debe30e1fc68c196e77645c576d54eb8da4595314ffe9372675f8ebc5cbc` |
| 06-Bouton-Secondaire.svg | 20717 | `2e81e60e9a839e7909b64cabab354c3f88b99dbaf3a8b437a59bf83e64a04055` |
| 07-Bouton-Tertiaire.svg | 22062 | `c745e667e46da72434d1a3f619546b40295c06b504b6810999368cb40e2f23df` |
| 08-Bouton-Confirmation.svg | 20616 | `17a2f3649ff30407f7b41b5257e9c1d302d5dfea0fc73daa3c2add2c711852b5` |
| 09-Bouton-Danger.svg | 20617 | `fd77a94bdeb0ef673c5558d5148912a1857f931ea5820e2e40f73bb955a2333f` |
| 10-Bouton-Avec-icone.svg | 42418 | `d2bf71e70c006cb452fd17d0300709ada3b929fa1730d02056ffbc5b40a517c5` |
| 11-Bouton-Icone-seule.svg | 35818 | `e45c0e6bbad1dd0370a3feb0dbd4d5f7787a323fa14c2409cefaeee474ebf4e5` |
| 12-Champ-Texte.svg | 33281 | `2ee0cd6d769bb25ca197cb3c0004fca1186ddb80532d0e21f54adcbc1932790e` |
| 13-Champ-Mot-de-passe.svg | 38589 | `3437d8d3c3ae21e9d1bdc53a3f362d33e0bc09f78926573e22b17f05156a76c7` |
| 14-Zone-de-texte.svg | 49797 | `4ee1f20cbaa4c89d047874021cb6affd8ad60ec7a7d0a36c26f0a4f2677197f8` |
| 15-Liste-deroulante.svg | 58140 | `6cfa327cd4ac3cd7f6249757ad18f824baad30b0e775975ccf0481e0ce770ae6` |
| 16-Case-a-cocher.svg | 48690 | `4cae4b980133b6b1d1921793eebdd0f13a0b026620de5a358813f4ab351a1853` |
| 17-Bouton-radio.svg | 47308 | `79ad2c4ad334a89f5733d5075da9a6e88f0e0dae4a24a59836ec593a61968446` |
| 18-Interrupteur.svg | 46462 | `0091dbe13c943fb38b61d10c2b90ad87ea9b2ce77614c8f05f4bb06cbd94337f` |
| 19-Selecteur-de-date.svg | 91345 | `489e5113f2ada94e8dd13f89a7d73bd2cf7c400bda24d9e823b43d19c988bb4b` |
| 20-Selecteur-de-creneau.svg | 77661 | `bde6162115eee0e6b4db1945a2db7cd0cd3f49d2f411eaa5deaa61db68f116b9` |
| 21-Texte-daide.svg | 71238 | `23d7acb4613cb3e01382019009eacda9f90f7eb32f851ab065ef435339d99332` |
| 22-Message-derreur.svg | 90131 | `6c684a2cd72b1d30d4c213d493c780a6c2984c2d6e3b5b68349a3a4ff7683fb3` |

Les captures PNG ont été visualisées dans la session. L'outil Penpot ne fournit pas de chemin d'enregistrement local pour le PNG ; aucun PNG natif n'a été écrit ni simulé.

## Réserves

- Le focus sur fond sombre reste à démontrer dans les futures maquettes.
- Aucun test de lecteur d'écran ni de navigation clavier n'a été réalisé.
- Aucune validation définitive de ChatGPT n'est jointe à ce dossier.
