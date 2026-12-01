# DATA-01 — Domaine 04 — Panier et réservations

**Projet :** Food sur commande — DWWM.  
**Statut :** transcription conceptuelle des arbitrages D4-A01 à D4-A18, soumise au contrôle ChatGPT et chef de projet.  
**Périmètre :** panier hybride, lignes, choix de menu, réservation temporaire.  
**Hors périmètre :** commande, paiement, numéro complet, remboursement, anti-gaspillage complet.

## 1. Objectifs

Décrire les données nécessaires pour :

- constituer un panier visiteur puis client ;
- fusionner et persister le panier ;
- conserver les lignes et compositions ;
- vérifier prix, disponibilité et limite de 15 repas ;
- réserver un créneau pendant 10 minutes ;
- protéger une réservation pendant un paiement incertain ;
- convertir sans doublon.

## 2. Périmètre

Inclus : panier navigateur, panier serveur, lignes, choix de menu, réservation de créneau, version, expiration, concurrence.

Exclus : commande, lignes de commande, numéros, paiement, remboursement, offres anti-gaspillage complètes.

## 3. Références métier

- Visiteur peut constituer un panier.
- Client obligatoire avant réservation.
- Panier conservé pendant la connexion.
- Conservation navigateur 24 h maximum absolu.
- Panier seul ne réserve aucune place.
- Maximum 15 repas principaux par commande.
- Réservation temporaire 10 min.
- Vérification serveur des prix, quantités, compositions, disponibilités.
- Paiement incertain protège la réservation.
- Commande confirmée unique.
- Parcours normal et anti-gaspillage distincts.
- Capacité commune de 15 commandes par créneau.
- Commande payée non modifiable.

## 4. Comparaison des approches

| Option | Principe | Avantages | Limites |
|---|---|---|---|
| A | Panier navigateur seul | Simple, peu de tables | Manipulable, pas cross-device, fusion login |
| B | Panier MariaDB dès création | Sécurisé, cross-device | Identité visiteur, purge, plus de tables |
| C | Hybride navigateur puis serveur | Bon compromis, sécurité après connexion | Fusion, expiration, version à gérer |

**Approche retenue par D4-A01 : C — hybride.** Le navigateur sert au visiteur ; MariaDB devient la source de vérité après identification et persistance.

## 5. Architecture hybride

### Panier visiteur

Données navigateur : date de création, date d’expiration absolue (24 h), références articles, quantités, compositions, prix indicatifs, type de panier.

Une modification ne prolonge pas la durée maximale absolue. Aucun mot de passe, secret TOTP, donnée bancaire ou jeton sensible accessible au JavaScript.

Le navigateur n’est jamais la source de vérité pour les prix, permissions, disponibilités ou capacités.

### Passage visiteur → client

1. Identifier le client.
2. Vérifier le panier navigateur.
3. Vérifier les références.
4. Vérifier les compositions.
5. Vérifier les quantités.
6. Recalculer les prix.
7. Détecter les indisponibilités.
8. Fusionner les lignes compatibles.
9. Détecter les conflits.
10. Vérifier les 15 repas.
11. Persister dans MariaDB.
12. Informer le client.

Aucune suppression silencieuse, aucune fusion normal/anti-gaspillage, aucune réduction arbitraire des quantités.

### Panier serveur

- Appartient obligatoirement à un client identifié (D4-A16).
- MariaDB source de vérité.
- Version courante, création, consultation, modification, validation, expiration, conversion.
- Durée de conservation serveur non définie : réserve à arbitrer, distincte des 24 h navigateur.

## 6. Arbitrages D4-A01 à D4-A18

| Réf. | Décision |
|---|---|
| D4-A01 | Panier navigateur puis transfert MariaDB |
| D4-A02 | Conservation navigateur 24 h maximum absolu |
| D4-A03 | Fusion des lignes compatibles, conflits signalés, limite 15 |
| D4-A04 | Recalcul avant paiement et confirmation si montant change |
| D4-A05 | Lignes indisponibles conservées, validation bloquée |
| D4-A06 | Regroupement des menus si référence et composition identiques |
| D4-A07 | Panier anti-gaspillage distinct |
| D4-A08 | Numéro géré dans les domaines 05/06, réservé avant paiement |
| D4-A09 | Réservation protégée jusqu’à vérification définitive |
| D4-A10 | Version serveur et détection des modifications concurrentes |
| D4-A11 | Limite 15 contrôlée au panier et côté serveur |
| D4-A12 | Panier vide autorisé jusqu’à expiration |
| D4-A13 | Associations panier/lignes/articles corrigées |
| D4-A14 | Association explicite avec GROUPE_CHOIX, unicité du choix par groupe |
| D4-A15 | Plusieurs réservations historiques, une seule active/protégée |
| D4-A16 | Panier persisté obligatoirement lié à un client identifié |
| D4-A17 | Données du paiement engagé figées jusqu’à résolution |
| D4-A18 | Dépendances anti-gaspillage vers le domaine 07 |

