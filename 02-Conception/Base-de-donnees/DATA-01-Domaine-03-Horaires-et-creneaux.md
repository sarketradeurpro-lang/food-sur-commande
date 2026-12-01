# DATA-01 — Domaine 03 — Horaires et créneaux

**Projet :** Food sur commande — DWWM.  
**Statut :** arbitrages métier C3-1 à C3-12 validés ; transcription conceptuelle soumise à l’audit final.  
**Périmètre :** horaires hebdomadaires, plages, fermetures exceptionnelles, créneaux, capacité, fenêtre de réservation, concurrence.  
**Hors périmètre :** panier, réservations détaillées, commandes, paiements, anti-gaspillage complet.

## 1. Objectifs

Décrire les données permettant de :

- gérer les horaires hebdomadaires ;
- représenter plusieurs périodes d’ouverture ;
- gérer les fermetures exceptionnelles ;
- générer des créneaux de 30 minutes ;
- connaître la capacité et les places restantes ;
- appliquer la fenêtre J0 à J+6 ;
- préserver les commandes payées lors d’une modification.

## 2. Périmètre

Inclus : horaires, plages, fermetures, créneaux, capacité, ouverture aux réservations, historique des plages.

Exclus : panier, réservation temporaire détaillée, paiement, remboursement, offres anti-gaspillage complètes.

## 3. Règles métier

- **RM-05** : horaires, périodes, fermetures, créneaux de 30 min.
- **RM-06** : réservation J0 à J+6, délai minimal 30 min.
- **RM-07** : réservation temporaire 10 min, protection paiement incertain.
- **RM-08** : places restantes, créneaux complets, prochain créneau.
- **RM-10** : 15 commandes/créneau, 15 repas/commande.
- **RM-18** : libération après annulation selon préparation.
- **RM-22** : anti-gaspillage jour même, sans délai 30 min.
- **RM-32** : modification des horaires avec commandes payées.

## 4. Arbitrages validés C3-1 à C3-12

| Réf. | Décision |
|---|---|
| C3-1 | Sept dates calendaires J0 à J+6 inclus |
| C3-2 | Réservation normale autorisée exactement 30 min avant |
| C3-3 | Créneaux complets de 30 min uniquement |
| C3-4 | Fermetures par journées entières uniquement |
| C3-5 | Commandes payées maintenues ; remboursement intégral si impossible |
| C3-6 | Génération glissante J0 à J+6, sans doublon |
| C3-7 | Ouverture aux réservations distincte de la capacité |
| C3-8 | Capacité commune de 15 commandes normal/anti-gaspillage |
| C3-9 | Créneaux persistés dans MariaDB, unicité date + heure de début |
| C3-10 | Fuseau Indian/Reunion |
| C3-11 | Fermetures non superposées, bornes inclusives |
| C3-12 | Désactivation des anciennes plages, préservation des créneaux référencés |

## 5. Entités

| Entité | Rôle |
|---|---|
| `HORAIRE_JOUR` | Jour de semaine et état ouvert/fermé |
| `PLAGE_HORAIRE` | Période d’ouverture d’un jour |
| `FERMETURE_EXCEPTIONNELLE` | Fermeture sur une ou plusieurs journées |
| `CRENEAU` | Occurrence datée de 30 minutes |

## 6. Dictionnaire des données

