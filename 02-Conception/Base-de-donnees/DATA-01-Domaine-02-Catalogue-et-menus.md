# DATA-01 — Domaine 02 — Catalogue et menus

**Projet :** Food sur commande — DWWM.  
**Statut :** modèle conceptuel corrigé, option B retenue, en attente de validation ChatGPT et du chef de projet.  
**Périmètre :** catégories, articles simples, menus composés, groupes de choix, ingrédients, allergènes, prix courants, photographies, disponibilité.  
**Hors périmètre :** panier, commandes, paiements, offres anti-gaspillage, audit détaillé.

## 1. Objectif et périmètre

Décrire un catalogue unique d’articles commercialisés :

- articles simples ;
- menus composés ;
- catégories dynamiques ;
- trois groupes de choix par menu ;
- ingrédients et allergènes ;
- prix TTC courant ;
- photographies WebP ;
- disponibilité et activation.

L’option B est retenue : une entité `ARTICLE` commune, avec `type_article` simple ou menu. L’option A reste mentionnée dans l’historique des décisions, mais n’est plus un modèle actif.

## 2. Règles métier et arbitrages

### Règles

- **RM-01** : six catégories dynamiques, sans sous-catégorie.
- **RM-02** : fiche produit, photo, prix TTC, ingrédients, allergènes, disponibilité, désactivation si historique.
- **RM-03** : menu personnalisable, repas principal, accompagnement, boisson.
- **RM-04** : disponibilité manuelle employé/admin, produit indisponible visible et non commandable.
- **RM-27** : permissions admin/employé.
- **V08** : affichage des informations alimentaires.

### Orientations B1 à B12

- **B1** : un repas principal, un accompagnement, une boisson par menu.
- **B2** : disponibilité du menu calculée.
- **B3** : catégorie Menus dynamique.
- **B4** : nom unique par catégorie.
- **B5** : prix modifié par admin, journalisé.
- **B6** : photos WebP, chemin en base.
- **B7** : allergènes de menu dérivés des composants.
- **B8** : produit dans plusieurs menus.
- **B9** : historique de disponibilité dans le journal du domaine 08.
- **B10** : prix TTC, TVA à vérifier.
- **B11** : prix courant dans le catalogue, prix acheté dans la commande.
- **B12** : comparaison A/B effectuée ; option B retenue.

### Arbitrages complémentaires

- **N6** : noms normalisés (espaces superflus supprimés, comparaison insensible à la casse).
- **N7** : information allergène renseignée ou inconnue ; pas de commercialisation si information obligatoire manquante.
- **N8** : option B, article commun.
- **N9** : contrôle WebP, taille et chemin ; limite de taille à définir.
- **N10** : code stable de catégorie, indépendant du libellé, avec contrôle de compatibilité.

### Décisions S9 à S15

- **S9** : `famille_article` stable pour les articles simples ; indépendante du libellé de catégorie.
- **S10** : une catégorie désactivée masque ses articles et interdit leur nouvelle commande.
- **S11** : recalcul de la disponibilité des menus concernés.
- **S12** : réactivation d’une catégorie sans réactivation automatique des articles désactivés.
- **S13** : pas de commercialisation si une information alimentaire obligatoire manque.
- **S14** : normalisation des noms de catégories et d’articles.
- **S15** : la commande conserve nom, prix unitaire, quantité et composition achetés.

## 3. Entités

| Entité | Rôle |
|---|---|
| `CATEGORIE` | Classement dynamique, code stable |
| `ARTICLE` | Article simple ou menu |
| `GROUPE_CHOIX` | Groupe obligatoire d’un menu |
| `INGREDIENT` | Référentiel réutilisable |
| `ALLERGENE` | Référentiel réutilisable |

## 4. Dictionnaire des données

### `CATEGORIE`

| Propriété | Signification | Domaine | Obl. | Contraintes | Exemple | Règle |
|---|---|---|---|---|---|---|
| `id_categorie` | Identifiant | Entier | Oui | Unique | 1 | RM-01 |
| `code` | Code stable | Chaîne 40 | Oui | Unique, non modifiable | burgers | N10 |
| `nom` | Nom affiché | Chaîne 80 | Oui | Unique | Burgers | RM-01 |
| `actif` | Catégorie utilisable | Booléen | Oui | — | vrai | RM-01 |
| `ordre` | Ordre d’affichage | Entier | Oui | ≥ 0 | 1 | RM-01 |

