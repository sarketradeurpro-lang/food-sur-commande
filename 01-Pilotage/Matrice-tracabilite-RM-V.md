# Matrice de traçabilité RM ↔ V — METIER-01 et METIER-02 · Lot 1

Document de pilotage. 29 novembre 2026.

Cette matrice répond à une question simple : « pour chaque règle, où est-ce qu'on peut voir qu'elle est prise en compte et comment pourrons-nous la vérifier ? ».

Elle ne prouve pas qu'un test a été exécuté. Tous les scénarios listés ici sont **prévus**. Le détail des jeux d'essai se trouve dans [Criteres-validation-RM.md](../04-Tests-et-Validation/Tests-fonctionnels/Criteres-validation-RM.md).

Les écrans Cxx, Exx et Axx renvoient au zoning d'origine. Les identifiants C17 à A20 sont des écrans fonctionnels à ajouter, décrits dans [Zoning_v2_correspondance.md](../02-Conception/Zoning/Zoning_v2_correspondance.md). Les variantes mobile, tablette et ordinateur ne sont pas comptées comme des écrans supplémentaires.

## Matrice par règle

| RM | Sujet court | V associées | Écrans | Scénarios prévus | Statut |
| --- | --- | --- | --- | --- | --- |
| RM-01 | Six catégories, pas de sous-catégorie | V08 | C02, A04, A05 | T-RM-01-1 à T-RM-01-2 | Validée ; test non exécuté |
| RM-02 | Fiche produit et désactivation | V08 | C02, C03, A03, A04 | T-RM-02-1 à T-RM-02-3 | Validée ; test non exécuté |
| RM-03 | Menu personnalisable | V08 | C02 carte, C03 composition, C04 récapitulatif, A03 liste, A04 configuration | T-RM-03-1 à T-RM-03-3 | Validée ; test non exécuté |
| RM-04 | Disponibilité manuelle et contrôle avant paiement | V05 | C02, C03, C04, C09, E09, A03 | T-RM-04-1 à T-RM-04-3 | Validée ; test non exécuté |
| RM-05 | Horaires, périodes, créneaux 30 min, 15 commandes | V04 | C07, E03, A08, A09 | T-RM-05-1 à T-RM-05-3 | Validée ; test non exécuté |
| RM-06 | 7 jours, délai 30 min, fermetures | V04 | C07, A08, A09 | T-RM-06-1 à T-RM-06-3 | Validée ; test non exécuté |
| RM-07 | Créneau et numéro conservés pendant la vérification | V03, V04, V05, V06 | C08, C09, C10, E03 | T-RM-07-1 à T-RM-07-4 | Validée ; test non exécuté |
| RM-08 | Places restantes et créneau complet | V04 | C07, C08, E03 | T-RM-08-1 à T-RM-08-3 | Validée ; test non exécuté |
| RM-09 | Panier visiteur et conservation 24 h | V08 | C02, C04, C05, C06, C07, C17 | T-RM-09-1 à T-RM-09-4 | Validée ; test non exécuté |
| RM-10 | 15 repas / 15 commandes / 225 théoriques | V04 | C04, C07, C08, E03, A08 | T-RM-10-1 à T-RM-10-3 | Validée ; test non exécuté |
| RM-11 | Cycle 001–300, réservation avant paiement et aucun doublon | V03, V04, V05 | C10, C11, E02, E03, E04, A06, A07 | T-RM-11-1 à T-RM-11-4 | Validée ; test non exécuté |
| RM-12 | Pas de modification directe après paiement | V01 | C11, C14, E04, A07, A14, A15 | T-RM-12-1 à T-RM-12-3 | Validée ; test non exécuté |
| RM-13 | Paiement carte en ligne, prestataire externe, test | V05, V08 | C09, C10, A17 | T-RM-13-1 à T-RM-13-3 | Validée ; test non exécuté |
| RM-14 | Six statuts, résultat bancaire vérifié et confirmation unique | V03, V04, V05, V06 | C09, C10, C15, A17 | T-RM-14-1 à T-RM-14-7 | Validée ; test non exécuté |
| RM-15 | Sept statuts de commande, horodatage | V01 | C11, C12, C15, E04, E08, A06, A07, A17 | T-RM-15-1 à T-RM-15-3 | Validée ; test non exécuté |
| RM-16 | KDS, cinq étapes, synchronisation client | V07 | E02, E03, E04, E08, C11 | T-RM-16-1 à T-RM-16-4 | Validée ; test non exécuté |
| RM-17 | Retrait et libération du numéro | V03, V07 | C10, C11, E04, E08, A07 | T-RM-17-1 à T-RM-17-3 | Validée ; test non exécuté |
| RM-18 | Demande d'annulation et capacité selon la préparation | V01, V04 | C14, C11, E04, E06, A14, A15 | T-RM-18-1 à T-RM-18-6 | Validée ; test non exécuté |
| RM-19 | Remboursement intégral ou partiel | V02 | C14, C15, A15, A16, A17 | T-RM-19-1 à T-RM-19-3 | Validée ; test non exécuté |
| RM-20 | Revente anti-gaspillage | V02, V06 | C01, C17, C18, E07, E10, A16 | T-RM-20-1 à T-RM-20-4 | Validée ; test non exécuté |
| RM-21 | Plafond administrateur et prix selon l'étape du parcours | V05, V06, V07 | C18, E10, A16, A18 | T-RM-21-1 à T-RM-21-10 | Validée ; test non exécuté |
| RM-22 | Retrait anti-gaspillage et passage serveur à Prête | V01, V03, V04, V05, V06 | C17, C18, C10, E07, E08, E10 | T-RM-22-1 à T-RM-22-3 | Validée ; test non exécuté |
| RM-23 | Calcul système, validation admin, exécution prestataire | V01, V02, V05, V07 | C15, A15, A17 | T-RM-23-1 à T-RM-23-4 | Validée ; test non exécuté |
| RM-24 | Sept statuts de remboursement et frais | V01, V02, V08 | C12, C15, A17, A19 | T-RM-24-1 à T-RM-24-5 | Validée ; test non exécuté |
| RM-25 | Inscription minimale et email vérifié | V08 | C05, C06, C16, A12, A13 | T-RM-25-1 à T-RM-25-3 | Validée ; test non exécuté |
| RM-26 | Sécurité des comptes et 2FA admin | V07 | C05, C06, C13, C16, E01, A01 | T-RM-26-1 à T-RM-26-5 | Validée ; test non exécuté |
| RM-27 | Trois rôles et contrôle serveur | V07 | Tous ; détail dans la matrice des permissions | T-RM-27-1 à T-RM-27-4 | Validée ; test non exécuté |
| RM-28 | Notifications internes et emails | V07 | C10, C11, C15, E04, A17 | T-RM-28-1 à T-RM-28-5 | Validée ; test non exécuté |
| RM-29 | Tableau de bord administrateur | V08 | A02, A20 | T-RM-29-1 à T-RM-29-3 | Validée ; test non exécuté |
| RM-30 | Gestion des employés | V07 | A10, A11 | T-RM-30-1 à T-RM-30-3 | Validée ; test non exécuté |
| RM-31 | Données personnelles et traitement des demandes RGPD | V07, V08 | C13, C19, A12, A13, A19 | T-RM-31-1 à T-RM-31-4 | Validée ; test non exécuté |
| RM-32 | Modification des horaires | V04, V08 | C07, E03, A08, A09, A17 | T-RM-32-1 à T-RM-32-3 | Validée ; test non exécuté |
| RM-33 | Commandes non récupérées | V01 | C11, E04, E08, E10, A07 | T-RM-33-1 à T-RM-33-3 | Validée ; test non exécuté |
| RM-34 | Séparation des deux paniers | V06 | C04, C17, C18, E10 | T-RM-34-1 à T-RM-34-3 | Validée ; test non exécuté |
| RM-35 | Retrait sanitaire et aucune prolongation de conservation | V06, V08 | C18, E07, E10, A16, A17 | T-RM-35-1 à T-RM-35-4 | Validée ; test non exécuté |
| RM-36 | Protection des données et preuves expurgées | V07, V08 | C05, C13, C19, A12, A13, A19 | T-RM-36-1 à T-RM-36-4 | Validée ; test non exécuté |

