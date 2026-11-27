# COMPTE RENDU — SEMAINE 3

## Projet AutoDiag — Assistant Multimodal et Agentique Automobile

**Étudiant :** Othmane Amaadour  
**Date :** Novembre 2026  
**Path du projet :** `C:\Users\Lenovo\Desktop\pfa-project-mix`  
**Dépôt GitHub :** `https://github.com/othmaneamaa/autodiagno`  

---

## 1. OBJECTIFS DE LA SEMAINE 3 (RÉALISATION TECHNIQUE)

Les objectifs fixés pour la semaine 3 concernaient la mise en place de l'infrastructure d'exécution, le pipeline d'ingestion documentaire et l'exposition des services :

| # | Objectif | Détail | Statut |
|---|----------|--------|--------|
| 1 | Mise en place de l'environnement | Git (dépôt, commits, push GitHub) & Docker Compose (orchestration des 4 services) | ✅ Réalisé |
| 2 | Extraction des PDF | Module d'extraction de manuels techniques avec PyMuPDF (`fitz`) | ✅ Réalisé |
| 3 | Indexation vectorielle | Configuration BGE-M3 / CLIP / Qdrant et moteur hybride RRF + BM25 avec filtrage RBAC | ✅ Réalisé |
| 4 | API FastAPI sécurisée | API REST opérationnelle avec authentification JWT et contrôle d'accès RBAC (4 rôles) | ✅ Réalisé |
| 5 | Validation & Tests | Tests unitaires sur les endpoints API et sur l'extraction PDF | ✅ Réalisé |

---

## 2. TRAVAUX ET TÂCHES RÉALISÉS

### 2.1 Environnement d'exécution (Git, Docker & Docker Compose)

**1. Gestion de versions (Git & GitHub) :**

- Initialisation et structuration du dépôt sur la branche principale `main`.
- Association du dépôt distant GitHub : `https://github.com/othmaneamaa/autodiagno.git`.
- Sauvegarde et traçabilité de l'ensemble du projet (code source, corpus, configuration, tests).

**2. Conteneurisation (Docker Compose) :**

Un fichier [docker-compose.yml](docker-compose.yml) et un [Dockerfile](Dockerfile) multi-services ont été mis en place pour orchestrer l'infrastructure :

| Service | Image / Build | Port | Rôle |
| :--- | :--- | :--- | :--- |
| `qdrant` | `qdrant/qdrant:latest` | 6333 / 6334 | Base de données vectorielle pour les embeddings |
| `mlflow` | `ghcr.io/mlflow/mlflow:latest` | 5000 | Serveur de suivi des expérimentations du reranker |
| `api` | Build local (Dockerfile) | 8000 | Serveur backend FastAPI & exécution LangGraph |
| `ui` | Build local (Dockerfile) | 8501 | Interface utilisateur Streamlit |

---

### 2.2 Extraction des manuels constructeurs avec PyMuPDF

Le module [src/ingestion/pdf_parser.py](src/ingestion/pdf_parser.py) implémente la classe `PDFManualParser` pour convertir les fichiers PDF en passages exploitables par le RAG :

- **Bibliothèque utilisée :** `PyMuPDF` (`fitz`).
- **Découpage fin :** Extraction page par page avec séparation par paragraphes et filtrage des blocs courts.
- **Enrichissement des métadonnées :** Chaque chunk est balisé avec `document_id`, `version`, `page`, `element_id`, `equipment_family` et `authorized_groups` (RBAC documentaire).
- **Validation unitaire :** Validé par le test unitaire `test_01_pdf_parser_real_extraction` dans [tests/test_components.py](tests/test_components.py) à l'aide d'un PDF technique réel généré dynamiquement ([test_manuel_freinage.pdf](tests/temp_test_data/test_manuel_freinage.pdf)).

---

### 2.3 Indexation vectorielle et recherche hybride (Qdrant, BGE-M3, CLIP & RRF)

