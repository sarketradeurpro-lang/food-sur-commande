# DATA-01 — Dictionnaire global des données

Phase F. 52 responsabilités conceptuelles, types et contraintes préparatoires. Voir les décisions traçables et la matrice D08 de conservation pour les durées. Aucun type physique ni clé définitive.

## Domaine D01

### ROLE

Référentiel des trois rôles authentifiés. Source métier : RM-25 à RM-27, RM-30/31/36. Règles opérationnelles : B1-01 à B1-04, F5-11 à F5-17. [Domaine D01](DATA-01-Domaine-01-Comptes-et-securite.md). Liens : AS-D01-01.

Appliquer les durées, critères et purge prévus dans le domaine et la matrice D08. Réserves applicables selon le traitement : RES-01/02/16.

| Attribut | Responsabilité / sens | Nature conceptuelle | Présence | Contraintes et valeurs | Sensibilité | Référence |
| --- | --- | --- | --- | --- | --- | --- |
| id_role | Identifiant | Entier | Oui | Unique | Métier ou technique, visibilité selon rôle | RM-27 |
| code | Code fixe | Chaîne 20 | Oui | client, employe, admin | Métier ou technique, visibilité selon rôle | RM-27 |
| libelle | Libellé | Chaîne 50 | Oui | — | Métier ou technique, visibilité selon rôle | RM-27 |

### UTILISATEUR

Compte identifié engagé dans un parcours client, employé ou administrateur. Source métier : RM-25 à RM-27, RM-30/31/36. Règles opérationnelles : B1-01 à B1-04, F5-11 à F5-17. [Domaine D01](DATA-01-Domaine-01-Comptes-et-securite.md). Liens : AS-D01-01, AS-D01-02, AS-D01-03, AS-D01-04, AS-D01-05, AS-D01-06, AS-D04-01, AS-D05-01, AS-D05-08, AS-D05-09, AS-D05-10, AS-D05-11, AS-D05-15, AS-D07-02, AS-D07-09, AS-D07-12, AS-D07-13, AS-D07-17, AS-D07-19, AS-D08-01, AS-D08-02, AS-D08-04, AS-D08-05, AS-D08-07.

Appliquer les durées, critères et purge prévus dans le domaine et la matrice D08. Réserves applicables selon le traitement : RES-01/02/16.

| Attribut | Responsabilité / sens | Nature conceptuelle | Présence | Contraintes et valeurs | Sensibilité | Référence |
| --- | --- | --- | --- | --- | --- | --- |
| id_utilisateur | Identifiant | Entier | Oui | Unique | Personnelle ou preuve restreinte selon le contexte | RM-25 |
| email | Email de connexion | Chaîne 254 | Conditionnel | Unique si non nul ; nul si anonymisé | Personnelle ou preuve restreinte selon le contexte | RM-25 |
| mot_de_passe_hash | Argon2id | Chaîne | Conditionnel | Obligatoire si actif | Secret ou empreinte à accès technique restreint | RM-26 |
| nom | Nom | Chaîne 100 | Conditionnel | Obligatoire si actif/en attente | Personnelle ou preuve restreinte selon le contexte | RM-25 |
| prenom | Prénom | Chaîne 100 | Conditionnel | Obligatoire si actif/en attente | Personnelle ou preuve restreinte selon le contexte | RM-25 |
| telephone | Téléphone | Chaîne 20 | Conditionnel | Obligatoire si actif/en attente | Personnelle ou preuve restreinte selon le contexte | RM-25 |
| statut_compte | État | Énumération | Oui | en_attente_activation, actif, inactif, anonymise | Métier ou technique, visibilité selon rôle | RM-30 |
| email_verifie | Email vérifié | Booléen | Oui | Faux par défaut | Personnelle ou preuve restreinte selon le contexte | RM-25 |
| date_verification_email | Date de vérification | Date-heure | Non | Obligatoire si vérifié | Personnelle ou preuve restreinte selon le contexte | RM-25 |
| date_creation | Création | Date-heure | Oui | — | Métier ou technique, visibilité selon rôle | RM-25 |
| date_maj | Mise à jour | Date-heure | Oui | — | Métier ou technique, visibilité selon rôle | RM-31 |
| date_desactivation | Désactivation | Date-heure | Non | — | Métier ou technique, visibilité selon rôle | RM-30 |
| date_anonymisation | Anonymisation | Date-heure | Non | — | Métier ou technique, visibilité selon rôle | A17 |
| date_invitation_envoyee | Invitation | Date-heure | Non | Compte en attente | Métier ou technique, visibilité selon rôle | A11 |
| date_activation | Activation | Date-heure | Non | Après mot de passe | Métier ou technique, visibilité selon rôle | A11 |
| mot_de_passe_modifie_le | Dernier changement | Date-heure | Conditionnel | Obligatoire si actif ; nul sinon | Métier ou technique, visibilité selon rôle | RM-26 |
| nb_echecs_consecutifs | Compteur d’échecs | Entier | Oui | Initial 0 ; incrément transactionnel | Métier ou technique, visibilité selon rôle | S1 |
| date_fin_blocage_connexion | Fin du blocage | Date-heure | Non | Contrôlée à chaque connexion | Métier ou technique, visibilité selon rôle | S1, S2 |

### SESSION

Accès authentifié limité et révocable. Source métier : RM-25 à RM-27, RM-30/31/36. Règles opérationnelles : B1-01 à B1-04, F5-11 à F5-17. [Domaine D01](DATA-01-Domaine-01-Comptes-et-securite.md). Liens : AS-D01-02.

Appliquer les durées, critères et purge prévus dans le domaine et la matrice D08. Réserves applicables selon le traitement : RES-01/02/16.

| Attribut | Responsabilité / sens | Nature conceptuelle | Présence | Contraintes et valeurs | Sensibilité | Référence |
| --- | --- | --- | --- | --- | --- | --- |
| id_session | Identifiant | Entier | Oui | Unique | Métier ou technique, visibilité selon rôle | A3 |
| jeton_hash | Empreinte | Chaîne | Oui | Unique | Secret ou empreinte à accès technique restreint | A3 |
| type_session | Type | Énumération | Oui | complete, restreinte_totp | Métier ou technique, visibilité selon rôle | N11 |
| date_creation | Début | Date-heure | Oui | — | Métier ou technique, visibilité selon rôle | A3 |
| derniere_activite | Dernière activité | Date-heure | Oui | Mise à jour serveur | Métier ou technique, visibilité selon rôle | A6 |
| date_expiration_inactivite | Expiration inactivité | Date-heure | Oui | 60/30/15 min | Métier ou technique, visibilité selon rôle | A6 |
| date_expiration_absolue | Expiration absolue | Date-heure | Oui | 24/12/8 h ; 10 min si restreinte | Métier ou technique, visibilité selon rôle | A6, N11 |
| statut | État | Énumération | Oui | active, expiree, revoquee | Métier ou technique, visibilité selon rôle | A3 |
| date_revocation | Révocation | Date-heure | Non | — | Métier ou technique, visibilité selon rôle | A3 |
| motif_revocation | Cause | Chaîne | Non | deconnexion, reset, desactivation, admin | Métier ou technique, visibilité selon rôle | A3 |
| adresse_ip | IP | Chaîne | Non | Minimisée | Personnelle ou preuve restreinte selon le contexte | A18 |
| agent_utilisateur | Navigateur | Chaîne | Non | Minimisé | Personnelle ou preuve restreinte selon le contexte | A18 |

### JETON_SECURITE

Preuve temporaire à usage unique pour un parcours de compte. Source métier : RM-25 à RM-27, RM-30/31/36. Règles opérationnelles : B1-01 à B1-04, F5-11 à F5-17. [Domaine D01](DATA-01-Domaine-01-Comptes-et-securite.md). Liens : AS-D01-03, AS-D08-13.

Appliquer les durées, critères et purge prévus dans le domaine et la matrice D08. Réserves applicables selon le traitement : RES-01/02/16.

| Attribut | Responsabilité / sens | Nature conceptuelle | Présence | Contraintes et valeurs | Sensibilité | Référence |
| --- | --- | --- | --- | --- | --- | --- |
| id_jeton | Identifiant | Entier | Oui | Unique | Métier ou technique, visibilité selon rôle | A2 |
| type_jeton | Type | Énumération | Oui | verification_email, reinitialisation, invitation_employe | Métier ou technique, visibilité selon rôle | A2 |
| hash_jeton | Empreinte | Chaîne | Oui | Unique | Secret ou empreinte à accès technique restreint | A7 |
| date_creation | Création | Date-heure | Oui | — | Métier ou technique, visibilité selon rôle | A7 |
| date_expiration | Expiration | Date-heure | Oui | 24 h, 30 min, 48 h | Métier ou technique, visibilité selon rôle | A7, A11 |
| date_consommation | Consommation | Date-heure | Non | Atomique | Métier ou technique, visibilité selon rôle | A7 |
| statut | État | Énumération | Oui | actif, consomme, expire, revoque | Métier ou technique, visibilité selon rôle | A7 |

### TENTATIVE_CONNEXION

Trace proportionnée d’un essai de connexion. Source métier : RM-25 à RM-27, RM-30/31/36. Règles opérationnelles : B1-01 à B1-04, F5-11 à F5-17. [Domaine D01](DATA-01-Domaine-01-Comptes-et-securite.md). Liens : AS-D01-04.

Trace historique avec dates et lien métier. Purge selon finalité. Réserves applicables selon le traitement : RES-01/02/16.

| Attribut | Responsabilité / sens | Nature conceptuelle | Présence | Contraintes et valeurs | Sensibilité | Référence |
| --- | --- | --- | --- | --- | --- | --- |
| id_tentative | Identifiant | Entier | Oui | Unique | Métier ou technique, visibilité selon rôle | RM-26 |
| repere_limitation | Référence technique minimisée pour limiter les tentatives | Identifiant opaque | Conditionnel | Utilisateur interne si connu, sinon repère temporaire distinct du journal durable. Aucun email brut obligatoire. | Métier ou technique, visibilité selon rôle | F5-01, F5-16 |
| date_heure | Date | Date-heure | Oui | — | Métier ou technique, visibilité selon rôle | RM-26 |
| succes | Résultat | Booléen | Oui | — | Métier ou technique, visibilité selon rôle | RM-26 |
| adresse_ip | IP | Chaîne | Non | Minimisée | Personnelle ou preuve restreinte selon le contexte | A18 |

### SECRET_TOTP

Facteur TOTP chiffré de l’administrateur. Source métier : RM-25 à RM-27, RM-30/31/36. Règles opérationnelles : B1-01 à B1-04, F5-11 à F5-17. [Domaine D01](DATA-01-Domaine-01-Comptes-et-securite.md). Liens : AS-D01-05, AS-D01-07, AS-D01-08.

Appliquer les durées, critères et purge prévus dans le domaine et la matrice D08. Réserves applicables selon le traitement : RES-01/02/16.

