# Parcours anti-gaspillage — METIER-01 et METIER-02 · Lot 1

Document fonctionnel. Il décrit la revente des repas annulés ou non récupérés. Aucun développement n'est réalisé.

Ce parcours est distinct du parcours classique. Les deux paniers ne peuvent pas être mélangés et un repas anti-gaspillage déjà préparé ne peut pas être personnalisé (RM-34).

## Étapes

| Étape | Action | Acteur | Écran | Règles |
| --- | --- | --- | --- | --- |
| 1 | Identifier un repas annulé ou non récupéré, encore conforme | Employé | E06, E04, E07 | RM-18, RM-20, RM-33 |
| 2 | Contrôler le repas ; sans contrôle humain, aucune publication | Employé | E10 | RM-35, DC-10 |
| 3 | Définir l'heure limite de retrait selon les conditions sanitaires | Employé | E10 | RM-22, RM-35 |
| 4 | Choisir une remise dans la limite du plafond défini par l'administrateur | Employé ou Administrateur | E10, A16, A18 | RM-21, DC-06 |
| 5 | Publier, modifier ou retirer l'offre dans le plafond. Le client voit la quantité, le prix et l'heure limite | Employé ou Administrateur | C17, C18, E10 | RM-20, RM-21 |
| 6 | Réserver le repas et le créneau sans dépasser l'heure limite. Réserver un numéro 001–300 avant paiement | Client, Serveur | C17, C18 | RM-07, RM-11, RM-22, V06 |
| 7 | Payer en ligne par carte en environnement de test. Bloquer l'appel au prestataire si aucun numéro n'est disponible | Client, Serveur | C09, C18 | RM-11, RM-13, DC-03 |
| 8 | Vérifier le paiement auprès du prestataire et s'assurer que le repas peut être fourni et retiré dans le délai | Serveur | C10 | RM-14, RM-22, RM-35, V05, V06 |
| 9 | Attribuer définitivement le numéro réservé et passer directement la commande à Prête après paiement vérifié si le repas peut être remis | Serveur | C10, E08 | RM-11, RM-14, RM-22 |
| 10 | Comptabiliser la commande dans le créneau de 30 minutes | Serveur | E03, E08 | RM-10, RM-22 |
| 11 | Retirer le jour même, dès que la commande est Prête | Client, Employé | C18, E08 | RM-17, RM-22 |
| 12 | Retirer automatiquement l'offre expirée ou épuisée | Serveur | C17, E07, E10 | RM-20, RM-35 |
| 13 | Calculer le remboursement éventuel du premier client. L'administrateur valide et le prestataire exécute sur le moyen de paiement initial | Système, Administrateur, Prestataire | A16, A17 | RM-19, RM-20, RM-23 |

Il n'y a pas de délai minimum de 30 minutes pour ce parcours : le repas existe déjà (RM-22). La réservation temporaire reste courte et ne doit jamais se terminer après l'heure limite (V06).

## Règles particulières

- **Panier distinct** : aucun produit du catalogue classique ne peut être ajouté à une commande anti-gaspillage, et inversement (RM-34).
- **Aucune personnalisation** : le repas est déjà préparé, il n'y a pas de choix d'ingrédients (RM-34).
- **Plafond de remise** : aucun pourcentage définitif n'est imposé. L'administrateur configure le plafond. L'employé applique la remise dans cette limite. L'auteur et l'historique sont conservés (RM-21, DC-06).
- **Contrôle sanitaire humain** : le restaurant reste responsable. En cas de problème sanitaire, retirer l'offre en priorité. Une vérification bancaire ne prolonge ni l'heure limite de retrait ni la durée de conservation alimentaire (RM-35, DC-10).
- **Remboursement du premier client** : calculé selon les recettes de revente, sous réserve juridique. Aucune conformité déclarée (RM-20, DC-11).
- **Repas non fourni** : remboursement intégral si le repas payé ne peut plus être fourni de façon sûre (RM-35).

## Prix lors d'une modification de l'offre

| Situation | Prix à appliquer |
| --- | --- |
| Consultation de l'offre | Afficher le nouveau prix. |
| Panier sans réservation | Informer le client puis appliquer le nouveau prix. |
| Réservation temporaire active | Conserver le prix réservé. |
| Paiement en cours | Conserver le prix initialement accepté. |
| Paiement incertain | Protéger le montant initial pendant la vérification. |
| Commande payée | Conserver le prix définitif sans modification. |

La modification d'une offre ne rend pas disponible un repas déjà réservé ou vendu. La publication, la modification et le retrait par l'employé restent dans la limite de ses droits. L'administrateur seul configure le plafond (RM-20, RM-21).

## Branches prévues

### Dernier repas disponible

Deux clients peuvent tenter de réserver le même repas. Un repas déjà réservé ou vendu ne peut pas être remis en vente simultanément. La remise en vente après abandon n'est possible qu'après vérification de l'absence d'encaissement et si le repas reste disponible, conforme et dans le délai (RM-07, RM-20, RM-35, V06).

### Offre expirée

La réservation proposée au client ne dépasse pas l'heure limite. L'offre est retirée automatiquement à cette heure et peut être retirée manuellement. En cas de problème sanitaire, son retrait est prioritaire, y compris pendant une vérification bancaire (RM-20, RM-22, RM-35).

### Paiement échoué ou incertain

Tant que le paiement reste incertain, le serveur maintient le créneau, le numéro et le montant initial pendant la vérification, sans remettre le repas en vente ni prolonger la durée de conservation. Aucun numéro public, aucune confirmation et aucun paiement supplémentaire pendant l'incertitude. Si la commande payée ne peut pas être honorée, traiter un remboursement intégral selon RM-23 (RM-07, RM-11, RM-14, RM-21, RM-35, V05).

### Revente partielle

Le calcul suit l'exemple pédagogique V02 : produit non préparé remboursé intégralement, produit revendu remboursé selon la recette de revente, produit préparé non revendu non remboursé. Les recettes conservées ne sont pas présentées comme un bénéfice. Toute retenue reste conditionnée à sa légalité (DC-11).

### Restaurant responsable

Remboursement intégral, y compris si la préparation avait commencé (RM-19, V02).

## Risques contrôlés

| Risque | Vérification associée |
| --- | --- |
| Double réservation du dernier repas | V06 |
| Réservation au-delà de l'heure limite | V06, RM-22 |
| Remise au-dessus du plafond | RM-21, V06 |
| Offre expirée toujours visible | RM-20, RM-35 |
| Double paiement ou double remboursement | V05, V08 |
| Mélange des deux paniers | RM-34 |

## Liens utiles

- [Parcours de commande classique](Parcours-commande.md)
- [Diagramme des statuts](../Diagrammes/Diagramme-statuts.md)
- [Matrice des permissions](../Diagrammes/Matrice-permissions.md)
- [Correspondance zoning V2](../../Zoning/Zoning_v2_correspondance.md)
