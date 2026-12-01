# DATA-01 — Domaine 01 — Comptes et sécurité

**Projet :** Food sur commande — DWWM.  
**Statut :** modèle conceptuel consolidé, en attente de validation ChatGPT et du chef de projet.  
**Périmètre :** comptes, rôles, sessions, jetons, connexion, TOTP, CGV.  
**Hors périmètre :** commandes, paiements, catalogue, audit détaillé (domaine 08).

## 1. Objectif et périmètre

Décrire les données nécessaires pour :

- créer et authentifier un compte ;
- attribuer un rôle fixe ;
- vérifier un email et réinitialiser un mot de passe ;
- limiter les tentatives de connexion et de TOTP ;
- configurer le second facteur de l’administrateur ;
- révoquer les accès ;
- conserver la preuve d’acceptation des CGV.

Aucun MCD global, MLD, MPD ni SQL n’est produit.

## 2. Règles métier et arbitrages

### Règles

- **RM-25** : inscription, email unique, champs minimaux, CGV.
- **RM-26** : mot de passe, échecs, réinitialisation, TOTP admin, déconnexion.
- **RM-27** : trois rôles fixes, contrôle serveur.
- **RM-30** : gestion des employés, activation, désactivation.
- **RM-31** : gestion des clients et demande de suppression.
- **RM-36** : minimisation, droits, journalisation, aucune donnée bancaire.
- **V07** : contrôle serveur des permissions.
- **V08** : conformité et réserves.

### Arbitrages A1 à A20

Les vingt arbitrages validés sont conservés. Points structurants :

- A1 : permissions dans le code PHP, pas de table `Permission`.
- A2 : `JETON_SECURITE` commune à trois usages.
- A3 : sessions MariaDB révocables ; Redis facultatif.
- A4 : `SECRET_TOTP` séparé, chiffré, un seul actif.
- A5 : dix codes de secours hachés, usage unique.
- A6 : 60/24 h, 30/12 h, 15/8 h.
- A7 : email 24 h, reset 30 min.
- A8 : durées RGPD à déterminer.
- A9 : accès employé opérationnel.
- A10 : CGV versionnées, document et preuve datée.
- A11 : invitation 48 h, usage unique, renouvelable.
- A12 : cinq échecs TOTP/codes, blocage 15 min.
- A13 : TOTP 6 chiffres, 30 s, ±1, non réutilisable.
- A14 : dix codes de 16 caractères, affichés une fois.
- A15 : purge quotidienne des sessions.
- A16 : conservation des journaux à déterminer.
- A17 : suppression ou anonymisation.
- A18 : minimisation IP/navigateur.
- A19 : pas d’accès employé aux données inutiles.
- A20 : trois emails/heure, 60 s, ancien jeton invalidé.

### Arbitrages complémentaires N1 à N5, N11 et N12

- **N1** : cinq échecs consécutifs, blocage 15 min, compteur par compte connu et limitation des identifiants inconnus.
- **N2** : tentatives pendant le blocage refusées, sans prolongation automatique.
- **N3** : premier administrateur créé par procédure d’installation sécurisée en ligne de commande, sans inscription publique ni mot de passe par défaut.
- **N4** : codes de secours prioritaires ; procédure exceptionnelle auditée si tout est perdu.
- **N5** : réactivation admin = nouvelle configuration TOTP et nouveaux codes.
- **N11** : session TOTP restreinte de 10 minutes maximum, sans accès admin, renouvellement après validation.
- **N12** : configuration interrompue = secret provisoire invalidé lors d’une nouvelle configuration.

## 3. Entités

| Entité | Rôle |
|---|---|
| `ROLE` | Trois rôles fixes |
| `UTILISATEUR` | Compte client, employé ou admin |
| `SESSION` | Session complète ou restreinte TOTP |
| `JETON_SECURITE` | Vérification email, reset, invitation |
| `TENTATIVE_CONNEXION` | Échecs de connexion |
| `SECRET_TOTP` | Secret provisoire, actif ou révoqué |
| `CODE_SECOURS_TOTP` | Dix codes hachés |
| `TENTATIVE_TOTP` | Échecs TOTP et codes de secours |
| `VERSION_CGV` | Version et document des CGV |
| `CONSENTEMENT_CGV` | Preuve datée d’acceptation |

## 4. Dictionnaire des données

