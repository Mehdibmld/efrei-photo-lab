# Lab 3 — Automatiser les déploiements et analyser une image avec Azure OpenAI

**Mehdi Benmouloud** · EFREI Paris · MSc Data & AI for Business  
**Module Cloud & DevOps** · Année 2026–2027 · Décembre 2026

J’ai abordé ce dernier lab avec deux questions. Comment vérifier qu’une nouvelle version fonctionne avant de l’envoyer sur Azure ? Et comment conserver une analyse d’image quand je remplace le conteneur qui l’a produite ?

Pour y répondre, j’ai suivi les exercices de dépôt et de pipeline du guide (pages 21 à 23), puis le parcours Azure (pages 28 à 31). Je me suis appuyé sur le code de référence fourni pour la V3. J’ai configuré les ressources de mon abonnement, relié mon dépôt GitHub à Azure et testé le déploiement jusqu’au retour arrière.

## 1. Ce que j’ai conservé de la V2

J’ai gardé le registre `acrphotomehdi6`, l’environnement `cae-photo-v2-mehdi26`, le stockage des images et la base Cosmos DB. J’ai déployé la V3 dans une application distincte, afin de pouvoir continuer à utiliser la V2 pendant les essais.

| Application | Adresse utilisée pendant le lab |
|---|---|
| V2 | [ca-photo-v2-mehdi26](https://ca-photo-v2-mehdi26.thankfulpond-532aef72.italynorth.azurecontainerapps.io/) |
| V3 | [ca-photo-v3-mehdi26](https://ca-photo-v3-mehdi26.thankfulpond-532aef72.italynorth.azurecontainerapps.io/) |

J’ai placé le code dans [app/](../../app/), le modèle ARM dans [infra/](../../infra/) et les scripts dans [tools/](../../tools/). J’ai conservé uniquement [azure.yml](../../.github/workflows/azure.yml) dans le répertoire des workflows. J’ai ainsi pu utiliser les chemins du guide tout en conservant les deux premières versions dans `workspace/`.

## 2. Séparer le déploiement de l’exécution

J’ai créé la ressource `aoai-photo-mehdi26` en région Italy North. J’y ai déployé `gpt-4.1-mini`, version `2025-04-14`, avec une capacité de 1 en mode GlobalStandard. J’ai vérifié que la ressource et le déploiement du modèle avaient atteint l’état `Succeeded` ([capture 01](../../screenshots/V3/01_AzureOpenAI_Deployment.png)).

J’ai ensuite réparti les accès entre deux identités. Cette distinction m’a servi à comprendre quelle identité vérifier en fonction de l’étape qui échoue.

| Identité | Opérations et périmètre |
|---|---|
| `id-photo-ci-mehdi26` | J’ai attribué `Contributor` sur le groupe `photo-mehdi` pour le déploiement ARM et `AcrPush` sur le registre pour publier les images. |
| `id-photo-runtime-mehdi26` | J’ai réutilisé les droits de lecture du registre et d’accès aux données Blob et Cosmos DB. J’ai ajouté `Cognitive Services OpenAI User` sur la ressource OpenAI pour les appels au modèle. |

J’ai rencontré une différence entre l’exemple du guide et la configuration de mon dépôt. En interrogeant GitHub, j’ai obtenu `use_immutable_subject: true`. J’ai donc conservé les identifiants numériques du propriétaire et du dépôt dans le sujet fédéré associé à l’environnement `lab-azure`.

```text
repo:Mehdibmld@78688328/efrei-photo-lab@1504452457:environment:lab-azure
```

J’ai défini l’émetteur `https://token.actions.githubusercontent.com` et l’audience `api://AzureADTokenExchange` ([capture 02](../../screenshots/V3/02_GitHub_OIDCFederation.png)). J’ai ensuite limité les déploiements de l’environnement GitHub à la branche `main`, puis configuré les 12 variables et le secret applicatif `LAB_ACCESS_TOKEN` ([capture 03](../../screenshots/V3/03_GitHub_Action_Environnement.png)).

Le point qui m’a demandé le plus d’attention est le nom `AZURE_CLIENT_ID`. Dans GitHub Actions, il désigne l’identité CI utilisée par `azure/login`. Dans le conteneur, le modèle ARM utilise l’identifiant client de l’identité d’exécution. J’ai ainsi séparé les droits nécessaires pour livrer l’application de ceux nécessaires pour traiter une photo.

## 3. Faire échouer un test, puis le corriger

J’ai commencé par exécuter les tests locaux sous Python 3.12. Les 14 tests ont réussi. Dans la [PR nº 1](https://github.com/Mehdibmld/efrei-photo-lab/pull/1), sur la branche `test/pipeline-gate`, j’ai volontairement modifié une seule valeur attendue dans [test_app.py](../../app/tests/test_app.py).

Le test crée une image de 1 000 × 500 pixels. En conservant le rapport de deux pour un, la miniature attendue mesure 512 × 256 pixels. J’ai remplacé la largeur attendue par 513, sans changer le traitement de l’image.

| Étape | Commit | Résultat observé |
|---|---|---|
| [Premier passage de la PR](https://github.com/Mehdibmld/efrei-photo-lab/actions/runs/50686199974) | `5edde08` | 1 échec et 13 réussites. Le déploiement a été ignoré ([capture 04](../../screenshots/V3/04_CI_Pipeline_Failed.png)). |
| [Correction de la largeur](https://github.com/Mehdibmld/efrei-photo-lab/actions/runs/50686676437) | `04acd67` | J’ai rétabli 512. Les tests sont passés et le déploiement est resté ignoré sur la PR ([capture 06](../../screenshots/V3/06_Pipeline_Passed.png)). |
| [Fusion dans main](https://github.com/Mehdibmld/efrei-photo-lab/actions/runs/50686971248) | `68e50c4` | Les tests puis le déploiement ont réussi ([capture 07](../../screenshots/V3/07_CICD_Azure_Deployment.png)). |

![Le journal de pytest localise l’écart entre 512 et 513 dans le test de traitement complet.](../../screenshots/V3/05_Error_512=513.png)

*Figure 05 — Le journal de pytest localise l’écart entre 512 et 513 dans le test de traitement complet.*

Le second passage m’a permis de comprendre pourquoi `deploy` restait grisé malgré la réussite des tests. Le workflow exclut les événements `pull_request`. Sur `main`, la dépendance `needs: test` impose la réussite des tests avant le déploiement. J’ai aussi constaté que GitHub autorisait encore la fusion pendant l’échec, car le contrôle de la PR était facultatif. Pour un projet partagé, je rendrais ce contrôle obligatoire avant la fusion.

## 4. Déployer la V3 à partir du dépôt

Après la fusion, GitHub Actions a construit l’image Docker et l’a publiée dans ACR avec le SHA complet du commit comme étiquette. J’ai pu suivre l’origine de la première version déployée grâce à cette référence.

```text
acrphotomehdi6.azurecr.io/photolab:68e50c4d29be372bf5d1c5e605f72d62d383bd6a
```

J’ai examiné le [script de déploiement](../../tools/deploy_azure.py) pour comprendre le passage des paramètres au [modèle ARM](../../infra/azure-v3.json). Le script construit un fichier de paramètres temporaire et lance le déploiement `photolab-v3` dans le groupe de ressources.

| Paramètres ARM | Utilisation dans mon déploiement |
|---|---|
| `appName`, `environmentName` | Créer ou mettre à jour `ca-photo-v3-mehdi26` dans l’environnement de la V2. |
| `registryName`, `imageTag` | Sélectionner l’image publiée pour le commit courant. |
| `identityName` | Associer l’identité managée d’exécution à la Container App. |
| `storageName`, `cosmosName` | Retrouver les services de données déjà utilisés par les deux versions précédentes. |
| `openaiEndpoint`, `openaiDeployment` | Diriger les appels vers `https://aoai-photo-mehdi26.openai.azure.com/` et le déploiement `gpt-4.1-mini`. |
| `labAccessToken` | Fournir le jeton applicatif par un paramètre sécurisé et une référence de secret. |

Le [test de validation après déploiement](../../tools/smoke.py) a réussi en huit secondes. Il vérifie la version et l’activation de GenAI sur `/health`, envoie l’image synthétique, relit la fiche par son identifiant, compare le SHA-256 et contrôle la signature PNG de la miniature. J’ai vérifié séparément le fonctionnement du modèle, car ce test ne déclenche aucun appel d’analyse.

![J’ai retrouvé les deux applications en exécution, le SHA de l’image V3 et les indicateurs de santé sur Azure.](../../screenshots/V3/08_ARM_Deployment_Health.png)

*Figure 08 — J’ai retrouvé les deux applications en exécution, le SHA de l’image V3 et les indicateurs de santé sur Azure.*

## 5. Vérifier ce que le modèle voit et ce que Cosmos DB conserve

J’ai chargé `test_picture.png` en laissant la conversion en niveaux de gris décochée. Ce choix m’a donné un moyen simple d’évaluer la réponse du modèle. Je pouvais vérifier les couleurs des trois formes et leur position relative. L’application a produit une miniature de 512 × 341 pixels à partir de l’original de 960 × 640 pixels.

J’ai ensuite cliqué sur « Analyse with GenAI ». Le module [genai.py](../../app/genai.py) obtient un jeton avec `DefaultAzureCredential` et transmet les octets PNG encodés en base64 à l’API Responses. J’ai obtenu une description qui identifie le carré bleu, le triangle rouge et le cercle orange sur un fond bleu clair. Le modèle a également relevé que le triangle passe devant les deux autres formes ([capture 09](../../screenshots/V3/09_GenAI_Image_Analyse.png)).

J’ai utilisé le même identifiant dans l’application et dans l’explorateur de données Cosmos DB, sous `photolab → photos → Items`.

| Champ | Valeur relevée |
|---|---|
| `id` | `cdffe136-2bb4-4018-874e-7ea8b7b0ee07` |
| `version` et `status` | `v3` et `ready` |
| `grayscale` | `false` |
| `analysis_model` | `gpt-4.1-mini` |
| `ttl` | 86 400 secondes |

J’ai conservé le texte exact du champ `analysis` pour pouvoir le comparer à l’image.

> The image shows a blue square, a red triangle, and an orange circle arranged on a light blue background. The triangle is positioned in front of both the square and circle. The exact context or purpose of the shapes is unclear.

![Document Cosmos DB associé à la photo analysée et résultat enregistré.](../../screenshots/V3/10_CosmosDB_GenAI_Persistence.png)

*Figure 10 — Document Cosmos DB associé à la photo analysée et résultat enregistré.*

Pour comprendre la réutilisation du résultat, j’ai examiné le test `test_genai_result_is_persisted_and_cached`. Il vérifie que l’envoi seul ne sollicite pas le modèle, puis que deux demandes d’analyse de la même photo entraînent un seul appel au fournisseur simulé. Le test de panne vérifie aussi qu’après une erreur 502 de l’analyse, la miniature reste accessible avec un statut 200. J’ai ainsi distingué la validation locale du cache et l’enregistrement d’une véritable réponse Azure.

## 6. Modifier l’interface et revenir à la version précédente

Sur la branche `feature/v3-ui-update`, j’ai remplacé le titre « EFREI Photo Lab » par « EFREI Photo Lab - V3 GenAI ». Cette modification visible me permettait de reconnaître la version servie alors que `/health` continuait à indiquer `v3`.

J’ai ouvert la [PR nº 2](https://github.com/Mehdibmld/efrei-photo-lab/pull/2). Après la réussite des tests, j’ai fusionné le commit de modification `05707c9` dans `main`. Le [déploiement du commit de fusion c9d54fa](https://github.com/Mehdibmld/efrei-photo-lab/actions/runs/50688942959) a publié la nouvelle interface ([capture 11](../../screenshots/V3/11_V3_UI_Update.png)).

J’ai ensuite exécuté `git revert -m 1 --no-edit c9d54fa`. J’ai choisi le premier parent du commit de fusion pour rétablir le contenu antérieur de `main`. Git a créé le commit `3ce0f72`, ce qui m’a permis de conserver dans l’historique la modification et son annulation. Le [workflow de retour arrière](https://github.com/Mehdibmld/efrei-photo-lab/actions/runs/50689891936) a réussi en 2 min 14 s ([capture 12](../../screenshots/V3/12_Git_Rollback_V3.png)).

J’ai relevé la référence complète de l’image issue du retour arrière et son empreinte dans ACR.

```text
acrphotomehdi6.azurecr.io/photolab:3ce0f7246629a8a0e128a373169ff2a5ed31034d
sha256:e3f5d99ac985afbb60483076dcb0815ca43dd9fe418ede70ef7b83dcc63e7f5f
```

![Empreinte de l’image et opérations du déploiement ARM en mode incrémental.](../../screenshots/V3/13_ACR_Digest_ARM_Deployment.png)

*Figure 13 — Empreinte de l’image et opérations du déploiement ARM en mode incrémental.*

Dans la liste des opérations ARM, j’ai observé une opération `Create` sur la Container App V3 et des opérations `Read` sur le stockage, Cosmos DB, le registre et l’identité. Le même déploiement `photolab-v3` a abouti en mode incrémental. J’ai donc pu revenir à l’ancien titre sans recréer les services de données.

## 7. Bilan personnel

La différence entre mes deux retours arrière est le point que je retiens le plus. En V2, j’ai choisi une image antérieure dans Azure. En V3, j’ai annulé une modification dans Git, puis laissé le pipeline tester, reconstruire et publier une image portant un nouveau SHA. Je peux retrouver le changement, sa justification et le résultat du déploiement depuis le dépôt.

J’ai aussi appris à distinguer trois vérifications. Les tests locaux contrôlent le comportement du code, le test après déploiement vérifie les accès aux services réels, et l’analyse manuelle confirme que le modèle peut traiter l’image. Pour ce projet, les trois ont été utiles pour établir ce qui fonctionnait à chaque étape.

---

[Projet Photo Lab](../../README.md) · [Captures du Lab 3](../../screenshots/V3/)

*Référence pédagogique — EFREI, Photo Lab Student Guide, parcours Azure V3.*

**Mehdi Benmouloud**
