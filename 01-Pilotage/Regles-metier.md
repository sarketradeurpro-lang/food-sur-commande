# Règles métier de Food sur commande

Version consolidée METIER-01 — 29 novembre 2026.

Projet personnel fictif réalisé dans le cadre de la formation DWWM au Centre Européen de Formation. Localisation retenue : La Réunion, France.

Ce document fait foi pour les règles fonctionnelles. Il conserve RM-01 à RM-36, V01 à V08 et DC-01 à DC-11 de METIER-01. Les précisions approuvées pour METIER-02 Lot 1 sont intégrées dans les règles concernées. Aucun choix technique et aucun code ne figurent ici.

Une règle métier est une règle du restaurant. Exemple : « 15 commandes maximum par créneau de 30 minutes ». Ce n'est pas une règle de programmation.

## Comment lire les fiches

Les douze champs sont toujours dans le même ordre : identifiant, objectif, description, acteurs, conditions, cas particuliers, justification, critères d'acceptation, scénarios de test, écrans concernés, statut de validation, réserves.

« Validée (METIER-01) » signifie : règle validée par le chef de projet et ChatGPT dans l'autorisation de la mission METIER-01 du 29 novembre 2026. Le message d'autorisation a été transmis par le chef de projet ; aucun document ChatGPT original n'est joint. Cela ne prouve pas qu'une compétence est maîtrisée par l'utilisateur.

Les scénarios de test sont **prévus**. Aucun n'a été exécuté pendant cette mission. Le détail se trouve dans [Criteres-validation-RM.md](../04-Tests-et-Validation/Tests-fonctionnels/Criteres-validation-RM.md). La correspondance avec les vérifications se trouve dans [Matrice-tracabilite-RM-V.md](Matrice-tracabilite-RM-V.md).

FONC-01 est indiquée comme validée pour l'analyse, avec réserves, dans l'autorisation METIER-01. Aucun rapport original de cette mission n'a été fourni ; aucun contenu non contrôlé n'est intégré ici.

---

## A. Catalogue et disponibilité

### RM-01 — Catégories

- Identifiant : RM-01.
- Objectif : classer les produits proposés.
- Description : six catégories initiales : Burgers, Sandwichs, Accompagnements, Boissons, Desserts et Menus. L'administrateur gère les catégories dynamiquement. Il n'y a pas de sous-catégories.
- Acteurs : administrateur (gestion), client et employé (consultation).
- Conditions : une catégorie doit exister avant l'ajout d'un produit.
- Cas particuliers : le dossier d'images porte `Sandwiches` alors que la catégorie validée s'écrit `Sandwichs`. Simple différence d'orthographe, sans modification des ressources.
- Justification : une liste courte rend la carte lisible sur mobile et facile à administrer.
- Critères d'acceptation : six catégories visibles ; aucune sous-catégorie proposée ; ajout, modification et désactivation possibles par l'administrateur.
- Scénarios de test : T-RM-01-1 consulter les six catégories ; T-RM-01-2 vérifier qu'aucun niveau inférieur n'apparaît.
- Écrans concernés : C02, A04, A05.
- Statut de validation : Validée (METIER-01).
- Réserves : orthographe du dossier d'images à signaler, sans correction pendant cette mission.

### RM-02 — Produits

- Identifiant : RM-02.
- Objectif : décrire complètement un produit vendu.
- Description : nom, description, photographie, prix TTC, catégorie, ingrédients, allergènes et disponibilité. Gestion par l'administrateur. Un produit lié à un historique de commandes est désactivé plutôt que supprimé.
- Acteurs : administrateur, client, employé.
- Conditions : prix affiché TTC ; ingrédients et allergènes renseignés pour l'information du client.
- Cas particuliers : un produit désactivé reste lisible dans l'historique des commandes.
- Justification : l'historique doit rester exact même si la carte change.
- Critères d'acceptation : tous les champs présents ; suppression refusée si un historique existe ; désactivation visible sans effacer le passé.
- Scénarios de test : T-RM-02-1 créer un produit complet ; T-RM-02-2 tenter la suppression d'un produit déjà commandé ; T-RM-02-3 désactiver ce produit.
- Écrans concernés : C02, C03, A03, A04.
- Statut de validation : Validée (METIER-01).
- Réserves : aucune.

### RM-03 — Menus personnalisables

- Identifiant : RM-03.
- Objectif : permettre la composition d'un menu.
- Description : le client compose son menu à partir des produits autorisés par l'administrateur : burger, accompagnement et boisson. Le prix du menu et les choix disponibles sont définis par l'administrateur.
- Acteurs : administrateur (choix et prix), client (composition).
- Conditions : seuls les produits autorisés peuvent être choisis.
- Cas particuliers : un produit autorisé indisponible reste visible mais ne peut pas être sélectionné (RM-04).
- Justification : le client personnalise sans changer le prix fixé par le restaurant.
- Critères d'acceptation : le menu propose uniquement les trois familles autorisées ; le prix affiché correspond à celui défini par l'administrateur.
- Scénarios de test : T-RM-03-1 composer un menu avec les trois familles ; T-RM-03-2 tenter d'ajouter un produit non autorisé ; T-RM-03-3 Consulter C03 puis tenter de sélectionner le produit.
- Écrans concernés : C02 pour consulter la carte, C03 pour composer le menu, C04 pour vérifier le récapitulatif, A03 pour lister les produits et menus, A04 pour configurer les menus, les produits autorisés et les prix.
- Statut de validation : Validée (METIER-01).
- Réserves : le nombre exact de choix par menu n'est pas chiffré dans les 36 règles.

### RM-04 — Disponibilité

- Identifiant : RM-04.
- Objectif : refléter ce que le restaurant peut réellement servir.
- Description : gestion manuelle par les employés et l'administrateur. Les produits indisponibles restent visibles mais ne peuvent pas être commandés. Contrôle de disponibilité avant paiement. Aucun système automatique de gestion des stocks alimentaires.
- Acteurs : employé, administrateur, client.
- Conditions : la disponibilité est modifiée à la main ; un nouveau contrôle est fait au moment du paiement.
- Cas particuliers : un produit ajouté au panier puis indisponible bloque le paiement.
- Justification : éviter de vendre un produit qui ne peut pas être préparé, sans masquer l'information au client.
- Critères d'acceptation : produit indisponible visible et non commandable ; paiement refusé si un produit du panier est devenu indisponible.
- Scénarios de test : T-RM-04-1 marquer un produit indisponible ; T-RM-04-2 vérifier l'affichage ; T-RM-04-3 tenter le paiement.
- Écrans concernés : C02, C03, C04, C09, E09, A03.
- Statut de validation : Validée (METIER-01).
- Réserves : aucune.

---

## B. Créneaux, réservation et panier

### RM-05 — Horaires et créneaux

- Identifiant : RM-05.
- Objectif : organiser le temps de retrait.
- Description : horaires hebdomadaires administrables, plusieurs périodes d'ouverture possibles par jour et fermetures exceptionnelles. Créneaux de 30 minutes avec 15 commandes maximum par créneau.
- Acteurs : administrateur, employé, client.
- Conditions : chaque couple date et heure possède sa propre capacité de 15 commandes.
- Cas particuliers : deux périodes dans une même journée créent deux séries de créneaux distinctes.
- Justification : la cuisine peut prévoir la charge par période.
- Critères d'acceptation : plusieurs périodes par jour enregistrées ; fermeture exceptionnelle visible ; capacité de 15 respectée sur chaque créneau.
- Scénarios de test : T-RM-05-1 créer deux périodes le même jour ; T-RM-05-2 déclarer une fermeture ; T-RM-05-3 vérifier la capacité d'un créneau.
- Écrans concernés : C07, E03, A08, A09.
- Statut de validation : Validée (METIER-01).
- Réserves : aucune.

