# DATA-01 — Domaine 05 — Commandes et cuisine

**Projet :** Food sur commande — DWWM.  
**Statut :** transcription conceptuelle des arbitrages D5-A01 à D5-A18, soumise au contrôle ChatGPT et chef de projet.  
**Périmètre :** commandes, lignes, compositions, historique, numéros, KDS, retrait, annulations, non-récupération.  
**Hors périmètre :** paiement, remboursement, notifications complètes, audit général.

## 1. Objectifs et périmètre

Décrire les données nécessaires pour :

- créer une commande après paiement vérifié ;
- conserver les articles et compositions achetés ;
- attribuer et historiser les numéros 001–300 ;
- suivre les sept statuts ;
- alimenter le KDS ;
- valider le retrait ;
- traiter les demandes d’annulation ;
- gérer les commandes non récupérées.

## 2. Références métier

RM-10 à RM-19, RM-22, RM-27 à RM-29, RM-32 à RM-36. Les formulations complètes restent dans `Regles-metier.md`.

## 3. Décisions D5-A01 à D5-A18

| Réf. | Décision |
|---|---|
| D5-A01 | Commande créée après paiement vérifié, sans commande provisoire |
| D5-A02 | Statut courant + historique, même transaction |
| D5-A03 | Référentiel 300, position cyclique, attribution transactionnelle |
| D5-A04 | Retrait intégré à COMMANDE et à l’historique |
| D5-A05 | DEMANDE_ANNULATION distincte |
| D5-A06 | Aucune entité KDS ni TABLEAU_DE_BORD |
| D5-A07 | Noms, prix, quantités, remises et compositions achetés conservés |
| D5-A08 | RM-33 et conséquences D07 |
| D5-A09 | Conversion unique et confirmations idempotentes |
| D5-A10 | Historique opérationnel séparé de l’audit général |
| D5-A11 | Compteur cyclique finalisé dans D06 |
| D5-A12 | Quatre emails RM-28 + notifications internes |
| D5-A13 | Corrections de cardinalités D05-C01 à D05-C05 |
| D5-A14 | Numéro réservé avant paiement, protégé, valeur historique conservée |
| D5-A15 | Plusieurs demandes historiques, une seule en cours |
| D5-A16 | Demandeur, vérificateur, décideur tracés séparément |
| D5-A17 | Premier événement de statut à la création, y compris Prête anti-gaspi |
| D5-A18 | Transitions, retraits, annulations et libérations transactionnels |

## 4. Entités

| Entité | Rôle |
|---|---|
| `COMMANDE` | Identifiant permanent, type, statut, dates, montant |
| `LIGNE_COMMANDE` | Article acheté, prix, quantité, remise |
| `CHOIX_MENU_COMMANDE` | Composition historique du menu |
| `HISTORIQUE_STATUT_COMMANDE` | Transition, date, acteur, origine, motif |
| `NUMERO_RETRAIT` | Référentiel permanent des 300 valeurs |
| `DEMANDE_ANNULATION` | Motif, état, décision, auteurs |
| `VERIFICATION_QUANTITE_PREPAREE` | Vérification datée des quantités préparées par ligne |

Pas de `RETRAIT_COMMANDE`, `KDS` ou `TABLEAU_DE_BORD`.

## 5. Dictionnaire

### `COMMANDE`

| Propriété | Signification | Domaine | Obl. | Contraintes | Exemple | Règle |
|---|---|---|---|---|---|---|
| `id_commande` | Identifiant permanent | Entier | Oui | Unique | 1001 | D5-A01 |
| `type_commande` | Type | Énumération | Oui | normale, anti_gaspillage | normale | RM-34 |
| `statut_courant` | Statut | Énumération | Oui | 7 valeurs | Confirmee | D5-A02 |
| `date_creation` | Création | Date-heure | Oui | — | 2026-11-30 10:00 | D5-A01 |
| `date_confirmation` | Confirmation | Date-heure | Oui | — | 2026-11-30 10:00 | D5-A01 |
| `date_retrait_prevue` | Créneau | Date-heure | Oui | — | 2026-11-30 12:00 | RM-17 |
| `date_retrait_reelle` | Retrait | Date-heure | Non | Obligatoire si Retirée | 2026-11-30 11:55 | D5-A04 |
| montant_total_cents | Total TTC | Montant entier en centimes | Oui | ≥ 0, immuable | 3300 | D5-A07, B1-06 |

### `LIGNE_COMMANDE`

| Propriété | Signification | Domaine | Obl. | Contraintes | Exemple | Règle |
|---|---|---|---|---|---|---|
| `id_ligne` | Identifiant | Entier | Oui | Unique | 2001 | D5-A07 |
| `libelle_snapshot` | Nom acheté | Chaîne | Oui | — | Menu midi | D5-A07 |
| reference_origine_figee | Référence ARTICLE ou OFFRE acceptée | Référence commerciale | Oui | Origine exclusive selon le type de ligne | MENU-01 | B1-06, RM-34 |
| prix_unitaire_snapshot_cents | Prix acheté | Montant entier en centimes | Oui | ≥ 0, immuable | 1450 | D5-A07, B1-06 |
| `quantite` | Quantité | Entier | Oui | > 0 | 2 | D5-A07 |
| remise_ligne_cents | Remise | Montant entier en centimes | Oui | ≥ 0, immuable | 0 | D5-A07, B1-06 |
| montant_ligne_cents | Total ligne | Montant entier en centimes | Oui | ≥ 0, immuable | 2900 | D5-A07, B1-06 |
| `est_repas_principal` | Comptage | Booléen | Oui | — | vrai | RM-10 |
| informations_alimentaires_figees | Composition choisie, ingrédients et allergènes nécessaires | Historique commercial | Oui | Copie des données acceptées du panier. Informations réellement préparées détaillées par D07 si applicable. | Composition fictive validée | B1-06, F3-04 |

