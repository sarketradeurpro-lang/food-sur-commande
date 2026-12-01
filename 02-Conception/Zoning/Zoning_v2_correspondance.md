# Zoning V2 — correspondance documentaire

Document de travail METIER-01 — 29 novembre 2026.

Ce fichier **décrit des adaptations à prévoir**. Il ne remplace pas le zoning original et ne crée aucune maquette. Le PDF d'origine `Zoning_complet_DWWM.pdf` (44 pages) et la consigne [consigne historique](../../01-Pilotage/Archives/PROMPT_CLAUDE_ZONING.md) restent inchangés. Aucune version V2 n'est réalisée pendant cette mission (DC-08).

Le zoning original contient 39 écrans fonctionnels : C01 à C16 (client), E01, E02, E03, E04, E06, E07 (employé), A01 à A17 (administrateur). Les représentations mobile, tablette et ordinateur sont des variantes d'un même écran. Elles ne comptent pas comme de nouveaux écrans fonctionnels.

Neuf écrans fonctionnels sont à ajouter dans une future version documentaire : C17, C18, C19, E08, E09, E10, A18, A19 et A20. Le total fonctionnel envisagé serait donc de 48 écrans. Ce chiffre est une prévision documentaire, pas une réalisation.

## Nouveaux identifiants proposés

| ID | Écran fonctionnel | Règles associées |
| --- | --- | --- |
| C17 | Offres anti-gaspillage — liste des repas disponibles | RM-20, RM-22, RM-34 |
| C18 | Détail d'une offre — remise, heure limite, quantité, paiement | RM-20, RM-21, RM-22, RM-35 |
| C19 | Demande de suppression du compte client | RM-31, RM-36 |
| E08 | KDS multi-commandes — vue tablette et ordinateur, retards et filtres | RM-15, RM-16, RM-17, RM-33 |
| E09 | Disponibilités des produits — gestion manuelle | RM-02, RM-04 |
| E10 | Publication et retrait d'une offre anti-gaspillage | RM-20, RM-21, RM-35 |
| A18 | Plafond de remise et historique des remises | RM-21 |
| A19 | Données personnelles, conservation et droits | RM-31, RM-36 |
| A20 | Tableau de bord financier détaillé — évolution et filtres | RM-24, RM-29 |

## Correspondance des écrans existants

Légende : **Conserver** = pas de changement fonctionnel ; **Adapter** = modifier le contenu ou les actions ; **Remplacer** = l'ancien écran ne suffit plus. Aucun changement graphique n'est réalisé ici.

