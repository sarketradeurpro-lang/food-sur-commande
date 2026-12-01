# Inventaire C11 — Suivi de commande

Identifiant écran : C11. Objectif : permettre au client connecté de consulter l'état réel de sa commande et les informations nécessaires au retrait. Acteur : client connecté.

## Identifiants Penpot et dimensions

| Support | Identifiant | Dimensions |
|---|---|---|
| Desktop | `175627fa-23ce-80a9-8009-07c9a5829e42` | 1440 × 910 |
| Mobile | `175627fa-23ce-80a9-8009-07c9aa219c2b` | 390 × 870 |

## Composants réutilisés

En-tête desktop et mobile, pied de page, badge statut commande, numéro public de retrait, indicateur de progression, boutons Tertiaire et Secondaire, textes de titre et d'information. Instances liées, aucun détachement.

## Informations affichées

Titre « Suivi de commande ». Référence permanente fictive #CMD-2026-0042. Numéro de retrait 042. Date 01/12/2026 et créneau 12:30 – 13:00. Statut « En préparation ». Progression en cinq étapes : Confirmée (terminée), En préparation (actuelle), En cuisson (à venir), Prête (à venir), Retirée (à venir). Récapitulatif Burger classique × 2 et Sandwich poulet × 1, total payé 37,50 € TTC. Instruction : présenter le numéro 042 et son nom au comptoir ; le retrait est validé par un employé.

## Actions proposées

Consulter mes commandes (C12). Demander une annulation (C14), action visible car la commande est admissible. Aucune action de validation du retrait, réservée à un employé.

## États secondaires documentés

Chargement, erreur de consultation, session expirée, commande inaccessible, commande prête, commande retirée, commande annulée, commande non récupérée, demande d'annulation en attente. Représentables par les variantes existantes ; aucune planche supplémentaire créée.

## Règles métier

RM-11 numéros de retrait, RM-12 commande non modifiable après paiement, RM-15 statuts de commande, RM-16 suivi de production, RM-17 retrait, RM-18 demande d'annulation, RM-27 autorisations, RM-28 notifications. Sept statuts de commande uniquement. Les états Annulée et Non récupérée ne sont pas des étapes du parcours normal. L'étape En cuisson est facultative.

## Références B/F applicables

B3-10/F1-01 à F1-07 pour la commande, son historique de statuts et la demande d'annulation. B2-03/F1-06 pour le numéro de retrait. F4-02/F4-05/F4-10 pour les notifications internes. F6-13 pour la correspondance de zoning. Ces références sont relevées dans `DATA-01-Matrice-associations.md` et `DATA-01-Domaine-08-Notifications-audit-et-RGPD.md`.

## Navigation prévue

C10 vers C11 « Suivre ma commande ». C11 vers C12 « Mes commandes ». C11 vers C14 « Demander une annulation ». C11 vers C15 si un remboursement existe. Intentions documentées, prototype non construit.

## Accessibilité documentaire

Titres et libellés explicites, statut porté à la fois par un badge textuel et une couleur, cibles de 48 px, contrastes anthracite/crème 14,23:1 et anthracite/champagne 7,62:1, indications de focus prévues dans les composants. Aucun test clavier ni lecteur d'écran réalisé.

## Exports associés

`C11/01-C11-Suivi-de-commande-Desktop.svg` 71901 octets `d206c6a6c5bac6769ae60cc8a3ae9d0967fd8c1c632ad01e30b9c5e20a610a55`. `C11/02-C11-Suivi-de-commande-Mobile.svg` 73745 octets `685cb19b72303c564faa1e3231a97d5c305d8fef395eb7f0ccca5ed6873c4cdd`.

## Réserves

Aucune actualisation automatique simulée, aucun faux indicateur de temps réel, aucune heure de fin de préparation promise. Données fictives. Correction ciblée effectuée : progression décalée de 40 px après inspection de l'aperçu pour éviter un recouvrement.