| Attribut | Responsabilité / sens | Nature conceptuelle | Présence | Contraintes et valeurs | Sensibilité | Référence |
| --- | --- | --- | --- | --- | --- | --- |
| id_secret_totp | Identifiant | Entier | Oui | Unique | Métier ou technique, visibilité selon rôle | A4 |
| secret_chiffre | Secret chiffré | Chaîne | Oui | Clé hors base | Secret ou empreinte à accès technique restreint | A4 |
| statut_secret | État | Énumération | Oui | provisoire, actif, revoque | Métier ou technique, visibilité selon rôle | A4, N12 |
| date_creation | Création | Date-heure | Oui | — | Métier ou technique, visibilité selon rôle | A4 |
| date_activation | Activation | Date-heure | Non | — | Métier ou technique, visibilité selon rôle | A4 |
| date_revocation | Révocation | Date-heure | Non | — | Métier ou technique, visibilité selon rôle | A4 |
| motif_revocation | Cause | Chaîne | Non | rotation, perte, désactivation | Métier ou technique, visibilité selon rôle | A4 |
| dernier_pas_accepte | Dernier pas TOTP | Entier | Non | Nul au départ ; croissant | Métier ou technique, visibilité selon rôle | A13 |
| nb_echecs_totp_consecutifs | Compteur TOTP/codes | Entier | Oui | Initial 0 ; commun aux deux types | Métier ou technique, visibilité selon rôle | S1, A12 |
| date_fin_blocage_totp | Fin de blocage | Date-heure | Non | Cinq échecs / 15 min | Métier ou technique, visibilité selon rôle | A12 |

### CODE_SECOURS_TOTP

Empreinte d’un code individuel du jeu de récupération. Source métier : RM-25 à RM-27, RM-30/31/36. Règles opérationnelles : B1-01 à B1-04, F5-11 à F5-17. [Domaine D01](DATA-01-Domaine-01-Comptes-et-securite.md). Liens : AS-D01-07.

Appliquer les durées, critères et purge prévus dans le domaine et la matrice D08. Réserves applicables selon le traitement : RES-01/02/16.

| Attribut | Responsabilité / sens | Nature conceptuelle | Présence | Contraintes et valeurs | Sensibilité | Référence |
| --- | --- | --- | --- | --- | --- | --- |
| id_code_secours | Identifiant | Entier | Oui | Unique | Métier ou technique, visibilité selon rôle | A5 |
| hash_code | Empreinte | Chaîne | Oui | Unique | Secret ou empreinte à accès technique restreint | A14 |
| numero_ordre | Position | Entier | Oui | 1..10 | Métier ou technique, visibilité selon rôle | A5 |
| date_generation | Génération | Date-heure | Oui | — | Métier ou technique, visibilité selon rôle | A5 |
| date_utilisation | Utilisation | Date-heure | Non | Atomique | Métier ou technique, visibilité selon rôle | A5 |
| statut | État | Énumération | Oui | actif, utilise, invalide | Métier ou technique, visibilité selon rôle | A5 |

### TENTATIVE_TOTP

Trace du résultat d’un contrôle TOTP ou secours. Source métier : RM-25 à RM-27, RM-30/31/36. Règles opérationnelles : B1-01 à B1-04, F5-11 à F5-17. [Domaine D01](DATA-01-Domaine-01-Comptes-et-securite.md). Liens : AS-D01-08.

Trace historique avec dates et lien métier. Purge selon finalité. Réserves applicables selon le traitement : RES-01/02/16.

| Attribut | Responsabilité / sens | Nature conceptuelle | Présence | Contraintes et valeurs | Sensibilité | Référence |
| --- | --- | --- | --- | --- | --- | --- |
| id_tentative_totp | Identifiant | Entier | Oui | Unique | Métier ou technique, visibilité selon rôle | A12 |
| date_heure | Date | Date-heure | Oui | — | Métier ou technique, visibilité selon rôle | A12 |
| succes | Résultat | Booléen | Oui | — | Métier ou technique, visibilité selon rôle | A12 |
| type_code | Type | Énumération | Oui | totp, code_secours | Métier ou technique, visibilité selon rôle | A12 |
| adresse_ip | IP | Chaîne | Non | Minimisée | Personnelle ou preuve restreinte selon le contexte | A18 |

### VERSION_CGV

Édition des conditions générales contractuelles. Source métier : RM-25 à RM-27, RM-30/31/36. Règles opérationnelles : B1-01 à B1-04, F5-11 à F5-17. [Domaine D01](DATA-01-Domaine-01-Comptes-et-securite.md). Liens : AS-D01-09.

Appliquer les durées, critères et purge prévus dans le domaine et la matrice D08. Réserves applicables selon le traitement : RES-01/02/16.

| Attribut | Responsabilité / sens | Nature conceptuelle | Présence | Contraintes et valeurs | Sensibilité | Référence |
| --- | --- | --- | --- | --- | --- | --- |
| id_version_cgv | Identifiant | Entier | Oui | Unique | Métier ou technique, visibilité selon rôle | A10 |
| numero_version | Version | Chaîne 20 | Oui | Unique | Métier ou technique, visibilité selon rôle | A10 |
| date_publication | Publication | Date-heure | Oui | — | Métier ou technique, visibilité selon rôle | A10 |
| empreinte_document | SHA-256 | Chaîne 64 | Oui | Document exact | Métier ou technique, visibilité selon rôle | A10 |
| reference_document | Référence | Chaîne 255 | Oui | — | Métier ou technique, visibilité selon rôle | A10 |
| active | En vigueur | Booléen | Oui | Une seule active | Métier ou technique, visibilité selon rôle | A10 |

### CONSENTEMENT_CGV

Preuve d’acceptation d’une édition contractuelle par un compte. Source métier : RM-25 à RM-27, RM-30/31/36. Règles opérationnelles : B1-01 à B1-04, F5-11 à F5-17. [Domaine D01](DATA-01-Domaine-01-Comptes-et-securite.md). Liens : AS-D01-06, AS-D01-09.

Trace historique avec dates et lien métier. Purge selon finalité. Réserves applicables selon le traitement : RES-01/02/16.

| Attribut | Responsabilité / sens | Nature conceptuelle | Présence | Contraintes et valeurs | Sensibilité | Référence |
| --- | --- | --- | --- | --- | --- | --- |
| id_consentement | Identifiant | Entier | Oui | Unique | Métier ou technique, visibilité selon rôle | A10 |
| date_consentement | Date | Date-heure | Oui | — | Métier ou technique, visibilité selon rôle | A10 |
| empreinte_preuve | Preuve | Chaîne 64 | Oui | Utilisateur + version + date | Personnelle ou preuve restreinte selon le contexte | A10 |

## Domaine D02

### CATEGORIE

Classement public du catalogue sans hiérarchie. Source métier : RM-01 à RM-04, RM-35. Règles opérationnelles : B1-05/06, F3-04. [Domaine D02](DATA-01-Domaine-02-Catalogue-et-menus.md). Liens : AS-D02-01.

Appliquer les durées, critères et purge prévus dans le domaine et la matrice D08. Réserves applicables selon le traitement : RES-03/11.

| Attribut | Responsabilité / sens | Nature conceptuelle | Présence | Contraintes et valeurs | Sensibilité | Référence |
| --- | --- | --- | --- | --- | --- | --- |
| id_categorie | Identifiant | Entier | Oui | Unique | Métier ou technique, visibilité selon rôle | RM-01 |
| code | Code stable | Chaîne 40 | Oui | Unique, non modifiable | Métier ou technique, visibilité selon rôle | N10 |
| nom | Nom affiché | Chaîne 80 | Oui | Unique | Métier ou technique, visibilité selon rôle | RM-01 |
| actif | Catégorie utilisable | Booléen | Oui | — | Métier ou technique, visibilité selon rôle | RM-01 |
| ordre | Ordre d’affichage | Entier | Oui | ≥ 0 | Métier ou technique, visibilité selon rôle | RM-01 |

### ARTICLE

Produit simple ou menu commercial du catalogue. Source métier : RM-01 à RM-04, RM-35. Règles opérationnelles : B1-05/06, F3-04. [Domaine D02](DATA-01-Domaine-02-Catalogue-et-menus.md). Liens : AS-D02-01, AS-D02-02, AS-D02-03, AS-D02-04, AS-D02-05, AS-D04-03, AS-D04-06, AS-D05-04.

Appliquer les durées, critères et purge prévus dans le domaine et la matrice D08. Réserves applicables selon le traitement : RES-03/11.

| Attribut | Responsabilité / sens | Nature conceptuelle | Présence | Contraintes et valeurs | Sensibilité | Référence |
| --- | --- | --- | --- | --- | --- | --- |
| id_article | Identifiant | Entier | Oui | Unique | Métier ou technique, visibilité selon rôle | N8 |
| type_article | Type | Énumération | Oui | simple, menu ; immuable si utilisé | Métier ou technique, visibilité selon rôle | N8 |
| famille_article | Famille simple | Énumération | Conditionnel | repas_principal, accompagnement, boisson, autre ; nul pour un menu | Métier ou technique, visibilité selon rôle | S9 |
| nom | Nom commercial | Chaîne 120 | Oui | Unique par catégorie après normalisation | Métier ou technique, visibilité selon rôle | B4, N6 |
| description | Description | Texte | Oui | — | Métier ou technique, visibilité selon rôle | RM-02 |
| photo_webp | Chemin WebP | Chaîne 255 | Conditionnel | Obligatoire si commercialisable | Métier ou technique, visibilité selon rôle | B6, N9 |
| prix_ttc_cents | Prix courant TTC | Montant entier en centimes | Oui | ≥ 0, seuil facturable vérifié à la vente | Métier ou technique, visibilité selon rôle | B1-06, F3-06 |
| disponible | Disponibilité simple | Booléen | Conditionnel | Simple seulement ; menu calculé | Métier ou technique, visibilité selon rôle | RM-04 |
| actif | Commercialisé | Booléen | Oui | Admin ; désactivation si historique | Métier ou technique, visibilité selon rôle | RM-02 |
| allergenes_renseignes | Information renseignée | Booléen | Conditionnel | Simple seulement | Métier ou technique, visibilité selon rôle | N7 |
| date_creation | Création | Date-heure | Oui | — | Métier ou technique, visibilité selon rôle | RM-02 |
| date_maj | Mise à jour | Date-heure | Oui | — | Métier ou technique, visibilité selon rôle | RM-02 |
| date_desactivation | Désactivation | Date-heure | Non | — | Métier ou technique, visibilité selon rôle | RM-02 |
| motif_desactivation | Motif | Chaîne | Non | — | Métier ou technique, visibilité selon rôle | RM-02 |

### GROUPE_CHOIX

Groupe de choix obligatoire pour vendre un menu. Source métier : RM-01 à RM-04, RM-35. Règles opérationnelles : B1-05/06, F3-04. [Domaine D02](DATA-01-Domaine-02-Catalogue-et-menus.md). Liens : AS-D02-04, AS-D02-05, AS-D04-07.