### RM-06 — Anticipation des commandes

- Identifiant : RM-06.
- Objectif : garder un délai de préparation réaliste.
- Description : réservation jusqu'à sept jours à l'avance. Délai minimum de 30 minutes avant le début du créneau pour les commandes classiques. Respect des horaires et fermetures.
- Acteurs : client, administrateur.
- Conditions : date dans la fenêtre de sept jours ; créneau débutant au moins 30 minutes après la commande.
- Cas particuliers : l'anti-gaspillage applique un retrait immédiat sans ce délai (RM-22).
- Justification : la cuisine a besoin d'un temps minimal pour préparer.
- Critères d'acceptation : date à J+8 refusée ; créneau à moins de 30 minutes refusé ; date fermée ou passée indisponible.
- Scénarios de test : T-RM-06-1 réserver à J+7 ; T-RM-06-2 réserver à J+8 ; T-RM-06-3 réserver dans moins de 30 minutes.
- Écrans concernés : C07, A08, A09.
- Statut de validation : Validée (METIER-01).
- Réserves : aucune.

### RM-07 — Réservation temporaire

- Identifiant : RM-07.
- Objectif : bloquer une place pendant le paiement.
- Description : Réservation temporaire du créneau pendant 10 minutes, avec compte à rebours visible. Le numéro est réservé avant paiement (RM-11). Après expiration ou abandon, les deux réservations peuvent être libérées si l'absence d'encaissement est établie. Le panier est conservé à l'expiration.
- Acteurs : client, serveur (contrôle), employé.
- Conditions : La place réservée compte dans la capacité. Tant qu'un paiement incertain reste en vérification, la place et le numéro restent réservés, même après les 10 minutes (V03, V04, V05).
- Cas particuliers : L'heure limite de retrait anti-gaspillage borne la réservation proposée au client (RM-22). Une vérification bancaire ne prolonge ni cette possibilité de retrait ni la conservation alimentaire (RM-35).
- Justification : éviter qu'un client perde sa place pendant qu'il paie, tout en libérant les places abandonnées.
- Critères d'acceptation : Compte à rebours affiché. Le créneau et le numéro restent réservés si le paiement est incertain. Sans encaissement après expiration ou abandon vérifié, les deux réservations sont libérées et le panier est conservé.
- Scénarios de test : T-RM-07-1 afficher le compte à rebours ; T-RM-07-2 laisser expirer ; T-RM-07-3 vérifier le panier conservé ; T-RM-07-4 cas paiement en vérification.
- Écrans concernés : C08, C09, C10, E03.
- Statut de validation : Validée (METIER-01).
- Réserves : aucune.

### RM-08 — Créneaux complets

- Identifiant : RM-08.
- Objectif : informer sans créer de liste d'attente.
- Description : affichage des places restantes. Créneaux complets visibles mais non sélectionnables. Proposition du prochain créneau disponible. Actualisation automatique et contrôle côté serveur. Aucune liste d'attente.
- Acteurs : client, serveur.
- Conditions : le contrôle final est fait côté serveur au moment de la réservation.
- Cas particuliers : si le créneau suivant est complet ou fermé, la recherche continue dans les horaires ouverts.
- Justification : le client comprend pourquoi il ne peut pas choisir, sans être mis en attente.
- Critères d'acceptation : places restantes affichées ; créneau complet grisé ; prochain créneau disponible proposé ; aucune liste d'attente créée.
- Scénarios de test : T-RM-08-1 remplir un créneau ; T-RM-08-2 vérifier l'affichage et la proposition ; T-RM-08-3 tester deux créneaux suivants complets.
- Écrans concernés : C07, C08, E03.
- Statut de validation : Validée (METIER-01).
- Réserves : aucune.

### RM-09 — Panier

- Identifiant : RM-09.
- Objectif : permettre la préparation de la commande avant identification.
- Description : panier accessible aux visiteurs. Modification des quantités, suppression des produits et calcul du total TTC. Connexion obligatoire avant la réservation du créneau. Conservation du panier lors de la connexion. Conservation dans le navigateur pendant 24 heures maximum. Aucune réservation de produit ou de créneau au simple ajout au panier.
- Acteurs : visiteur, client.
- Conditions : ajout au panier sans compte autorisé ; réservation du créneau après connexion seulement.
- Cas particuliers : panier anti-gaspillage distinct (RM-34).
- Justification : le client peut choisir tranquillement, sans créer de blocage pour le restaurant.
- Critères d'acceptation : visiteur peut ajouter et modifier ; connexion conserve le panier ; données du navigateur expirées après 24 heures ; aucun créneau réservé à l'ajout.
- Scénarios de test : T-RM-09-1 panier visiteur ; T-RM-09-2 connexion avec panier conservé ; T-RM-09-3 vérifier l'absence de réservation après ajout ; T-RM-09-4 Vérifier après dépassement de la durée de 24 h.
- Écrans concernés : C02, C04, C05, C06, C07, C17.
- Statut de validation : Validée (METIER-01).
- Réserves : aucune.

### RM-10 — Capacité des commandes

- Identifiant : RM-10.
- Objectif : fixer la charge maximale acceptée.
- Description : maximum de 15 repas principaux par commande. Les accompagnements, boissons et desserts supplémentaires ne sont pas comptabilisés comme repas principaux. Maximum de 15 commandes par créneau de 30 minutes. Capacité maximale théorique : 225 repas principaux par créneau. Hypothèse moyenne de conception : trois repas par commande, soit 45 repas pour un créneau complet. Cette moyenne est indicative et ne constitue pas une statistique réelle. Aucune limite globale supplémentaire n'a été retenue. La capacité réelle devra être évaluée avant une mise en production.
- Acteurs : administrateur, employé, client, serveur.
- Conditions : une commande occupe une place, quel que soit le nombre de repas principaux dans la limite autorisée.
- Cas particuliers : un client ajoute 16 repas principaux -> refus ; ajoute un dessert supplémentaire -> non compté comme repas principal.
- Justification : la limite protège la cuisine tout en restant simple à expliquer.
- Critères d'acceptation : 15 repas principaux acceptés ; 16 refusés ; 15 commandes maximum par créneau ; 225 calculés ; aucune autre limite globale.
- Scénarios de test : T-RM-10-1 commande de 15 repas principaux ; T-RM-10-2 commande de 16 ; T-RM-10-3 quinzième et seizième commande sur un même créneau.
- Écrans concernés : C04, C07, C08, E03, A08.
- Statut de validation : Validée (METIER-01).
- Réserves : capacité réelle à vérifier avant exploitation commerciale ; moyenne de trois repas purement indicative (DC-07).

---

## C. Numérotation, paiement et statuts

### RM-11 — Numéros de commande