| Entité | Propriété | Signification | Domaine | Obl. | Contraintes | Exemple | Règle |
|---|---|---|---|---|---|---|---|
| `ROLE` | `id_role` | Identifiant | Entier | Oui | Unique | 1 | RM-27 |
| `ROLE` | `code` | Code fixe | Chaîne 20 | Oui | `client`, `employe`, `admin` | admin | RM-27 |
| `ROLE` | `libelle` | Libellé | Chaîne 50 | Oui | — | Administrateur | RM-27 |
| `UTILISATEUR` | `id_utilisateur` | Identifiant | Entier | Oui | Unique | 42 | RM-25 |
| `UTILISATEUR` | `email` | Email de connexion | Chaîne 254 | Conditionnel | Unique si non nul ; nul si anonymisé | client@example.fr | RM-25 |
| `UTILISATEUR` | `mot_de_passe_hash` | Argon2id | Chaîne | Conditionnel | Obligatoire si actif | `$argon2id$...` | RM-26 |
| `UTILISATEUR` | `nom` | Nom | Chaîne 100 | Conditionnel | Obligatoire si actif/en attente | Dupont | RM-25 |
| `UTILISATEUR` | `prenom` | Prénom | Chaîne 100 | Conditionnel | Obligatoire si actif/en attente | Marie | RM-25 |
| `UTILISATEUR` | `telephone` | Téléphone | Chaîne 20 | Conditionnel | Obligatoire si actif/en attente | 0692000000 | RM-25 |
| `UTILISATEUR` | `statut_compte` | État | Énumération | Oui | en_attente_activation, actif, inactif, anonymise | actif | RM-30 |
| `UTILISATEUR` | `email_verifie` | Email vérifié | Booléen | Oui | Faux par défaut | vrai | RM-25 |
| `UTILISATEUR` | `date_verification_email` | Date de vérification | Date-heure | Non | Obligatoire si vérifié | 2026-11-30 10:00 | RM-25 |
| `UTILISATEUR` | `date_creation` | Création | Date-heure | Oui | — | 2026-11-30 09:00 | RM-25 |
| `UTILISATEUR` | `date_maj` | Mise à jour | Date-heure | Oui | — | 2026-11-30 10:00 | RM-31 |
| `UTILISATEUR` | `date_desactivation` | Désactivation | Date-heure | Non | — | — | RM-30 |
| `UTILISATEUR` | `date_anonymisation` | Anonymisation | Date-heure | Non | — | — | A17 |
| `UTILISATEUR` | `date_invitation_envoyee` | Invitation | Date-heure | Non | Compte en attente | 2026-11-30 09:10 | A11 |
| `UTILISATEUR` | `date_activation` | Activation | Date-heure | Non | Après mot de passe | 2026-11-30 09:20 | A11 |
| `UTILISATEUR` | `mot_de_passe_modifie_le` | Dernier changement | Date-heure | Conditionnel | Obligatoire si actif ; nul sinon | 2026-11-30 09:20 | RM-26 |
| `UTILISATEUR` | `nb_echecs_consecutifs` | Compteur d’échecs | Entier | Oui | Initial 0 ; incrément transactionnel | 4 | S1 |
| `UTILISATEUR` | `date_fin_blocage_connexion` | Fin du blocage | Date-heure | Non | Contrôlée à chaque connexion | 2026-11-30 10:15 | S1, S2 |
| `SESSION` | `id_session` | Identifiant | Entier | Oui | Unique | 9001 | A3 |
| `SESSION` | `jeton_hash` | Empreinte | Chaîne | Oui | Unique | `sha256...` | A3 |
| `SESSION` | `type_session` | Type | Énumération | Oui | complete, restreinte_totp | complete | N11 |
| `SESSION` | `date_creation` | Début | Date-heure | Oui | — | 2026-11-30 09:30 | A3 |
| `SESSION` | `derniere_activite` | Dernière activité | Date-heure | Oui | Mise à jour serveur | 2026-11-30 09:40 | A6 |
| `SESSION` | `date_expiration_inactivite` | Expiration inactivité | Date-heure | Oui | 60/30/15 min | 2026-11-30 09:55 | A6 |
| `SESSION` | `date_expiration_absolue` | Expiration absolue | Date-heure | Oui | 24/12/8 h ; 10 min si restreinte | 2026-11-30 17:30 | A6, N11 |
| `SESSION` | `statut` | État | Énumération | Oui | active, expiree, revoquee | active | A3 |
| `SESSION` | `date_revocation` | Révocation | Date-heure | Non | — | — | A3 |
| `SESSION` | `motif_revocation` | Cause | Chaîne | Non | deconnexion, reset, desactivation, admin | — | A3 |
| `SESSION` | `adresse_ip` | IP | Chaîne | Non | Minimisée | 192.0.2.1 | A18 |
| `SESSION` | `agent_utilisateur` | Navigateur | Chaîne | Non | Minimisé | Firefox | A18 |
| `JETON_SECURITE` | `id_jeton` | Identifiant | Entier | Oui | Unique | 5001 | A2 |
| `JETON_SECURITE` | `type_jeton` | Type | Énumération | Oui | verification_email, reinitialisation, invitation_employe | verification_email | A2 |
| `JETON_SECURITE` | `hash_jeton` | Empreinte | Chaîne | Oui | Unique | `sha256...` | A7 |
| `JETON_SECURITE` | `date_creation` | Création | Date-heure | Oui | — | 2026-11-30 09:00 | A7 |
| `JETON_SECURITE` | `date_expiration` | Expiration | Date-heure | Oui | 24 h, 30 min, 48 h | 2026-12-01 09:00 | A7, A11 |
| `JETON_SECURITE` | `date_consommation` | Consommation | Date-heure | Non | Atomique | — | A7 |
| `JETON_SECURITE` | `statut` | État | Énumération | Oui | actif, consomme, expire, revoque | actif | A7 |
| `TENTATIVE_CONNEXION` | `id_tentative` | Identifiant | Entier | Oui | Unique | 7001 | RM-26 |
| TENTATIVE_CONNEXION | repere_limitation | Référence technique minimisée pour limiter les tentatives | Identifiant opaque | Conditionnel | Utilisateur interne si connu, sinon repère temporaire distinct du journal durable. Aucun email brut obligatoire. | compte-test-A | F5-01, F5-16 |
| `TENTATIVE_CONNEXION` | `date_heure` | Date | Date-heure | Oui | — | 2026-11-30 10:00 | RM-26 |
| `TENTATIVE_CONNEXION` | `succes` | Résultat | Booléen | Oui | — | faux | RM-26 |
| `TENTATIVE_CONNEXION` | `adresse_ip` | IP | Chaîne | Non | Minimisée | 192.0.2.1 | A18 |
| `SECRET_TOTP` | `id_secret_totp` | Identifiant | Entier | Oui | Unique | 8001 | A4 |
| `SECRET_TOTP` | `secret_chiffre` | Secret chiffré | Chaîne | Oui | Clé hors base | `chiffre...` | A4 |
| `SECRET_TOTP` | `statut_secret` | État | Énumération | Oui | provisoire, actif, revoque | actif | A4, N12 |
| `SECRET_TOTP` | `date_creation` | Création | Date-heure | Oui | — | 2026-11-30 10:00 | A4 |
| `SECRET_TOTP` | `date_activation` | Activation | Date-heure | Non | — | 2026-11-30 10:05 | A4 |
| `SECRET_TOTP` | `date_revocation` | Révocation | Date-heure | Non | — | — | A4 |
| `SECRET_TOTP` | `motif_revocation` | Cause | Chaîne | Non | rotation, perte, désactivation | — | A4 |
| `SECRET_TOTP` | `dernier_pas_accepte` | Dernier pas TOTP | Entier | Non | Nul au départ ; croissant | 58000000 | A13 |
| `SECRET_TOTP` | `nb_echecs_totp_consecutifs` | Compteur TOTP/codes | Entier | Oui | Initial 0 ; commun aux deux types | 3 | S1, A12 |
| `SECRET_TOTP` | `date_fin_blocage_totp` | Fin de blocage | Date-heure | Non | Cinq échecs / 15 min | 2026-11-30 10:20 | A12 |
| `CODE_SECOURS_TOTP` | `id_code_secours` | Identifiant | Entier | Oui | Unique | 9001 | A5 |
| `CODE_SECOURS_TOTP` | `hash_code` | Empreinte | Chaîne | Oui | Unique | `sha256...` | A14 |
| `CODE_SECOURS_TOTP` | `numero_ordre` | Position | Entier | Oui | 1..10 | 1 | A5 |
| `CODE_SECOURS_TOTP` | `date_generation` | Génération | Date-heure | Oui | — | 2026-11-30 10:05 | A5 |
| `CODE_SECOURS_TOTP` | `date_utilisation` | Utilisation | Date-heure | Non | Atomique | — | A5 |
| `CODE_SECOURS_TOTP` | `statut` | État | Énumération | Oui | actif, utilise, invalide | actif | A5 |
| `TENTATIVE_TOTP` | `id_tentative_totp` | Identifiant | Entier | Oui | Unique | 10001 | A12 |
| `TENTATIVE_TOTP` | `date_heure` | Date | Date-heure | Oui | — | 2026-11-30 10:10 | A12 |
| `TENTATIVE_TOTP` | `succes` | Résultat | Booléen | Oui | — | faux | A12 |
| `TENTATIVE_TOTP` | `type_code` | Type | Énumération | Oui | totp, code_secours | totp | A12 |
| `TENTATIVE_TOTP` | `adresse_ip` | IP | Chaîne | Non | Minimisée | 192.0.2.1 | A18 |
| `VERSION_CGV` | `id_version_cgv` | Identifiant | Entier | Oui | Unique | 1 | A10 |
| `VERSION_CGV` | `numero_version` | Version | Chaîne 20 | Oui | Unique | 1.0 | A10 |
| `VERSION_CGV` | `date_publication` | Publication | Date-heure | Oui | — | 2026-11-01 | A10 |
| `VERSION_CGV` | `empreinte_document` | SHA-256 | Chaîne 64 | Oui | Document exact | `abc...` | A10 |
| `VERSION_CGV` | `reference_document` | Référence | Chaîne 255 | Oui | — | /cgv/v1.pdf | A10 |
| `VERSION_CGV` | `active` | En vigueur | Booléen | Oui | Une seule active | vrai | A10 |
| `CONSENTEMENT_CGV` | `id_consentement` | Identifiant | Entier | Oui | Unique | 1 | A10 |
| `CONSENTEMENT_CGV` | `date_consentement` | Date | Date-heure | Oui | — | 2026-11-30 09:05 | A10 |
| `CONSENTEMENT_CGV` | `empreinte_preuve` | Preuve | Chaîne 64 | Oui | Utilisateur + version + date | `def...` | A10 |

