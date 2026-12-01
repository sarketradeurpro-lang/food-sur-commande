# Critères de validation et scénarios de test — METIER-01 et METIER-02 · Lot 1

Document de préparation des tests. 29 novembre 2026.

Aucun essai applicatif n'a été exécuté pendant METIER-01 ou METIER-02 Lot 1. `03-Developpement` reste vide et aucune technologie n'est choisie. La colonne **Observé** porte donc « Non renseigné » et le statut est toujours « Non vérifié ». Ne pas transformer ces prévisions en résultats réels.

Vocabulaire : une **précondition** est l'état à mettre en place avant l'action. Le **résultat attendu** décrit ce qui doit se passer. Le **résultat observé** sera renseigné seulement après un essai réel. Une **preuve** est un élément consultable : capture, log, extrait de base de test ou compte rendu daté.

Les règles sont détaillées dans [Regles-metier.md](../../01-Pilotage/Regles-metier.md). La correspondance avec V01 à V08 se trouve dans [Matrice-tracabilite-RM-V.md](../../01-Pilotage/Matrice-tracabilite-RM-V.md).

## A. Catalogue et disponibilité

| Test | Règle | Précondition | Action | Résultat attendu | Observé | Statut | Preuve à conserver |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T-RM-01-1 | RM-01 | Catalogue accessible | Consulter les catégories | Six catégories exactes, dont « Sandwichs » | Non renseigné | Non vérifié | Capture de la carte |
| T-RM-01-2 | RM-01 | Écran A05 ouvert | Chercher un niveau inférieur | Aucune sous-catégorie proposée | Non renseigné | Non vérifié | Capture de l'écran |
| T-RM-02-1 | RM-02 | Compte admin actif | Créer un produit avec tous les champs | Nom, description, photo, prix TTC, catégorie, ingrédients, allergènes, disponibilité enregistrés | Non renseigné | Non vérifié | Fiche produit datée |
| T-RM-02-2 | RM-02 | Produit déjà commandé | Tenter la suppression | Suppression refusée | Non renseigné | Non vérifié | Message d'erreur |
| T-RM-02-3 | RM-02 | Produit avec historique | Désactiver le produit | Historique conservé et produit absent de la vente | Non renseigné | Non vérifié | Extrait de l'historique |
| T-RM-03-1 | RM-03 | C03, A04 et C04. Menu configuré avec un burger, un accompagnement et une boisson | Composer le menu et consulter le panier | Seules les trois familles et les produits autorisés sont proposés. Le total reprend le prix défini dans A04. | Non renseigné | Non vérifié | Capture fictive du menu et du récapitulatif |
| T-RM-03-2 | RM-03 | Produit non autorisé visible | Tenter de l'ajouter au menu | Ajout refusé | Non renseigné | Non vérifié | Message d'erreur |
| T-RM-03-3 | RM-03 | Produit autorisé du menu marqué indisponible | Consulter C03 puis tenter de sélectionner le produit | Produit visible mais non sélectionnable. | Non renseigné | Non vérifié | Capture fictive de C03 |
| T-RM-04-1 | RM-04 | Produit disponible | Marquer indisponible depuis E09 | Produit toujours visible mais non commandable | Non renseigné | Non vérifié | Capture avant/après |
| T-RM-04-2 | RM-04 | Produit indisponible | Essayer de l'ajouter au panier | Ajout refusé | Non renseigné | Non vérifié | Message d'erreur |
| T-RM-04-3 | RM-04 | Produit ajouté puis indisponible | Aller au paiement | Paiement bloqué avant vérification | Non renseigné | Non vérifié | Log de contrôle serveur |

## B. Créneaux, réservation et panier

