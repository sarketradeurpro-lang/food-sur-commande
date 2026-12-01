# Index documentaire — Food sur commande

Document interne de pilotage. Les décisions relatives au jury et au futur dépôt sont préparées dans un document distinct. [Plan de diffusion DWWM et GitHub](../07-Agents-IA/PLAN_DIFFUSION_DWWM_GITHUB.md)

## Documents actifs

| Usage | Référence |
| --- | --- |
| Périmètre, règles et avancement | [Cahier des charges](CAHIER_DES_CHARGES.md) · [Règles métier](Regles-metier.md) · [Suivi du projet](SUIVI_PROJET.md) |
| Tests et compétences | [Matrice RM–V](Matrice-tracabilite-RM-V.md) · [Scénarios prévus](../04-Tests-et-Validation/Tests-fonctionnels/Criteres-validation-RM.md) · [Checklist DWWM](Checklist-DWWM.md) |
| Conception actuellement conservée | [Zoning actif](../02-Conception/Zoning/Zoning_complet_DWWM.pdf) · [Charte active](../02-Conception/Charte-graphique/Charte_graphique_Food_sur_commande.pdf) · [Correspondance documentaire V2](../02-Conception/Zoning/Zoning_v2_correspondance.md) |
| Ressources de travail | [Inventaire graphique et polices](../02-Conception/Ressources-graphiques/INVENTAIRE_ASSETS.md) |
| Mission métier clôturée | [Rapport METIER-02 Lot 1](../07-Agents-IA/Rapports-agents/RAPPORT_CODEX_METIER-02_LOT-1.md) · [Validation finale sur rapport](../07-Agents-IA/Validations-ChatGPT/VALIDATION_FINALE_CHATGPT_METIER-02_LOT-1.md) |

## Pièces historiques et redondances conservées

Les deux pièces déplacées conservent leurs contenus. Le prompt porte d'anciennes règles de capacité et de numérotation. La fiche DeepSeek mise de côté cite un ancien dossier de travail. Pour reprendre la conception, utiliser le cahier des charges et le suivi actuels.

| Ancien emplacement | Nouvel emplacement | SHA-256 conservé |
| --- | --- | --- |
| `02-Conception/Zoning/PROMPT_CLAUDE_ZONING.md` | [01-Pilotage/Archives/PROMPT_CLAUDE_ZONING.md](Archives/PROMPT_CLAUDE_ZONING.md) | `7de04cd645cb5ecd20c35c82fbfb0403065e492db79129f3a5d9cf9e7ceee3e4` |
| `07-Agents-IA/Missions/MISSION_DEEPSEEK_01.md` | [01-Pilotage/Archives/MISSION_DEEPSEEK_01.md](Archives/MISSION_DEEPSEEK_01.md) | `4486b2b81a629651ed9a276f87873d30a56e3d344fa82bc749d85627edb91bc2` |

Les [règles antérieures à METIER-01](Archives/Regles-metier_avant_METIER-01.md), les [archives de PLANNING-01](Archives/PLANNING-01/) et les [archives de PLANNING-02](Archives/PLANNING-02/) restent à leur emplacement. Au relevé d'intégrité de ce lot, les dix fichiers de l'archive PLANNING-02 correspondent octet pour octet à leurs homologues actifs. Ils sont conservés comme trace. Les fichiers de planning archivés et les versions actives relèvent de leur propre suivi. Les rapports historiques et les supports METIER-01 restent des pièces de leurs missions. [Fiche METIER-01](../06-Examen-DWWM/Preparation-orale/Fiches-pedagogiques/METIER-01-regles-metier.md) · [Questions METIER-01](../06-Examen-DWWM/Preparation-orale/Questions-reponses/METIER-01-questions-regles.md)

Les six dossiers opérationnels sous `.dsh/skills/` gardent leur copie documentaire sous `07-Agents-IA/Skills/`. Les deux emplacements sont conservés et les fichiers de chaque paire ont la même empreinte après la correction. Le script [extract_pdfs.py](../scratch/extract_pdfs.py) reste une trace du travail de lecture des PDF.

## Douze références historiques documentées

Ce tableau donne les destinations utilisables sans réécrire les pièces sources. Les numéros de ligne restent ceux des fichiers historiques, dont le contenu est conservé.

