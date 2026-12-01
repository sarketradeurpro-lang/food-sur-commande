# Inventaire C12 — Historique des commandes

Identifiant écran : C12. Objectif : permettre au client de retrouver ses propres commandes et de consulter leur état. Acteur : client connecté.

## Identifiants Penpot et dimensions

| Support | Identifiant | Dimensions |
|---|---|---|
| Desktop | `175627fa-23ce-80a9-8009-07c9aecfaec0` | 1440 × 900 |
| Mobile | `175627fa-23ce-80a9-8009-07c9b43d6c58` | 390 × 1030 |

## Composants réutilisés

En-têtes, pieds de page, cartes blanches, badges de statut commande, textes. Desktop en cartes lisibles, mobile en cartes verticales sans défilement horizontal. Instances liées.

## Informations affichées

Titre « Historique des commandes ». Quatre commandes fictives distinctes : #CMD-2026-0042 du 01/12 à 12:30, 37,50 €, En préparation ; #CMD-2026-0038 du 28/11 à 19:00, 18,00 €, Retirée ; #CMD-2026-0035 du 26/11 à 12:00, 37,50 €, Annulée avec remboursement ; #CMD-2026-0030 du 24/11 à 13:00, 12,50 €, Non récupérée. Note visible : les prix affichés sont ceux payés lors de la commande, pas les prix actuels du catalogue.

## Actions proposées

Consulter le suivi d'une commande (C11). Suivre un remboursement (C15) pour la commande concernée. Aucun téléchargement de facture, aucun programme de fidélité, aucune recommande automatique.

## États secondaires documentés

Historique vide, chargement, erreur, session expirée, accès au suivi, accès au suivi d'un remboursement. Documentés sans planches supplémentaires.

## Règles métier

RM-02 informations historiques des articles, RM-11 numéros de retrait non utilisés comme identifiant historique, RM-15 statuts, RM-18 annulation, RM-24 remboursement, RM-27 autorisations, RM-31 gestion des clients, RM-36 protection des données. Le prix acheté est conservé, jamais remplacé par le prix courant. Le client ne voit que ses propres commandes. Aucune donnée bancaire complète ni journal technique affiché.

## Références B/F applicables

B3-10/F1-01 à F1-07 pour la commande et son historique. B11 pour la distinction prix courant et prix acheté, relevé dans `DATA-01-Domaine-02-Catalogue-et-menus.md`. F6-13 pour la correspondance de zoning. Références vérifiées, aucune approximation attribuée.

## Navigation prévue

C11 vers C12. C12 vers C11 « Consulter le suivi ». C12 vers C15 « Suivre le remboursement ». Prototype non construit.

## Accessibilité documentaire

Cartes avec libellés textuels, statut porté par le texte du badge et sa couleur, hiérarchie titre/référence/montant, cibles adaptées au mobile, contraste gris sur blanc 5,74:1. Aucun test clavier ni lecteur d'écran.

## Exports associés

`C12/01-C12-Historique-des-commandes-Desktop.svg` 59334 octets `7a9255bbdf75895755d71f07c3d3b08b78c6d85d51823f1bd2f68df233f2e558`. `C12/02-C12-Historique-des-commandes-Mobile.svg` 56866 octets `0e1c9aa0124cbae139c81a1a6592b4f93c053b1f7da43e1888eaa592b8e08196`.

## Réserves

Données fictives cohérentes entre elles après régularisation. Le montant de `#CMD-2026-0035` a été aligné sur C15 à 37,50 €. Aucune vérification applicative de la confidentialité. Aucune conservation réelle de prix historique démontrée : seule l'intention visuelle est documentée. Aucun détail d'articles ou de quantités n'est affiché pour `#CMD-2026-0035` dans C12 ; la cohérence est vérifiée sur la référence, la date, le statut et le montant.