| Test | Règle | Précondition | Action | Résultat attendu | Observé | Statut | Preuve à conserver |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T-RM-05-1 | RM-05 | Horaires configurés | Créer deux périodes le même jour | Deux séries de créneaux distinctes | Non renseigné | Non vérifié | Capture de A08 |
| T-RM-05-2 | RM-05 | Jour ouvert | Déclarer une fermeture exceptionnelle | Aucun créneau sélectionnable ce jour | Non renseigné | Non vérifié | Capture de A09 |
| T-RM-05-3 | RM-05 | Créneau à 18 h | Compter les commandes | 15 commandes maximum, pas 15 clients | Non renseigné | Non vérifié | Extrait de données de test |
| T-RM-06-1 | RM-06 | Date du jour | Réserver à J+7 | Réservation acceptée | Non renseigné | Non vérifié | Capture de confirmation |
| T-RM-06-2 | RM-06 | Date du jour | Réserver à J+8 | Réservation refusée | Non renseigné | Non vérifié | Message d'erreur |
| T-RM-06-3 | RM-06 | Créneau dans moins de 30 min | Tenter la réservation classique | Refus ; parcours anti-gaspillage non concerné | Non renseigné | Non vérifié | Message d'erreur |
| T-RM-07-1 | RM-07 | Créneau choisi | Observer le récapitulatif | Compte à rebours de 10 minutes visible | Non renseigné | Non vérifié | Capture de C08 |
| T-RM-07-2 | RM-07 | Réservation avec créneau et numéro, sans encaissement | Attendre l'expiration des 10 minutes | Créneau et numéro libérés lorsque l'absence d'encaissement est établie. | Non renseigné | Non vérifié | Trace expurgée de libération des deux réservations |
| T-RM-07-3 | RM-07 | Réservation expirée | Revenir au panier | Panier conservé | Non renseigné | Non vérifié | Capture du panier |
| T-RM-07-4 | RM-07 | Créneau et numéro réservés, paiement incertain | Laisser expirer les 10 minutes pendant la vérification | Le créneau et le numéro restent réservés. Aucune confirmation ni nouvelle opération en double. | Non renseigné | Non vérifié | Trace expurgée des deux réservations et de la vérification |
| T-RM-08-1 | RM-08 | Créneau avec 15 commandes | Consulter C07 | Créneau visible mais non sélectionnable ; places restantes à 0 | Non renseigné | Non vérifié | Capture de C07 |
| T-RM-08-2 | RM-08 | Créneau complet | Choisir un autre créneau | Prochain créneau disponible proposé | Non renseigné | Non vérifié | Capture de la proposition |
| T-RM-08-3 | RM-08 | Deux créneaux suivants complets ou fermés | Chercher un créneau | Recherche poursuivie dans les horaires ouverts ; aucune liste d'attente | Non renseigné | Non vérifié | Capture de la liste |
| T-RM-09-1 | RM-09 | Aucun compte | Ajouter et modifier des produits | Panier utilisable sans connexion | Non renseigné | Non vérifié | Capture visiteur |
| T-RM-09-2 | RM-09 | Panier visiteur rempli | Se connecter | Panier conservé | Non renseigné | Non vérifié | Capture après connexion |
| T-RM-09-3 | RM-09 | Visiteur ajoute un produit | Vérifier les créneaux | Aucun créneau réservé à l'ajout | Non renseigné | Non vérifié | Extrait de données de test |
| T-RM-09-4 | RM-09 | Panier de test conservé dans le navigateur | Vérifier après dépassement de la durée de 24 h | Panier expiré. Aucun créneau ni produit réservé par le panier seul. | Non renseigné | Non vérifié | Observation datée sur données fictives |
| T-RM-10-1 | RM-10 | Panier avec 15 repas principaux | Tenter la réservation | Accepté | Non renseigné | Non vérifié | Capture du récapitulatif |
| T-RM-10-2 | RM-10 | Panier avec 16 repas principaux | Tenter la réservation | Refusé | Non renseigné | Non vérifié | Message d'erreur |
| T-RM-10-3 | RM-10 | Créneau à 14 commandes | Deux clients réservent en même temps | Une seule quinzième commande acceptée ; seizième refusée | Non renseigné | Non vérifié | Log de concurrence |

## C. Numérotation, paiement et statuts