- Identifiant : RM-11.
- Objectif : identifier une commande au comptoir sans ambiguïté.
- Description : Numérotation cyclique de 001 à 300 sans remise à zéro quotidienne. Le serveur réserve le numéro avant paiement et l'attribue définitivement après paiement vérifié. Aucun doublon parmi les commandes actives ou les réservations temporaires. Identifiant interne unique et permanent. Si aucun numéro n'est disponible, le paiement est bloqué avant l'appel au prestataire. Le numéro d'une commande est libéré après retrait ou clôture définitive.
- Acteurs : serveur, employé, client.
- Conditions : cycle continu de 001 à 300, sans réinitialisation quotidienne (DC-04).
- Cas particuliers : Un résultat de paiement incertain maintient le numéro réservé jusqu'à vérification (RM-07, RM-14). En cas d'expiration ou d'abandon sans encaissement, le numéro peut être libéré selon RM-07. Le numéro 001 n'est pas réattribué s'il est encore actif ou réservé.
- Justification : un cycle de 300 évite la réutilisation rapide des numéros et limite les confusions au comptoir.
- Critères d'acceptation : Cycle continu et passage de 300 à 001 si 001 est libre. Réservation avant paiement. Aucun doublon actif ou réservé, y compris en cas de paiement incertain. Aucun paiement lancé si les 300 numéros sont occupés. Identifiant interne unique conservé.
- Scénarios de test : T-RM-11-1 passage de 300 à 001 ; T-RM-11-2 deux réservations simultanées ; T-RM-11-3 tentative quand aucun numéro n'est libre ; T-RM-11-4 Tenter de réserver un numéro avant paiement.
- Écrans concernés : C10, C11, E02, E03, E04, A06, A07.
- Statut de validation : Validée (METIER-01).
- Réserves : aucune.

### RM-12 — Modification après paiement

- Identifiant : RM-12.
- Objectif : protéger une commande déjà payée.
- Description : aucune modification directe d'une commande payée. Le client peut effectuer une demande d'annulation selon les conditions prévues.
- Acteurs : client, employé, administrateur.
- Conditions : la demande d'annulation suit le parcours RM-18.
- Cas particuliers : une demande ne change pas automatiquement le statut opérationnel (V01).
- Justification : éviter qu'une modification après encaissement désynchronise le paiement, la cuisine et le client.
- Critères d'acceptation : aucun bouton de modification directe sur une commande payée ; demande d'annulation disponible avant retrait.
- Scénarios de test : T-RM-12-1 vérifier l'absence de modification directe ; T-RM-12-2 créer une demande d'annulation ; T-RM-12-3 vérifier que le statut reste inchangé.
- Écrans concernés : C11, C14, E04, A07, A14, A15.
- Statut de validation : Validée (METIER-01).
- Réserves : aucune.

### RM-13 — Paiement

- Identifiant : RM-13.
- Objectif : encaisser avant de confirmer.
- Description : paiement intégral en ligne uniquement. Prestataire de paiement sécurisé externe. Aucune conservation des coordonnées bancaires dans l'application. Utilisation d'un environnement de paiement de test pour le projet DWWM. Le prestataire sera choisi ultérieurement. Pour notre application, le paiement se fait exclusivement en ligne par carte bancaire (DC-03).
- Acteurs : client, administrateur, prestataire externe.
- Conditions : confirmation seulement après vérification serveur du paiement. Transactions de test uniquement.
- Cas particuliers : les commandes au comptoir relèvent d'un système indépendant, sans caisse ni saisie dans notre application (DC-05).
- Justification : garder le parcours simple et ne pas stocker de données bancaires sensibles.
- Critères d'acceptation : aucun champ bancaire conservé ; environnement de test utilisé ; confirmation après vérification serveur ; aucune saisie comptoir dans l'application.
- Scénarios de test : T-RM-13-1 paiement de test réussi ; T-RM-13-2 vérification côté serveur ; T-RM-13-3 absence de stockage bancaire.
- Écrans concernés : C09, C10, A17.
- Statut de validation : Validée (METIER-01).
- Réserves : prestataire à choisir lors de l'étude technologique ; aucune conformité bancaire déclarée.

### RM-14 — Échec du paiement

- Identifiant : RM-14.
- Objectif : éviter une confirmation fausse ou double.
- Description : Les six statuts de paiement sont En attente, Paiement en cours, Payé, Échoué, Abandonné et Incertain. Aucun numéro public ni confirmation de commande sans encaissement vérifié par le serveur. Une nouvelle tentative après un échec vérifié peut avoir lieu pendant la réservation temporaire encore valable. Les confirmations répétées ne produisent ni double paiement ni seconde commande.
- Acteurs : client, serveur, prestataire, administrateur.
- Conditions : Le résultat est vérifié côté serveur auprès du prestataire. Un retour ou une fermeture du navigateur ne prouve ni un paiement réussi ni une absence d'encaissement.
- Cas particuliers : Si le résultat est incertain, conserver le créneau et le numéro durant la vérification, même après expiration du compte à rebours (RM-07, RM-11). Si une confirmation arrive tardivement, vérifier l'encaissement, le créneau, le numéro et la possibilité d'honorer la commande avant toute confirmation. Si la commande encaissée ne peut plus être honorée, déclencher le traitement d'un remboursement intégral selon RM-23, sans rouvrir un créneau passé ou fermé (RM-18, RM-35).
- Justification : une opération bancaire externe ne peut pas être garantie par une seule transaction locale (V05).
- Critères d'acceptation : Six statuts de paiement distincts. Seul Payé après vérification permet de confirmer une commande qui peut être honorée. Créneau et numéro protégés en cas d'incertitude. Aucun double paiement ni seconde confirmation. Remboursement intégral si l'encaissement est confirmé et la commande impossible à honorer.
- Scénarios de test : T-RM-14-1 paiement refusé ; T-RM-14-2 double clic sur payer ; T-RM-14-3 résultat incertain puis vérification ; T-RM-14-4 Vérifier l'encaissement et contrôler la décision ; T-RM-14-5 Comparer les états et les effets sur la commande ; T-RM-14-6 Observer l'état, le créneau et le numéro jusqu'à la vérification ; T-RM-14-7 Recevoir puis vérifier une confirmation tardive.
- Écrans concernés : C09, C10, C15, A17.
- Statut de validation : Validée (METIER-01).
- Réserves : procédure exacte dépendante du prestataire retenu.

### RM-15 — Statuts des commandes

- Identifiant : RM-15.
- Objectif : suivre la commande de bout en bout.
- Description : statuts : Confirmée, En préparation, En cuisson, Prête, Retirée, Annulée, Non récupérée. La cuisson peut être ignorée lorsqu'elle n'est pas nécessaire. Les statuts de commande, de paiement et de remboursement sont distincts. Chaque changement de statut est horodaté.
- Acteurs : employé, administrateur, client, serveur.
- Conditions : séparation des trois cycles de statuts (V01) ; horodatage serveur de chaque changement.
- Cas particuliers : Repas sans cuisson → passage direct de En préparation à Prête. Une demande d'annulation ne change pas automatiquement le statut de commande. Les transitions prévues au KDS restent possibles pour une commande payée dans les conditions de RM-16 et RM-18.
- Justification : le client, la cuisine et le comptoir doivent voir le même état, sans mélanger paiement et préparation.
- Critères d'acceptation : sept statuts de commande présents ; cuisson facultative ; horodatage visible dans l'historique ; cycles paiement et remboursement séparés.
- Scénarios de test : T-RM-15-1 vérifier les états possibles et l'horodatage des transitions ; T-RM-15-2 repas sans cuisson ; T-RM-15-3 vérifier l'indépendance des trois cycles.
- Écrans concernés : C11, C12, C15, E04, E08, A06, A07, A17.
- Statut de validation : Validée (METIER-01).
- Réserves : la charte graphique actuelle ne contient pas tous ces statuts ; adaptation à documenter pour une charte V2, à traiter sur une mission de conception distincte (DC-08).

---

## D. KDS, retrait et annulation

### RM-16 — Gestion des commandes en cuisine (KDS)

