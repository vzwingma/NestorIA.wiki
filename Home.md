# NestorIA, le gardien de votre nid

<img src="img/nestor-ia.webp" alt="Nestor, le gardien de votre nid" width="300">

NestorIA est l'application domotique familiale appelée à remplacer Domoticz : un **hub local en Go**, sur le Raspberry Pi, pilote la maison sans internet ; **AWS** apporte l'accès distant et, plus tard, l'IA (Claude) et Signal. Projet personnel, open source par commodité, pas un produit.

> **Qui fait foi ?** Les pages [Déploiement](Deploiement), [Exploitation](Exploitation) et [Obsolescence](Obsolescence) vivent ici : ce wiki est leur seule source. Architecture, modèle de données et API sont des résumés du dépôt [vzwingma/NestorIA](https://github.com/vzwingma/NestorIA), qui prime en cas d'écart.

## Où en est le projet

État au 25/12/2026. Le hub tourne sur le Raspberry Pi, à côté de Domoticz, qui reste en service pendant la transition.

**En service**

| Fonction | Ce que fait le hub | Mode d'emploi |
|---|---|---|
| Lumières, prises et capteurs Zigbee | Pilote et suit les 17 équipements Zigbee par deCONZ | [Vérifier deCONZ](Exploitation#vérifier-deconz-sur-le-pi) |
| Groupes | 3 groupes de lumières et 3 groupes de volets | [Groupes](Exploitation#groupes) |
| Volets | Pilote les 4 volets par la box Tydom, sans internet | [Volets](Exploitation#volets) |
| Chauffage | Règle la consigne du thermostat par la box Tydom | [Chauffage](Exploitation#chauffage) |
| Présence et alertes | Déduit la présence du Wi-Fi des téléphones, surveille la Freebox | [Présence et alertes](Exploitation#présence-et-alertes) |
| Phase de la journée, mode, Été | Calcule la phase en cours ; mode et Été se choisissent | [Phase, mode et Été](Exploitation#phase-mode-et-été) |
| Éclairage automatique | 6 scénarios, repris de Domoticz | [Scénarios d'éclairage](Exploitation#scénarios-déclairage) |
| Écran des scénarios | Suit les scénarios, les désactive ou les réactive, sur le téléphone, le site et la tablette | [Scénarios d'éclairage](Exploitation#scénarios-déclairage) |
| Ouvertures oubliées | Alerte puis rappelle quand la porte, un balcon ou la fenêtre de la chambre reste ouvert (recette à faire sur le Pi) | [Ouvertures oubliées](Exploitation#ouvertures-oubliées) |
| Ouvertures maison vide | Prévient les téléphones d'une ouverture ou d'une fermeture quand personne n'est là ; la porte attend 5 min un retour (recette à faire sur le Pi) | [Ouvertures maison vide](Exploitation#ouvertures-maison-vide) |
| Supervision | Surveille les équipements, le Raspberry Pi et le NAS | [Supervision](Exploitation#supervision) |
| Logs | Une phrase en français par événement, à lire dans Portainer | [Lire les logs du hub](Exploitation#lire-les-logs-du-hub) |
| Sauvegarde | Envoie chaque jour une archive chiffrée sur le NAS | [Sauvegarde sur le NAS](Exploitation#sauvegarde-sur-le-nas) |
| Vues techniques | Schéma des composants, carte Zigbee et configuration, sur le site et la tablette (à voir sur le Pi) | [Voir ce qui ne va pas](Exploitation#voir-ce-qui-ne-va-pas-onglet--état-) |
| Accès distant | Suit et pilote la maison de l'extérieur, avec un compte Google (un seul compte rattaché pour l'instant) | [Accès distant](Deploiement#6-accès-distant-par-aws-étape-humaine-une-fois) |
| Invités | Un QR code ouvre la maison sur le téléphone d'un invité, pour une durée choisie | [Exploitation](Exploitation) |

L'[application Android](Exploitation#application-android) et le site web pilotent le hub ; son [API](API-locale) reste utilisable, par exemple avec Bruno.

**À venir**

| Sujet | État |
|---|---|
| Passage à Zigbee2MQTT, sans deCONZ | Conception à valider |
| Volets et chauffage automatiques | Prévu ; d'ici là, Domoticz s'en charge |
| Appairage d'un téléphone par QR code, second compte Google | Prévu |
| Énergie Linky, assistant IA, suggestions, Signal | Prévu |
| Arrêt de Domoticz | En dernier, une fois tout repris |

Le détail est dans le dépôt : [epics et stories](https://github.com/vzwingma/NestorIA/tree/main/_bmad-output/initiative-nestor-ia/tickets), [cahier des besoins](https://github.com/vzwingma/NestorIA/blob/main/_bmad-output/initiative-nestor-ia/prd-nestor-ia/prd-nestor-ia.md), [décisions d'architecture](https://github.com/vzwingma/NestorIA/blob/main/docs/architecture/adr/README.md).

## Sommaire

| Page | Contenu |
|---|---|
| [Architecture](Architecture) | Vue d'ensemble, hub et liaison Tydom |
| [Modèle de données](Modele-de-donnees) | Pièces, équipements, groupes, et fichiers de configuration |
| [API locale](API-locale) | Routes, commandes, erreurs, journal |
| [Déploiement](Deploiement) | Mise en place : pile Portainer sur le Raspberry Pi, deCONZ, Freebox, Tydom, AWS et Google, NAS |
| [Exploitation](Exploitation) | Au quotidien : jetons, commandes, scénarios, alertes, sauvegarde, CI |
| [Obsolescence](Obsolescence) | Mises à jour automatiques, contrôles de vulnérabilités |
| [Diagrammes](Diagrammes) | Toutes les pages interactives (GitHub Pages) |

## Conventions du projet

- Documentation, commentaires, commits et identifiants du domaine en **français** (`equipements`, `capacite`, `commandes`).
- Pièces, équipements et groupes sont identifiés par **UUID**, avec un alias facultatif ; jamais par nom ni slug.
- Nommage : `NestorIA` quand la casse compte, `nestor-ia` en minuscules (images, conteneurs, volumes, dossiers), `NESTOR_IA_*` pour les variables d'environnement. Jamais `nestoria`.
- Aucune poussée sur `main` : une branche et une PR par changement.
- Aucun script d'installation `.sh` ni service systemd : le hub se déploie uniquement par les images Docker Hub et la pile Portainer, AWS uniquement par la CI.
- L'espace Docker Hub est `vzwingmann` (deux « n »), pas `vzwingma` comme GitHub.

