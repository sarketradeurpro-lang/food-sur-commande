# Application de commande de repas — Food sur commande

Version consolidée METIER-01, complétée par METIER-02 · Lot 1.

Projet personnel fictif réalisé dans le cadre de la formation DWWM au Centre Européen de Formation. Localisation retenue : La Réunion, France. Le nom « Food sur commande » reste validé.

Ce cahier des charges reprend les décisions définitives de l'autorisation METIER-01. La source détaillée des règles est [Regles-metier.md](Regles-metier.md) : 36 règles RM-01 à RM-36, 8 vérifications V01 à V08 et 11 décisions complémentaires DC-01 à DC-11. Aucun choix technique, aucun code, aucune installation et aucune base de données ne figurent ici.

Petit vocabulaire : une règle métier est une règle du restaurant. Exemple : « 15 commandes maximum par créneau de 30 minutes ». Ce n'est pas une règle de programmation.

## Besoin exprimé

Le client choisit des repas, réserve une heure de retrait, paie en ligne puis vient chercher sa commande. Le restaurant limite le nombre de commandes par créneau et suit la préparation jusqu'au retrait. En cas d'annulation, le restaurant peut revendre un repas encore sûr et rembourser selon des règles explicitement réservées.

## Périmètre de l'application

L'application gère **exclusivement les commandes en ligne**. Les commandes au comptoir utilisent un système indépendant, avec au moins un cuisinier dédié. Aucun logiciel de caisse et aucune saisie des commandes au comptoir ne sont intégrés dans notre application (DC-05).

Le parcours en ligne se termine par un retrait au restaurant. Aucune livraison n'est prévue dans les règles validées.

## Règles fonctionnelles définitives

### Catalogue et disponibilité

- Six catégories initiales : Burgers, Sandwichs, Accompagnements, Boissons, Desserts, Menus. Aucune sous-catégorie. L'administrateur gère les catégories (RM-01).
- Chaque produit contient nom, description, photographie, prix TTC, catégorie, ingrédients, allergènes et disponibilité. Un produit lié à un historique est désactivé, pas supprimé (RM-02).
- Le client compose son menu à partir des produits autorisés par l'administrateur : burger, accompagnement et boisson (RM-03).
- La disponibilité est gérée manuellement par les employés et l'administrateur. Un produit indisponible reste visible mais n'est pas commandable. Un contrôle est refait avant paiement (RM-04).

### Créneaux, réservation et panier

- Horaires hebdomadaires administrables, plusieurs périodes possibles par jour et fermetures exceptionnelles. Créneaux de 30 minutes (RM-05).
- Réservation jusqu'à sept jours à l'avance, avec un délai minimum de 30 minutes avant le début du créneau pour une commande classique (RM-06).
- Réservation temporaire du créneau de 10 minutes avec compte à rebours. Le numéro est réservé avant paiement. Si le paiement est incertain, le créneau et le numéro restent réservés pendant la vérification, même après l'expiration du compte à rebours. Sans encaissement après expiration ou abandon vérifié, les deux réservations sont libérées. Le panier est conservé (RM-07, RM-11, RM-14).
- Créneaux complets visibles mais non sélectionnables. Places restantes affichées et prochain créneau disponible proposé. Aucune liste d'attente (RM-08).
- Panier accessible aux visiteurs. Connexion obligatoire avant la réservation du créneau, pas avant le simple ajout au panier. Conservation du panier pendant 24 heures maximum dans le navigateur (RM-09).
- Maximum 15 commandes par créneau et 15 repas principaux par commande, soit 225 repas principaux théoriques. Aucune autre limite globale. La capacité réelle est à évaluer avant exploitation commerciale (RM-10, DC-07).

### Numérotation, paiement et statuts

- Numérotation cyclique continue de 001 à 300, sans réinitialisation quotidienne. Numéro réservé avant paiement, attribué définitivement après vérification. Aucun doublon actif. Blocage avant paiement si aucun numéro n'est libre (RM-11, DC-04).
- Aucune modification directe d'une commande payée. Le client passe par une demande d'annulation motivée (RM-12).
- Paiement intégral en ligne par carte bancaire uniquement. Prestataire sécurisé externe à choisir plus tard. Environnement de test obligatoire pour le projet DWWM. Aucune coordonnée bancaire conservée dans l'application (RM-13, DC-03).
- Six statuts de paiement : En attente, Paiement en cours, Payé, Échoué, Abandonné et Incertain. Seul un paiement vérifié côté serveur permet de confirmer la commande et d'attribuer définitivement son numéro. Une confirmation tardive exige de revérifier la capacité, le numéro et la possibilité d'honorer la commande. Si elle est encaissée et ne peut être honorée, le remboursement est intégral (RM-14, RM-23).
- Sept statuts de commande : Confirmée, En préparation, En cuisson, Prête, Retirée, Annulée, Non récupérée. La cuisson peut être ignorée. Les statuts de commande, paiement et remboursement sont séparés et horodatés (RM-15).

### KDS, retrait et annulation