- Identifiant : RM-16.
- Objectif : afficher et faire évoluer les commandes côté cuisine.
- Description : l'espace employé fonctionne comme un écran numérique de gestion des commandes en cuisine. Compatible ordinateur et tablette tactile. Affichage simultané de plusieurs commandes, de leurs numéros, compositions et créneaux. Classement par date et créneau, avec priorité aux commandes les plus proches. Affichage des commandes du jour par défaut et consultation des commandes futures. Filtres par numéro, créneau et statut. Signalement visuel des retards. Fonctionnement : 1. confirmation automatique après paiement ; 2. l'équipier commence la préparation et actualise le statut ; 3. il indique le passage en cuisson si nécessaire ; 4. il indique que la commande est prête ; 5. l'équipier au comptoir valide le retrait. Chaque modification est enregistrée côté serveur et automatiquement répercutée dans l'espace client, sans actualisation manuelle. Email envoyé quand la commande est prête. Le client peut récupérer sa commande dès qu'elle est prête, sans attendre la fin du créneau. Un seul rôle Employé pour la cuisine et le comptoir.
- Acteurs : employé (cuisine et comptoir), client, serveur.
- Conditions : Le KDS traite uniquement les commandes en ligne. Les ventes directes au comptoir restent indépendantes (DC-05). Les changements sont enregistrés côté serveur et synchronisés automatiquement vers le client (V07).
- Cas particuliers : cuisson ignorée si inutile ; retards signalés visuellement ; plusieurs commandes affichées en parallèle.
- Justification : reproduire le fonctionnement d'un KDS tout en gardant un seul rôle opérationnel.
- Critères d'acceptation : tablette et ordinateur pris en charge ; filtres opérationnels ; cinq étapes possibles ; synchronisation sans rechargement ; email à Prête ; retrait possible avant la fin du créneau.
- Scénarios de test : T-RM-16-1 afficher plusieurs commandes ; T-RM-16-2 changer un statut et vérifier le client ; T-RM-16-3 vérifier l'email à Prête ; T-RM-16-4 signaler un retard.
- Écrans concernés : E02, E03, E04, E08, C11.
- Statut de validation : Validée (METIER-01).
- Réserves : le service d'envoi d'email n'est pas encore choisi ; aucune notification push ni SMS.

### RM-17 — Retrait

- Identifiant : RM-17.
- Objectif : remettre le repas à la bonne personne.
- Description : vérification du numéro de commande et du nom du client. Remise du repas par l'employé. Validation du retrait et enregistrement de l'heure réelle. Libération du numéro. Protection contre les doubles validations de retrait.
- Acteurs : employé au comptoir, client.
- Conditions : numéro et nom contrôlés avant remise ; opération réservée au rôle Employé (RM-27).
- Cas particuliers : deux validations simultanées -> une seule acceptée.
- Justification : éviter une remise erronée et libérer le numéro une seule fois.
- Critères d'acceptation : numéro libéré après retrait ; heure réelle enregistrée ; double validation bloquée ; statut Retirée visible côté client.
- Scénarios de test : T-RM-17-1 retrait nominal ; T-RM-17-2 double validation ; T-RM-17-3 vérification de l'heure enregistrée.
- Écrans concernés : C10, C11, E04, E08, A07.
- Statut de validation : Validée (METIER-01).
- Réserves : aucune.

### RM-18 — Demandes d'annulation

- Identifiant : RM-18.
- Objectif : traiter une demande sans rompre le circuit cuisine.
- Description : Le client peut faire une demande motivée avant le retrait, selon l'état de préparation. L'employé vérifie la situation. L'administrateur accepte ou refuse et justifie son refus. Une demande en attente ou refusée conserve la place et n'annule pas la commande.
- Acteurs : client, employé, administrateur.
- Conditions : Motif renseigné et décision réservée à l'administrateur. Une annulation acceptée avant le début de la préparation libère une place uniquement si le créneau reste réservable selon les règles applicables au parcours. Après le début de préparation, la place reste comptée.
- Cas particuliers : Un créneau passé ou fermé ne rouvre pas automatiquement. Le traitement du remboursement (RM-19, RM-23) et la libération du numéro après retrait ou clôture définitive (RM-11) suivent leurs propres règles.
- Justification : la décision appartient au restaurant, pas au seul client (V01).
- Critères d'acceptation : Décision administrative tracée et refus motivé. La place est conservée tant que la demande est en attente ou refusée. Une place peut être remise à disposition uniquement si l'annulation est acceptée avant préparation et que le créneau reste réservable. Aucun créneau passé ou fermé n'est rouvert automatiquement.
- Scénarios de test : T-RM-18-1 créer une demande ; T-RM-18-2 accepter ; T-RM-18-3 refuser avec justification ; T-RM-18-4 vérifier l'absence de changement automatique ; T-RM-18-5 Observer la capacité du créneau après la décision ; T-RM-18-6 L'administrateur accepte l'annulation et un autre client consulte les créneaux.
- Écrans concernés : C14, C11, E04, E06, A14, A15.
- Statut de validation : Validée (METIER-01).
- Réserves : conditions juridiques des refus à vérifier.

---

## E. Remboursements et anti-gaspillage

### RM-19 — Principes de remboursement

- Identifiant : RM-19.
- Objectif : décider du montant rendu au client.
- Description : Remboursement intégral si l'annulation acceptée intervient avant préparation ou si elle est imputable au restaurant. Dans le cas partiel, rembourser les repas non préparés et les montants récupérés par la revente selon les règles validées. Les retenues et le non-remboursement restent soumis à vérification juridique (DC-11).
- Acteurs : administrateur, employé, client.
- Conditions : décision d'annulation acceptée ; distinguer produits préparés et non préparés (V02).
- Cas particuliers : restaurant responsable -> remboursement intégral, même si la préparation a commencé.
- Justification : limiter le gaspillage sans pénaliser le client lorsque le tort vient du restaurant.
- Critères d'acceptation : calcul conforme à l'exemple pédagogique 30 € / 10 € / 8 € / 0 € = 18 € ; remboursement intégral si responsabilité du restaurant.
- Scénarios de test : T-RM-19-1 annulation avant préparation ; T-RM-19-2 annulation après préparation avec revente partielle ; T-RM-19-3 annulation par le restaurant.
- Écrans concernés : C14, C15, A15, A16, A17.
- Statut de validation : Validée (METIER-01).
- Réserves : conditions restrictives non définitivement validées juridiquement (DC-11).

### RM-20 — Anti-gaspillage

- Identifiant : RM-20.
- Objectif : revendre les repas non consommés.
- Description : revente des repas annulés ou non récupérés lorsque les conditions sanitaires le permettent. Offres visibles dans un espace dédié. Paiement en ligne. Gestion des quantités disponibles. Retrait automatique des offres expirées ou épuisées. Remboursement éventuel du premier client calculé selon les recettes de revente, sous réserve juridique.
- Acteurs : employé, administrateur, client.
- Conditions : Contrôle sanitaire humain avant publication (RM-35). L'offre indique une heure limite et ne peut proposer de nouveau un repas déjà réservé ou vendu simultanément (V06).
- Cas particuliers : Retirer automatiquement une offre épuisée ou expirée. En cas de problème sanitaire, retirer l'offre en priorité. La revente réelle sert au calcul prévu par RM-19 et RM-23, sous réserve juridique.
- Justification : réduire le gaspillage tout en gardant une traçabilité du premier paiement.
- Critères d'acceptation : espace dédié visible ; quantité décrémentée après vente ; offre expirée retirée ; lien avec la commande initiale conservé.
- Scénarios de test : T-RM-20-1 publier une offre ; T-RM-20-2 vendre le dernier repas ; T-RM-20-3 laisser expirer une offre ; T-RM-20-4 vérifier le calcul de remboursement.
- Écrans concernés : C01, C17, C18, E07, E10, A16.
- Statut de validation : Validée (METIER-01).
- Réserves : calcul juridique du remboursement à vérifier (V06, DC-10, DC-11).

### RM-21 — Remises anti-gaspillage

