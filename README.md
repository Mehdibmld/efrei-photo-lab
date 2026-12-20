# EFREI Photo Lab — Cloud & DevOps

**Auteur :** Mehdi Benmouloud  
**Établissement :** EFREI Paris  
**Formation :** MSc Data & AI for Business  
**Module :** Cloud & DevOps  
**Année universitaire :** 2026–2027  
**Fournisseur Cloud :** Microsoft Azure  
**Région principale :** Italy North  

---

## 1. Présentation du projet

Dans le cadre du module Cloud & DevOps, j'ai réalisé trois travaux pratiques autour d'une application de traitement d'images déployée sur Microsoft Azure.

En suivant le guide fourni par l'enseignant, j'ai progressivement fait évoluer l'architecture de cette application, depuis un premier déploiement serverless jusqu'à une application conteneurisée intégrant une intelligence artificielle générative et un pipeline de déploiement automatisé.

J'ai choisi de travailler sur Azure afin d'approfondir ma compréhension des services cloud, de la gestion des identités, de la conteneurisation et des pratiques DevOps.

L'application permet notamment de :

- Charger une image au format PNG ou JPEG.
- Stocker l'image originale dans un espace privé.
- Générer une miniature.
- Enregistrer les métadonnées dans une base de données NoSQL.
- Convertir une miniature en niveaux de gris.
- Analyser une image à l'aide d'un modèle d'intelligence artificielle générative.

## 2. Évolution de l'architecture

| Fonctionnalité | Lab 1 | Lab 2 | Lab 3 |
|---|---|---|---|
| Traitement d'images | ✅ | ✅ | ✅ |
| Azure Blob Storage | ✅ | ✅ | ✅ |
| Azure Cosmos DB | ✅ | ✅ | ✅ |
| Azure Functions | ✅ | — | — |
| Docker | — | ✅ | ✅ |
| Azure Container Registry | — | ✅ | ✅ |
| Azure Container Apps | — | ✅ | ✅ |
| Conversion en niveaux de gris | — | ✅ | ✅ |
| Azure OpenAI | — | — | ✅ |
| Infrastructure as Code | — | — | ✅ |
| GitHub Actions et OIDC | — | — | ✅ |
| Tests unitaires | 11 | 11 | 14 |

### Lab 1 — Déploiement serverless

J'ai commencé par déployer une API Python avec Azure Functions. J'ai configuré Azure Blob Storage pour conserver les images et Azure Cosmos DB pour enregistrer leurs métadonnées.

Cette première partie m'a permis de découvrir la gestion des ressources Azure, les identités managées et les permissions d'accès aux données.

[Consulter le rapport du Lab 1](reports/V1/Rapport_Lab_1.md)  
[Consulter les captures du Lab 1](screenshots/V1/)

### Lab 2 — Conteneurisation et gestion des versions

J'ai ensuite conteneurisé l'application avec Docker et publié son image dans Azure Container Registry avant de la déployer sur Azure Container Apps.

J'ai ajouté la possibilité de générer des miniatures en niveaux de gris, vérifié la persistance des données entre les versions et réalisé un retour arrière après le déploiement d'une version intermédiaire V2B.

[Consulter le rapport du Lab 2](reports/V2/Rapport_Lab_2.md)  
[Consulter les captures du Lab 2](screenshots/V2/)

### Lab 3 — Intelligence artificielle et automatisation CI/CD

Pour cette dernière partie, j'ai intégré Azure OpenAI à l'application en utilisant le modèle GPT-4.1-mini afin de générer une description des images chargées.

J'ai également mis en place un pipeline GitHub Actions permettant d'automatiser les tests, la construction de l'image Docker, sa publication et le déploiement de l'infrastructure Azure à partir d'un template ARM.

J'ai réalisé un exercice d'échec volontaire des tests, suivi d'une correction, puis un déploiement automatisé et un rollback Git afin de vérifier la traçabilité du cycle de livraison.

[Consulter le rapport du Lab 3](reports/V3/Rapport_Lab_3.md)  
[Consulter les captures du Lab 3](screenshots/V3/)

