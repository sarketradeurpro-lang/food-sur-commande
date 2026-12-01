# DATA-01 — Domaine 06 — Paiements

**Projet :** Food sur commande — DWWM.  
**Statut :** transcription conceptuelle des arbitrages D6-A01 à D6-A22, soumise au contrôle ChatGPT et chef de projet.  
**Périmètre :** Stripe Checkout, tentatives, événements, historique, attribution et compteur de numéros.  
**Hors périmètre :** remboursements complets, commandes, KDS, audit général.

## 1. Objectifs et périmètre

Décrire les données nécessaires pour :

- créer une tentative de paiement ;
- vérifier le résultat auprès de Stripe ;
- conserver les références minimales ;
- gérer les webhooks ;
- assurer l’idempotence ;
- réconcilier les paiements incertains ;
- attribuer les numéros 001–300 ;
- convertir en commande uniquement si le paiement est confirmé et la commande réalisable.

## 2. Sources vérifiées

Voir [sources officielles](DATA-01-Sources-officielles.md), sections Stripe Checkout, événements, idempotence, devises et remboursements. Pour un parcours carte, la décision repose sur l’état financier du prestataire vérifié côté serveur. checkout.session.completed indique une session terminée et déclenche la vérification. F2-08.

## 3. D6-A01 à D6-A22

| Réf. | Décision |
|---|---|
| D6-A01 | Stripe Checkout en test, sous réserve de vérification officielle |
| D6-A02 | Une entité PAIEMENT par tentative, sans TENTATIVE_PAIEMENT |
| D6-A03 | Verrouillage logique et conservation des données commerciales |
| D6-A04 | Centimes entiers et contrôles exacts |
| D6-A05 | Statut courant + historique des paiements |
| D6-A06 | Références minimales pour traitement et réconciliation |
| D6-A07 | Clés d’idempotence, références uniques, contraintes transactionnelles |
| D6-A08 | Webhooks + vérifications périodiques |
| D6-A09 | Vérifier la réalisabilité, remboursement intégral sinon |
| D6-A10 | Position cyclique persistante, sans reset quotidien |
| D6-A11 | Entité historique distincte pour les attributions |
| D6-A12 | Transactions locales cohérentes réservation/numéro/paiement/commande |
| D6-A13 | Refus des nouvelles opérations MariaDB, reprise des paiements engagés |
| D6-A14 | Bloquer la conversion, conserver le réel, vérifier si montant incohérent |
| D6-A15 | Minimisation, aucun secret inutile |
| D6-A16 | Webhooks techniques reportés au développement |
| D6-A17 | Séparer NUMERO_RETRAIT, ATTRIBUTION_NUMERO_RETRAIT, COMPTEUR |
| D6-A18 | Corriger les associations paiement/réservation/commande/historique/attribution |
| D6-A19 | Interdire une nouvelle tentative incompatible pendant un engagement |
| D6-A20 | Paiement confirmé sans commande réalisable, remboursement D07 |
| D6-A21 | Distinguer panne avant engagement et opération engagée incertaine |
| D6-A22 | Vérifier les références Stripe officielles avant intégration |

## 4. Entités

| Entité | Responsabilité |
|---|---|
| `PAIEMENT` | Une tentative, montant, statut, références |
| `EVENEMENT_PAIEMENT` | Webhook reçu et traitement |
| `HISTORIQUE_STATUT_PAIEMENT` | Transitions du paiement |
| `ATTRIBUTION_NUMERO_RETRAIT` | Utilisation temporaire/historique d’un numéro |
| `COMPTEUR_NUMERO_RETRAIT` | Position cyclique persistante |

`NUMERO_RETRAIT` reste dans D05.

## 5. Dictionnaire

### `PAIEMENT`