- Identifiant : RM-21.
- Objectif : fixer une limite de réduction sans chiffre imposé.
- Description : L'employé et l'administrateur peuvent publier, modifier et retirer les offres. L'administrateur seul configure le plafond maximal de remise. La remise appliquée respecte ce plafond. Aucun plafond chiffré définitif n'a été fixé. L'auteur et l'heure des changements sont conservés.
- Acteurs : employé, administrateur.
- Conditions : La consultation simple affiche le nouveau prix. Dans un panier sans réservation, le nouveau prix s'applique après information du client. Pendant une réservation temporaire active, le prix réservé est conservé. Pendant un paiement en cours, le prix initialement accepté est conservé. Si le résultat du paiement est incertain, le montant initial reste protégé durant la vérification. Une commande payée conserve son prix définitif.
- Cas particuliers : Un changement de prix ou de disponibilité ne rend pas revendable un repas déjà réservé ou vendu. Le retrait prioritaire d'une offre pour raison sanitaire suit RM-35.
- Justification : garder la souplesse pour le restaurant et garder une preuve de qui a décidé.
- Critères d'acceptation : Seul l'administrateur configure le plafond. Toute remise au-delà du plafond est refusée. L'auteur et l'heure du changement sont tracés. Le prix appliqué et l'information du client respectent l'étape du parcours. Aucun repas réservé ou vendu n'est remis en vente simultanément.
- Scénarios de test : T-RM-21-1 configurer le plafond ; T-RM-21-2 appliquer une remise conforme ; T-RM-21-3 dépasser le plafond ; T-RM-21-4 consulter l'historique ; T-RM-21-5 Modifier son prix dans le plafond ; T-RM-21-6 Modifier son prix dans le plafond puis poursuivre le parcours ; T-RM-21-7 Modifier le prix affiché de l'offre ; T-RM-21-8 Modifier le prix de l'offre ; T-RM-21-9 Modifier l'offre et laisser expirer le compte à rebours ; T-RM-21-10 Modifier le prix de l'offre.
- Écrans concernés : C18, E10, A16, A18.
- Statut de validation : Validée (METIER-01).
- Réserves : aucun pourcentage définitif n'est fixé (DC-06).

### RM-22 — Retrait anti-gaspillage

- Identifiant : RM-22.
- Objectif : écouler rapidement un repas déjà préparé.
- Description : Retrait le jour même, possible immédiatement et sans délai minimum de 30 minutes. Le serveur réserve un numéro de la plage commune 001–300 avant paiement. Dès que le paiement a été vérifié et que le repas peut être fourni, il attribue le numéro définitivement et passe la commande directement à Prête. Le créneau compte dans la capacité.
- Acteurs : serveur, employé, client.
- Conditions : La réservation proposée au client prend fin au plus tard à l'heure limite de retrait fixée par l'employé. L'heure limite et le contrôle sanitaire s'appliquent quelle que soit la durée de la vérification bancaire.
- Cas particuliers : Un paiement incertain maintient le créneau, le numéro et le montant pendant la vérification (RM-07, RM-14, RM-21), sans prolonger la possibilité de retrait, remettre le repas en vente ou prolonger sa conservation (RM-35).
- Justification : le repas existe déjà, il ne faut pas le faire attendre.
- Critères d'acceptation : Créneau compté dans la capacité. Numéro réservé avant paiement, attribué définitivement par le serveur après vérification. Passage direct à Prête pour un repas qui peut être remis. Aucun délai minimal de 30 minutes et aucune réservation au-delà de l'heure limite.
- Scénarios de test : T-RM-22-1 commande immédiate ; T-RM-22-2 réservation au-delà de l'heure limite ; T-RM-22-3 vérification de la capacité.
- Écrans concernés : C17, C18, C10, E07, E08, E10.
- Statut de validation : Validée (METIER-01).
- Réserves : aucune.

### RM-23 — Calcul des remboursements

- Identifiant : RM-23.
- Objectif : calculer sans erreur et sans doublon.
- Description : Le système calcule le montant selon RM-19 et V02. Seul l'administrateur valide le remboursement. Le prestataire de paiement l'exécute sur le moyen de paiement initial. L'employé consulte uniquement les informations nécessaires au suivi de ses missions.
- Acteurs : système, administrateur, prestataire de paiement, employé, client.
- Conditions : Calcul automatique puis validation administrative avant exécution par le prestataire. Toute restriction de remboursement reste soumise à vérification juridique.
- Cas particuliers : Après un échec, vérifier le résultat auprès du prestataire avant toute relance. Si l'opération a déjà abouti ou que son résultat reste incertain, ne pas lancer de remboursement en double (V05, T-RM-23-3).
- Justification : séparer le calcul de la décision finale réduit les erreurs.
- Critères d'acceptation : Calcul cohérent avec RM-19 et V02. Validation réservée à l'administrateur. Exécution sur le moyen de paiement initial. Vérification avant toute relance. Aucun double remboursement.
- Scénarios de test : T-RM-23-1 calcul partiel ; T-RM-23-2 validation admin ; T-RM-23-3 double tentative de remboursement ; T-RM-23-4 Tenter une relance avant vérification puis vérifier le résultat.
- Écrans concernés : C15, A15, A17.
- Statut de validation : Validée (METIER-01).
- Réserves : restrictions légales à vérifier (DC-11).

### RM-24 — Suivi des remboursements et frais

- Identifiant : RM-24.
- Objectif : rendre le suivi lisible et honnête.
- Description : statuts distincts : En attente de revente, En attente de validation, Remboursement en cours, Remboursée intégralement, Remboursée partiellement, Non remboursable, Échec du remboursement. Affichage du montant, du motif et de l'historique. Notification du client lorsque le remboursement est déclenché. Prise en compte des frais supplémentaires réellement supportés par le restaurant uniquement si leur déduction est légalement autorisée. Aucun supplément bancaire ajouté au prix affiché au client. Aucune déduction arbitraire. Les délais bancaires dépendent du prestataire.
- Acteurs : administrateur, employé, client, prestataire.
- Conditions : statut de remboursement séparé du statut de commande et du statut de paiement (V01).
- Cas particuliers : Un remboursement intégral réussi ne peut pas devenir Non remboursable. Toute limitation de remboursement et toute retenue restent soumises à vérification juridique. Aucun délai bancaire n'est garanti par l'application.
- Justification : le client doit voir ce qui est réellement remboursé, sans surprise tarifaire.
- Critères d'acceptation : Sept statuts distincts, montant, motif et historique. Aucun passage de Remboursée intégralement à Non remboursable. Aucun supplément bancaire dans le prix ni déduction arbitraire. Échec traité selon RM-23.
- Scénarios de test : T-RM-24-1 parcours des sept statuts ; T-RM-24-2 notification client ; T-RM-24-3 tentative de déduction non autorisée ; T-RM-24-4 échec bancaire ; T-RM-24-5 Examiner les transitions disponibles pour ce remboursement.
- Écrans concernés : C15, C12, A17, A19.
- Statut de validation : Validée (METIER-01).
- Réserves : légalité des retenues non établie ; charte graphique actuelle incomplète pour ces statuts (DC-08, DC-11).

---

## F. Comptes et rôles

### RM-25 — Inscription

