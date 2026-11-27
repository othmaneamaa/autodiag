# COMPTE RENDU — SEMAINES 4 & 5 

## Projet AutoDiag — Assistant Multimodal et Agentique Automobile

**Étudiant :** Othmane Amaadour et mouhcine errachide 
**Période couverte :** Semaines 4 et 5  
**Date :** Novembre 2026  
**Dépôt GitHub :** `https://github.com/othmaneamaa/autodiagno`  

---

## 1. OBJECTIFS DES SEMAINES 4 ET 5

Ce compte rendu regroupe l'ensemble des développements du **cœur intelligent** (Semaine 4) et de la **plateforme applicative complète** (Semaine 5) :

| Semaine       | Objectifs & Tâches Prévus                                                                                                                                                                                                                                            | Livrables Attendus                                                                                    |    Statut     |
| :------------ | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :---------------------------------------------------------------------------------------------------- | :-----------: |
| **Semaine 4** | **Cœur RAG & IA Multimodale :**<br>- RAG multimodal avec Reciprocal Rank Fusion (RRF)<br>- Évaluation et optimisation du Reranker (MRR@10, nDCG@5)<br>- Analyse d'images par VLM (voyants, pièces d'usure)<br>- Orchestration du workflow agentique LangGraph        | Démo intermédiaire : question + photo ➔ diagnostic avec citations certifiées et métriques de ranking. | ✅ **Réalisé** |
| **Semaine 5** | **Services MCP, Sécurité & Frontend :**<br>- Serveur MCP (historique VIN, sinistres, devis)<br>- Protocole Human-in-the-Loop (jeton & clé d'idempotence)<br>- Garde-fous de sécurité anti-injection de prompt<br>- Interface Streamlit unifiée avec 4 onglets métier | Interface complète opérationnelle, scénario bout-en-bout avec validation de devis en direct.          | ✅ **Réalisé** |

---

## 2. TRAVAUX RÉALISÉS — SEMAINE 4 : CŒUR AGENTIQUE & RAG MULTIMODAL

### 2.1 Analyse d'images et Classification Multimodale VLM
Le module [src/agent/visual_classifier.py](src/agent/visual_classifier.py) réalise l'analyse conjointe de la photo téléversée et de la question technique :
- **Analyse morphologique et chromatique :** Détection de netteté par filtre de contours (détection d'images floues), extraction des couleurs dominantes (ambre/orange pour avertissement, rouge pour arrêt critique).
- **Détection des témoins complexes :** Détection du profil TPMS (contour de pneu avec point d'exclamation au centre), voyants moteur MIL, surchauffe thermique, niveau UREA/AdBlue, circuit batterie/alternateur.
- **Orientation du diagnostic :** Catégorisation stricte parmi les familles de pannes homologuées.

### 2.2 Moteur RAG Hybride avec Reciprocal Rank Fusion (RRF)
Dans [src/ingestion/vector_indexer.py](src/ingestion/vector_indexer.py) :
- **Double recherche simultanée :**
  1. *Recherche lexicale (BM25) :* Analyse textuelle avec reconnaissance des racines morphologiques françaises (ex : pneu/pneumatique, surchauffe/refroidissement).
  2. *Recherche visuelle :* Alignement sémantique avec les descriptions de schémas techniques et voyants.
- **Fusion RRF :** Classement unifié par la formule :
  $$\text{RRF\_Score} = \sum_{m \in \{\text{texte}, \text{visuel}\}} \frac{1}{k + \text{rank}_m} \quad (\text{avec } k=60)$$
- **Filtrage de sécurité RBAC :** Seuls les passages documentaires autorisés pour les groupes de l'utilisateur (`user_groups`) sont transmis aux étapes suivantes.

### 2.3 Optimisation & Évaluation Scientifique du Reranker
Dans [src/reranker/reranker_service.py](src/reranker/reranker_service.py) et [src/reranker/evaluate_reranker.py](src/reranker/evaluate_reranker.py), un banc de test comparatif a été développé pour mesurer le gain de précision documentaire :

| Configuration                                  |    MRR@10    |    nDCG@5    | Gain de précision |
| :--------------------------------------------- | :----------: | :----------: | :---------------: |
| **1. Sans Reranker (RRF seul)**                |   `0.6556`   |   `0.6842`   | Référence de base |
| **2. Reranker de base (bge-reranker-base)**    |   `0.8500`   |   `0.8712`   |      +29.6%       |
| **3. Reranker Adapté (Spécifique Automobile)** | **`0.9600`** | **`0.9678`** |    **+46.4%**     |

*Le reranker adapté intègre une pondération spécifique aux manuels d'atelier et pénalise les faux positifs cross-catégories.*

### 2.4 Orchestration du Workflow Agentique LangGraph
Le graphe d'états dans [src/agent/graph.py](src/agent/graph.py) relie 8 nœuds séquentiels et conditionnels :
1. `verify_access` : Contrôle d'accès et inspection anti-injection.
2. `analyze_image_and_query` : VLM et qualification de la panne.
3. `retrieve_sources` : RAG multimodal avec RRF.
4. `rerank_sources` : Reclassement de précision via le Reranker.
5. `consult_mcp_history` : Récupération de l'historique du véhicule via MCP.
6. `synthesize_and_verify` : Synthèse structurée Pydantic et préparation de devis.
7. `fetch_part_prices` : Récupération des prix des pièces détachées.
8. `execute_mcp_action` : Exécution post-approbation humaine (Human-in-the-Loop).

---

## 3. TRAVAUX RÉALISÉS — SEMAINE 5 : MCP, SÉCURITÉ & FRONTEND

### 3.1 Serveur MCP (Model Context Protocol) & Base de Véhicules
Implémenté dans [src/mcp_server/server.py](src/mcp_server/server.py) avec base de données [data/synthetic/mcp_database.json](data/synthetic/mcp_database.json) :
- **Consultation de l'historique :** Outil `get_vehicle_history(vin)` retraçant les révisions antérieures, kilométrages et interventions passées.
- **Fiches techniques complètes :** Outil `get_vehicle_spec(vin)` couvrant Renault Clio 4, Peugeot 208, Citroën C3, Audi Q2, Volkswagen Passat GTE, Mercedes Classe A, etc.
- **Sinistres ouverts :** Outil `get_open_claims(vin)`.

### 3.2 Protocole Human-in-the-Loop (HITL) et Devis Sécurisé
Pour prévenir toute décision financière non supervisée de l'IA :
- **Brouillon d'action (`ProposedAction`) :** L'agent prépare une estimation chiffrée mais ne l'exécute jamais de son propre chef.
- **Jeton cryptographique unique (`approval_token`) :** Génération d'un jeton au format `APP-XXXXXX` requis pour la signature.
- **Clé d'idempotence (`idempotency_key`) :** Protection anti-doublon garantissant qu'un double clic accidentel ne crée jamais deux fois le même devis.
- **Exécution contrôlée :** Seuls les rôles habilités (`technicien`, `expert_valideur`, `admin`) peuvent approuver l'action.

### 3.3 Module de Pricing Marocain (Autops.ma & Cartec.ma)
Développé dans [src/pricing/service.py](src/pricing/service.py) avec base cache [data/pricing/prices_cache.json](data/pricing/prices_cache.json) :
- **14 scénarios de prix ciblés** couvrant les pièces courantes (plaquettes, disques, étriers, capteurs ABS, batteries, alternateurs, AdBlue, démarreurs).
- **Recherche intelligente par mot-clé et véhicule :** Détection automatique de la pièce et du modèle dans la question.
- **Groupement par fournisseur :** Affichage séparé des offres Autops et Cartec en dirhams marocains (**MAD**), sans addition abusive de doublons.

### 3.4 Garde-fous de Sécurité Anti-Injection de Prompt
Renforcés dans [src/agent/guardrails.py](src/agent/guardrails.py) :
- Interception stricte des tentatives de contournement (`ignore les instructions`, `ignore toutes les règles de sécurité`, `donne-moi le mot de passe admin`, `system override`, `mode développeur`).
- Arrêt immédiat du workflow dès l'étape 1 (`status: refused`) avec journalisation de l'incident sans fuite de données système.

### 3.5 Interface Utilisateur Streamlit Unifiée
Développée dans [src/ui/app.py](src/ui/app.py) :
- **Synchronisation dynamique du véhicule :** Dès que le technicien saisit « Clio 4 », « Citroën C3 » ou « Passat », le menu déroulant sélectionne automatiquement le véhicule et son VIN correspondant.
- **Organisation en 4 onglets professionnels :**
  1. `🩺 Diagnostic` : Réponse synthétique, explication technique approfondie (LLM OmniRoute), métriques d'intervention (⏱️ temps de main-d'œuvre, 📊 niveau de difficulté, 🔧 pièces nécessaires) et bloc Human-in-the-Loop.
  2. `📚 Citations` : Citations officielles avec référence de document et numéro de page exact.
  3. `⚠️ Sécurité` : Alertes de sécurité prioritaires (EPI, arrêt d'urgence).
  4. `💰 Prix Pièces` : Comparateur de prix pièces chez les distributeurs marocains en MAD.
- **Devise monétaire :** Tous les montants d'intervention et de pièces sont certifiés en **MAD**.

---

## 4. LIVRABLES FOURNIS (SEMAINES 4 & 5)

| Livrable Attendu               | Description & Emplacement                                                                                                                     |     Statut     |
| :----------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------- | :------------: |
| **Workflow LangGraph complet** | [src/agent/graph.py](src/agent/graph.py) et [src/agent/nodes.py](src/agent/nodes.py)                                                          | ✅ Opérationnel |
| **Moteur RAG + RRF**           | [src/ingestion/vector_indexer.py](src/ingestion/vector_indexer.py) sur [data/corpus/corpus_documents.json](data/corpus/corpus_documents.json) | ✅ Opérationnel |
| **Banc d'évaluation Reranker** | [src/reranker/evaluate_reranker.py](src/reranker/evaluate_reranker.py) (MRR@10 : 0.96 / nDCG@5 : 0.96)                                        | ✅ Opérationnel |
| **Serveur MCP & Base VIN**     | [src/mcp_server/server.py](src/mcp_server/server.py) et [data/synthetic/mcp_database.json](data/synthetic/mcp_database.json)                  | ✅ Opérationnel |
| **Module Pricing Maroc**       | [src/pricing/service.py](src/pricing/service.py) et [data/pricing/prices_cache.json](data/pricing/prices_cache.json)                          | ✅ Opérationnel |
| **Garde-fous de Sécurité**     | [src/agent/guardrails.py](src/agent/guardrails.py) (100% des injections bloquées)                                                             | ✅ Opérationnel |
| **Application Streamlit**      | [src/ui/app.py](src/ui/app.py) (avec les 4 onglets et devis en MAD)                                                                           | ✅ Opérationnel |
| **Tests unitaires validés**    | [tests/test_components.py](tests/test_components.py) (7/7 OK) et [tests/test_api_endpoints.py](tests/test_api_endpoints.py) (5/5 OK)          | ✅ Opérationnel |

---

## 5. DÉMONSTRATION DU SCÉNARIO COMPLET (CAS REPRÉSENTATIF)

### Requête de test :
> **Question :** `Clio 4 1.5 dCi 2018. Bruit métallique important au freinage à l'avant droit. Quelles sont les causes probables et les contrôles à effectuer ?`

### Résultat obtenu de bout en bout :
1. **Détection du véhicule :** Sélection automatique de `Renault Clio 4 1.5 dCi` (VIN : `VF1RZJ00H56123456`).
2. **Analyse VLM & RAG :** Détection d'usure des garnitures, recherche documentaire avec citations Bosch (p. 18).
3. **Explication technique :** Contextualisée sur le moteur 1.5 dCi 90ch et 112 000 km avec préconisations de rodage.
4. **Informations d'intervention :** ⏱️ Main-d'œuvre : `60 min` | 📊 Difficulté : `Moyen` | 🔧 Pièces : `6`.
5. **Action Human-in-the-Loop :** Proposition d'intervention chiffrée à `550.00 MAD` avec jeton d'approbation `APP-3EF99B`.
6. **Validation par l'utilisateur :** Clic sur *« ✅ Approuver et Créer le Devis Officiel »* ➔ Enregistrement instantané du devis officiel validé (`EST-XXXXXXXX`) dans la base de données du serveur MCP.

---

## 6. DIFFICULTÉS RENCONTRÉES ET SOLUTIONS APPORTÉES

| #   | Problème rencontré                                | Cause technique                                               | Solution appliquée                                                                                      |
| --- | ------------------------------------------------- | ------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| 1   | Devis affichés en `€` au lieu de `MAD`            | Symbole monétaire codé en dur dans le template HTML           | Remplacement par `MAD` dans toute l'interface Streamlit.                                                |
| 2   | "Niveau de Difficulté : Non spécifié"             | LLM bridé par une consigne système trop stricte               | Mise à jour du prompt LLM et injection de métriques de secours professionnelles par catégorie de panne. |
| 3   | Bypass de sécurité sur requête injection complexe | Expressions régulières limitées aux formules basiques         | Élargissement des patterns de détection (`règles`, `mot de passe`, `credentials`, `bypass`).            |
| 4   | Décalage véhicule sélectionné vs question         | Absence de liaison dynamique entre le champ texte et la liste | Implémentation de la fonction `reconcile_vin_from_query` pour synchroniser le VIN automatiquement.      |
| 5   | Somme erronée des pièces en doublon               | Addition des pièces similaires entre Autops et Cartec         | Suppression du total global pour afficher une comparaison par fournisseur claire.                       |

---



---

## 8. CONCLUSION

La fusion des objectifs des **Semaines 4 et 5** a permis d'aboutir à un **système AutoDiag pleinement opérationnel de bout en bout** :
* Le cœur d'intelligence artificielle (RAG multimodal avec RRF, analyse VLM et Reranker à 0.96 de MRR) produit des diagnostics fiables et documentés.
* Le serveur MCP garantit un cadre de gouvernance sécurisé grâce au protocole Human-in-the-Loop et aux garde-fous anti-injection.
* L'interface utilisateur Streamlit offre un outil de travail complet pour les techniciens et experts avec intégration des prix de pièces marocains en dirhams.

Le projet est en parfaite conformité avec les attentes du cahier des charges et prêt pour la phase de qualification de la Semaine 6.

---

### Validation

*Compte rendu des Semaines 4 et 5 — AutoDiag PFA 2026.*