| Ancien écran | Décision V2 | Adaptations fonctionnelles prévues |
| --- | --- | --- |
| C01 Accueil | Adapter | Ajouter un accès visible à l'espace anti-gaspillage (C17). |
| C02 Carte et catégories | Adapter | Afficher prix TTC, ingrédients, allergènes et disponibilité ; catégorie « Sandwichs ». |
| C03 Fiche repas | Adapter | Informations produits complètes ; produit indisponible visible mais non commandable. |
| C04 Panier | Adapter | Total TTC, quantités, limite de 15 repas principaux ; aucun mélange avec C17. |
| C05 Inscription | Adapter | Mot de passe 12 caractères minimum, confirmation, CGV, email unique. |
| C06 Connexion client | Adapter | Prévoir le blocage de 15 minutes après cinq échecs ; le panier doit être conservé. |
| C07 Date et créneau | Adapter | 7 jours maximum, délai 30 minutes, 15 commandes par créneau, places restantes, prochain créneau disponible. |
| C08 Récapitulatif | Adapter | Connexion avant réservation ; compte à rebours de 10 minutes visible. |
| C09 Paiement par carte | Adapter | Carte bancaire en ligne, environnement de test, vérification serveur, protection double paiement. |
| C10 Confirmation | Adapter | Numéro définitif 001-300, identifiant interne, date et heure ; pas de numéro public avant paiement. |
| C11 Suivi | Adapter | Sept statuts, synchronisation automatique sans actualisation manuelle, retrait dès Prête. |
| C12 Historique | Adapter | Distinguer statut de commande et statut de remboursement. |
| C13 Profil | Adapter | Modification des informations ; lien vers la demande de suppression (C19). |
| C14 Demande d'annulation | Adapter | Motif obligatoire ; aucune modification automatique du statut opérationnel. |
| C15 Suivi du remboursement | Adapter | Sept statuts de remboursement, montant, motif, historique, notification au déclenchement. |
| C16 Mot de passe oublié | Adapter | Lien à usage unique valable 30 minutes. |
| E01 Connexion employé | Conserver | Aucune inscription publique ; pas de 2FA obligatoire pour l'employé. |
| E02 Tableau de bord opérationnel | Remplacer | Rôle KDS : plusieurs commandes, filtres numéro/créneau/statut, retards visuels (E08). |
| E03 Commandes par créneau | Adapter | Priorité aux créneaux proches, jour par défaut, commandes futures, capacité 15. |
| E04 Détail et statuts | Adapter | Cinq étapes opérationnelles, cuisson facultative, horodatage, actions réservées à Employé. |
| E06 Signalement | Adapter | Signaler un problème et modifier la disponibilité (E09). |
| E07 Repas à revendre | Remplacer | L'employé ne doit plus être en consultation seule : publier, remiser dans la limite, retirer (E10). |
| A01 Connexion administrateur | Adapter | Double authentification obligatoire. |
| A02 Tableau de bord | Adapter | Sept indicateurs, filtres jour/semaine/mois/année, ventes/remboursements/frais distincts (A20). |
| A03 Liste des repas | Adapter | Désactiver au lieu de supprimer si historique de commandes. |
| A04 Formulaire repas | Adapter | Prix TTC, ingrédients, allergènes, photographie, catégorie, disponibilité. |
| A05 Catégories | Adapter | Six catégories initiales, pas de sous-catégorie. |
| A06 Toutes les commandes | Adapter | Afficher l'identifiant interne en plus du numéro 001-300. |
| A07 Détail commande | Adapter | Statuts commande, paiement et remboursement distincts ; demande d'annulation (A15). |
| A08 Horaires et créneaux | Adapter | Plusieurs périodes par jour ; avertissement si des commandes confirmées sont affectées. |
| A09 Jours de fermeture | Adapter | Aucune nouvelle commande pendant la fermeture ; commandes payées maintenues par défaut. |
| A10 Liste des employés | Adapter | Activation, désactivation et blocage des sessions existantes. |
| A11 Formulaire employé | Adapter | Invitation et réinitialisation par email ; pas d'inscription publique. |
| A12 Liste des clients | Adapter | Recherche, activation, désactivation ; aucun mot de passe ni donnée bancaire. |
| A13 Fiche client | Adapter | Coordonnées, commandes, annulations et remboursements ; droits RGPD (A19). |
| A14 Demandes d'annulation | Adapter | Motif et état de préparation visibles. |
| A15 Traitement d'une demande | Adapter | Décision administrative et justification du refus. |
| A16 Gestion des reventes | Adapter | Plafond configurable, auteur de la remise, anti-double revente, heure limite (A18). |
| A17 Remboursements | Adapter | Sept statuts, calcul automatique puis validation admin, aucun double remboursement. |

## Numérotation du zoning ancien

Le sommaire du zoning original saute l'identifiant E05. Le corps du document précise en page 22 que « E05 est fusionné ». La version documentaire V2 devra conserver cet identifiant réservé ou l'expliquer explicitement dans le sommaire, afin d'éviter une interrogation du jury. Aucune correction n'est apportée au PDF d'origine.

## Adaptations à documenter pour la charte graphique V2

La charte actuelle est conservée telle quelle. Elle contient huit couleurs fonctionnelles : Confirmée, En préparation, En cuisson, Prête, Retirée, Annulée, Remboursement en cours et Remboursée.

Écarts à documenter pour une éventuelle charte V2, sans la produire pendant cette mission :

1. Ajouter un état visuel pour « Non récupérée » (RM-15, RM-33).
2. Ajouter les statuts de remboursement absents : En attente de revente, En attente de validation, Remboursée intégralement, Remboursée partiellement, Non remboursable, Échec du remboursement (RM-24).
3. Garder pour chaque statut un texte et une icône : la couleur ne doit jamais être le seul signal.
4. Vérifier les ratios WCAG 2.2 AA rappelés en page 7 de la charte : 4,5:1 pour le texte normal, 3:1 pour le grand texte et les éléments non textuels. Éviter blanc sur or et or sur crème.
5. Prévoir les annonces de changement de statut pour les technologies d'assistance et un focus visible dans le KDS.

Ces points restent des **adaptations à documenter**. Ils ne prouvent pas une conformité WCAG acquise et ne modifient pas le PDF de la charte.

## Liens utiles

- [Zoning original](Zoning_complet_DWWM.pdf)
- [Consigne de zoning d'origine archivée](../../01-Pilotage/Archives/PROMPT_CLAUDE_ZONING.md)
- [Règles métier](../../01-Pilotage/Regles-metier.md)
- [Matrice des permissions](../Architecture/Diagrammes/Matrice-permissions.md)