- Identifiant : RM-25.
- Objectif : créer un compte client minimal.
- Description : informations obligatoires : nom, prénom, email unique, téléphone, mot de passe, confirmation du mot de passe, acceptation des CGV. Vérification de l'email. Inscription gratuite. Aucune adresse postale ou bancaire nécessaire.
- Acteurs : visiteur, client, serveur.
- Conditions : email unique et vérifié ; CGV acceptées.
- Cas particuliers : aucun compte public pour employé ou administrateur (RM-26).
- Justification : demander seulement l'utile, conformément à la minimisation des données (RM-36).
- Critères d'acceptation : sept informations obligatoires ; email unique vérifié ; inscription gratuite ; pas de champ postal ou bancaire.
- Scénarios de test : T-RM-25-1 inscription complète ; T-RM-25-2 email déjà utilisé ; T-RM-25-3 CGV non acceptées.
- Écrans concernés : C05, C06, C16, A12, A13.
- Statut de validation : Validée (METIER-01).
- Réserves : aucune.

### RM-26 — Sécurité des comptes

- Identifiant : RM-26.
- Objectif : protéger l'accès aux comptes.
- Description : mot de passe de 12 caractères minimum. Hachage sécurisé. Blocage temporaire de 15 minutes après cinq tentatives de connexion échouées consécutives. Réinitialisation par email avec lien à usage unique valable 30 minutes. Double authentification obligatoire pour les administrateurs. Déconnexion accessible. Aucune inscription publique pour les employés et administrateurs.
- Acteurs : client, employé, administrateur.
- Conditions : mot de passe haché ; lien de réinitialisation à usage unique.
- Cas particuliers : cinquième échec consécutif -> blocage de 15 minutes ; lien expiré après 30 minutes.
- Justification : limiter les accès non autorisés sans compliquer inutilement le client.
- Critères d'acceptation : moins de 12 caractères refusé ; blocage après cinq échecs ; lien unique et expiré ; 2FA admin obligatoire ; déconnexion présente.
- Scénarios de test : T-RM-26-1 mot de passe court ; T-RM-26-2 cinq échecs puis blocage ; T-RM-26-3 réutilisation d'un lien ; T-RM-26-4 connexion admin sans 2FA ; T-RM-26-5 Tenter de l'utiliser.
- Écrans concernés : C05, C06, C13, C16, E01, A01.
- Statut de validation : Validée (METIER-01).
- Réserves : choix techniques de hachage et de 2FA renvoyés à l'étude technologique.

### RM-27 — Rôles et permissions

- Identifiant : RM-27.
- Objectif : donner à chacun les droits nécessaires et seulement ceux-là.
- Description : Trois rôles fixes : Client, Employé et Administrateur. Le visiteur n'est pas connecté. Client : catalogue, panier, commandes et remboursements personnels, paiement, suivi et demandes d'annulation. Employé : commandes en ligne nécessaires à ses missions, préparation, cuisson, retrait, disponibilité, signalements et offres anti-gaspillage dans le plafond. Administrateur : catalogue, horaires, comptes, statistiques financières, plafond des remises, décisions d'annulation, validation des remboursements et traitement des demandes RGPD. Les opérations de préparation et de retrait sont réservées à l'Employé. Contrôle des permissions côté serveur. Aucun rôle personnalisé supplémentaire.
- Acteurs : visiteur, client, employé, administrateur, serveur.
- Conditions : vérification des droits à chaque action sensible, côté serveur (V07).
- Cas particuliers : l'administrateur ne prépare pas et ne valide pas le retrait ; un seul rôle Employé pour cuisine et comptoir.
- Justification : réduire les risques d'accès indu et simplifier les explications devant le jury.
- Critères d'acceptation : trois rôles et visiteur ; matrice des permissions respectée ; contrôle serveur systématique ; historique des actions sensibles conservé.
- Scénarios de test : T-RM-27-1 client tente une action employé ; T-RM-27-2 admin tente un retrait ; T-RM-27-3 employé tente une décision d'annulation ; T-RM-27-4 Depuis le premier compte, demander les ressources de l'autre compte.
- Écrans concernés : tous les écrans ; détail dans [Matrice-permissions.md](../02-Conception/Architecture/Diagrammes/Matrice-permissions.md).
- Statut de validation : Validée (METIER-01).
- Réserves : aucune.

### RM-28 — Notifications

- Identifiant : RM-28.
- Objectif : informer au bon moment.
- Description : notifications dans l'application pour les changements de statut. Emails pour les confirmations, commandes prêtes, décisions d'annulation et remboursements. Aucun SMS, notification push ou système de messagerie instantanée.
- Acteurs : client, serveur, employé.
- Conditions : changement de statut enregistré côté serveur ; email envoyé quand la commande est prête.
- Cas particuliers : panne d'envoi -> action reproductible sans créer de doublon ; aucun canal supplémentaire autorisé.
- Justification : deux canaux suffisent et restent simples à expliquer et à tester.
- Critères d'acceptation : notification interne visible ; email à Prête ; absence de SMS et de push ; échec d'envoi visible et reprenable.
- Scénarios de test : T-RM-28-1 changement de statut visible ; T-RM-28-2 email à Prête ; T-RM-28-3 panne d'envoi puis reprise ; T-RM-28-4 Examiner l'email de confirmation ; T-RM-28-5 Examiner l'email de décision.
- Écrans concernés : C10, C11, C15, E04, A17.
- Statut de validation : Validée (METIER-01).
- Réserves : service d'email à choisir ultérieurement ; aucune conformité technique déclarée.

---

## G. Administration et gestion

### RM-29 — Tableau de bord administrateur

- Identifiant : RM-29.
- Objectif : donner une vision financière simple.
- Description : indicateurs : chiffre d'affaires, nombre de commandes, commandes en cours, commandes annulées, remboursements, repas sauvés du gaspillage, évolution des ventes. Filtres par jour, semaine, mois et année. Distinction entre ventes, remboursements et frais. Aucun logiciel de comptabilité intégré.
- Acteurs : administrateur.
- Conditions : sources distinctes pour ventes, remboursements et frais.
- Cas particuliers : frais non légalement déductibles non intégrés comme retenue (RM-24).
- Justification : éviter de confondre encaissement et montant réellement conservé.
- Critères d'acceptation : sept indicateurs présents ; quatre filtres ; trois catégories distinctes ; aucun module comptable.
- Scénarios de test : T-RM-29-1 consulter les indicateurs ; T-RM-29-2 filtrer par semaine ; T-RM-29-3 comparer ventes et remboursements.
- Écrans concernés : A02, A20.
- Statut de validation : Validée (METIER-01).
- Réserves : aucune.

### RM-30 — Gestion des employés

- Identifiant : RM-30.
- Objectif : gérer les comptes du personnel.
- Description : création, consultation, modification, activation et désactivation des comptes par l'administrateur. Invitation ou réinitialisation du mot de passe par email. Blocage des connexions et sessions existantes en cas de désactivation. Conservation de l'historique des actions. Aucune gestion des salaires, contrats ou congés.
- Acteurs : administrateur, employé.
- Conditions : aucun compte employé public (RM-26).
- Cas particuliers : désactivation -> sessions existantes bloquées ; historique conservé.
- Justification : garder la maîtrise des accès opérationnels.
- Critères d'acceptation : cinq opérations possibles ; invitation par email ; sessions bloquées après désactivation ; historique conservé.
- Scénarios de test : T-RM-30-1 créer un employé ; T-RM-30-2 désactiver ; T-RM-30-3 vérifier le blocage de session.
- Écrans concernés : A10, A11.
- Statut de validation : Validée (METIER-01).
- Réserves : aucune.

### RM-31 — Gestion des clients