| Test | Règle | Précondition | Action | Résultat attendu | Observé | Statut | Preuve à conserver |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T-RM-11-1 | RM-11 | Numéro 300 attribué. Le numéro 001 est libre. Passer d'un jour au suivant dans le jeu de données | Réserver une nouvelle commande avant paiement | 001 réservé. Le cycle se poursuit sans remise à zéro quotidienne. | Non renseigné | Non vérifié | Trace expurgée de numérotation |
| T-RM-11-2 | RM-11 | Deux commandes préparent un paiement au même moment | Observer les numéros réservés avant l'appel au prestataire | Deux numéros disponibles distincts sont réservés. Aucun doublon actif ou réservé. | Non renseigné | Non vérifié | Trace expurgée d'attribution |
| T-RM-11-3 | RM-11 | 300 numéros actifs ou réservés | Tenter de poursuivre vers le paiement | Blocage avant l'appel au prestataire. | Non renseigné | Non vérifié | Trace expurgée du blocage |
| T-RM-11-4 | RM-11 | Cycle revenu après 300. Le numéro 001 est actif ou réservé. | Tenter de réserver un numéro avant paiement | 001 n'est pas réattribué tant qu'il est occupé. Aucun doublon actif ou réservé. | Non renseigné | Non vérifié | Trace fictive et expurgée |
| T-RM-12-1 | RM-12 | Commande payée | Chercher une action de modification directe | Aucune modification directe possible | Non renseigné | Non vérifié | Capture de C11 |
| T-RM-12-2 | RM-12 | Commande payée avant retrait | Créer une demande d'annulation motivée | Demande enregistrée | Non renseigné | Non vérifié | Capture de C14 |
| T-RM-12-3 | RM-12 | Demande créée | Observer le statut opérationnel | Statut inchangé avant décision | Non renseigné | Non vérifié | Extrait d'historique |
| T-RM-13-1 | RM-13 | Environnement de test actif | Payer par carte bancaire | Paiement de test accepté et vérifié côté serveur | Non renseigné | Non vérifié | Reçu de test |
| T-RM-13-2 | RM-13 | Retour du navigateur sans résultat bancaire vérifié | Observer la commande et le numéro | Aucune confirmation définitive ni numéro public avant vérification côté serveur. | Non renseigné | Non vérifié | Trace serveur de test sans secret |
| T-RM-13-3 | RM-13 | Paiement par carte en environnement de test | Examiner les champs du schéma, les données persistées, les journaux et les preuves | Aucun stockage bancaire ni coordonnée bancaire complète dans les journaux et les preuves de l'application. | Non renseigné | Non vérifié | Relevé des champs contrôlés, sans valeur bancaire |
| T-RM-14-1 | RM-14 | Paiement refusé | Observer la commande | Aucune confirmation définitive ni numéro public | Non renseigné | Non vérifié | Capture de C09 |
| T-RM-14-2 | RM-14 | Paiement en cours | Double clic sur Payer | Un seul paiement et une seule commande | Non renseigné | Non vérifié | Log prestataire |
| T-RM-14-3 | RM-14 | Résultat de paiement incertain | Consulter le résultat auprès du prestataire puis rejouer la notification vérifiée | Protection du créneau et du numéro pendant la vérification. Une seule confirmation si le paiement est vérifié et la commande peut être honorée. | Non renseigné | Non vérifié | Trace expurgée de la vérification et du rejeu |
| T-RM-14-4 | RM-14 | Confirmation bancaire tardive, créneau ou repas devenu non honorable | Vérifier l'encaissement et contrôler la décision | Aucun nouveau créneau ouvert et aucune confirmation de commande impossible à honorer. Remboursement intégral à traiter si l'encaissement est confirmé. | Non renseigné | Non vérifié | Trace expurgée de vérification et d'A17 |
| T-RM-14-5 | RM-14 | Jeux séparés représentant les six situations du cycle de paiement | Comparer les états et les effets sur la commande | Seul Payé après vérification autorise une confirmation si la commande peut être honorée. Échoué et Abandonné vérifié ne la confirment pas. Incertain protège le créneau et le numéro. | Non renseigné | Non vérifié | Tableau expurgé des six états observés |
| T-RM-14-6 | RM-14 | Paiement engagé. Le client quitte le navigateur et le résultat reste incertain. | Observer l'état, le créneau et le numéro jusqu'à la vérification | La fermeture ne suffit pas à établir un abandon sans encaissement. Le créneau et le numéro restent protégés tant que le résultat est incertain. | Non renseigné | Non vérifié | Trace fictive du cycle, sans données bancaires |
| T-RM-14-7 | RM-14 | Le compte à rebours est écoulé. Le paiement incertain a maintenu le créneau et le numéro. La commande reste possible. | Recevoir puis vérifier une confirmation tardive. | Le serveur vérifie l'encaissement, le créneau et le numéro et confirme une seule fois. Le numéro réservé est attribué définitivement. | Non renseigné | Non vérifié | Chronologie et trace fictives, sans secret |
| T-RM-15-1 | RM-15 | Jeux de commande couvrant les différentes branches autorisées | Observer les transitions de commande et leur historique | Les sept statuts de commande sont couverts et les transitions observées sont horodatées côté serveur. | Non renseigné | Non vérifié | Historique fictif et expurgé |
| T-RM-15-2 | RM-15 | Repas sans cuisson | Passer de préparation à Prête | Passage direct autorisé | Non renseigné | Non vérifié | Log de statut |
| T-RM-15-3 | RM-15 | Une commande annulée après paiement et un remboursement en cours | Comparer les trois cycles | Commande Annulée, paiement Payé et remboursement Remboursement en cours peuvent coexister. | Non renseigné | Non vérifié | Capture fictive de C11 et A17 |

## D. KDS, retrait et annulation

