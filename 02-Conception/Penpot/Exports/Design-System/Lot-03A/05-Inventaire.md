# Inventaire — Lot 3A — Food sur commande

Fichier Penpot contrôlé : `food sur commande`, identifiant `7d3e61e0-34c6-81f6-8009-056bf70cc4c9`.
Contrôle effectué le 30 novembre 2026 en lecture seule, puis après correction. Aucune validation finale reçue.

## Pages et planches

Sept pages présentes : 00 à 06. La page active de travail est `02 — Composants`.

| Planche | x | y | Largeur | Hauteur |
| --- | ---: | ---: | ---: | ---: |
| Lot3A / Boutons | 0 | 0 | 1700 | 1800 |
| Lot3A / Formulaires | 1800 | 0 | 2000 | 4900 |
| Lot3A / Instances | 3900 | 0 | 1400 | 1200 |

La hauteur de la planche Formulaires passe de 2600 à 4900 pour accueillir les quinze familles. Les éléments existants n'ont pas été déplacés horizontalement.

## Fondations réutilisées

| Élément | Nombre constaté |
| --- | ---: |
| Couleurs de la bibliothèque | 22 |
| Styles typographiques | 16 |
| Tokens (8 espacements, 4 dimensions, 2 rayons, 2 largeurs de bordure) | 16 |
| Composants d'icônes Lucide | 34 |
| Polices | Playfair Display SC et DM Sans |
| Pages du fichier | 7 |

## Composants et variantes

La bibliothèque locale contient 58 composants : 34 icônes, 22 groupes de variantes et 2 composants autonomes hérités d'une création interrompue (`Normal`, `Survol`), conservés sans suppression.

### Boutons — 7 familles, 5 états chacune

États : Normal, Survol, Focus, Désactivé, Chargement.

1. Bouton Principal — composant et variantes créés au lot 2, réutilisés sur la planche par cinq instances liées.
2. Bouton Secondaire — les états Normal et Survol, vides après le crash, ont été complétés à partir des créations interrompues conservées.
3. Bouton Tertiaire.
4. Bouton Confirmation.
5. Bouton Danger.
6. Bouton Avec icône.
7. Bouton Icône seule.

Total : 35 variantes de boutons. Le survol primaire utilise `#BC985C`. Le chargement utilise l'icône `Icone.Chargement` et le libellé « Chargement… ».

### Formulaires — 15 familles, 6 états chacune

États : Vide, Rempli, Focus, Erreur, Succès, Désactivé.

Familles préexistantes : Champ Texte, Champ Email, Champ Téléphone, Champ Mot de passe, Champ Numérique, Champ Recherche. Les états Succès manquants de Champ Numérique et Champ Recherche ont été ajoutés.

Familles créées pendant le lot 3A : Zone de texte, Liste déroulante, Case à cocher, Bouton radio, Interrupteur, Sélecteur de date, Sélecteur de créneau, Texte d'aide, Message d'erreur.

Total : 90 variantes de formulaires. Hauteur de champ 48 px, rayon 8 px, contour de focus 2 px, couleurs d'erreur et de succès issues des 22 couleurs validées.

### Instances

22 instances liées sont présentes sur `Lot3A / Instances` : 7 boutons et 15 champs. Toutes répondent à `component()` avec un état de variante lisible.

Test de changement de variante : `Instance / Bouton Principal / Normal — Lot3A` : Normal → Focus → Normal, avec relevé de `variantProps` après chaque opération.

Test de propriété modifiable : sur `Instance / Zone de texte / Rempli`, le texte « Bonjour, je souhaite… » a été remplacé par « Texte modifié dans instance », puis restauré par `resetOverrides()` sans modifier le composant principal.

## Exports SVG

| Fichier | Octets | SHA-256 |
| --- | ---: | --- |
| 01-Vue-ensemble-planches.svg | 683885 | `1F5F26C4E722B0C125BE1AE067B1795672EE75E3198E4996C407CCE47BC0A95E` |
| 02-Boutons.svg | 188058 | `50D8CEE53906A9E8C85DE6E08F2DF8AC36B849690D07F8EC09B3BDC1321A383D` |
| 03-Formulaires.svg | 395887 | `2DB8215DA61C56E59C5ACADFBE91CEDB8AFEBC8304B8CE8DD824E89CEF9916E8` |
| 04-Instances.svg | 100211 | `CF9D4349206DFEF58C3A02424A2C43AB010029872A2B377186F289AD30ED0089` |

Les captures PNG ont été produites par l'outil Penpot et visualisées dans la session. L'outil ne fournit pas de chemin d'enregistrement local pour le PNG : aucun fichier PNG natif n'a pu être écrit dans ce dossier. Les SVG ci-dessus sont les preuves exportables conservées sur disque.
