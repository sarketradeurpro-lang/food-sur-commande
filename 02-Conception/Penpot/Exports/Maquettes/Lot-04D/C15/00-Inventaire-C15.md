# Inventaire C15 — Suivi du remboursement

Identifiant écran : C15. Objectif : permettre au client de comprendre l'état de son remboursement, les montants réellement confirmés et les étapes restantes. Acteur : client connecté.

## Identifiants Penpot et dimensions

| Support | Identifiant | Dimensions |
|---|---|---|
| Desktop | `175627fa-23ce-80a9-8009-07c9ce434671` | 1440 × 1110 |
| Mobile | `175627fa-23ce-80a9-8009-07c9d41bf585` | 390 × 1070 |

## Composants réutilisés

En-têtes, pieds de page, badge statut remboursement, cartes blanches, historique des décisions, bouton Tertiaire, textes financiers. Instances liées.

## Informations affichées

Titre « Suivi du remboursement ». Commande #CMD-2026-0035, annulation acceptée, motif une erreur de créneau. Statut « Remboursée intégralement ». Montant payé 37,50 € TTC et montant remboursé confirmé 37,50 €. Note : aucune déduction de frais de paiement, aucun délai bancaire garanti. Historique des décisions. Exemple métier distinct, clairement séparé de la commande principale : 30,00 € payés pour trois burgers à 10,00 €, 10,00 € remboursés pour la partie non préparée, puis 8,00 € complémentaires après revente et retrait effectifs, soit 18,00 € confirmés.

## Actions proposées

Consulter l'historique des commandes. Aucun bouton de remboursement automatique, aucune demande de nouvelle carte, cryptogramme, coordonnées bancaires ou mot de passe bancaire.

## États secondaires documentés

Sept statuts de remboursement repris des documents métier : En attente de revente, En attente de validation, Remboursement en cours, Remboursée intégralement, Remboursée partiellement, Non remboursable, Échec du remboursement. Également documentés : complément éventuel, erreur de consultation, session expirée. Un remboursement engagé n'est pas présenté comme confirmé. Le montant restant non remboursé n'est pas présenté comme une somme due. Une offre publiée ne garantit pas la revente. Un échec technique ne supprime pas le droit au remboursement.

## Règles métier

RM-13 paiement en ligne, RM-14 échec et incertitude, RM-19 conditions de remboursement, RM-20 revente anti-gaspillage, RM-21 autorisations, RM-23 processus de remboursement, RM-24 statuts de remboursement, RM-28 notifications et emails, RM-35 sécurité alimentaire. Remboursement effectué selon le processus lié au moyen de paiement d'origine. Aucune opération Stripe de zéro euro simulée.

## Références B/F applicables

F3-08/F3-11 pour l'ouverture d'un dossier à partir d'un paiement réel. F3-11 pour un paiement sans commande réalisable. F3-14 pour l'historique du dossier et la cohérence de son état. B4-06/F3-05 pour le plafond et la remise. Références relevées dans `DATA-01-Matrice-associations.md`. Les libellés exacts des sept statuts sont vérifiés dans les documents métier validés.

## Navigation prévue

C12 vers C15 « Suivre le remboursement ». C11 vers C15 si applicable. C15 vers C12 « Historique des commandes ». Prototype non construit.

## Accessibilité documentaire

Montants libellés, statut porté par le texte du badge et sa couleur, contraste vert sur fond clair 6,49:1 et gris sur blanc 5,74:1, cibles de 48 px. Aucun test clavier ni lecteur d'écran.

## Exports associés

`C15/01-C15-Suivi-remboursement-Desktop.svg` 46582 octets `093c8b5f6423460edca2bf49c53433540767b9971f93e8df175a9ae76d5170f7`. `C15/02-C15-Suivi-remboursement-Mobile.svg` 48003 octets `cac9b83b822fd94ec6bec48b44cb4271a088c61aecafdfe19269e3212ce6b8a6`.

## Réserves

Correction ciblée effectuée en mobile : décalage de la note financière de 70 px et du montant payé de 10 px après inspection de l'aperçu. Régularisation validée : espace manquant corrigé devant « Motif » en desktop et mobile. Le montant 37,50 € payé et remboursé est conservé et correspond désormais à `#CMD-2026-0035` dans C12. Aucune opération financière réelle, aucun délai bancaire garanti, aucune revente simulée.