| Propriété | Signification | Domaine | Obl. | Contraintes | Exemple | Règle |
|---|---|---|---|---|---|---|
| `id_paiement` | Identifiant | Entier | Oui | Unique | 7001 | D6-A02 |
| `montant_accepte_cents` | Montant accepté | Entier | Oui | ≥ 0 | 3000 | D6-A04 |
| `montant_paye_cents` | Montant payé | Entier | Non | ≥ 0 | 3000 | D6-A04 |
| `devise` | Devise | Chaîne 3 | Oui | EUR | EUR | D6-A04 |
| `statut` | Statut | Énumération | Oui | 6 valeurs | Paye | D6-A05 |
| reference_checkout | Session Checkout | Référence opaque | Non | Rapprochement de la tentative d’origine, préservé comme preuve | cs_test_fictif | D6-A01, F2-08 |
| reference_encaissement | Référence externe du fait financier constaté | Référence opaque | Conditionnel | Obligatoire si encaissement confirmé. Distincte par encaissement réel, jamais confondue avec ID d’événement. | encaissement-fictif-01 | F2-06, F2-08 |
| origine_constat | Origine du fait financier | Énumération conceptuelle | Oui | Tentative locale ou encaissement supplémentaire rapproché avec le même engagement | tentative_locale | F2-06 |
| reference_paiement_prestataire | Référence Stripe de rapprochement | Référence opaque | Non | Rattachement à l’engagement. L’unicité utile du fait financier porte sur reference_encaissement. | pi_test_fictif | D6-A06, F2-06 |
| `cle_idempotence` | Clé | Chaîne | Oui | Unique | pay-1001-1 | D6-A07 |
| `date_creation` | Création | Date-heure | Oui | — | 2026-11-30 10:00 | D6-A05 |
| `date_confirmation` | Confirmation | Date-heure | Non | — | 2026-11-30 10:01 | D6-A05 |
| `motif_echec` | Motif | Chaîne | Non | — | refus | D6-A06 |

### `EVENEMENT_PAIEMENT`

| Propriété | Signification | Domaine | Obl. | Contraintes | Exemple | Règle |
|---|---|---|---|---|---|---|
| `id_evenement` | Identifiant | Entier | Oui | Unique | 8001 | D6-A07 |
| `id_evenement_prestataire` | ID Stripe | Chaîne | Oui | Unique | evt_... | D6-A07 |
| `type` | Type | Chaîne | Oui | — | checkout.session.completed | D6-A07 |
| `date_reception` | Réception | Date-heure | Oui | — | 2026-11-30 10:01 | D6-A07 |
| `signature_valide` | Signature | Booléen | Oui | — | vrai | D6-A07 |
| `statut_traitement` | Traitement | Énumération | Oui | recu, traite, ignore, erreur | traite | D6-A07 |
| `reference_paiement` | Paiement | Chaîne | Non | — | pi_... | D6-A07 |

### `HISTORIQUE_STATUT_PAIEMENT`

| Propriété | Signification | Domaine | Obl. | Contraintes | Exemple | Règle |
|---|---|---|---|---|---|---|
| `id_historique` | Identifiant | Entier | Oui | Unique | 9001 | D6-A05 |
| `statut_precedent` | Avant | Énumération | Non | Nul au premier | — | D6-A05 |
| `statut_nouveau` | Après | Énumération | Oui | 6 valeurs | Paye | D6-A05 |
| `date_heure` | Date | Date-heure | Oui | — | 2026-11-30 10:01 | D6-A05 |
| `source` | Source | Énumération | Oui | webhook, verification, systeme | webhook | D6-A08 |

### `ATTRIBUTION_NUMERO_RETRAIT`

| Propriété | Signification | Domaine | Obl. | Contraintes | Exemple | Règle |
|---|---|---|---|---|---|---|
| `id_attribution` | Identifiant | Entier | Oui | Unique | 10001 | D6-A11 |
| `valeur` | Numéro | Entier 1..300 | Oui | Unique actif | 25 | D6-A17 |
| `statut` | État | Énumération | Oui | reserve, attribue, libere | attribue | D6-A11 |
| `date_reservation` | Réservation | Date-heure | Oui | — | 2026-11-30 09:59 | D6-A11 |
| `date_attribution` | Attribution | Date-heure | Non | — | 2026-11-30 10:01 | D6-A11 |
| `date_liberation` | Libération | Date-heure | Non | — | — | D6-A11 |

### `COMPTEUR_NUMERO_RETRAIT`

| Propriété | Signification | Domaine | Obl. | Contraintes | Exemple | Règle |
|---|---|---|---|---|---|---|
| `id_compteur` | Identifiant | Entier | Oui | Unique | 1 | D6-A10 |
| `prochaine_valeur` | Prochaine valeur | Entier 1..300 | Oui | — | 26 | D6-A10 |
| `date_maj` | Mise à jour | Date-heure | Oui | — | 2026-11-30 10:01 | D6-A10 |