**1. Configuration des modèles d'embedding :**

Dans [configs/config.yaml](configs/config.yaml), les modèles de référence ont été configurés :

- Texte : `BAAI/bge-m3` pour la sémantique textuelle fine.
- Multimodal / Image : `openai/clip-vit-base-patch32` pour l'alignement image/texte.
- Vector DB : Collection `car_manuals_multimodal` sur Qdrant (port 6333).

**2. Moteur de recherche multimodal hybride :**

Dans [src/ingestion/vector_indexer.py](src/ingestion/vector_indexer.py), la classe `MultimodalVectorIndexer` assure :

- **Filtrage de sécurité RBAC préliminaire :** Seuls les passages autorisés pour les groupes de l'utilisateur (`user_groups`) sont sélectionnés.
- **Recherche textuelle lexicale (BM25) :** Détection de racines et préfixes en langue française.
- **Scoring visuel :** Comparaison sémantique avec la description visuelle des schémas/voyants.
- **Fusion par Reciprocal Rank Fusion (RRF) :** Combinaison robuste des classements textuels et visuels ($Score = \sum \frac{1}{k + rank}$).
- **Corpus documentaire :** Alimenté par [data/corpus/corpus_documents.json](data/corpus/corpus_documents.json) (manuels Peugeot 208, Citroën C3, Bosch Freinage, procédures haute tension).

---

### 2.4 API FastAPI opérationnelle avec Authentification JWT et RBAC

L'API REST est implémentée dans [src/api/main.py](src/api/main.py) et [src/api/auth_endpoints.py](src/api/auth_endpoints.py) :

**1. Endpoints exposés :**

| Méthode | Route | Rôle requis | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/health` | Public | Vérification de l'état de l'API |
| `POST` | `/api/auth/login` | Public | Connexion utilisateur et génération du token JWT |
| `GET` | `/api/auth/me` | Authentifié | Consultation du profil et des autorisations |
| `POST` | `/api/auth/register` | Admin | Création d'un nouveau compte professionnel |
| `POST` | `/api/chat` | Technicien+ | Exécution du workflow LangGraph complet avec réponse typée Pydantic |
| `POST` | `/api/claims/approve` | Expert Valideur | Validation humaine (Human-in-the-Loop) avec token d'approbation |
| `GET` | `/api/vehicles` | Authentifié | Consultation du parc automobile |
| `GET` | `/api/vehicles/{vin}/history` | Authentifié | Historique des interventions via le serveur MCP |
| `GET` | `/api/benchmark/reranker` | Admin/Expert | Métriques scientifiques du reranker |

**2. Sécurité et contrôle d'accès (RBAC) :**

- **Hachage sécurisé :** Implémenté via PBKDF2-HMAC-SHA256 avec sel aléatoire dans [src/auth/auth_service.py](src/auth/auth_service.py).
- **Session JWT :** Jetons auto-vérifiables signés en HMAC-SHA256 avec date d'expiration (12h).
- **4 rôles métier :** `technicien`, `expert_valideur`, `gestionnaire_flotte`, `admin`.
- **Dépendances FastAPI :** `get_current_user` et `require_admin_role` garantissant la protection des routes sensibles.

**3. Validation par tests unitaires :**

Le fichier [tests/test_api_endpoints.py](tests/test_api_endpoints.py) valide :

- La route `/health`.
- La route `/api/chat` avec conformité du schéma de sortie Pydantic et citations.
- Le blocage immédiat des attaques par injection de prompt (`status: refused`).

---

## 3. ÉTAT DES LIVRABLES ATTENDUS (SEMAINE 3)

| Livrable Attendu | Statut | Détails |
| :--- | :---: | :--- |
| **Repository Git initialisé** | ✅ **100% Réalisé** | Dépôt sur `main`, historique propre, synchronisé sur GitHub |
| **Pipeline d'indexation fonctionnel** | ✅ **100% Réalisé** | Extracteur PyMuPDF + Corpus JSON structuré + Moteur RRF/BM25 |
| **API de base opérationnelle** | ✅ **100% Réalisé** | FastAPI avec documentation interactive `/docs`, JWT et RBAC |

---

## 4. ARCHITECTURE TECHNIQUE MISE EN PLACE

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                          COUCHE CLIENT / UI                                 │
│  Interface Streamlit (port 8501) / Swagger Docs (/docs)                    │
└──────────────────────────────────────┬──────────────────────────────────────┘
                                       │
                                       ▼ HTTP / REST
┌─────────────────────────────────────────────────────────────────────────────┐
│                          COUCHE API (FastAPI - port 8000)                   │
│  - Authentification JWT & Sécurité RBAC (src/auth/auth_service.py)          │
│  - Routes /api/chat, /api/claims/approve, /api/vehicles                     │
└──────────────────────────────────────┬──────────────────────────────────────┘
                                       │
                                       ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                      COUCHE ORCHESTRATION (LangGraph)                       │
│  verify_access → analyze_image → retrieve_sources → rerank → synthesize     │
└──────────────────────────────────────┬──────────────────────────────────────┘
                                       │
        ┌──────────────────────────────┼──────────────────────────────┐
        ▼                              ▼                              ▼
┌───────────────────────┐   ┌──────────────────────────┐   ┌──────────────────┐
│  RAG & Indexation     │   │   SERVEUR MCP            │   │ PRICING SCRAPING │
│  - PyMuPDF Parser     │   │   - Véhicules & VIN      │   │ - Autops.ma      │
│  - Qdrant Vector DB   │   │   - Historique & Devis   │   │ - Cartec.ma      │
│  - RRF + BM25 Search  │   │   - Idempotence & Token  │   │ - Cache 14 clés  │
└───────────────────────┘   └──────────────────────────┘   └──────────────────┘
```