### `ARTICLE`

| Propriété | Signification | Domaine | Obl. | Contraintes | Exemple | Règle |
|---|---|---|---|---|---|---|
| `id_article` | Identifiant | Entier | Oui | Unique | 101 | N8 |
| `type_article` | Type | Énumération | Oui | simple, menu ; immuable si utilisé | simple | N8 |
| `famille_article` | Famille simple | Énumération | Conditionnel | repas_principal, accompagnement, boisson, autre ; nul pour un menu | repas_principal | S9 |
| `nom` | Nom commercial | Chaîne 120 | Oui | Unique par catégorie après normalisation | Burger classique | B4, N6 |
| `description` | Description | Texte | Oui | — | Pain, steak, cheddar | RM-02 |
| `photo_webp` | Chemin WebP | Chaîne 255 | Conditionnel | Obligatoire si commercialisable | /img/burger.webp | B6, N9 |
| prix_ttc_cents | Prix courant TTC | Montant entier en centimes | Oui | ≥ 0. Le seuil facturable est recontrôlé à la vente. | 1250 | B1-06, F3-06 |
| `disponible` | Disponibilité simple | Booléen | Conditionnel | Simple seulement ; menu calculé | vrai | RM-04 |
| `actif` | Commercialisé | Booléen | Oui | Admin ; désactivation si historique | vrai | RM-02 |
| `allergenes_renseignes` | Information renseignée | Booléen | Conditionnel | Simple seulement | vrai | N7 |
| `date_creation` | Création | Date-heure | Oui | — | 2026-11-30 | RM-02 |
| `date_maj` | Mise à jour | Date-heure | Oui | — | 2026-11-30 | RM-02 |
| `date_desactivation` | Désactivation | Date-heure | Non | — | — | RM-02 |
| `motif_desactivation` | Motif | Chaîne | Non | — | Retrait de carte | RM-02 |

### `GROUPE_CHOIX`

| Propriété | Signification | Domaine | Obl. | Contraintes | Exemple | Règle |
|---|---|---|---|---|---|---|
| `id_groupe` | Identifiant | Entier | Oui | Unique | 301 | B1 |
| `type_groupe` | Famille | Énumération | Oui | repas_principal, accompagnement, boisson | boisson | B1 |
| `libelle` | Libellé | Chaîne 80 | Oui | — | Choisir une boisson | B1 |
| `ordre` | Ordre | Entier | Oui | ≥ 0 | 3 | B1 |

### `INGREDIENT`

| Propriété | Signification | Domaine | Obl. | Contraintes | Exemple | Règle |
|---|---|---|---|---|---|---|
| `id_ingredient` | Identifiant | Entier | Oui | Unique | 1 | RM-02 |
| `nom` | Nom | Chaîne 80 | Oui | Unique | Cheddar | RM-02 |

### `ALLERGENE`

| Propriété | Signification | Domaine | Obl. | Contraintes | Exemple | Règle |
|---|---|---|---|---|---|---|
| `id_allergene` | Identifiant | Entier | Oui | Unique | 1 | RM-02 |
| `nom` | Nom | Chaîne 80 | Oui | Unique | Gluten | RM-02 |

## 5. Associations et cardinalités

Relations possédées par ce domaine. Le lien formulé réciproquement dans un autre domaine ne crée pas une seconde association. Voir la [matrice de référence](DATA-01-Matrice-associations.md).