Appliquer les durées, critères et purge prévus dans le domaine et la matrice D08. Réserves applicables selon le traitement : RES-03/11.

| Attribut | Responsabilité / sens | Nature conceptuelle | Présence | Contraintes et valeurs | Sensibilité | Référence |
| --- | --- | --- | --- | --- | --- | --- |
| id_groupe | Identifiant | Entier | Oui | Unique | Métier ou technique, visibilité selon rôle | B1 |
| type_groupe | Famille | Énumération | Oui | repas_principal, accompagnement, boisson | Métier ou technique, visibilité selon rôle | B1 |
| libelle | Libellé | Chaîne 80 | Oui | — | Métier ou technique, visibilité selon rôle | B1 |
| ordre | Ordre | Entier | Oui | ≥ 0 | Métier ou technique, visibilité selon rôle | B1 |

### INGREDIENT

Composant alimentaire nommé. Source métier : RM-01 à RM-04, RM-35. Règles opérationnelles : B1-05/06, F3-04. [Domaine D02](DATA-01-Domaine-02-Catalogue-et-menus.md). Liens : AS-D02-02.

Appliquer les durées, critères et purge prévus dans le domaine et la matrice D08. Réserves applicables selon le traitement : RES-03/11.

| Attribut | Responsabilité / sens | Nature conceptuelle | Présence | Contraintes et valeurs | Sensibilité | Référence |
| --- | --- | --- | --- | --- | --- | --- |
| id_ingredient | Identifiant | Entier | Oui | Unique | Métier ou technique, visibilité selon rôle | RM-02 |
| nom | Nom | Chaîne 80 | Oui | Unique | Métier ou technique, visibilité selon rôle | RM-02 |

### ALLERGENE

Allergène identifié et déclaré selon les règles applicables. Source métier : RM-01 à RM-04, RM-35. Règles opérationnelles : B1-05/06, F3-04. [Domaine D02](DATA-01-Domaine-02-Catalogue-et-menus.md). Liens : AS-D02-03.

Appliquer les durées, critères et purge prévus dans le domaine et la matrice D08. Réserves applicables selon le traitement : RES-03/11.

| Attribut | Responsabilité / sens | Nature conceptuelle | Présence | Contraintes et valeurs | Sensibilité | Référence |
| --- | --- | --- | --- | --- | --- | --- |
| id_allergene | Identifiant | Entier | Oui | Unique | Métier ou technique, visibilité selon rôle | RM-02 |
| nom | Nom | Chaîne 80 | Oui | Unique | Métier ou technique, visibilité selon rôle | RM-02 |

## Domaine D03

### HORAIRE_JOUR

Règle d’ouverture par jour de semaine. Source métier : RM-05 à RM-08, RM-10/32. Règles opérationnelles : B2-01/02, F1-06, F2-03/04. [Domaine D03](DATA-01-Domaine-03-Horaires-et-creneaux.md). Liens : AS-D03-01.

Appliquer les durées, critères et purge prévus dans le domaine et la matrice D08. Réserves applicables selon le traitement : RES-05/21.

| Attribut | Responsabilité / sens | Nature conceptuelle | Présence | Contraintes et valeurs | Sensibilité | Référence |
| --- | --- | --- | --- | --- | --- | --- |
| id_horaire_jour | Identifiant | Entier | Oui | Unique | Métier ou technique, visibilité selon rôle | RM-05 |
| jour_semaine | Jour | Entier 1..7 | Oui | Unique | Métier ou technique, visibilité selon rôle | RM-05 |
| ouvert | Jour ouvert | Booléen | Oui | — | Métier ou technique, visibilité selon rôle | RM-05 |
| date_maj | Mise à jour | Date-heure | Oui | — | Métier ou technique, visibilité selon rôle | RM-05 |

### PLAGE_HORAIRE

Plage continue d’ouverture d’un jour. Source métier : RM-05 à RM-08, RM-10/32. Règles opérationnelles : B2-01/02, F1-06, F2-03/04. [Domaine D03](DATA-01-Domaine-03-Horaires-et-creneaux.md). Liens : AS-D03-01, AS-D03-02.

Appliquer les durées, critères et purge prévus dans le domaine et la matrice D08. Réserves applicables selon le traitement : RES-05/21.

| Attribut | Responsabilité / sens | Nature conceptuelle | Présence | Contraintes et valeurs | Sensibilité | Référence |
| --- | --- | --- | --- | --- | --- | --- |
| id_plage | Identifiant | Entier | Oui | Unique | Métier ou technique, visibilité selon rôle | RM-05 |
| heure_debut | Début | Heure | Oui | < fin | Métier ou technique, visibilité selon rôle | RM-05 |
| heure_fin | Fin | Heure | Oui | > début | Métier ou technique, visibilité selon rôle | RM-05 |
| ordre | Ordre | Entier | Oui | ≥ 0 | Métier ou technique, visibilité selon rôle | RM-05 |
| actif | Active | Booléen | Oui | — | Métier ou technique, visibilité selon rôle | C3-12 |
| date_debut_validite | Début de validité | Date | Oui | ≤ fin | Métier ou technique, visibilité selon rôle | C3-12 |
| date_fin_validite | Fin de validité | Date | Non | Nulle = active | Métier ou technique, visibilité selon rôle | C3-12 |

### FERMETURE_EXCEPTIONNELLE

Fermeture d’exception sur des jours entiers. Source métier : RM-05 à RM-08, RM-10/32. Règles opérationnelles : B2-01/02, F1-06, F2-03/04. [Domaine D03](DATA-01-Domaine-03-Horaires-et-creneaux.md). Liens : AS-D03-03.

Appliquer les durées, critères et purge prévus dans le domaine et la matrice D08. Réserves applicables selon le traitement : RES-05/21.

| Attribut | Responsabilité / sens | Nature conceptuelle | Présence | Contraintes et valeurs | Sensibilité | Référence |
| --- | --- | --- | --- | --- | --- | --- |
| id_fermeture | Identifiant | Entier | Oui | Unique | Métier ou technique, visibilité selon rôle | C3-4 |
| date_debut | Début | Date | Oui | ≤ fin | Métier ou technique, visibilité selon rôle | C3-11 |
| date_fin | Fin | Date | Oui | ≥ début | Métier ou technique, visibilité selon rôle | C3-11 |
| motif | Motif | Chaîne | Non | — | Métier ou technique, visibilité selon rôle | RM-05 |
| statut | État | Énumération | Oui | active, annulee | Métier ou technique, visibilité selon rôle | C3-4 |
| date_creation | Création | Date-heure | Oui | — | Métier ou technique, visibilité selon rôle | RM-05 |

### CRENEAU

Occurrence de 30 minutes datée et réservable selon capacité. Source métier : RM-05 à RM-08, RM-10/32. Règles opérationnelles : B2-01/02, F1-06, F2-03/04. [Domaine D03](DATA-01-Domaine-03-Horaires-et-creneaux.md). Liens : AS-D03-02, AS-D03-03, AS-D04-09.

Appliquer les durées, critères et purge prévus dans le domaine et la matrice D08. Réserves applicables selon le traitement : RES-05/21.

| Attribut | Responsabilité / sens | Nature conceptuelle | Présence | Contraintes et valeurs | Sensibilité | Référence |
| --- | --- | --- | --- | --- | --- | --- |
| id_creneau | Identifiant | Entier | Oui | Unique | Métier ou technique, visibilité selon rôle | C3-9 |
| date | Date locale | Date | Oui | — | Métier ou technique, visibilité selon rôle | C3-10 |
| heure_debut | Début | Heure | Oui | — | Métier ou technique, visibilité selon rôle | C3-3 |
| heure_fin | Fin | Heure | Oui | début + 30 min | Métier ou technique, visibilité selon rôle | C3-3 |
| capacite_max | Capacité | Entier | Oui | 15 | Métier ou technique, visibilité selon rôle | C3-8 |
| ouvert | Ouvert aux nouvelles réservations | Booléen | Oui | Fermeture → faux | Métier ou technique, visibilité selon rôle | C3-7 |
| date_creation | Création | Date-heure | Oui | — | Métier ou technique, visibilité selon rôle | C3-9 |

## Domaine D04

### PANIER

Sélection serveur éditable ou version commerciale engagée. Source métier : RM-07 à RM-14, RM-34. Règles opérationnelles : B2-01/02/08, F2-01 à F2-07. [Domaine D04](DATA-01-Domaine-04-Panier-et-reservations.md). Liens : AS-D04-01, AS-D04-02, AS-D04-08.

Préserver les valeurs engagées et faits historiques nécessaires. Durée à justifier. Réserves applicables selon le traitement : RES-04/05/21.

| Attribut | Responsabilité / sens | Nature conceptuelle | Présence | Contraintes et valeurs | Sensibilité | Référence |
| --- | --- | --- | --- | --- | --- | --- |
| id_panier | Identifiant | Entier | Oui | Unique | Métier ou technique, visibilité selon rôle | D4-A16 |
| type_panier | Type | Énumération | Oui | normal, anti_gaspillage | Métier ou technique, visibilité selon rôle | D4-A07 |
| version_panier | Version courante | Entier | Oui | ≥ 1, incrémentée | Métier ou technique, visibilité selon rôle | D4-A10 |
| date_creation | Création | Date-heure | Oui | — | Métier ou technique, visibilité selon rôle | D4-A16 |
| date_expiration | Expiration serveur | Date-heure | Oui | À définir | Métier ou technique, visibilité selon rôle | Réserve |
| date_figee | Date du verrouillage | Date-heure | Non | Obligatoire si fige | Métier ou technique, visibilité selon rôle | D4-A17 |
| statut | État | Énumération | Oui | ouvert, fige, reserve, converti, expire, abandonne | Métier ou technique, visibilité selon rôle | D4-A15, D4-A17 |

### LIGNE_PANIER

Article ou offre sélectionnée, quantités et valeurs acceptées. Source métier : RM-07 à RM-14, RM-34. Règles opérationnelles : B2-01/02/08, F2-01 à F2-07. [Domaine D04](DATA-01-Domaine-04-Panier-et-reservations.md). Liens : AS-D04-02, AS-D04-03, AS-D04-04, AS-D04-05, AS-D07-05.

Préserver les valeurs engagées et faits historiques nécessaires. Durée à justifier. Réserves applicables selon le traitement : RES-04/05/21.