- L'espace employé fonctionne comme un KDS, utilisable sur ordinateur et tablette tactile. Plusieurs commandes affichées, classées par date et créneau avec priorité aux plus proches. Filtres par numéro, créneau et statut. Retards signalés. Un seul rôle Employé pour la cuisine et le comptoir (RM-16).
- Les cinq étapes sont : confirmation après paiement vérifié, préparation, cuisson si nécessaire, passage à Prête avec email, validation du retrait avec heure réelle. Chaque action est enregistrée côté serveur et répercutée automatiquement dans l'espace client (RM-16, V07).
- Le client peut retirer sa commande dès qu'elle est prête, sans attendre la fin du créneau. Retrait après vérification du numéro et du nom. La cuisson peut être sautée et le suivi client s'actualise automatiquement (RM-16, RM-17).
- Demande motivée avant retrait, vérifiée par l'employé et décidée par l'administrateur, qui motive tout refus. En attente ou refusée, la demande conserve la place. Acceptée avant préparation, elle libère la place seulement si le créneau reste réservable. Une fois la préparation commencée, la place reste comptabilisée. Un créneau passé ou fermé ne rouvre pas automatiquement (RM-18).

### Remboursements et anti-gaspillage

- Remboursement intégral avant préparation si l'annulation est acceptée. Remboursement des produits préparés selon les conditions de revente envisagées. Remboursement intégral si le restaurant est responsable. Restrictions soumises à vérification juridique (RM-19).
- Revente possible des repas annulés ou non récupérés, seulement après contrôle humain et dans le respect de l'heure limite. Offres expirées ou épuisées retirées automatiquement (RM-20, RM-35).
- L'employé peut publier, modifier et retirer des offres dans le plafond de remise défini exclusivement par l'administrateur. Le nouveau prix s'affiche en consultation et s'applique au panier sans réservation après information du client. Le prix réservé ou déjà accepté est protégé pendant la réservation et le paiement, y compris si le résultat reste incertain. Le prix payé est définitif. Aucun repas réservé ou vendu ne peut être remis en vente simultanément (RM-20, RM-21, DC-06).
- Commande anti-gaspillage le jour même, sans délai minimal de 30 minutes. Le serveur attribue définitivement le numéro et la passe automatiquement à Prête après paiement vérifié si le repas peut être remis. Capacité comptée dans le créneau et numérotation commune 001–300. Aucune réservation ne dépasse l'heure limite de retrait (RM-22).
- Remboursement calculé par le système, validé exclusivement par l'administrateur puis exécuté par le prestataire sur le moyen de paiement initial. Sept statuts distincts. En cas d'échec, vérifier le résultat avant toute relance et empêcher le double remboursement. Aucun supplément bancaire ajouté au prix et aucune déduction arbitraire (RM-23, RM-24).
- Exemple pédagogique V02, hors frais : 30 € de commande, 10 € non préparés remboursés, 8 € revendus remboursés, 0 € pour le produit préparé non revendu, soit 18 € remboursés et 20 € de recettes conservées avant frais, taxes et coûts. Ces 20 € ne sont pas un bénéfice.

### Comptes, rôles et administration

- Inscription gratuite avec nom, prénom, email unique, téléphone, mot de passe, confirmation et acceptation des CGV. Email vérifié. Aucune adresse postale ou bancaire demandée (RM-25).
- Mot de passe de 12 caractères minimum, hachage sécurisé, blocage de 15 minutes après cinq échecs consécutifs, lien de réinitialisation à usage unique valable 30 minutes. Double authentification obligatoire pour les administrateurs (RM-26).
- Trois rôles : Client, Employé, Administrateur. Le visiteur n'est pas connecté. Préparation et retrait réservés à l'Employé. Décisions d'annulation et validation des remboursements réservées à l'Administrateur. Contrôle des droits côté serveur et historique des actions sensibles (RM-27).
- Notifications dans l'application et emails uniquement. Aucun SMS, notification push ou messagerie instantanée. Email quand la commande est prête (RM-28).
- Tableau de bord administrateur : chiffre d'affaires, nombre de commandes, commandes en cours, annulées, remboursements, repas sauvés du gaspillage et évolution des ventes. Filtres jour, semaine, mois, année. Ventes, remboursements et frais distincts (RM-29).
- Gestion des employés par l'administrateur : création, consultation, modification, activation, désactivation, invitation par email et blocage des sessions existantes. Aucune gestion des salaires, contrats ou congés (RM-30).
- L'administrateur recherche les clients, active ou désactive les comptes et traite les demandes RGPD. Le client consulte et modifie ses données dans les limites autorisées et peut demander la suppression de son compte. L'employé accède aux seules informations utiles à ses missions. Aucun accès aux mots de passe ni aux coordonnées bancaires complètes et aucun changement des droits légaux. Aucun programme de fidélité (RM-31, RM-36).
- Modification des horaires : créneaux actualisés, aucune nouvelle commande pendant les fermetures, commandes payées maintenues par défaut, avertissement si des commandes confirmées sont affectées, remboursement intégral si annulation liée à une fermeture imprévue (RM-32).
- Commandes non récupérées : statut Prête maintenu tant que la conservation est acceptable, employé signale Non récupérée, revente possible si conforme, numéro libéré après clôture, aucune pénalité automatique (RM-33).
- Paniers classique et anti-gaspillage strictement séparés. Aucune personnalisation d'un repas anti-gaspillage déjà préparé (RM-34).
- Sécurité alimentaire : contrôle humain avant publication, heure limite affichée, retrait automatique à l'expiration et retrait prioritaire en cas de problème sanitaire. Une vérification bancaire ne prolonge pas la conservation alimentaire. Remboursement intégral si une commande payée ne peut être honorée. Le contrôle reste sous la responsabilité du restaurant (RM-35).
- Données : minimisation, contrôle des accès et journalisation des opérations sensibles. Suppression ou anonymisation sous réserve des obligations de conservation. Prévoir politique de confidentialité et CGV. Aucun stockage bancaire, cookie publicitaire ou suivi marketing. Données fictives et preuves expurgées pour le dossier et l'oral (RM-36, DC-09).

