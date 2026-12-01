# Environnement de développement

TECH-01 phase 3 · Consolidation du 30 novembre 2026. Valeurs reprises du diagnostic transmis. Les chemins sans relevé d'origine sont indiqués comme inconnus. L'installation et l'environnement web sont à vérifier en intervention distincte. [Rapport consolidé](../../07-Agents-IA/Rapports-agents/RAPPORT_CODEX_TECH-01_PHASE-3.md)

## Poste et services

| Élément | Version, état et port | Chemin et preuve à compléter |
| --- | --- | --- |
| Windows | Windows 11 | Édition, build et chemin de travail du système à rattacher si utiles. |
| Espace de travail | Food sur commande | `C:\Users\david\Downloads\Food-sur-commande`. Dossier partagé identifié pour la phase documentaire. |
| Mémoire | 8 Gio installés, 7,68 Gio utilisables. Dernière mesure ponctuelle de 274 Mio disponibles. | Associer l'heure de la mesure et la charge en cours à la sortie d'origine. |
| Disque | 199,4 Gio disponibles lors du diagnostic | Volume et heure de la mesure à rattacher. |
| PHP CLI | 8.4.15 | Chemin du binaire et du `php.ini` à extraire des preuves d'origine. |
| Apache et PHP web | Apache 2.4.65, PHP configuré en 8.3.28 | Nom et chemins du service, du binaire et des configurations à rattacher. Les ports web et la réponse HTTP du projet restent à établir. |
| MariaDB | 11.4.9, service arrêté, port 3307 configuré | Identifier le service exact, le fichier de configuration, le répertoire de données et le journal. L'écoute sur 3307 et l'accès PDO restent à vérifier après diagnostic. |
| MySQL | 8.4.7, actif sur 3306 | Nom et chemins de service à rattacher. Préserver le service et les projets qui l'utilisent. |

Versions d'outils relevées. Composer 2.11.2, Node.js 24.22.1, npm 11.19.1, Sass 1.104.1, Git 2.54.0, GitHub CLI 2.103.3, Java Temurin 25.0.5, Mermaid CLI 12.2.0, GanttProject 3.3.3330 et VS Code 1.148.0. [Inventaire des outils et vérifications](Inventaire-outils.md)

## PHP et extensions

- **CLI**. Extensions nécessaires présentes d'après le diagnostic. Argon2id a réussi en ligne de commande. La liste brute des modules et le fichier de configuration chargé restent à rattacher.
- **Web**. Vérifier depuis l'hôte dédié le PHP 8.4, l'accès PDO et son pilote MariaDB/MySQL, ainsi que la disponibilité des fonctions utiles aux sessions, à la sérialisation JSON, à HTTPS et aux traitements du projet. Établir la liste exacte après le verrouillage des dépendances. Faire l'essai Argon2id avec une donnée fictive via Apache.
- **Écart**. PHP CLI 8.4.15 et PHP Apache 8.3.28 ont des contextes distincts. La disponibilité d'une extension dans le terminal ne tranche pas son état côté web. Configuration FastCGI par hôte à étudier pour protéger les projets existants. [Guide d'installation](../Documentation/Guide-installation.md)
- **Données**. MariaDB demeure la cible. Redis est facultatif, distant s'il est utilisé pendant une démonstration autorisée. Le fonctionnement courant peut s'appuyer sur MariaDB seule. [Architecture cible](../../02-Conception/Architecture/Architecture-technique.md)

Lors de la prochaine intervention autorisée, comparer les preuves CLI et HTTP, puis relever les services, ports, chemins et paramètres réellement utilisés. Les fichiers de configuration et leurs valeurs sensibles seront conservés dans les emplacements autorisés. [Choix technologiques](../../01-Pilotage/Choix-technologiques.md)