| Attribut | Responsabilité / sens | Nature conceptuelle | Présence | Contraintes et valeurs | Sensibilité | Référence |
| --- | --- | --- | --- | --- | --- | --- |
| id_ligne_panier | Identifiant | Entier | Oui | Unique | Métier ou technique, visibilité selon rôle | D4-A13 |
| quantite | Quantité | Entier | Oui | > 0 | Métier ou technique, visibilité selon rôle | D4-A11 |
| prix_unitaire_affiche | Prix indicatif | Montant | Oui | ≥ 0 | Métier ou technique, visibilité selon rôle | D4-A04 |
| prix_ttc_accepte_cents | Prix unitaire accepté | Montant entier en centimes | Conditionnel | Obligatoire dès l’engagement, immuable | Financière restreinte | B2-08, F2-01 |
| remise_acceptee_cents | Remise acceptée | Montant entier en centimes | Conditionnel | Zéro admis, obligatoire dès l’engagement | Financière restreinte | B1-06 |
| libelle_et_infos_acceptees | Nom et informations alimentaires nécessaires | Données commerciales figées | Conditionnel | Obligatoire dès l’engagement, correspond à la composition achetée | Métier ou technique, visibilité selon rôle | B1-06, F2-01 |
| date_ajout | Ajout | Date-heure | Oui | — | Métier ou technique, visibilité selon rôle | D4-A13 |

### CHOIX_MENU_PANIER

Choix d’une option valide d’un groupe de menu. Source métier : RM-07 à RM-14, RM-34. Règles opérationnelles : B2-01/02/08, F2-01 à F2-07. [Domaine D04](DATA-01-Domaine-04-Panier-et-reservations.md). Liens : AS-D04-05, AS-D04-06, AS-D04-07.

Préserver les valeurs engagées et faits historiques nécessaires. Durée à justifier. Réserves applicables selon le traitement : RES-04/05/21.

| Attribut | Responsabilité / sens | Nature conceptuelle | Présence | Contraintes et valeurs | Sensibilité | Référence |
| --- | --- | --- | --- | --- | --- | --- |
| id_choix | Identifiant | Entier | Oui | Unique | Métier ou technique, visibilité selon rôle | D4-A14 |
| choix_accepte | Libellé et référence des groupe et option, composition utile | Données commerciales figées | Conditionnel | Obligatoire pour un choix engagé, immuable | Métier ou technique, visibilité selon rôle | B1-06, F2-01 |
| date_creation | Création | Date-heure | Oui | — | Métier ou technique, visibilité selon rôle | D4-A14 |

### RESERVATION_CRENEAU

Engagement local d’une place et lien au panier exact. Source métier : RM-07 à RM-14, RM-34. Règles opérationnelles : B2-01/02/08, F2-01 à F2-07. [Domaine D04](DATA-01-Domaine-04-Panier-et-reservations.md). Liens : AS-D04-08, AS-D04-09, AS-D05-02, AS-D06-01, AS-D06-06, AS-D07-06.

Appliquer les durées, critères et purge prévus dans le domaine et la matrice D08. Réserves applicables selon le traitement : RES-04/05/21.

| Attribut | Responsabilité / sens | Nature conceptuelle | Présence | Contraintes et valeurs | Sensibilité | Référence |
| --- | --- | --- | --- | --- | --- | --- |
| id_reservation | Identifiant | Entier | Oui | Unique | Métier ou technique, visibilité selon rôle | D4-A15 |
| date_debut | Début | Date-heure | Oui | — | Métier ou technique, visibilité selon rôle | D4-A09 |
| date_expiration | Fin des 10 min | Date-heure | Oui | début + 10 min | Métier ou technique, visibilité selon rôle | D4-A09 |
| statut_interne | État technique | Énumération | Oui | active, paiement_en_cours, paiement_incertain, convertie, expiree, annulee | Métier ou technique, visibilité selon rôle | D4-A15 |
| montant_accepte_cents | Total TTC accepté | Montant entier en centimes | Oui | ≥ 0, figé après engagement | Financière restreinte | B2-08, F2-01 |
| version_panier_figee | Version figée | Entier | Oui | ≥ 1 | Métier ou technique, visibilité selon rôle | D4-A17 |
| date_fin_protection | Fin de protection | Date-heure | Non | Paiement incertain | Métier ou technique, visibilité selon rôle | D4-A09 |

## Domaine D05

### COMMANDE

Commande effective issue d’une preuve financière et réalisable. Source métier : RM-11/12/15 à RM-19/22/33. Règles opérationnelles : B3-01 à B3-10, F1-01 à F1-07. [Domaine D05](DATA-01-Domaine-05-Commandes-et-cuisine.md). Liens : AS-D05-01, AS-D05-02, AS-D05-03, AS-D05-06, AS-D05-07, AS-D05-10, AS-D06-02, AS-D06-07, AS-D07-15, AS-D08-08.

Préserver les valeurs engagées et faits historiques nécessaires. Durée à justifier. Réserves applicables selon le traitement : RES-10/11/21.

| Attribut | Responsabilité / sens | Nature conceptuelle | Présence | Contraintes et valeurs | Sensibilité | Référence |
| --- | --- | --- | --- | --- | --- | --- |
| id_commande | Identifiant permanent | Entier | Oui | Unique | Métier ou technique, visibilité selon rôle | D5-A01 |
| type_commande | Type | Énumération | Oui | normale, anti_gaspillage | Métier ou technique, visibilité selon rôle | RM-34 |
| statut_courant | Statut | Énumération | Oui | 7 valeurs | Métier ou technique, visibilité selon rôle | D5-A02 |
| date_creation | Création | Date-heure | Oui | — | Métier ou technique, visibilité selon rôle | D5-A01 |
| date_confirmation | Confirmation | Date-heure | Oui | — | Métier ou technique, visibilité selon rôle | D5-A01 |
| date_retrait_prevue | Créneau | Date-heure | Oui | — | Métier ou technique, visibilité selon rôle | RM-17 |
| date_retrait_reelle | Retrait | Date-heure | Non | Obligatoire si Retirée | Métier ou technique, visibilité selon rôle | D5-A04 |
| montant_total_cents | Total TTC | Montant entier en centimes | Oui | ≥ 0, valeur historique immuable | Financière restreinte | D5-A07 |

### LIGNE_COMMANDE

Contenu commercial immuable d’une commande. Source métier : RM-11/12/15 à RM-19/22/33. Règles opérationnelles : B3-01 à B3-10, F1-01 à F1-07. [Domaine D05](DATA-01-Domaine-05-Commandes-et-cuisine.md). Liens : AS-D05-03, AS-D05-04, AS-D05-05, AS-D05-12, AS-D05-14, AS-D07-01, AS-D07-07, AS-D07-24.

Préserver les valeurs engagées et faits historiques nécessaires. Durée à justifier. Réserves applicables selon le traitement : RES-10/11/21.

| Attribut | Responsabilité / sens | Nature conceptuelle | Présence | Contraintes et valeurs | Sensibilité | Référence |
| --- | --- | --- | --- | --- | --- | --- |
| id_ligne | Identifiant | Entier | Oui | Unique | Métier ou technique, visibilité selon rôle | D5-A07 |
| libelle_snapshot | Nom acheté | Chaîne | Oui | — | Métier ou technique, visibilité selon rôle | D5-A07 |
| reference_origine_figee | Référence ARTICLE ou OFFRE acceptée | Référence commerciale | Oui | Origine exclusive selon le type de ligne | Métier ou technique, visibilité selon rôle | B1-06, RM-34 |
| prix_unitaire_snapshot_cents | Prix acheté | Montant entier en centimes | Oui | ≥ 0, valeur historique immuable | Métier ou technique, visibilité selon rôle | D5-A07 |
| quantite | Quantité | Entier | Oui | > 0 | Métier ou technique, visibilité selon rôle | D5-A07 |
| remise_ligne_cents | Remise | Montant entier en centimes | Oui | ≥ 0, valeur historique immuable | Métier ou technique, visibilité selon rôle | D5-A07 |
| montant_ligne_cents | Total ligne | Montant entier en centimes | Oui | ≥ 0, valeur historique immuable | Financière restreinte | D5-A07 |
| est_repas_principal | Comptage | Booléen | Oui | — | Personnelle ou preuve restreinte selon le contexte | RM-10 |
| informations_alimentaires_figees | Composition choisie, ingrédients et allergènes nécessaires | Historique commercial | Oui | Copie des données acceptées du panier. Informations réellement préparées détaillées par D07 si applicable. | Métier ou technique, visibilité selon rôle | B1-06, F3-04 |

### CHOIX_MENU_COMMANDE

Copie historique d’un choix de menu acheté. Source métier : RM-11/12/15 à RM-19/22/33. Règles opérationnelles : B3-01 à B3-10, F1-01 à F1-07. [Domaine D05](DATA-01-Domaine-05-Commandes-et-cuisine.md). Liens : AS-D05-05.

Préserver les valeurs engagées et faits historiques nécessaires. Durée à justifier. Réserves applicables selon le traitement : RES-10/11/21.

| Attribut | Responsabilité / sens | Nature conceptuelle | Présence | Contraintes et valeurs | Sensibilité | Référence |
| --- | --- | --- | --- | --- | --- | --- |
| id_choix | Identifiant | Entier | Oui | Unique | Métier ou technique, visibilité selon rôle | D5-A07 |
| type_groupe_snapshot | Type | Énumération | Oui | repas_principal, accompagnement, boisson | Métier ou technique, visibilité selon rôle | D5-A07 |
| libelle_groupe_snapshot | Libellé | Chaîne | Oui | — | Métier ou technique, visibilité selon rôle | D5-A07 |
| libelle_article_snapshot | Article | Chaîne | Oui | — | Métier ou technique, visibilité selon rôle | D5-A07 |
| reference_article_snapshot | Référence | Chaîne | Oui | — | Métier ou technique, visibilité selon rôle | D5-A07 |

### HISTORIQUE_STATUT_COMMANDE

Transition datée de statut, avec acteur ou origine. Source métier : RM-11/12/15 à RM-19/22/33. Règles opérationnelles : B3-01 à B3-10, F1-01 à F1-07. [Domaine D05](DATA-01-Domaine-05-Commandes-et-cuisine.md). Liens : AS-D05-06, AS-D05-11.

Trace historique avec dates et lien métier. Purge selon finalité. Réserves applicables selon le traitement : RES-10/11/21.

| Attribut | Responsabilité / sens | Nature conceptuelle | Présence | Contraintes et valeurs | Sensibilité | Référence |
| --- | --- | --- | --- | --- | --- | --- |
| id_historique | Identifiant | Entier | Oui | Unique | Métier ou technique, visibilité selon rôle | D5-A02 |
| statut_precedent | Avant | Énumération | Non | Nul au premier | Métier ou technique, visibilité selon rôle | D5-A17 |
| statut_nouveau | Après | Énumération | Oui | 7 valeurs | Métier ou technique, visibilité selon rôle | D5-A02 |
| date_heure | Date | Date-heure | Oui | — | Métier ou technique, visibilité selon rôle | D5-A02 |
| origine | Origine | Énumération | Oui | humaine, automatique | Métier ou technique, visibilité selon rôle | D5-A10 |
| motif | Motif | Chaîne | Non | — | Métier ou technique, visibilité selon rôle | D5-A10 |

### NUMERO_RETRAIT

Valeur publique de retrait dans le référentiel 001–300. Source métier : RM-11/12/15 à RM-19/22/33. Règles opérationnelles : B3-01 à B3-10, F1-01 à F1-07. [Domaine D05](DATA-01-Domaine-05-Commandes-et-cuisine.md). Liens : AS-D06-05.