### Conservation des données du paiement engagé — B2-08, F2-01 et F2-07
Le même objet métier PANIER porte des occurrences commerciales identifiables. Au moment de l’engagement, conserver l’identifiant du PANIER, sa version, ses lignes, ses choix et les valeurs acceptées. L’ensemble est immuable dès l’engagement et après sa résolution. Après un échec définitif, une modification crée une nouvelle occurrence commerciale de PANIER avec ses propres lignes et choix. La précédente reste consultable par sa réservation et les tentatives qui s’y rattachent.
Garder version_panier pour détecter les modifications concurrentes du panier éditable. Elle ne sert pas à reconstruire une ancienne version depuis les données courantes. La réservation désigne la version engagée et ses ressources. La première tentative et la clé de rapprochement sont créées dans la même transaction locale que les réservations et le gel.
Les valeurs acceptées comprennent le nom, l’origine ARTICLE ou OFFRE, le prix TTC unitaire et total en centimes, la quantité, les remises, la composition avec les options et les informations alimentaires nécessaires. Les photos ne sont pas dupliquées systématiquement. Le numéro réservé et l’état financier suivent leurs historiques D06. Aucune nouvelle entité.

## 7. Entités

| Entité | Rôle |
|---|---|
| `PANIER` | Panier serveur d’un client |
| `LIGNE_PANIER` | Article ou menu, quantité, prix affiché |
| `CHOIX_MENU_PANIER` | Choix d’un groupe pour une ligne menu |
| `RESERVATION_CRENEAU` | Réservation temporaire d’un créneau |

## 8. Dictionnaire des données

### `PANIER`

| Propriété | Signification | Domaine | Obl. | Contraintes | Exemple | Règle |
|---|---|---|---|---|---|---|
| `id_panier` | Identifiant | Entier | Oui | Unique | 1 | D4-A16 |
| `type_panier` | Type | Énumération | Oui | normal, anti_gaspillage | normal | D4-A07 |
| `version_panier` | Version courante | Entier | Oui | ≥ 1, incrémentée | 4 | D4-A10 |
| `date_creation` | Création | Date-heure | Oui | — | 2026-11-30 10:00 | D4-A16 |
| `date_expiration` | Expiration serveur | Date-heure | Oui | À définir | 2026-12-01 10:00 | Réserve |
| `date_figee` | Date du verrouillage | Date-heure | Non | Obligatoire si `fige` | 2026-11-30 10:09 | D4-A17 |
| `statut` | État | Énumération | Oui | ouvert, fige, reserve, converti, expire, abandonne | ouvert | D4-A15, D4-A17 |

Pas de jeton de session : le panier serveur est lié à un client identifié.

### `LIGNE_PANIER`

| Propriété | Signification | Domaine | Obl. | Contraintes | Exemple | Règle |
|---|---|---|---|---|---|---|
| `id_ligne_panier` | Identifiant | Entier | Oui | Unique | 10 | D4-A13 |
| `quantite` | Quantité | Entier | Oui | > 0 | 2 | D4-A11 |
| `prix_unitaire_affiche` | Prix indicatif | Montant | Oui | ≥ 0 | 14,50 € | D4-A04 |
| prix_ttc_accepte_cents | Prix unitaire accepté | Montant entier en centimes | Conditionnel | Obligatoire dès l’engagement, immuable | 1450 | B2-08, F2-01 |
| remise_acceptee_cents | Remise acceptée | Montant entier en centimes | Conditionnel | Zéro admis, obligatoire dès l’engagement | 0 | B1-06 |
| libelle_et_infos_acceptees | Nom et informations alimentaires nécessaires | Données commerciales figées | Conditionnel | Obligatoire dès l’engagement, correspond à la composition achetée | Menu et allergènes déclarés | B1-06, F2-01 |
| `date_ajout` | Ajout | Date-heure | Oui | — | 2026-11-30 10:05 | D4-A13 |

### `CHOIX_MENU_PANIER`

| Propriété | Signification | Domaine | Obl. | Contraintes | Exemple | Règle |
|---|---|---|---|---|---|---|
| `id_choix` | Identifiant | Entier | Oui | Unique | 100 | D4-A14 |
| choix_accepte | Libellé et référence des groupe et option, composition utile | Données commerciales figées | Conditionnel | Obligatoire pour un choix engagé, immuable | Boisson sélectionnée | B1-06, F2-01 |
| `date_creation` | Création | Date-heure | Oui | — | 2026-11-30 10:05 | D4-A14 |

Le groupe et l’article sont portés par les associations.

### `RESERVATION_CRENEAU`