| ID d'audit | Document conservé | Référence historique | Destination vérifiée |
| --- | --- | --- | --- |
| L11 | `01-Pilotage/Archives/PLANNING-01/Planning.md`, ligne 3 | `SUIVI_PROJET.md` | [01-Pilotage/SUIVI_PROJET.md](SUIVI_PROJET.md) |
| L12 | `01-Pilotage/Archives/PLANNING-02/Planning.md`, ligne 3 | `Archives/PLANNING-01/` | [01-Pilotage/Archives/PLANNING-01](Archives/PLANNING-01) |
| L13 | `01-Pilotage/Archives/Regles-metier_avant_METIER-01.md`, ligne 3 | `CAHIER_DES_CHARGES.md` | [01-Pilotage/CAHIER_DES_CHARGES.md](CAHIER_DES_CHARGES.md) |
| L14 | `01-Pilotage/Archives/Regles-metier_avant_METIER-01.md`, ligne 3 | `SUIVI_PROJET.md` | [01-Pilotage/SUIVI_PROJET.md](SUIVI_PROJET.md) |
| L15 | `01-Pilotage/Archives/Regles-metier_avant_METIER-01.md`, ligne 45 | `Journal-des-decisions.md` | [01-Pilotage/Journal-des-decisions.md](Journal-des-decisions.md) |
| L28 | `01-Pilotage/Archives/MISSION_DEEPSEEK_01.md`, ligne 17 | `CAHIER_DES_CHARGES.md` | [01-Pilotage/CAHIER_DES_CHARGES.md](CAHIER_DES_CHARGES.md) |
| L29 | `01-Pilotage/Archives/MISSION_DEEPSEEK_01.md`, ligne 18 | `SUIVI_PROJET.md` | [01-Pilotage/SUIVI_PROJET.md](SUIVI_PROJET.md) |
| L30 | `01-Pilotage/Archives/MISSION_DEEPSEEK_01.md`, ligne 19 | `PROMPT_CLAUDE_ZONING.md` | [01-Pilotage/Archives/PROMPT_CLAUDE_ZONING.md](Archives/PROMPT_CLAUDE_ZONING.md) |
| L31 | `01-Pilotage/Archives/MISSION_DEEPSEEK_01.md`, ligne 20 | `preparation examen pro/brief.pdf` | [06-Examen-DWWM/Consignes-officielles/brief.pdf](../06-Examen-DWWM/Consignes-officielles/brief.pdf) |
| L32 | `01-Pilotage/Archives/MISSION_DEEPSEEK_01.md`, ligne 21 | `preparation examen pro/consigne.odt` | [06-Examen-DWWM/Consignes-officielles/consigne.odt](../06-Examen-DWWM/Consignes-officielles/consigne.odt) |
| L33 | `01-Pilotage/Archives/MISSION_DEEPSEEK_01.md`, ligne 22 | `preparation examen pro/REV2_DWWM_V04_02072024.pdf` | [06-Examen-DWWM/Referentiels/REV2_DWWM_V04_02072024.pdf](../06-Examen-DWWM/Referentiels/REV2_DWWM_V04_02072024.pdf) |
| L34 | `01-Pilotage/Archives/MISSION_DEEPSEEK_01.md`, ligne 23 | `REAC_DWWM_V04_02072024.pdf` | [06-Examen-DWWM/Referentiels/REAC_DWWM_V04_02072024.pdf](../06-Examen-DWWM/Referentiels/REAC_DWWM_V04_02072024.pdf) |

## Pièces originales manquantes

| Pièce | État constaté |
| --- | --- |
| Rapport original ORG-01 | Absent des emplacements contrôlés. La fiche pédagogique ORG-01 reste une pièce distincte. |
| Rapport original FONC-01 | Absent. Le suivi conserve la mention transmise concernant la validation de l'analyse avec réserves. |
| `RAPPORT_DEEPSEEK_CONCEPTION.md` | Rapport attendu par la fiche DeepSeek mise de côté. Aucun exemplaire retrouvé dans les emplacements contrôlés. |
| Avis original ChatGPT de METIER-01 | La transmission est mentionnée dans le rapport METIER-01. La pièce originale distincte et une validation finale locale restent absentes. |
| Validation finale ASSET-01 | Aucune version finale locale retrouvée. L'autorisation ASSET-01 est conservée. |

Pour compléter ces entrées, utiliser uniquement une pièce effectivement reçue avec sa provenance. [Rapport d'origine de l'audit](../07-Agents-IA/Rapports-agents/RAPPORT_CODEX_AUDIT_GLOBAL_02.md)