## 6. Associations

Relations possédées par ce domaine. Le lien formulé réciproquement dans un autre domaine ne crée pas une seconde association. Voir la [matrice de référence](DATA-01-Matrice-associations.md).

| ID | Entité A | Card. A | Verbe | Card. B | Entité B | Condition |
| --- | --- | --- | --- | --- | --- | --- |
| AS-D06-01 | RESERVATION_CRENEAU | 0,n | Donner lieu | 1,1 | PAIEMENT | Plusieurs encaissements vérifiés possibles, une seule commande au maximum. |
| AS-D06-02 | PAIEMENT | 0,1 | Financer | 1,1 | COMMANDE | Un encaissement peut ne pas avoir de commande. |
| AS-D06-03 | PAIEMENT | 1,n | Historiser | 1,1 | HISTORIQUE_STATUT_PAIEMENT | L’ancienne tentative échouée est terminale. |
| AS-D06-04 | PAIEMENT | 0,n | Concerner | 0,1 | EVENEMENT_PAIEMENT | Référence externe et état financier distincts. |
| AS-D06-05 | NUMERO_RETRAIT | 0,n | Faire l’objet | 1,1 | ATTRIBUTION_NUMERO_RETRAIT | Une occupation active maximale. |
| AS-D06-06 | RESERVATION_CRENEAU | 0,n | Recevoir | 1,1 | ATTRIBUTION_NUMERO_RETRAIT | Une attribution active/protégée maximale. |
| AS-D06-07 | COMMANDE | 1,1 | Correspondre | 0,1 | ATTRIBUTION_NUMERO_RETRAIT | Une attribution peut ne jamais avoir de commande. |
| AS-D06-08 | ATTRIBUTION_NUMERO_RETRAIT | 0,n | Rattacher la tentative | 1,1 | PAIEMENT | Lien cohérent avec réservation et panier. |

Le compteur de retrait est un état global de coordination du cycle. Il ne représente pas un lien contractuel avec chaque attribution. Les références du PANIER engagé sont joignables sans ambiguïté par la RESERVATION_CRENEAU.

## 7. Contraintes

- Un paiement par tentative ; pas de TENTATIVE séparée.
- Une réservation plusieurs tentatives.
- Une réservation a au plus une commande. Au plus un paiement la finance. Les autres encaissements réellement constatés sont conservés comme PAIEMENT distincts du même engagement et l’excédent confirmé est orienté vers D07.
- Un paiement authentique peut ne financer aucune commande. Chaque paiement garde son montant réel et son lien à l’engagement, même en cas d’écart ou d’impossibilité.
- Tentative engagée/incertaine bloque une tentative incompatible.
- Un paiement a au moins un historique initial.
- Événement authentifié non immédiatement rapproché possible.
- Une attribution un seul numéro.
- Un numéro jamais plusieurs attributions actives.
- Somme remboursable non dépassée.
- Clé d’idempotence unique par opération.

## 8. Stripe Checkout — F2-02 et F2-03

La session externe héberge la saisie carte de test. Le projet ne conserve aucune donnée carte. Stripe permet une expiration programmée entre 30 minutes et 24 heures après création. Une session ouverte peut faire l’objet d’une demande d’expiration par le serveur. Le délai local reste de 10 minutes au maximum et peut être borné plus tôt par la limite sanitaire.

À l’échéance locale, relire l’état financier. Si la session est encore ouverte et l’opération applicable, demander son expiration. Recontrôler le résultat lorsqu’une confirmation est concurrente ou que l’appel reste incertain. Libérer seulement si l’absence d’encaissement est définitivement établie. Un délai sanitaire passé bloque vente et retrait. Les ressources et références nécessaires au rapprochement restent protégées tant que la finance est incertaine.

C09 est le parcours externe et l’attente de preuve. C10 affiche le numéro après confirmation effective. Voir aussi D04 §17.

## 9. Montants

Centimes entiers : 3,90 € = 390 ; 14,50 € = 1450 ; 30,00 € = 3000.