| ID | Entité A | Card. A | Verbe | Card. B | Entité B | Condition |
| --- | --- | --- | --- | --- | --- | --- |
| AS-D02-01 | CATEGORIE | 0,n | Classer | 1,1 | ARTICLE | Six catégories. Aucune sous-catégorie. |
| AS-D02-02 | ARTICLE | 0,n | Composer | 0,n | INGREDIENT | Le menu dérive la composition de ses choix. |
| AS-D02-03 | ARTICLE | 0,n | Déclarer | 0,n | ALLERGENE | Inconnu ne vaut pas absence. |
| AS-D02-04 | ARTICLE | 0,n | Structurer | 1,1 | GROUPE_CHOIX | Zéro à trois en brouillon. Trois groupes complets à la vente. |
| AS-D02-05 | GROUPE_CHOIX | 0,n | Autoriser | 0,n | ARTICLE | Pas de menu récursif. Au moins une option disponible pour vendre. |

## 6. Contraintes complémentaires

- `CATEGORIE.code` unique, stable ; `code = menus` pour les menus ; un article simple n’est pas dans `menus`.
- Nom unique par catégorie, après normalisation (casse, espaces).
- Aucune sous-catégorie.
- Prix TTC ≥ 0.
- Photo WebP obligatoire pour un article commercialisable.
- `disponible` et `actif` distincts.
- Menu commercialisable : exactement trois groupes, un de chaque type.
- Un choix exactement dans chaque groupe.
- Produit autorisé compatible avec le groupe.
- Aucun menu dans un menu.
- Disponibilité de menu calculée.
- Article historiquement commandé conservé.
- D04 puis D05 figent libellé, références d’origine, prix TTC accepté en centimes, quantité, composition réellement choisie, remise et informations alimentaires nécessaires. D07 reprend la composition effectivement préparée pour les reventes. Aucun doublon systématique des photos.
- Contrôle serveur des permissions.
- Journalisation des modifications sensibles (domaine 08).
- `allergenes_renseignes` cohérent ; information incomplète = non commercialisable.
- Pour un menu, complétude dérivée des composants ; pas de saisie contradictoire.
- `famille_article` obligatoire pour un article simple ; nulle pour un menu.
- Un groupe n’accepte que la famille correspondant à son type.
- Catégorie désactivée : articles masqués, non commandables, non sélectionnables dans les menus.
- Réactivation d’une catégorie : aucun article individuellement désactivé n’est réactivé.
- Recalcul de la disponibilité des menus après changement de catégorie, d’article ou de disponibilité.
- Un article dont une information alimentaire obligatoire manque n’est pas commercialisable.

## 7. Prix et disponibilité

Les six catégories initiales sont Burgers, Sandwichs, Accompagnements, Boissons, Desserts et Menus. Aucune sous-catégorie. La compatibilité de groupe se fonde sur la famille stable. Le contrôleur distingue inconnue, liste d’allergènes déclarés et absence déclarée après contrôle. Une information obligatoire inconnue bloque la commercialisation. Le contrôle WebP vérifie le format et un chemin autorisé. La limite de taille reste RES-03.

### Prix

- `ARTICLE.prix_ttc` est le prix courant.
- Aucune entité `PRIX_*_HISTORIQUE`.
- Le prix payé est conservé dans la ligne de commande (domaine 05).
- Le montant payé est conservé dans le paiement (domaine 06).
- Les changements sont journalisés (domaine 08).

Exemple : burger 12,50 €, commande payée 12,50 €, nouveau prix 14,00 € ; l’ancienne commande reste à 12,50 €.

### Disponibilité

- Article simple : `disponible` et `actif`.
- Menu : `actif` et disponibilité calculée.
- Menu commandable si au moins un article simple actif et disponible dans chacun des trois groupes.
- Article indisponible visible, non commandable.
- Article désactivé conservé si historique.
- Aucun stock, aucune réinitialisation quotidienne automatique.

## 8. Dépendances avec les autres domaines

| Domaine | Dépendance |
|---|---|
| 01 | Admin/employé, permissions |
| 03 | Aucun lien direct |
| 04 | Référence article, prix applicable, disponibilité |
| 05 | Ligne de commande, nom/prix/composition figés |
| 06 | Montant payé |
| 07 | Offre anti-gaspillage sur article |
| 08 | Audit des modifications |

## 9. Scénarios documentaires — 51

Les identifiants historiques sont conservés dans la colonne ID antérieur. Les cas « Ajout F » couvrent une lacune du diagnostic. Tous les cas sont documentaires et préparent des essais avec données fictives.