Appliquer les durées, critères et purge prévus dans le domaine et la matrice D08. Réserves applicables selon le traitement : RES-10/11/21.

| Attribut | Responsabilité / sens | Nature conceptuelle | Présence | Contraintes et valeurs | Sensibilité | Référence |
| --- | --- | --- | --- | --- | --- | --- |
| id_numero | Identifiant du référentiel | Entier | Oui | Unique | Métier ou technique, visibilité selon rôle | D5-A14 |
| valeur | Numéro | Entier 1..300 | Oui | Unique, permanente | Métier ou technique, visibilité selon rôle | RM-11 |
| actif | Numéro utilisable | Booléen | Oui | — | Métier ou technique, visibilité selon rôle | D5-A14 |

### DEMANDE_ANNULATION

Demande du client et décision motivée administrative. Source métier : RM-11/12/15 à RM-19/22/33. Règles opérationnelles : B3-01 à B3-10, F1-01 à F1-07. [Domaine D05](DATA-01-Domaine-05-Commandes-et-cuisine.md). Liens : AS-D05-07, AS-D05-08, AS-D05-09, AS-D05-13, AS-D05-16, AS-D08-09.

Appliquer les durées, critères et purge prévus dans le domaine et la matrice D08. Réserves applicables selon le traitement : RES-10/11/21.

| Attribut | Responsabilité / sens | Nature conceptuelle | Présence | Contraintes et valeurs | Sensibilité | Référence |
| --- | --- | --- | --- | --- | --- | --- |
| id_demande | Identifiant | Entier | Oui | Unique | Métier ou technique, visibilité selon rôle | D5-A05 |
| date_demande | Date | Date-heure | Oui | — | Métier ou technique, visibilité selon rôle | D5-A05 |
| motif | Motif | Chaîne | Oui | — | Métier ou technique, visibilité selon rôle | RM-18 |
| statut_demande | État | Énumération | Oui | en_attente, acceptee, refusee | Métier ou technique, visibilité selon rôle | D5-A15 |
| date_decision | Décision | Date-heure | Non | — | Métier ou technique, visibilité selon rôle | D5-A16 |
| motif_decision | Justification de décision | Texte | Conditionnel | Obligatoire dès acceptation ou refus | Métier ou technique, visibilité selon rôle | B3-04, F1-02 |
| statut_constate_a_decision | Statut recontrôlé au moment d’appliquer la décision | Énumération du cycle commande | Conditionnel | Obligatoire lorsque la décision a pris effet | Métier ou technique, visibilité selon rôle | F1-04, F1-07 |

### VERIFICATION_QUANTITE_PREPAREE

Constat employé immuable des quantités par ligne de commande. Source métier : RM-11/12/15 à RM-19/22/33. Règles opérationnelles : B3-01 à B3-10, F1-01 à F1-07. [Domaine D05](DATA-01-Domaine-05-Commandes-et-cuisine.md). Liens : AS-D05-13, AS-D05-14, AS-D05-15, AS-D05-16, AS-D07-22.

Trace historique avec dates et lien métier. Purge selon finalité. Réserves applicables selon le traitement : RES-10/11/21.

| Attribut | Responsabilité / sens | Nature conceptuelle | Présence | Contraintes et valeurs | Sensibilité | Référence |
| --- | --- | --- | --- | --- | --- | --- |
| id_verification | Identifiant | Entier | Oui | Unique | Métier ou technique, visibilité selon rôle | B3-02 |
| date_verification | Horodatage du constat | Date-heure | Oui | Immuable pour ce constat | Métier ou technique, visibilité selon rôle | F1-03 |
| statut_constate | Statut observé | Énumération commande | Oui | Sert au recontrôle de fraîcheur | Métier ou technique, visibilité selon rôle | F1-04 |
| quantite_preparee | Quantité constatée préparée | Entier de comptage | Oui | De zéro à la quantité commandée | Métier ou technique, visibilité selon rôle | B3-03 |
| quantite_non_preparee | Quantité constatée non préparée | Entier de comptage | Oui | Préparée + non préparée = commandée | Métier ou technique, visibilité selon rôle | B3-03 |
| justification | Justification | Chaîne | Non | — | Métier ou technique, visibilité selon rôle | B3-02 |

## Domaine D06

### PAIEMENT

Tentative ou fait financier distinct constaté pour un engagement. Source métier : RM-07/11/13/14/23. Règles opérationnelles : B2-02 à B2-09, F2-01 à F2-09. [Domaine D06](DATA-01-Domaine-06-Paiements.md). Liens : AS-D06-01, AS-D06-02, AS-D06-03, AS-D06-04, AS-D06-08, AS-D07-14, AS-D08-10.

Appliquer les durées, critères et purge prévus dans le domaine et la matrice D08. Réserves applicables selon le traitement : RES-05/06/07/21.

| Attribut | Responsabilité / sens | Nature conceptuelle | Présence | Contraintes et valeurs | Sensibilité | Référence |
| --- | --- | --- | --- | --- | --- | --- |
| id_paiement | Identifiant | Entier | Oui | Unique | Métier ou technique, visibilité selon rôle | D6-A02 |
| montant_accepte_cents | Montant accepté | Entier | Oui | ≥ 0 | Financière restreinte | D6-A04 |
| montant_paye_cents | Montant payé | Entier | Non | ≥ 0 | Financière restreinte | D6-A04 |
| devise | Devise | Chaîne 3 | Oui | EUR | Financière restreinte | D6-A04 |
| statut | Statut | Énumération | Oui | 6 valeurs | Métier ou technique, visibilité selon rôle | D6-A05 |
| reference_checkout | Session Checkout | Référence opaque | Non | Rapprochement de la tentative d’origine, préservé comme preuve | Métier ou technique, visibilité selon rôle | D6-A01, F2-08 |
| reference_encaissement | Référence externe du fait financier constaté | Référence opaque | Conditionnel | Obligatoire si encaissement confirmé. Distincte par encaissement réel, jamais confondue avec ID d’événement. | Financière restreinte | F2-06, F2-08 |
| origine_constat | Origine du fait financier | Énumération conceptuelle | Oui | Tentative locale ou encaissement supplémentaire rapproché avec le même engagement | Métier ou technique, visibilité selon rôle | F2-06 |
| reference_paiement_prestataire | Référence Stripe de rapprochement | Référence opaque | Non | Rattachement à l’engagement. Unicité par reference_encaissement pour le fait financier. | Financière restreinte | D6-A06, F2-06 |
| cle_idempotence | Clé | Chaîne | Oui | Unique | Métier ou technique, visibilité selon rôle | D6-A07 |
| date_creation | Création | Date-heure | Oui | — | Métier ou technique, visibilité selon rôle | D6-A05 |
| date_confirmation | Confirmation | Date-heure | Non | — | Métier ou technique, visibilité selon rôle | D6-A05 |
| motif_echec | Motif | Chaîne | Non | — | Métier ou technique, visibilité selon rôle | D6-A06 |

### EVENEMENT_PAIEMENT

Événement financier reçu, authentifié et rapproché si possible. Source métier : RM-07/11/13/14/23. Règles opérationnelles : B2-02 à B2-09, F2-01 à F2-09. [Domaine D06](DATA-01-Domaine-06-Paiements.md). Liens : AS-D06-04.

Appliquer les durées, critères et purge prévus dans le domaine et la matrice D08. Réserves applicables selon le traitement : RES-05/06/07/21.

| Attribut | Responsabilité / sens | Nature conceptuelle | Présence | Contraintes et valeurs | Sensibilité | Référence |
| --- | --- | --- | --- | --- | --- | --- |
| id_evenement | Identifiant | Entier | Oui | Unique | Métier ou technique, visibilité selon rôle | D6-A07 |
| id_evenement_prestataire | ID Stripe | Chaîne | Oui | Unique | Métier ou technique, visibilité selon rôle | D6-A07 |
| type | Type | Chaîne | Oui | — | Métier ou technique, visibilité selon rôle | D6-A07 |
| date_reception | Réception | Date-heure | Oui | — | Métier ou technique, visibilité selon rôle | D6-A07 |
| signature_valide | Signature | Booléen | Oui | — | Métier ou technique, visibilité selon rôle | D6-A07 |
| statut_traitement | Traitement | Énumération | Oui | recu, traite, ignore, erreur | Métier ou technique, visibilité selon rôle | D6-A07 |
| reference_paiement | Paiement | Chaîne | Non | — | Métier ou technique, visibilité selon rôle | D6-A07 |

### HISTORIQUE_STATUT_PAIEMENT

Transition du cycle de la tentative ou du fait de paiement. Source métier : RM-07/11/13/14/23. Règles opérationnelles : B2-02 à B2-09, F2-01 à F2-09. [Domaine D06](DATA-01-Domaine-06-Paiements.md). Liens : AS-D06-03.

Trace historique avec dates et lien métier. Purge selon finalité. Réserves applicables selon le traitement : RES-05/06/07/21.

| Attribut | Responsabilité / sens | Nature conceptuelle | Présence | Contraintes et valeurs | Sensibilité | Référence |
| --- | --- | --- | --- | --- | --- | --- |
| id_historique | Identifiant | Entier | Oui | Unique | Métier ou technique, visibilité selon rôle | D6-A05 |
| statut_precedent | Avant | Énumération | Non | Nul au premier | Métier ou technique, visibilité selon rôle | D6-A05 |
| statut_nouveau | Après | Énumération | Oui | 6 valeurs | Métier ou technique, visibilité selon rôle | D6-A05 |
| date_heure | Date | Date-heure | Oui | — | Métier ou technique, visibilité selon rôle | D6-A05 |
| source | Source | Énumération | Oui | webhook, verification, systeme | Métier ou technique, visibilité selon rôle | D6-A08 |

### ATTRIBUTION_NUMERO_RETRAIT

Occupation datée d’une valeur de retrait pour un engagement. Source métier : RM-07/11/13/14/23. Règles opérationnelles : B2-02 à B2-09, F2-01 à F2-09. [Domaine D06](DATA-01-Domaine-06-Paiements.md). Liens : AS-D06-05, AS-D06-06, AS-D06-07, AS-D06-08.

Trace historique avec dates et lien métier. Purge selon finalité. Réserves applicables selon le traitement : RES-05/06/07/21.

| Attribut | Responsabilité / sens | Nature conceptuelle | Présence | Contraintes et valeurs | Sensibilité | Référence |
| --- | --- | --- | --- | --- | --- | --- |
| id_attribution | Identifiant | Entier | Oui | Unique | Métier ou technique, visibilité selon rôle | D6-A11 |
| valeur | Numéro | Entier 1..300 | Oui | Unique actif | Métier ou technique, visibilité selon rôle | D6-A17 |
| statut | État | Énumération | Oui | reserve, attribue, libere | Métier ou technique, visibilité selon rôle | D6-A11 |
| date_reservation | Réservation | Date-heure | Oui | — | Métier ou technique, visibilité selon rôle | D6-A11 |
| date_attribution | Attribution | Date-heure | Non | — | Métier ou technique, visibilité selon rôle | D6-A11 |
| date_liberation | Libération | Date-heure | Non | — | Métier ou technique, visibilité selon rôle | D6-A11 |

