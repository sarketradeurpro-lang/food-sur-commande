# Guide d'installation locale

TECH-01 phase 4 · 30 novembre 2026. Procédure prévisionnelle. Les résultats acquis concernent le poste et les essais CLI (ligne de commande). Le parcours web complet reste à vérifier. [Inventaire et choix](../../01-Pilotage/Choix-technologiques.md)

## 1. Prérequis et vérifications

| Élément | Résultat du diagnostic | Vérification à faire lors de l'installation |
| --- | --- | --- |
| Windows et ressources | Windows 11. 8 Gio de RAM installés, 7,68 Gio utilisables, 274 Mio libres à la dernière mesure et 199,4 Gio de stockage disponibles. | Mesurer la mémoire avant une compilation ou un essai navigateur. Séquencer les opérations si la mémoire disponible est faible. |
| Apache et PHP | Apache 2.4.65. PHP CLI 8.4.15 avec extensions nécessaires et test Argon2id réussi. PHP Apache configuré en 8.3.28. | Identifier le binaire CLI et le fichier `php.ini` chargé. Refaire les contrôles depuis l'hôte web propre au projet. |
| Données | MariaDB 11.4.9, service arrêté et port 3307 configuré. MySQL 8.4.7 actif sur 3306. | Diagnostiquer MariaDB avant de l'activer et confirmer que le projet se connecte au bon moteur. |
| Outils de construction | Composer 2.11.2, Node.js 24.22.1, npm 11.19.1, Sass 1.104.1 et Git 2.54.0. | Vérifier les versions exigées par les dépendances et tester une installation reproductible. |

## 2. Isoler PHP 8.4 pour Food sur commande

1. Relever les hôtes virtuels, les chemins PHP, les fichiers de configuration Apache et PHP, et le fonctionnement d'une page témoin de chaque ancien projet concerné. Sauvegarder les configurations visées et noter leurs chemins et leurs empreintes SHA-256.
2. Étudier le choix d'un PHP par hôte virtuel dans le WampServer installé. Le mode FastCGI est une piste à vérifier. Réserver l'hôte local Food sur commande à PHP 8.4 et aux seuls fichiers publics. Si le choix par hôte est indisponible, documenter le blocage avant de proposer une configuration isolée. Une bascule globale toucherait les anciens sites PHP.
3. Contrôler la syntaxe de la configuration avec le binaire Apache visé avant son rechargement. Vérifier depuis le navigateur la version PHP, le profil de configuration, les extensions nécessaires au projet et un test Argon2id de hachage et de vérification sur une valeur fictive. Limiter la sonde à l'accès local et la retirer après les essais. Rejouer ensuite les pages témoins des anciens projets. [Apache HTTP Server](https://httpd.apache.org/docs/2.4/programs/httpd.html) · [WampServer](https://wampserver.aviatechno.net/) · [PHP Argon2](https://www.php.net/manual/fr/password.installation.php)

Exemples de contrôles à lancer dans PowerShell lors de cette intervention. Résultat attendu pour Apache : `Syntax OK`. Les trois commandes PHP décrivent le profil en ligne de commande. Le navigateur fournit la preuve du profil web.

```powershell
php -v
php --ini
php -m
& '<chemin-du-binaire-Apache>\httpd.exe' -t
```

## 3. Diagnostiquer MariaDB avant toute activation

1. Identifier le nom exact du service, l'exécutable, le fichier de configuration réellement utilisé et le répertoire de données. Examiner les journaux d'erreurs et recenser ce qui écoute sur 3306 et 3307. Conserver les résultats et l'état initial des services.
2. Confirmer que MariaDB vise son propre répertoire de données et que le port 3307 est libre. Si un conflit ou une erreur apparaît, consigner sa cause et préserver MySQL sur 3306. Préparer une sauvegarde adaptée au moteur et à l'état du service avant une opération sur les données. Éviter les copies de fichiers de données pendant un fonctionnement actif.
3. Après diagnostic et dans le périmètre de la mission technique autorisée, démarrer uniquement le service MariaDB identifié. Vérifier ses journaux, son écoute sur 3307 et l'identité du moteur par une connexion TCP puis via PDO sous Apache. Utiliser une base et un compte de test dédiés. [Diagnostic MariaDB](https://mariadb.com/docs/server/server-management/starting-and-stopping-mariadb/what-to-do-if-mariadb-doesnt-start) · [PDO](https://www.php.net/manual/fr/book.pdo.php)

Commandes proposées dans PowerShell. L'absence de ligne sur 3307 avant activation signifie qu'aucun processus n'y écoutait au moment du relevé. Après activation, la requête doit identifier le serveur MariaDB voulu et le port 3307. Le client demande le mot de passe à part.