## Matrice par vérification

| V | Nom | Règles couvertes | Point critique |
| --- | --- | --- | --- |
| V01 | Cycle de vie | RM-12, RM-15, RM-18, RM-22, RM-23, RM-24, RM-33 | Statuts de commande, paiement et remboursement séparés. Demande d'annulation sans effet automatique. Anti-gaspillage directement Prête après paiement vérifié si le repas peut être remis. |
| V02 | Remboursements partiels | RM-19, RM-20, RM-23, RM-24 | Remboursement intégral selon RM-19. Montants partiels selon les repas non préparés et la revente. Exemple 30 / 10 / 8 / 0 = 18. Les recettes conservées ne sont pas un bénéfice. Restrictions réservées. |
| V03 | Numérotation | RM-07, RM-11, RM-14, RM-17, RM-22 | Cycle 001–300 continu, numéro réservé avant paiement, aucun doublon actif ou réservé. Blocage avant prestataire si aucun numéro libre. Numéro maintenu pendant la vérification bancaire. |
| V04 | Réservations simultanées | RM-05, RM-06, RM-07, RM-08, RM-10, RM-11, RM-14, RM-18, RM-22, RM-32 | Une seule attribution de la dernière place. Créneau conservé pendant le paiement incertain ou une demande d'annulation en attente ou refusée. Annulation acceptée avant préparation : place libérée seulement si le créneau reste réservable. Après début de préparation, place conservée. |
| V05 | Paiements | RM-04, RM-07, RM-11, RM-13, RM-14, RM-21, RM-22, RM-23 | Vérification serveur auprès du prestataire. Protection contre les paiements et remboursements en double. Confirmation tardive contrôlée. Vérification après échec du remboursement avant toute relance. |
| V06 | Anti-gaspillage | RM-07, RM-14, RM-20, RM-21, RM-22, RM-34, RM-35 | Aucune réservation ou vente simultanée du même repas. Plafond de remise et prix selon les six situations. Heure limite, retrait sanitaire prioritaire et aucune prolongation de conservation pendant la vérification bancaire. |
| V07 | Permissions et KDS | RM-16, RM-17, RM-21, RM-23, RM-26, RM-27, RM-28, RM-30, RM-31, RM-36 | Droits vérifiés côté serveur et opérations sensibles tracées. Rôle Employé unique, KDS réservé aux commandes en ligne et suivi client automatique. Accès aux données selon le rôle. |
| V08 | Conformité et zoning | RM-01, RM-02, RM-03, RM-09, RM-13, RM-24, RM-25, RM-29, RM-31, RM-32, RM-35, RM-36 | 42 écrans visés (18 client, 7 employé, 17 admin), sans nouvel écran dans ce lot. WCAG 2.2 AA visé, prix TTC, ingrédients et allergènes, preuves fictives et expurgées. Réserves juridiques, sanitaires et de protection des données conservées. |

## Couverture

- 36 règles RM sont présentes une fois dans la matrice.
- 8 vérifications V sont présentes et chacune couvre au moins une règle.
- 11 décisions complémentaires DC-01 à DC-11 sont intégrées dans [Regles-metier.md](Regles-metier.md) et répercutées dans les documents concernés.
- Chaque règle possède au moins un scénario prévu dans [Criteres-validation-RM.md](../04-Tests-et-Validation/Tests-fonctionnels/Criteres-validation-RM.md).
- Aucun scénario applicatif n'a été exécuté pendant METIER-01 ou METIER-02 Lot 1. Les scénarios et leurs preuves restent à vérifier.

## Liens utiles

- [Règles métier](Regles-metier.md)
- [Critères de validation](../04-Tests-et-Validation/Tests-fonctionnels/Criteres-validation-RM.md)
- [Matrice des permissions](../02-Conception/Architecture/Diagrammes/Matrice-permissions.md)
- [Journal des décisions](Journal-des-decisions.md)