### `CHOIX_MENU_COMMANDE`

| Propriété | Signification | Domaine | Obl. | Contraintes | Exemple | Règle |
|---|---|---|---|---|---|---|
| `id_choix` | Identifiant | Entier | Oui | Unique | 3001 | D5-A07 |
| `type_groupe_snapshot` | Type | Énumération | Oui | repas_principal, accompagnement, boisson | boisson | D5-A07 |
| `libelle_groupe_snapshot` | Libellé | Chaîne | Oui | — | Boisson | D5-A07 |
| `libelle_article_snapshot` | Article | Chaîne | Oui | — | Cola | D5-A07 |
| `reference_article_snapshot` | Référence | Chaîne | Oui | — | ART-12 | D5-A07 |

### `HISTORIQUE_STATUT_COMMANDE`

| Propriété | Signification | Domaine | Obl. | Contraintes | Exemple | Règle |
|---|---|---|---|---|---|---|
| `id_historique` | Identifiant | Entier | Oui | Unique | 4001 | D5-A02 |
| `statut_precedent` | Avant | Énumération | Non | Nul au premier | — | D5-A17 |
| `statut_nouveau` | Après | Énumération | Oui | 7 valeurs | Confirmee | D5-A02 |
| `date_heure` | Date | Date-heure | Oui | — | 2026-11-30 10:00 | D5-A02 |
| `origine` | Origine | Énumération | Oui | humaine, automatique | automatique | D5-A10 |
| `motif` | Motif | Chaîne | Non | — | paiement vérifié | D5-A10 |

### `NUMERO_RETRAIT`

| Propriété | Signification | Domaine | Obl. | Contraintes | Exemple | Règle |
|---|---|---|---|---|---|---|
| `id_numero` | Identifiant du référentiel | Entier | Oui | Unique | 1 | D5-A14 |
| `valeur` | Numéro | Entier 1..300 | Oui | Unique, permanente | 1 | RM-11 |
| `actif` | Numéro utilisable | Booléen | Oui | — | vrai | D5-A14 |

`NUMERO_RETRAIT` est le **référentiel permanent** des 300 valeurs. Les dates de réservation, d’attribution et de libération appartiennent à `ATTRIBUTION_NUMERO_RETRAIT`, entité du domaine 06. Aucune date d’occupation n’est conservée dans le référentiel.

### `DEMANDE_ANNULATION`

| Propriété | Signification | Domaine | Obl. | Contraintes | Exemple | Règle |
|---|---|---|---|---|---|---|
| `id_demande` | Identifiant | Entier | Oui | Unique | 6001 | D5-A05 |
| `date_demande` | Date | Date-heure | Oui | — | 2026-11-30 10:30 | D5-A05 |
| `motif` | Motif | Chaîne | Oui | — | Changement | RM-18 |
| `statut_demande` | État | Énumération | Oui | en_attente, acceptee, refusee | en_attente | D5-A15 |
| `date_decision` | Décision | Date-heure | Non | — | — | D5-A16 |
| motif_decision | Justification de décision | Texte | Conditionnel | Obligatoire dès acceptation ou refus | — | B3-04, F1-02 |
| statut_constate_a_decision | Statut recontrôlé au moment d’appliquer la décision | Énumération du cycle commande | Conditionnel | Obligatoire lorsque la décision a pris effet | Prête | F1-04, F1-07 |

## 6. Associations et cardinalités

Relations possédées par ce domaine. Le lien formulé réciproquement dans un autre domaine ne crée pas une seconde association. Voir la [matrice de référence](DATA-01-Matrice-associations.md).