| Test | Règle | Précondition | Action | Résultat attendu | Observé | Statut | Preuve à conserver |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T-RM-16-1 | RM-16 | Plusieurs commandes en ligne et une vente directe au comptoir | Ouvrir le KDS sur tablette | Numéros, compositions et créneaux des commandes en ligne visibles et triés. Vente directe absente. | Non renseigné | Non vérifié | Capture fictive sur tablette |
| T-RM-16-2 | RM-16 | C11 déjà ouvert. Commande En préparation, cuisson inutile | Passer à Prête dans le KDS puis observer C11 sans rechargement | Passage direct autorisé et suivi client mis à jour automatiquement. | Non renseigné | Non vérifié | Captures fictives datées |
| T-RM-16-3 | RM-16 | Commande prête | Vérifier l'envoi d'email | Email envoyé au client | Non renseigné | Non vérifié | Copie de l'email de test |
| T-RM-16-4 | RM-16 | Créneau dépassé | Observer le KDS | Retard signalé visuellement avec texte ou icône | Non renseigné | Non vérifié | Capture de E08 |
| T-RM-17-1 | RM-17 | Commande Prête | Vérifier numéro et nom puis valider | Statut Retirée et heure réelle enregistrée ; numéro libéré | Non renseigné | Non vérifié | Log de retrait |
| T-RM-17-2 | RM-17 | Deux employés valident en même temps | Double validation | Une seule validation acceptée | Non renseigné | Non vérifié | Log de concurrence |
| T-RM-17-3 | RM-17 | Retrait effectué | Comparer heure saisie et heure serveur | Heure réelle conservée | Non renseigné | Non vérifié | Extrait d'historique |
| T-RM-18-1 | RM-18 | Client connecté | Créer une demande motivée | Demande enregistrée | Non renseigné | Non vérifié | Capture de C14 |
| T-RM-18-2 | RM-18 | Commande non préparée, demande en attente et créneau encore réservable | L'administrateur accepte l'annulation | Décision tracée, une place libérée et remboursement intégral calculé pour validation. | Non renseigné | Non vérifié | Capture fictive d'A15 et trace de capacité expurgée |
| T-RM-18-3 | RM-18 | Demande en attente et commande Confirmée | L'administrateur refuse et indique le motif | Motif tracé. Le statut opérationnel et la place sont conservés. | Non renseigné | Non vérifié | Capture fictive et état de capacité expurgé |
| T-RM-18-4 | RM-18 | Demande en attente | Observer simultanément le KDS et la capacité | La demande seule ne modifie ni le statut opérationnel ni la place comptée. | Non renseigné | Non vérifié | Trace fictive du statut et de la capacité |
| T-RM-18-5 | RM-18 | Commande dont la préparation a commencé. L'administrateur accepte l'annulation. | Observer la capacité du créneau après la décision | La place reste comptabilisée. Le calcul du remboursement est distinct. | Non renseigné | Non vérifié | Trace de capacité expurgée et décision fictive |
| T-RM-18-6 | RM-18 | Commande non préparée. Créneau passé, fermé ou encore ouvert mais non réservable. Rejouer chaque cas. | L'administrateur accepte l'annulation et un autre client consulte les créneaux | Aucune place nouvelle n'est rendue réservable par l'annulation. Aucun créneau passé ou fermé ne rouvre. | Non renseigné | Non vérifié | Captures fictives des trois cas |

## E. Remboursements et anti-gaspillage

