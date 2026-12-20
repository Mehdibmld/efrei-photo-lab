# Lab 2 — Conteneuriser l’application et vérifier un retour arrière

**Mehdi Benmouloud** · EFREI Paris · MSc Data & AI for Business  
**Module Cloud & DevOps** · Année 2026–2027 · Décembre 2026

J’ai repris [l’application V1](../../workspace/Photo_Lab_V1/) pour déployer [la V2](../../workspace/Photo_Lab_V2/) sur Azure Container Apps. Je voulais conserver les photos déjà enregistrées tout en proposant une miniature en niveaux de gris. J’ai comparé les deux fichiers `app.py` puis relancé les 11 tests avec succès ([capture 01](../../screenshots/V2/01_Code_Tests.png)).

## Construire et publier l’image

J’ai remplacé la version par défaut `v1` par `v2` et activé `FEATURE_GRAYSCALE`. Dans le [Dockerfile Azure](../../workspace/Photo_Lab_V2/Dockerfile.azure), j’ai utilisé la base `python:3.12-slim`. L’installation des dépendances précède la copie du code, ce qui permet à Docker de réutiliser cette couche quand seul le code change. Le processus Uvicorn s’exécute avec l’utilisateur non privilégié `10001` et écoute sur `0.0.0.0:8000`.

Depuis mon Mac ARM64, j’ai ciblé `linux/amd64` avec Docker Buildx. J’ai publié `acrphotomehdi6.azurecr.io/photolab:v2` dans mon registre privé ([capture 02](../../screenshots/V2/02_Container_Registry.png)). L’identité `id-photo-runtime-mehdi26` dispose du rôle `AcrPull` sur le registre, des droits Blob sur les photos ([capture 03](../../screenshots/V2/03_Managed_Identity.png)) et des droits de données Cosmos DB sur le conteneur `photos`. J’ai contrôlé la plateforme et l’empreinte du manifeste dans le registre ([capture 04](../../screenshots/V2/04_Docker_Image.png)).

## Pourquoi ma première révision a échoué

J’ai rencontré une erreur `ActivationFailed`. Les journaux indiquaient des échecs répétés de la sonde de démarrage. Le port d’entrée était déjà réglé sur 8000, mais les trois sondes héritées de l’image de démarrage rapide utilisaient encore le port 80. J’ai aligné `Startup`, `Readiness` et `Liveness` sur 8000. La révision `0000003` est devenue saine et a reçu 100 % du trafic ([capture 05](../../screenshots/V2/05_Container_App_Health.png)).

J’ai vérifié le [point de santé V2](https://ca-photo-v2-mehdi26.thankfulpond-532aef72.italynorth.azurecontainerapps.io/health), puis généré une miniature de 512 × 341 pixels à partir de l’image de 960 × 640 pixels ([capture 06](../../screenshots/V2/06_Grayscale_Upload.png)).

## Persistance et retour arrière

J’ai interrogé la V2 avec l’identifiant `98ba724f-62f5-476f-867d-d84dfc3f1635` créé sur la Function App V1. La réponse HTTP 200 conservait `version: v1` et `grayscale: false`. J’ai ainsi vérifié que les deux applications accédaient aux mêmes données.

![Lecture par la V2 des métadonnées d’une photo créée en V1.](../../screenshots/V2/07_Data_Persistence.png)

*Figure 07 — Lecture par la V2 des métadonnées d’une photo créée en V1.*

J’ai ensuite publié `photolab:v2b` avec le titre « EFREI Photo Lab - V2B » ([capture 08](../../screenshots/V2/08_Deployment_V2B.png)). Pour revenir en arrière, j’ai redéployé `photolab:v2`. La révision `0000005` a reçu 100 % du trafic et j’ai retrouvé le titre initial ([capture 09](../../screenshots/V2/09_Rollback_V2.png)).

J’ai appris à vérifier à la fois l’image déployée et le contenu servi. La réponse de `/health` indiquait `v2` dans les deux cas, puisque j’avais uniquement modifié le titre HTML.

---

[Projet Photo Lab](../../README.md) · [Captures du Lab 2](../../screenshots/V2/)

*Référence pédagogique — EFREI, Photo Lab Student Guide, parcours Azure V2.*

**Mehdi Benmouloud**
