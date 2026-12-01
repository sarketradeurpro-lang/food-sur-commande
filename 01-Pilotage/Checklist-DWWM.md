# Checklist et matrice DWWM

Le REAC liste **huit compétences professionnelles**. Dans le devoir de formation, le brief exige les compétences 2 à 7 dans le dossier. Les compétences 1 et 8 sont facultatives dans ce dossier. Pour l'examen du titre, le référentiel prévoit un entretien technique portant sur les huit compétences et un questionnaire professionnel portant sur les compétences 1 et 5.

Aucune compétence n'est déclarée maîtrisée ici. La maîtrise sera vérifiée avec l'utilisateur.

## Sources officielles vérifiées

| Document | Version et date | Pages utilisées |
| --- | --- | --- |
| REAC TP-01280 | Version 04, 02/07/2024, 40 pages | Vue synoptique p. 8 ; liste p. 10 ; fiches activités p. 11 à 14 ; fiches compétences p. 15 à 29 ; compétences transversales p. 31 et 32 |
| Référentiel d'évaluation TP-01280 | Version 04, JO 13/05/2023, mise à jour 02/07/2024, 36 pages | Modalités p. 4 et 8 ; contenu et plans p. 5 à 7 ; critères p. 9 à 12 |
| Brief du devoir | 2 pages | Compétences obligatoires p. 1 ; durée et livrables p. 2 |
| Consignes de remise | Fichier `.odt` | Livrables, nommage des deux PDF, dépôt des fichiers |
| Guide de remise GitHub | PDF de 3 pages | Visibilité publique et accès du correcteur, p. 1 à 3 |

Les fichiers sont dans `06-Examen-DWWM/Consignes-officielles/` et `06-Examen-DWWM/Referentiels/`.

## Les huit compétences officielles

| N° | Intitulé exact du REAC | Activité type | Pages REAC | Dans le dossier du devoir | Modalités du titre |
| --- | --- | --- | --- | --- | --- |
| 1 | Installer et configurer son environnement de travail en fonction du projet web ou web mobile | AT 1 | 15-16 | Non obligatoire | Entretien, questionnaire |
| 2 | Maquetter des interfaces utilisateur web ou web mobile | AT 1 | 17-18 | Obligatoire (brief p. 1) | Présentation, entretien |
| 3 | Réaliser des interfaces utilisateur statiques web ou web mobile | AT 1 | 19-20 | Obligatoire (brief p. 1) | Présentation, entretien |
| 4 | Développer la partie dynamique des interfaces utilisateur web ou web mobile | AT 1 | 21-22 | Obligatoire (brief p. 1) | Présentation, entretien |
| 5 | Mettre en place une base de données relationnelle | AT 2 | 23-24 | Obligatoire (brief p. 1) | Présentation, entretien, questionnaire |
| 6 | Développer des composants d’accès aux données SQL et NoSQL | AT 2 | 25-26 | Obligatoire (brief p. 1) | Présentation, entretien |
| 7 | Développer des composants métier coté serveur | AT 2 | 27-28 | Obligatoire (brief p. 1) | Présentation, entretien |
| 8 | Documenter le déploiement d’une application dynamique web ou web mobile | AT 2 | 29 | Non obligatoire | Entretien |

Activité type 1 : « Développer la partie front-end d’une application web ou web mobile sécurisée ». Activité type 2 : « Développer la partie back-end d’une application web ou web mobile sécurisée ».

## Matrice de suivi

| Compétence | Mission associée | Fonctionnalité associée | Preuve disponible | Fichier concerné | Test associé | Explication attendue devant le jury | Niveau | État |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | DOC-01, documentation seulement | Aucune réalisation | Aucune preuve d'installation relevée | `Choix-technologiques.md` | Aucun | Expliquer pourquoi les outils restent à vérifier | À évaluer | Non vérifié |
| 2 | ORG-01, rangement des livraisons ; METIER-01, correspondance documentaire | Zoning 39 écrans fonctionnels | Zoning 44 pages, charte 12 pages, correspondance V2 documentaire | `02-Conception/Zoning/Zoning_complet_DWWM.pdf` · `02-Conception/Zoning/Zoning_v2_correspondance.md` | Comptage des pages effectué | Justifier le parcours et l'enchaînement des écrans, sans compter les variantes responsive | À évaluer | Livrables validés, maîtrise non évaluée |
| 3 | Aucune | Aucune | Aucune | `03-Developpement/` est vide | Aucun | Expliquer la conformité à la maquette | À évaluer | Non vérifié |
| 4 | Aucune | Aucune | Aucune | `03-Developpement/` est vide | Aucun | Expliquer une interaction de bout en bout | À évaluer | Non vérifié |
| 5 | Aucune | Aucune | Aucun schéma | `02-Conception/Base-de-donnees/` est vide | Aucun | Lire un schéma et justifier les relations | À évaluer | Non vérifié |
| 6 | Aucune | Aucune | Aucune | Aucun composant | Aucun | Vérifier la couverture SQL et NoSQL exigée | À évaluer | Non vérifié |
| 7 | METIER-01, documentation des règles côté serveur | 36 règles métier, 8 vérifications, pas de code | 36 fiches, matrices, diagrammes, parcours et scénarios prévus | `Regles-metier.md` · `Matrice-tracabilite-RM-V.md` · `02-Conception/Architecture/Diagrammes/` | Aucun résultat observé ; scénarios dans `04-Tests-et-Validation/Tests-fonctionnels/Criteres-validation-RM.md` | Expliquer la règle des 15 commandes par créneau, le contrôle serveur et la protection contre la concurrence | À évaluer | Documenté, non vérifié |
| 8 | DOC-01, modèles seulement | Aucun déploiement | Modèles vides de choix techniques | `05-Deploiement/Documentation/` | Aucun | Expliquer la procédure et les scripts quand ils existeront | À évaluer | Non vérifié |