| Test | Règle | Précondition | Action | Résultat attendu | Observé | Statut | Preuve à conserver |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T-RM-19-1 | RM-19 | Annulation avant préparation | Calculer le remboursement | Remboursement intégral | Non renseigné | Non vérifié | Capture de A17 |
| T-RM-19-2 | RM-19 | Commande de 30 €, dont 10 € non préparés et 8 € récupérés par la revente | Calculer l'exemple V02, hors frais, sous réserve juridique | 18 € remboursés dans l'exemple. Les 20 € de recettes conservées avant frais, taxes et coûts ne sont pas un bénéfice. Aucune retenue n'est tenue pour juridiquement acquise. | Non renseigné | Non vérifié | Extrait de calcul fictif |
| T-RM-19-3 | RM-19 | Annulation imputable au restaurant, préparation commencée | Annuler et examiner le traitement | Remboursement intégral prévu. La place reste comptée selon RM-18. | Non renseigné | Non vérifié | Capture fictive d'A17 et capacité expurgée |
| T-RM-20-1 | RM-20 | Repas contrôlé | Publier une offre | Offre visible dans l'espace dédié | Non renseigné | Non vérifié | Capture de C17 |
| T-RM-20-2 | RM-20 | Un seul repas conforme, déjà réservé par un client ou déjà vendu | Une autre personne tente de le réserver ou l'employé modifie l'offre | Aucune autre réservation ni remise en vente simultanée du même repas. | Non renseigné | Non vérifié | Trace fictive de disponibilité et de réservation |
| T-RM-20-3 | RM-20 | Offre arrivée à l'heure limite | Observer la liste | Retrait automatique de l'offre | Non renseigné | Non vérifié | Capture avant/après |
| T-RM-20-4 | RM-20 | Recette de revente connue | Calculer le remboursement du premier client | Montant conforme et sous réserve juridique affichée | Non renseigné | Non vérifié | Extrait de calcul |
| T-RM-21-1 | RM-21 | Administrateur et employé connectés | Configurer le plafond avec chaque rôle | Le plafond est configurable par l'administrateur seul. La tentative employé est refusée. Le changement autorisé garde son auteur et son heure. | Non renseigné | Non vérifié | Capture fictive et trace de refus expurgée |
| T-RM-21-2 | RM-21 | Plafond configuré | Appliquer une remise conforme | Offre publiée | Non renseigné | Non vérifié | Capture de C18 |
| T-RM-21-3 | RM-21 | Plafond configuré | Dépasser le plafond | Remise refusée | Non renseigné | Non vérifié | Message d'erreur |
| T-RM-21-4 | RM-21 | Remises appliquées | Consulter l'historique | Auteur et heure visibles | Non renseigné | Non vérifié | Capture de A18 |
| T-RM-21-5 | RM-21 | Offre simplement consultée | Modifier son prix dans le plafond | La consultation affiche le nouveau prix. | Non renseigné | Non vérifié | Capture fictive avant et après |
| T-RM-21-6 | RM-21 | Offre dans un panier sans réservation | Modifier son prix dans le plafond puis poursuivre le parcours | Le client est informé avant application du nouveau prix au panier. | Non renseigné | Non vérifié | Capture fictive de l'information et du total |
| T-RM-21-7 | RM-21 | Offre avec réservation temporaire active | Modifier le prix affiché de l'offre | Le client conserve son prix réservé. Le repas réservé n'est pas disponible pour une seconde vente. | Non renseigné | Non vérifié | Trace expurgée du prix et de la réservation |
| T-RM-21-8 | RM-21 | Paiement de test en cours | Modifier le prix de l'offre | Le paiement conserve le prix initialement accepté. | Non renseigné | Non vérifié | Trace fictive du montant, sans coordonnées bancaires |
| T-RM-21-9 | RM-21 | Résultat bancaire incertain | Modifier l'offre et laisser expirer le compte à rebours | Le montant initial, le créneau et le numéro sont protégés pendant la vérification. Aucune remise en vente simultanée. | Non renseigné | Non vérifié | Trace fictive des protections, sans secret |
| T-RM-21-10 | RM-21 | Commande payée et vérifiée | Modifier le prix de l'offre | Le prix payé reste définitif. Le repas vendu n'est pas remis en vente simultanément. | Non renseigné | Non vérifié | Historique fictif et expurgé |
| T-RM-22-1 | RM-22 | Offre conforme publiée, repas disponible et délai de retrait encore valable | Réserver puis payer et attendre la vérification côté serveur | Le serveur attribue définitivement le numéro et passe directement la commande à Prête sans action employé ni délai minimal de 30 minutes. | Non renseigné | Non vérifié | Capture fictive de C10 et historique expurgé |
| T-RM-22-2 | RM-22 | Heure limite de retrait proche | Tenter une réservation qui dépasserait l'heure limite | Réservation refusée au-delà de l'heure limite. Une vérification bancaire ne prolonge pas le retrait. | Non renseigné | Non vérifié | Capture fictive du message et de l'heure limite |
| T-RM-22-3 | RM-22 | Commande anti-gaspillage et créneau disponible | Comparer les données avant et après paiement vérifié | Créneau compté dans la capacité. Numéro 001–300 réservé avant paiement puis attribué par le serveur. | Non renseigné | Non vérifié | Extrait fictif et expurgé |
| T-RM-23-1 | RM-23 | Montant calculable. Comptes employé et administrateur de test | Comparer le calcul puis tenter une validation avec chaque compte | Calcul automatique conforme à RM-19 et V02. Seul l'administrateur peut valider. | Non renseigné | Non vérifié | Capture fictive d'A17 et trace de refus expurgée |
| T-RM-23-2 | RM-23 | Remboursement validé par l'administrateur | Consulter le retour du prestataire de test | Exécution par le prestataire sur le moyen de paiement initial. | Non renseigné | Non vérifié | Reçu fictif expurgé |
| T-RM-23-3 | RM-23 | Remboursement en cours ou déjà confirmé par le prestataire | Soumettre une demande répétée de remboursement | Un seul remboursement. La répétition ne crée pas de seconde opération. | Non renseigné | Non vérifié | Trace expurgée des opérations |
| T-RM-23-4 | RM-23 | Échec signalé, résultat du prestataire à vérifier | Tenter une relance avant vérification puis vérifier le résultat | Aucune relance avant contrôle. Une opération déjà aboutie ou encore incertaine n'est pas répétée. | Non renseigné | Non vérifié | Trace expurgée du contrôle prestataire |
| T-RM-24-1 | RM-24 | Jeux de remboursement couvrant les différentes branches | Comparer les états affichés et leurs causes | Les sept statuts distincts sont disponibles selon leur branche. En attente de revente ou Non remboursable ne sont pas des étapes obligatoires. | Non renseigné | Non vérifié | Capture fictive d'A17 |
| T-RM-24-2 | RM-24 | Remboursement déclenché | Observer les notifications | Client notifié ; montant, motif et historique affichés | Non renseigné | Non vérifié | Copie de l'email |
| T-RM-24-3 | RM-24 | Frais non autorisés | Tenter une déduction | Aucune déduction appliquée | Non renseigné | Non vérifié | Extrait de calcul |
| T-RM-24-4 | RM-24 | Le prestataire signale un échec | Observer le statut et le traitement | Échec du remboursement. Aucun nouvel envoi automatique. La vérification du résultat précède toute relance. | Non renseigné | Non vérifié | Trace expurgée du prestataire |
| T-RM-24-5 | RM-24 | Remboursement intégral confirmé | Examiner les transitions disponibles pour ce remboursement | Aucune transition vers Non remboursable. | Non renseigné | Non vérifié | Historique fictif et expurgé |