---

## 3. Architecture finale

```mermaid
flowchart TD
    A[Utilisateur] -->|HTTPS| B[Azure Container Apps V3]

    B --> C[Azure Blob Storage]
    B --> D[Azure Cosmos DB]
    B --> E[Azure OpenAI - GPT-4.1-mini]

    F[GitHub Repository] --> G[GitHub Actions]
    G --> H[Tests unitaires]
    H --> I[Build Docker]
    I --> J[Azure Container Registry]
    J -->|Image Docker| B

    G -->|Déploiement ARM| B
    G -->|OIDC| K[Identité managée CI/CD]

    B --> L[Identité managée Runtime]
```

J'ai conservé les services de stockage entre les différentes versions de l'application afin de dissocier le cycle de vie des données de celui des ressources de calcul.

Cette approche m'a permis de faire évoluer l'application tout en conservant les données existantes pendant leur durée de rétention.

## 4. Technologies utilisées

| Catégorie | Technologies |
|---|---|
| Langage | Python 3.12 |
| API | FastAPI, Uvicorn |
| Traitement d'images | Pillow |
| Tests | Pytest |
| Cloud | Microsoft Azure |
| Serverless | Azure Functions |
| Conteneurisation | Docker, Docker Buildx |
| Registre | Azure Container Registry |
| Hébergement | Azure Container Apps |
| Stockage | Azure Blob Storage |
| Base de données | Azure Cosmos DB for NoSQL |
| Intelligence artificielle | Azure OpenAI, GPT-4.1-mini |
| Infrastructure as Code | Azure Resource Manager (ARM) |
| CI/CD | GitHub Actions |
| Authentification | Microsoft Entra ID, OIDC |
| Gestion des accès | Azure RBAC, identités managées |
| Versionnement | Git, GitHub |

## 5. Organisation du dépôt

```text
efrei-photo-lab/
├── .github/
│   └── workflows/
│       └── azure.yml
├── app/
│   ├── app.py
│   ├── genai.py
│   ├── imaging.py
│   ├── stores.py
│   ├── index.html
│   ├── Dockerfile.azure
│   ├── samples/
│   └── tests/
├── infra/
│   └── azure-v3.json
├── tools/
│   ├── deploy_azure.py
│   └── smoke.py
├── workspace/
│   ├── Photo_Lab_V1/
│   └── Photo_Lab_V2/
├── screenshots/
│   ├── V1/
│   ├── V2/
│   └── V3/
├── reports/
│   ├── V1/
│   ├── V2/
│   └── V3/
├── .gitignore
└── README.md
```

Les dossiers `workspace/Photo_Lab_V1` et `workspace/Photo_Lab_V2` contiennent les deux premières versions de l'application.

Pour la troisième version, j'ai suivi la structure du guide pédagogique en plaçant les composants `app/`, `infra/`, `tools/` et `.github/` directement à la racine du dépôt afin de respecter les chemins utilisés par GitHub Actions.

Les rapports et les captures d'écran sont organisés séparément pour chaque version.

## 6. Exécution locale des tests

### Prérequis

- Python 3.12
- Git
- Docker pour la construction des images
- Azure CLI pour les opérations cloud

### Cloner le dépôt

```bash
git clone https://github.com/Mehdibmld/efrei-photo-lab.git
cd efrei-photo-lab
```

### Installer les dépendances de la V3

```bash
cd app
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements-dev.txt
```

### Exécuter les tests unitaires

```bash
python -m pytest -q
```

Les tests locaux utilisent un stockage en mémoire et simulent les appels au modèle d'intelligence artificielle.

Ils permettent de vérifier le fonctionnement de l'application indépendamment des ressources Azure. Les tests d'intégration réalisés après le déploiement complètent cette validation.

### Résultats obtenus

| Version | Tests réussis | Résultat |
|---|---:|---|
| V1 | 11/11 | Succès |
| V2 | 11/11 | Succès |
| V3 | 14/14 | Succès |

## 7. Infrastructure et ressources Azure