## 5. Associations et cardinalités

Relations possédées par ce domaine. Le lien formulé réciproquement dans un autre domaine ne crée pas une seconde association. Voir la [matrice de référence](DATA-01-Matrice-associations.md).

| ID | Entité A | Card. A | Verbe | Card. B | Entité B | Condition |
| --- | --- | --- | --- | --- | --- | --- |
| AS-D01-01 | ROLE | 0,n | Posséder | 1,1 | UTILISATEUR | Client, Employé ou Administrateur. Visiteur sans compte. |
| AS-D01-02 | UTILISATEUR | 0,n | Ouvrir | 1,1 | SESSION | Révocation centrale et premier délai atteint. |
| AS-D01-03 | UTILISATEUR | 0,n | Recevoir | 1,1 | JETON_SECURITE | Usage et remplacement uniques, durée selon le type. |
| AS-D01-04 | UTILISATEUR | 0,n | Concerner | 0,1 | TENTATIVE_CONNEXION | Identifiant minimisé. Aucun email brut obligatoire. |
| AS-D01-05 | UTILISATEUR | 0,n | Posséder | 1,1 | SECRET_TOTP | Un seul secret actif. Secrets chiffrés. |
| AS-D01-06 | UTILISATEUR | 0,n | Consentir | 1,1 | CONSENTEMENT_CGV | Unicité utilisateur et version. |
| AS-D01-07 | SECRET_TOTP | 0,n | Générer | 1,1 | CODE_SECOURS_TOTP | Dix codes, empreinte et consommation unique. |
| AS-D01-08 | SECRET_TOTP | 0,n | Recevoir | 1,1 | TENTATIVE_TOTP | Une trace expurgée par tentative retenue. |
| AS-D01-09 | VERSION_CGV | 0,n | Recevoir | 1,1 | CONSENTEMENT_CGV | Version et date contractuelles conservées. |

## 6. Contraintes complémentaires

