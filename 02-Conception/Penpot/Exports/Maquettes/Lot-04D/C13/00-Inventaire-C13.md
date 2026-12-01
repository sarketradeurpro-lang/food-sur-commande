# Inventaire C13 — Profil client

Identifiant écran : C13. Objectif : consulter et modifier les informations personnelles autorisées, gérer le compte et accéder aux droits relatifs aux données personnelles. Acteur : client connecté, ou personne concernée pour les droits.

## Identifiants Penpot et dimensions

| Support | Identifiant | Dimensions |
|---|---|---|
| Desktop | `175627fa-23ce-80a9-8009-07c9b94eb026` | 1440 × 1020 |
| Mobile | `175627fa-23ce-80a9-8009-07c9bda22c4c` | 390 × 1490 |

## Composants réutilisés

En-têtes, pieds de page, fiche utilisateur, indicateur de compte, champs Texte, Email et Téléphone, demande RGPD, boutons Principal et Action de compte, textes de sécurité. Instances liées.

## Informations affichées

Titre « Profil client ». Fiche utilisateur et indicateur de compte actif. Champs validés uniquement : Nom Dupont, Prénom Marie, Adresse email marie@exemple.fr, Téléphone 06 00 00 00 00. Bloc de demande RGPD intégrant consultation, rectification et demande de suppression. Information de sécurité : mot de passe masqué, jamais affiché ; nouvelle adresse email à vérifier. Actions Enregistrer et Se déconnecter. Aucune adresse postale, date de naissance, géolocalisation, donnée bancaire, consentement marketing ou pièce d'identité obligatoire.

## Actions proposées

Modifier les champs autorisés, enregistrer, demander une suppression de données, accéder aux informations de confidentialité, modifier le mot de passe, se déconnecter. La demande de suppression est une demande enregistrée, pas une destruction immédiate.

## États secondaires documentés

Profil en consultation, modification en cours, erreur de validation, enregistrement réussi, email nécessitant une vérification, confirmation de demande de suppression, demande enregistrée, session expirée. Droits RGPD en cinq états : Reçue, En vérification, En traitement, Traitée, Refusée. L'exercice des droits sans compte actif reste documenté dans le parcours global. Aucune planche C19 créée.

## Règles métier

RM-25 compte client, RM-26 sécurité, RM-27 autorisations, RM-36 protection des données. Longueur minimale du mot de passe : douze caractères. Aucune authentification sociale, aucun TOTP client réservé aux administrateurs. Les CGV ne valent pas consentement général aux traitements de données.

## Références B/F applicables

B1-01/F5-14 pour le rôle et le compte, B1-02/F5-15 pour la session, F5-01/F5-16 pour les tentatives de connexion, F5-03 à F5-07 pour les demandes RGPD, F5-11 pour le consentement à une version de CGV, B5-05/F4-06 pour les emails de sécurité. Références relevées dans `DATA-01-Matrice-associations.md` et `DATA-01-Domaine-08-Notifications-audit-et-RGPD.md`.

## Navigation prévue

Navigation du compte vers C13. C13 vers la modification du mot de passe et la déconnexion. Intentions documentées, prototype non construit.

## Accessibilité documentaire

Libellés de champs visibles, messages de validation et d'erreur prévus par les composants, zones interactives de 48 px, contraste anthracite/crème 14,23:1. Aucun test clavier ni lecteur d'écran.

## Exports associés

`C13/01-C13-Profil-client-Desktop.svg` 63545 octets `60045975ac038bf80144a65692483f4abe7a59e9d5f6d968c8e4ab378857f5d2`. `C13/02-C13-Profil-client-Mobile.svg` 60573 octets `76ba972601307aa71cb11a688e3debb09e4540c29eb9a61a98eae28a3125b960`.

## Réserves

Modalités exactes de changement d'email non figées : réserve fonctionnelle maintenue. Aucune durée de conservation inventée. Aucune démonstration de suppression réelle ni de traitement RGPD effectif.