| ID | Entité A | Card. A | Verbe | Card. B | Entité B | Condition |
| --- | --- | --- | --- | --- | --- | --- |
| AS-D05-01 | UTILISATEUR | 0,n | Passer | 1,1 | COMMANDE | Client propriétaire. |
| AS-D05-02 | RESERVATION_CRENEAU | 0,1 | Convertir | 1,1 | COMMANDE | Une commande maximale par réservation. |
| AS-D05-03 | COMMANDE | 1,n | Contenir | 1,1 | LIGNE_COMMANDE | Chaque ligne est historique et immuable. |
| AS-D05-04 | ARTICLE | 0,n | Référencer | 0,1 | LIGNE_COMMANDE | Exclusif avec origine offre. |
| AS-D05-05 | LIGNE_COMMANDE | 0,n | Comporter | 1,1 | CHOIX_MENU_COMMANDE | Trois choix pour un menu. |
| AS-D05-06 | COMMANDE | 1,n | Historiser | 1,1 | HISTORIQUE_STATUT_COMMANDE | Première trace à la création. |
| AS-D05-07 | COMMANDE | 0,n | Faire l’objet | 1,1 | DEMANDE_ANNULATION | Une seule demande incompatible en cours. |
| AS-D05-08 | UTILISATEUR | 0,n | Demander | 1,1 | DEMANDE_ANNULATION | Motif conservé. |
| AS-D05-09 | UTILISATEUR | 0,n | Décider | 0,1 | DEMANDE_ANNULATION | Facultatif avant décision, obligatoire si décidée. |
| AS-D05-10 | UTILISATEUR | 0,n | Effectuer le retrait | 0,1 | COMMANDE | Condition Prête, nom et numéro. |
| AS-D05-11 | UTILISATEUR | 0,n | Effectuer une transition | 0,1 | HISTORIQUE_STATUT_COMMANDE | Aucun faux acteur pour le système. |
| AS-D05-12 | OFFRE_ANTI_GASPILLAGE | 0,n | Référencer | 0,1 | LIGNE_COMMANDE | Exclusif avec origine article. |
| AS-D05-13 | DEMANDE_ANNULATION | 0,n | Faire constater | 1,1 | VERIFICATION_QUANTITE_PREPAREE | Aucun écrasement du constat. |
| AS-D05-14 | LIGNE_COMMANDE | 0,n | Contrôler la quantité | 1,1 | VERIFICATION_QUANTITE_PREPAREE | Préparée + non préparée = commandée. Ligne de la même commande. |
| AS-D05-15 | UTILISATEUR | 0,n | Constater comme employé | 1,1 | VERIFICATION_QUANTITE_PREPAREE | Rôle Employé au moment du constat. |
| AS-D05-16 | DEMANDE_ANNULATION | 0,n | Retenir comme preuve | 0,1 | VERIFICATION_QUANTITE_PREPAREE | Même demande, une preuve fraîche par ligne utilisée. |

Le lien commande–attribution est unique et porté par D06. La vérification appartient à une seule demande et peut ne jamais être retenue comme preuve.

## 7. Contraintes

- Client propriétaire pour demander.
- Vérificateur employé autorisé.
- Décideur admin autorisé.
- Une commande retirée a une date de retrait et un employé.
- Au moins un événement initial par commande.
- Ligne simple sans choix ; ligne menu avec 3 choix.
- Ligne normale : exactement un ARTICLE ; ligne anti-gaspillage : exactement une OFFRE ; jamais les deux.
- `quantite_preparee + quantite_non_preparee = quantite` lors d’une vérification.
- Une réservation ne produit jamais plusieurs commandes.
- Un numéro actif unique.
- Une seule demande en cours par commande.
- Statut et historique cohérents dans la même transaction.
- Aucun retour arrière.
- Paiement/remboursement restent des cycles distincts.

## 8. Historique commercial

Chaque ligne conserve libellé, référence, prix, quantité, remise, montant et classement repas principal. Un menu à 14,50 € reste à 14,50 € même si le catalogue passe à 16 €. Aucun recalcul depuis le catalogue courant. Aucun taux fiscal inventé.

## 9. Numéros de retrait — B2-03 et F1-06

Le référentiel NUMERO_RETRAIT contient 001 à 300. Le cycle permanent est géré par COMPTEUR_NUMERO_RETRAIT avec ATTRIBUTION_NUMERO_RETRAIT historique en D06. Les valeurs réservées ne deviennent publiques qu’après confirmation. Chaque commande utilise exactement une attribution et la libération conserve la trace. Après 300, le système reprend à 001 et saute les valeurs occupées. Il refuse un nouvel engagement si les 300 valeurs sont occupées.

## 10. Statuts — RM-15, B3-01, F1-01 à F1-07

| Initial | Final | Acteur ou origine | Condition et effet |
| --- | --- | --- | --- |
| — | Confirmée | Système | Paiement vérifié, commande normale réalisable. Historique initial. |
| — | Prête | Système | Anti-gaspillage payé et réalisable en sécurité. Historique initial et communication regroupée F4-04. |
| Confirmée | En préparation | Employé | Vérifier la commande et dater la transition. |
| En préparation | En cuisson | Employé | Cuisson nécessaire. Suivi client. |
| En préparation | Prête | Employé | Cuisson facultative, commande prête. |
| En cuisson | Prête | Employé | Cuisson terminée. |
| Prête | Retirée | Employé | Nom, numéro, conditions et statut vérifiés. Libération historique du numéro. |
| Confirmée, En préparation, En cuisson, Prête | Annulée | Décision administrateur, application système | Demande admissible, vérifications valides, statut recontrôlé avant validation. Retrait simultané arbitré par la première transition locale valide. |
| Prête | Non récupérée | Employé habilité | Retrait impossible selon RM-33. Trace et traitement D07. |

Retirée, Annulée et Non récupérée sont terminaux pour le parcours ordinaire. Le retard reste un indicateur. Une demande en attente ou refusée ne change pas le statut de la commande.

## 11. KDS

Aucune entité. Données : numéro, créneau, lignes, quantités, compositions, statut, heures, retard calculé, actions. Tri créneau, jour/futur, filtres, actualisation asynchrone. Commandes comptoir exclues. Aucun rôle supplémentaire.

## 12. Retrait