### COMPTEUR_NUMERO_RETRAIT

Position globale du cycle permanent des numéros. Source métier : RM-07/11/13/14/23. Règles opérationnelles : B2-02 à B2-09, F2-01 à F2-09. [Domaine D06](DATA-01-Domaine-06-Paiements.md). Liens : Coordination globale du cycle, aucun lien artificiel..

Appliquer les durées, critères et purge prévus dans le domaine et la matrice D08. Réserves applicables selon le traitement : RES-05/06/07/21.

| Attribut | Responsabilité / sens | Nature conceptuelle | Présence | Contraintes et valeurs | Sensibilité | Référence |
| --- | --- | --- | --- | --- | --- | --- |
| id_compteur | Identifiant | Entier | Oui | Unique | Métier ou technique, visibilité selon rôle | D6-A10 |
| prochaine_valeur | Prochaine valeur | Entier 1..300 | Oui | — | Métier ou technique, visibilité selon rôle | D6-A10 |
| date_maj | Mise à jour | Date-heure | Oui | — | Métier ou technique, visibilité selon rôle | D6-A10 |

## Domaine D07

### REPAS_RECUPERABLE

Lot physique préparé vérifié comme admissible. Source métier : RM-19 à RM-24, RM-29/35. Règles opérationnelles : B4-01 à B4-17, F3-01 à F3-17. [Domaine D07](DATA-01-Domaine-07-Anti-gaspillage-et-remboursements.md). Liens : AS-D07-01, AS-D07-02, AS-D07-03.

Préserver les valeurs engagées et faits historiques nécessaires. Durée à justifier. Réserves applicables selon le traitement : RES-07 à RES-11, RES-13.

| Attribut | Responsabilité / sens | Nature conceptuelle | Présence | Contraintes et valeurs | Sensibilité | Référence |
| --- | --- | --- | --- | --- | --- | --- |
| id_repas | Identifiant | Entier | Oui | Unique | Métier ou technique, visibilité selon rôle | D7-A01 |
| quantite | Quantité physique | Entier | Oui | > 0 | Métier ou technique, visibilité selon rôle | D7-A02 |
| etat | État | Énumération | Oui | eligible, affecte, vendu, retire | Métier ou technique, visibilité selon rôle | D7-A01 |
| date_disponibilite | Disponibilité | Date-heure | Oui | — | Métier ou technique, visibilité selon rôle | D7-A02 |
| echeance_sanitaire | Échéance | Date-heure | Oui | — | Métier ou technique, visibilité selon rôle | D7-A08 |
| date_controle | Contrôle | Date-heure | Non | — | Métier ou technique, visibilité selon rôle | D7-A07 |
| composition_preparee_et_allergenes | Composition réelle et informations obligatoires | Données alimentaires historiques | Conditionnel | Obligatoire avant publication, copiée depuis la préparation réellement constatée | Métier ou technique, visibilité selon rôle | B4-02, F3-04 |
| resultat_controle_sanitaire | Éligible ou impropre, motif et limite applicable | Constat daté | Conditionnel | Obligatoire avant publication et lors d’un retrait sanitaire | Métier ou technique, visibilité selon rôle | F3-04 |

### OFFRE_ANTI_GASPILLAGE

Mise en vente commerciale d’une quantité issue d’un lot unique. Source métier : RM-19 à RM-24, RM-29/35. Règles opérationnelles : B4-01 à B4-17, F3-01 à F3-17. [Domaine D07](DATA-01-Domaine-07-Anti-gaspillage-et-remboursements.md). Liens : AS-D04-04, AS-D05-12, AS-D07-03, AS-D07-04, AS-D07-08, AS-D07-11.

Préserver les valeurs engagées et faits historiques nécessaires. Durée à justifier. Réserves applicables selon le traitement : RES-07 à RES-11, RES-13.

| Attribut | Responsabilité / sens | Nature conceptuelle | Présence | Contraintes et valeurs | Sensibilité | Référence |
| --- | --- | --- | --- | --- | --- | --- |
| id_offre | Identifiant | Entier | Oui | Unique | Métier ou technique, visibilité selon rôle | D7-A01 |
| reference | Référence | Chaîne | Oui | Unique | Métier ou technique, visibilité selon rôle | D7-A01 |
| prix_origine_cents | Prix initial | Entier | Oui | ≥ 0 | Financière restreinte | D7-A10 |
| remise_pct | Remise | Décimal | Oui | 0..100 | Métier ou technique, visibilité selon rôle | D7-A09 |
| prix_vente_cents | Prix final | Montant entier en centimes | Oui | Strictement positif et au moins le minimum réellement applicable à la mise en vente | Financière restreinte | B4-07, F3-06 |
| quantite_publiee | Quantité | Entier | Oui | > 0 | Métier ou technique, visibilité selon rôle | D7-A02 |
| statut | État | Énumération | Oui | brouillon, disponible, epuisee, retiree, expiree | Métier ou technique, visibilité selon rôle | D7-A03 |
| echeance_retrait | Échéance | Date-heure | Oui | — | Métier ou technique, visibilité selon rôle | D7-A08 |
| date_publication | Publication | Date-heure | Non | — | Métier ou technique, visibilité selon rôle | D7-A03 |

### RESERVATION_OFFRE

Protection de quantité sur une offre pour un panier et créneau. Source métier : RM-19 à RM-24, RM-29/35. Règles opérationnelles : B4-01 à B4-17, F3-01 à F3-17. [Domaine D07](DATA-01-Domaine-07-Anti-gaspillage-et-remboursements.md). Liens : AS-D07-04, AS-D07-05, AS-D07-06, AS-D07-07, AS-D07-23.

Préserver les valeurs engagées et faits historiques nécessaires. Durée à justifier. Réserves applicables selon le traitement : RES-07 à RES-11, RES-13.

| Attribut | Responsabilité / sens | Nature conceptuelle | Présence | Contraintes et valeurs | Sensibilité | Référence |
| --- | --- | --- | --- | --- | --- | --- |
| id_reservation_offre | Identifiant | Entier | Oui | Unique | Métier ou technique, visibilité selon rôle | D7-A05 |
| quantite | Quantité | Entier | Oui | > 0 | Métier ou technique, visibilité selon rôle | D7-A05 |
| date_debut | Début | Date-heure | Oui | — | Métier ou technique, visibilité selon rôle | D7-A05 |
| date_expiration | Fin | Date-heure | Oui | ≤ échéance offre | Métier ou technique, visibilité selon rôle | D7-A05 |
| statut | État | Énumération | Oui | active, protegee, convertie, expiree, annulee | Métier ou technique, visibilité selon rôle | D7-A05 |

### HISTORIQUE_OFFRE

Trace des transitions et publications de l’offre. Source métier : RM-19 à RM-24, RM-29/35. Règles opérationnelles : B4-01 à B4-17, F3-01 à F3-17. [Domaine D07](DATA-01-Domaine-07-Anti-gaspillage-et-remboursements.md). Liens : AS-D07-08, AS-D07-09.

Trace historique avec dates et lien métier. Purge selon finalité. Réserves applicables selon le traitement : RES-07 à RES-11, RES-13.

| Attribut | Responsabilité / sens | Nature conceptuelle | Présence | Contraintes et valeurs | Sensibilité | Référence |
| --- | --- | --- | --- | --- | --- | --- |
| id_historique | Identifiant | Référence | Oui | Unique | Métier ou technique, visibilité selon rôle | F3-05/F3-10 à F3-15 |
| statut_precedent | État précédent | Énumération | Facultatif | Absent pour premier état | Métier ou technique, visibilité selon rôle | F3-05/F3-10 à F3-15 |
| statut_nouveau | État après | Énumération | Oui | Un des cinq états métier | Métier ou technique, visibilité selon rôle | F3-05/F3-10 à F3-15 |
| date_heure | Événement daté | Date-heure | Oui | Immuable | Métier ou technique, visibilité selon rôle | F3-05/F3-10 à F3-15 |
| auteur | Acteur ou origine | Référence | Conditionnel | Système sans faux acteur | Métier ou technique, visibilité selon rôle | F3-05/F3-10 à F3-15 |
| motif | Justification | Texte | Conditionnel | Requis selon transition | Métier ou technique, visibilité selon rôle | F3-05/F3-10 à F3-15 |

### PARAMETRE_REMISE

Plafond de remise configuré par l’administrateur. Source métier : RM-19 à RM-24, RM-29/35. Règles opérationnelles : B4-01 à B4-17, F3-01 à F3-17. [Domaine D07](DATA-01-Domaine-07-Anti-gaspillage-et-remboursements.md). Liens : AS-D07-10, AS-D07-12.

Appliquer les durées, critères et purge prévus dans le domaine et la matrice D08. Réserves applicables selon le traitement : RES-07 à RES-11, RES-13.

| Attribut | Responsabilité / sens | Nature conceptuelle | Présence | Contraintes et valeurs | Sensibilité | Référence |
| --- | --- | --- | --- | --- | --- | --- |
| id_parametre | Identifiant | Référence | Oui | Unique | Métier ou technique, visibilité selon rôle | F3-05/F3-10 à F3-15 |
| remise_max_pct | Plafond | Pourcentage | Oui | Bornes métier, aucun nouveau seuil | Métier ou technique, visibilité selon rôle | F3-05/F3-10 à F3-15 |
| date_debut | Début d’effet | Date-heure | Oui | Version du plafond | Métier ou technique, visibilité selon rôle | F3-05/F3-10 à F3-15 |
| date_fin | Fin d’effet | Date-heure | Facultatif | Versions actives non concurrentes | Métier ou technique, visibilité selon rôle | F3-05/F3-10 à F3-15 |
| auteur | Administrateur | Référence | Oui | Rôle Administrateur | Métier ou technique, visibilité selon rôle | F3-05/F3-10 à F3-15 |

### HISTORIQUE_REMISE

Trace d’un changement de plafond ou de remise d’offre. Source métier : RM-19 à RM-24, RM-29/35. Règles opérationnelles : B4-01 à B4-17, F3-01 à F3-17. [Domaine D07](DATA-01-Domaine-07-Anti-gaspillage-et-remboursements.md). Liens : AS-D07-10, AS-D07-11, AS-D07-13.

Trace historique avec dates et lien métier. Purge selon finalité. Réserves applicables selon le traitement : RES-07 à RES-11, RES-13.

