# Documentation technique

TECH-01 phase 4 · 30 novembre 2026. Architecture cible et tests prévus. Le code applicatif, ses contrats définitifs et les résultats d'exécution seront documentés à partir de preuves. Les exemples métier et le modèle de rédaction sont conservés ci-dessous.

## Architecture et conventions API

React et React Router organisent les écrans. Fetch envoie les demandes à une API PHP 8.4 sous Apache. Les contrôleurs valident la requête et transmettent l'opération au service métier. Le service applique les règles et utilise des composants d'accès aux données. Les réponses sont des objets JSON pour l'interface. Le KDS interroge l'API périodiquement. [Architecture et flux](../../02-Conception/Architecture/Architecture-technique.md)

| Convention proposée | Application à vérifier |
| --- | --- |
| HTTP et JSON | GET pour lire. POST pour créer ou lancer une action métier. Définir la méthode de modification avec le contrat de l'action. Envoyer un type de contenu JSON pour les corps JSON et la réponse. |
| Codes de réponse | 200 ou 201 si l'action aboutit, 400 pour demande invalide, 401 pour session absente ou expirée, 403 pour permission refusée, 404 pour ressource non visible selon le contrat, 409 pour conflit d'état et 500 pour erreur interne. |
| Validation et erreurs | Le serveur contrôle types, formats, taille et données métier avant traitement. Réponse d'erreur lisible et stable. Les détails techniques utiles restent dans des journaux expurgés. |
| KDS et suivi client | Limiter le retour aux champs autorisés et actualiser les données sans recharger la page. Éviter les demandes simultanées d'un même écran et tester la reprise après erreur réseau. |
| Traçabilité | Documenter les routes, les droits, les champs et des exemples fictifs au moment de l'implémentation. Les valeurs sensibles et données des autres comptes sont exclues des réponses. |

## Accès aux données et transactions

Les requêtes PDO préparées lient les valeurs comme paramètres. MariaDB reste la référence pour commandes, paiements, remboursements, capacité et sessions. Les contraintes protègent l'intégrité. Les index soutiennent les recherches et les verrous portent sur les lignes utiles. Un conflit de verrouillage doit être traité dans un délai borné et tracé. Aucun changement de MCD, MLD ou MPD n'est prévu dans TECH-01.

Pour une réservation concurrente, ouvrir une transaction, verrouiller la ressource utile, relire la disponibilité et enregistrer la réservation si elle est encore possible. Valider l'ensemble ou l'annuler. L'appel à Stripe se fait en dehors du verrou MariaDB. Un résultat bancaire est vérifié côté serveur et appliqué une seule fois même si le même événement est reçu plusieurs fois. Si son résultat est incertain, les protections de réservation suivent les règles métier. [PDO](https://www.php.net/manual/fr/book.pdo.php) · [Transactions MariaDB](https://mariadb.com/docs/server/reference/sql-statements/transactions) · [Statuts et paiement](../../02-Conception/Architecture/Diagrammes/Diagramme-statuts.md)