| ID | Titre / objectif | Acteur | Références | Entités | Préconditions | Données fictives | Action | Résultat fonctionnel | Résultat sur les données | Invariant | Preuve future | Type | État |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| D02-S01 | Création d’une catégorie Burgers | Administrateur | RM-01 | CATEGORIE | Admin connecté, catégorie Burgers absente | Burgers, ordre 1, active | Créer la catégorie | Catégorie créée | Une ligne CATEGORIE Burgers | Nom unique et code stable | Réponse + ligne CATEGORIE | Nominal | Conforme — non exécuté |
| D02-S02 | Modification de l’ordre et du libellé d’une catégorie | Administrateur | RM-01 | CATEGORIE | Catégorie Burgers active, ordre 1 | Burgers Premium, ordre 2 | Modifier | Libellé et ordre mis à jour | Même identifiant, code inchangé | Le code stable ne change pas | Réponse + ligne | Nominal | Conforme — non exécuté |
| D02-S03 | Création d’un article Burger Signature | Administrateur | RM-02, B1-06 | ARTICLE, CATEGORIE | Catégorie Burgers active | Burger Signature, 12,50 €, photo burger.webp, famille repas_principal | Créer l’article | Article créé | Une ligne ARTICLE active | Nom unique par catégorie | Réponse + ligne | Nominal | Conforme — non exécuté |
| D02-S04 | Modification de la description et de la photo | Administrateur | RM-02 | ARTICLE | Burger Signature existant | Description « steak, cheddar, pain » ; photo burger2.webp | Modifier | Description/photo mises à jour | Identifiant et prix inchangés | Aucune modification du prix par cette action | Réponse + ligne | Nominal | Conforme — non exécuté |
| D02-S05 | Modification du prix courant | Administrateur | RM-02, B1-06 | ARTICLE | Burger Signature à 12,50 € | Nouveau prix 13,50 € | Modifier le prix | Nouveau prix courant 13,50 € | Prix courant actualisé, historique conservé | Le prix payé des commandes passées reste inchangé | Réponse + deux états | Nominal | Conforme — non exécuté |
| D02-S06 | Article rendu indisponible | Employé | RM-04 | ARTICLE | Burger Signature actif et disponible | disponible=false | Basculer la disponibilité | Article visible mais non commandable | Une ligne ARTICLE disponible=false | L’indisponibilité ne désactive pas l’article | Réponse + ligne | Nominal | Conforme — non exécuté |
| D02-S07 | Ajout d’un article indisponible au panier | Client | RM-04, F2-02 | ARTICLE, PANIER | Burger Signature actif, disponible=false, panier à 2 lignes | Burger Signature, quantité 1 | Ajouter au panier | Refus et signalement | Panier conserve 2 lignes | Un article indisponible ne peut être ajouté | Réponse + état panier | Négatif | Conforme — non exécuté |
| D02-S08 | Réactivation d’un article désactivé | Administrateur | RM-02 | ARTICLE | Burger Signature actif=false | Activer l’article | Réactiver | Article actif mais non automatiquement disponible | actif=true, disponible=false | La réactivation ne rend pas disponible | Réponse + ligne | Limite | Conforme — non exécuté |
| D02-S09 | Désactivation d’un article historique | Administrateur | RM-02, B1-06 | ARTICLE, LIGNE_COMMANDE | Burger Signature présent dans une commande payée | actif=false, motif retrait de carte | Désactiver | Article retiré de la vente, historique conservé | Ligne historique inchangée | Une désactivation ne supprime pas l’historique | Réponse + ligne historique | Nominal | Conforme — non exécuté |
| D02-S10 | Prix d’une commande payée après changement du catalogue | Administrateur | RM-02, B1-06 | ARTICLE, LIGNE_COMMANDE | Commande payée avec burger à 12,50 € | Nouveau prix 13,50 € | Modifier le prix | Commande historique toujours à 12,50 € | Prix snapshot inchangé | Aucun recalcul rétroactif | Réponse + commande | Nominal | Conforme — non exécuté |
| D02-S11 | Création d’un menu avec trois groupes | Administrateur | RM-03, B1-05 | ARTICLE, GROUPE_CHOIX | Catégorie Menus active | Menu Midi, 16,50 €, groupes principal/accompagnement/boisson | Créer le menu | Menu brouillon avec trois groupes | Un ARTICLE type menu + 3 groupes | Trois groupes obligatoires | Réponse + groupes | Nominal | Conforme — non exécuté |
| D02-S12 | Composition autorisée d’un menu | Client | RM-03 | ARTICLE, GROUPE_CHOIX, MENU_PRODUIT | Menu Midi actif, trois groupes | Burger Signature + frites + eau | Sélectionner la composition | Composition acceptée | Ligne menu avec trois choix | Une option compatible par groupe | Réponse + composition | Nominal | Conforme — non exécuté |
| D02-S13 | Composition interdite dans un groupe | Client | RM-03 | ARTICLE, GROUPE_CHOIX | Menu Midi actif | Dessert proposé comme repas principal | Sélectionner le dessert | Refus | Aucun choix enregistré | La famille doit correspondre au groupe | Réponse + état ligne | Négatif | Conforme — non exécuté |
| D02-S14 | Menu avec boisson indisponible mais alternative disponible | Client | RM-03, RM-04 | ARTICLE, GROUPE_CHOIX | Menu Midi actif, cola indisponible, eau disponible | Cola indisponible, eau disponible | Sélectionner l’eau | Menu commandable | Composition avec eau | Au moins une option disponible par groupe | Réponse + disponibilité | Nominal | Conforme — non exécuté |
| D02-S15 | Affichage des ingrédients d’un article | Client | RM-02 | ARTICLE, INGREDIENT | Burger Signature avec pain/steak/cheddar | Fiche article | Consulter la fiche | Ingrédients affichés | Aucune modification | Les ingrédients connus sont affichés | Réponse + contenu | Nominal | Conforme — non exécuté |
| D02-S16 | Affichage des allergènes d’un article | Client | RM-02, RM-35 | ARTICLE, ALLERGENE | Burger Signature avec gluten/lait | Fiche article | Consulter la fiche | Allergènes affichés | Aucune modification | Les allergènes renseignés sont affichés sans affirmation d’absence | Réponse + contenu | Nominal | Conforme — non exécuté |
| D02-S17 | Employé tentant de modifier un article | Employé | RM-27 | ARTICLE | Employé connecté | Burger Signature, nouvelle description | Modifier l’article | Refus serveur | Aucune modification | Seul l’admin gère les informations commerciales | Réponse + ligne | Sécurité | Conforme — non exécuté |
| D02-S18 | Employé modifiant la disponibilité | Employé | RM-04 | ARTICLE | Employé connecté | Burger Signature disponible=false | Basculer la disponibilité | Autorisé | disponible=true | La disponibilité est opérationnelle | Réponse + ligne | Nominal | Conforme — non exécuté |
| D02-S19 | Prix manipulé côté client | Client | RM-04, F2-02 | ARTICLE, PANIER | Burger Signature à 12,50 € | Prix client 1,00 € | Envoyer le panier | Serveur recalcule 12,50 € | Panier/prix serveur conservé | Le client ne fixe pas le prix | Réponse + total | Sécurité | Conforme — non exécuté |
| D02-S20 | Deux employés modifient la disponibilité en même temps | Employé A / Employé B | RM-04, RM-27 | ARTICLE, UTILISATEUR | Burger Signature disponible=true, deux sessions employé autorisées | A demande disponible=false ; B demande disponible=true, mêmes date/heure | Envoyer deux requêtes concurrentes | Les deux demandes sont traitées selon l’ordre réel ; l’état final est celui de la dernière opération acceptée | Une seule valeur finale, aucune écriture partielle | La disponibilité ne peut jamais prendre une valeur hors true/false ; aucune politique de verrouillage n’est inventée | Journal des deux requêtes, ordre/date des opérations, état final, réponses | Concurrence | Conforme — non exécuté ; politique de sérialisation en réserve RES-23 |
| D02-S21 | Création d’une catégorie en doublon | Administrateur | RM-01 | CATEGORIE | Catégorie Burgers existante | Burgers | Créer | Refus | Aucune ligne | Nom de catégorie unique | Réponse + comptage | Négatif | Conforme — non exécuté |
| D02-S22 | Même nom d’article dans deux catégories | Administrateur | RM-02 | ARTICLE, CATEGORIE | Burgers et Sandwichs actives | Article « Classique » dans chaque catégorie | Créer les deux articles | Les deux créations sont acceptées | Un article par catégorie | L’unicité du nom s’applique dans la catégorie | Réponse + lignes | Limite | Conforme — non exécuté |
| D02-S23 | Changement de catégorie créant un doublon | Administrateur | RM-02 | ARTICLE, CATEGORIE | Burger Signature dans Burgers, autre Burger Signature dans Sandwichs | Déplacer le premier vers Sandwichs | Changer la catégorie | Refus | Catégorie inchangée | Pas de doublon dans la catégorie cible | Réponse + ligne | Négatif | Conforme — non exécuté |
| D02-S24 | Menu avec ses trois groupes | Administrateur | RM-03 | ARTICLE, GROUPE_CHOIX | Menu Midi brouillon | Groupes principal/accompagnement/boisson | Publier | Menu commercialisable | Trois groupes actifs | Trois groupes requis | Réponse + état | Nominal | Conforme — non exécuté |
| D02-S25 | Menu avec deux groupes | Administrateur | RM-03 | ARTICLE, GROUPE_CHOIX | Menu Midi sans boisson | Deux groupes seulement | Publier | Refus de commercialisation | Menu reste brouillon | Trois groupes requis | Réponse + état | Négatif | Conforme — non exécuté |
| D02-S26 | Deux articles sélectionnés dans un même groupe | Client | RM-03 | GROUPE_CHOIX, LIGNE_PANIER | Menu Midi avec groupe boisson | Eau + cola | Sélectionner deux boissons | Refus | Une seule option conservée | Un choix exactement par groupe | Réponse + ligne | Négatif | Conforme — non exécuté |
| D02-S27 | Menu proposé dans sa propre composition | Administrateur | RM-03 | ARTICLE, GROUPE_CHOIX | Menu Midi existant | Menu Midi comme composant | Ajouter le menu au groupe | Refus | Aucune composition récursive | Un menu ne contient pas de menu | Réponse + groupes | Sécurité | Conforme — non exécuté |
| D02-S28 | Article simple présent dans plusieurs menus | Administrateur | RM-03 | ARTICLE, GROUPE_CHOIX | Burger Signature actif | Menu Midi et Menu Soir | Ajouter le burger aux deux menus | Accepté | Deux associations de composition | Un article peut être réutilisé | Réponse + associations | Nominal | Conforme — non exécuté |
| D02-S29 | Groupe sans aucun choix disponible | Employé | RM-03, RM-04 | ARTICLE, GROUPE_CHOIX | Menu Midi actif, boissons toutes indisponibles | Eau/cola indisponibles | Consulter le menu | Menu non commandable | Aucune option disponible | Un menu exige une option disponible par groupe | Réponse + état | Négatif | Conforme — non exécuté |
| D02-S30 | Employé tentant de modifier le prix | Employé | RM-02, RM-27 | ARTICLE | Employé connecté | Burger 12,50 €, prix demandé 5,00 € | Modifier le prix | Refus serveur | Prix inchangé | Seul l’admin modifie le prix | Réponse + prix | Sécurité | Conforme — non exécuté |
| D02-S31 | Article avec information allergène non renseignée | Administrateur | RM-02, RM-35 | ARTICLE, ALLERGENE | Burger en préparation, allergènes inconnus | allergenes_renseignes=false | Commercialiser | Refus | Article non commercialisable | Une information inconnue n’est pas une absence | Réponse + état | Négatif | Conforme — non exécuté |
| D02-S32 | Composition de menu changée après une commande | Administrateur | RM-02, RM-03 | ARTICLE, LIGNE_COMMANDE | Commande payée avec composition A | Composition B au catalogue | Modifier le menu | Commande historique A conservée | Snapshot inchangé | Aucun recalcul de composition historique | Réponse + commande | Nominal | Conforme — non exécuté |
| D02-S33 | Deux admins modifient le prix simultanément | Administrateur | RM-02 | ARTICLE | Burger 12,50 € | 13,00 € et 14,00 € | Deux modifications concurrentes | Un prix final cohérent, journalisé | Une seule valeur active | Les écritures ne divergent pas | Journal + prix final | Concurrence | Conforme — non exécuté |
| D02-S34 | Menu classé dans une catégorie incompatible | Administrateur | RM-01 | ARTICLE, CATEGORIE | Catégorie Burgers | Menu Midi dans Burgers | Enregistrer la catégorie | Refus | Catégorie inchangée | Un menu appartient à la catégorie Menus | Réponse + ligne | Négatif | Conforme — non exécuté |
| D02-S35 | Article commercialisable sans photo | Administrateur | RM-02 | ARTICLE | Burger sans photo | photo_webp=null | Commercialiser | Refus | Article non commercialisable | Photo obligatoire pour vendre | Réponse + état | Négatif | Conforme — non exécuté |
| D02-S36 | Noms identiques avec casse différente | Administrateur | RM-02 | ARTICLE | Burger Signature existant | burger signature | Créer | Refus | Aucun doublon | Comparaison insensible à la casse | Réponse + comptage | Négatif | Conforme — non exécuté |
| D02-S37 | Nom avec espaces superflus | Administrateur | RM-02 | ARTICLE | Burger Signature existant |  « Burger   Signature »  | Créer | Refus après normalisation | Aucun doublon | Espaces normalisés | Réponse + comptage | Limite | Conforme — non exécuté |
| D02-S38 | Désactivation d’une catégorie active | Administrateur | RM-01 | CATEGORIE, ARTICLE | Burgers active avec articles | actif=false | Désactiver | Articles masqués du public | Catégorie inactive | La désactivation n’efface pas les articles | Réponse + état | Nominal | Conforme — non exécuté |
| D02-S39 | Consultation d’un article d’une catégorie désactivée | Client | RM-01 | ARTICLE, CATEGORIE | Burgers inactive | Burger Signature | Consulter le catalogue | Article masqué | Aucune commande possible | Une catégorie inactive masque ses articles | Réponse + liste | Négatif | Conforme — non exécuté |
| D02-S40 | Menu utilisant un article d’une catégorie désactivée | Client | RM-01, RM-03 | ARTICLE, GROUPE_CHOIX | Menu Midi actif, boisson dans catégorie inactive | Eau de catégorie Boissons inactive | Consulter le menu | Option non éligible | Aucune sélection possible | Une option de catégorie inactive n’est pas admissible | Réponse + état | Négatif | Conforme — non exécuté |
| D02-S41 | Menu conservant une alternative disponible | Client | RM-03, RM-04 | ARTICLE, GROUPE_CHOIX | Menu Midi, cola indisponible, eau disponible | Eau disponible | Consulter le menu | Menu commandable | Option eau sélectionnable | Alternative disponible dans le groupe | Réponse + état | Nominal | Conforme — non exécuté |
| D02-S42 | Article individuellement désactivé après réactivation de sa catégorie | Administrateur | RM-01, RM-02 | ARTICLE, CATEGORIE | Burgers réactivée, Burger Signature actif=false | Réactiver la catégorie | Réactiver Burgers | Article reste désactivé | actif=false | La réactivation de catégorie ne réactive pas l’article | Réponse + ligne | Limite | Conforme — non exécuté |
| D02-S43 | Menu utilisant un article inactif après réactivation | Administrateur | RM-01, RM-03 | ARTICLE, GROUPE_CHOIX | Menu Midi, article boisson actif=false | Réactiver la catégorie | Publier le menu | Menu non commercialisable | Aucune option active | Un menu exige des options actives | Réponse + état | Négatif | Conforme — non exécuté |
| D02-S44 | Famille incompatible avec un groupe | Client | RM-03 | ARTICLE, GROUPE_CHOIX | Menu Midi, groupe boisson | Burger dans le groupe boisson | Sélectionner | Refus | Aucun choix | La famille doit correspondre au groupe | Réponse + ligne | Négatif | Conforme — non exécuté |
| D02-S45 | Modification de la famille d’un article utilisé | Administrateur | RM-02, RM-03 | ARTICLE, GROUPE_CHOIX | Burger utilisé comme repas principal | Famille remplacée par boisson | Modifier la famille | Menus concernés recalculés | Composition devenue invalide | Une modification de famille ne casse pas silencieusement un menu | Réponse + menus | Sécurité | Conforme — non exécuté |
| D02-S46 | Commercialisation avec information alimentaire obligatoire manquante | Administrateur | RM-02, RM-35 | ARTICLE | Burger avec allergènes non renseignés | allergenes_renseignes=false | Publier | Refus | Article non commercialisable | Information obligatoire manquante bloque la vente | Réponse + état | Négatif | Conforme — non exécuté |
| D02-S47 | Fichier WebP invalide | Administrateur | RM-02, RES-03 | ARTICLE | Burger avec fichier .txt renommé .webp | burger.txt | Enregistrer la photo | Refus | Photo inchangée | Le format réel doit être WebP | Réponse + fichier | Négatif | Conforme — non exécuté |
| D02-S48 | Chemin de photo non autorisé | Administrateur | RM-02, RES-03 | ARTICLE | Burger avec chemin ../secret.webp | ../secret.webp | Enregistrer la photo | Refus | Photo inchangée | Le chemin doit être autorisé | Réponse + état | Sécurité | Conforme — non exécuté |
| D02-S49 | Commande payée après changement de prix | Client | RM-02, B1-06 | ARTICLE, LIGNE_COMMANDE | Commande payée à 12,50 € | Nouveau prix 14,00 € | Consulter la commande | Prix 12,50 € conservé | Snapshot historique | Aucun recalcul rétroactif | Réponse + commande | Nominal | Conforme — non exécuté |
| D02-S50 | Brouillon incomplet conservé et non commercialisable | Administrateur | RM-03, B1-05 | ARTICLE, GROUPE_CHOIX | Menu Gourmet sans boisson | Prix 16,50 €, deux groupes | Enregistrer puis publier | Brouillon enregistré, publication refusée | Menu présent, non commercialisable | Un brouillon peut être incomplet | Réponse + état | Limite | Conforme — non exécuté |
| D02-S51 | Informations alimentaires historiques d’une sauce au menu | Administrateur | RM-02, RM-03, RM-35 | ARTICLE, LIGNE_COMMANDE, ALLERGENE | Commande payée du Menu Gourmet avec sauce moutarde | Sauce initiale : moutarde ; nouvelle recette : sans moutarde, contamination croisée non garantie | Modifier la recette au catalogue | Catalogue courant : nouvelle composition ; commande historique : moutarde conservée | Le snapshot de la ligne historique reste inchangé | Aucun recalcul rétroactif et aucune affirmation d’absence de contamination croisée | Réponse catalogue, ligne de commande historique, allergène d’origine | Nominal | Conforme — non exécuté |
## 10. Explications pédagogiques

- `ARTICLE` commun évite deux références dans le panier.
- `type_article` distingue simple et menu.
- Un menu a trois groupes ; un article simple n’en a pas.
- La disponibilité d’un menu se calcule ; elle ne se saisit pas.
- Le prix courant est au catalogue ; le prix acheté est dans la commande.
- Un produit peut appartenir à plusieurs menus.
- Un article indisponible est temporaire ; un article désactivé est retiré.
- Le code de catégorie est stable ; le libellé peut changer.
- Le nom est unique par catégorie après normalisation.
- Les allergènes d’un menu sont dérivés ; une information inconnue n’est pas une absence.

## 11. Réserves

- B7 : conformité réglementaire non acquise.
- B10 : obligations fiscales à vérifier.
- N9 : limite de taille WebP à définir.
- N10 : contrôle de compatibilité à implémenter.
- Aucun test applicatif.

## 12. Statut de validation conceptuelle

Modèle consolidé avec option B, en attente de validation ChatGPT et du chef de projet. Aucune validation finale n’est prononcée par ce document.