```powershell
Get-CimInstance Win32_Service | Where-Object Name -Match 'maria|mysql' | Select-Object Name, State, PathName
Get-NetTCPConnection -LocalPort 3306,3307 -State Listen -ErrorAction SilentlyContinue
& '<chemin-du-client-MariaDB>\mariadb.exe' --protocol=TCP --host=127.0.0.1 --port=3307 --user='compte_de_test' --password --execute="SELECT VERSION(), @@port;"
```

Remplacer le chemin du client et le nom de compte de l'exemple avant exécution.

## 4. Préparer et lancer le projet

1. Récupérer la révision autorisée du dépôt lorsque son lien est validé. Noter cette révision. Préparer une base dédiée et des comptes fictifs. Configurer les variables nécessaires côté serveur, dont l'hôte, le port, le nom et le compte de la base, puis les paramètres d'envoi et de paiement de test si ces services sont retenus. Les valeurs secrètes restent hors du dépôt, du dossier public et du fichier compilé React.
2. Dans le dossier PHP, lancer `composer install` lorsque `composer.lock` existe et que Composer est exécuté avec le PHP 8.4 prévu. Contrôler avec `composer check-platform-reqs`. Dans le dossier React, lancer `npm ci` lorsque `package-lock.json` est disponible. Lancer `npm run build` si le script `build` est défini. Les chemins réels, la version des dépendances et le résultat restent à renseigner à partir de l'application.
3. Appliquer la procédure versionnée de création de la base de test quand elle existe. Servir la compilation React, vérifier l'accès direct à une route React et interroger l'API PHP sur le même hôte local prévu. Vérifier la connexion PDO, un parcours de commande fictif et la reprise après une erreur de test. [Composer](https://getcomposer.org/doc/03-cli.md) · [npm ci](https://docs.npmjs.com/cli/commands/npm-ci/) · [Vite](https://vite.dev/guide/static-deploy.html)

## 5. Démonstration à 0 € et preuves attendues

| Contrôle à réaliser | Résultat attendu | Trace à conserver |
| --- | --- | --- |
| PHP web et anciens projets | Food sur commande répond sous PHP 8.4 avec les extensions utiles. Les pages témoins des anciens projets répondent comme avant. | Contrôles de version, de configuration et de navigateur, sans données sensibles. |
| MariaDB et restauration | Connexion à MariaDB sur 3307 depuis l'API. Une sauvegarde restaurée dans une base de test reproduit les données fictives attendues. | Version, port, résultat PDO, compte des lignes et contrôle du jeu fictif restauré. |
| Parcours local | Catalogue, commande, suivi client et KDS. En cas d'indisponibilité externe, paiement et email sont simulés avec un jeu connu. | Captures et résultat attendu puis observé, avec mention de la simulation. |
| Démonstration SQL et NoSQL | Composant SQL réel via MariaDB. Composant NoSQL exercé lors d'un essai autorisé avec Redis distant facultatif, avec repli vérifié sur MariaDB. | Code et trace expurgée du résultat. Voir la [preuve prévue](../../01-Pilotage/Choix-technologiques.md#preuve-sql-et-nosql-pour-le-jury). |

Associer à chaque résultat la date, le contexte d'exécution et le lien vers sa preuve. Masquer mots de passe, jetons, liens de réinitialisation, coordonnées bancaires et données personnelles. La démonstration locale est indépendante d'une inscription ou d'une activation payante.

## 6. Retour arrière

- Apache et PHP. Replacer uniquement les fichiers de configuration modifiés depuis les copies identifiées. Contrôler leur empreinte et la syntaxe Apache, puis recharger le service si nécessaire. Vérifier les anciens hôtes et retirer le point de contrôle temporaire de Food sur commande.
- MariaDB. Si l'intervention a démarré un service initialement arrêté, rétablir cet état après analyse d'un échec et préserver MySQL actif sur 3306. Conserver les journaux. Tester une restauration dans une base distincte avant toute action sur une base existante.
- Application. Revenir à la dernière révision testée avec ses fichiers de verrouillage et la compilation correspondante. En cas de modification de schéma, tester la procédure de restauration en base de test avant de l'utiliser sur les données visées.

Ce retour arrière est à répéter lors des essais techniques. Son résultat sera ajouté après exécution. Il contribue à la compétence 8 du REAC, « Documenter le déploiement d’une application dynamique web ou web mobile ». [System Prompt Central V2, p. 7](../../07-Agents-IA/System-Prompt/SYSTEM_PROMPT_CENTRAL_V2.pdf) · [REAC DWWM](../../06-Examen-DWWM/Referentiels/REAC_DWWM_V04_02072024.pdf)