## F. Comptes et rôles

| Test | Règle | Précondition | Action | Résultat attendu | Observé | Statut | Preuve à conserver |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T-RM-25-1 | RM-25 | Formulaire d'inscription | Remplir les sept champs obligatoires | Compte créé après vérification de l'email | Non renseigné | Non vérifié | Capture de C05 |
| T-RM-25-2 | RM-25 | Email déjà utilisé | Inscrire un second compte | Email unique refusé | Non renseigné | Non vérifié | Message d'erreur |
| T-RM-25-3 | RM-25 | CGV non cochées | Tenter l'inscription | Inscription refusée | Non renseigné | Non vérifié | Message d'erreur |
| T-RM-26-1 | RM-26 | Mot de passe de 11 caractères | Tenter l'inscription | Refus ; 12 caractères minimum | Non renseigné | Non vérifié | Message d'erreur |
| T-RM-26-2 | RM-26 | Compte de test | Échouer cinq connexions consécutives | Blocage de 15 minutes | Non renseigné | Non vérifié | Log de connexion |
| T-RM-26-3 | RM-26 | Lien de test déjà utilisé et encore dans les 30 minutes | Réutiliser ce lien | Refus car le lien est à usage unique. | Non renseigné | Non vérifié | Trace expurgée, sans lien ni jeton |
| T-RM-26-4 | RM-26 | Compte admin sans 2FA | Tenter la connexion | Refus ; 2FA obligatoire | Non renseigné | Non vérifié | Capture de A01 |
| T-RM-26-5 | RM-26 | Lien de test jamais utilisé mais âgé de plus de 30 minutes | Tenter de l'utiliser | Lien refusé car expiré. | Non renseigné | Non vérifié | Trace expurgée, sans lien ni jeton |
| T-RM-27-1 | RM-27 | Client connecté | Tenter une action Employé | Refus contrôlé côté serveur | Non renseigné | Non vérifié | Log d'accès refusé |
| T-RM-27-2 | RM-27 | Administrateur connecté | Tenter un retrait | Refus ; retrait réservé à Employé | Non renseigné | Non vérifié | Log d'accès refusé |
| T-RM-27-3 | RM-27 | Employé connecté | Tenter une décision d'annulation | Refus ; décision réservée à Administrateur | Non renseigné | Non vérifié | Log d'accès refusé |
| T-RM-27-4 | RM-27 | Deux clients fictifs avec leurs propres commandes et remboursements | Depuis le premier compte, demander les ressources de l'autre compte | Droits vérifiés côté serveur. Aucune commande ni remboursement d'un autre compte n'est accessible. | Non renseigné | Non vérifié | Trace d'accès refusé expurgée |
| T-RM-28-1 | RM-28 | Statut modifié | Ouvrir le suivi client | Notification interne visible | Non renseigné | Non vérifié | Capture de C11 |
| T-RM-28-2 | RM-28 | Commande prête | Vérifier les canaux | Email présent ; aucun SMS ni push | Non renseigné | Non vérifié | Copie de l'email |
| T-RM-28-3 | RM-28 | Envoi d'email en panne | Reprendre l'envoi | Échec visible et reprise sans doublon | Non renseigné | Non vérifié | Log d'envoi |
| T-RM-28-4 | RM-28 | Commande en ligne confirmée après paiement de test vérifié | Examiner l'email de confirmation | Email de confirmation présent pour le client concerné. | Non renseigné | Non vérifié | Copie fictive et expurgée |
| T-RM-28-5 | RM-28 | Annulation acceptée ou refusée par l'administrateur dans deux essais | Examiner l'email de décision | Le client reçoit l'email correspondant à la décision dans chaque essai. | Non renseigné | Non vérifié | Copies fictives et expurgées |

