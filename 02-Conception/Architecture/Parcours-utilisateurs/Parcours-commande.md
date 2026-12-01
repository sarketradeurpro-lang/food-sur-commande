# Parcours de commande classique — METIER-01 et METIER-02 · Lot 1

Document fonctionnel. Il décrit le parcours en ligne, du catalogue au retrait. Aucun développement n'est réalisé.

Périmètre : notre application gère exclusivement les commandes en ligne. Les commandes au comptoir utilisent un système indépendant, avec au moins un cuisinier dédié. Aucune caisse ni saisie comptoir n'est intégrée dans notre application (DC-05).

## Étapes

| Étape | Action | Acteur | Écran | Règles |
| --- | --- | --- | --- | --- |
| 1 | Consulter la carte, les prix TTC, ingrédients et allergènes | Visiteur ou Client | C02, C03 | RM-01, RM-02, V08 |
| 2 | Composer un menu si souhaité et consulter le panier. Vérifier les quantités et le total TTC | Visiteur ou Client | C03, C04 | RM-03, RM-04, RM-09 |
| 3 | Se connecter ou créer un compte | Visiteur | C05, C06 | RM-09, RM-25, RM-26 |
| 4 | Choisir une date puis un créneau de 30 minutes | Client | C07 | RM-05, RM-06, RM-08 |
| 5 | Voir les places restantes et, si besoin, le prochain créneau disponible | Client | C07 | RM-08 |
| 6 | Vérifier le récapitulatif ; réservation temporaire de 10 minutes avec compte à rebours | Client | C08 | RM-07 |
| 7 | Réserver le numéro 001–300. Bloquer le parcours avant l'appel au prestataire si aucun numéro n'est disponible | Serveur | C08, C09 | RM-11, V03 |
| 8 | Vérifier côté serveur les disponibilités avant paiement. Payer intégralement par carte bancaire en environnement de test | Serveur, Client | C09 | RM-04, RM-13, DC-03 |
| 9 | Vérifier le résultat du paiement auprès du prestataire. Attribuer définitivement le numéro et confirmer si la commande peut être honorée | Serveur | C09, C10 | RM-11, RM-14, V05 |
| 10 | Recevoir la confirmation avec numéro, date, heure et identification interne | Client | C10 | RM-11, RM-15 |
| 11 | Suivre la commande : Confirmée, En préparation, [En cuisson], Prête | Client | C11 | RM-15, RM-16 |
| 12 | Recevoir un email quand la commande est prête ; retirer dès que possible | Client | C11, E04 | RM-16, RM-28 |
| 13 | Vérifier numéro et nom, valider le retrait, enregistrer l'heure réelle, libérer le numéro | Employé | E04, E08 | RM-17 |
| 14 | Consulter l'historique si nécessaire | Client | C12 | RM-15, RM-24 |

Le panier est conservé pendant la connexion et dans le navigateur 24 heures maximum. Le simple ajout au panier ne réserve ni produit ni créneau (RM-09).

## Branches prévues

### Créneau complet

Le créneau reste visible mais n'est pas sélectionnable. Le système propose le prochain créneau disponible. S'il est lui aussi complet ou fermé, la recherche continue par pas de 30 minutes dans les horaires ouverts. Aucune liste d'attente n'est créée (RM-08). Le contrôle final est fait côté serveur (V04).

### Paiement refusé ou abandonné

Aucune confirmation définitive ni numéro public sans paiement vérifié. Après un échec vérifié, une nouvelle tentative est possible pendant la réservation encore valable. Après expiration ou abandon et vérification de l'absence d'encaissement, le créneau et le numéro sont libérés. Le panier est conservé (RM-07, RM-11, RM-14).

### Paiement incertain

Le serveur vérifie le résultat auprès du prestataire. Il conserve le créneau et le numéro pendant cette vérification, même si les 10 minutes sont écoulées. Les confirmations répétées ne créent ni seconde commande ni second paiement. Si la confirmation est tardive, vérifier l'encaissement, le créneau, le numéro et la possibilité d'honorer la commande. Si elle ne peut pas être honorée après encaissement vérifié, traiter un remboursement intégral (RM-07, RM-11, RM-14, RM-23, V05).

### Aucun numéro disponible

Si les 300 numéros sont actifs ou réservés, la nouvelle commande est bloquée avant paiement (RM-11, V03). Le cycle est continu : après 001 à 300, la numérotation reprend à 001 sans réinitialisation quotidienne (DC-04).

### Produit devenu indisponible

Le produit reste visible mais n'est plus commandable. Un contrôle est effectué avant paiement. Si le produit a été ajouté plus tôt au panier, le paiement est bloqué (RM-04).

### Demande d'annulation

Le client peut demander l'annulation avant le retrait, avec un motif. L'employé vérifie la situation. L'administrateur décide et motive son refus. La demande en attente ou refusée conserve la place et le statut opérationnel. Une annulation acceptée avant préparation libère la place seulement si le créneau reste réservable. La place reste comptée après le début de la préparation. Un créneau passé ou fermé ne rouvre pas automatiquement. Le sort du numéro suit RM-11 et le remboursement suit RM-19, RM-23 et RM-24 (RM-18, V01, V04).

### Commande non récupérée

Le statut Prête est maintenu tant que la conservation est acceptable. L'employé peut contacter le client, puis signale Non récupérée. Une revente est possible si les conditions sanitaires le permettent. Clôture et libération du numéro suivent (RM-33).

## Capacité

Une commande occupe une place dans le créneau. Elle peut contenir jusqu'à 15 repas principaux. Les accompagnements, boissons et desserts supplémentaires ne comptent pas comme repas principaux. Un créneau accepte 15 commandes, soit 225 repas principaux théoriques. Aucune autre limite globale n'est retenue ; la capacité réelle doit être évaluée avant exploitation commerciale (RM-10, DC-07).

## Risques contrôlés

- Deux commandes simultanées sur la dernière place (V04).
- Deux confirmations de paiement pour la même commande (V05).
- Double attribution du même numéro (V03).
- Double validation de retrait (RM-17).
- Accès d'un client à une commande étrangère (RM-27, V07).

## Liens utiles

- [Parcours anti-gaspillage](Parcours-anti-gaspillage.md)
- [Diagramme des statuts](../Diagrammes/Diagramme-statuts.md)
- [Diagramme KDS et espace client](../Diagrammes/Diagramme-KDS-espace-client.md)
- [Critères de validation](../../../04-Tests-et-Validation/Tests-fonctionnels/Criteres-validation-RM.md)