### Règles opérationnelles de sécurité — F5-01, F5-13 à F5-17
- Trois rôles fixes attribués selon les parcours autorisés. Toute autorisation, y compris propriétaire de la ressource, est vérifiée côté serveur. Un employé consulte uniquement les données opérationnelles nécessaires. La production et le retrait relèvent des employés. Aucun rôle ne peut consulter un mot de passe.
- Mot de passe de 12 caractères minimum, empreinte Argon2id et paramètres à vérifier sur l’environnement futur. Jetons, identifiants de session et codes aléatoires sont issus d’une source cryptographiquement sûre. Protection CSRF pour les actions sensibles et régénération de session à la connexion et après la validation du facteur.
- Cookies de session HttpOnly, Secure en HTTPS et SameSite adapté au parcours. MariaDB reste nécessaire pour authentifier et révoquer. En cas d’indisponibilité, aucun accès sensible ne peut être confirmé à partir de Redis.
- Collecter uniquement les champs nécessaires. Ni adresse, date de naissance, géolocalisation, justificatif, donnée bancaire sensible ni donnée publicitaire par défaut. IP et navigateur ne sont utilisés qu’avec finalité, accès et durée justifiés.
- VERSION_CGV et CONSENTEMENT_CGV prouvent la version contractuelle acceptée, la date et l’utilisateur. L’information RGPD et le consentement RGPD, lorsqu’il sert de base, relèvent de finalités distinctes. F5-11.

### Compteurs et concurrence

- `UTILISATEUR.nb_echecs_consecutifs` est explicite, initialisé à 0.
- Chaque échec comptabilisé l’incrémente transactionnellement.
- Le cinquième échec pose `date_fin_blocage_connexion` à maintenant + 15 min.
- Une connexion réussie remet le compteur à 0.
- À l’expiration du blocage, le compteur est remis à 0 au premier contrôle.
- Les tentatives pendant le blocage sont refusées, ne modifient pas le compteur et ne prolongent pas la date de fin.
- Les tentatives concurrentes sont sérialisées par transaction/verrou ; le seuil ne peut être dépassé.
- Le compteur TOTP/codes suit la même logique dans `SECRET_TOTP.nb_echecs_totp_consecutifs`.
- Les identifiants inconnus font l’objet d’une limitation proportionnée avec un repère temporaire et minimisé. Le message public ne confirme pas l’existence du compte. Aucun seuil supplémentaire n’est fixé.

### TOTP

- Secret provisoire, actif ou révoqué.
- Un seul secret actif par admin.
- `dernier_pas_accepte` nul au départ.
- Mise à jour atomique `NULL OR < pas`.
- Cinq échecs TOTP/codes → blocage 15 min.
- N11 : session restreinte 10 min, sans accès admin, renouvellement après validation.
- N12 : secret provisoire invalidé à la nouvelle configuration.

### Sessions

- Client : 60 min / 24 h.
- Employé : 30 min / 12 h.
- Admin : 15 min / 8 h.
- Session restreinte TOTP : 10 min.
- Le rôle n’est pas dupliqué dans `SESSION` : il est relu côté serveur à chaque contrôle.
- La première limite applicable atteinte expire la session. La limite absolue dépend de la création, la limite d’inactivité de la dernière requête valide. La dernière activité ne prolonge jamais la limite absolue. La session temporaire TOTP expire après 10 minutes au maximum.
- La dernière activité est mise à jour à chaque requête authentifiée.
- La révocation est immédiate ; la purge est quotidienne ; l’audit est séparé.
- Après validation TOTP, l’identifiant de session est renouvelé.

### Jetons

- Usage unique.
- Expiration contrôlée.
- Consommation atomique.
- Renouvellement : ancien révoqué.
- Trois emails/heure, 60 s minimum.
- Invitation 48 h.

### Désactivation / anonymisation

- Demande de suppression : demande RGPD à instruire dans le domaine 08 ; elle ne modifie pas automatiquement le compte.
- Désactivation : sessions/jetons révoqués ; TOTP conservé mais inutilisable ; réactivation contrôlée.
- Pseudonymisation : remplacement d’identifiants avec rapprochement possible, accès et durée limités. Les données restent personnelles. Elle n’est pas un statut d’accès.
- Anonymisation : rupture irréversible du lien avec la personne compte tenu des moyens raisonnablement utilisables. Révoquer sessions, jetons et moyens TOTP, maintenir les faits réellement anonymisables.
- Suppression physique : la donnée éligible disparaît. Il n’existe pas de ligne « supprimée » qui attesterait à elle seule une suppression physique. Conserver séparément et sous accès restreint les seules données légalement justifiées.
- Aucune durée légale inventée.

### Premier administrateur (N3)

Procédure conceptuelle d’amorçage :

1. intervention autorisée sur l’environnement serveur ;
2. exécution en ligne de commande, sans interface publique ;
3. création du compte admin sans mot de passe par défaut ;
4. choix d’un mot de passe fort, Argon2id ;
5. configuration TOTP obligatoire avant tout accès admin ;
6. journalisation de l’opération, sans secret.

Aucun script d’installation n’est créé dans cette mission.

### Récupération exceptionnelle (N4)

- Les codes de secours restent prioritaires.
- Si tous les moyens sont perdus : vérification d’identité, intervention autorisée, révocation des anciens secrets/codes/sessions, nouveau TOTP, nouveaux codes, journalisation.
- Cas d’un administrateur unique : procédure exceptionnelle documentée, sans contournement permanent.
- Les modalités exactes restent à valider.

### Réactivation administrateur (N5)

- Révocation des anciens secrets TOTP et codes de secours.
- Nouvelle configuration TOTP obligatoire.
- Aucun accès admin complet avant validation.
- Sessions et jetons révoqués lors de la désactivation.

## 7. Dépendances avec les autres domaines

- Domaine 02 : aucun lien direct.
- Domaine 03 : aucun lien direct.
- Domaine 04 : client de la réservation.
- Domaine 05 : client de la commande.
- Domaine 07 : admin validateur de remboursement, auteur d’offre.
- Domaine 08 : `JOURNAL_ACTION`, demandes RGPD, audit.