| Ressource | Nom |
|---|---|
| Groupe de ressources | `photo-mehdi` |
| Compte de stockage | `photomehdilab` |
| Conteneur Blob | `photos` |
| Compte Cosmos DB | `cosmos-photo-mehdi26` |
| Base de données | `photolab` |
| Conteneur Cosmos DB | `photos` |
| Function App V1 | `func-photo-v1-mehdi26` |
| Container Registry | `acrphotomehdi6` |
| Container Apps Environment | `cae-photo-v2-mehdi26` |
| Container App V2 | `ca-photo-v2-mehdi26` |
| Container App V3 | `ca-photo-v3-mehdi26` |
| Azure OpenAI | `aoai-photo-mehdi26` |
| Modèle déployé | `gpt-4.1-mini` |
| Identité Runtime | `id-photo-runtime-mehdi26` |
| Identité CI/CD | `id-photo-ci-mehdi26` |

Ces ressources ont été utilisées dans le cadre d'un environnement pédagogique temporaire avec un abonnement Azure for Students.

## 8. Pipeline CI/CD

Le workflow [azure.yml](.github/workflows/azure.yml) automatise les différentes étapes de livraison de la V3.

1. Récupération du code source.
2. Installation de Python et des dépendances.
3. Exécution des tests unitaires.
4. Authentification auprès d'Azure via OIDC.
5. Construction de l'image Docker.
6. Publication dans Azure Container Registry avec le SHA Git.
7. Déploiement de l'infrastructure avec ARM.
8. Exécution du smoke test.

Les Pull Requests déclenchent les tests unitaires. Le déploiement intervient après validation des tests sur la branche principale.

### Historique des validations

| Étape | Commit | Résultat |
|---|---|---|
| Introduction volontaire d'une erreur | `5edde08` | Échec attendu |
| Correction du test | `04acd67` | Succès |
| Premier déploiement automatisé V3 | `68e50c4` | Succès |
| Modification de l'interface | `05707c9` | Succès |
| Redéploiement V3 | `c9d54fa` | Succès |
| Rollback Git | `3ce0f72` | Succès |

[Consulter les exécutions GitHub Actions](https://github.com/Mehdibmld/efrei-photo-lab/actions)

## 9. Sécurité

Tout au long du projet, j'ai accordé une attention particulière à la gestion des accès et à la protection des données.

J'ai notamment utilisé les mécanismes suivants :

- Stockage privé des images dans Azure Blob Storage.
- Authentification applicative avec un token dédié.
- Gestion des permissions avec Azure RBAC.
- Authentification fédérée entre GitHub Actions et Azure via OIDC.
- Stockage du token applicatif dans GitHub Actions Secrets et Azure Container Apps.
- Séparation des identités de déploiement et d'exécution.
- Durée de rétention des métadonnées Cosmos DB de 24 heures.
- Utilisation exclusive de l'image synthétique fournie pour les tests.

L'identité CI/CD est chargée de publier les images et de déployer l'infrastructure. L'identité Runtime permet à l'application d'accéder aux services nécessaires à son fonctionnement.

Cette séparation constitue l'un des principaux enseignements que je retiens de ce projet.

## 10. Conclusion

À travers ces trois travaux pratiques, j'ai pu suivre l'évolution progressive d'une application cloud, depuis son déploiement initial jusqu'à l'automatisation de son cycle de livraison.

J'ai particulièrement apprécié la dernière partie consacrée à l'intégration de l'intelligence artificielle générative et à la mise en place d'un pipeline CI/CD.

Ce projet m'a permis de mieux comprendre les problématiques liées au déploiement d'applications, à la gestion des identités, à la persistance des données, à la reproductibilité des infrastructures et au retour arrière en cas de problème.

Ces compétences me semblent particulièrement importantes dans le cadre de ma formation en Data & AI et de mon objectif professionnel dans le domaine du Machine Learning Engineering et du MLOps.

---

**Mehdi Benmouloud**  
*MSc Data & AI for Business — EFREI Paris*  
*Cloud & DevOps — 2026–2027*