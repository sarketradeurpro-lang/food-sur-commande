# Diagramme fonctionnel KDS et espace client — METIER-01 et METIER-02 · Lot 1

Document fonctionnel. Il décrit l'écran numérique de gestion des commandes en cuisine (KDS) et sa synchronisation avec l'espace client. Aucune technologie n'est choisie.

## Principe

L'espace employé fonctionne comme un KDS : un écran numérique qui affiche plusieurs commandes à la fois. Il est utilisable sur ordinateur et sur tablette tactile. Le client voit les mêmes étapes dans son espace, sans actualiser sa page (RM-16, V07). Le KDS traite les commandes en ligne. Les ventes directes au comptoir utilisent un système indépendant (DC-05).

Un seul rôle Employé travaille en cuisine et au comptoir. L'administrateur peut consulter les commandes, mais la préparation et le retrait lui sont interdits (RM-27).

## Ce que voit l'employé

| Élément | Détail |
| --- | --- |
| Plusieurs commandes | Numéro 001-300, composition, date et créneau affichés en simultané |
| Classement | Par date puis par créneau, priorité aux commandes les plus proches |
| Période affichée | Commandes du jour par défaut ; consultation des commandes futures |
| Filtres | Par numéro, par créneau, par statut |
| Retards | Signalement visuel, en plus du texte et de l'icône |
| Actions | Passer en préparation, passer en cuisson si nécessaire, marquer Prête, valider le retrait |

Les créneaux complets et les places restantes restent visibles dans la vue créneau (RM-08). La disponibilité des produits se gère depuis E09 (RM-04).

## Les cinq étapes opérationnelles

```text
1. Paiement vérifié ──> commande Confirmée automatiquement
2. Employé cuisine ──> En préparation ──> statut enregistré côté serveur
3. Employé cuisine ──> En cuisson (si nécessaire) ──> statut enregistré
4. Employé cuisine ──> Prête ──> email envoyé au client
5. Employé comptoir ─> Retirée ──> heure réelle enregistrée ──> numéro libéré
```

Lorsque la cuisson est inutile, l'employé passe de l'étape 2 (En préparation) à l'étape 4 (Prête). Il saute l'étape 3 (RM-15).

## Synchronisation avec l'espace client

```text
Action employé (E04 ou E08)
        │
        v
Enregistrement côté serveur + horodatage
        │
        ├──> mise à jour automatique de C11 (suivi client)
        ├──> mise à jour de C12 (historique)
        └──> email à l'étape Prête
```

Points importants :

- Aucune actualisation manuelle de la page n'est demandée au client (RM-16).
- Le message « Prêt » correspond à une commande réellement prête, validée par l'employé.
- Le client peut venir récupérer sa commande dès qu'elle est prête, avant la fin du créneau.
- Une panne d'envoi d'email ne supprime pas la commande et permet une reprise maîtrisée (RM-28).
- Le statut de commande affiché au client ne mélange pas le statut de paiement ni le statut de remboursement (V01).

## Cas particuliers à prévoir

| Situation | Comportement attendu |
| --- | --- |
| Commande annulée | Retirée du circuit de retrait normal ; aucune notification « Prête » au client initial ; décision administrative requise |
| Commande non récupérée | Statut Prête maintenu tant que la conservation est acceptable ; employé signale Non récupérée ; revente possible si conforme |
| Commande anti-gaspillage | Le serveur attribue définitivement le numéro 001–300 et passe directement la commande à Prête après paiement vérifié si le repas peut être remis. Le créneau reste compté dans la capacité. |
| Retard | Signal visuel dans le KDS ; historique horodaté |
| Double validation de retrait | Une seule validation acceptée ; numéro libéré une seule fois |
| Accès simultanés | Contrôle côté serveur ; historique des actions sensibles ; aucun doublon actif (V07) |

## Écrans liés

- E02 — tableau de bord opérationnel.
- E03 — commandes par créneau.
- E04 — détail et statuts.
- E06 — signalement.
- E07 / E10 — offres anti-gaspillage.
- E08 — KDS multi-commandes, à ajouter en V2 documentaire.
- C11 — suivi client.
- C12 — historique client.
- C10 — confirmation avec numéro définitif.

## Risques contrôlés

- Concurrence entre plusieurs employés sur la même commande (V04, V07).
- Double validation de retrait (RM-17).
- Confirmation de paiement répétée ou tardive (V05).
- Statut « Prêt » affiché sans préparation réelle (RM-16).
- Accès d'un client à une commande qui n'est pas la sienne (RM-27, V07).

## Liens utiles

- [Règles métier](../../../01-Pilotage/Regles-metier.md)
- [Diagramme des statuts](Diagramme-statuts.md)
- [Matrice des permissions](Matrice-permissions.md)
- [Parcours de commande](../Parcours-utilisateurs/Parcours-commande.md)
- [Correspondance zoning V2](../../Zoning/Zoning_v2_correspondance.md)