Types futurs : `BIGINT` MariaDB, `int` PHP, `Number` JS avec `Number.isSafeInteger()`. Contrôles de bornes et conversion exacte. Aucun flottant financier.

## 10. Statuts et transitions

6 statuts : En attente, Paiement en cours, Payé, Échoué, Abandonné, Incertain.

| Initial | Final | Déclencheur | Effet |
|---|---|---|---|
| En attente | Paiement en cours | session engagée | protection |
| Paiement en cours | Payé | vérification | commande possible |
| Paiement en cours | Échoué | échec définitif | libération selon règles |
| Paiement en cours | Incertain | résultat inconnu | protection |
| Incertain | Payé | vérification | commande possible |
| Incertain | Échoué | vérification | libération |
| En attente | Abandonné | abandon vérifié | libération |
| Échoué ou Abandonné | — | état terminal de cette tentative | un autre PAIEMENT est créé si une nouvelle tentative est admissible |
| Payé | — | remboursement D07 | statut payé conservé |

Redirection navigateur ≠ preuve. Remboursement ne change pas Payé en Échoué.

## 11. Événements et confirmation financière — F2-08/09

Vérifier la signature sur le corps reçu avant de traiter l’événement. Enregistrer ses identifiants utiles et la relation au paiement. Rapprocher session, référence financière, réservation, montant accepté, montant réellement encaissé et devise EUR. Relire le statut du prestataire quand un événement est insuffisant, ancien, incompatible ou hors ordre.

checkout.session.completed indique que Checkout est terminé. La session authentique ne confirme pas à elle seule un encaissement. La conversion exige un état effectivement payé et les contrôles métier. Si un moyen différé devient applicable, checkout.session.async_payment_succeeded et checkout.session.async_payment_failed doivent être traités explicitement. Les moyens restent limités à la carte selon RM-13.

Dédupliquer l’événement et l’effet métier. Une notification répétée du même encaissement laisse une seule commande. Deux références d’encaissement vérifiées donnent deux faits financiers. Au plus une commande par réservation. L’autre encaissement donne lieu à un dossier d’intégral sur le paiement excédentaire, soumis à autorisation administrative.

## 12. Idempotence

Double clic, requête répétée, appel externe, webhook dupliqué, conversion répétée, futur remboursement. Clé unique par opération ; pas de réutilisation pour une autre opération.

## 13. Réconciliation

Webhooks + vérifications périodiques des non-résolus. Fréquence non fixée. Reprise des paiements confirmés non convertis. Transaction locale ≠ Stripe.

## 14. Numéros

`NUMERO_RETRAIT` D05 (300 valeurs). `ATTRIBUTION` et `COMPTEUR` D06. Position persistante, cycle 001–300, pas de reset quotidien, blocage si 300 occupés. Une attribution active par valeur ; historique conservé.

## 15. Pannes, incohérences et rapprochement — F2-04, F2-06, F2-09

| Situation | Action et effet |
| --- | --- |
| MariaDB indisponible avant engagement | Ne pas ouvrir Checkout. Aucun engagement local partiel. |
| Stripe indisponible ou réponse inconnue | Préserver la référence locale. Réutiliser la clé de la même opération selon la preuve. Rapprocher avant un nouvel engagement incompatible. |
| Arrêt après encaissement ou navigateur fermé | Reprise depuis les références locales et Stripe, sans dépendance au navigateur. |
| Authentique mais non payé, événement répété ou désordonné | Relever l’état autoritaire, appliquer au plus une fois. Le paiement confirmé ne régresse pas sur un événement ancien. |
| Montant ou devise incohérent | Préserver les montants réellement constatés, suspendre la conversion et faire vérifier. |
| Paiement tardif | Créer la commande uniquement si les ressources et le retrait sûr restent réalisables sous contrôle local. Sinon préparer l’intégral D07. |
| Deux encaissements réels | Deux faits PAIEMENT. Au plus un paiement finance la commande. Préparer l’intégral de l’excédentaire, après validation admin. |
| Redis indisponible | Continuer les lectures autoritaires sur MariaDB. Redis ne décide jamais de l’état financier. |

## 16. Engagement et conversion en commande — F2-07/08

