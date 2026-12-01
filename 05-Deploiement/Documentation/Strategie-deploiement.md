# Stratégie de déploiement

TECH-01 phase 4 · 30 novembre 2026. Budget obligatoire de **0 €**. Prestataires étudiés et commandes prévisionnelles. Le choix définitif et l'essai des offres auront lieu à la phase de déploiement autorisée. [Choix technologiques](../../01-Pilotage/Choix-technologiques.md)

## Offres étudiées

| Offre | Usage | Limites et vérifications |
| --- | --- | --- |
| alwaysdata Free | Héberger les fichiers React, l'API PHP et MariaDB | 1 Go de disque partagé, 256 Mo de RAM, un quart de CPU, sauvegardes glissantes sur trois jours. Usage non lucratif. Site sur l'adresse du compte en `alwaysdata.net`. Les services persistants utilisateurs sont exclus de cette offre. Confirmer les versions PHP et MariaDB disponibles, les modules PHP, le routage et les accès sortants. [Tarifs et conditions](https://help.alwaysdata.com/en/docs/admin-billing/billing/public-cloud-prices/) · [PHP](https://help.alwaysdata.com/en/docs/web-hosting/languages/php/configuration/) · [MariaDB](https://help.alwaysdata.com/en/docs/web-hosting/databases/mariadb/) |
| Upstash Free | Démontrer Redis distant, facultatif pour le projet | Une base gratuite, 500 000 commandes et 10 Go de trafic par mois. Le tableau affiche 256 Mo et la FAQ 250 Mo. Prévoir l'essai avec la plus petite limite jusqu'à confirmation. Garder les quotas dans l'offre gratuite. [Page officielle des offres](https://upstash.com/pricing/redis) |
| Stripe Sandbox | Paiement et remboursement simulés | Cartes de test, opérations fictives, aucun fonds transféré. La documentation indique jusqu'à cinq bacs à sable par compte et un débit global de 25 requêtes par seconde en environnement de test. Faire les essais en flux normal. [Bacs à sable](https://docs.stripe.com/sandboxes/dashboard/manage) · [Limites](https://docs.stripe.com/rate-limits) · [Scénarios](https://docs.stripe.com/testing) |
| Brevo Free | Transmettre les emails avec PHPMailer | 300 envois par jour sans report, jusqu'à 100 000 contacts, mention Brevo. La file peut retenir jusqu'à 1 000 emails transactionnels au-delà du quota quotidien. Vérifier l'expéditeur, le transport et le délai réel. [Offre](https://help.brevo.com/hc/en-us/articles/208589409-About-Brevo-s-pricing-plans) · [Limites](https://help.brevo.com/hc/en-us/articles/208580669) |
| GitHub Free | Dépôt public pour la remise | Dépôts publics illimités dans l'offre. Exécuteurs GitHub Actions standard gratuits sur un dépôt public si utilisés. Vérifier la visibilité et l'accès correcteur lors de la préparation de la remise autorisée. [Offres](https://docs.github.com/en/get-started/learning-about-github/githubs-plans) · [Utilisation Actions](https://docs.github.com/en/actions/concepts/billing-and-usage) |

Sources officielles consultées le 30 novembre 2026. Recontrôler les quotas et les conditions sous l'offre gratuite lors de la sélection. Le dossier de preuves de phase 3 reste à rattacher pour retrouver son relevé historique.

## Préparer le build et le serveur

1. **Construire React localement.** Sur une révision identifiée, installer les dépendances verrouillées avec `npm ci` lorsque le fichier de verrouillage existe. Exécuter `npm run build` depuis le dossier React lorsque le script est disponible. Relever le répertoire de sortie, la taille et les résultats. Vérifier que le build ne contient aucun secret. [Documentation Vite](https://vite.dev/guide/static-deploy.html)
2. **Déployer l'interface et l'API.** Servir les fichiers React depuis la racine publique prévue. Router les chemins de l'API vers PHP avant le retour à la page React pour les liens directs. Adapter la règle à l'hébergeur choisi. Garder dépendances, fichiers privés et journaux du serveur hors de la racine publique. Installer côté serveur les dépendances PHP verrouillées avec le PHP retenu et vérifier ses extensions.
3. **Configurer et contrôler.** Vérifier HTTPS, les attributs du cookie de session, la configuration serveur des secrets, l'accès MariaDB avec un compte dédié et les routes d'API. Sur un parcours fictif, vérifier réception du résultat Stripe côté serveur, accès restreints, mise à jour KDS, emails de sécurité et suivi RM-28. Déployer avec un circuit de test isolé. [Architecture](../../02-Conception/Architecture/Architecture-technique.md) · [Documentation technique](Documentation-technique.md)

## Sauvegarder, restaurer et revenir en arrière

| Action prévisionnelle | Preuve à conserver |
| --- | --- |
| Avant changement, relever la révision, les fichiers de verrouillage, la configuration expurgée et la base à sauvegarder. Exporter la base selon une procédure adaptée, tester l'intégrité du fichier et documenter le stockage privé. | Date, révision, empreinte de l'export et accès de restauration. |
| Restaurer sur une base isolée. Confirmer le schéma, les comptes de test et un parcours fictif. Vérifier que l'offre permet la restauration utile dans la fenêtre attendue. | Logs expurgés, version MariaDB, contrôles de données et résultat applicatif. |
| En cas de problème, revenir à la révision et à la compilation précédentes. Évaluer la compatibilité du schéma. Au besoin, appliquer la procédure de restauration déjà testée et vérifier l'état des opérations de paiement de test avant reprise. | Révision rétablie, vérifications HTTP et données, incident tracé. |

Une sauvegarde glissante chez l'hébergeur étend les options de retour. La restauration doit être éprouvée avant que la procédure soit validée. La fréquence et la conservation seront précisées avec les obligations du projet. [Guide local et retour arrière](Guide-installation.md)

## Démonstration locale

- Sur l'environnement local à préparer, montrer un scénario fictif complet sur React, PHP et MariaDB. Expliquer le choix de désactiver le recours aux prestataires lorsqu'ils sont indisponibles et utiliser des résultats locaux clairement indiqués comme simulés.
- Montrer la preuve du composant SQL et, si la connexion au service distant de démonstration est indisponible, présenter la trace expurgée d'un essai NoSQL réellement exécuté en amont. Démontrer le repli du parcours métier sur MariaDB.
- Conserver un jeu d'essai court, des captures et les résultats observés. Pour le jury, indiquer quelles intégrations sont simulées, quelles preuves sont consultables et quels essais restent à faire. [Préparation au jury](../../06-Examen-DWWM/Preparation-orale/Questions-reponses/TECH-01-questions-jury.md)