Redis est réservé aux données reconstituables, comme une vue fictive du KDS reconstituable à partir de MariaDB. Le cache facultatif a une durée de vie et retombe sur MariaDB s'il manque ou devient indisponible. Étudier Predis si une intégration est retenue. La preuve DWWM prévoit un véritable essai d'accès NoSQL, avec code et journal de test. [Choix technologiques](../../01-Pilotage/Choix-technologiques.md#preuve-sql-et-nosql-pour-le-jury)

## Sécurité et sessions

- Les mots de passe sont hachés avec Argon2id. En HTTPS, le cookie de session doit être protégé et l'identifiant renouvelé à la connexion. Les actions authentifiées concernées exigent un contrôle CSRF. Le serveur vérifie le rôle et le droit sur chaque ressource.
- Les sessions PHP persistent dans MariaDB et sont révocables immédiatement. Les limites d'inactivité et de durée absolue sont 60 min et 24 h pour le client, 30 min et 12 h pour l'employé, 15 min et 8 h pour l'administrateur. La purge quotidienne des sessions expirées est distincte des journaux d'audit.
- Le TOTP administrateur applique les décisions A4, A5, A12, A13 et A14. Le secret est chiffré, les codes de secours sont hachés. La bibliothèque reste à choisir et à éprouver. Tester les périodes admises, la réutilisation, le blocage et la rotation.
- La vérification email, la réinitialisation et l'invitation suivent les jetons et délais DATA-01. L'accès employé se limite aux opérations prévues. Les durées de conservation restent à instruire juridiquement. Les secrets sont configurés par l'environnement. [DATA-01 A1 à A20](../../01-Pilotage/Journal-des-decisions.md#data-01--arbitrages-a1-à-a20) · [Permissions](../../02-Conception/Architecture/Diagrammes/Matrice-permissions.md)

## Notifications et tests

Le changement de statut confirmé crée une notification interne selon RM-28. Les canaux autorisés sont l'application et l'email. PHPMailer prépare les quatre emails métier de confirmation, de commande prête, de décision d'annulation et de remboursement. Les emails de vérification d'adresse, de réinitialisation et d'invitation employé suivent des règles de sécurité propres. Un échec d'envoi doit être visible, avec une reprise sans doublon. [RM-28](../../01-Pilotage/Regles-metier.md#rm-28--notifications)

| Contrôle futur | Outils et preuves attendues |
| --- | --- |
| API, autorisations, transactions et erreurs | PHPUnit et PHPStan. Vérifier les droits par rôle, la révocation, les délais, les refus et la capacité concurrente. Capturer attendus et résultats. |
| Interface et parcours | Vitest, React Testing Library, ESLint, Prettier et Playwright. Exercer le catalogue, les formulaires, les réponses API, le KDS et la reprise après erreur. |
| Paiement et emails | Scénarios fictifs de résultat bancaire, d'événement répété, de remboursement et d'envoi indépendant des emails de sécurité. Séparer simulation locale et échange réel avec un service de test autorisé. |
| Accessibilité et sécurité | Contrôles manuels clavier et lecture des états, Lighthouse et axe-core. OWASP ZAP sur l'environnement de test autorisé selon une mission distincte. |
| Métier et données | 36 règles, 8 vérifications et 137 scénarios documentés. 42 écrans cibles. Cycles de statuts 7 commande, 6 paiement et 7 remboursement. Ces essais applicatifs restent à exécuter. |

## Règle de remplissage

Présenter la cible à partir des [choix validés](../../01-Pilotage/Choix-technologiques.md). Consigner une réalisation ou un test avec une preuve consultable. Garder « À compléter » dans le tableau suivant pour les preuves d'implémentation encore attendues.

## Notions à documenter

| Notion | Ce qu'il faudra expliquer | État actuel |
| --- | --- | --- |
| Architecture de l'application | Les grandes parties et leurs échanges | À compléter |
| Technologies utilisées | Langages, framework, outils retenus | À compléter |
| Versions des outils | Versions réellement relevées, pas supposées | À compléter |
| Dépendances | Bibliothèques et services externes nécessaires | À compléter |
| Structure du code | Rôles des dossiers et des fichiers | À compléter |
| Fonctionnement du front-end | Pages, interactions, états affichés | À compléter |
| Fonctionnement du back-end | Traitements, règles métier, réponses | À compléter |
| Base de données | Schémas, tables, relations, contraintes | À compléter |
| Authentification | Connexion client, employé, admin | À compléter |
| Autorisations | Droits par rôle et contrôle côté serveur | À compléter |
| Sécurité | Entrées, accès, secrets, HTTPS | À compléter |
| API | Routes, données envoyées, réponses | À compléter |
| Gestion des erreurs | Cas d'erreur et messages | À compléter |
| Tests | Jeux d'essai, résultats, écarts | À compléter |
| Accessibilité | Conformité RGAA et navigation clavier | À compléter |
| Responsive design | Adaptation mobile et ordinateur | À compléter |
| Déploiement | Procédure et scripts documentés | À compléter |
| Maintenance | Sauvegardes, restauration, veille | À compléter |

## Modèle de section

Copier ce bloc pour chaque notion.

```markdown
### Nom de la notion

1. Ce que c'est : ...
2. À quoi elle sert : ...
3. Pourquoi elle est utilisée dans Food sur commande : ...
4. Comment elle fonctionne dans notre projet : ...
5. Comment vérifier son fonctionnement : ...
6. Comment l'expliquer devant le jury : ...

Preuve consultable : ...
Dernière vérification : ...
```

## Exemple pédagogique avec une règle déjà validée

Une commande occupe une place dans un créneau de 30 minutes. Le créneau accepte jusqu'à 15 commandes et chaque commande jusqu'à 15 repas principaux. Le contrôle prévu doit accepter la quinzième commande et refuser une seizième lorsque le créneau est plein. Si la première option suivante est complète ou fermée, rechercher le prochain créneau réservable.

Le cycle de retrait va de 001 à 300 sans remise à zéro quotidienne. Le serveur réserve le numéro avant paiement. Si le paiement reste incertain, le créneau et le numéro sont protégés jusqu'à la vérification du résultat.

## Composition des menus

C02 présente la carte. C03 sert à composer le menu parmi les produits autorisés. C04 présente le récapitulatif du panier. A03 liste les produits et menus. A04 configure les menus, les choix autorisés et les prix. Ces usages tiennent dans les écrans existants.

## Rôles dans un remboursement

Le système calcule le montant, l'administrateur seul l'approuve et le prestataire l'exécute sur le moyen de paiement initial. Après un échec, vérifier le résultat bancaire avant toute relance. Les retenues et le non-remboursement restent soumis à vérification juridique.

## Préparer les preuves

Utiliser des données fictives et des paiements de test. Dans les copies de journaux, emails ou captures, masquer les secrets, les jetons, les liens de réinitialisation, les coordonnées bancaires et les données personnelles réelles. Conserver les éléments nécessaires pour vérifier le résultat, par exemple l'heure et l'identifiant fictif d'un essai. Décrire les résultats uniquement après exécution.

Références métier et scénarios prévus. [Cahier des charges](../../01-Pilotage/CAHIER_DES_CHARGES.md) · [Règles métier](../../01-Pilotage/Regles-metier.md) · [Critères de validation](../../04-Tests-et-Validation/Tests-fonctionnels/Criteres-validation-RM.md)