1. Dans une transaction MariaDB, contrôler éligibilité et disponibilité. Figer les données acceptées, réserver place, attribution et quantité anti-gaspillage applicable, et créer la référence de la tentative. Si une ressource échoue, annuler les autres changements du même engagement.

2. Après validation locale, ouvrir Stripe avec la clé stable de cette opération. Garder la référence externe ou traiter l’incertitude par rapprochement. L’appel externe ne fait pas partie de la transaction MariaDB.

3. Après preuve financière et contrôle de réalisabilité, vérifier qu’aucune commande ne correspond déjà à la réservation. En une transaction, confirmer le paiement local, convertir la réservation, confirmer l’attribution, enregistrer commande, lignes et premier historique. Enregistrer aussi notification et email logique requis selon F4. Envoyer par SMTP après commit. Le rapprochement des faits financiers non convertis demeure distinct.

## 17. Dépendances remboursements

D06 fournit paiement d’origine, montant payé, référence prestataire, devise, références, frais réels. D07 modélise les remboursements.

## 18. Scénarios documentaires — 51

Les identifiants historiques sont conservés dans la colonne ID antérieur. Les cas « Ajout F » couvrent une lacune du diagnostic. Tous les cas sont documentaires et préparent des essais avec données fictives.

| ID | Titre / objectif | Acteur | Références | Entités | Préconditions | Données fictives | Action | Résultat fonctionnel | Résultat sur les données | Invariant | Preuve future | Type | État |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| D06-S01 | Paiement normal | Client | RM-13, RM-14 | PAIEMENT, COMMANDE | Client identifié, V1 37,50 €, créneau protégé, numéro 042 protégé, paiement authentifié et faisabilité établie | 3750 centimes EUR | Payer | Payé, commande Confirmée | Une commande, lignes, historique, numéro 042 | Une seule commande ; paiement seul insuffisant | Réponse, paiement, commande | Nominal | Conforme — non exécuté |
| D06-S02 | Paiement anti-gaspillage | Client | RM-13, RM-14, RM-22 | PAIEMENT, COMMANDE | Offre prête, quantité disponible, client identifié | Offre 5,00 € | Payer | Payé, commande Prête | Statut initial Prête | Pas de cuisson fictive | Réponse + statut | Nominal | Conforme — non exécuté |
| D06-S03 | Client non authentifié | Visiteur | RM-27 | PAIEMENT | Aucune session client | Panier valide | Payer | Refus | Aucun paiement | Authentification requise | Réponse + absence | Sécurité | Conforme — non exécuté |
| D06-S04 | Réservation inexistante | Client | RM-13 | PAIEMENT, RESERVATION_CRENEAU | Aucune réservation | Panier 37,50 € | Payer | Refus | Aucun engagement | Pas de paiement sans ressource | Réponse + état | Négatif | Conforme — non exécuté |
| D06-S05 | Réservation d’un autre client | Client | RM-27 | PAIEMENT, RESERVATION_CRENEAU | Réservation de B | Client A | Payer | Refus serveur | Aucune donnée B | Cloisonnement | Réponse | Sécurité | Conforme — non exécuté |
| D06-S06 | Réservation expirée | Client | RM-07, RM-13 | PAIEMENT, RESERVATION_CRENEAU | Réservation expirée | Paiement non engagé | Payer | Refus | Aucun paiement | Pas de paiement sur ressource expirée | Réponse + état | Négatif | Conforme — non exécuté |
| D06-S07 | Montant manipulé | Client | RM-13, RM-14 | PAIEMENT, PANIER | V1 acceptée 37,50 € | Montant navigateur 1,00 € | Payer | Aucun engagement à 1,00 € ; 3750 conservé | Aucun débit non conforme | Le client ne fixe pas le montant | Réponse + montant | Sécurité | Conforme — non exécuté |
| D06-S08 | Prix catalogue modifié | Client | RM-12, RM-13 | PAIEMENT, PANIER | V1 acceptée 37,50 € | Catalogue 40,00 € | Payer | V1 conservée | Montant 3750 | Pas de recalcul rétroactif | Réponse + version | Nominal | Conforme — non exécuté |
| D06-S09 | Nouveau montant refusé | Client | RM-13 | PAIEMENT | V1 37,50 € | Prestataire 40,00 € | Confirmer | Refus/incohérence | Aucune confirmation | Montant doit correspondre | Réponse + paiement | Sécurité | Conforme — non exécuté |
| D06-S10 | Devise inattendue | Client | RM-13 | PAIEMENT | Engagement EUR | Résultat USD | Confirmer | Incohérence | Aucune commande | Devise EUR | Réponse + devise | Sécurité | Conforme — non exécuté |
| D06-S11 | Montant confirmé différent | Client | RM-13 | PAIEMENT | Engagement 3750 | Événement 2500 | Vérifier | Incohérence | Aucune commande | Pas de modification du panier | Réponse + événement | Sécurité | Conforme — non exécuté |
| D06-S12 | Panier modifié pendant paiement | Client | RM-12, RM-13 | PAIEMENT, PANIER | Paiement engagé | Modification panier | Modifier | Refus | V1 figée | Panier engagé immuable | Réponse + version | Sécurité | Conforme — non exécuté |
| D06-S13 | Paiement en attente | Client | RM-13 | PAIEMENT | Engagement local créé | Aucun appel externe | Consulter | En attente | Aucune commande | Pas de confirmation anticipée | État | Nominal | Conforme — non exécuté |
| D06-S14 | Paiement en cours | Client | RM-13 | PAIEMENT | Session externe créée | Paiement en cours | Consulter | Paiement en cours | Aucune commande | Pas de libération | État | Nominal | Conforme — non exécuté |
| D06-S15 | Paiement confirmé | Client | RM-13, RM-15 | PAIEMENT, COMMANDE | Paiement vérifié, ressources disponibles | 37,50 € | Confirmer | Payé + commande unique | Une commande | Pas de double création | Réponse + commande | Nominal | Conforme — non exécuté |
| D06-S16 | Échec définitif | Client | RM-14 | PAIEMENT | T1 échouée définitivement | Aucune confirmation | Traiter | Échoué | Aucune commande | Échec seulement si prouvé | État + tentative | Négatif | Conforme — non exécuté |
| D06-S17 | Abandon vérifié | Client | RM-14 | PAIEMENT | Paiement sans résultat | Abandon établi | Traiter | Abandonné | Aucune commande | Pas d’abandon sur fermeture seule | État + preuve | Négatif | Conforme — non exécuté |
| D06-S18 | Incertain | Client | RM-14 | PAIEMENT | T1 engagée, V1 37,50 €, réponse absente | Résultat inconnu | Traiter | Incertain | V1 et quota protégés | Pas de seconde tentative ni conversion en échec | État, journal, vérification | Sécurité | Conforme — non exécuté |
| D06-S19 | Nouvelle tentative autorisée | Client | RM-14 | PAIEMENT | T1 échouée, ressources disponibles | T2 37,50 € | Réessayer | T2 distincte | Aucune double commande | T1 conservée | Réponse + tentatives | Nominal | Conforme — non exécuté |
| D06-S20 | Nouvelle tentative interdite | Client | RM-14 | PAIEMENT | T1 incertaine | T2 demandée | Réessayer | Refus | Aucune T2 | Pas de second paiement incertain | Réponse + état | Négatif | Conforme — non exécuté |
| D06-S21 | 3DS | Client | RM-13 | PAIEMENT | Authentification 3DS requise | Carte sandbox | Payer | Paiement en cours puis résultat | Commande selon résultat | Pas de contournement 3DS | Réponse + état | Nominal | Conforme — non exécuté |
| D06-S22 | Fermeture navigateur | Client | RM-14 | PAIEMENT | Paiement engagé | Onglet fermé | Fermer | Aucune conclusion | Ressources protégées | Fermeture ≠ échec | État + reprise | Sécurité | Conforme — non exécuté |
| D06-S23 | Expiration pendant paiement | Client | RM-07, RM-14 | PAIEMENT, RESERVATION_CRENEAU | Réservation 10 min expirée | Paiement en cours | Expirer | Ressources protégées | Pas de libération | Paiement incertain | État | Sécurité | Conforme — non exécuté |
| D06-S24 | Confirmation tardive | Client | RM-14, RM-15 | PAIEMENT, COMMANDE | Paiement confirmé après échéance | Commande encore réalisable | Confirmer | Commande unique | Créneau conservé | Pas de rejet automatique | Réponse + commande | Limite | Conforme — non exécuté |
| D06-S25 | Signature valide | Système | RM-13 | EVENEMENT_PAIEMENT | Webhook signé | Signature correcte | Traiter | Événement authentifié | Historique | Origine vérifiée | Journal + signature | Nominal | Conforme — non exécuté |
| D06-S26 | Signature invalide | Système | RM-13 | EVENEMENT_PAIEMENT | Signature incorrecte | Événement forgé | Traiter | Refus | Aucun effet | Aucun événement non authentifié | Journal | Sécurité | Conforme — non exécuté |
| D06-S27 | Événement inconnu | Système | RM-13 | EVENEMENT_PAIEMENT | Référence inconnue | Type inconnu | Traiter | Ignoré/tracé | Aucun effet | Pas d’invention | Journal | Négatif | Conforme — non exécuté |
| D06-S28 | Événement dupliqué | Système | RM-13 | EVENEMENT_PAIEMENT, PAIEMENT, COMMANDE | E1 déjà traité : paiement, commande, conversion et notification faits | E1 reçu | Traiter | Aucun second effet | Une commande, un numéro | Idempotence métier | Comptage + historique | Concurrence | Conforme — non exécuté |
| D06-S29 | Ordre différent | Système | RM-13 | EVENEMENT_PAIEMENT | E2 avant E1 | Ordre inversé | Traiter | État final cohérent | Pas de retour arrière | Ordre ≠ vérité | Historique | Concurrence | Conforme — non exécuté |
| D06-S30 | Référence incorrecte | Système | RM-13 | PAIEMENT | Référence externe inconnue | Paiement local autre | Traiter | Refus | Aucun rattachement | Pas de rattachement par montant | Réponse + référence | Sécurité | Conforme — non exécuté |
| D06-S31 | Double clic | Client | RM-13 | PAIEMENT | Panier valide | Deux clics | Payer | Un seul engagement | Aucun doublon | Idempotence | Comptage | Concurrence | Conforme — non exécuté |
| D06-S32 | Requête répétée | Client | RM-13 | PAIEMENT | Même intention | Requête rejouée | Payer | Aucun second effet | Un paiement | Idempotence | Comptage | Concurrence | Conforme — non exécuté |
| D06-S33 | Clé répétée même opération | Système | RM-13 | PAIEMENT | Même clé, même opération | Retry | Traiter | Même résultat | Aucun doublon | Idempotence | Réponse identique | Concurrence | Conforme — non exécuté |
| D06-S34 | Clé réutilisée autre opération | Système | RM-13 | PAIEMENT | Même clé, autre panier | Nouvelle opération | Traiter | Refus | Aucun effet | Clé liée à l’opération | Réponse | Sécurité | Conforme — non exécuté |
| D06-S35 | Accès non autorisé | Client | RM-27 | PAIEMENT | Client A | Paiement de B | Consulter | Refus | Aucune donnée | Cloisonnement | Réponse | Sécurité | Conforme — non exécuté |
| D06-S36 | Journal sans données bancaires | Système | RM-26, RM-36 | JOURNAL_AUDIT | Paiement traité | PAN fictif | Journaliser | Aucune donnée carte | Journal expurgé | Pas de PAN/CVV | Journal | Sécurité | Conforme — non exécuté |
| D06-S37 | Dernière place | Client | RM-07, RM-08 | PAIEMENT, RESERVATION_CRENEAU | 14 places | Deux clients | Payer | Une seule réservation | 15 places | Pas de surréservation | Résultats | Concurrence | Conforme — non exécuté |
| D06-S38 | Dernier numéro | Client | RM-11 | NUMERO_RETRAIT | Numéro 042 seul libre | Deux clients | Payer | Une seule attribution | 042 actif | Pas de double attribution | Résultats | Concurrence | Conforme — non exécuté |
| D06-S39 | 300 occupés | Client | RM-11 | NUMERO_RETRAIT | 300 actifs | Nouveau client | Payer | Refus | Aucun 301 | Pas de dépassement | Réponse | Limite | Conforme — non exécuté |
| D06-S40 | 300→001 | Système | RM-11 | COMPTEUR_NUMERO_RETRAIT | Dernier 300, 001 libre | Cycle | Attribuer | 001 | Nouvelle attribution | Cycle continu | Réponse + compteur | Limite | Conforme — non exécuté |
| D06-S41 | Numéro incertain | Client | RM-11, RM-14 | NUMERO_RETRAIT, PAIEMENT | 042 protégé, paiement incertain | Nouveau client | Payer | 042 non réattribué | Protection maintenue | Pas de libération sur incertitude | État + attribution | Sécurité | Conforme — non exécuté |
| D06-S42 | Libération après échec | Système | RM-11, RM-14 | NUMERO_RETRAIT | Échec définitif | Ressources inutiles | Libérer | 042 libéré | Attribution historique conservée | Libération après preuve | État + historique | Nominal | Conforme — non exécuté |
| D06-S43 | Conversion sans double comptage | Système | RM-10, RM-15 | PAIEMENT, RESERVATION_CRENEAU, COMMANDE | 14 commandes + 1 réservation | Paiement confirmé | Convertir | 15 commandes | Pas de 16e occupation | Pas de double comptage | Compteur | Limite | Conforme — non exécuté |
| D06-S44 | Attribution orpheline | Système | RM-11 | NUMERO_RETRAIT | 042 protégé sans paiement | Paiement abandonné vérifié | Nettoyer | 042 libéré | Aucune commande | Pas de numéro orphelin durable | État + attribution | Reprise | Conforme — non exécuté |
| D06-S45 | Stripe indisponible | Client | RM-13 | PAIEMENT | Prestataire inaccessible | Paiement demandé | Payer | Refus/incertain | Aucune commande | Pas de paiement fictif | Réponse + état | Reprise | Conforme — non exécuté |
| D06-S46 | MariaDB indisponible | Client | RM-13 | PAIEMENT | MariaDB arrêtée | Paiement demandé | Payer | Refus sécurisé | Aucun engagement | Pas de vérité sans MariaDB | Réponse | Reprise | Conforme — non exécuté |
| D06-S47 | Redis indisponible | Client | RM-13 | PAIEMENT | Redis arrêté, MariaDB disponible | Paiement demandé | Payer | MariaDB décide | Aucun impact critique | Redis non critique | Réponse | Reprise | Conforme — non exécuté |
| D06-S48 | Webhook perdu | Système | RM-13 | EVENEMENT_PAIEMENT, PAIEMENT | Événement non reçu | Réconciliation | Vérifier | État corrigé | Commande unique | Pas de perte financière | Réconciliation | Reprise | Conforme — non exécuté |
| D06-S49 | Interruption conversion | Système | RM-13 | PAIEMENT, COMMANDE | Paiement confirmé, interruption | Reprise | Convertir | Commande unique | Aucun doublon | Idempotence | Réponse + commande | Reprise | Conforme — non exécuté |
| D06-S50 | Commande impossible/échéance | Système | RM-14, RM-23 | PAIEMENT, COMMANDE | Paiement 37,50 € confirmé, service impossible | Créneau fermé | Traiter | Payé, aucune commande, remboursement 37,50 € requis | Historique financier | Pas de commande fictive ni remboursement déclaré exécuté | Décision + paiement | Sécurité | Conforme — non exécuté |
| D06-S51 | Deux encaissements réellement distincts | Système | RM-13, RM-14, RM-23 | PAIEMENT, COMMANDE | P1 37,50 € et P2 37,50 € réellement encaissés | Même intention | Traiter | Une commande, deux paiements conservés | P2 excédentaire 37,50 € à rembourser | Pas de suppression de P2 ni seconde commande | Réconciliation + remboursement | Sécurité | Conforme — non exécuté |
## 19. Zoning

C08 récapitulatif, C09 paiement, C10 confirmation, C15 remboursement. 42 écrans conservés.

## 20. Explications pédagogiques

Checkout héberge la carte. Le serveur vérifie. Webhook ≠ redirection. Idempotence ≠ un seul mécanisme. Centimes entiers. Un paiement peut exister sans commande réalisable.

## 21. Réserves

Documentation Stripe non consultée, expiration Checkout vs 10 min, webhooks locaux, réconciliation, remboursements D07, conformité légale.

## 22. Statut

Transcription conceptuelle des D6-A01 à D6-A22, soumise au contrôle ChatGPT et chef de projet.