Contrôle numéro, nom, statut Prête, permission. Passage à Retirée, date/heure, employé, libération numéro, historique. Double remise interdite. Données personnelles minimales.

## 13. Annulations — B3-02 à B3-07 et F1-01 à F1-07

Le client peut demander avant retrait à partir de Confirmée, En préparation, En cuisson ou Prête. Cela inclut la commande anti-gaspillage. Le client donne un motif. L’employé consigne les quantités. L’administrateur décide avec justification et le système applique. Une demande est possible à la fois pour la même commande. Employé et administrateur ont des actions distinctes. Seul l’administrateur peut autoriser un remboursement.

Avant toute décision, vérifier que les lignes, le statut et les quantités sont toujours ceux des constats. Si le statut ou la préparation a changé, conserver les anciennes traces et créer les vérifications mises à jour. La demande décidée référence les vérifications effectivement utilisées, avec une seule version pertinente par ligne et toutes les lignes nécessaires pour motiver la décision.

| Situation | Capacité | Numéro |
| --- | --- | --- |
| Demande en attente ou refusée | Conservée | Conservé |
| Annulation effective avant préparation | Libérée si créneau réservable | Libéré, historique maintenu |
| Annulation effective après début de préparation | Conservée | Libéré, historique maintenu |
| Retrait effectué | Conservée | Libéré, historique maintenu |

Quand retrait et annulation concourent, la première transition admissible validée emporte l’effet. La seconde relit l’état, échoue et ne touche ni l’attribution ni la finance. Pour l’anti-gaspillage, aucune republication automatique. Si le restaurant ne peut honorer en sécurité, préparer l’intégral D07.

## 14. Non-récupération

RM-33 : maintien selon sécurité alimentaire, contact, passage à Non récupérée, libération numéro, revente éventuelle, remboursement selon règles. Aucun délai universel, pénalité ou remboursement automatique inventé.

## 15. Concurrence

Transitions, retrait, annulation et libération de numéro dans des transactions MariaDB. Vérification du statut courant ; action sur statut obsolète refusée. Deux employés : une seule transition. Numéro : une seule attribution active. Paiement externe non garanti par la transaction locale.

## 16. Dépendances

D01 client/employé/admin, D02 article, D03 créneau, D04 réservation/panier, D06 paiement/numéro, D07 anti-gaspillage/remboursement, D08 audit/notifications.

## 17. Scénarios documentaires — 58

Les identifiants historiques sont conservés dans la colonne ID antérieur. Les cas « Ajout F » couvrent une lacune du diagnostic. Tous les cas sont documentaires et préparent des essais avec données fictives.

