# API locale

Source : [docs/hub/api.md](https://github.com/vzwingma/NestorIA/blob/main/docs/hub/api.md) et le contrat [`openapi.yaml`](https://github.com/vzwingma/NestorIA/blob/main/composants/hub/internal/api/openapi.yaml), publié par le hub (`GET /api/v1/openapi.yaml`). Valeurs possibles : [Modèle de données](Modele-de-donnees).

API REST JSON servie par le hub sur le réseau de la maison, sans internet.

## Principes

- Préfixe versionné `/api/v1` ; une rupture de contrat crée `/api/v2`.
- `Authorization: Bearer <jeton>` : jeton d'appareil JWT signé EdDSA par le hub ([ADR-0005](https://github.com/vzwingma/NestorIA/blob/main/docs/architecture/adr/0005-jetons-identite-emis-par-le-hub.md)). Sans jeton valide : 401, aucune action, refus journalisé.
- Ressources et champs en français, camelCase (`pieceId`, `delaiMs`), identifiants UUID.
- Une commande de lumière est **synchrone** : la réponse 200 arrive quand l'équipement a confirmé le nouvel état, au plus tard après 2 s. Pour un volet, la réponse 202 arrive quand la box Tydom accepte la commande, au plus tard après 5 s.
- Erreurs au format RFC 9457 (`application/problem+json`) avec un champ `motif` stable.
- Aucune route n'écrit la configuration : les YAML restent la source de vérité.
- Chaque route a sa requête Bruno, son test d'intégration et un parcours Playwright ; la CI échoue sinon.

## Routes

| Méthode | Route | Rôle | Statuts |
|---|---|---|---|
| GET | `/api/v1/pieces` | Pièces, avec la `mesure` de leur capteur climat | 200, 401 |
| GET | `/api/v1/equipements` | Équipements avec état et disponibilité ; filtre `?pieceId=` | 200, 400, 401 |
| GET | `/api/v1/equipements/hors-inventaire` | Équipements vus par une passerelle mais non déclarés | 200, 401 |
| GET | `/api/v1/equipements/{id}` | Un équipement | 200, 401, 404 |
| POST | `/api/v1/equipements/{id}/commandes` | Commander une capacité ; réponse = état confirmé, mouvement d'un volet ou demande au chauffage | 200, 202, 400, 401, 404, 409, 413, 422, 503, 504 |
| GET | `/api/v1/configuration` | Fichiers YAML chargés et empreinte (écran technique) | 200, 401 |
| GET | `/api/v1/configuration/jours-feries` | Jours fériés de métropole ; `?annee=` 2000 à 2099, l'année en cours sans lui | 200, 401, 422 |
| GET | `/api/v1/journal` | Dernières entrées, plus récente d'abord ; `?limite=` 1 à 500 (50 par défaut) ; `?type=` `commande`, `securite` ou `scenario` | 200, 400, 401 |
| GET | `/api/v1/openapi.yaml` | Le contrat de cette version | 200, 401 |
| GET | `/api/v1/groupes`, `/api/v1/groupes/{id}` | Groupes, membres et état (commun ou mixte) | 200, 401, 404 |
| POST | `/api/v1/groupes/{id}/commandes` | Commander les équipements finals ; résultat par membre ([mode d'emploi](Exploitation#groupes)) | 200, 202, 207, 400, 401, 404, 413, 422, 503 |
| GET | `/api/v1/statuts` | Présence, mode, Été, phase de la journée, équipements connectés | 200, 401 |
| PUT | `/api/v1/statuts/mode`, `/api/v1/statuts/ete` | Choisir le mode ou l'Été, rôle `admin` ([mode d'emploi](Exploitation#phase-mode-et-été)) | 200, 400, 401, 403, 413, 422, 503 |
| GET | `/api/v1/scenarios` | Scénarios, état et déclenchements ([mode d'emploi](Exploitation#scénarios-déclairage)) | 200, 401 |
| PUT | `/api/v1/scenarios/{id}/etat` | Activer ou désactiver un scénario, rôle `admin` | 200, 400, 401, 403, 404, 413, 422, 503 |
| GET | `/api/v1/mesures-techniques` | Freebox, Player, NAS, deCONZ, Tydom, Raspberry Pi, accès distant | 200, 401 |
| GET | `/api/v1/alertes` | Alertes ; `?etat=` `ouverte` ou `resolue`, `?limite=` 1 à 200 (50 par défaut) | 200, 400, 401 |
| GET | `/api/v1/supervision/zigbee` | Carte Zigbee par pièce, et maillage s'il est connu | 200, 401 |
| POST | `/api/v1/supervision/zigbee/maillage` | Demander un relevé du maillage | 202, 401, 409, 503 |

## Équipement renvoyé

```json
{
  "id": "01a28e1d-9f6a-7b74-b2cd-02d7616c5602",
  "alias": "lumiere-salon",
  "nom": "Lumière du salon",
  "pieceId": "01a28e1d-9f65-79de-990e-9a89139f2dbb",
  "type": "lumiere",
  "protocole": "zigbee2mqtt",
  "capacites": ["marche", "niveau"],
  "disponibilite": "disponible",
  "etat": { "marche": false, "niveau": 40 },
  "misAJour": "2026-12-19T10:42:07Z"
}
```

`etat` ne contient que les capacités dont une valeur a été reçue ; `niveau` reste en mémoire quand la lumière est éteinte. `misAJour` est l'heure du dernier message de l'équipement.

## Commander

```http
POST /api/v1/equipements/01a28e1d-9f6a-7b74-b2cd-02d7616c5602/commandes
{ "capacite": "niveau", "valeur": 40 }
```

Réponse 200 : `{ "equipement": { … état confirmé … }, "delaiMs": 4.2 }`. `delaiMs` est le délai entre réception de la commande et accusé de l'équipement (OKR-3, cible ≤ 160 ms).

Accusé : Zigbee2MQTT, le message d'état qui suit `/set` ; deCONZ, l'événement `changed` du WebSocket après le `PUT /lights/<id>/state` (ou la réponse au `PUT` si l'état ne change pas).

Volet (Tydom) : 202 avec `"mouvement": { "cible": 40, "depuis": "…" }` ; `mouvement` reste présent à la lecture jusqu'à l'arrivée, 90 s au plus. Un volet déjà en place répond 200.

Chauffage (Tydom) : 202 avec `"demande": { "capacite": "consigne", "valeur": 19, "depuis": "…" }` ; `etat.consigne` change à la confirmation du thermostat, et `demande` disparaît (5 min au plus). Une consigne déjà en place répond 200.

Valeurs : booléen pour `marche` et `ouvert`, entier 0 à 100 pour `niveau` et `position`, nombre 10 à 30 par pas de 0,5 pour `consigne`.

## Erreurs

| Statut | `motif` | Cas |
|---|---|---|
| 400 | `requete_invalide` | corps illisible ou suivi d'autres données, capacité inconnue, paramètre hors bornes |
| 401 | `non_authentifie` | jeton absent, expiré, `kid` inconnu, algorithme autre qu'EdDSA |
| 403 | `role_insuffisant` | jeton valide, mais rôle autre que `admin` pour le mode, l'Été ou un scénario |
| 404 | `introuvable` | équipement ou route inconnus |
| 405 | `methode_non_prevue` | route existante, méthode non prévue ; l'en-tête `Allow` donne les méthodes admises |
| 409 | `releve_en_cours` | un relevé du maillage est déjà en cours |
| 409 | `remplacee` | une commande plus récente a remplacé celle-ci |
| 413 | `corps_trop_grand` | corps de plus de 4 096 octets |
| 422 | `capacite_absente` | capacité absente ou en lecture seule |
| 422 | `valeur_invalide` | valeur hors domaine |
| 503 | `injoignable` | équipement hors ligne, broker ou flux deCONZ perdu, box Tydom perdue ou qui refuse la commande |
| 503 | `annulee` | le client a abandonné avant l'accusé |
| 503 | `journal_indisponible` | le journal ne peut pas être écrit ; commande non envoyée |
| 504 | `sans_accuse` | aucune confirmation dans le délai (2 s par défaut, 5 s pour la box Tydom) |

## Journal

Chaque commande, chaque scénario déclenché et chaque refus d'identité sont journalisés (JSON Lines, INV-6).

| Champ | Valeurs |
|---|---|
| `heure` | ISO 8601 UTC |
| `type` | `commande`, `securite`, `scenario` |
| `auteur` | `{ sujet, role }`, absent pour un refus d'identité |
| `origine` | `canal` : `locale`, `distante`, `ia`, `signal`, `regle` ; plus `appareil` et `adresse` en local |
| `nature` | `humain`, `ia`, `regle` |
| `action` | `commande`, `commande_groupe`, `releve_maillage`, `mode`, `ete`, `etat_scenario`, `execution` (scénario), ou `requete_refusee <méthode> <chemin>` |
| `equipementId`, `capacite`, `valeur` | la commande demandée ; pour un membre d'un groupe, celle réellement envoyée |
| `groupeId` | ligne d'un groupe (`action` `commande_groupe`) |
| `commandeId` | le même sur les lignes des membres et du groupe ; pour une commande à distance, celui reçu d'AWS |
| `scenarioId` | le scénario qui a produit la ligne, ou visé par la demande |
| `declencheur`, `prevueLe` | ligne `scenario` : ce qui l'a déclenché (`phase:nuit`, `heure:01:00`…) et l'heure prévue |
| `resultat` | `succes`, `refus`, `echec` |
| `motif` | un motif d'erreur ci-dessus, `coupee_au_mur` ou `membres_en_echec` ; ligne `scenario` : aussi `manque` ou `conditions_non_remplies` |
| `delaiMs` | délai jusqu'à l'accusé, pour un succès |

## À distance

Une API AWS relaie de l'extérieur les routes marquées `x-distante` dans le contrat OpenAPI ; les autres sont refusées (`hors_perimetre_distant`). Ce qui change : [API distante](https://github.com/vzwingma/NestorIA/blob/main/docs/hub/api.md#api-distante-aws). Mise en place et connexion : [Déploiement](Deploiement#6-accès-distant-par-aws-étape-humaine-une-fois).

## Tester avec Bruno

La collection [`tests/bruno`](https://github.com/vzwingma/NestorIA/tree/main/tests/bruno) vise l'environnement `local` (pile de tests, maison simulée) ou `pi` (vrai hub). Avec `pi`, les requêtes de `deconz/`, `groupes/`, `tydom/`, `scenarios/` et `surveillance/` agissent sur la vraie maison (lumières, volets, chauffage, mode) : `bru run deconz --env pi --env-var jeton=<jeton>`. Les requêtes de `equipements/` visent les équipements simulés et ne servent qu'avec `local`.
