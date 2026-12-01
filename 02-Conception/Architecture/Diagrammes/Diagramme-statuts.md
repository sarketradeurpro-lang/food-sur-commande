# Diagramme fonctionnel des statuts — METIER-01 et METIER-02 · Lot 1

Document fonctionnel. Les statuts sont décrits en texte : aucun schéma graphique n'est produit pendant cette mission.

Trois cycles sont **distincts** (RM-15, V01) :

1. le statut de **commande** suit la préparation et le retrait ;
2. le statut de **paiement** suit l'opération bancaire externe ;
3. le statut de **remboursement** suit le montant rendu au client.

Ils ne se remplacent pas. Une commande peut être Annulée alors que le paiement est Payé et que le remboursement est en cours.

Chaque changement de statut est horodaté côté serveur. L'heure affichée au client est la même que celle enregistrée pour le personnel.

## 1. Statut de commande

```text
Confirmée ──> En préparation ──> En cuisson ──> Prête ──> Retirée
                    └───────────────> Prête si la cuisson est inutile
Prête ──> Non récupérée selon RM-33
Avant retrait : annulation uniquement après décision administrative selon RM-18.
```

- Le serveur confirme la commande après vérification du paiement. L'employé fait avancer la préparation et valide le retrait après contrôle du numéro et du nom. Il enregistre l'heure réelle. Le numéro est libéré après retrait ou clôture définitive (RM-11, RM-16, RM-17).
- À Prête, un email est envoyé et le retrait est possible immédiatement. L'employé signale une commande non récupérée après la période de conservation acceptable. La revente éventuelle suit le contrôle sanitaire (RM-33, RM-35).
- Une demande d'annulation en attente ou refusée conserve la place et le statut opérationnel. Une annulation acceptée avant préparation libère la place si le créneau reste réservable. Après début de préparation, la place reste comptée. Aucun créneau passé ou fermé ne rouvre automatiquement (RM-18).
- Pour une commande anti-gaspillage, le serveur passe directement à Prête après paiement vérifié si le repas peut être remis (RM-22).
- Transitions interdites : Retirée vers Prête, Annulée vers Prête et Non récupérée vers Retirée. RM-12 interdit la modification directe du contenu d'une commande payée. Les transitions KDS autorisées et la décision d'annulation suivent leurs propres règles.

## 2. Statut de paiement

| Statut | Sens et effet |
| --- | --- |
| En attente | Paiement non lancé. Le créneau et le numéro doivent être réservés avant l'appel au prestataire. |
| Paiement en cours | L'opération est engagée. Le prix initialement accepté est conservé. |
| Payé | Encaissement vérifié côté serveur. La commande peut être confirmée et le numéro attribué définitivement si la commande peut être honorée. |
| Échoué | Échec vérifié. Une nouvelle tentative est possible pendant la réservation encore valable. |
| Abandonné | Paiement abandonné. Si une opération a été engagée, vérifier l'absence d'encaissement avant toute libération. Si le résultat reste incertain, maintenir les protections du statut Incertain. |
| Incertain | Le résultat est en vérification auprès du prestataire. Le créneau et le numéro restent réservés et le montant initial de l'offre reste protégé, même à l'expiration du compte à rebours. |

Le retour du navigateur ne suffit jamais à confirmer. Une vérification peut établir un paiement réussi ou un échec. Tant qu'elle ne tranche pas, la commande ne peut pas être confirmée et une nouvelle opération ne doit pas être lancée en double. Si la confirmation est tardive, vérifier capacité, numéro et possibilité d'honorer la commande. Si l'encaissement est vérifié mais la commande impossible à honorer, traiter un remboursement intégral selon RM-23.

La vérification bancaire ne prolonge ni l'heure limite de retrait ni la conservation d'un repas anti-gaspillage (RM-22, RM-35).

## 3. Statut de remboursement

Le système calcule le montant. L'administrateur seul valide. Le prestataire exécute sur le moyen de paiement initial. Le montant, le motif et l'historique restent visibles selon les droits. Le client est notifié au déclenchement (RM-23, RM-24, RM-28).

| Statut | Sens et enchaînement |
| --- | --- |
| En attente de revente | Une revente peut entrer dans le calcul selon RM-19 et RM-20, sous réserve juridique. |
| En attente de validation | Le montant calculé est soumis à la validation de l'administrateur. |
| Remboursement en cours | Le remboursement validé est transmis au prestataire. |
| Remboursée intégralement | Résultat intégral confirmé par le prestataire. Aucune transition vers Non remboursable. |
| Remboursée partiellement | Résultat partiel confirmé par le prestataire. |
| Non remboursable | Issue éventuelle évaluée avant exécution, uniquement si les conditions juridiquement applicables la permettent. Ni l'absence de revente ni un échec bancaire ne la déclenchent automatiquement. |
| Échec du remboursement | Vérifier le résultat auprès du prestataire avant toute relance. Un résultat incertain ou une opération déjà exécutée ne doit pas conduire à un doublon. |

Le remboursement est intégral lorsque l'annulation acceptée intervient avant préparation ou est imputable au restaurant. Les cas partiels prennent en compte les repas non préparés et les montants récupérés par la revente selon RM-19 et V02. Les retenues et le non-remboursement restent soumis à vérification juridique. Aucun supplément bancaire n'est ajouté au prix.

Exemple pédagogique V02, hors frais : commande de 30 €, 10 € de repas non préparés à rembourser et 8 € récupérés par la revente. Le total de l'exemple est de 18 € remboursés et 20 € de recettes conservées avant frais, taxes et coûts. Ces recettes diffèrent du bénéfice. L'exemple garde ses réserves juridiques.

## Correspondance avec les écrans

| Cycle | Écrans concernés |
| --- | --- |
| Commande | C10, C11, C12, E02, E03, E04, E08, A06, A07 |
| Paiement | C09, C10, C15, A17 |
| Remboursement | C12, C15, A15, A16, A17, A19 |

## Liens utiles

- [Règles métier](../../../01-Pilotage/Regles-metier.md)
- [Matrice des permissions](Matrice-permissions.md)
- [Diagramme KDS et espace client](Diagramme-KDS-espace-client.md)