| Entité | Propriété | Signification | Domaine | Obl. | Contraintes | Exemple | Règle |
|---|---|---|---|---|---|---|---|
| `HORAIRE_JOUR` | `id_horaire_jour` | Identifiant | Entier | Oui | Unique | 1 | RM-05 |
| `HORAIRE_JOUR` | `jour_semaine` | Jour | Entier 1..7 | Oui | Unique | 1 | RM-05 |
| `HORAIRE_JOUR` | `ouvert` | Jour ouvert | Booléen | Oui | — | vrai | RM-05 |
| `HORAIRE_JOUR` | `date_maj` | Mise à jour | Date-heure | Oui | — | 2026-11-30 | RM-05 |
| `PLAGE_HORAIRE` | `id_plage` | Identifiant | Entier | Oui | Unique | 10 | RM-05 |
| `PLAGE_HORAIRE` | `heure_debut` | Début | Heure | Oui | < fin | 11:30 | RM-05 |
| `PLAGE_HORAIRE` | `heure_fin` | Fin | Heure | Oui | > début | 14:30 | RM-05 |
| `PLAGE_HORAIRE` | `ordre` | Ordre | Entier | Oui | ≥ 0 | 1 | RM-05 |
| `PLAGE_HORAIRE` | `actif` | Active | Booléen | Oui | — | vrai | C3-12 |
| `PLAGE_HORAIRE` | `date_debut_validite` | Début de validité | Date | Oui | ≤ fin | 2026-11-01 | C3-12 |
| `PLAGE_HORAIRE` | `date_fin_validite` | Fin de validité | Date | Non | Nulle = active | — | C3-12 |
| `FERMETURE_EXCEPTIONNELLE` | `id_fermeture` | Identifiant | Entier | Oui | Unique | 20 | C3-4 |
| `FERMETURE_EXCEPTIONNELLE` | `date_debut` | Début | Date | Oui | ≤ fin | 2026-12-25 | C3-11 |
| `FERMETURE_EXCEPTIONNELLE` | `date_fin` | Fin | Date | Oui | ≥ début | 2026-12-25 | C3-11 |
| `FERMETURE_EXCEPTIONNELLE` | `motif` | Motif | Chaîne | Non | — | Noël | RM-05 |
| `FERMETURE_EXCEPTIONNELLE` | `statut` | État | Énumération | Oui | active, annulee | active | C3-4 |
| `FERMETURE_EXCEPTIONNELLE` | `date_creation` | Création | Date-heure | Oui | — | 2026-11-30 | RM-05 |
| `CRENEAU` | `id_creneau` | Identifiant | Entier | Oui | Unique | 1001 | C3-9 |
| `CRENEAU` | `date` | Date locale | Date | Oui | — | 2026-12-01 | C3-10 |
| `CRENEAU` | `heure_debut` | Début | Heure | Oui | — | 11:30 | C3-3 |
| `CRENEAU` | `heure_fin` | Fin | Heure | Oui | début + 30 min | 12:00 | C3-3 |
| `CRENEAU` | `capacite_max` | Capacité | Entier | Oui | 15 | 15 | C3-8 |
| `CRENEAU` | `ouvert` | Ouvert aux nouvelles réservations | Booléen | Oui | Fermeture → faux | vrai | C3-7 |
| `CRENEAU` | `date_creation` | Création | Date-heure | Oui | — | 2026-11-30 | C3-9 |

## 7. Associations et cardinalités

Relations possédées par ce domaine. Le lien formulé réciproquement dans un autre domaine ne crée pas une seconde association. Voir la [matrice de référence](DATA-01-Matrice-associations.md).

| ID | Entité A | Card. A | Verbe | Card. B | Entité B | Condition |
| --- | --- | --- | --- | --- | --- | --- |
| AS-D03-01 | HORAIRE_JOUR | 0,n | Structurer | 1,1 | PLAGE_HORAIRE | Plages non chevauchantes. |
| AS-D03-02 | PLAGE_HORAIRE | 0,n | Générer | 1,1 | CRENEAU | Créneaux 30 min, date et heure de début uniques. |
| AS-D03-03 | FERMETURE_EXCEPTIONNELLE | 0,n | Bloquer | 0,1 | CRENEAU | Une fermeture effective au plus par créneau. Commandes payées préservées si réalisables. |

Le lien avec les réservations est porté par D04. Celui de conversion vers la commande est porté par D05.

## 8. Contraintes

- `jour_semaine` unique.
- `heure_debut < heure_fin`.
- Plages d’un même jour non chevauchantes.
- Créneaux de 30 min uniquement.
- `date` + `heure_debut` unique.
- `capacite_max = 15`.
- Fermetures par journées entières, bornes inclusives.
- Fermetures non superposées.
- Ancienne plage désactivée si elle a généré des créneaux référencés.
- Créneau fermé aux nouvelles réservations peut rester honoré.
- Aucune suppression d’un créneau référencé.
- Aucun compteur `places_restantes` stocké.

## 9. Cycle de vie des créneaux

1. Horaire du jour défini.
2. Plage active génère des occurrences.
3. Créneau créé avec date, début, fin, capacité.
4. Fermeture éventuelle → `ouvert = faux`.
5. Réservation temporaire protège une place.
6. Conversion en commande.
7. Retrait, annulation ou non-récupération.
8. Historique conservé.