## 8. Scénarios documentaires — 55

Les identifiants historiques sont conservés dans la colonne ID antérieur. Les cas « Ajout F » couvrent une lacune du diagnostic. Tous les cas sont documentaires et préparent des essais avec données fictives.

| ID | Titre / objectif | Acteur | Références | Entités | Préconditions | Données fictives | Action | Résultat fonctionnel | Résultat sur les données | Invariant de sécurité | Preuve future | Type | État |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| D01-S01 | Refus d’une inscription avec email déjà utilisé | Visiteur | RM-25, F5-16 | UTILISATEUR | Compte client01@example.invalid actif et vérifié | client01@example.invalid, mot de passe Fictif#2026, CGV v1 | Soumettre le formulaire d’inscription | Refus générique, aucun second compte | Aucune ligne UTILISATEUR créée | Unicité de l’email non nul | Réponse d’inscription + comptage UTILISATEUR | Négatif | Conforme — non exécuté |
| D01-S02 | Refus d’une inscription sans acceptation des CGV | Visiteur | RM-25, F5-16 | UTILISATEUR, VERSION_CGV, CONSENTEMENT_CGV | CGV v1 active, formulaire valide | client02@example.invalid, aucun consentement | Soumettre l’inscription sans CGV | Refus, aucune création | Aucun UTILISATEUR ni CONSENTEMENT | Pas de compte sans preuve CGV | Réponse + absence de consentement | Négatif | Conforme — non exécuté |
| D01-S03 | Connexion d’un compte non vérifié | Client | RM-25 | UTILISATEUR, SESSION | Compte actif, email_verifie=false | client03@example.invalid, mot de passe valide | Se connecter | Session non complète, pas d’accès client | Aucune session complète créée | La vérification email conditionne l’accès | État de session + réponse | Sécurité | Conforme — non exécuté |
| D01-S04 | Jeton de vérification email expiré | Client | RM-26, B5-05 | JETON_SECURITE | Jeton email créé le 01/12 09:00, expiration 24 h | Jeton fictif J-EMAIL-01 | Utiliser le jeton le 02/12 à 09:01 | Refus, email non vérifié | Jeton statut expire, aucun changement de compte | Un jeton expiré ne vérifie jamais un email | Horodatage + état du jeton | Limite | Conforme — non exécuté |
| D01-S05 | Quatrième envoi de vérification refusé | Client | RM-26, A20 | JETON_SECURITE | Trois envois à 09:00, 09:05, 09:10 | client05@example.invalid | Demander un quatrième envoi à 09:15 | Refus pour limite horaire | Aucun nouveau jeton actif | Trois envois maximum par heure | Compteur d’envois + réponse | Limite | Conforme — non exécuté |
| D01-S06 | Renvoi avant 60 secondes refusé | Client | RM-26, A20 | JETON_SECURITE | Envoi à 09:00:00 | client06@example.invalid | Demander un renvoi à 09:00:30 | Refus, délai minimal non respecté | Aucun nouveau jeton | Un envoi par intervalle de 60 s | Horodatage + réponse | Limite | Conforme — non exécuté |
| D01-S07 | Ancien jeton email invalidé après renouvellement | Client | RM-26, A20 | JETON_SECURITE | Jeton A révoqué, jeton B actif | Jeton A fictif | Utiliser le jeton A | Refus | Jeton A reste révoqué | Un ancien jeton ne redevient jamais actif | État des deux jetons + réponse | Négatif | Conforme — non exécuté |
| D01-S08 | Jeton de réinitialisation expiré | Client | RM-26, A7 | JETON_SECURITE | Jeton reset créé à 09:00, 30 min | Jeton R-01 | Utiliser à 09:31 | Refus, mot de passe inchangé | Aucun changement de hash | Un jeton reset expire à 30 min | Horodatage + hash avant/après | Limite | Conforme — non exécuté |
| D01-S09 | Jeton de réinitialisation le plus ancien refusé | Client | RM-26, A7 | JETON_SECURITE | Deux jetons reset, R1 à 09:00, R2 à 09:05 | R1 et R2 | Utiliser R1 | Refus | R2 reste seul actif | Un seul jeton de reset actif | État des jetons + réponse | Négatif | Conforme — non exécuté |
| D01-S10 | Sixième tentative pendant le blocage de 15 min | Client | RM-26, N1, S3 | TENTATIVE_CONNEXION, UTILISATEUR | Cinquième échec à 10:00, blocage actif jusqu’à 10:15 | client10@example.invalid, sixième tentative à 10:05, mot de passe incorrect | Tenter une connexion à 10:05 | Connexion refusée, blocage initial maintenu | Aucune session, compteur inchangé, date de fin inchangée | Aucune authentification pendant le blocage, sans prolongation automatique | Réponse à 10:05, état compteur, date_fin_blocage=10:15 | Sécurité | Conforme — non exécuté |
| D01-S11 | Connexion après expiration du blocage | Client | RM-26, S2 | UTILISATEUR, TENTATIVE_CONNEXION | Blocage expiré, mot de passe correct | client11@example.invalid | Se connecter | Succès, compteur remis à 0 | Session créée | Le blocage expiré ne bloque plus | Session + compteur | Nominal | Conforme — non exécuté |
| D01-S12 | Expiration d’une session client par inactivité | Client | RM-26, A6 | SESSION | Session créée à 09:00, dernière activité 09:00, inactivité 60 min | Session S-CLI-01 | Accéder à 10:01 | Refus, nouvelle authentification | Session expiree | 60 min d’inactivité expirent la session | État session + réponse | Limite | Conforme — non exécuté |
| D01-S13 | Expiration absolue d’une session client | Client | RM-26, A6 | SESSION | Session créée 09:00, activité à 08:55 le lendemain | Session S-CLI-02 | Accéder à 09:00 le lendemain | Refus malgré activité récente | Session expiree | L’activité ne prolonge pas 24 h | Horodatage + état session | Limite | Conforme — non exécuté |
| D01-S14 | Expiration d’une session employé après 31 min | Employé | RM-26, RM-30, A6 | SESSION | Session employé, dernière activité 09:00 | Session S-EMP-01 | Accéder à 09:31 | Refus | Session expiree | 30 min d’inactivité pour l’employé | État session | Limite | Conforme — non exécuté |
| D01-S15 | Expiration d’une session admin après 16 min | Administrateur | RM-26, A6 | SESSION | Session admin, dernière activité 09:00 | Session S-ADM-01 | Accéder à 09:16 | Refus | Session expiree | 15 min d’inactivité pour l’admin | État session | Limite | Conforme — non exécuté |
| D01-S16 | Révocation immédiate après désactivation d’un employé | Administrateur / Employé | RM-30, A3 | UTILISATEUR, SESSION | Employé actif, session S-EMP-02 active | employe02@example.invalid | Désactiver le compte puis utiliser S-EMP-02 | Session refusée | Compte inactif, session revoquee | Une désactivation interdit tout accès immédiat | État compte/session + réponse | Sécurité | Conforme — non exécuté |
| D01-S17 | Révocation d’une session après réinitialisation du mot de passe | Client | RM-26, A7 | SESSION, UTILISATEUR | Session client S-CLI-03 active, reset réussi | client17@example.invalid | Utiliser l’ancienne session | Refus | Session revoquee | Un reset invalide les sessions antérieures | État session + réponse | Sécurité | Conforme — non exécuté |
| D01-S18 | Invitation employé expirée après 48 h | Employé | RM-30, A11 | JETON_SECURITE, UTILISATEUR | Invitation créée le 01/12 09:00 | Jeton INV-01 | Utiliser le 03/12 à 09:01 | Refus | Compte reste en attente | Une invitation dure 48 h | État jeton + compte | Limite | Conforme — non exécuté |
| D01-S19 | Ancien lien d’invitation invalidé après renouvellement | Employé | RM-30, A11 | JETON_SECURITE | Invitation INV-01 renouvelée en INV-02 | INV-01 | Utiliser INV-01 | Refus | INV-02 seul actif | Un ancien lien ne réactive pas l’invitation | État des jetons | Négatif | Conforme — non exécuté |
| D01-S20 | Connexion d’un compte en attente d’activation | Employé | RM-30, A11 | UTILISATEUR | Compte en_attente_activation, mot de passe défini | employe20@example.invalid | Se connecter | Refus | Aucune session | Un compte en attente ne peut pas se connecter | Réponse + état compte | Négatif | Conforme — non exécuté |
| D01-S21 | Connexion admin sans TOTP actif | Administrateur | RM-26, A4, N11 | UTILISATEUR, SESSION, SECRET_TOTP | Admin actif, aucun secret actif | admin21@example.invalid | Connexion mot de passe | Session restreinte uniquement | Aucun droit admin complet | Pas d’admin complet sans TOTP | Type de session + réponse | Sécurité | Conforme — non exécuté |
| D01-S22 | Rejeu d’un code TOTP déjà accepté | Administrateur | RM-26, A13 | SECRET_TOTP, TENTATIVE_TOTP | Code TOTP accepté au pas P | Code 123456, pas P | Rejouer le même code | Refus | Dernier pas inchangé | Un pas TOTP accepté n’est jamais rejoué | Réponse + dernier pas | Sécurité | Conforme — non exécuté |
| D01-S23 | Deux validations TOTP simultanées du même code | Administrateur | RM-26, A13 | SECRET_TOTP | Code 654321 non consommé | Deux requêtes au même pas | Envoyer deux validations simultanées | Une seule réussit | Une seule mise à jour du pas | Pas de double consommation concurrente | Résultats des deux requêtes | Concurrence | Conforme — non exécuté |
| D01-S24 | Blocage après cinq échecs TOTP/codes | Administrateur | RM-26, A12 | TENTATIVE_TOTP, SECRET_TOTP | Quatre échecs TOTP consécutifs | Cinq codes incorrects | Cinquième échec | Blocage 15 min | Compteur et date de fin | Cinq échecs bloquent 15 min | État compteur + réponse | Sécurité | Conforme — non exécuté |
| D01-S25 | Deux inscriptions simultanées avec le même email | Visiteur | RM-25, F5-16 | UTILISATEUR | Email libre au départ | client25@example.invalid | Deux inscriptions concurrentes | Une seule réussit | Un seul compte créé | Unicité sous concurrence | Nombre de lignes + réponses | Concurrence | Conforme — non exécuté |
| D01-S26 | Anonymisation d’un compte actif | Administrateur | RM-31, RM-36, A17 | UTILISATEUR, SESSION | Compte actif, session active | client26@example.invalid | Anonymiser | Email nul, identité neutralisée, session révoquée | Champs personnels nuls | Un compte anonymisé ne se reconnecte pas | État compte + session | Sécurité | Conforme — non exécuté |
| D01-S27 | Plusieurs comptes anonymisés avec email nul | Administrateur | RM-31, RM-36 | UTILISATEUR | Deux comptes à anonymiser | client27a/client27b | Anonymiser les deux | Deux emails nuls acceptés | Aucune violation d’unicité | L’unicité ne s’applique qu’aux emails non nuls | Contrainte + lignes | Limite | Conforme — non exécuté |
| D01-S28 | Réactivation d’un compte désactivé | Administrateur | RM-30 | UTILISATEUR, SESSION | Compte inactif, sessions révoquées | employe28@example.invalid | Réactiver puis se connecter | Connexion selon contrôle | Compte actif | La réactivation est contrôlée | État compte + session | Nominal | Conforme — non exécuté |
| D01-S29 | Révocation des sessions à la désactivation | Administrateur | RM-26, A3 | SESSION, UTILISATEUR | Trois sessions actives | client29@example.invalid | Désactiver | Trois sessions révoquées | Statut revoquee | Aucune session active après désactivation | État des sessions | Sécurité | Conforme — non exécuté |
| D01-S30 | Deux consommations simultanées d’un jeton | Client | RM-26, A7 | JETON_SECURITE | Jeton actif non consommé | Jeton R-30 | Deux utilisations concurrentes | Une seule réussit | Une seule date_consommation | Consommation atomique unique | Résultats + état jeton | Concurrence | Conforme — non exécuté |
| D01-S31 | Deux utilisations simultanées d’un code de secours | Administrateur | RM-26, A5 | CODE_SECOURS_TOTP | Code de secours actif | Code SEC-31 | Deux validations concurrentes | Une seule réussit | Un seul statut utilise | Un code de secours est à usage unique | Résultats + statut | Concurrence | Conforme — non exécuté |
| D01-S32 | Deux renouvellements simultanés d’un jeton | Client | RM-26, A20 | JETON_SECURITE | Jeton A actif | Jeton A | Deux renouvellements concurrents | Un seul nouveau jeton | Un seul actif | Un renouvellement invalide l’ancien | État des jetons | Concurrence | Conforme — non exécuté |
| D01-S33 | Deux renvois concurrents d’email | Client | RM-26, A20 | JETON_SECURITE | Trois envois déjà effectués dans l’heure | client33@example.invalid | Deux renvois simultanés | Limite maintenue | Aucun dépassement | Le quota résiste à la concurrence | Compteur + réponses | Concurrence | Conforme — non exécuté |
| D01-S34 | Configuration initiale TOTP d’un admin | Administrateur | RM-26, A4, N11, N12 | SECRET_TOTP, CODE_SECOURS_TOTP, SESSION | Admin sans secret actif, mot de passe vérifié | admin34@example.invalid | Configurer TOTP avec premier code valide | Secret actif, dix codes générés, session complète | Secret actif, codes hachés, session renouvelée | Aucun droit admin avant validation | État secret/codes/session | Nominal | Conforme — non exécuté |
| D01-S35 | Accès admin avant validation TOTP | Administrateur | RM-26, N11 | SESSION | Session restreinte TOTP | admin35@example.invalid | Demander une route admin | Refus 403 | Aucune donnée admin | La session restreinte n’a aucun droit admin | Réponse + session | Sécurité | Conforme — non exécuté |
| D01-S36 | Redis indisponible pendant connexion/TOTP | Client/Administrateur | RM-26, A3 | SESSION, TENTATIVE_CONNEXION | Redis arrêté, MariaDB disponible | client36@example.invalid | Connexion et TOTP | Contrôles MariaDB appliqués | Aucun contournement | Redis n’est pas critique | Journaux + réponses | Reprise | Conforme — non exécuté |
| D01-S37 | Expiration absolue d’une session employé/admin | Employé/Administrateur | RM-26, A6 | SESSION | Sessions créées à 09:00 | S-EMP-37, S-ADM-37 | Accès après 12 h/8 h | Refus | Sessions expirees | La durée absolue prime sur l’activité | État sessions | Limite | Conforme — non exécuté |
| D01-S38 | Purge quotidienne des sessions expirées | Système | RM-26, A15 | SESSION | Sessions expirées et une session active | Sessions fictives | Exécuter la purge | Sessions expirées supprimées | Session active conservée | La purge ne supprime pas l’audit | Comptage avant/après | Nominal | Conforme — non exécuté |
| D01-S39 | Consultation de l’historique d’un compte anonymisé | Administrateur | RM-31, RM-36, A17 | UTILISATEUR, COMMANDE | Compte anonymisé avec commandes | client39@example.invalid | Consulter les commandes | Historique visible sans identité | Email nul, commandes conservées | L’anonymisation préserve l’historique nécessaire | Réponse + champs | Sécurité | Conforme — non exécuté |
| D01-S40 | Cinquième échec déclenche immédiatement le blocage | Client | RM-26, N1 | TENTATIVE_CONNEXION, UTILISATEUR | Quatre échecs consécutifs | client40@example.invalid | Cinquième échec | Blocage immédiat 15 min | Compteur=5, date de fin | Le cinquième échec bloque | Réponse + état | Sécurité | Conforme — non exécuté |
| D01-S41 | Tentative pendant le blocage sans prolongation | Client | RM-26, N2 | TENTATIVE_CONNEXION, UTILISATEUR | Blocage actif jusqu’à 09:15 | client41@example.invalid | Tentative à 09:10 | Refus, date de fin inchangée | Compteur inchangé | Le blocage n’est pas prolongé | Date de fin + réponse | Sécurité | Conforme — non exécuté |
| D01-S42 | Premier échec après expiration du blocage | Client | RM-26, S2 | TENTATIVE_CONNEXION, UTILISATEUR | Blocage expiré à 09:15 | client42@example.invalid | Échec à 09:16 | Compteur repart à 1 | Aucun blocage | Le compteur repart après expiration | Compteur + réponse | Limite | Conforme — non exécuté |
| D01-S43 | Deux tentatives concurrentes au seuil | Client | RM-26, N1 | TENTATIVE_CONNEXION, UTILISATEUR | Quatre échecs, deux requêtes simultanées | client43@example.invalid | Cinquième échec concurrent | Une seule incrémentation, blocage | Compteur=5 | Le seuil ne peut être dépassé | Résultats + compteur | Concurrence | Conforme — non exécuté |
| D01-S44 | Expiration de la session TOTP restreinte à 10 min | Administrateur | RM-26, N11 | SESSION | Session restreinte créée 09:00 | S-TOTP-44 | Accès à 09:10 | Expiration | Session expiree | La session restreinte dure 10 min | État session | Limite | Conforme — non exécuté |
| D01-S45 | Configuration TOTP interrompue puis reprise | Administrateur | RM-26, N12 | SECRET_TOTP, SESSION | Secret provisoire créé, configuration non terminée | admin45@example.invalid | Recommencer la configuration | Ancien secret provisoire révoqué | Nouveau secret provisoire | Aucun secret provisoire antérieur actif | État secrets | Reprise | Conforme — non exécuté |
| D01-S46 | Code lié à l’ancien secret provisoire refusé | Administrateur | RM-26, N12 | SECRET_TOTP, TENTATIVE_TOTP | Nouveau secret généré, ancien révoqué | Code de l’ancien secret | Valider l’ancien code | Refus | Aucun changement d’état | Un secret remplacé n’accepte plus de code | Réponse + secret | Sécurité | Conforme — non exécuté |
| D01-S47 | Connexion d’un admin réactivé | Administrateur | RM-26, N5 | UTILISATEUR, SECRET_TOTP | Admin réactivé, ancien TOTP révoqué | admin47@example.invalid | Connexion | Nouvelle configuration TOTP requise | Aucune session admin complète | La réactivation exige un nouveau TOTP | Type de session | Sécurité | Conforme — non exécuté |
| D01-S48 | Anciens codes de secours invalidés après réactivation | Administrateur | RM-26, N5 | CODE_SECOURS_TOTP | Codes de l’ancienne activation | Code SEC-48 | Utiliser un ancien code | Refus | Statut invalide | Les anciens codes ne survivent pas à la réactivation | Statut + réponse | Négatif | Conforme — non exécuté |
| D01-S49 | Rôle modifié en base avec une ancienne session | Administrateur/Client | RM-27, S4 | UTILISATEUR, SESSION | Session client active, rôle changé en admin en base | client49@example.invalid | Accéder à une route admin | Refus serveur | Aucun droit admin | Le rôle courant est relu côté serveur | Réponse + rôle | Sécurité | Conforme — non exécuté |
| D01-S50 | MariaDB indisponible pendant connexion/TOTP | Client/Administrateur | RM-26, A3 | SESSION, TENTATIVE_CONNEXION | MariaDB indisponible | client50@example.invalid | Connexion/TOTP | Refus sécurisé | Aucune session | Pas de contournement sans MariaDB | Réponse + journaux | Reprise | Conforme — non exécuté |
| D01-S51 | Demande de suppression d’un compte actif | Client | RM-26, B5-13 | DEMANDE_RGPD, UTILISATEUR | Compte actif | client51@example.invalid | Demander la suppression | Demande créée, compte non supprimé immédiatement | Statut de demande reçu | Une demande n’est pas une suppression immédiate | Demande + état compte | Nominal | Conforme — non exécuté |
| D01-S52 | Validation TOTP d’une session restreinte | Administrateur | RM-26, N11 | SESSION, SECRET_TOTP | Session restreinte, code valide | admin52@example.invalid | Valider le code | Session complète, identifiant renouvelé | Type complete | Le renouvellement suit la validation | Session avant/après | Nominal | Conforme — non exécuté |
| D01-S53 | Limite de 12 caractères du mot de passe | Client | RM-26 | UTILISATEUR, JETON_SECURITE | Formulaire d’inscription, email libre, autres champs valides | Essai 1 : Fictif#2026 (11 caractères) ; essai 2 : Fictif#2026A (12 caractères), client53@example.invalid | Soumettre deux inscriptions indépendantes | Essai 1 refusé ; essai 2 accepté si les autres conditions sont valides | Aucun compte pour l’essai 1 ; un compte en attente de vérification pour l’essai 2 ; hash Argon2id | La longueur minimale est 12 et aucun mot de passe n’est stocké en clair | Réponses des deux essais, lignes UTILISATEUR, hash non réversible | Limite | Conforme — non exécuté |
| D01-S54 | MariaDB indisponible avec session existante | Client | RM-26, RM-27 | SESSION | Session auparavant valide, MariaDB indisponible | client54@example.invalid | Demander une ressource privée | Refus sécurisé | Aucune donnée | Une session ne peut être validée sans source de vérité | Réponse + absence de données | Reprise | Conforme — non exécuté |
| D01-S55 | Client demandant un rôle administrateur | Client | RM-27 | UTILISATEUR, ROLE | Client actif, propriétaire de son profil | client55@example.invalid, rôle admin | Soumettre un changement de rôle | Refus serveur | Rôle inchangé | Aucun rôle ne s’obtient par requête | Réponse + rôle | Sécurité | Conforme — non exécuté |
## 9. Explications pédagogiques

- **Entité** : objet identifiable.
- **Propriété** : information d’une entité.
- **Association** : lien entre entités.
- **Cardinalité** : nombre de participations.
- **MCD / MLD / MPD** : conceptuel, relationnel, physique.

Un rôle `(0,n)` près de `ROLE` signifie qu’un rôle concerne plusieurs utilisateurs. `(1,1)` près de `UTILISATEUR` signifie qu’un utilisateur a un seul rôle.

La session restreinte TOTP est une session réelle, mais sans droits admin. Elle devient complète seulement après validation du second facteur.

MariaDB garde la vérité. Redis peut accélérer, mais une panne Redis ne doit pas autoriser plus de tentatives.

## 10. Réserves

- Seuil des identifiants inconnus non fixé.
- Premier admin : procédure exacte à valider.
- Récupération TOTP exceptionnelle : modalités à valider.
- Réactivation : nouvelle configuration TOTP validée, mais parcours détaillé à préciser.
- Durées RGPD et journaux non fixées.
- Aucun test applicatif.

## 11. Statut de validation conceptuelle

Modèle consolidé, en attente de validation ChatGPT et du chef de projet. Aucune validation finale n’est prononcée par ce document.