- Identifiant : RM-31.
- Objectif : consulter les clients sans accéder à leurs secrets.
- Description : L'administrateur recherche les clients, consulte les données nécessaires à la gestion, active ou désactive les comptes et traite les demandes RGPD. Le client consulte et modifie ses propres données dans les limites autorisées et peut demander la suppression de son compte. L'employé accède seulement aux informations nécessaires à ses missions. Aucun acteur ne peut modifier les droits légaux ni consulter un mot de passe ou des coordonnées bancaires complètes. Aucun programme de fidélité.
- Acteurs : administrateur, client.
- Conditions : Suppression ou anonymisation selon les obligations applicables. Durées de conservation à définir. Journalisation des opérations sensibles (RM-36, DC-09).
- Cas particuliers : compte désactivé -> historique conservé selon les durées légales à vérifier.
- Justification : répondre aux droits des personnes sans exposer de données inutiles.
- Critères d'acceptation : Droits limités au rôle et aux données autorisées. Demande de suppression accessible au client et traitée par l'administrateur. Aucune consultation de mots de passe ou de coordonnées bancaires complètes. Aucune fidélité.
- Scénarios de test : T-RM-31-1 rechercher un client ; T-RM-31-2 tenter de lire un mot de passe ; T-RM-31-3 demander la suppression ; T-RM-31-4 Comparer l'accès aux données et le traitement des demandes RGPD.
- Écrans concernés : C13, C19, A12, A13, A19.
- Statut de validation : Validée (METIER-01).
- Réserves : durées légales de conservation à vérifier ultérieurement (DC-09).

### RM-32 — Modification des horaires

- Identifiant : RM-32.
- Objectif : gérer les changements d'ouverture sans perdre les commandes payées.
- Description : actualisation des créneaux après modification des horaires. Aucune nouvelle commande pendant les fermetures. Maintien par défaut des commandes déjà payées. Avertissement à l'administrateur lorsqu'une modification affecte des commandes confirmées. Remboursement intégral en cas d'annulation liée à une fermeture imprévue.
- Acteurs : administrateur, employé, client.
- Conditions : avertissement avant validation d'un changement sensible.
- Cas particuliers : fermeture imprévue -> commandes payées maintenues par défaut ou remboursées intégralement si annulées.
- Justification : ne pas pénaliser un client qui a déjà payé.
- Critères d'acceptation : créneaux recalculés ; fermeture bloquante pour les nouvelles commandes ; avertissement affiché ; remboursement intégral en cas d'annulation liée.
- Scénarios de test : T-RM-32-1 modifier les horaires ; T-RM-32-2 vérifier l'avertissement ; T-RM-32-3 fermer imprévu puis annuler.
- Écrans concernés : C07, E03, A08, A09, A17.
- Statut de validation : Validée (METIER-01).
- Réserves : aucune.

---

## H. Cas limites, sécurité alimentaire et données

### RM-33 — Commandes non récupérées

- Identifiant : RM-33.
- Objectif : traiter un repas non retiré.
- Description : maintien du statut Prête tant que la conservation est acceptable. Possibilité de contacter le client. Signalement du statut Non récupérée par l'employé. Revente éventuelle si les conditions sanitaires le permettent. Clôture et libération du numéro. Aucune pénalité supplémentaire ni suspension automatique.
- Acteurs : employé, client, administrateur.
- Conditions : contrôle sanitaire humain avant revente (RM-35).
- Cas particuliers : contact du client sans sanction automatique ; numéro libéré seulement après clôture.
- Justification : garder le repas disponible le plus longtemps possible, sans punir le client.
- Critères d'acceptation : statut Prête maintenu ; passage à Non récupérée par l'employé ; numéro libéré après clôture ; aucune pénalité.
- Scénarios de test : T-RM-33-1 dépassement de créneau sans retrait ; T-RM-33-2 signalement ; T-RM-33-3 clôture et libération.
- Écrans concernés : C11, E04, E08, E10, A07.
- Statut de validation : Validée (METIER-01).
- Réserves : durée de conservation acceptable à préciser par le restaurant (DC-10).

### RM-34 — Séparation des paniers

- Identifiant : RM-34.
- Objectif : ne pas mélanger deux circuits de vente.
- Description : les commandes classiques et anti-gaspillage sont distinctes. Aucun mélange dans une même commande. Aucune personnalisation des repas anti-gaspillage déjà préparés.
- Acteurs : client, employé.
- Conditions : panier dédié aux offres anti-gaspillage.
- Cas particuliers : un plat classique ne peut pas être ajouté à un panier anti-gaspillage, et inversement.
- Justification : le repas anti-gaspillage existe déjà ; la personnalisation n'est plus possible.
- Critères d'acceptation : deux paniers distincts ; aucun mélange ; aucune option de personnalisation sur une offre.
- Scénarios de test : T-RM-34-1 ajouter une offre et un plat classique ; T-RM-34-2 vérifier le refus ; T-RM-34-3 vérifier l'absence d'options sur l'offre.
- Écrans concernés : C04, C17, C18, E10.
- Statut de validation : Validée (METIER-01).
- Réserves : aucune.

### RM-35 — Sécurité alimentaire

- Identifiant : RM-35.
- Objectif : ne revendre qu'un repas sûr.
- Description : L'employé contrôle le repas avant publication et définit l'heure limite de retrait, affichée au client. Retrait automatique des offres expirées et retrait manuel possible. En cas de problème sanitaire, retirer l'offre en priorité. Une vérification bancaire ne prolonge pas la durée de conservation alimentaire. Si une commande payée ne peut être honorée, le remboursement est intégral selon RM-23. Le restaurant reste responsable du contrôle sanitaire. L'application ne gère pas de traçabilité sanitaire complexe.
- Acteurs : employé, client, restaurant.
- Conditions : validation humaine avant publication ; heure limite non dépassée (DC-10).
- Cas particuliers : offre expirée retirée automatiquement ; retrait manuel possible par l'employé ; remboursement intégral si le repas n'est plus sûr.
- Justification : garder la responsabilité du contrôle auprès du restaurant, sans simuler une traçabilité complexe.
- Critères d'acceptation : Aucune publication sans contrôle humain. Heure limite affichée et offre retirée à l'expiration ou en priorité en cas de problème sanitaire. Aucune prolongation de conservation pendant une vérification bancaire. Remboursement intégral si le repas payé ne peut être fourni.
- Scénarios de test : T-RM-35-1 publier sans contrôle ; T-RM-35-2 dépasser l'heure limite ; T-RM-35-3 repas non sûr après paiement ; T-RM-35-4 Retirer l'offre et poursuivre la vérification bancaire.
- Écrans concernés : C18, E07, E10, A16, A17.
- Statut de validation : Validée (METIER-01).
- Réserves : obligations sanitaires à vérifier ; aucune certification sanitaire déclarée (DC-10).

### RM-36 — Protection des données

- Identifiant : RM-36.
- Objectif : collecter seulement le nécessaire.
- Description : Collecter le minimum nécessaire. Le client consulte et modifie ses données dans les limites autorisées et peut demander la suppression de son compte. L'administrateur traite les demandes. L'employé accède seulement aux informations nécessaires à ses missions. Aucun acteur ne peut modifier les droits légaux. Journaliser les opérations sensibles. Prévoir une politique de confidentialité et des CGV. Aucun stockage bancaire, cookie publicitaire ou suivi marketing. Utiliser des données fictives et des preuves expurgées pour le développement, les tests, le dossier et le jury.
- Acteurs : client, employé, administrateur, prestataires.
- Conditions : Accès restreint selon RM-27 et RM-31. Durées de conservation et base légale à définir selon les obligations applicables (DC-09).
- Cas particuliers : Suppression ou anonymisation sous réserve des obligations légales de conservation. La copie de preuve écarte les données personnelles réelles, les secrets, les liens de réinitialisation, les jetons et les coordonnées bancaires.
- Justification : protéger les personnes et rendre le dossier présentable sans exposer de données personnelles.
- Critères d'acceptation : Champs minimaux, politique de confidentialité et CGV prévues. Accès et opérations sensibles tracés. Aucun stockage bancaire ni suivi publicitaire ou marketing. Données fictives et preuves expurgées.
- Scénarios de test : T-RM-36-1 vérifier les champs collectés ; T-RM-36-2 demander la suppression ; T-RM-36-3 vérifier les données fictives et les preuves expurgées ; T-RM-36-4 Contrôler les cookies et les fonctionnalités de suivi dans le parcours.
- Écrans concernés : C05, C13, C19, A12, A13, A19.
- Statut de validation : Validée (METIER-01).
- Réserves : durées légales de conservation et base légale à vérifier ; aucune conformité RGPD déclarée acquise (DC-09).

