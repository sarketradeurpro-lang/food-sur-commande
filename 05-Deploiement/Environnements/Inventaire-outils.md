# Inventaire des outils

TECH-01 phase 4 · 30 novembre 2026. Les versions de poste reprennent les résultats du diagnostic fourni. Les emplacements et la présence effective dans le `PATH`, la liste des dossiers consultés pour trouver une commande, restent à confirmer à partir des sorties d'origine. Les commandes ci-dessous sont des références pour une intervention ultérieure. La colonne « État » indique ce qui est relevé ou prévu.

## Poste de développement

| Nom | Fonction | Version | Emplacement | PATH | État | Vérification prévue | Utilité |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Windows | Système du poste | 11 | Poste local | Sans objet | Relevé | `winver` | Exécuter l'environnement local. |
| WampServer | Gestion des services Windows et PHP | À relever | Dossier WAMP à rattacher | À confirmer | Configuration à documenter | Menu WampServer et chemins des services | Isoler le projet des autres hôtes. |
| PHP CLI | Exécuter PHP en terminal | 8.4.15 | Binaire et configuration à rattacher | À confirmer | Extensions nécessaires et Argon2id vérifiés en CLI | `Get-Command php`, `php -v`, `php --ini`, `php -m` | Composer et outils PHP. |
| Apache et PHP web | Servir les pages et l'API | Apache 2.4.65, PHP 8.3.28 configuré | Services et configuration à rattacher | À confirmer | Version Apache et configuration relevées | `httpd.exe -v`, contrôle HTTP prévu sur l'hôte dédié | Servir React et exécuter l'API PHP. |
| MariaDB | Serveur SQL | 11.4.9 | Exécutable, données et journaux à rattacher | À confirmer | Arrêtée, 3307 configuré | `Get-CimInstance Win32_Service`, `Get-NetTCPConnection -LocalPort 3307`, `mariadb --version` pour le client | Données métier et sessions. |
| MySQL | Serveur SQL distinct | 8.4.7 | Service et données à rattacher | À confirmer | Actif sur 3306 | `Get-NetTCPConnection -LocalPort 3306`, `mysql --version` pour le client | Préserver les anciens projets. |
| Composer | Gérer les dépendances PHP | 2.11.2 | Exécutable ou fichier PHAR à rattacher | À confirmer | Relevé | `composer --version` | PHPMailer et outils PHP du projet. |
| Node.js | Exécuter les outils JavaScript | 24.22.1 | Binaire à rattacher | À confirmer | Relevé | `node --version` | Faire tourner Vite et les outils front-end. |
| npm | Gérer les dépendances JavaScript | 11.19.1 | Exécutable à rattacher | À confirmer | Relevé | `npm --version` | Installer et verrouiller les dépendances front-end. |
| Sass | Transformer SCSS en CSS | 1.104.1 | Exécutable ou paquet à rattacher | À confirmer | Relevé | `sass --version` | Compiler les feuilles de style. |
| Git | Versionner les fichiers | 2.54.0 | Binaire à rattacher | À confirmer | Relevé | `git --version` lors d'une future mission autorisée | Conserver des versions du travail. |
| GitHub CLI | Piloter GitHub depuis un terminal | 2.103.3 | Binaire à rattacher | À confirmer | Relevé | `gh --version` lors d'une future mission autorisée | Outil facultatif pour préparer la remise. |
| Java Temurin | Environnement d'exécution Java | 25.0.5 | Binaire à rattacher | À confirmer | Relevé | `java -version` | Contrôler les prérequis des outils de bureau concernés. |
| Mermaid CLI | Rendre les sources Mermaid | 12.2.0 | Exécutable ou paquet à rattacher | À confirmer | Relevé | `mmdc --version` | Vérifier ou exporter un diagramme. |
| GanttProject | Consulter et éditer un planning | 3.3.3330 | Exécutable à rattacher | À confirmer | Relevé | Menu Aide et À propos | Ouvrir le planning de référence. |
| Visual Studio Code | Éditer le code et le Markdown | 1.148.0 | Exécutable à rattacher | À confirmer | Relevé | `code --version` ou menu Aide | Travailler sur les sources et les documents. |
| Penpot | Créer et consulter des maquettes | À relever | Fichier Penpot et interface web | Sans objet | Choisi | Vérifier l'ouverture d'une maquette et son export | Écrans et design system. |

## Dépendances et services candidats

| Nom | Fonction | Version | Emplacement | PATH | État | Vérification prévue | Utilité |
| --- | --- | --- | --- | --- | --- | --- | --- |
| React, React Router, Vite et Lucide | Interface, navigation, compilation, icônes | À fixer | Dépendances npm du projet | Scripts npm locaux | Choisis | `npm ls --depth=0`, script de compilation avec verrou existant | Parcours client et personnel. |
| PHPMailer, PHPUnit et PHPStan | Email, tests PHP et analyse de code | À fixer | Dépendances Composer du projet | Commandes locales selon installation | Choisis | `composer show --locked` sur le futur projet | Courriels et qualité du serveur. |
| Vitest, React Testing Library, ESLint, Prettier, Playwright et axe-core | Tests front-end, qualité et accessibilité | À fixer | Dépendances de développement | Scripts npm locaux | Choisis | `npm ls --depth=0`, scripts de tests déclarés | Contrôler composants, navigateurs et interface. |
| Lighthouse et OWASP ZAP | Audits web | À fixer | Navigateur ou outil retenu | Selon installation | Choisis, exécution à préparer | Lire la version de l'outil et sauvegarder le rapport de test | Contrôles techniques sur environnement autorisé. |
| Bibliothèque TOTP | Vérifier les codes temporaires | À choisir | Dépendance PHP éventuelle | Sans objet | À sélectionner et tester | Contrôler sa version et lancer les vecteurs de test RFC 6238 | Connexion administrateur. |
| Redis distant et Predis | Cache expérimental et client PHP éventuel | À confirmer | Service candidat et dépendance éventuelle | Sans objet pour le service | Facultatifs | Preuve d'un essai réel sur base distante autorisée | Démonstration NoSQL avec repli MariaDB. |
| alwaysdata, Upstash, Stripe Sandbox, Brevo et GitHub | Hébergement, cache, paiement, email et dépôt | Offres datées | Services distants | Sans objet | Candidats à 0 € | Lire les quotas et valider les parcours de démonstration | Préparer le déploiement et la remise. |

Sources et commandes complémentaires. [Choix technologiques](../../01-Pilotage/Choix-technologiques.md) · [Guide local](../Documentation/Guide-installation.md) · [Stratégie de déploiement](../Documentation/Strategie-deploiement.md)