| ID | Titre / objectif | Acteur | Références | Entités | Préconditions | Données fictives | Action | Résultat fonctionnel | Résultat sur les données | Invariant | Preuve future | Type | État |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| D05-S01 | Créer la commande après paiement vérifié | Système | RM-13, RM-15 | COMMANDE, LIGNE_COMMANDE, HISTORIQUE_STATUT_COMMANDE, NUMERO_RETRAIT, RESERVATION_CRENEAU | Client identifié, V1 37,50 €, créneau 12:00–12:30 protégé, numéro 042 protégé, paiement confirmé, montant/devise vérifiés, ressources disponibles | Trois lignes, commande réalisable | Créer la commande | Commande Confirmée | Lignes/choix/statut initial/numéro 042 ; réservation convertie sans double comptage | Une seule commande pour l’engagement ; paiement confirmé ne suffit pas sans faisabilité | Réponse, commande, lignes, historique, attribution 042, occupation | Nominal | Conforme — non exécuté |
| D05-S02 | Refus de création sans paiement vérifié | Système | RM-13, RM-14 | COMMANDE | Panier 37,50 €, paiement non confirmé | Aucun statut financier vérifié | Tenter la création | Refus | Aucune commande | Pas de commande sans paiement confirmé | Absence de commande | Négatif | Conforme — non exécuté |
| D05-S03 | Confirmation répétée sans duplication | Système | RM-15 | COMMANDE, PAIEMENT | Commande 042 déjà créée | Même événement financier rejoué | Rejouer la confirmation | Aucune seconde commande | Une seule commande et un seul numéro | Idempotence de la confirmation | Comptage commandes/numéros | Concurrence | Conforme — non exécuté |
| D05-S04 | Deux conversions concurrentes | Système | RM-15 | COMMANDE, RESERVATION_CRENEAU | Réservation protégée, paiement confirmé | Deux traitements simultanés | Convertir deux fois | Une seule commande | Une seule conversion | Pas de double occupation | Résultats + comptage | Concurrence | Conforme — non exécuté |
| D05-S05 | Création d’une commande normale | Système | RM-15 | COMMANDE, LIGNE_COMMANDE | Paiement confirmé, créneau admissible | Burger 12,50 €, frites 3,00 €, eau 2,00 € | Créer | Commande Confirmée | Total 17,50 €, lignes historiques | Prix et composition figés | Réponse + lignes | Nominal | Conforme — non exécuté |
| D05-S06 | Création d’une commande anti-gaspillage payée | Système | RM-15, RM-22 | COMMANDE, HISTORIQUE_STATUT_COMMANDE | Offre prête, paiement confirmé, quantité disponible | Commande 5,00 € | Créer | Commande Prête | Statut initial Prête | Aucun passage fictif par préparation/cuisson | Statut + historique | Nominal | Conforme — non exécuté |
| D05-S07 | Commande historique après changement du catalogue | Client | RM-02, RM-15 | COMMANDE, LIGNE_COMMANDE | Commande payée avec burger 12,50 € | Nouveau prix 14,00 € | Consulter | Prix 12,50 € conservé | Aucun recalcul | Historique commercial figé | Réponse + ligne | Nominal | Conforme — non exécuté |
| D05-S08 | Commande historique après renommage d’un article | Client | RM-02, RM-15 | LIGNE_COMMANDE | Commande avec « Burger Signature » | Article renommé « Signature 2026 » | Consulter | Désignation historique conservée | Aucun remplacement | Le nom acheté reste | Réponse + ligne | Nominal | Conforme — non exécuté |
| D05-S09 | Commande historique après changement de quantité | Client | RM-15 | LIGNE_COMMANDE | Commande avec qty2 | Catalogue modifié | Consulter | Quantité 2 conservée | Aucune modification | Quantité achetée figée | Réponse + ligne | Nominal | Conforme — non exécuté |
| D05-S10 | Commande historique après changement de composition | Client | RM-03, RM-15 | CHOIX_MENU_COMMANDE | Commande avec eau | Menu courant avec cola | Consulter | Eau historique conservée | Aucun remplacement | Composition achetée figée | Réponse + choix | Nominal | Conforme — non exécuté |
| D05-S11 | Commande historique après modification du catalogue | Client | RM-02, RM-15 | COMMANDE, LIGNE_COMMANDE | Commande payée | Nouveau catalogue | Consulter | Montant et lignes inchangés | Aucun recalcul | Aucun recalcul rétroactif | Réponse + commande | Nominal | Conforme — non exécuté |
| D05-S12 | Commande historique avec article désactivé | Client | RM-02, RM-15 | LIGNE_COMMANDE | Article retiré du catalogue | Article actif=false | Consulter | Ligne historique visible | Aucune suppression | L’historique survit à la désactivation | Réponse + ligne | Nominal | Conforme — non exécuté |
| D05-S13 | Attribution du premier numéro | Système | RM-11, RM-17 | NUMERO_RETRAIT, ATTRIBUTION_NUMERO_RETRAIT | Aucune attribution active | Compteur à 001 | Attribuer | Numéro 001 | Attribution active 001 | Numéros 001–300 | Réponse + attribution | Nominal | Conforme — non exécuté |
| D05-S14 | Attribution après 300 | Système | RM-11 | NUMERO_RETRAIT, COMPTEUR_NUMERO_RETRAIT | Dernier numéro 300 libéré | Cycle suivant | Attribuer | Retour à 001 | Nouvelle attribution 001 | Cycle continu, pas de remise à zéro quotidienne | Réponse + compteur | Limite | Conforme — non exécuté |
| D05-S15 | Attribution d’un numéro occupé | Système | RM-11, RM-17 | NUMERO_RETRAIT | Numéro 042 actif | Demande d’attribution 042 | Attribuer | Refus de double attribution active | Aucune seconde attribution active | Un numéro actif n’est pas réattribué | Réponse + attributions | Concurrence | Conforme — non exécuté |
| D05-S16 | Deux attributions simultanées | Système | RM-11 | NUMERO_RETRAIT, COMPTEUR_NUMERO_RETRAIT | Compteur 041 | Deux commandes à confirmer | Attribuer deux numéros | 042 et 043 distincts | Deux attributions actives | Pas de doublon | Réponses + compteur | Concurrence | Conforme — non exécuté |
| D05-S17 | Attribution avec 300 numéros occupés | Système | RM-11 | NUMERO_RETRAIT | 300 numéros actifs | Nouvelle commande | Attribuer | Refus ou attente selon règle | Aucun numéro | Pas de 301 | Réponse + état | Limite | Conforme — non exécuté |
| D05-S18 | Réservation avant paiement | Système | RM-07, RM-15 | RESERVATION_CRENEAU | Paiement non confirmé | Réservation 10 min | Créer une commande | Refus | Aucune commande | La réservation n’est pas une commande | Absence de commande | Négatif | Conforme — non exécuté |
| D05-S19 | Paiement incertain | Système | RM-14, RM-15 | PAIEMENT, COMMANDE | Paiement sans réponse | Statut incertain | Créer | Aucune commande confirmée | Aucune ligne | Pas de commande sur incertitude | État + journal | Sécurité | Conforme — non exécuté |
| D05-S20 | Validation du retrait | Employé | RM-11, RM-17 | COMMANDE, HISTORIQUE_STATUT_COMMANDE, NUMERO_RETRAIT | Commande 042 Prête, client présent, nom vérifié | Remise effective à 12:10 | Valider | Statut Retirée | Date/heure, acteur, numéro libéré | Retrait réel seulement | Réponse + historique | Nominal | Conforme — non exécuté |
| D05-S21 | Validation d’une annulation définitive | Administrateur | RM-18, RM-23 | COMMANDE, DEMANDE_ANNULATION, HISTORIQUE_STATUT_COMMANDE | Demande acceptée | Commande Confirmée | Appliquer | Statut Annulée | Décision et historique | Annulation effective seulement après décision | Réponse + statut | Nominal | Conforme — non exécuté |
| D05-S22 | Traitement d’une commande non récupérée | Employé/Administrateur | RM-15, RM-33 | COMMANDE, HISTORIQUE_STATUT_COMMANDE | Commande Prête, retrait non effectué | Conditions de clôture réunies | Clôturer | Statut Non récupérée | Numéro libéré, historique | Pas de pénalité inventée | Réponse + statut | Limite | Conforme — non exécuté |
| D05-S23 | Attribution le jour suivant | Système | RM-11 | COMPTEUR_NUMERO_RETRAIT | Dernier numéro 042 | Nouveau jour | Attribuer | 043, pas de remise à zéro | Compteur continu | Pas de reset quotidien | Compteur | Limite | Conforme — non exécuté |
| D05-S24 | Début de préparation | Employé | RM-15, RM-16 | COMMANDE, HISTORIQUE_STATUT_COMMANDE | Commande Confirmée | Début réel 11:50 | Démarrer | En préparation | Historique 11:50 | Action réelle de l’employé | Réponse + historique | Nominal | Conforme — non exécuté |
| D05-S25 | Début de cuisson | Employé | RM-15, RM-16 | COMMANDE, HISTORIQUE_STATUT_COMMANDE | Commande En préparation | Début réel 11:55 | Démarrer la cuisson | En cuisson | Historique 11:55 | Cuisson réelle, pas automatique | Réponse + historique | Nominal | Conforme — non exécuté |
| D05-S26 | Passage direct de préparation à prête | Employé | RM-15, RM-16 | COMMANDE, HISTORIQUE_STATUT_COMMANDE | Commande En préparation sans cuisson | Préparation finie 12:00 | Terminer | Prête | Aucun statut En cuisson | Cuisson facultative | Réponse + historique | Nominal | Conforme — non exécuté |
| D05-S27 | Fin de cuisson | Employé | RM-15, RM-16 | COMMANDE, HISTORIQUE_STATUT_COMMANDE | Commande En cuisson | Cuisson finie 12:05 | Terminer | Prête | Historique 12:05 | Pas de retour arrière | Réponse + historique | Nominal | Conforme — non exécuté |
| D05-S28 | Transition interdite | Employé | RM-15 | COMMANDE | Commande En préparation | Valider Retirée | Tenter | Refus | Statut inchangé | Pas de saut d’état | Réponse + statut | Négatif | Conforme — non exécuté |
| D05-S29 | Action d’un employé non autorisé | Employé | RM-27 | COMMANDE | Employé sans permission | Annulation administrative | Tenter | Refus serveur | Aucune modification | Rôles distincts | Réponse + statut | Sécurité | Conforme — non exécuté |
| D05-S30 | Deux employés agissent en même temps | Employé A / Employé B | RM-15, RM-27 | COMMANDE, HISTORIQUE_STATUT_COMMANDE | Commande Confirmée, aucune préparation commencée | A demande En préparation ; B demande Prête directement | Envoyer deux transitions concurrentes | A peut être accepté si les conditions sont réunies ; le saut direct Confirmée→Prête est refusé ; une transition ultérieure vers Prête n’est acceptée qu’après préparation réelle | Historique cohérent, aucune disponibilité fictive | Pas de double transition ; deux transitions successives valides ne sont pas un double effet | Réponses A/B, historique, état final | Concurrence | Conforme — non exécuté ; RES-23 maintenue |
| D05-S31 | Action avec statut obsolète | Employé | RM-15, RM-16 | COMMANDE | Écran affiche Confirmée, commande déjà Prête | Action basée sur l’ancien statut | Tenter | Refus | Statut réel préservé | Pas d’écrasement | Réponse + statut | Concurrence | Conforme — non exécuté |
| D05-S32 | Consultation d’une commande en retard | Employé | RM-16 | COMMANDE | Commande Prête, créneau 12:00, heure 12:20 | Retard constaté | Consulter KDS | Signalement visuel | Aucun huitième statut | Retard ≠ statut | Réponse + affichage | Limite | Conforme — non exécuté |
| D05-S33 | Consultation d’une commande future | Employé | RM-16 | COMMANDE | Commande Confirmée demain 12:00 | Consultation KDS | Consulter | Visible dans les futures | Aucun démarrage automatique | Pas de préparation automatique | Réponse + liste | Nominal | Conforme — non exécuté |
| D05-S34 | Commande comptoir hors file en ligne | Employé | RM-16 | COMMANDE | Commande passée au comptoir | Aucune commande web | Consulter KDS | Non intégrée automatiquement | Aucune commande web | Pas de caisse inventée | Réponse + liste | Négatif | Conforme — non exécuté |
| D05-S35 | Affichage KDS | Employé | RM-15, RM-16 | COMMANDE | Commandes du jour | Tri par créneau | Afficher | Cartes triées | Aucune modification | Pas de WebSocket/fréquence inventée | Réponse + écran | Nominal | Conforme — non exécuté |
| D05-S36 | Retrait avec numéro et nom corrects | Employé | RM-11, RM-17 | COMMANDE, NUMERO_RETRAIT | Commande 042 Prête, client présent | Nom et numéro vérifiés | Retirer | Retirée | Numéro libéré | Retrait effectif | Réponse + historique | Nominal | Conforme — non exécuté |
| D05-S37 | Retrait avec numéro incorrect | Employé | RM-17 | COMMANDE | Commande 042 Prête | Numéro 043 présenté | Tenter | Refus | Aucun retrait | Un numéro ne suffit pas | Réponse + statut | Négatif | Conforme — non exécuté |
| D05-S38 | Retrait avec nom incorrect | Employé | RM-17 | COMMANDE | Commande 042 Prête | Nom différent | Tenter | Refus | Aucun retrait | Vérification du nom | Réponse + statut | Négatif | Conforme — non exécuté |
| D05-S39 | Retrait d’une commande non prête | Employé | RM-17 | COMMANDE | Commande En cuisson | Tenter le retrait | Tenter | Refus | Statut préservé | Pas de retrait prématuré | Réponse + statut | Négatif | Conforme — non exécuté |
| D05-S40 | Retrait d’une commande déjà retirée | Employé | RM-11, RM-17 | COMMANDE, NUMERO_RETRAIT | Commande 042 Retirée | Seconde validation | Tenter | Aucun second retrait | Aucune nouvelle libération | Pas de double retrait | Réponse + historique | Négatif | Conforme — non exécuté |
| D05-S41 | Demande d’annulation client | Client | RM-18, RM-23 | DEMANDE_ANNULATION, COMMANDE | Commande En préparation | Motif fourni | Demander | Demande enregistrée | Commande inchangée | La demande n’annule pas | Réponse + demande | Nominal | Conforme — non exécuté |
| D05-S42 | Consultation d’une demande en attente | Client | RM-15 | DEMANDE_ANNULATION, COMMANDE | Demande déposée | Aucune décision | Consulter | Demande visible en attente | Statut commande inchangé | Pas de statut commande en attente | Réponse + demande | Nominal | Conforme — non exécuté |
| D05-S43 | Consultation d’une demande refusée | Client | RM-15 | DEMANDE_ANNULATION, COMMANDE | Demande refusée | Décision enregistrée | Consulter | Refus visible | Commande non annulée | Refus ≠ annulation | Réponse + demande | Négatif | Conforme — non exécuté |
| D05-S44 | Annulation avant préparation | Administrateur | RM-18 | COMMANDE, DEMANDE_ANNULATION | Commande Confirmée, rien préparé | Décision acceptée | Appliquer | Annulée | Numéro libéré, capacité libérable | Libération conditionnelle | Réponse + statut | Nominal | Conforme — non exécuté |
| D05-S45 | Annulation après préparation | Administrateur | RM-18 | COMMANDE, DEMANDE_ANNULATION | Commande En préparation | Décision acceptée | Appliquer | Annulée | Capacité consommée maintenue | Pas de place recréée | Réponse + statut | Négatif | Conforme — non exécuté |
| D05-S46 | Décision et préparation simultanées | Administrateur/Employé | RM-15, RM-18 | COMMANDE, DEMANDE_ANNULATION | Demande en cours, préparation commence | Deux actions concurrentes | Traiter | Une seule issue terminale cohérente | Historique sans contradiction | Pas de double état | Résultats + historique | Concurrence | Conforme — non exécuté |
| D05-S47 | Commande prête non récupérée | Employé/Administrateur | RM-15, RM-16 | COMMANDE | Commande Prête, non retirée | Conditions de clôture | Clôturer | Non récupérée | Numéro libéré | Ne pas confondre avec retard | Réponse + statut | Limite | Conforme — non exécuté |
| D05-S48 | Fermeture après paiement | Administrateur | RM-32 | COMMANDE, FERMETURE_EXCEPTIONNELLE | Commande payée 08/12 | Fermeture ajoutée | Fermer | Commande identifiée, traitement explicite | Pas de suppression | Pas d’annulation silencieuse | Décision + commande | Sécurité | Conforme — non exécuté |
| D05-S49 | Commande payée devenue impossible | Administrateur | RM-23 | COMMANDE, PAIEMENT | Paiement confirmé, service impossible | Aucune réalisation possible | Traiter | Remboursement intégral engagé | Historique conservé | Pas de commande fictive | Décision + remboursement | Sécurité | Conforme — non exécuté |
| D05-S50 | Accès à la commande d’un autre client | Client | RM-27 | COMMANDE | Client A connecté | ID commande de B | Consulter | Refus serveur | Aucune donnée | Cloisonnement | Réponse + absence de données | Sécurité | Conforme — non exécuté |
| D05-S51 | Action administrative par un employé | Employé | RM-27 | COMMANDE | Employé connecté | Décision d’annulation | Tenter | Refus | Aucune décision | Admin seul décide | Réponse + statut | Sécurité | Conforme — non exécuté |
| D05-S52 | Requête répétée | Client | RM-15 | COMMANDE | Demande déjà traitée | Même requête rejouée | Rejouer | Aucun second effet | Une seule trace | Idempotence | Comptage + historique | Concurrence | Conforme — non exécuté |
| D05-S53 | Redis indisponible | Système | RM-15 | COMMANDE, HISTORIQUE_STATUT_COMMANDE | Redis arrêté, MariaDB disponible | Transition demandée | Agir | MariaDB décide | Aucun statut perdu | Redis non critique | Réponse + historique | Reprise | Conforme — non exécuté |
| D05-S54 | MariaDB indisponible | Système | RM-15 | COMMANDE | MariaDB arrêtée | Transition demandée | Agir | Refus sécurisé | Aucune transition | Pas de vérité sans MariaDB | Réponse + état | Reprise | Conforme — non exécuté |
| D05-S55 | Consultation après anonymisation | Ancien client / Administrateur | RM-36 | COMMANDE, UTILISATEUR, SESSION | Compte anonymisé, anciennes sessions révoquées, jetons invalidés, historique conservé si justifié | Ancienne session S-OLD | Tenter de consulter une commande | Accès refusé via l’ancienne session | Aucune réactivation de compte ; aucune donnée communiquée | L’anonymisation ne constitue pas une authentification | Réponse de refus, état session, champs historiques | Sécurité | Conforme — non exécuté |
| D05-S56 | Vérification devenue obsolète | Administrateur | RM-18 | VERIFICATION_QUANTITE_PREPAREE, COMMANDE | Vérification 1/3 préparé | Préparation passe à 2/3 | Décider | Nouvelle vérification requise | Ancienne conservée | Pas de décision sur données dépassées | Historique des vérifications | Sécurité | Conforme — non exécuté |
| D05-S57 | Retrait et annulation de la même commande | Employé / Administrateur | RM-17, RM-18 | COMMANDE, DEMANDE_ANNULATION | Commande Prête, demande admissible, vérification disponible | Employé valide le retrait ; admin applique l’annulation | Deux actions concurrentes | La première transition terminale valide détermine l’état ; la seconde incompatible est refusée | Historique cohérent, numéro libéré une seule fois | Retirée et Annulée ne coexistent jamais ; aucune priorité inventée | Résultats, historique, libération, état financier | Concurrence | Conforme — non exécuté ; RES-23 |
| D05-S58 | Demandes d’annulation En cuisson et Prête | Client | RM-15, RM-18 | DEMANDE_ANNULATION, COMMANDE | Cas A : première demande en attente, commande passée Prête, seconde demande ; cas B : première demande déjà traitée, commande encore avant retrait, nouvelle demande | Deux situations distinctes | Demander | Cas A : une seule demande en attente, seconde empêchée ; cas B : conditions de nouvelle demande vérifiées, première décision conservée | Historique des demandes conservé ; aucun statut modifié automatiquement | Pas de demande concurrente en attente ; pas d’interdiction définitive inventée | Réponses, historique, décisions | Limite | Conforme — non exécuté ; conditions après refus en réserve |
## 18. Zoning