| Attribut | Responsabilité / sens | Nature conceptuelle | Présence | Contraintes et valeurs | Sensibilité | Référence |
| --- | --- | --- | --- | --- | --- | --- |
| id_historique_remise | Identifiant | Référence | Oui | Unique | Métier ou technique, visibilité selon rôle | F3-05/F3-10 à F3-15 |
| ancienne_valeur | Valeur avant | Pourcentage | Facultatif | Absente lors de la création initiale | Métier ou technique, visibilité selon rôle | F3-05/F3-10 à F3-15 |
| nouvelle_valeur | Valeur validée | Pourcentage | Oui | Dans plafond applicable pour une offre | Métier ou technique, visibilité selon rôle | F3-05/F3-10 à F3-15 |
| date | Date de changement | Date-heure | Oui | Immuable | Métier ou technique, visibilité selon rôle | F3-05/F3-10 à F3-15 |
| auteur | Acteur autorisé | Référence | Oui | Admin si plafond | Métier ou technique, visibilité selon rôle | F3-05/F3-10 à F3-15 |
| prix_resultant | Prix après remise | Centimes | Conditionnel | Obligatoire pour l’offre, positif et admissible | Métier ou technique, visibilité selon rôle | F3-05/F3-10 à F3-15 |
| plafond_applicable | Repère et valeur de plafond | Pourcentage et référence | Oui | Version effectivement utilisée | Métier ou technique, visibilité selon rôle | F3-05/F3-10 à F3-15 |

### REMBOURSEMENT

Dossier de suivi du remboursement sur un paiement d’origine. Source métier : RM-19 à RM-24, RM-29/35. Règles opérationnelles : B4-01 à B4-17, F3-01 à F3-17. [Domaine D07](DATA-01-Domaine-07-Anti-gaspillage-et-remboursements.md). Liens : AS-D07-14, AS-D07-15, AS-D07-16, AS-D07-18, AS-D08-11.

Appliquer les durées, critères et purge prévus dans le domaine et la matrice D08. Réserves applicables selon le traitement : RES-07 à RES-11, RES-13.

| Attribut | Responsabilité / sens | Nature conceptuelle | Présence | Contraintes et valeurs | Sensibilité | Référence |
| --- | --- | --- | --- | --- | --- | --- |
| id_remboursement | Identifiant | Entier | Oui | Unique | Métier ou technique, visibilité selon rôle | D7-A16 |
| montant_cents | Montant | Entier | Oui | ≥ 0 | Financière restreinte | D7-A19 |
| statut | État du dossier | Énumération | Oui | Sept valeurs nommées au §14 | Métier ou technique, visibilité selon rôle | F3-14 |
| motif | Motif | Chaîne | Oui | — | Métier ou technique, visibilité selon rôle | D7-A16 |
| reference_interne | Référence | Chaîne | Oui | Unique | Métier ou technique, visibilité selon rôle | D7-A21 |
| date_cloture | Clôture effective | Date-heure | Non | Renseignée lorsque les droits et opérations ne laissent plus d’action ouverte | Métier ou technique, visibilité selon rôle | F3-14 |
| motif_a_zero | Justification du montant nul | Texte | Conditionnel | Obligatoire si Non remboursable. Aucun appel de zéro et validation juridique à apprécier. | Métier ou technique, visibilité selon rôle | F3-15 |

### HISTORIQUE_STATUT_REMBOURSEMENT

Transition datée et motivée de l’état du dossier. Source métier : RM-19 à RM-24, RM-29/35. Règles opérationnelles : B4-01 à B4-17, F3-01 à F3-17. [Domaine D07](DATA-01-Domaine-07-Anti-gaspillage-et-remboursements.md). Liens : AS-D07-16, AS-D07-17.

Trace historique avec dates et lien métier. Purge selon finalité. Réserves applicables selon le traitement : RES-07 à RES-11, RES-13.

| Attribut | Responsabilité / sens | Nature conceptuelle | Présence | Contraintes et valeurs | Sensibilité | Référence |
| --- | --- | --- | --- | --- | --- | --- |
| id_historique | Identifiant | Référence | Oui | Unique | Métier ou technique, visibilité selon rôle | F3-05/F3-10 à F3-15 |
| statut_precedent | État avant | Énumération | Facultatif | Absent à l’ouverture | Métier ou technique, visibilité selon rôle | F3-05/F3-10 à F3-15 |
| statut_nouveau | État après | Énumération | Oui | Sept états dossier | Métier ou technique, visibilité selon rôle | F3-05/F3-10 à F3-15 |
| date | Horodatage | Date-heure | Oui | Immuable | Métier ou technique, visibilité selon rôle | F3-05/F3-10 à F3-15 |
| acteur | Acteur humain ou origine système | Référence | Conditionnel | Origine système possible | Personnelle ou preuve restreinte selon le contexte | F3-05/F3-10 à F3-15 |
| motif | Raison de la transition | Texte | Conditionnel | Notamment clôture, erreur ou refus | Métier ou technique, visibilité selon rôle | F3-05/F3-10 à F3-15 |

### TENTATIVE_REMBOURSEMENT

Essai externe pour une autorisation financière existante. Source métier : RM-19 à RM-24, RM-29/35. Règles opérationnelles : B4-01 à B4-17, F3-01 à F3-17. [Domaine D07](DATA-01-Domaine-07-Anti-gaspillage-et-remboursements.md). Liens : AS-D07-20.

Trace historique avec dates et lien métier. Purge selon finalité. Réserves applicables selon le traitement : RES-07 à RES-11, RES-13.

| Attribut | Responsabilité / sens | Nature conceptuelle | Présence | Contraintes et valeurs | Sensibilité | Référence |
| --- | --- | --- | --- | --- | --- | --- |
| id_tentative | Identifiant | Référence | Oui | Unique | Métier ou technique, visibilité selon rôle | F3-05/F3-10 à F3-15 |
| montant_cents | Montant demandé | Centimes | Oui | Correspond au montant autorisé | Financière restreinte | F3-05/F3-10 à F3-15 |
| devise | Devise | Code | Oui | Cohérente avec le paiement | Financière restreinte | F3-05/F3-10 à F3-15 |
| reference_stripe | Résultat financier référencé | Référence opaque | Facultatif | Unique pour le fait externe | Personnelle ou preuve restreinte selon le contexte | F3-05/F3-10 à F3-15 |
| cle_idempotence | Identifiant stable de l’appel | Référence opaque | Oui | Associée à l’opération logique compatible | Métier ou technique, visibilité selon rôle | F3-05/F3-10 à F3-15 |
| resultat | État technique | Énumération | Conditionnel | Conserver incertitude tant qu’indéterminé | Métier ou technique, visibilité selon rôle | F3-05/F3-10 à F3-15 |
| date | Début et fin | Date-heure | Conditionnel | Début obligatoire. Fin quand connue. | Métier ou technique, visibilité selon rôle | F3-05/F3-10 à F3-15 |

### DETAIL_REMBOURSEMENT

Élément du calcul et preuve de l’opération autorisée. Source métier : RM-19 à RM-24, RM-29/35. Règles opérationnelles : B4-01 à B4-17, F3-01 à F3-17. [Domaine D07](DATA-01-Domaine-07-Anti-gaspillage-et-remboursements.md). Liens : AS-D07-21, AS-D07-22, AS-D07-23, AS-D07-24.

Appliquer les durées, critères et purge prévus dans le domaine et la matrice D08. Réserves applicables selon le traitement : RES-07 à RES-11, RES-13.

| Attribut | Responsabilité / sens | Nature conceptuelle | Présence | Contraintes et valeurs | Sensibilité | Référence |
| --- | --- | --- | --- | --- | --- | --- |
| id_detail | Identifiant | Référence | Oui | Unique | Métier ou technique, visibilité selon rôle | F3-05/F3-10 à F3-15 |
| type | Nature du calcul | Énumération | Oui | Partie non préparée, complément, intégral ou autre justification admissible | Métier ou technique, visibilité selon rôle | F3-05/F3-10 à F3-15 |
| montant_cents | Contribution | Centimes | Oui | Positif ou nul selon détail | Financière restreinte | F3-05/F3-10 à F3-15 |
| reference_ligne | Ligne concernée | Référence | Conditionnel | Si justification par ligne | Métier ou technique, visibilité selon rôle | F3-05/F3-10 à F3-15 |
| reference_verification | Constat utilisé | Référence | Conditionnel | Si calcul lié aux quantités préparées | Métier ou technique, visibilité selon rôle | F3-05/F3-10 à F3-15 |
| reference_revente | Réservation convertie et preuve de retrait | Référence | Conditionnel | Exigée si complément. Quantité/valeur non réutilisée. | Métier ou technique, visibilité selon rôle | F3-05/F3-10 à F3-15 |
| justification | Motif du détail | Texte | Oui | Expurgé et cohérent | Métier ou technique, visibilité selon rôle | F3-05/F3-10 à F3-15 |

### OPERATION_REMBOURSEMENT

Montant positif autorisé et suivi comme unité financière. Source métier : RM-19 à RM-24, RM-29/35. Règles opérationnelles : B4-01 à B4-17, F3-01 à F3-17. [Domaine D07](DATA-01-Domaine-07-Anti-gaspillage-et-remboursements.md). Liens : AS-D07-18, AS-D07-19, AS-D07-20, AS-D07-21, AS-D08-12.

Trace historique avec dates et lien métier. Purge selon finalité. Réserves applicables selon le traitement : RES-07 à RES-11, RES-13.

| Attribut | Responsabilité / sens | Nature conceptuelle | Présence | Contraintes et valeurs | Sensibilité | Référence |
| --- | --- | --- | --- | --- | --- | --- |
| id_operation | Identifiant | Entier | Oui | Unique | Métier ou technique, visibilité selon rôle | B4-12 |
| montant_autorise_cents | Montant autorisé | Entier | Oui | > 0 | Financière restreinte | B4-13 |
| statut | État | Énumération | Oui | autorisee, engagee, confirmee, echouee, incertaine | Métier ou technique, visibilité selon rôle | B4-12 |
| date_validation | Validation | Date-heure | Oui | — | Métier ou technique, visibilité selon rôle | B4-12 |
| reference_operation | Référence | Chaîne | Oui | Unique | Métier ou technique, visibilité selon rôle | B4-13 |
| reference_paiement | Paiement d’origine | Chaîne | Oui | — | Métier ou technique, visibilité selon rôle | B4-12 |
| justification | Justification | Chaîne | Oui | — | Métier ou technique, visibilité selon rôle | B4-12 |

## Domaine D08

### NOTIFICATION

Message interne lié à un événement réel et à son destinataire. Source métier : RM-25 à RM-31, RM-36. Règles opérationnelles : B5-01 à B5-21, F4/F5. [Domaine D08](DATA-01-Domaine-08-Notifications-audit-et-RGPD.md). Liens : AS-D08-01, AS-D08-08, AS-D08-09, AS-D08-10, AS-D08-11, AS-D08-12.

Appliquer les durées, critères et purge prévus dans le domaine et la matrice D08. Réserves applicables selon le traitement : RES-12 et RES-14 à RES-20/22.