| Propriété | Signification | Domaine | Obl. | Contraintes | Exemple | Règle |
|---|---|---|---|---|---|---|
| `id_reservation` | Identifiant | Entier | Oui | Unique | 500 | D4-A15 |
| `date_debut` | Début | Date-heure | Oui | — | 2026-11-30 10:10 | D4-A09 |
| `date_expiration` | Fin des 10 min | Date-heure | Oui | début + 10 min | 2026-11-30 10:20 | D4-A09 |
| `statut_interne` | État technique | Énumération | Oui | active, paiement_en_cours, paiement_incertain, convertie, expiree, annulee | active | D4-A15 |
| montant_accepte_cents | Total TTC accepté | Montant entier en centimes | Oui | ≥ 0, figé après engagement | 3300 | B2-08, F2-01 |
| `version_panier_figee` | Version figée | Entier | Oui | ≥ 1 | 4 | D4-A17 |
| `date_fin_protection` | Fin de protection | Date-heure | Non | Paiement incertain | — | D4-A09 |

## 9. Associations et cardinalités

Relations possédées par ce domaine. Le lien formulé réciproquement dans un autre domaine ne crée pas une seconde association. Voir la [matrice de référence](DATA-01-Matrice-associations.md).

| ID | Entité A | Card. A | Verbe | Card. B | Entité B | Condition |
| --- | --- | --- | --- | --- | --- | --- |
| AS-D04-01 | UTILISATEUR | 0,n | Posséder | 1,1 | PANIER | Panier navigateur hors base, 24 h. |
| AS-D04-02 | PANIER | 0,n | Contenir | 1,1 | LIGNE_PANIER | Chaque ligne engagée devient immuable. |
| AS-D04-03 | ARTICLE | 0,n | Référencer | 0,1 | LIGNE_PANIER | Exclusif avec OFFRE_ANTI_GASPILLAGE. |
| AS-D04-04 | OFFRE_ANTI_GASPILLAGE | 0,n | Référencer | 0,1 | LIGNE_PANIER | Exclusif avec ARTICLE. |
| AS-D04-05 | LIGNE_PANIER | 0,n | Comporter | 1,1 | CHOIX_MENU_PANIER | Aucun choix sur une ligne anti-gaspillage. |
| AS-D04-06 | ARTICLE | 0,n | Être sélectionné | 1,1 | CHOIX_MENU_PANIER | Article admissible et informations acceptées figées. |
| AS-D04-07 | GROUPE_CHOIX | 0,n | Définir | 1,1 | CHOIX_MENU_PANIER | Un choix au plus par groupe de la ligne. |
| AS-D04-08 | PANIER | 0,n | Donner lieu | 1,1 | RESERVATION_CRENEAU | Un historique de réservations, une seule active ou protégée compatible. |
| AS-D04-09 | CRENEAU | 0,n | Recevoir | 1,1 | RESERVATION_CRENEAU | Le passage en commande ne double pas l’occupation. |

## 10. Contraintes

- Une ligne simple ne comporte aucun choix.
- Une ligne menu commercialisable comporte exactement 3 choix.
- Chaque groupe est représenté une seule fois.
- L’article choisi appartient aux options autorisées du groupe.
- Le groupe appartient au menu référencé.
- Une réservation appartient à un seul panier.
- Un panier peut avoir plusieurs réservations historiques.
- Une seule réservation active ou protégée par panier.
- Une ligne menu compte pour 1 repas principal ; ses composants ne sont pas recomptés.
- Limite 15 repas contrôlée au panier et côté serveur.
- Type normal/anti-gaspillage non mélangé.
- Le panier serveur appartient à un client identifié.
- Un panier vide est autorisé jusqu’à expiration.
- Les données du paiement engagé sont figées.
- `PANIER.statut = fige` interdit toute modification des lignes, quantités, prix, compositions et total.
- `date_figee` est renseignée au verrouillage.
- `RESERVATION_CRENEAU.version_panier_figee` référence la version verrouillée.
- Les références, noms, prix, compositions, montant, créneau et attribution restent disponibles après résolution pendant leur période de conservation justifiée.
- Une ligne normale référence exactement un `ARTICLE`.
- Une ligne anti-gaspillage référence exactement une `OFFRE_ANTI_GASPILLAGE`.
- Une ligne ne peut référencer ni les deux, ni aucune origine.
- Le type du panier interdit tout panier mixte.
- Une ligne anti-gaspillage ne reçoit aucun nouveau choix de menu.
- La composition préparée est conservée historiquement.
- La réservation de quantité est portée par `RESERVATION_OFFRE` (D07), sans dépasser l’échéance sanitaire.

## 11. Cycle de vie du panier

1. Création navigateur.
2. Ajout/suppression/modification.
3. Expiration absolue 24 h.
4. Authentification.
5. Vérifications serveur.
6. Fusion et persistance.
7. Version serveur.
8. Validation.
9. Réservation.
10. Conversion ou abandon.

## 12. Cycle de vie des réservations — B2-02, F2-02 à F2-04