Une génération répétée ne crée pas de doublon. Un créneau incomplet n’est pas généré.

## 10. Capacité et concurrence

```
places restantes = capacité maximale − places occupées
```

Places occupées, sans double comptage :

- réservations temporaires valides ;
- réservations protégées par paiement en cours ;
- réservations protégées par paiement incertain ;
- commandes confirmées consommant une place ;
- commandes préparées, retirées ou non récupérées ;
- annulations après préparation non libératoires.

Une réservation convertie n’est plus comptée comme réservation. Une réservation protégée n’est pas comptée deux fois. Une annulation avant préparation libère selon RM-18, sans rouvrir un créneau passé ou fermé.

| Situation | Occupation | Restantes |
|---|---:|---:|
| Vide | 0 | 15 |
| 8 commandes + 3 réservations | 11 | 4 |
| 8 commandes + 3 réservations + 1 annulation après préparation | 12 | 3 |
| 14 occupées | 14 | 1 |
| 15 occupées | 15 | 0 |

La sérialisation MariaDB verrouille le créneau ; Redis reste facultatif. Une transaction locale ne garantit pas le résultat d’un paiement externe.

Une fermeture bloque les nouveaux engagements et conserve l’historique. Une commande payée reste maintenue si elle est réalisable. Une réservation protégée reste liée au créneau et fait l’objet du rapprochement D06. Si un paiement est confirmé et que la fermeture empêche la remise, D07 prépare l’intégral après vérification. F1-06, F2-03/04, RM-32.

## 11. Dépendances interdomaines

- Domaine 04 : réservation temporaire, conversion, expiration.
- Domaine 05 : commandes, occupation, annulation.
- Domaine 06 : paiement en cours/incertain.
- Domaine 07 : anti-gaspillage, capacité commune, limite sanitaire.
- Domaine 08 : audit des horaires et fermetures.

## 12. Scénarios documentaires — 60

Les identifiants historiques sont conservés dans la colonne ID antérieur. Les cas « Ajout F » couvrent une lacune du diagnostic. Tous les cas sont documentaires et préparent des essais avec données fictives.