---

## 5. DIFFICULTÉS RENCONTRÉES ET SOLUTIONS APPORTÉES

| Difficulté | Solution appliquée |
| :--- | :--- |
| Disponibilité de l'interpréteur pour PyMuPDF (`fitz`) | Importation sécurisée avec double fallback (`pymupdf` / `fitz`) pour assurer la portabilité entre environnements. |
| Coexistence recherche textuelle et analyse d'image | Mise en place de l'algorithme RRF (Reciprocal Rank Fusion) combinant scores lexicaux BM25 et scores de similarité visuelle. |
| Protection des routes de l'API selon le profil | Utilisation des dépendances d'injection FastAPI (`Depends(get_current_user)`) vérifiant le payload du jeton JWT. |
| Déploiement multi-composants | Rédaction du fichier `docker-compose.yml` orchestrant Qdrant, MLflow, FastAPI et Streamlit. |

---

## 6. PLAN SEMAINE 4 (PERSPECTIVES)

- Connecter l'interface Streamlit directement aux endpoints FastAPI via HTTP client.
- Entraîner et évaluer le Reranker finetuné avec enregistrement des métriques sur MLflow (`evaluate_reranker.py`).
- Optimiser les temps de latence de bout en bout sur le pipeline agentique.
- Finaliser la suite de tests d'intégration complète et préparer la démonstration finale.

---

## 7. CONCLUSION

Tous les livrables attendus pour la **Semaine 3** sont **pleinement atteints** :

1. L'environnement de travail est standardisé grâce à Git et Docker Compose.
2. Le pipeline d'ingestion documentaire avec PyMuPDF est codé et validé unitairement.
3. La recherche hybride RAG avec filtrage de sécurité RBAC est fonctionnelle.
4. L'API FastAPI expose l'ensemble des fonctionnalités du système avec une authentification JWT robuste et un contrôle d'accès à 4 rôles.

L'application dispose désormais d'un socle backend et architectural solide pour aborder les étapes d'optimisation et d'évaluation finale.

---

### Validation

*Fin du compte rendu de la semaine 3 — Phase de réalisation technique.*
