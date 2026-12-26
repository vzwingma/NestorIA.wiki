**Cette page fait foi** pour la mise en place du hub sur le Raspberry Pi (validée par VinZ & Caro le 19/12/2026). Au quotidien : [Exploitation](Exploitation). Les règles que la CI et les agents doivent respecter restent dans le dépôt : [docs/exploitation/deploiement.md](https://github.com/vzwingma/NestorIA/blob/main/docs/exploitation/deploiement.md).

La CI publie sur Docker Hub une image **signée** ; Portainer (portail sur le NAS, agent sur le Pi) déploie la pile [`deploy/pi/docker-compose.yml`](https://github.com/vzwingma/NestorIA/blob/main/deploy/pi/docker-compose.yml), lue depuis la branche **`deploy`**. Aucun script d'installation : le Pi ne reçoit que des images que la CI a construites, testées et signées (INV-7).

```mermaid
flowchart LR
  A[commit sur main] --> B[CI : tests, contrat,<br/>pile e2e sans internet]
  B --> C[image du hub arm64<br/>sur Docker Hub, signée cosign]
  C --> D[branche deploy :<br/>main + empreinte @sha256]
  D --> E[Portainer détecte le commit<br/>et redéploie sur le Pi]
```

Une modification sur `main` (y compris un YAML de `config/`) arrive sur le Pi en environ 5 minutes. Une fusion qui ne change ni l'image du hub, ni la pile, ni le workflow (documentation, tests, planification) ne publie rien : le hub ne redémarre pas. Pour publier quand même, par exemple pour reprendre une image de base plus récente : GitHub → Actions → Hub → *Run workflow* sur `main`, cocher « Publier même si rien n'a changé… ».

# Images

| Image | Contenu | Étiquettes |
|---|---|---|
| `vzwingmann/nestor-ia-hub` | binaire du hub, distroless, utilisateur non root, sans shell, ARM64 seulement (Raspberry Pi) ; `/config` (la maison) seulement, aucune donnée de test | `0.1.0-<date>-<commit>`, `latest` |
| `nestor-ia-sim` | construit par la CI pour la pile de tests, plus publié depuis le 22/12/2026 ; simulateurs : Zigbee2MQTT (équipements `sim_`), deCONZ, Freebox, box Tydom, AWS IoT Core et NAS ; `/config-tests` | aucune |
| `eclipse-mosquitto` | broker MQTT officiel (pile de tests seulement jusqu'à E04) | version et empreinte épinglées |

Construction : [`composants/hub/Dockerfile`](https://github.com/vzwingma/NestorIA/blob/main/composants/hub/Dockerfile) (cibles `hub` et `sim`, contexte = racine du dépôt, code Go, `config/` et `tests/config/`). La CI ne publie que depuis `main`, après les tests et les parcours ; l'image du hub est signée par cosign avec l'identité du workflow (signature sans clé, stockée à côté de l'image sur Docker Hub) puis vérifiée avant que son empreinte soit écrite dans la pile.

# La pile du Pi

- Un seul service jusqu'à la bascule Zigbee2MQTT (E04) : `hub` (conteneur `nestor-ia-hub`), décision du 19/12/2026 (AD-8). Mosquitto et le simulateur restent dans la pile de tests ; Mosquitto reviendra sur le Pi avec Zigbee2MQTT.
- Le hub pilote les équipements réels par deCONZ, déjà installé sur le Pi dans son propre conteneur (hors de cette pile) : API REST `NESTOR_IA_DECONZ_URL` (obligatoire, fixée à `http://192.168.1.83:9102` dans la pile), flux d'événements sur le `websocketport` annoncé par deCONZ (9143), clé `NESTOR_IA_DECONZ_CLE`. Le hub ne fait que lire et commander l'état des lumières et prises : ni configuration, ni appairage, ni groupe deCONZ (E01-REQ-38). Sans clé, le hub refuse de démarrer.
- Seul le hub publie le port 8080 sur le réseau de la maison (INV-2).
- `config/` du dépôt (la maison) est copiée dans les images par la CI (Portainer Community ne monte pas de chemin du dépôt ; décision du 19/12/2026) : les YAML du dépôt restent la source de vérité et sont signés avec le code. Modifier un YAML sur `main` produit une nouvelle image, déployée comme une version du hub (environ 5 minutes).
- `tests/config/` (la maison simulée) n'est pas dans l'image publiée : elle est dans l'image de test `nestor-ia-hub-tests` (cible `hub-tests` du Dockerfile, en `/config-tests`), construite par la CI pour la pile de tests et jamais publiée (AD-7).
- Volume `nestor-ia-donnees` : clé des jetons (créée au premier démarrage), journal, jeton Freebox chiffré (`freebox.jeton`), accès Tydom chiffré (`tydom.acces`), clé de la liaison AWS (`distant.cle`) et états (`etats.json`).
- Recréer ce volume efface tout cela : restaurez la sauvegarde ([Exploitation](Exploitation#sauvegarde-sur-le-nas)), ou réautorisez la Freebox (`freebox autoriser`) et la box Tydom (`tydom autoriser`). Dans les deux cas, réémettez les jetons d'appareil et refaites le certificat de l'accès distant (étape 6, « Carte SD ou clé perdue ») : ces deux clés ne sont pas dans la sauvegarde.
- Conteneurs en lecture seule, sans capacité Linux, sans élévation de privilèges.
- Branche `deploy` : écrite uniquement par la CI (merge de `main` puis empreintes, jamais de push forcé). `main` reste protégée par le check Sonar et garde les images en `latest`. Si `main` a reçu du code plus récent pendant une publication, celle-ci s'abstient : la suivante écrira les images plus récentes.
- Retour arrière : revert du changement fautif sur `main` (par PR) ; la publication qui suit reconstruit, signe et écrit les images sur `deploy`, que Portainer redéploie. La branche `deploy` n'est jamais modifiée à la main.

# Mise en place (une seule fois)

## 1. Docker Hub et GitHub

1. Docker Hub → Account settings → Personal access tokens : créer un jeton « nestor-ia-ci », droits *Read & Write*, limité si possible au dépôt `nestor-ia-hub`.
2. GitHub → dépôt → Settings → Secrets and variables → Actions : créer `DOCKERHUB_UTILISATEUR` (nom du compte Docker Hub) et `DOCKERHUB_JETON` (le jeton).
3. Clé de déploiement, seule identité autorisée à écrire sur `deploy` (sur un dépôt personnel, GitHub ne propose pas l'application GitHub Actions dans la liste de contournement) :
   - sur un poste : `ssh-keygen -t ed25519 -N "" -C nestor-ia-deploy -f nestor-ia-deploy` ;
   - Settings → Deploy keys → *Add deploy key* : titre « nestor-ia-ci », contenu de `nestor-ia-deploy.pub`, **Allow write access** coché ;
   - Settings → Secrets and variables → Actions → *New repository secret* `DEPLOY_CLE_SSH` : contenu de `nestor-ia-deploy` (clé privée) ; supprimer ensuite les deux fichiers du poste.
4. Protéger la branche `deploy` : Settings → Rules → Rulesets → *New branch ruleset* « deploy », *Enforcement* actif, cible `deploy`, règles *Restrict creations*, *Restrict updates*, *Restrict deletions* et *Block force pushes*, et dans *Bypass list* uniquement **Deploy keys** (*Always allow*). Seule la publication de la CI, qui détient la clé, peut alors modifier la pile déployée ; un retour arrière passe par un revert sur `main` puis une publication.

## 2. Portainer

Portail (NAS) → environnement du Pi (agent) → Stacks → Add stack → **Repository** :

| Champ | Valeur |
|---|---|
| Name | `nestor-ia` |
| Repository URL | `https://github.com/vzwingma/NestorIA` |
| Repository reference | `refs/heads/deploy` |
| Compose path | `deploy/pi/docker-compose.yml` |
| GitOps updates | activé, *Polling* (5 min) ou *Webhook*. Pile déjà créée : *Stacks* → `nestor-ia` → *Edit stack settings* (ou *Redeploy from git repository*), puis *Save settings* |
| Environment variables | `NESTOR_IA_DECONZ_CLE=<clé deCONZ du hub>` (obligatoire, étape 3) ; `NESTOR_IA_DECONZ_URL` et `NESTOR_IA_HUB_ID=hub-maison` (facultatifs) ; `NESTOR_IA_CHIFFREMENT_CLE` et `NESTOR_IA_TELEPHONES` pour la présence (étape 4) ; `NESTOR_IA_FREEBOX_URL` (facultatif, `https://mafreebox.freebox.fr`) ; `NESTOR_IA_POS_LONG_LAT` pour l'heure de la Soirée (`longitude,latitude` au dixième de degré, ex. `2.3,48.9`) ; `NESTOR_IA_TYDOM_HOTE` pour les volets et le chauffage (étape 8) ; `NESTOR_IA_DISTANT_URL` et `NESTOR_IA_DISTANT_CERTIFICAT` pour l'accès distant (étape 6) ; `NESTOR_IA_SAUVEGARDE_*` pour la sauvegarde (étape 7) ; `NESTOR_IA_DISTANT_TECHNIQUE` (facultatif, `oui` par défaut) pour les vues techniques à distance |

La pile ne monte aucun chemin du dépôt : Portainer Community suffit.

## 3. Clé API deCONZ du hub (étape humaine)

Le hub a sa propre clé deCONZ, distincte de celle de Domoticz, pour être révoqué seul (ADR-0006).

1. Phoscon (`http://192.168.1.83:9102`) → *Settings* → *Gateway* → *Advanced* → **Authenticate app** : la passerelle accepte une nouvelle application pendant 60 s.
2. Pendant ces 60 s, depuis le PC :

   ```bash
   curl -s -X POST http://192.168.1.83:9102/api -d '{"devicetype":"nestor-ia-hub"}'
   # [{"success":{"username":"<clé>"}}]
   ```

3. Déclarer la clé dans Portainer (sans elle, le hub refuse de démarrer) :
   1. Portail Portainer (NAS) → environnement du Pi → *Stacks* → `nestor-ia`.
   2. Section *Environment variables* → *Add an environment variable* : nom `NESTOR_IA_DECONZ_CLE`, valeur `<clé>`.
   3. *Update the stack* (pile Git : *Pull and redeploy*).
   4. Contrôle après déploiement : `docker exec nestor-ia-hub /nestor-ia-hub version` répond, et `docker logs nestor-ia-hub` montre « connecté au flux deCONZ » sans « clé API deCONZ absente ».

   Ne collez la clé ni dans un fichier versionné, ni dans une conversation ; le hub la remplace par `***` dans ses journaux et ses erreurs. Pour la changer : même écran, nouvelle valeur, *Update the stack*. Pour la révoquer : Phoscon → *Gateway* → *Advanced* → liste des applications → supprimer `nestor-ia-hub`.
4. Relevé pour caler le faux deCONZ (AD-9) : depuis le PC, `curl -s http://192.168.1.83:9102/api/<clé>/lights > lights.json` et `curl -s http://192.168.1.83:9102/api/<clé>/sensors > sensors.json`. Comparez-les aux données fixes de [`internal/deconz/faux/donnees.go`](https://github.com/vzwingma/NestorIA/blob/main/composants/hub/internal/deconz/faux/donnees.go) (types, champs `state` et `config`, format de `lastupdated`) et vérifiez qu'un capteur climat expose bien des ressources `-0402`, `-0405` (et `-0403`) de même MAC et endpoint ; corrigez le faux par PR si besoin. Ne versionnez pas ces relevés tels quels : retirez-en la clé si elle y figure.

## 4. Freebox : présence et alertes (étape humaine)

Le hub ne fait que lire la Freebox. Sans ces réglages il démarre quand même : seule la présence manque.

1. Clé de chiffrement du jeton, à produire une fois : sur le Pi, `docker exec nestor-ia-hub /nestor-ia-hub chiffrement generer`. Copiez la valeur dans Portainer (*Stacks* → `nestor-ia` → *Environment variables*) sous `NESTOR_IA_CHIFFREMENT_CLE`, puis *Update the stack*. Ni dans un fichier versionné, ni dans une conversation.
2. Autorisation : `docker exec nestor-ia-hub /nestor-ia-hub freebox autoriser`, puis validez la demande « NestorIA » sur l'écran de la Freebox. Ensuite, dans Freebox OS (*Paramètres* → *Gestion des accès* → *Applications*), retirez toutes les permissions de NestorIA. Le hub prend l'autorisation en compte sans redémarrer.
3. Téléphones : `docker exec nestor-ia-hub /nestor-ia-hub freebox appareils` liste les appareils Wi-Fi et leur adresse. Déclarez celles des téléphones des adultes dans `NESTOR_IA_TELEPHONES` (séparées par des virgules), puis *Update the stack*. Désactivez l'adresse Wi-Fi aléatoire « changeante » pour le réseau de la maison sur chaque téléphone.
4. Le Player suivi est déclaré dans `config/mesures.yaml` (`nomFreebox` = son nom dans Freebox OS).

Recette : Wi-Fi du téléphone coupé puis rétabli (Absents en moins de 30 s, puis Présents) ; départ réel à pied ; deux nuits sans « Absents » ; câble internet débranché (une seule alerte `internet_coupe`, puis résolue) ; redémarrage du hub en « Absents » (état conservé, aucune commande).

Position (`NESTOR_IA_POS_LONG_LAT`) : à saisir avec les variables de l'étape 2, puis *Update the stack*. Arrondissez au dixième de degré ; la valeur reste dans Portainer et le hub ne l'affiche ni dans l'API ni dans ses logs. Sans elle, le hub prend le centre de la France (avertissement dans les logs) et la Soirée peut se décaler d'une demi-heure environ. Une valeur illisible ou hors métropole fait refuser le démarrage.

## 5. Vérifier

```bash
docker ps --filter name=nestor-ia                              # nestor-ia-hub seul
docker logs nestor-ia-hub | head                               # « hub démarré », « connecté au flux deCONZ »
curl -s -o /dev/null -w '%{http_code}\n' http://<ip-du-pi>:8080/api/v1/equipements   # 401 sans jeton
```

Avec un jeton (voir [Exploitation](Exploitation#émettre-un-jeton-dappareil)) : `GET /api/v1/equipements` liste les 22 équipements : les 17 Zigbee, puis les 4 volets et le thermostat, `injoignable` tant que l'étape 8 n'est pas faite. Une lumière coupée à son interrupteur mural est aussi `injoignable`, c'est normal. `GET /api/v1/equipements/hors-inventaire` liste les équipements vus par deCONZ ou la box Tydom mais non déclarés.

Vérifier la signature d'une image (sur un poste avec cosign) :

```bash
cosign verify docker.io/vzwingmann/nestor-ia-hub@sha256:<empreinte> \
  --certificate-identity https://github.com/vzwingma/NestorIA/.github/workflows/hub.yml@refs/heads/main \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

## 6. Accès distant par AWS (étape humaine, une fois)

Pour commander une lumière de l'extérieur sans ouvrir de port sur la box. Tant que ces étapes ne sont pas faites, la CI saute AWS et le hub fonctionne comme avant. Tout se passe dans la région `eu-west-3` (Paris).

1. Compte AWS :
   - Facultatif, compte dédié (le compte sert déjà à d'autres projets) : depuis le compte principal, AWS Organizations → *Add an AWS account* → *Create an AWS account*, nom `nestor-ia`, avec une adresse courriel jamais utilisée par un compte AWS. Puis, connecté en utilisateur IAM ou Identity Center du compte principal (pas en racine), *Switch role* vers le nouveau compte avec le rôle `OrganizationAccountAccessRole`. Les étapes 2 et 6 se font alors dans ce compte, avec la région `eu-west-3`.
   - Compte racine AWS : activer la double authentification.
2. CloudFormation → *Create stack* : pile `nestor-ia-amorce`, avec le modèle [`deploy/aws/amorce.yaml`](https://github.com/vzwingma/NestorIA/blob/main/deploy/aws/amorce.yaml).
   - Paramètre `CreerFournisseur` : `non` si IAM → *Identity providers* liste déjà `token.actions.githubusercontent.com`, sinon `oui`. Dans un compte dédié neuf : `CreerFournisseur` = `oui`.
   - Cocher l'autorisation de créer des rôles IAM.
   - Noter la sortie `RoleDeDeploiement`.
3. Demande de certificat du hub, sur le Pi (`NESTOR_IA_CHIFFREMENT_CLE` doit être réglée, étape 4 « Freebox ») :

   ```bash
   docker exec nestor-ia-hub /nestor-ia-hub distant preparer
   ```

   Copier toute la demande affichée, lignes `BEGIN` et `END` comprises. Elle n'est pas secrète.
4. GitHub → dépôt → Settings → Environments → créer `aws`, limité à la branche `main` :
   - secrets : `AWS_ROLE_DEPLOIEMENT` (la sortie `RoleDeDeploiement`) et `NESTOR_IA_COURRIEL_ALERTES` (adresse qui reçoit l'alerte de coût) ;
   - variable : `NESTOR_IA_DISTANT_DEMANDE` (la demande de certificat).
5. GitHub → Actions → Hub → *Run workflow* sur `main`, en cochant « forcer » (« Publier et déployer AWS même si rien n'a changé »). Si le premier essai échoue, supprimer dans CloudFormation la pile `nestor-ia-distant` restée en `ROLLBACK_COMPLETE` avant de relancer.
6. Console AWS :
   - CloudFormation → pile `nestor-ia-distant` → *Outputs* : noter `AdresseApi`, `AdresseHub`, `PageDeConnexion`, `Client`, `Comptes` et `Certificat`.
   - IoT Core → *Security* → *Certificates* : télécharger le certificat dont l'identifiant est `Certificat`, puis l'écrire en base64 sur une seule ligne (`base64 -w0 <fichier>`).
   - Cognito → groupe d'utilisateurs `nestor-ia` : créer son compte et l'ajouter au groupe `administrateurs`. La première connexion demande un nouveau mot de passe et un code d'authentification.
   - Billing → *Cost allocation tags* : activer `projet` (visible après un jour au plus). Avec un compte dédié, cela se fait dans le **compte principal**, seul autorisé à activer les étiquettes ; sans cela, le budget reste à 0 et n'alerte jamais.
7. Portainer → *Stacks* → `nestor-ia` → *Environment variables* : `NESTOR_IA_DISTANT_URL` (valeur de `AdresseHub`) et `NESTOR_IA_DISTANT_CERTIFICAT` (le certificat en base64), puis *Update the stack*.

Vérifier : `docker logs nestor-ia-hub` montre « accès distant : liaison ouverte », et `GET /api/v1/mesures-techniques` donne `acces_distant` à `normale`. Recette : la collection [`tests/bruno-distant`](https://github.com/vzwingma/NestorIA/tree/main/tests/bruno-distant), lancée depuis le réseau mobile.

Demander un jeton dans Bruno (aucune requête `.bru` pour cela, c'est un réglage de la collection) :

1. Remplir l'environnement `aws` avec les sorties de la pile : `apiUrl` (`AdresseApi`), `pageDeConnexion` (`PageDeConnexion`), `clientId` (`Client`), et `lumiere` (identifiant d'une lumière de `config/equipements.yaml`). Bruno les enregistre dans `environments/aws.bru` et complète `collection.bru` : ne pas commiter ces deux fichiers, le dépôt est public.
2. Désactiver l'option OAuth2 *System Browser* de Bruno (section *Callback URL* de l'onglet *Auth*, ou préférences). Activée, elle remplace l'adresse de retour et Cognito répond `redirect_mismatch` ; si l'erreur persiste ensuite, *Clear Cache*.
3. Collection → onglet *Auth* → *Get Access Token*, environnement `aws` sélectionné, puis se connecter dans la fenêtre de Bruno. La première fois : mot de passe temporaire reçu par courriel, nouveau mot de passe, puis application d'authentification.

La page de connexion ouverte directement dans un navigateur affiche « An error was encountered with the requested page » : c'est normal, il lui manque les paramètres de l'application.

### Application et site web hors de la maison (étape humaine, une fois)

1. CloudFormation → `nestor-ia-distant` → *Outputs* → copier `AdresseWeb` : c'est l'adresse du site, à installer sur la tablette ou le PC depuis le menu de Chrome.
2. GitHub → *Settings* → *Secrets and variables* → *Actions* → *Variables* : `NESTOR_IA_WEB_URL` = cette adresse.
3. *Actions* → **Application** → *Run workflow* sur `main`, puis installer le nouvel APK.

Vérifier, Wi-Fi coupé : ouvrir le site ou l'application, se connecter avec Google, commander une lumière.

Quand `deploy/aws/amorce.yaml` change (nouveaux droits pour la CI) : mettre à jour la pile `Nestor-IA-deploy-stack` **avant** la fusion, et elle seule (jamais `nestor-ia-distant`, déployée par la CI).

Couper l'accès : vider `NESTOR_IA_DISTANT_URL` dans Portainer, puis *Update the stack*.

Fermer seulement les vues techniques à distance (carte Zigbee, configuration du hub et journal) : ajouter `NESTOR_IA_DISTANT_TECHNIQUE=non`, puis *Update the stack*. Les rouvrir : remettre `oui` ou retirer la variable. À la maison, elles restent ouvertes.

Carte SD ou clé perdue : désactiver le certificat dans IoT Core, puis refaire les étapes 3, 4 (variable), 5, 6 (certificat) et 7.

### Connexion Google (étape humaine, une fois)

Elle ne concerne que l'accès à distance : à la maison, rien ne change. Une fois réglée, Google est la seule connexion à distance.

Avant : les deux comptes Google ont la validation en deux étapes.

1. [Console Google](https://console.cloud.google.com/) : créer un projet `nestor-ia`, puis dans « Google Auth Platform » une application externe et un client « Application Web ». Adresse de retour : `<PageDeConnexion>/oauth2/idpresponse`. Le secret ne s'affiche qu'une fois ; ne le mettre ni dans un fichier versionné ni dans une conversation. `<PageDeConnexion>` est la sortie du même nom de la pile `nestor-ia-distant` (CloudFormation → *Outputs*), par exemple `https://nestor-ia-<numéro du compte AWS>.auth.eu-west-3.amazoncognito.com`. Coller l'adresse de retour complète, avec `/oauth2/idpresponse`, dans « URI de redirection autorisés » et laisser « Origines JavaScript autorisées » vide. Si Google demande un domaine autorisé dans *Branding* : `amazoncognito.com`.
2. AWS → CloudFormation : mettre à jour la pile d'amorçage créée plus haut (`Nestor-IA-deploy-stack` dans le compte actuel) avec le `deploy/aws/amorce.yaml` de `main`. **À faire avant l'étape 3.**
3. GitHub → dépôt → Settings → Environments → `aws`. Deux endroits différents :
   - encadré **Environment variables** → *Add variable* : `NESTOR_IA_GOOGLE_CLIENT` = l'ID client (finit par `.apps.googleusercontent.com`). Ce n'est **pas** un secret : créé comme secret, il est ignoré.
   - encadré **Environment secrets** → *Add secret* : `NESTOR_IA_GOOGLE_SECRET` = le code secret du client.

   Puis Actions → Hub → *Run workflow* sur `main`, en cochant « forcer ». **Vérifier avant de continuer** : CloudFormation → `nestor-ia-distant` → *Outputs* → `Google` doit dire `actif`. S'il dit `inactif`, l'une des deux valeurs manque ; le déploiement réussit quand même, et la connexion reste celle par mot de passe.

**Second compte : en attente.** VinZ & Caro (23/12/2026) l'enrôleront avec le QR code et la connexion Google (story 5.4). Une fois l'étape 3 faite, Google est la seule connexion à distance : tant que le premier compte n'est pas rattaché (étapes 5 et 6), personne ne peut se connecter à distance.

4. AWS → Cognito → annuaire `nestor-ia` : créer le second compte **sans invitation** et l'ajouter au groupe `administrateurs`.
5. Chacun essaie Google une fois (voir « Se connecter » ci-dessous) : le refus est attendu. Lire son identifiant Google dans CloudWatch → *Log groups* → `/aws/lambda/nestor-ia-portier` (champ `identifiant`, gardé 30 jours).
6. Rattacher le compte, dans CloudShell en région Paris. Lire d'abord les valeurs (avec plusieurs comptes dans l'annuaire, remplacer `SUB` par le *User name* de la bonne personne ; l'identifiant Google lu est celui du dernier refus) :

   ```bash
   export AWS_REGION=eu-west-3
   POOL=$(aws cloudformation describe-stacks --stack-name nestor-ia-distant --query "Stacks[0].Outputs[?OutputKey=='Comptes'].OutputValue" --output text)
   aws cognito-idp list-users --user-pool-id $POOL --query "Users[].[Username,Attributes[?Name=='email']|[0].Value]" --output text
   SUB=$(aws cognito-idp list-users --user-pool-id $POOL --query "Users[0].Username" --output text)
   GID=$(aws logs filter-log-events --log-group-name /aws/lambda/nestor-ia-portier --query "events[].message" --output text | grep -o '"identifiant":"[0-9]*"' | tail -1 | cut -d'"' -f4)
   echo "compte=$SUB google=$GID"
   ```

   Vérifier que `compte=` est le bon et que `google=` est un nombre, puis :

   ```bash
   aws cognito-idp admin-link-provider-for-user --user-pool-id $POOL \
     --destination-user ProviderName=Cognito,ProviderAttributeValue=$SUB \
     --source-user ProviderName=Google,ProviderAttributeName=Cognito_Subject,ProviderAttributeValue=$GID
   ```

7. Sur le Pi : réémettre les jetons locaux avec ce `sub` (`jeton emettre --sujet <sub>`).

Se connecter (la fenêtre de Bruno est refusée par Google). Coller le bloc dans PowerShell ; il demande les deux sorties `PageDeConnexion` (sans rien ajouter à la fin) et `Client` de la pile `nestor-ia-distant` (`Client` n'est pas l'ID client Google) :

```powershell
& {
$page = (Read-Host "Sortie PageDeConnexion").TrimEnd('/')
$client = Read-Host "Sortie Client"
$retour = "http://localhost:8888/callback"
$octets = New-Object byte[] 32; [Security.Cryptography.RandomNumberGenerator]::Create().GetBytes($octets)
function B64($b) { [Convert]::ToBase64String($b).TrimEnd('=').Replace('+','-').Replace('/','_') }
$verif = B64 $octets
$defi = B64 ([Security.Cryptography.SHA256]::Create().ComputeHash([Text.Encoding]::ASCII.GetBytes($verif)))
Start-Process "$page/oauth2/authorize?response_type=code&client_id=$client&redirect_uri=$retour&scope=openid+nestor-ia/commander&identity_provider=Google&code_challenge_method=S256&code_challenge=$defi&state=recette"
# Le navigateur finit sur une page localhost introuvable : copier la valeur de « code » dans la barre d'adresse.
$code = Read-Host "code"
(Invoke-RestMethod -Method Post "$page/oauth2/token" -Body @{grant_type="authorization_code"; client_id=$client; code=$code; redirect_uri=$retour; code_verifier=$verif}).access_token
}
```

Premier essai (étape 5) : le refus est normal, l'adresse finale du navigateur contient `error=` au lieu de `code=` ; arrêter le script avec Ctrl+C. Message `Login option is not available` sur la page de connexion : Google n'est pas activé, revoir l'étape 3 (sortie `Google`).

Le jeton affiché se colle dans Bruno (*Auth* de la requête → *Bearer Token*) et vaut une heure.

Recette : un troisième compte Google est refusé ; chacun des deux obtient un jeton ; le journal de la maison montre le même auteur qu'avant pour le premier compte.

Retirer Google : vider `NESTOR_IA_GOOGLE_CLIENT` et relancer le workflow avec « forcer ». Retirer une personne : `aws cognito-idp admin-disable-user`.

## 7. Sauvegarde sur le NAS (étape humaine, une fois)

1. Sur le NAS (Asustor) : activer WebDAV sécurisé (*Services* → *WebDAV*, port 9802), créer le dossier partagé `nestor-ia` et un compte limité à ce dossier.
2. Dans Portainer, variables de la pile : `NESTOR_IA_SAUVEGARDE_URL=https://<adresse du NAS>:9802/nestor-ia`, `NESTOR_IA_SAUVEGARDE_UTILISATEUR`, `NESTOR_IA_SAUVEGARDE_MOT_DE_PASSE`, puis *Update the stack*. `NESTOR_IA_CHIFFREMENT_CLE` doit déjà y être.
3. `docker exec nestor-ia-hub /nestor-ia-hub sauvegarde tester`. Avec un certificat auto-signé, la commande affiche `NESTOR_IA_SAUVEGARDE_EMPREINTE=…` : ajouter cette variable, *Update the stack*, relancer.
4. **Garder une copie de `NESTOR_IA_CHIFFREMENT_CLE` hors du NAS**, dans un gestionnaire de mots de passe. Portainer tourne sur le NAS : sans cette copie, perdre le NAS fait perdre la clé, et les sauvegardes sont illisibles.

## 8. Box Tydom : volets et chauffage (étape humaine, une fois)

Sans ces réglages le hub démarre quand même : seuls les volets et le chauffage manquent. `NESTOR_IA_CHIFFREMENT_CLE` doit déjà être dans la pile (étape 4). Le Tydom Bridge peut rester en marche.

1. Freebox OS → *Paramètres* → *DHCP* → *Baux statiques* : donner une adresse IP fixe à la box Tydom.
2. Portainer → *Stacks* → `nestor-ia` → *Environment variables* : `NESTOR_IA_TYDOM_HOTE=<adresse IP de la box>` (en chiffres, sans `https://`), puis *Update the stack*.
3. Sur le Pi : `docker exec -it nestor-ia-hub /nestor-ia-hub tydom autoriser` (`-it` est nécessaire pour répondre aux questions).
   - La commande affiche l'empreinte du certificat de la box. Ne répondre « oui » que si c'est bien celle de la box, relevée auparavant depuis un autre poste de la maison ; aucun mot de passe n'est transmis avant cette réponse.
   - Saisir l'identifiant (adresse MAC, sur l'étiquette de la box) et le mot de passe déjà utilisés par le Tydom Bridge. Ils sont chiffrés dans le volume du hub : ne les mettre ni dans Portainer, ni dans un fichier versionné, ni dans une conversation.
   - Si la box refuse, rien n'est enregistré.
4. Comparer les adresses `<appareil>/<endpoint>` affichées avec celles des 4 volets dans [`config/equipements.yaml`](https://github.com/vzwingma/NestorIA/blob/main/config/equipements.yaml) ; corriger par une PR si besoin.
5. Vérifier : `GET /api/v1/mesures-techniques` donne `tydom` à `normale`, puis suivre la [recette des volets](Exploitation#volets) et celle du [chauffage](Exploitation#chauffage).

Relancer `tydom autoriser` si le mot de passe ou le certificat de la box change. Couper le pilotage : vider `NESTOR_IA_TYDOM_HOTE` dans Portainer, puis *Update the stack*.

## 9. Notifications des téléphones (étape humaine, une fois)

Sans cette étape, tout marche comme avant.

1. **Courriel quand la maison se tait** : avant le déploiement AWS, mettre à jour la pile d'amorçage avec `deploy/aws/amorce.yaml`. Ensuite, confirmer l'abonnement reçu par courriel ; la seconde personne s'abonne au sujet `nestor-ia-maison-muette` dans la console SNS.
2. **Firebase** (console, gratuit, sans Analytics) : créer un projet, y déclarer l'application Android `io.github.vzwingma.nestor.ia`, télécharger `google-services.json`.
3. **GitHub** : secret du dépôt `NESTOR_IA_GOOGLE_SERVICES` = le contenu de ce fichier.
4. **Google Cloud** : compte de service avec le seul rôle « Firebase Cloud Messaging API Admin », puis une clé JSON.
5. **Portainer** : variable de la pile `NESTOR_IA_NOTIFICATIONS_CLE` = cette clé en base64 (`base64 -w0 cle.json`). La clé ne va nulle part ailleurs.
6. **Téléphones** : reconstruire l'APK (workflow Application), l'installer, « Activer », puis Réglages, « Envoyer un essai ».

## 10. Historique des mesures : MongoDB Atlas (étape humaine, une fois)

Sans ce réglage, le hub fonctionne comme avant, sans courbes.

1. [Atlas](https://cloud.mongodb.com) : dans le projet « NestorIA - History », un cluster gratuit (M0), AWS Paris.
2. *Database Access* : un utilisateur `hub`, un long mot de passe produit par Atlas, et un seul rôle, `readWrite` sur la base `nestor-ia`.
3. *Network Access* : l'adresse IP publique de la maison (Freebox OS → *État de la Freebox*). **Jamais `0.0.0.0/0`**, qui ouvre la base à tout internet.
4. Portainer → *Stacks* → `nestor-ia` → *Environment variables* : `NESTOR_IA_HISTORIQUE_URL` = `mongodb+srv://hub:<mot de passe>@<cluster>.mongodb.net/`, puis *Update the stack*. L'adresse ne va nulle part ailleurs.
5. Après quelques minutes, la mesure « Historique » est normale dans les vues techniques.

L'adresse IP de la maison a changé : l'ajouter dans *Network Access* et retirer l'ancienne. Les mesures en attente partent seules ; rien n'est perdu avant 30 jours. Arrêter l'historique : vider la variable, puis *Update the stack*.

## 11. HTTPS et appairage des téléphones (étape humaine, une fois)

Le hub parle aussi en HTTPS sur le port 8443, avec une autorité de certification propre à la maison. Il lui faut `NESTOR_IA_CHIFFREMENT_CLE` (déjà réglée pour la Freebox). La pile donne `NESTOR_IA_HTTPS_ADRESSE=192.168.1.83` ; changez cette variable dans Portainer si le Pi change d'adresse, et il faudra un nouvel APK.

1. Dans Portainer, ouvrez les logs du conteneur `nestor-ia-hub` et cherchez « autorité HTTPS créée ».
2. Copiez le certificat, de `-----BEGIN CERTIFICATE-----` à `-----END CERTIFICATE-----`. Il est public. Si la ligne a disparu des logs : `docker cp nestor-ia-hub:/donnees/autorite.pem .`
3. Dans GitHub (Settings, Secrets and variables, Actions, Variables), créez `NESTOR_IA_AUTORITE` avec ce texte. La version de l'application qui apportera les écrans d'appairage l'embarquera.

L'autorité est sauvegardée sur le NAS, chiffrée. L'application actuelle continue en HTTP.

# Passer l'éclairage de Domoticz à NestorIA (une fois)

**Fait le 23/12/2026.** Gardé pour le retour arrière.

À faire **avant** de déployer la version qui contient les scénarios, pour que les deux ne commandent pas les mêmes lampes. Dans le dépôt [domotique](https://github.com/vzwingma/domotique) :

1. `Devices_Lampes.lua` : passer `active = false`.
2. `Scene_3_Soiree.lua` : retirer l'appel à `activationLampeSalon` (la scène continue de fermer les volets).
3. Publier ces changements dans Domoticz, puis mettre à jour la pile dans Portainer.
4. `GET /api/v1/scenarios` doit montrer les six scénarios `actif`.

Retour arrière : passer les six scénarios à `inactif`, puis annuler les deux changements dans Domoticz.

# Tests de bout en bout

Avant chaque publication, la CI démarre la même pile sur un réseau Docker sans sortie vers internet et y lance les parcours (intégration Go, Bruno, Playwright). Pour les lancer en local : [docs/exploitation/deploiement.md](https://github.com/vzwingma/NestorIA/blob/main/docs/exploitation/deploiement.md#tests-de-bout-en-bout).