## G. Administration et gestion

| Test | Règle | Précondition | Action | Résultat attendu | Observé | Statut | Preuve à conserver |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T-RM-29-1 | RM-29 | Données de test chargées | Ouvrir A02 | Sept indicateurs visibles | Non renseigné | Non vérifié | Capture de A02 |
| T-RM-29-2 | RM-29 | Tableau de bord ouvert | Filtrer par semaine | Résultat filtré ; ventes, remboursements et frais distincts | Non renseigné | Non vérifié | Capture du filtre |
| T-RM-29-3 | RM-29 | Montants connus | Comparer les trois catégories | Aucune confusion entre ventes, remboursements et frais | Non renseigné | Non vérifié | Extrait de calcul |
| T-RM-30-1 | RM-30 | Compte admin actif | Créer un employé | Compte créé ; invitation par email prévue | Non renseigné | Non vérifié | Capture de A11 |
| T-RM-30-2 | RM-30 | Employé connecté | Désactiver le compte | Connexions et sessions existantes bloquées | Non renseigné | Non vérifié | Log de session |
| T-RM-30-3 | RM-30 | Actions employées | Consulter l'historique | Auteur et heure conservés | Non renseigné | Non vérifié | Extrait d'historique |
| T-RM-31-1 | RM-31 | Plusieurs clients de test | Rechercher un client | Résultat trouvé ; coordonnées et commandes visibles | Non renseigné | Non vérifié | Capture de A12 |
| T-RM-31-2 | RM-31 | Fiche client ouverte | Chercher un mot de passe ou une donnée bancaire | Aucun accès possible | Non renseigné | Non vérifié | Capture de A13 |
| T-RM-31-3 | RM-31 | Client fictif connecté | Demander la suppression puis faire traiter la demande par l'administrateur | Demande enregistrée et traitement tracé. Suppression ou anonymisation sous réserve des obligations de conservation applicables. | Non renseigné | Non vérifié | Capture fictive de C19 et trace expurgée |
| T-RM-31-4 | RM-31 | Comptes fictifs client, employé et administrateur | Comparer l'accès aux données et le traitement des demandes RGPD | Client limité à ses données. Employé limité à sa mission. Administrateur chargé du traitement. Aucun acteur ne modifie les droits légaux. Les opérations sensibles sont tracées. | Non renseigné | Non vérifié | Matrice des accès et trace expurgée |
| T-RM-32-1 | RM-32 | Horaires ouverts | Modifier les horaires | Créneaux recalculés | Non renseigné | Non vérifié | Capture de A08 |
| T-RM-32-2 | RM-32 | Commandes confirmées concernées | Valider la modification | Avertissement affiché à l'administrateur | Non renseigné | Non vérifié | Capture de l'avertissement |
| T-RM-32-3 | RM-32 | Fermeture imprévue | Annuler une commande payée | Remboursement intégral | Non renseigné | Non vérifié | Capture de A17 |

## H. Cas limites et protection des données