---

## Vérifications fonctionnelles V01 à V08

Ces huit vérifications sont des points de contrôle transverses. Elles sont détaillées dans [Criteres-validation-RM.md](../04-Tests-et-Validation/Tests-fonctionnels/Criteres-validation-RM.md) et reliées aux règles dans [Matrice-tracabilite-RM-V.md](Matrice-tracabilite-RM-V.md).

| ID | Vérification | Ce qui est contrôlé | Règles principales |
| --- | --- | --- | --- |
| V01 | Cycle de vie | Statuts de commande, paiement et remboursement séparés. Demande d'annulation sans effet automatique. Anti-gaspillage directement Prête après paiement vérifié si le repas peut être remis. | RM-12, RM-15, RM-18, RM-22, RM-23, RM-24, RM-33 |
| V02 | Remboursements partiels | Remboursement intégral selon RM-19. Montants partiels selon les repas non préparés et la revente. Exemple 30 / 10 / 8 / 0 = 18. Les recettes conservées ne sont pas un bénéfice. Restrictions réservées. | RM-19, RM-20, RM-23, RM-24 |
| V03 | Numérotation | Cycle 001–300 continu, numéro réservé avant paiement, aucun doublon actif ou réservé. Blocage avant prestataire si aucun numéro libre. Numéro maintenu pendant la vérification bancaire. | RM-07, RM-11, RM-14, RM-17, RM-22 |
| V04 | Réservations simultanées | Une seule attribution de la dernière place. Créneau conservé pendant le paiement incertain ou une demande d'annulation en attente ou refusée. Annulation acceptée avant préparation : place libérée seulement si le créneau reste réservable. Après début de préparation, place conservée. | RM-05, RM-06, RM-07, RM-08, RM-10, RM-11, RM-14, RM-18, RM-22, RM-32 |
| V05 | Paiements | Vérification serveur auprès du prestataire. Protection contre les paiements et remboursements en double. Confirmation tardive contrôlée. Vérification après échec du remboursement avant toute relance. | RM-04, RM-07, RM-11, RM-13, RM-14, RM-21, RM-22, RM-23 |
| V06 | Anti-gaspillage | Aucune réservation ou vente simultanée du même repas. Plafond de remise et prix selon les six situations. Heure limite, retrait sanitaire prioritaire et aucune prolongation de conservation pendant la vérification bancaire. | RM-07, RM-14, RM-20, RM-21, RM-22, RM-34, RM-35 |
| V07 | Permissions et KDS | Droits vérifiés côté serveur et opérations sensibles tracées. Rôle Employé unique, KDS réservé aux commandes en ligne et suivi client automatique. Accès aux données selon le rôle. | RM-16, RM-17, RM-21, RM-23, RM-26, RM-27, RM-28, RM-30, RM-31, RM-36 |
| V08 | Conformité et zoning | 42 écrans visés (18 client, 7 employé, 17 admin), sans nouvel écran dans ce lot. WCAG 2.2 AA visé, prix TTC, ingrédients et allergènes, preuves fictives et expurgées. Réserves juridiques, sanitaires et de protection des données conservées. | RM-01, RM-02, RM-03, RM-09, RM-13, RM-24, RM-25, RM-29, RM-31, RM-32, RM-35, RM-36 |

Exemple pédagogique pour V02, hors frais : commande 30 €, produit non préparé 10 € remboursés, produit revendu 8 € remboursés, produit préparé non revendu 0 €, total remboursé 18 €, recettes conservées 20 € avant frais, taxes et coûts. Ces 20 € ne sont pas un bénéfice.

---

## Décisions complémentaires DC-01 à DC-11

| ID | Décision définitive | Règles concernées | Statut |
| --- | --- | --- | --- |
| DC-01 | Projet personnel fictif, formation DWWM au Centre Européen de Formation | Contexte du dossier et de l'oral | Validée (METIER-01) |
| DC-02 | La Réunion, France | RM-36, points juridiques | Validée (METIER-01) |
| DC-03 | Paiement en ligne par carte bancaire uniquement, prestataire externe à choisir, transactions de test | RM-13, RM-14 | Validée (METIER-01) |
| DC-04 | Cycle continu 001-300, sans réinitialisation quotidienne, aucun doublon actif | RM-11 | Validée (METIER-01) |
| DC-05 | Application réservée aux commandes en ligne ; comptoir indépendant, au moins un cuisinier dédié ; pas de caisse ni de saisie comptoir dans l'application | RM-13, RM-16, RM-27 | Validée (METIER-01) |
| DC-06 | Plafond de remise configurable par l'administrateur, aucun pourcentage imposé, employé dans la limite | RM-21 | Validée (METIER-01) |
| DC-07 | 15 commandes / 15 repas principaux / 225 théoriques ; aucune limite supplémentaire ; capacité réelle à vérifier | RM-10 | Validée (METIER-01) |
| DC-08 | Conserver les originaux ; documenter les adaptations zoning V2 et, si nécessaire, charte V2 ; ne pas les réaliser pendant cette mission | RM-15, RM-24 | Validée (METIER-01) |
| DC-09 | RGPD : minimisation, droits, suppression et anonymisation ; durées légales à vérifier | RM-25, RM-31, RM-36 | Validée (METIER-01) |
| DC-10 | Sécurité alimentaire : contrôle humain, heure limite, retrait automatique, remboursement intégral si repas non sûr ; obligations à vérifier | RM-20, RM-33, RM-35 | Validée (METIER-01) |
| DC-11 | Remboursements complets, partiels et retenues éventuelles ; toute restriction soumise à légalité ; aucune conformité déclarée | RM-19, RM-23, RM-24 | Validée (METIER-01) |

---

## Points encore ouverts

Ces points ne sont pas des décisions. Ils doivent être traités dans une mission distincte.

| Sujet | État |
| --- | --- |
| Prestataire de paiement et intégration de test | À décider lors de l'étude technologique |
| Durées légales de conservation et base légale des données | À vérifier |
| Légalité des retenues et restrictions de remboursement | À vérifier, aucune conformité déclarée |
| Obligations sanitaires exactes et durée de conservation acceptable | À vérifier auprès du restaurant |
| Capacité réelle de production avant exploitation commerciale | À évaluer |
| Adaptation visuelle charte V2 pour Non récupérée et les statuts de remboursement | À documenter, non à réaliser ici |
| Nombre exact de choix par menu personnalisé | À préciser si nécessaire |
| Rapports originaux ORG-01 et FONC-01, document ChatGPT original | Non fournis, non reconstitués |

## Liens utiles

- [Cahier des charges](CAHIER_DES_CHARGES.md)
- [Matrice de traçabilité](Matrice-tracabilite-RM-V.md)
- [Matrice des permissions](../02-Conception/Architecture/Diagrammes/Matrice-permissions.md)
- [Critères de validation](../04-Tests-et-Validation/Tests-fonctionnels/Criteres-validation-RM.md)
- [Zoning V2 — correspondance](../02-Conception/Zoning/Zoning_v2_correspondance.md)
- [Journal des décisions](Journal-des-decisions.md)