« À évaluer » signifie qu'aucun contrôle de maîtrise n'a été fait avec l'utilisateur. Ce n'est pas un niveau de compétence.

## Modalités d'évaluation

| Modalité | Durée | Compétences concernées | Référence |
| --- | --- | --- | --- |
| Présentation d'un projet réalisé en amont de la session | 35 min | 2, 3, 4, 5, 6, 7 | RE p. 4 ; le brief p. 2 fixe 45 min pour la mise en situation du devoir |
| Entretien technique | 40 min | 1 à 8 | RE p. 4, précisions p. 7 et 8 |
| Questionnaire professionnel | 30 min | 1 et 5 | RE p. 4 et 8 |
| Questionnement à partir de productions | Sans objet | Aucune | RE p. 4 et 8 |
| Entretien final | 15 min | — | RE p. 4 |
| Durée totale pour le candidat | 2 h | — | RE p. 4 |

Le questionnaire porte sur une documentation technique en anglais : deux questions fermées en français et deux questions ouvertes en anglais (RE p. 4 et 8).

## Compétences transversales

Elles ne comptent pas parmi les huit compétences professionnelles. Elles sont décrites dans le REAC pages 31 et 32 : « Communiquer en français et en anglais », « Mettre en oeuvre une démarche de résolution de problème », « Apprendre en continu ».

## Livrables à contrôler

| Livrable | État actuel | Critère de contrôle |
| --- | --- | --- |
| Lien vers le dépôt GitHub | Non vérifié | Lien du projet et dépôt public accessible au correcteur selon le guide de remise. La publication suit une autorisation distincte. |
| Dossier de projet PDF | Non vérifié | 30 à 50 pages hors garde, sommaire et annexes, avec 30 pages d'annexes au maximum (RE p. 5). Nom du devoir `Nom_Prenom_Titre_devoir.pdf`. |
| Support de présentation PDF | Non vérifié | Plan du projet de formation (RE p. 6 et 7), diapositives lisibles et contenu cohérent avec le dossier. Nom du devoir `Nom_Prenom_Titre_devoir.pdf`. |

Pour le devoir, déposer les deux PDF selon la consigne de remise. Pour la session du titre, préparer aussi le dossier imprimé que le jury consulte avant la présentation (RE p. 4). [Consignes de remise](../06-Examen-DWWM/Consignes-officielles/consigne.odt) · [Guide GitHub](<../06-Examen-DWWM/Consignes-officielles/git et gihub lien.pdf>)

Le contexte est désormais précisé : projet personnel fictif réalisé dans le cadre de la formation DWWM au Centre Européen de Formation, en La Réunion, France (DC-01 et DC-02). Le plan du dossier et du diaporama pourra être choisi sur cette base (RE p. 5 à 7), sans le rédiger pendant METIER-01.

## Preuves documentaires METIER-01 ajoutées

Ces fichiers sont des preuves de documentation. Ils ne remplacent ni une maquette, ni un composant serveur, ni un test exécuté.

- [Règles métier](Regles-metier.md) : 36 fiches de 12 champs, 8 vérifications, 11 décisions complémentaires.
- [Matrice de traçabilité](Matrice-tracabilite-RM-V.md) : lien RM ↔ V ↔ écran ↔ scénario prévu.
- [Matrice des permissions](../02-Conception/Architecture/Diagrammes/Matrice-permissions.md) : Visiteur, Client, Employé, Administrateur.
- [Diagramme des statuts](../02-Conception/Architecture/Diagrammes/Diagramme-statuts.md) : commande, paiement, remboursement séparés.
- [Diagramme KDS et espace client](../02-Conception/Architecture/Diagrammes/Diagramme-KDS-espace-client.md) : cinq étapes et synchronisation.
- [Parcours de commande](../02-Conception/Architecture/Parcours-utilisateurs/Parcours-commande.md) et [parcours anti-gaspillage](../02-Conception/Architecture/Parcours-utilisateurs/Parcours-anti-gaspillage.md).
- [Critères de validation](../04-Tests-et-Validation/Tests-fonctionnels/Criteres-validation-RM.md) : jeux d'essai prévus, résultats observés vides.
- [Fiche pédagogique](../06-Examen-DWWM/Preparation-orale/Fiches-pedagogiques/METIER-01-regles-metier.md) et [questions-réponses](../06-Examen-DWWM/Preparation-orale/Questions-reponses/METIER-01-questions-regles.md) : niveau de maîtrise non évalué.

## Règle permanente

Ne jamais déclarer une compétence maîtrisée sans vérification auprès de l'utilisateur. Une réalisation par un agent IA n'est pas une compétence acquise par l'utilisateur.