| ID | Titre / objectif | Acteur | Références | Entités | Préconditions | Données fictives | Action | Résultat fonctionnel | Résultat sur les données | Invariant | Preuve future | Type | État |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| D03-S01 | Création d’un horaire du mardi | Administrateur | RM-05 | HORAIRE_JOUR, PLAGE_HORAIRE | Aucun horaire pour mardi | Mardi, 11:00–14:00 | Créer l’horaire | Horaire et plage créés | Une ligne HORAIRE_JOUR, une PLAGE_HORAIRE | Un jour peut avoir plusieurs plages sans chevauchement | Réponse + lignes | Nominal | Conforme — non exécuté |
| D03-S02 | Modification de la plage du mardi | Administrateur | RM-05, RM-32 | PLAGE_HORAIRE | Mardi 11:00–14:00 | Nouvelle plage 11:30–14:00 | Modifier | Plage mise à jour | Même identifiant, nouvelles bornes | Les créneaux futurs seront régénérés sans doublon | Réponse + plage | Nominal | Conforme — non exécuté |
| D03-S03 | Consultation d’un jour fermé | Client | RM-05 | HORAIRE_JOUR | Lundi sans plage | Lundi | Consulter les horaires | Jour affiché fermé | Aucun créneau proposé | Aucun créneau hors plage | Réponse + liste | Négatif | Conforme — non exécuté |
| D03-S04 | Deux services dans une journée | Administrateur | RM-05 | HORAIRE_JOUR, PLAGE_HORAIRE | Mardi sans plage | 11:00–14:00 et 18:00–21:00 | Créer les deux plages | Deux plages acceptées | Deux lignes PLAGE_HORAIRE | Aucun créneau entre 14:00 et 18:00 | Réponse + créneaux | Nominal | Conforme — non exécuté |
| D03-S05 | Refus d’une plage incohérente | Administrateur | RM-05 | PLAGE_HORAIRE | Mardi ouvert | Début 14:00, fin 11:00 | Enregistrer | Refus | Aucune plage créée | Début strictement avant fin | Réponse + comptage | Négatif | Conforme — non exécuté |
| D03-S06 | Refus de plages chevauchées | Administrateur | RM-05 | PLAGE_HORAIRE | Mardi 11:00–14:00 | Deuxième plage 13:00–15:00 | Enregistrer | Refus | Aucune deuxième plage | Pas de chevauchement | Réponse + plages | Négatif | Conforme — non exécuté |
| D03-S07 | Création d’une fermeture exceptionnelle | Administrateur | RM-05, RM-32 | FERMETURE_EXCEPTIONNELLE | Mardi 8 décembre ouvert | Fermeture 08/12/2026 | Créer | Fermeture active | Une ligne de fermeture | La fermeture prime sur l’horaire | Réponse + date | Nominal | Conforme — non exécuté |
| D03-S08 | Génération des créneaux d’une plage | Système | RM-05 | CRENEAU, PLAGE_HORAIRE | Mardi 11:00–14:00 | Durée 30 min | Générer | Six créneaux complets | Six lignes CRENEAU | Aucun créneau hors plage | Liste des créneaux | Nominal | Conforme — non exécuté |
| D03-S09 | Durée d’un créneau | Système | RM-05 | CRENEAU | Créneau 11:00–11:30 | 30 minutes | Contrôler la durée | Durée conforme | Aucune modification | Tout créneau dure 30 min | Horaires début/fin | Limite | Conforme — non exécuté |
| D03-S10 | Réservation d’un créneau fermé | Client | RM-05 | CRENEAU, FERMETURE_EXCEPTIONNELLE | Date fermée 08/12/2026 | Créneau 12:00–12:30 | Réserver | Refus | Aucune réservation | Un créneau fermé n’est pas réservable | Réponse + état | Négatif | Conforme — non exécuté |
| D03-S11 | Réservation d’un créneau passé | Client | RM-06 | CRENEAU | Créneau terminé à 10:30, heure courante 10:31 | Créneau 10:00–10:30 | Réserver | Refus | Aucune réservation | Un créneau passé n’est pas réservable | Réponse + état | Négatif | Conforme — non exécuté |
| D03-S12 | Réservation à J+7 | Client | RM-06 | CRENEAU | Date locale 01/12/2026 | Date 08/12/2026, créneau 12:00 | Réserver | Refus | Aucune réservation | J0 à J+6 seulement | Réponse + date | Limite | Conforme — non exécuté |
| D03-S13 | Réservation à moins de 30 minutes | Client | RM-05, RM-06 | CRENEAU | Heure locale 11:30 | Créneau 11:30–12:00 | Réserver | Refus | Aucune réservation | Délai minimal de 30 min | Réponse + écart | Limite | Conforme — non exécuté |
| D03-S14 | Réservation avec places disponibles | Client | RM-08 | CRENEAU | Créneau 12:00–12:30, 14 occupées | Client admissible, panier valide | Réserver | Réservation protégée | 15e place occupée | Capacité 15 non dépassée | Réponse + compteur | Nominal | Conforme — non exécuté |
| D03-S15 | Créneau à quinze commandes | Client | RM-08 | CRENEAU | Créneau déjà à 15 commandes | Client admissible | Réserver | Refus | Aucune nouvelle réservation | Un créneau complet n’accepte plus | Réponse + compteur | Limite | Conforme — non exécuté |
| D03-S16 | Seizième commande refusée | Client | RM-08 | CRENEAU | 15 commandes comptabilisées | 16e demande | Réserver | Refus | Compteur reste 15 | Jamais plus de 15 | Réponse + capacité | Négatif | Conforme — non exécuté |
| D03-S17 | Deux clients pour la dernière place | Client A / Client B | RM-08, RM-10 | CRENEAU, RESERVATION_CRENEAU | 14 places occupées, deux paniers valides | Créneau 12:00–12:30 | Deux réservations simultanées | Une seule réussit | 15 places occupées | Une seule réservation protégée | Résultats des deux requêtes | Concurrence | Conforme — non exécuté |
| D03-S18 | Panier seul sans réservation | Client | RM-07 | PANIER, RESERVATION_CRENEAU | Panier avec deux articles | Aucun créneau sélectionné | Consulter le panier | Aucune réservation créée | Panier inchangé | Le panier ne réserve pas le créneau | État panier + réservations | Négatif | Conforme — non exécuté |
| D03-S19 | Réservation temporaire de dix minutes | Client | RM-07 | RESERVATION_CRENEAU, CRENEAU | Créneau disponible, client admissible | Début 11:00, fin 11:10 | Créer la réservation | Réservation protégée 10 min | Date d’expiration 11:10 | Dix minutes commerciales | État + horodatage | Nominal | Conforme — non exécuté |
| D03-S20 | Expiration avec paiement incertain | Client | RM-07, RM-14 | RESERVATION_CRENEAU, PAIEMENT | Réservation 11:00–11:10, paiement engagé sans réponse | Heure 11:10, statut paiement incertain | Traiter l’expiration | Ressource maintenue protégée | Aucune libération | L’expiration commerciale ne prouve pas l’échec | État réservation/paiement | Sécurité | Conforme — non exécuté |
| D03-S21 | Créneau complet et proposition d’alternative | Client | RM-08 | CRENEAU | Créneau 12:00 complet, 12:30 disponible | Client admissible | Réserver 12:00 | Refus et proposition 12:30 | Aucune réservation sur 12:00 | Pas de réservation automatique d’un autre créneau | Réponse + créneaux | Négatif | Conforme — non exécuté |
| D03-S22 | Libération après annulation avant préparation | Administrateur | RM-18 | CRENEAU, DEMANDE_ANNULATION | Créneau futur, 15 occupées, commande non préparée | Annulation acceptée | Libérer | 14 places occupées | Une place libérée | Libération unique | État capacité + décision | Nominal | Conforme — non exécuté |
| D03-S23 | Pas de libération après préparation | Administrateur | RM-18 | CRENEAU | Créneau complet, commande en préparation | Annulation acceptée | Libérer | Capacité inchangée | Aucune place recréée | La production consommée reste comptée | État capacité | Négatif | Conforme — non exécuté |
| D03-S24 | Modification d’horaire sans commande | Administrateur | RM-32 | HORAIRE_JOUR, CRENEAU | Aucun engagement sur 11:00–12:00 | Nouvel horaire 12:00–14:00 | Modifier | Créneaux futurs 12:00+ | Aucun créneau 11:00 conservé commercialement | Pas de doublon | Réponse + créneaux | Nominal | Conforme — non exécuté |
| D03-S25 | Modification d’horaire avec commandes payées | Administrateur | RM-05, RM-32 | COMMANDE, CRENEAU | Trois commandes payées à 12:00 | Nouvel horaire 13:00–14:00 | Modifier | Avertissement, commandes préservées | Aucune suppression | Les engagements payés ne disparaissent pas | Réponse + commandes | Sécurité | Conforme — non exécuté |
| D03-S26 | Fermeture imprévue avec commande confirmée | Administrateur | RM-05, RM-32 | FERMETURE_EXCEPTIONNELLE, COMMANDE | Commande payée sur 08/12 | Fermeture 08/12 | Fermer | Commande identifiée, processus d’annulation/remboursement | Historique conservé | Pas d’annulation silencieuse | Décision + commande | Sécurité | Conforme — non exécuté |
| D03-S27 | Anti-gaspillage le jour même | Client | RM-22 | OFFRE_ANTI_GASPILLAGE, CRENEAU | Offre prête, créneau aujourd’hui 15:00 | Date limite sanitaire 18:00 | Réserver | Accepté sans délai normal de 30 min | Réservation protégée | Sécurité alimentaire prioritaire | Réponse + date limite | Nominal | Conforme — non exécuté |
| D03-S28 | Anti-gaspillage sur créneau complet | Client | RM-22, RM-35 | CRENEAU, OFFRE_ANTI_GASPILLAGE | Créneau à 15 commandes | Offre encore disponible | Réserver | Refus | Aucune réservation | Capacité commune respectée | Réponse + compteur | Négatif | Conforme — non exécuté |
| D03-S29 | Employé modifiant les horaires | Employé | RM-27 | HORAIRE_JOUR | Employé connecté | Nouvelle plage 10:00–14:00 | Modifier | Refus serveur | Aucun changement | Horaires réservés à l’admin | Réponse + horaires | Sécurité | Conforme — non exécuté |
| D03-S30 | Admin modifiant les horaires | Administrateur | RM-27, RM-32 | HORAIRE_JOUR, PLAGE_HORAIRE | Date de référence 02/12/2026 Indian/Reunion ; J0=02/12, J+6=08/12 ; mardi 08/12 : 11:00–14:00 et 18:00–21:00 | Nouvelle première plage 10:00–14:00 le 08/12 | Modifier la première plage | Accepté, seconde plage 18:00–21:00 préservée | Une seule plage modifiée ; aucun chevauchement | La modification administrative ne limite pas la fenêtre client à J0–J+6 ; commandes payées et réservations protégées préservées | Réponse, deux plages, créneaux du 08/12, commandes/réservations | Nominal | Conforme — non exécuté |
| D03-S31 | Réservation à J0 | Client | RM-05 | CRENEAU | Date locale 01/12/2026, créneau futur | Créneau 15:00–15:30 | Réserver | Accepté si délai/capacité | Réservation protégée | J0 inclus | Réponse + date | Limite | Conforme — non exécuté |
| D03-S32 | Réservation à J+6 | Client | RM-06 | CRENEAU | Date locale 01/12/2026 | Date 07/12/2026, 12:00 | Réserver | Accepté si conditions | Réservation protégée | J+6 inclus | Réponse + date | Limite | Conforme — non exécuté |
| D03-S33 | J+7 après changement de jour local | Client | RM-06 | CRENEAU | Date locale passée au 02/12 | Date 09/12/2026 | Réserver | Refus | Aucune réservation | La fenêtre glisse de date locale, pas de 168 h | Réponse + date | Limite | Conforme — non exécuté |
| D03-S34 | Recalcul après changement de date locale | Système | RM-05 | CRENEAU | Fenêtre calculée le 01/12 | Passage au 02/12 à 00:01 | Recalculer | J0=02/12, J+6=08/12 | Liste mise à jour | Aucune date hors fenêtre | Liste avant/après | Nominal | Conforme — non exécuté |
| D03-S35 | Tentative à 11:30:00 pour 12:00 | Client | RM-05 | CRENEAU | Heure locale 11:30:00 | Créneau 12:00–12:30 | Réserver | Accepté au regard du délai | Réservation possible | Trente minutes exactes admissibles | Réponse + horodatage | Limite | Conforme — non exécuté |
| D03-S36 | Tentative à 11:29:59 pour 12:00 | Client | RM-05 | CRENEAU | Heure locale 11:29:59 | Créneau 12:00–12:30 | Réserver | Refus | Aucune réservation | Moins de 30 min refusé | Réponse + écart | Limite | Conforme — non exécuté |
| D03-S37 | Tentative à 11:30:01 pour 12:00 | Client | RM-05 | CRENEAU | Heure locale 11:30:01 | Créneau 12:00–12:30 | Réserver | Accepté au regard du délai | Réservation possible | Plus de 30 min admissible | Réponse + horodatage | Limite | Conforme — non exécuté |
| D03-S38 | Plage non divisible par trente minutes | Système | RM-05 | PLAGE_HORAIRE, CRENEAU | Plage 11:00–12:20 | Durée 80 min | Générer | Deux créneaux complets 11:00–11:30 et 11:30–12:00 | Aucun créneau 12:00–12:30 | Aucun dépassement de fermeture | Liste des créneaux | Limite | Conforme — non exécuté |
| D03-S39 | Génération répétée sans doublon | Système | RM-05 | CRENEAU | Six créneaux déjà générés | Relancer la génération | Générer | Toujours six créneaux | Aucune ligne dupliquée | Unicitⅇ date/début | Comptage + IDs | Limite | Conforme — non exécuté |
| D03-S40 | Modification créant un chevauchement | Administrateur | RM-05 | PLAGE_HORAIRE | Mardi 11:00–14:00 et 18:00–21:00 | Modifier la première en 13:00–19:00 | Modifier | Refus | Plages restent 11:00–14:00 et 18:00–21:00 | 13:00–19:00 chevauche 18:00–21:00 | Réponse + deux plages | Négatif | Conforme — non exécuté |
| D03-S41 | Fermetures chevauchées | Administrateur | RM-05, RM-32 | FERMETURE_EXCEPTIONNELLE | Fermeture 08–10/12 | Ajouter 09–11/12 | Enregistrer | Accepté ou refusé selon règle ; aucune réouverture injustifiée | Pas de doublon | Pas de fusion inventée | Réponse + dates | Limite | Conforme — non exécuté |
| D03-S42 | Fermeture d’un jour | Administrateur | RM-05, RM-32 | FERMETURE_EXCEPTIONNELLE | Mardi 08/12 ouvert | Fermer 08/12 | Fermer | Aucun créneau commercialisable le 08/12 | Fermeture active | Fermeture prioritaire | Réponse + créneaux | Nominal | Conforme — non exécuté |
| D03-S43 | Fermeture de plusieurs jours | Administrateur | RM-05, RM-32 | FERMETURE_EXCEPTIONNELLE | 08–10/12 ouverts | Fermer 08–10/12 | Fermer | Trois dates fermées | Une période | Bornes incluses | Réponse + dates | Nominal | Conforme — non exécuté |
| D03-S44 | Modification d’une plage référencée | Administrateur | RM-05 | PLAGE_HORAIRE, CRENEAU | Plage 11:00–14:00 avec créneaux | Modifier en 11:30–14:00 | Modifier | Créneaux futurs ajustés, historique préservé | Aucune suppression historique | Pas de doublon | Réponse + créneaux | Sécurité | Conforme — non exécuté |
| D03-S45 | Modification d’un créneau historique | Administrateur | RM-05 | CRENEAU, COMMANDE | Créneau 12:00 avec commande payée | Modifier l’horaire | Modifier | Créneau historique conservé | Commande inchangée | Pas de modification rétroactive | Réponse + commande | Sécurité | Conforme — non exécuté |
| D03-S46 | Capacité commune normal/anti-gaspillage | Client | RM-22, RM-35 | CRENEAU | 11 normales + 3 anti-gaspillage + 1 protégée | 15 occupées | Réserver | Refus | Aucune 16e place | Capacité commune | Réponse + compteur | Limite | Conforme — non exécuté |
| D03-S47 | Attente de dix minutes | Client | RM-07 | RESERVATION_CRENEAU | Réservation créée 11:00 | Attendre jusqu’à 11:10 | Attendre | Expiration commerciale à 11:10 | Statut expiré | Le compte à rebours commence après confirmation | Horodatage | Limite | Conforme — non exécuté |
| D03-S48 | Expiration avec paiement en cours | Client | RM-07 | RESERVATION_CRENEAU, PAIEMENT | Paiement en cours à 11:10 | Statut en_cours | Expirer | Ressource protégée | Pas de libération | Paiement en cours non assimilé à échec | État | Sécurité | Conforme — non exécuté |
| D03-S49 | Expiration avec paiement incertain | Client | RM-07, RM-14 | RESERVATION_CRENEAU, PAIEMENT | Paiement sans réponse | Statut incertain | Expirer | Ressource protégée | Pas de libération | Vérification financière nécessaire | État + journal | Sécurité | Conforme — non exécuté |
| D03-S50 | Libération après paiement vérifié échoué | Système | RM-07 | RESERVATION_CRENEAU, PAIEMENT | Paiement définitivement échoué | Statut échec vérifié | Libérer | Place libérée | Réservation expirée | Libération seulement après preuve d’échec | État + paiement | Nominal | Conforme — non exécuté |
| D03-S51 | Réservation convertie non recomptée | Système | RM-10 | RESERVATION_CRENEAU, COMMANDE | 14 commandes + 1 réservation | Conversion payée | Convertir | 15 commandes, réservation convertie | Pas de 16e occupation | Pas de double comptage | Compteur + lien | Limite | Conforme — non exécuté |
| D03-S52 | Libération avant préparation | Administrateur | RM-18 | CRENEAU | Créneau 15 occupées, commande non préparée | Annulation acceptée | Libérer | 14 occupées | Une libération | Une seule libération | État + décision | Nominal | Conforme — non exécuté |
| D03-S53 | Double libération après commande préparée | Administrateur | RM-18 | CRENEAU | Commande en préparation, 15 occupées | Deux annulations/actions | Tenter deux libérations | Aucune double libération | Capacité reste 15 | Pas de place recréée | État + journal | Concurrence | Conforme — non exécuté |
| D03-S54 | Fermeture après paiement | Administrateur | RM-05, RM-32 | FERMETURE_EXCEPTIONNELLE, COMMANDE | Commande payée, fermeture ajoutée | Fermeture 08/12 | Fermer | Commande préservée, traitement explicite | Pas de suppression | Pas d’annulation silencieuse | Décision + commande | Sécurité | Conforme — non exécuté |
| D03-S55 | Fermeture avec commande payée | Administrateur | RM-05, RM-32 | COMMANDE, CRENEAU | Commande payée 08/12 12:00 | Fermeture 08/12 | Fermer | Commande historique conservée | Aucune modification | Les engagements payés restent traçables | Réponse + commande | Sécurité | Conforme — non exécuté |
| D03-S56 | Fermeture rendant la commande impossible | Administrateur | RM-05, RM-32 | COMMANDE | Commande payée, service supprimé | Fermeture définitive | Traiter | Processus d’annulation/remboursement | Historique conservé | Pas de commande non réalisable silencieuse | Décision + remboursement | Sécurité | Conforme — non exécuté |
| D03-S57 | Date limite sanitaire anti-gaspillage | Client | RM-22 | OFFRE_ANTI_GASPILLAGE, CRENEAU | Offre prête, date limite 18:00 | Tentative à 18:01 | Réserver | Refus | Aucune réservation | La sécurité alimentaire prime | Réponse + date | Limite | Conforme — non exécuté |
| D03-S58 | Génération en conflit | Système | RM-05 | CRENEAU, PLAGE_HORAIRE | Plage mardi 11:00–14:00 sans créneaux, deux générations simultanées | Même date 08/12/2026 ; créneaux attendus 11:00, 11:30, 12:00, 12:30, 13:00, 13:30 | Lancer deux générations concurrentes | Un seul jeu de six créneaux est retenu ; l’autre n’ajoute aucun doublon | Six lignes CRENEAU au total, IDs distincts | L’unicité date/heure de début reste vraie sous concurrence ; aucune stratégie de verrouillage inventée | Liste des six créneaux, IDs et comptage | Concurrence | Conforme — non exécuté ; sérialisation en réserve RES-23 |
| D03-S59 | Fermeture d’un créneau lié à un paiement protégé | Administrateur | RM-07, RM-14, RM-32 | FERMETURE_EXCEPTIONNELLE, RESERVATION_CRENEAU, PAIEMENT | Créneau avec paiement incertain | Fermeture demandée | Fermer | Fermeture commerciale, ressource protégée maintenue | Pas de libération | La fermeture ne supprime pas la traçabilité financière | Décision + état paiement | Sécurité | Conforme — non exécuté |
| D03-S60 | Frontière calendaire à La Réunion | Système | RM-05, RM-06 | CRENEAU, HORAIRE_JOUR | Date locale 01/12/2026 23:59:59 Indian/Reunion | Passage au 02/12/2026 00:00:00 | Recalculer la fenêtre | J0 devient le 02/12 ; J+6 devient le 08/12 | Liste des dates recalculée | La fenêtre suit la date locale, pas 168 heures | Horodatage avant/après, liste J0–J+6 | Limite | Conforme — non exécuté |
## 13. Correspondance avec le zoning

