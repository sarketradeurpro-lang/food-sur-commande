# Architecture technique cible

TECH-01 phase 4 · 30 novembre 2026. Schémas de conception. Routes, dépendances et échanges à tester lors de l'implémentation. Références. [Choix technologiques](../../01-Pilotage/Choix-technologiques.md) · [Documentation technique](../../05-Deploiement/Documentation/Documentation-technique.md)

## Rendus validés en conception

Les deux rendus ont été compilés par le chef de projet avec Mermaid CLI 12.2.0. La revue visuelle de ChatGPT les valide en conception. La vue générale est à présenter en paysage. Certains libellés de la séquence KDS traversent les lignes de vie. Les essais applicatifs restent à exécuter. [Validation finale TECH-01](../../07-Agents-IA/Validations-ChatGPT/VALIDATION_FINALE_CHATGPT_TECH-01.md)

| Vue | Source Mermaid | Rendu validé en conception |
| --- | --- | --- |
| Architecture générale | [architecture.mmd](Diagrammes/architecture.mmd) | [architecture.svg](Diagrammes/architecture.svg) |
| Séquence KDS | [sequence-kds.mmd](Diagrammes/sequence-kds.mmd) | [sequence-kds.svg](Diagrammes/sequence-kds.svg) |

## Vue d'ensemble

```mermaid
flowchart LR
    subgraph browser["Navigateur"]
        client["React et React Router - client et administration"]
        kds["React - KDS du personnel"]
    end

    subgraph backend["Apache - API PHP 8.4"]
        router["Routage et contrôleurs HTTP"]
        webhook["Événements de paiement · contrôle de signature"]
        guard["Sessions, CSRF et permissions"]
        services["Services métier"]
        dataAccess["Composants d'accès aux données et PDO"]
        email["PHPMailer"]
    end

    subgraph data["Données"]
        maria[("MariaDB - données de référence et sessions")]
        redis[("Redis facultatif - cache reconstituable")]
    end

    subgraph providers["Services candidats"]
        stripe["Stripe Sandbox - paiement et remboursement simulés"]
        brevo["Brevo Free - emails transactionnels"]
    end

    client -->|"HTTPS et JSON via Fetch"| router
    kds -->|"HTTPS et demandes périodiques"| router
    router --> guard
    guard -->|"Rôles et droits vérifiés"| services
    guard -->|"Lire ou révoquer une session"| dataAccess
    services -->|"Lire et enregistrer les opérations"| dataAccess
    dataAccess -->|"PDO et transactions"| maria
    dataAccess -.->|"Cache facultatif"| redis
    services -->|"Appels de test côté serveur"| stripe
    stripe -->|"Événement de test signé"| webhook
    webhook -->|"Vérification et traitement unique"| services
    services -->|"Envoyer un email après confirmation de l'action"| email
    email -->|"Transport SMTP prévu"| brevo
```

| Couche | Responsabilité |
| --- | --- |
| Interface | Présente les écrans et états. React Router change de vue. Fetch appelle l'API. Le KDS, ou écran de cuisine, récupère les commandes utiles par demandes régulières. |
| HTTP | Apache sert les fichiers publics et transmet les routes API à PHP. Le routage dirige chaque requête vers le contrôleur. |
| Contrôle d'accès | Le serveur associe le cookie de session à la session persistée dans MariaDB. Il vérifie l'expiration, la révocation, la permission et le CSRF sur les actions authentifiées concernées. |
| Métier | Applique les règles du projet, par exemple la capacité de créneau, la confirmation et la transition de statut. Les opérations externes sont suivies et vérifiées côté serveur. |
| Données | Les composants utilisent PDO et des transactions MariaDB. Redis peut accélérer une lecture reconstituable. En cas d'absence de cache, la lecture utile vient de MariaDB. |
| Intégrations | Stripe Sandbox fournit un résultat de test. PHPMailer compose les emails et utilise le transport retenu. Un échec email laisse une trace de reprise et ne doit pas effacer l'état métier confirmé. |

## Mise à jour du KDS et notification client

```mermaid
sequenceDiagram
    participant kds as React KDS
    participant api as API PHP
    participant db as MariaDB
    participant mailer as PHPMailer
    participant client as React client
    kds->>api: Demander les commandes utiles
    api->>db: Vérifier la session et lire les commandes autorisées
    db-->>api: Liste opérationnelle
    api-->>kds: Réponse JSON
    kds->>api: Passer une commande à Prête
    api->>db: Vérifier accès et enregistrer statut et notification
    db-->>api: Transaction confirmée
    api-->>kds: Nouveau statut
    api->>mailer: Préparer l'email commande prête
    client->>api: Demander l'état et les notifications de sa commande
    api->>db: Vérifier la session et lire les données du client
    db-->>api: Statut et notification interne
    api-->>client: Afficher la commande prête
```

Les notifications internes couvrent chaque changement de statut de commande. Les quatre emails de suivi couvrent confirmation, commande prête, décision d'annulation et remboursement. Vérification d'adresse, récupération de mot de passe et invitation employé relèvent des emails de sécurité. [RM-28](../../01-Pilotage/Regles-metier.md#rm-28--notifications) · [KDS et espace client](Diagrammes/Diagramme-KDS-espace-client.md)

## Sessions et limites de confiance

Le navigateur envoie le cookie de session. PHP vérifie la session dans MariaDB à chaque requête authentifiée, puis contrôle le rôle et le droit sur la ressource. Une révocation prend effet au contrôle suivant. Un client lit ses propres commandes. Le personnel de cuisine reçoit les seules données opérationnelles. Une réponse de retour du navigateur ne suffit pas pour confirmer un paiement. Les événements Stripe suivront les contrôles d'origine et de traitement unique prévus côté serveur. [Arbitrages DATA-01](../../01-Pilotage/Journal-des-decisions.md#data-01--arbitrages-a1-à-a20) · [Permissions](Diagrammes/Matrice-permissions.md) · [Statuts](Diagrammes/Diagramme-statuts.md)
