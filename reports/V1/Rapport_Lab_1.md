# Lab 1 — Déployer une application photo avec Azure Functions

**Mehdi Benmouloud** · EFREI Paris · MSc Data & AI for Business  
**Module Cloud & DevOps** · Année 2026–2027 · Décembre 2026

J’ai voulu suivre le parcours d’une image depuis son envoi jusqu’à sa lecture dans Azure. J’ai utilisé le fichier synthétique fourni dans le guide et j’ai commencé par exécuter les tests du [code V1](../../workspace/Photo_Lab_V1/). Les 11 tests ont réussi ([capture 01](../../screenshots/V1/01_Unit_Tests.png)).

## Du fichier aux métadonnées

Dans le groupe de ressources `photo-mehdi`, en région Italy North, j’ai créé le conteneur privé `photos` du compte `photomehdilab` ([capture 02](../../screenshots/V1/02_Blob_Container.png)). J’ai séparé l’original et la miniature avec les préfixes `originals/` et `processed/`. J’ai conservé le même identifiant dans les deux noms de fichiers et dans le document Cosmos DB.

Dans le compte `cosmos-photo-mehdi26`, j’ai configuré la base `photolab`, le conteneur `photos` et la clé de partition `/id` ([capture 03](../../screenshots/V1/03_CosmosDB_Database.png)). J’ai réglé la durée de vie des métadonnées à 86 400 secondes, soit 24 heures ([capture 04](../../screenshots/V1/04_CosmosDB_TTL.png)). Ce délai concerne les documents Cosmos DB. Les fichiers stockés dans Blob Storage ont leur propre cycle de vie.

## Déploiement et contrôle des accès

J’ai accordé à l’identité managée de la fonction le rôle de contributeur aux données Blob pour les photos ([capture 05](../../screenshots/V1/05_Blob_Data_Contributor.png)) et le rôle de contributeur aux données Cosmos DB sur `/dbs/photolab/colls/photos` ([capture 06](../../screenshots/V1/06_CosmosDB_Data_Contributor.png)). J’ai ensuite déployé mon archive ZIP sur `func-photo-v1-mehdi26` ([capture 07](../../screenshots/V1/07_Function_Deployment.png)).

J’ai interrogé `/health` sur l’URL publique de la fonction ([capture 08](../../screenshots/V1/08_Health_Check.png)). J’ai obtenu `alive`, `v1`, `azure` et `grayscale_enabled: false`. Pour retrouver le nom d’hôte attribué par Azure, j’ai utilisé la propriété `defaultHostName` de la Function App.

J’ai aussi testé un envoi avec un jeton invalide. L’API a refusé la requête avec le message `Missing or invalid X-Lab-Token.` Après avoir fourni le jeton du lab, j’ai pu récupérer la miniature en couleur.

![Envoi de l’image de test et métadonnées retournées par la V1.](../../screenshots/V1/09_Photo_Upload.png)

*Figure 09 — Envoi de l’image de test et métadonnées retournées par la V1.*

## Ce que j’ai retenu

J’ai compris pourquoi la page de santé pouvait répondre alors que l’envoi échouait. Le jeton contrôle l’accès de l’utilisateur à l’API. L’identité managée permet ensuite à la fonction de lire et d’écrire dans Azure. J’ai testé ces deux niveaux séparément.

Pour vérifier la continuité avec le Lab 2, j’ai créé en V1 la photo `98ba724f-62f5-476f-867d-d84dfc3f1635`. J’ai ensuite [relu sa fiche depuis la V2](../../screenshots/V2/07_Data_Persistence.png).

---

[Projet Photo Lab](../../README.md) · [Captures du Lab 1](../../screenshots/V1/)

*Référence pédagogique — EFREI, Photo Lab Student Guide, parcours Azure V1.*

**Mehdi Benmouloud**