| Écran | Données |
|---|---|
| C07 | Dates, créneaux, places, prochain créneau |
| C08 | Créneau, montant, compte à rebours |
| C10 | Numéro, date, heure |
| C11 | Statut, créneau, retrait |
| E02 | Commandes, créneaux, retards |
| E03 | Commandes par créneau |
| A08 | Horaires, plages, créneaux |
| A09 | Fermetures |

42 écrans conservés.

## 14. Explications pédagogiques

- Horaire = règle ; créneau = occurrence datée.
- Jour fermé = aucune plage.
- Fermeture exceptionnelle = blocage de journées entières.
- J0 à J+6 = sept dates, aujourd’hui compris.
- 30 min exactement = 11:30:00 accepté, 11:30:01 refusé.
- Capacité = 15 ; places restantes = 15 − occupation.
- Le panier ne réserve pas ; la réservation temporaire immobilise.
- Le verrou MariaDB sérialise la dernière place.
- Une transaction locale ne prouve pas le paiement externe.

## 15. Réserves

- Fermeture partielle et ouverture exceptionnelle non modélisées.
- Traitement exact d’une commande payée impossible à honorer à préciser avec le domaine 07.
- Limite sanitaire anti-gaspillage à préciser avec le domaine 07.
- Aucun test applicatif.

## 16. Statut de validation

Arbitrages C3-1 à C3-12 validés. Transcription conceptuelle soumise à l’audit final ChatGPT et chef de projet. Aucun MLD/MPD/SQL.
