# Matrice des permissions — METIER-01 et METIER-02 · Lot 1

Document fonctionnel. Aucun code, aucune technologie, aucune base de données.

Quatre profils sont considérés : Visiteur (non connecté), Client, Employé et Administrateur. Les rôles sont fixes (RM-27). Il n'existe aucun rôle personnalisé. Un seul rôle Employé couvre la cuisine et le comptoir (RM-16, RM-27).

Légende : **Oui** = action autorisée ; **Non** = action refusée ; **Ses données** = uniquement les données appartenant à la personne connectée.

Toute action sensible est contrôlée côté serveur, même si l'interface cache le bouton. Un contrôle affiché n'est jamais une preuve de sécurité (V07).

## Matrice

| Action | Visiteur | Client | Employé | Administrateur |
| --- | --- | --- | --- | --- |
| Consulter la carte, prix TTC, ingrédients, allergènes | Oui | Oui | Oui | Oui |
| Consulter les offres anti-gaspillage (C17, C18) | Oui | Oui | Oui | Oui |
| Ajouter, modifier, supprimer un produit dans le panier classique (C04) | Oui | Oui | Non | Non |
| Vider ou laisser expirer le panier du navigateur (24 h max) | Oui | Oui | Non | Non |
| Passer au panier anti-gaspillage distinct (C17) | Non | Oui | Non | Non |
| Réserver un créneau (C07, C08) | Non | Oui | Non | Non |
| Payer en ligne par carte bancaire en environnement de test (C09) | Non | Oui | Non | Non |
| Consulter ses propres commandes et leur suivi (C11, C12) | Non | Oui | Non | Non |
| Consulter ou modifier ses données personnelles dans les limites autorisées (C13) | Non | Ses données | Non | Non |
| Demander la suppression de son compte (C19) | Non | Oui | Non | Non |
| Demander l'annulation d'une commande avec motif (C14) | Non | Oui | Non | Non |
| Consulter ses remboursements (C15) | Non | Ses données | Non | Non |
| Consulter les commandes en ligne du jour et à venir (E02, E03, E08) | Non | Non | Limité à ses missions | Oui |
| Filtrer les commandes par numéro, créneau et statut | Non | Non | Oui | Oui |
| Consulter le détail d'une commande | Non | Ses données | Limité à ses missions | Oui |
| Passer en préparation, en cuisson ou à Prête (E04, E08) | Non | Non | Oui | Non |
| Valider le retrait et enregistrer l'heure réelle (E04, E08) | Non | Non | Oui | Non |
| Signaler un problème ou une commande en retard (E06) | Non | Non | Oui | Oui |
| Modifier la disponibilité d'un produit (E09) | Non | Non | Oui | Oui |
| Publier, modifier ou retirer une offre dans le plafond de remise (E10, A16) | Non | Non | Oui | Oui |
| Définir le plafond maximal de remise et consulter son historique (A18) | Non | Non | Non | Oui |
| Décider d'une demande d'annulation et justifier un refus (A15) | Non | Non | Non | Oui |
| Valider le remboursement calculé par le système (A17) | Non | Non | Non | Oui |
| Consulter le suivi des remboursements | Non | Ses données | Limité à ses missions | Oui |
| Consulter les statistiques financières (A02, A20) | Non | Non | Non | Oui |
| Gérer le catalogue, les catégories et les prix (A03, A04, A05) | Non | Non | Non | Oui |
| Gérer les horaires, périodes et fermetures (A08, A09) | Non | Non | Non | Oui |
| Gérer les comptes employés et clients (A10 à A13) | Non | Non | Non | Oui |
| Activer ou désactiver un compte et bloquer les sessions existantes | Non | Non | Non | Oui |
| Traiter les demandes RGPD (A19) | Non | Non | Non | Oui |
| Modifier les droits légaux des utilisateurs | Non | Non | Non | Non |
| Se connecter avec double authentification | Non applicable | Non applicable | Non obligatoire | Obligatoire |
| Créer un compte par inscription publique | Oui, client uniquement | Non | Non | Non |

## Règles de contrôle côté serveur

1. Chaque action est reliée à une règle : RM-27 définit les droits, V07 impose le contrôle serveur.
2. Le client ne peut jamais consulter la commande, l'historique ou le remboursement d'une autre personne.
3. La préparation, la cuisson, le passage à Prête et le retrait sont réservés au rôle Employé. L'administrateur peut consulter, mais ne prépare pas et ne valide pas le retrait.
4. L'employé peut signaler une demande d'annulation ; la décision appartient à l'administrateur.
5. Une demande d'annulation ne modifie pas automatiquement le statut opérationnel (V01).
6. Le plafond de remise est lu au moment de l'application de la remise, pas seulement affiché à l'écran (V06).
7. Le système calcule le remboursement, l'administrateur seul le valide et le prestataire l'exécute sur le moyen de paiement initial. Vérifier le résultat du prestataire avant toute relance. Le retrait et le remboursement sont protégés contre les doubles exécutions (RM-17, RM-23, V05).
8. Aucun mot de passe ni coordonnée bancaire complète n'est consultable. Les durées de conservation restent à définir selon les obligations applicables. Le traitement d'une demande peut mener à une suppression ou à une anonymisation sous réserve des obligations de conservation (RM-31, RM-36).

## Historique des actions sensibles

Les actions suivantes doivent laisser une trace avec auteur et heure : connexion, échecs de connexion, changement de statut de commande, validation de retrait, signalement, annulation acceptée ou refusée, publication ou retrait d'une offre, remise appliquée, changement de plafond, validation et exécution du remboursement, modification d'horaires, activation ou désactivation de compte, demande et traitement RGPD. Les preuves utilisent des données fictives et écartent les secrets, liens de réinitialisation, jetons, coordonnées bancaires et données personnelles réelles.

Cet historique sert à la fois à la traçabilité interne et aux explications possibles devant le jury. Aucune compétence n'est déclarée maîtrisée par sa seule existence.

## Liens utiles

- [Règles métier](../../../01-Pilotage/Regles-metier.md)
- [Diagramme KDS et espace client](Diagramme-KDS-espace-client.md)
- [Diagramme des statuts](Diagramme-statuts.md)