| État | Entrée et passage possible | Capacité et numéro | Panier |
| --- | --- | --- | --- |
| active | Engagement local créé avant l’appel externe. Échéance au plus tôt à la limite ordinaire de 10 min ou à la limite sanitaire applicable. | Occupés | Version engagée figée |
| paiement_en_cours | Stripe ouvert ou tentative envoyée. À l’échéance, vérifier et demander l’expiration externe si l’état ouvert le permet. | Conservés | Figée |
| paiement_incertain | Absence de résultat financier définitif. Rechercher la preuve et interdire une tentative incompatible. | Protection financière. Aucun retrait dangereux et aucune nouvelle promesse après la limite sanitaire. | Figée |
| convertie | Paiement vérifié, montant et devise concordants et retrait réalisable. | Commande comptée une seule fois et numéro attribué | Figée, historique préservé |
| expiree | Absence d’encaissement définitivement établie après échéance. | Libérés selon disponibilité et historique | Ancien engagement figé. Une modification se fait dans un autre panier. |
| annulee | Annulation applicable et traitement financier cohérent. | Libération selon D05 et traitement D06/D07 | Historique préservé |

Une réservation expirée ne se réactive pas. Tout nouveau créneau exige une réservation distincte. Un paiement tardif impossible à honorer reste enregistré et donne lieu à la préparation d’un intégral sur le paiement réel. Une incohérence financière suspend la conversion.

## 13. Prix et disponibilité

- Prix navigateur indicatif ; prix serveur recalculé.
- Si le prix change : recalcul, information, nouvelle confirmation.
- Aucun changement silencieux d’un paiement engagé.
- Ligne indisponible conservée, signalée, validation bloquée.
- Aucun remplacement automatique.
- Prix anti-gaspillage protégé selon le domaine 07.

## 14. Concurrence

- `version_panier` : conflit détecté, pas d’écrasement silencieux.
- Dernière place : transaction MariaDB cohérente avec le domaine 03.
- Une seule réservation active/protégée par panier.
- Paiement engagé : données figées.
- Redis facultatif ; MariaDB source de vérité.
- Une transaction locale ne garantit pas le paiement externe.

## 15. Dépendances interdomaines

- 01 : client identifié.
- 02 : article, prix, disponibilité, catégorie, famille.
- 03 : créneau, capacité.
- 05 : commande, numéro, lignes historiques.
- 06 : paiement, montant, réconciliation.
- 07 : anti-gaspillage, quantité, prix protégé, échéance sanitaire.
- 08 : audit, conservation.

## 16. Scénarios documentaires — 61

Les identifiants historiques sont conservés dans la colonne ID antérieur. Les cas « Ajout F » couvrent une lacune du diagnostic. Tous les cas sont documentaires et préparent des essais avec données fictives.