## Décisions complémentaires définitives

| ID | Décision |
| --- | --- |
| DC-01 | Projet personnel fictif, formation DWWM au Centre Européen de Formation |
| DC-02 | La Réunion, France |
| DC-03 | Paiement en ligne par carte bancaire, prestataire externe à choisir, transactions de test |
| DC-04 | Cycle continu 001-300, aucun doublon actif |
| DC-05 | Application réservée aux commandes en ligne ; comptoir indépendant ; pas de caisse ni de saisie comptoir |
| DC-06 | Plafond de remise configurable, aucun pourcentage imposé |
| DC-07 | 15 commandes, 15 repas principaux, 225 théoriques ; capacité réelle à vérifier |
| DC-08 | Conserver les originaux ; documenter les adaptations zoning V2 et charte V2 sans les réaliser ici |
| DC-09 | RGPD : minimisation, droits, suppression et anonymisation ; durées légales à vérifier |
| DC-10 | Sécurité alimentaire : contrôle humain, heure limite, retrait automatique, remboursement intégral si repas non sûr |
| DC-11 | Remboursements complets, partiels et retenues éventuelles ; légalité à vérifier ; aucune conformité déclarée |

## Points encore ouverts

Ces points ne sont pas des décisions. Ils ne doivent pas être présentés comme validés.

| Sujet | État |
| --- | --- |
| Prestataire de paiement et intégration de test | À décider lors de l'étude technologique |
| Durées légales de conservation et base légale des données | À vérifier |
| Légalité des retenues et restrictions de remboursement | À vérifier |
| Obligations sanitaires exactes et durée de conservation acceptable | À vérifier auprès du restaurant |
| Capacité réelle avant exploitation commerciale | À évaluer |
| Adaptations visuelles du zoning V2 et d'une éventuelle charte V2 | À documenter, non à réaliser pendant METIER-01 |
| Nombre exact de choix par menu personnalisé | À préciser si nécessaire |
| Rapports originaux ORG-01 et FONC-01, document ChatGPT original | Non fournis, non reconstitués |

## Conception et preuves à préparer plus tard

Aucun langage, framework, base de données, hébergement ou service externe n'est choisi à ce stade. Les points suivants sont à préparer dans une mission distincte et autorisée : schémas de données, échanges serveur, environnement de développement, procédure de déploiement, jeux d'essai réels et preuves correspondantes.

Les scénarios prévus sont déjà écrits dans [Criteres-validation-RM.md](../04-Tests-et-Validation/Tests-fonctionnels/Criteres-validation-RM.md). Aucun résultat observé n'y est renseigné. `03-Developpement` reste vide.

Les adaptations d'écrans sont décrites dans [Zoning_v2_correspondance.md](../02-Conception/Zoning/Zoning_v2_correspondance.md). Les variantes mobile, tablette et ordinateur ne comptent pas comme de nouveaux écrans fonctionnels.

## Lien avec le devoir

Le dossier devra montrer les preuves des compétences du REAC. METIER-01 ne fournit que des preuves documentaires : règles, matrices, diagrammes, parcours et scénarios prévus. Aucune compétence n'est déclarée maîtrisée.

Les livrables du devoir restent le lien GitHub, le dossier de projet et le support de présentation. Le dossier suit les limites de 30 à 50 pages hors couverture, sommaire et annexes, avec au plus 30 pages d'annexes. Le brief prévoit un oral de mise en situation de 45 minutes ; le référentiel joint prévoit 35 minutes pour la présentation du projet au titre complet.

Sources locales à consulter avant la rédaction finale :

- [Brief](<../06-Examen-DWWM/Consignes-officielles/brief.pdf>)
- [Consignes de remise](<../06-Examen-DWWM/Consignes-officielles/consigne.odt>)
- [Référentiel d'évaluation, pages 4 à 7](<../06-Examen-DWWM/Referentiels/REV2_DWWM_V04_02072024.pdf>)
- [REAC](../06-Examen-DWWM/Referentiels/REAC_DWWM_V04_02072024.pdf)
- [Checklist DWWM](Checklist-DWWM.md)