C10, C11, C12, E02, E03, E04, A02, A06, A07, A17. 42 écrans conservés.

## 19. Explications pédagogiques

- Commande après paiement vérifié.
- Identifiant permanent ≠ numéro.
- Numéro historique réutilisable.
- KDS = calcul.
- Retard = indicateur.
- Statut + historique.
- Demande d’annulation ≠ annulation.
- Paiement/commande/remboursement = cycles distincts.

## 20. Réserves et statut

Réserves : structure du compteur D06, politique non-récupération D07, réconciliation D06, durées RGPD.

Transcription conceptuelle soumise au contrôle ChatGPT et chef de projet.

## 21. Entité VERIFICATION_QUANTITE_PREPAREE

| Propriété | Signification | Domaine | Obl. | Contraintes | Exemple | Règle |
|---|---|---|---|---|---|---|
| `id_verification` | Identifiant | Entier | Oui | Unique | 1 | B3-02 |
| date_verification | Horodatage du constat | Date-heure | Oui | Immuable pour ce constat | 2026-12-01 10:30 | F1-03 |
| statut_constate | Statut observé | Énumération commande | Oui | Sert au recontrôle de fraîcheur | En cuisson | F1-04 |
| quantite_preparee | Quantité constatée préparée | Entier de comptage | Oui | De zéro à la quantité commandée | 1 | B3-03 |
| quantite_non_preparee | Quantité constatée non préparée | Entier de comptage | Oui | Préparée + non préparée = commandée | 2 | B3-03 |
| `justification` | Justification | Chaîne | Non | — | vérification cuisine | B3-02 |

Contraintes : somme = quantité commandée ; aucune valeur négative ; nouvel enregistrement en cas de correction ; lien obligatoire à la demande, à la ligne et à l’employé vérificateur.

Associations : `DEMANDE_ANNULATION (0,n) — Vérifier — (1,1) VERIFICATION`, `LIGNE_COMMANDE (0,n) — Contrôler — (1,1) VERIFICATION`, `UTILISATEUR (0,n) — Effectuer — (1,1) VERIFICATION`.

La ligne contrôlée appartient à la commande de la demande. Le lien « Retenir comme preuve » relie la décision portée par DEMANDE_ANNULATION aux VERIFICATION_QUANTITE_PREPAREE effectivement utilisées. La vérification appartient à une demande et peut ne jamais être retenue. Un changement depuis le constat exige un nouveau constat. La ligne de commande ne porte pas de copie mutable des quantités constatées.
## 22. Dépendances d’annulation

Voir §10 pour les transitions, §13 pour les effets et §21 pour les preuves. Une contestation financière après Retirée, Annulée ou Non récupérée demeure indépendante d’une nouvelle demande ordinaire d’annulation. Le remboursement suit D07.