| ID | Titre / objectif | Acteur | Références | Entités | Préconditions | Données fictives | Action | Résultat fonctionnel | Résultat sur les données | Invariant | Preuve future | Type | État |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| D04-S01 | Création d’un panier visiteur | Visiteur | RM-09 | PANIER, LIGNE_PANIER | Visiteur non authentifié, aucun panier navigateur initial | Burger Signature 12,50 €, quantité 1 | Ajouter au panier navigateur | Panier local avec une ligne | Représentation locale, conservation 24 h max, aucune persistance MariaDB obligatoire avant identification | Le panier visiteur ne réserve ni créneau ni numéro et ne confère aucun droit | Contenu local, date d’expiration, absence de réservation/numéro | Nominal | Conforme — non exécuté |
| D04-S02 | Expiration d’un panier après 24 h | Système | RM-09 | PANIER | Panier créé le 01/12 à 09:00 | Consultation le 02/12 à 09:01 | Vérifier l’expiration | Panier expiré | Aucune ligne active | Un panier navigateur dure 24 h | État + date d’expiration | Limite | Conforme — non exécuté |
| D04-S03 | Vérification d’un panier modifié après expiration | Client | RM-07, RM-08 | PANIER | Panier expiré à 09:01 | Ajout d’une ligne à 09:02 | Modifier | Refus ou nouveau panier selon parcours | Aucune réactivation silencieuse | Un panier expiré ne redevient pas actif | Réponse + état | Négatif | Conforme — non exécuté |
| D04-S04 | Prix manipulé dans le panier | Client | RM-09, RM-12, RM-14 | PANIER, LIGNE_PANIER | Burger à 12,50 € | Prix client 1,00 € | Envoyer le panier | Serveur recalcule 12,50 € | Prix serveur conservé | Le client ne fixe pas le prix | Réponse + total | Sécurité | Conforme — non exécuté |
| D04-S05 | Fusion de paniers compatibles après connexion | Client | RM-09 | PANIER, LIGNE_PANIER | Panier visiteur avec burger qty1, panier client avec burger qty2 | Même article, même composition | Fusionner | Une ligne burger qty3 | Somme des quantités | La fusion ne dépasse pas 15 repas | Réponse + lignes | Nominal | Conforme — non exécuté |
| D04-S06 | Fusion avec conflit de composition | Client | RM-09 | PANIER, LIGNE_PANIER | Deux lignes de menu, compositions différentes | Menu A et menu B | Fusionner | Lignes conservées séparément ou choix demandé | Aucune perte de ligne | Pas de fusion silencieuse de compositions différentes | Réponse + lignes | Négatif | Conforme — non exécuté |
| D04-S07 | Fusion dépassant 15 repas | Client | RM-09, RM-10 | PANIER, LIGNE_PANIER | Panier visiteur 10 repas, panier client 6 repas | Même article | Fusionner | Refus de fusion au-delà de 15 | Plafond maintenu | Maximum 15 repas principaux | Réponse + compteur | Limite | Conforme — non exécuté |
| D04-S08 | Panier serveur sans client | Visiteur | RM-09 | PANIER | Aucun client authentifié | Jeton de panier anonyme | Créer un panier serveur | Panier anonyme créé | Aucune référence client | Le panier ne confère pas de droits | Réponse + panier | Nominal | Conforme — non exécuté |
| D04-S09 | Validation d’un panier vide | Client | RM-09 | PANIER | Panier sans ligne | Aucun article | Valider pour paiement | Refus | Aucune réservation | Un panier vide ne peut être payé | Réponse + état | Négatif | Conforme — non exécuté |
| D04-S10 | Ajout d’un article simple identique | Client | RM-09 | PANIER, LIGNE_PANIER | Client identifié, panier avec Burger Signature qty1 à 12,50 € | Même article, mêmes caractéristiques, qty1 ajoutée | Ajouter | Ligne compatible unique, quantité finale 2 | Quantité 2, total 25,00 € | Prix et disponibilité revérifiés serveur ; limite 15 repas respectée | Réponse, ligne, total, contrôle de disponibilité | Nominal | Conforme — non exécuté |
| D04-S11 | Ajout d’un menu complet | Client | RM-09 | PANIER, LIGNE_PANIER, CHOIX_MENU_PANIER | Panier vide | Menu Midi 16,50 €, burger/frites/eau | Ajouter | Ligne menu avec trois choix | Un CHOIX_MENU_PANIER par groupe | Trois choix exacts | Réponse + ligne | Nominal | Conforme — non exécuté |
| D04-S12 | Suppression d’une ligne | Client | RM-09 | PANIER, LIGNE_PANIER | Panier avec deux lignes | Burger qty1 | Supprimer | Une ligne restante | Total recalculé | La suppression ne touche pas les autres lignes | Réponse + panier | Nominal | Conforme — non exécuté |
| D04-S13 | Modification de quantité | Client | RM-09, RM-10 | LIGNE_PANIER | Burger qty2 | Passer à qty3 | Modifier | Quantité 3 | Total recalculé | Pas de dépassement de 15 repas | Réponse + ligne | Nominal | Conforme — non exécuté |
| D04-S14 | Composition de menu valide | Client | RM-09 | CHOIX_MENU_PANIER | Menu Midi | Burger/frites/eau | Valider la composition | Acceptée | Trois choix | Un choix par groupe | Réponse + ligne | Nominal | Conforme — non exécuté |
| D04-S15 | Composition de menu invalide | Client | RM-09 | CHOIX_MENU_PANIER | Menu Midi | Burger/frites/cola, cola indisponible | Valider | Refus | Aucun choix enregistré | Option compatible et disponible | Réponse + ligne | Négatif | Conforme — non exécuté |
| D04-S16 | Groupe manquant dans un menu | Client | RM-09 | CHOIX_MENU_PANIER | Menu Midi | Deux groupes seulement | Ajouter au panier | Refus | Aucune ligne menu | Trois groupes requis | Réponse + état | Négatif | Conforme — non exécuté |
| D04-S17 | Groupe dupliqué dans un menu | Client | RM-09 | CHOIX_MENU_PANIER | Menu Midi | Deux boissons | Valider | Refus | Un seul choix | Un choix exactement par groupe | Réponse + état | Négatif | Conforme — non exécuté |
| D04-S18 | Article incompatible avec un groupe | Client | RM-09 | CHOIX_MENU_PANIER | Menu Midi, groupe boisson | Burger comme boisson | Valider | Refus | Aucun choix | Famille compatible | Réponse + état | Négatif | Conforme — non exécuté |
| D04-S19 | Article indisponible conservé dans le panier | Client | RM-09 | LIGNE_PANIER, ARTICLE | Burger disponible lors de l’ajout, puis indisponible | Burger qty1 | Revalider le panier | Ligne signalée indisponible, non payable | Aucune suppression silencieuse | Le panier ne force pas la vente | Réponse + ligne | Négatif | Conforme — non exécuté |
| D04-S20 | Catégorie désactivée lors de la revalidation | Client | RM-09 | LIGNE_PANIER, CATEGORIE | Burger dans Burgers, catégorie désactivée | Burger qty1 | Revalider | Ligne non commercialisable | Aucune commande | Une catégorie inactive bloque la vente | Réponse + état | Négatif | Conforme — non exécuté |
| D04-S21 | Prix modifié avant validation | Client | RM-09, RM-12 | PANIER, LIGNE_PANIER | Burger à 12,50 € | Nouveau prix 13,50 € | Valider | Le client voit le nouveau prix et doit accepter | Prix serveur 13,50 € | Pas de paiement à l’ancien prix sans accord | Réponse + total | Nominal | Conforme — non exécuté |
| D04-S22 | Nouveau montant refusé au paiement | Client | RM-09, RM-14 | PANIER, PAIEMENT | Montant initial 12,50 € | Prestataire retourne 14,00 € | Payer | Refus et vérification | Aucun débit validé | Le montant payé doit correspondre | Réponse + paiement | Sécurité | Conforme — non exécuté |
| D04-S23 | Prix manipulé lors du paiement | Client | RM-09, RM-12, RM-14 | PANIER, PAIEMENT | Panier serveur 12,50 € | Requête client 1,00 € | Payer | Serveur utilise 12,50 € | Aucun montant client | Le serveur recalcule | Réponse + montant | Sécurité | Conforme — non exécuté |
| D04-S24 | Ajout de 15 repas principaux | Client | RM-10 | PANIER, LIGNE_PANIER | Panier vide | 15 burgers | Ajouter | 15 repas acceptés | Quantité 15 | Plafond 15 atteint | Réponse + compteur | Limite | Conforme — non exécuté |
| D04-S25 | Ajout d’un seizième repas | Client | RM-10 | PANIER, LIGNE_PANIER | 15 repas | 16e burger | Ajouter | Refus | Quantité reste 15 | Jamais plus de 15 | Réponse + compteur | Négatif | Conforme — non exécuté |
| D04-S26 | Ajout de menus identiques | Client | RM-09 | PANIER, LIGNE_PANIER | Menu Midi identique déjà présent | Même composition | Ajouter | Quantité du menu augmentée ou lignes selon règle | Total cohérent | Pas de double prix | Réponse + ligne | Nominal | Conforme — non exécuté |
| D04-S27 | Ajout de menus différents | Client | RM-09 | PANIER, LIGNE_PANIER | Menu Midi présent | Menu Soir différent | Ajouter | Deux lignes distinctes | Deux compositions | Pas de fusion | Réponse + lignes | Nominal | Conforme — non exécuté |
| D04-S28 | Comptage frites/boissons/desserts | Client | RM-09 | LIGNE_PANIER | Panier avec burger + frites + eau | Trois articles | Compter les repas principaux | Un seul repas principal | Compteur=1 | Seuls les principaux comptent | Réponse + compteur | Limite | Conforme — non exécuté |
| D04-S29 | Réservation d’un créneau complet | Client | RM-07, RM-08 | PANIER, CRENEAU | Panier valide, créneau à 15 | Créneau 12:00 | Réserver | Refus | Aucune réservation | Créneau complet non réservable | Réponse + état | Négatif | Conforme — non exécuté |
| D04-S30 | Deux clients pour la dernière place | Client A / Client B | RM-08, RM-09 | CRENEAU, RESERVATION_CRENEAU | 14 places, deux paniers valides | Créneau 12:00–12:30 | Deux réservations simultanées | Une seule réussit | 15 places | Pas de surréservation | Résultats + compteur | Concurrence | Conforme — non exécuté |
| D04-S31 | Réservation d’un panier validé | Client | RM-07, RM-08 | PANIER, RESERVATION_CRENEAU | Panier valide, créneau disponible | Panier 12,50 € | Réserver | Réservation 10 min | Lien panier-réservation | Le panier ne réserve pas seul | Réponse + réservation | Nominal | Conforme — non exécuté |
| D04-S32 | Attente de dix minutes | Client | RM-07 | RESERVATION_CRENEAU | Réservation créée 11:00 | Attente jusqu’à 11:10 | Attendre | Expiration commerciale | Statut expiré | 10 min après confirmation | Horodatage | Limite | Conforme — non exécuté |
| D04-S33 | Expiration avec paiement en cours | Client | RM-07, RM-14 | RESERVATION_CRENEAU, PAIEMENT | Paiement en cours à 11:10 | Statut en_cours | Expirer | Ressource protégée | Pas de libération | Paiement en cours non échoué | État | Sécurité | Conforme — non exécuté |
| D04-S34 | Expiration avec paiement incertain | Client | RM-07, RM-14 | RESERVATION_CRENEAU, PAIEMENT | Paiement sans réponse | Statut incertain | Expirer | Ressource protégée | Pas de libération | Vérification nécessaire | État + journal | Sécurité | Conforme — non exécuté |
| D04-S35 | Vérification d’un paiement échoué | Client | RM-09 | PAIEMENT, RESERVATION_CRENEAU | Paiement définitivement échoué | Statut échec | Vérifier | Réservation libérable | Aucune commande | Libération après échec prouvé | État + paiement | Nominal | Conforme — non exécuté |
| D04-S36 | Nouvelle tentative de paiement | Client | RM-09 | PANIER, PAIEMENT | Paiement échoué | Même panier | Réessayer | Nouvelle tentative autorisée selon règles | Aucun double débit | Pas de double paiement | Réponse + tentative | Nominal | Conforme — non exécuté |
| D04-S37 | Conversion après paiement vérifié | Système | RM-09 | PANIER, COMMANDE, PAIEMENT | Paiement confirmé | Panier validé | Convertir | Commande unique | Panier converti | Une seule commande | Réponse + commande | Nominal | Conforme — non exécuté |
| D04-S38 | Conversion répétée | Système | RM-09 | COMMANDE, PAIEMENT | Commande déjà créée | Même paiement rejoué | Convertir | Refus de doublon | Aucune seconde commande | Idempotence | Comptage commandes | Concurrence | Conforme — non exécuté |
| D04-S39 | Paiement avec numéro de retrait indisponible | Client | RM-09, RM-11 | PAIEMENT, NUMERO_RETRAIT | Panier valide, aucun numéro libre | Paiement engagé | Payer | Échec contrôlé, pas de commande | Aucun numéro attribué | Pas de commande sans numéro | Réponse + état | Sécurité | Conforme — non exécuté |
| D04-S40 | Modification depuis deux onglets | Client | RM-09 | PANIER, LIGNE_PANIER | Panier V1 avec Burger qty1 ; deux onglets sur V1 | Onglet A demande qty2 ; onglet B demande qty3 | Envoyer deux modifications concurrentes | Une version finale cohérente est retenue ; l’autre demande est refusée ou détectée en conflit | Aucune fusion artificielle 2+3 ; total correspondant à la quantité retenue | Le panier ne combine jamais deux versions concurrentes ; RES-23 maintenue | Réponses des deux onglets, versions V1/finale, total | Concurrence | Conforme — non exécuté ; résolution en réserve RES-23 |
| D04-S41 | Deux réservations pour le même panier | Client | RM-07, RM-08 | PANIER, RESERVATION_CRENEAU | Panier valide | Deux demandes simultanées | Réserver | Une seule réservation active | Pas de double protection | Une réservation active par panier | Résultats + état | Concurrence | Conforme — non exécuté |
| D04-S42 | Nouvelle réservation après expiration | Client | RM-07, RM-08 | RESERVATION_CRENEAU | Ancienne réservation expirée | Nouveau créneau | Réserver | Nouvelle réservation possible | Ancienne expirée | Pas de réutilisation de l’ancienne | Réponse + états | Nominal | Conforme — non exécuté |
| D04-S43 | Consultation de l’historique | Client | RM-09 | COMMANDE | Commandes passées | Historique client | Consulter | Liste des commandes | Aucune modification | Accès seulement à ses commandes | Réponse + liste | Nominal | Conforme — non exécuté |
| D04-S44 | Mélange normal et anti-gaspillage | Client | RM-20, RM-34 | PANIER, LIGNE_PANIER | Panier normal | Ajout d’une offre anti-gaspillage | Ajouter | Refus de mélange | Aucune ligne ajoutée | Paniers incompatibles | Réponse + panier | Négatif | Conforme — non exécuté |
| D04-S45 | Capacité commune des deux parcours | Client | RM-09 | CRENEAU | Onze normales + trois anti-gas + une protégée | Quinze occupées | Réserver | Refus | Aucune 16e place | Capacité commune | Réponse + compteur | Limite | Conforme — non exécuté |
| D04-S46 | Prix anti-gaspillage | Client | RM-09, RM-12 | PANIER, LIGNE_PANIER | Offre anti-gas 5,00 € | Prix client 1,00 € | Valider | Prix serveur 5,00 € | Aucun prix client | Prix serveur | Réponse + total | Sécurité | Conforme — non exécuté |
| D04-S47 | Quantité anti-gaspillage | Client | RM-20, RM-34 | LIGNE_PANIER | Offre avec quantité 2 | Demande qty3 | Modifier | Refus au-delà du disponible | Quantité 2 | Pas de dépassement | Réponse + ligne | Limite | Conforme — non exécuté |
| D04-S48 | Échéance sanitaire anti-gaspillage | Client | RM-20, RM-34 | OFFRE_ANTI_GASPILLAGE, PANIER | Offre expirée à 18:00 | Ajout à 18:01 | Ajouter | Refus | Aucune ligne | Sécurité alimentaire | Réponse + état | Négatif | Conforme — non exécuté |
| D04-S49 | Redis indisponible | Client | RM-07, RM-08 | PANIER, CRENEAU | Redis arrêté, MariaDB disponible | Panier valide | Réserver | MariaDB décide | Aucune perte de panier | Redis non critique | Réponse + état | Reprise | Conforme — non exécuté |
| D04-S50 | MariaDB indisponible | Client | RM-07, RM-08 | PANIER, RESERVATION_CRENEAU | MariaDB arrêtée | Panier valide | Réserver | Refus sécurisé | Aucune réservation | Pas de décision sans vérité | Réponse + état | Reprise | Conforme — non exécuté |
| D04-S51 | Modification de ligne après paiement engagé | Client | RM-09 | PANIER, LIGNE_PANIER | Paiement engagé | Modifier qty | Modifier | Refus | Panier figé | Le panier engagé reste stable | Réponse + version | Sécurité | Conforme — non exécuté |
| D04-S52 | Modification de prix après paiement engagé | Client | RM-09, RM-12 | PANIER, LIGNE_PANIER | Paiement engagé | Nouveau prix | Modifier | Refus | Prix figé | Prix accepté protégé | Réponse + total | Sécurité | Conforme — non exécuté |
| D04-S53 | Modification de composition après paiement engagé | Client | RM-09 | CHOIX_MENU_PANIER | Paiement engagé | Changer boisson | Modifier | Refus | Composition figée | Composition acceptée protégée | Réponse + ligne | Sécurité | Conforme — non exécuté |
| D04-S54 | Consultation de l’instantané avec paiement incertain | Client | RM-07, RM-08 | PANIER, PAIEMENT | Paiement incertain | Instantané du panier | Consulter | Instantané consultable | Aucune modification | L’instantané reste stable | Réponse + version | Sécurité | Conforme — non exécuté |
| D04-S55 | Libération du panier après paiement résolu | Système | RM-09 | PANIER, PAIEMENT | Paiement définitivement échoué | Statut échec | Libérer | Panier libéré selon règle | Réservation libérée | Libération seulement après preuve | État + paiement | Nominal | Conforme — non exécuté |
| D04-S56 | Origine normale d’une ligne | Système | RM-09 | LIGNE_PANIER | Ligne de catalogue normal | Origine=normal | Contrôler | Origine normal conservée | Aucune modification | Une ligne a une seule origine | Champ origine | Nominal | Conforme — non exécuté |
| D04-S57 | Origine anti-gaspillage d’une ligne | Système | RM-20, RM-34 | LIGNE_PANIER | Ligne d’offre anti-gas | Origine=anti_gaspillage | Contrôler | Origine anti-gas conservée | Aucune modification | Une ligne a une seule origine | Champ origine | Nominal | Conforme — non exécuté |
| D04-S58 | Mélange de paniers normal/anti-gaspillage | Client | RM-20, RM-34 | PANIER | Panier normal | Ajout anti-gas | Ajouter | Refus | Aucune ligne | Paniers incompatibles | Réponse + panier | Négatif | Conforme — non exécuté |
| D04-S59 | Ajout d’un choix de menu à une ligne anti-gaspillage | Client | RM-20, RM-34 | LIGNE_PANIER, CHOIX_MENU_PANIER | Ligne anti-gas | Ajout d'un choix de menu | Ajouter | Refus | Aucun choix | Pas de personnalisation anti-gas | Réponse + ligne | Négatif | Conforme — non exécuté |
| D04-S60 | Dépassement de l’échéance anti-gaspillage | Client | RM-20, RM-34 | RESERVATION_OFFRE, OFFRE_ANTI_GASPILLAGE | Offre expirée | Tentative après 18:00 | Réserver | Refus | Aucune réservation | Sécurité alimentaire | Réponse + état | Limite | Conforme — non exécuté |
| D04-S61 | Version antérieure intacte après échec puis nouvelle édition | Client | RM-12, RM-14 | PANIER, PAIEMENT | V1 acceptée à 37,50 € ; T1 engagée puis échec définitif vérifié | Modification autorisée : V2 à 25,00 €, nouvelle confirmation client, ressources revérifiées | Créer V2 puis payer T2 | V1 conservée, T1 rattachée à V1, V2 acceptée, T2 distincte | Deux versions et deux tentatives distinctes ; T2 correspond à V2 | Aucun engagement incompatible si les ressources ne sont plus disponibles ; T1 incertaine interdit la modification | Réponses V1/V2/T1/T2, montants, disponibilité | Nominal | Conforme — non exécuté |
## 17. Correspondance avec le zoning

C04 panier, C06 connexion et conservation du panier, C07 date et créneau, C08 récapitulatif TTC et délai local, C09 Checkout externe et état de vérification, C10 confirmation et numéro uniquement après confirmation effective. Voir la matrice de traçabilité et le PDF corrigé. F2-10. Aucun écran ajouté.

## 18. Explications pédagogiques

- Le navigateur n’est pas la vérité.
- Un article peut être dans plusieurs paniers ; une ligne appartient à un panier.
- Un menu compte pour un repas ; ses composants ne se recomptent pas.
- Un choix est unique par groupe.
- Une réservation expirée reste historique.
- La version évite l’écrasement entre onglets.
- Le paiement engagé fige les données.
- MariaDB source de vérité.

## 19. Réserves

- Durée de conservation du panier serveur non définie.
- Réconciliation paiement externe au domaine 06.
- Dépendances anti-gaspillage au domaine 07.
- Aucun test.

## 20. Statut

Arbitrages D4-A01 à D4-A18 intégrés. Transcription conceptuelle soumise au contrôle ChatGPT et chef de projet.