| Attribut | Responsabilité / sens | Nature conceptuelle | Présence | Contraintes et valeurs | Sensibilité | Référence |
| --- | --- | --- | --- | --- | --- | --- |
| id | Identifiant | Référence | Oui | Unique | Métier ou technique, visibilité selon rôle | F4-02 à F4-13/F5-03 à F5-13 |
| type | Type d’événement | Énumération | Oui | Neuf types D08 §11 | Métier ou technique, visibilité selon rôle | F4-02 à F4-13/F5-03 à F5-13 |
| destinataire | Compte autorisé | Référence | Oui | Un seul destinataire | Métier ou technique, visibilité selon rôle | F4-02 à F4-13/F5-03 à F5-13 |
| reference_metier | Objet source | Référence typée | Oui | Source principale selon type | Métier ou technique, visibilité selon rôle | F4-02 à F4-13/F5-03 à F5-13 |
| cle_evenement | Événement réel | Référence | Oui | Déduplication par événement + destinataire + canal | Métier ou technique, visibilité selon rôle | F4-02 à F4-13/F5-03 à F5-13 |
| date_creation | Création | Date-heure | Oui | Dans transaction métier | Métier ou technique, visibilité selon rôle | F4-02 à F4-13/F5-03 à F5-13 |
| date_lecture | Lecture | Date-heure | Facultatif | Vide si non lue | Métier ou technique, visibilité selon rôle | F4-02 à F4-13/F5-03 à F5-13 |
| message | Contenu utile | Texte | Oui | Minimisé et contrôlé | Métier ou technique, visibilité selon rôle | F4-02 à F4-13/F5-03 à F5-13 |

### ENVOI_EMAIL

Email métier ou de sécurité logique, persisté avant envoi. Source métier : RM-25 à RM-31, RM-36. Règles opérationnelles : B5-01 à B5-21, F4/F5. [Domaine D08](DATA-01-Domaine-08-Notifications-audit-et-RGPD.md). Liens : AS-D08-02, AS-D08-03, AS-D08-13.

Appliquer les durées, critères et purge prévus dans le domaine et la matrice D08. Réserves applicables selon le traitement : RES-12 et RES-14 à RES-20/22.

| Attribut | Responsabilité / sens | Nature conceptuelle | Présence | Contraintes et valeurs | Sensibilité | Référence |
| --- | --- | --- | --- | --- | --- | --- |
| id | Identifiant | Référence | Oui | Unique | Métier ou technique, visibilité selon rôle | F4-02 à F4-13/F5-03 à F5-13 |
| type | Catégorie et circuit | Énumération | Oui | Métiers ou sécurité existants | Métier ou technique, visibilité selon rôle | F4-02 à F4-13/F5-03 à F5-13 |
| destinataire | Adresse utilisée | Coordonnée | Oui | Accès restreint | Métier ou technique, visibilité selon rôle | F4-02 à F4-13/F5-03 à F5-13 |
| reference_evenement | Événement et canal | Référence | Oui | Unique par destinataire et canal | Métier ou technique, visibilité selon rôle | F4-02 à F4-13/F5-03 à F5-13 |
| statut | État | Énumération | Oui | Cinq statuts. Voir D08 §16. | Métier ou technique, visibilité selon rôle | F4-02 à F4-13/F5-03 à F5-13 |
| date_creation | Création | Date-heure | Oui | Atomique avec événement métier | Métier ou technique, visibilité selon rôle | F4-02 à F4-13/F5-03 à F5-13 |
| prise_en_charge | Début et échéance temporaire | Dates | Conditionnel | Pendant traitement | Métier ou technique, visibilité selon rôle | F4-02 à F4-13/F5-03 à F5-13 |
| reference_et_correlation | Identifiants utiles | Référence opaque | Conditionnel | Lien protégé si sécurité | Métier ou technique, visibilité selon rôle | F4-02 à F4-13/F5-03 à F5-13 |

### TENTATIVE_ENVOI_EMAIL

Exécution technique d’un envoi, avec résultat traçable. Source métier : RM-25 à RM-31, RM-36. Règles opérationnelles : B5-01 à B5-21, F4/F5. [Domaine D08](DATA-01-Domaine-08-Notifications-audit-et-RGPD.md). Liens : AS-D08-03.

Trace historique avec dates et lien métier. Purge selon finalité. Réserves applicables selon le traitement : RES-12 et RES-14 à RES-20/22.

| Attribut | Responsabilité / sens | Nature conceptuelle | Présence | Contraintes et valeurs | Sensibilité | Référence |
| --- | --- | --- | --- | --- | --- | --- |
| id | Identifiant | Référence | Oui | Unique | Métier ou technique, visibilité selon rôle | F4-02 à F4-13/F5-03 à F5-13 |
| reference_envoi | Envoi logique | Référence | Oui | Une tentative concerne un envoi | Métier ou technique, visibilité selon rôle | F4-02 à F4-13/F5-03 à F5-13 |
| debut_fin | Dates de tentative | Dates | Conditionnel | Début obligatoire | Métier ou technique, visibilité selon rôle | F4-02 à F4-13/F5-03 à F5-13 |
| resultat | Résultat et éventuelle incertitude | Énumération technique | Conditionnel | Quand connu. Incertitude durablement traçable. | Métier ou technique, visibilité selon rôle | F4-02 à F4-13/F5-03 à F5-13 |
| erreur | Erreur expurgée | Texte | Facultatif | Sans secret | Métier ou technique, visibilité selon rôle | F4-02 à F4-13/F5-03 à F5-13 |

### JOURNAL_AUDIT

Action sensible auditée avec ressources et données minimisées. Source métier : RM-25 à RM-31, RM-36. Règles opérationnelles : B5-01 à B5-21, F4/F5. [Domaine D08](DATA-01-Domaine-08-Notifications-audit-et-RGPD.md). Liens : AS-D08-04.

Appliquer les durées, critères et purge prévus dans le domaine et la matrice D08. Réserves applicables selon le traitement : RES-12 et RES-14 à RES-20/22.

| Attribut | Responsabilité / sens | Nature conceptuelle | Présence | Contraintes et valeurs | Sensibilité | Référence |
| --- | --- | --- | --- | --- | --- | --- |
| id | Identifiant | Référence | Oui | Unique | Métier ou technique, visibilité selon rôle | F4-02 à F4-13/F5-03 à F5-13 |
| date | Constat daté | Date-heure | Oui | Immuable jusqu’à purge autorisée | Métier ou technique, visibilité selon rôle | F4-02 à F4-13/F5-03 à F5-13 |
| action_resultat | Action et résultat | Codes documentés | Oui | Champs minimisés | Métier ou technique, visibilité selon rôle | F4-02 à F4-13/F5-03 à F5-13 |
| acteur_origine | Acteur et origine | Référence et code | Conditionnel | Acteur absent pour système | Personnelle ou preuve restreinte selon le contexte | F4-02 à F4-13/F5-03 à F5-13 |
| ressource_correlation | Cible et lien utile | Références | Conditionnel | Aucune charge utile exhaustive | Métier ou technique, visibilité selon rôle | F4-02 à F4-13/F5-03 à F5-13 |

### DEMANDE_RGPD

Exercice d’un droit avec contact et compte éventuellement absent. Source métier : RM-25 à RM-31, RM-36. Règles opérationnelles : B5-01 à B5-21, F4/F5. [Domaine D08](DATA-01-Domaine-08-Notifications-audit-et-RGPD.md). Liens : AS-D08-05, AS-D08-06.

Appliquer les durées, critères et purge prévus dans le domaine et la matrice D08. Réserves applicables selon le traitement : RES-12 et RES-14 à RES-20/22.

| Attribut | Responsabilité / sens | Nature conceptuelle | Présence | Contraintes et valeurs | Sensibilité | Référence |
| --- | --- | --- | --- | --- | --- | --- |
| id | Identifiant | Référence | Oui | Unique | Métier ou technique, visibilité selon rôle | F4-02 à F4-13/F5-03 à F5-13 |
| type | Droit concerné | Énumération | Oui | Droits applicables §20 | Métier ou technique, visibilité selon rôle | F4-02 à F4-13/F5-03 à F5-13 |
| contact_canal | Canal et contact | Coordonnée et code | Oui | Minimal, compte facultatif | Personnelle ou preuve restreinte selon le contexte | F4-02 à F4-13/F5-03 à F5-13 |
| reception_echeance | Réception et date limite | Dates | Oui | Article 12 | Métier ou technique, visibilité selon rôle | F4-02 à F4-13/F5-03 à F5-13 |
| prolongation | Date et motif de prolongation | Date et texte | Facultatif | Information dans le premier mois si prolongée | Métier ou technique, visibilité selon rôle | F4-02 à F4-13/F5-03 à F5-13 |
| verification | Contrôle d’identité proportionné | Constat | Conditionnel | Sans justificatif systématique | Métier ou technique, visibilité selon rôle | F4-02 à F4-13/F5-03 à F5-13 |
| statut | État | Énumération | Oui | Cinq statuts | Métier ou technique, visibilité selon rôle | F4-02 à F4-13/F5-03 à F5-13 |
| reponse | Date et motif de réponse | Date et texte | Conditionnel | Clôture et motifs si refus | Métier ou technique, visibilité selon rôle | F4-02 à F4-13/F5-03 à F5-13 |
| date_cloture | Clôture distincte | Date-heure | Facultatif | Documenter si fin effective | Métier ou technique, visibilité selon rôle | F4-02 à F4-13/F5-03 à F5-13 |

### HISTORIQUE_DEMANDE_RGPD

Trace des transitions de la demande d’exercice de droits. Source métier : RM-25 à RM-31, RM-36. Règles opérationnelles : B5-01 à B5-21, F4/F5. [Domaine D08](DATA-01-Domaine-08-Notifications-audit-et-RGPD.md). Liens : AS-D08-06, AS-D08-07.

Trace historique avec dates et lien métier. Purge selon finalité. Réserves applicables selon le traitement : RES-12 et RES-14 à RES-20/22.

| Attribut | Responsabilité / sens | Nature conceptuelle | Présence | Contraintes et valeurs | Sensibilité | Référence |
| --- | --- | --- | --- | --- | --- | --- |
| id | Identifiant | Référence | Oui | Unique | Métier ou technique, visibilité selon rôle | F4-02 à F4-13/F5-03 à F5-13 |
| ancien_nouveau | Transition | Énumérations | Conditionnel | Premier historique sans ancien état | Métier ou technique, visibilité selon rôle | F4-02 à F4-13/F5-03 à F5-13 |
| date | Date | Date-heure | Oui | Immuable jusqu’à purge autorisée | Métier ou technique, visibilité selon rôle | F4-02 à F4-13/F5-03 à F5-13 |
| acteur_ou_origine | Auteur habilité ou système | Référence et code | Oui | Aucun faux utilisateur | Personnelle ou preuve restreinte selon le contexte | F4-02 à F4-13/F5-03 à F5-13 |
| motif | Raison du changement | Texte | Conditionnel | Notamment de refus ou clôture | Métier ou technique, visibilité selon rôle | F4-02 à F4-13/F5-03 à F5-13 |
