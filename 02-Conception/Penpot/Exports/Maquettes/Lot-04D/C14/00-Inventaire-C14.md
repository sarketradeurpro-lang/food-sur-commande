# Inventaire C14 — Demande d'annulation

Identifiant écran : C14. Objectif : permettre au client de demander l'annulation d'une commande admissible avant son retrait, sans l'annuler directement. Acteur : client connecté.

## Identifiants Penpot et dimensions

| Support | Identifiant | Dimensions |
|---|---|---|
| Desktop | `175627fa-23ce-80a9-8009-07c9c4373e80` | 1440 × 980 |
| Mobile | `175627fa-23ce-80a9-8009-07c9c9306938` | 390 × 960 |

## Composants réutilisés

En-têtes, pieds de page, badge statut commande, champ Texte pour le motif, message de retour Information, boutons Principal et Tertiaire, textes d'information. Instances liées.

## Informations affichées

Titre « Demande d'annulation ». Commande #CMD-2026-0042, numéro 042, date 01/12/2026, créneau 12:30 – 13:00, statut « En préparation ». Champ de motif libre avec obligateur visuel. Message : la demande sera vérifiée par un employé puis décidée par l'administrateur ; le statut de la commande reste inchangé pendant l'examen. Boutons Envoyer la demande et Retour au suivi. Admissibilité : Confirmée, En préparation, En cuisson et Prête avant retrait. Non admissibles : Retirée, Annulée, Non récupérée dans ce parcours.

## Actions proposées

Saisir un motif, envoyer la demande, revenir au suivi. Aucune action d'annulation définitive, aucune fixation du montant du remboursement par le client, aucune relance concurrente visible pour une demande déjà en attente.

## États secondaires documentés

Formulaire initial, motif manquant, envoi en cours, demande enregistrée, demande déjà en attente, demande acceptée, demande refusée, commande devenue non admissible, erreur de transmission, session expirée. Message de confirmation prévu : « Votre demande d'annulation a été enregistrée. Elle sera examinée avant qu'une décision vous soit communiquée. » La formulation « Votre commande est annulée » est réservée à une annulation réellement appliquée.

## Règles métier

RM-12 commande non modifiable après paiement, RM-15 statuts, RM-18 demande d'annulation, RM-19 conditions de remboursement, RM-21 autorisations de remise et remboursement, RM-27 autorisations, RM-28 notifications. Processus en cinq étapes : transmission par le client, vérification par un employé, décision de l'administrateur, application par le système, information du client. Le remboursement dépend de l'état réel de préparation, des quantités non préparées, des conditions de revente anti-gaspillage et des obligations légales. Aucun montant définitif affiché avant validation, aucune pénalité forfaitaire inventée.

## Références B/F applicables

B3-10/F1-01 à F1-07 pour la commande et la demande. B3-02/F1-03 et B3-03/F1-03 pour les quantités préparées et non préparées. F1-02/F1-03 pour le constat par un employé habilité. F1-04 pour la preuve conservée. Références relevées dans `DATA-01-Matrice-associations.md`.

## Navigation prévue

C11 vers C14 « Demander une annulation ». C14 vers C11 « Retour au suivi ». C12 vers C15 après décision et remboursement. Prototype non construit.

## Accessibilité documentaire

Libellé de motif explicite, message d'information lisible, boutons distincts et espacés, cibles de 48 px, contraste blanc/bordeaux 9,38:1. Aucun test clavier ni lecteur d'écran.

## Exports associés

`C14/01-C14-Demande-annulation-Desktop.svg` 54602 octets `eabc8568325ecb0c684eba6bf78b878a921d028fa2fbd9e82f9c080e252c706e`. `C14/02-C14-Demande-annulation-Mobile.svg` 51485 octets `75c87a4d71d4bb6d60a38974dfc27c756311c02bd4654959fb51184734452808`.

## Réserves

Aucune liste obligatoire de motifs commerciaux inventée, aucune longueur maximale imposée. Aucune décision administrative simulée. Les noms de planches Penpot ont été normalisés avec une apostrophe droite pour correspondre exactement à la mission ; les SVG ne contiennent pas le nom de planche, leurs empreintes restent inchangées.