| Test | Règle | Précondition | Action | Résultat attendu | Observé | Statut | Preuve à conserver |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T-RM-33-1 | RM-33 | Créneau dépassé, repas encore conforme | Observer le suivi | Statut Prête maintenu | Non renseigné | Non vérifié | Capture de C11 |
| T-RM-33-2 | RM-33 | Client joignable | Employé signale Non récupérée | Statut enregistré avec heure | Non renseigné | Non vérifié | Log de statut |
| T-RM-33-3 | RM-33 | Repas non récupéré | Clôturer | Numéro libéré ; aucune pénalité automatique | Non renseigné | Non vérifié | Extrait de numérotation |
| T-RM-34-1 | RM-34 | Panier classique et offre anti-gaspillage | Tenter d'ajouter les deux ensemble | Refus de mélange | Non renseigné | Non vérifié | Message d'erreur |
| T-RM-34-2 | RM-34 | Panier anti-gaspillage | Ajouter un produit classique | Refus | Non renseigné | Non vérifié | Message d'erreur |
| T-RM-34-3 | RM-34 | Offre de repas préparé | Chercher une option de personnalisation | Aucune option proposée | Non renseigné | Non vérifié | Capture de C18 |
| T-RM-35-1 | RM-35 | Offre non contrôlée | Tenter la publication | Publication refusée | Non renseigné | Non vérifié | Log de contrôle |
| T-RM-35-2 | RM-35 | Heure limite dépassée | Observer l'offre | Retrait automatique ; retrait manuel possible | Non renseigné | Non vérifié | Capture avant/après |
| T-RM-35-3 | RM-35 | Commande payée. Le repas devient impropre avant retrait | Retirer l'offre et examiner le traitement de la commande | Retrait prioritaire et remboursement intégral si le repas ne peut pas être fourni. | Non renseigné | Non vérifié | Trace fictive du retrait, capture expurgée d'A17 |
| T-RM-35-4 | RM-35 | Offre à l'heure limite ou présentant un problème sanitaire pendant un paiement incertain | Retirer l'offre et poursuivre la vérification bancaire | L'offre est retirée en priorité si nécessaire. La vérification bancaire n'allonge pas le délai alimentaire, ne remet pas le repas en vente et maintient le créneau, le numéro et le montant tant que le paiement reste incertain. | Non renseigné | Non vérifié | Chronologie fictive et expurgée |
| T-RM-36-1 | RM-36 | Formulaire d'inscription avec données fictives | Inventorier les champs demandés | Seules les données prévues et nécessaires sont demandées. | Non renseigné | Non vérifié | Liste des champs, sans donnée réelle |
| T-RM-36-2 | RM-36 | Compte client | Demander la suppression | Suppression ou anonymisation selon obligations | Non renseigné | Non vérifié | Capture de C19 |
| T-RM-36-3 | RM-36 | Dossier, présentation, captures et journaux d'un essai de test | Examiner les copies qui serviront de preuves | Données fictives. Les copies écartent secrets, liens de réinitialisation, jetons, coordonnées bancaires et données personnelles réelles. | Non renseigné | Non vérifié | Liste des pièces expurgées et champs masqués |
| T-RM-36-4 | RM-36 | Parcours de test avec données fictives | Contrôler les cookies et les fonctionnalités de suivi dans le parcours | Aucun cookie publicitaire ni suivi marketing. | Non renseigné | Non vérifié | Liste expurgée des contrôles affectés |

## Confidentialité des preuves

Utiliser des données et paiements de test. Avant de joindre un journal, une capture ou un email, masquer les secrets, jetons, liens de réinitialisation, coordonnées bancaires et données personnelles réelles. Conserver les champs utiles au contrôle, par exemple l'heure et l'identifiant fictif du scénario. Consigner le résultat dans la colonne Observé uniquement après exécution.

## Vérifications transverses prévues

| V | Identifiant du contrôle | Ce qui sera vérifié | Statut |
| --- | --- | --- | --- |
| V01 | T-V01 | Trois cycles distincts. Demande d'annulation sans effet automatique. Anti-gaspillage directement Prête après paiement vérifié si le repas peut être remis. | Non vérifié |
| V02 | T-V02 | Remboursement intégral selon RM-19 et exemple partiel 30 / 10 / 8 / 0 = 18. Les recettes ne sont pas un bénéfice. Les restrictions restent soumises à vérification juridique. | Non vérifié |
| V03 | T-V03 | Numéro réservé avant paiement. Aucun doublon actif ou réservé. Blocage à 300. Maintien du numéro pendant une vérification bancaire. | Non vérifié |
| V04 | T-V04 | Quinzième place attribuée une seule fois. Place conservée pendant la vérification bancaire, une demande en attente ou refusée, et après début de préparation. Réouverture automatique interdite pour un créneau passé ou fermé. | Non vérifié |
| V05 | T-V05 | Paiement et résultat vérifiés côté serveur. Double paiement et double remboursement empêchés. Après échec du remboursement, vérification avant toute relance. | Non vérifié |
| V06 | T-V06 | Dernier repas jamais réservé ou vendu deux fois. Plafond, prix selon les six situations, heure limite, retrait sanitaire prioritaire et absence de prolongation du délai alimentaire. | Non vérifié |
| V07 | T-V07 | Rôle Employé unique, KDS limité aux commandes en ligne, suivi automatique et permissions contrôlées côté serveur. Opérations sensibles tracées. | Non vérifié |
| V08 | T-V08 | Écrans existants et limite de 42. Contrôles prévus du clavier, du focus visible, des contrastes et des annonces de statut. Prix TTC et allergènes. Preuves fictives et expurgées, réserves juridiques et sanitaires conservées. | Non vérifié |

Rappel important : « Non vérifié » signifie qu'aucune preuve d'exécution n'existe à ce jour. Ce n'est pas un échec et ce n'est pas une réussite.

## Liens utiles

- [Règles métier](../../01-Pilotage/Regles-metier.md)
- [Matrice de traçabilité](../../01-Pilotage/Matrice-tracabilite-RM-V.md)
- [Matrice des permissions](../../02-Conception/Architecture/Diagrammes/Matrice-permissions.md)
- [Zoning V2 — correspondance](../../02-Conception/Zoning/Zoning_v2_correspondance.md)
