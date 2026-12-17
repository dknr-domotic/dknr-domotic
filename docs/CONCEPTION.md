# Conception de dknr-domotic

Document de référence sur l'architecture et les conventions de dknr-domotic (état à la version 1.5, novembre 2026). À lire avant toute modification, et à tenir à jour quand une convention change.


## Rôle

dknr-domotic est le tableau de bord et le cerveau des projets DKNR : il lit les entités publiées sur MQTT par les sources (dknr-zigbee, dknr-zwave, dknr-rfxcom, dknr-teleinfo, dknr-nuki, dknr-daikin, dknr-zendure, dknr-apsystems), les range par pièce, les historise dans InfluxDB et les pilote par des scènes. Il est lui-même la source `dknr` (modes et capteurs internes de la maison).


## Dépôt

* Node-RED en mode projet : `flows.json`, `flows_cred.json` (chiffré avec `DKNR_SECRET`), `package.json` (version de l'application), `data/settings.js` (`httpAdminRoot: "/admin"`, tableau de bord sur `/dashboard`).
* `Dockerfile` (image `nodered/node-red`) et `docker-entrypoint.sh` : le conteneur reclone le dépôt au démarrage. `docker-compose.yaml` : InfluxDB 2 + dknr-domotic.
* Branche principale `master` (l'ancienne branche `reborn`, refonte au format DKNR, a été fusionnée en 1.0).
* Workflows : `release.yaml` (manuel, version en entrée : branche `x.y`, tag `vx.y`, images amd64/arm64 sur Docker Hub `jcpd/dknr-domotic` et `ghcr.io`), `release_dev.yaml` (image `dev` chaque matin), `update_docker_readme.yml`, `clean_repository.yml`, `dependabot.yml` (actions, npm, image Docker).
* Pas de tests automatisés dans le dépôt. Les modifications ont été validées avec un simulateur Node-RED maison (exécution des nœuds function, link call, délais et MQTT en boucle), non versionné : à recréer si besoin.


## Organisation du flow

Onglets : `common` (logique partagée), `home`, `energy`, `calendar`, `room`, `scene`, `entity`, `config`, `auth`, `mcp` (serveur MCP), `telegram` (bot Telegram), `homeassistant` (miroir Home Assistant), voir plus bas.

* Les traitements partagés sont des groupes `common - ...` appelés par **link call** (`await node.linkcall('common - ...', msg)`) : `common - entity - merge`, `common - entity - set`, `common - entity - get`, `common - scene`, `common - influxdb`, `common - energy`, `common - energy - day` (énergie d'hier et d'aujourd'hui : résumé de la page Energie et de Telegram), `common - house - tool` (outils de lecture du MCP et de Telegram), `common - house - influxdb`, `common - weather`, `common - dknr - ...`, `common - mqtt - publish`, `common - room - mqtt`, `common - ui - ...` (hmi, notice, enable, group, tab, control, latency), `common - user - ...`, `common - register - page`, `common - register - dictionary`.
* Chaque page s'enregistre (`describe.page`) et enregistre ses textes (`dictionary`, français et anglais).
* Tableau de bord FlowFuse Dashboard 2. Nommage des widgets : `ui - page - <page>`, `ui - group|dialog - <page> - <nom>`.
* Classes CSS du projet préfixées `dknr-` (ex : `dknr-row-icon`, `dknr-center`).
* Graphiques personnalisés en `ui-template` SVG (historique d'une entité, énergie, puissance, batterie) : dessin en pixels avec `ResizeObserver` (le tableau de bord perd le `viewBox`), et **hauteur fixe** sur le nœud `ui-template` (sinon il ne fait qu'une ligne).


## Contexte global

Données persistées (export / import sélectif depuis la page Configuration : auth, mqtt, room, parent, entity, block, calendar, energy, scene) :

| Clé | Contenu |
|---|---|
| `entity` | entités par identifiant `source/parent/id` |
| `discovery` | dernière discovery reçue par entité |
| `source`, `parent` | sources et appareils déclarés |
| `room` | `base` (pièces : id, nom, `outdoor` 1/0, plus utilisé par les traitements pour le moment), `confort` (plages par pièce), `workday` (jours `d0`..`d6` à 1/0 par pièce), `location`, `map`, `camera` |
| `scene` | scènes par entité cible |
| `energy` | entités choisies pour l'énergie (puissances, batterie, compteurs, `preferred_tariff`...) et sondes de température extérieure (`outdoor_temperature`, `outdoor_temperature_2`) |
| `calendar`, `user`, `auth`, `mqtt`, `block` | calendrier, sessions des utilisateurs, comptes (rechargés depuis `user.json`), configuration MQTT, entités bloquées |

Données de fonctionnement : `describe` (templates, éléments, routines par élément, unités textuelles, enums de la source dknr, pages, niveaux d'accès `describe.access`), `dictionary`, `form` (formulaires par onglet, clé `msg.hmi.id`), `stop`, `boot`, `sourceboot` (heure de démarrage annoncée par chaque source), `sourcestate` (démarrage en cours annoncé par `dknr/data/boot/<source>`).

Les templates sont dans `describe.template` (nœud mémoire `c7b7c464c8142df7`) : `entity`, `discovery`, `source`, `parent`, `room`, `scene`, `trigger`, `routine`, `hmi`. **Toujours copier les objets imbriqués** (ex : `options`) au lieu de les partager avec le template.


## Format DKNR (MQTT)

Topic racine `dknr` par défaut :

* `dknr/discovery/<source>` (titre, version, git, icône), `dknr/discovery/<source>/<parent>` (nom), `dknr/discovery/<source>/<parent>/<entité>` : `{ name, group, type: binary|number|enum|text, unit, value, options, snapshot }`. `snapshot` (facultatif) : adresse absolue `http(s)://` d'une photo JPEG (caméra), voir Photos des caméras.
* `dknr/get/<source>/<parent>/<entité>` : valeur. `dknr/set/<source>/<parent>/<entité>` : commande.
* `dknr/room/<source>/<parent>/<entité>` : identifiant de la pièce de l'entité, publié par dknr-domotic seul (lecture seule pour les autres).
* `dknr/data/<type>/<id>/<champ>` : données de référence qui ne sont pas des entités, publiées par dknr-domotic. Aujourd'hui `dknr/data/room/<id>/name` et `dknr/data/room/<id>/outdoor` (`1` / `0`).
* `dknr/data/boot/<source>` : publié par chaque source (non retenu), `1` à son démarrage (plusieurs fois) puis `0` quand sa pile de démarrage est envoyée. Noté dans `sourcestate` (`{ boot, at, since }`) ; un vrai démarrage (premier `1`) met à jour `sourceboot` et s'ajoute à `sourcestarts` (heures des démarrages de la dernière heure).
* Règle : les branches sous la racine (`discovery`, `get`, `set`, `room`) sont indexées par `<source>/<parent>/<entité>` ; `data` contient le reste. `room` et `data` sont retenus (sauf `data/boot`), un message vide efface le topic. Ne jamais y publier de configuration ni de compte : tout client du broker les lit.

Conventions communes à tous les dépôts dknr :

* **Binaires** : `1` / `0` (unité `b`). L'unité `rb` inverse l'affichage (binaire dont `0` est l'état actif).
* **Enums** : la valeur publiée est la **clé** de l'option, jamais le libellé. Les libellés (`options`) sont traduits par la source selon la langue choisie dans sa configuration MQTT.
* **Ouvertures** (porte, fenêtre, baie) : `1` = ouvert, sauf unité `rb`. C'est aussi la convention des routines de scène.
* **Actions de télécommande** (transitoires) : enum avec la liste des actions ; publiées à chaque appui, même identique, mais jamais rejouées depuis un message MQTT retenu.
* Une source ne republie une valeur que si elle change (sauf événements de télécommande).


## Entités

* Discovery (`common - entity - merge`, nœuds `6facde51e61886e6` et `2d19ef3f5683869c`) :
  * une discovery d'entité crée l'entité si elle n'existe pas (nouvelle entité **cachée**, `hidden: 1`) ;
  * l'unité vient du type pour `binary` (`b`), `enum`, `text` ;
  * les `options` sont **reconstruites depuis la discovery** à chaque message (liste convertie en `{ valeur: valeur }`, valeur non objet ignorée) ;
  * `snapshot` est gardé dans `discovery` seulement si c'est une adresse `http(s)://` (1024 caractères au plus) ; absent ou invalide, il est vidé (une source qui ne l'annonce plus le retire) ;
  * une discovery de source (`dknr/discovery/<source>`) note son démarrage dans `sourceboot`.
  * démarrage d'une source (`routine - loop`) : les valeurs répétées et les télécommandes (élément `remote`) ne déclenchent pas de scène entre `dknr/data/boot/<source>` à `1` et à `0` (5 min au plus) ; une source qui n'annonce pas son démarrage est protégée 60 s après sa discovery.
* Valeurs (`common - entity - get`) : normalisation, `msg.repeat` si la valeur n'a pas changé, historisation InfluxDB (bucket `domotic`, measurement = élément, champ = identifiant), déclenchement des scènes.
* Commandes (`common - entity - set`) : publication sur `dknr/set`. Les entités de la source `dknr` passent aussi par MQTT (get / set) comme une source externe.
* Pièces : identifiant `[a-z0-9_]`, 32 caractères au plus (niveau de topic MQTT), unique et non modifiable, vérifié à la création (page Configuration, qui ne renomme plus une pièce existante). Nom : lettres (accents compris), chiffres, espaces et `- ' ’ _ . ( )`, 40 caractères au plus, préfixe `> ` permis (pièces `home` et `system`) ; vérifié à la création et au renommage (page de la pièce). Nom vide à la création = identifiant.
* Entité muette : sans réception depuis 48 h (icône de type colorée dans la page de la pièce, compteur sur le plan). Pour une puissance (`element` `power`, hors commande) dont la valeur n'est pas 0, le délai est de 1 h : une puissance non nulle varie sans cesse, alors qu'un appareil à 0 W peut ne rien publier pendant des heures (les sources ne publient que les changements). Page Energie : une puissance du schéma muette depuis 1 h (`msg.stale`) est affichée grisée et estompée, sans animation, avec la date de dernière réception en info-bulle.
* Pièces sur MQTT (`common - room - mqtt`, toutes les 10 s) : calcule les topics `room` et `data/room` voulus (pièces dont l'identifiant est valide ; entités non bloquées dont la pièce existe) et ne publie que les différences, en retenu, sur sa propre file (100/s) pour ne pas retarder les commandes. Mémoire `roommqtt` (memoryOnly) : `sent` (ce qui a été publié), `broker` (topics `room` / `data/room` retenus, remplis par `common - entity - get`), `full`. Un topic du broker inconnu est effacé. Tout est republié au démarrage, après l'enregistrement de la configuration MQTT et toutes les 6 h (broker redémarré sans persistance).
* Page Entités : sélecteur de source (plusieurs milliers d'entités), puis nom, pièce, élément, groupe, unité, visibilité.
* Couleurs (unité `chex`) : la valeur publiée reste `#RRGGBB`. `common - entity - set` accepte aussi une clé de la palette `describe.palette` (`red`, `warmwhite`...), `next` / `prev` (couleur de la palette après / avant la plus proche de la couleur actuelle) et `hue_up` / `hue_down` (teinte ± 30°), et les traduit en `#RRGGBB` avant l'envoi. Scènes de l'élément `color` : niveaux haut / bas choisis dans la palette ou parmi ces commandes (ex. télécommande : bouton 1 = `next`, bouton 2 = `prev`). Détail d'une entité : sélecteur libre + boutons de la palette. Libellés : dictionnaire `option_color`. La température de blanc reste une entité numérique à part (`color_temp` de dknr-zigbee).
* Éléments : switch, plug, power, current, frequency, voltage, energy, light, remote, door, window, lock, shutter, slider, waterboiler, alert, sound, motion, temperature, humidity, illuminance, pressure, fan, direction, time, battery, mode, text, location, color, tariff. Unités textuelles : `''`, `chex`, `enum`, `text`, `time`.


## Source interne dknr

* Commandes `dknr/command/<x>` (modes) : `nycthemer`, `light`, `shutter`, `waterboiler`, `sound`, avec `auto`, `high`, `low`, `manual`. En `auto` (`common - dknr parse`) : `nycthemer` = jour entre max(lever, limite matin) et min(coucher, limite soir) ; `light` = `high` entre `workday_morning_limit` et `workday_evening_limit` (sans le soleil, passage de minuit géré), remplacé par les heures de confort de `home` si elles sont réglées ; `sound` et `shutter` suivent `nycthemer`, `waterboiler` l'inverse. D'autres entités dknr donnent l'état général : `automate`, mode thermique `temperature` (heating, cooling, thawing, off), humidité, lever / coucher du soleil, puissance de la maison...
* Capteurs `dknr/sensor/<x>` calculés chaque minute et au changement d'une commande (`29c782ee02094a7a`) : en `auto`, calcul selon le jour / la nuit, la saison, etc. ; en `high` / `low`, valeur forcée ; en `manual`, le capteur vaut `manual` (light, sound, shutter, waterboiler), ce qui arrête les scènes de l'élément. Le mode jour / nuit garde sa dernière valeur en manuel.
* Capteurs publiés seulement s'ils changent.
* Libellés des modes : dictionnaire `option_dknr` (`<id>` → `<clé>` → libellé, français et anglais), utilisé par la page des pièces et par la publication (options de la discovery DKNR et Home Assistant, langue du compte `admin`, comme les sources traduisent dans la langue de leur configuration MQTT). Les libellés de `common - dknr - data` restent la valeur de secours.


## Scènes

Une scène pilote une **entité cible** (clé de `scene`) à partir d'entités **déclencheurs** (`scene[cible].trigger[uid]` : `inputhigh`, `inputlow`, `outputhigh`, `outputlow` parmi `none`, `high`, `low`, `toggle`). Champs de la scène : voir `describe.template.scene` (`on`, `off`, routines activées, durée, seuils, `timer`, `today`, `pending`, paramètres `temperature_*`). Routines proposées par élément de la cible : `describe.scenes`.

### Chaîne (groupe `common - scene`)

`routine - loop` → files d'attente → `trigger` → `target` → `automate` → `enabled` → `manual` → `level` → `thermostat` → `nocturnal` → `diurnal` → `confort` → `eco` → `illuminance` → `darkness` → `motion` → `retention` → `aperture` → `humidity` → `nightlight` → `tariff` → `power` → `value` → `daily` → `duration` → `rsp` → limite par cible → `data` → `common - entity - set`.

Chaque routine lit `msg.rsp`, se court-circuite (« skip by response / exclusion »), écrit son résultat dans `msg.summary` et dans son statut. Le résumé des échecs est gardé par scène et affiché en tableau dans le détail de la scène (page Scènes, « Débogage ») : c'est le premier outil de diagnostic.

### Règles établies

* **loop** : un message par scène utilisant le déclencheur. Les valeurs répétées numériques ne déclenchent pas, les répétitions binaires et textuelles oui (rétention de mouvement, double appui de télécommande). Pendant 60 s après le démarrage annoncé d'une source, ses valeurs répétées ne déclenchent pas. Quand un mode `dknr/command/<x>` change, les scènes déclenchées par `dknr/sensor/<x>` sont rejouées 3 s plus tard. Une cible changée à la main sans être son propre déclencheur ne fait que démarrer / arrêter le minuteur de durée.
* **Files** : volets 30 s (attente de la position finale), cible = déclencheur par cible, autres 5 / s. La limite finale garde la dernière commande **par cible** (aucune cible n'est perdue).
* **trigger** relit la scène et la cible après les files (pas de décision sur des valeurs périmées) et calcule une fois les heures de confort de la pièce (`msg.confort`, plages et jours travaillés, plage à cheval sur minuit acceptée).
* **level** compare valeurs et seuils sans tenir compte du type (`1` = `'1'`), heures en `hhmm`, comparaison textuelle si non numérique, seuils inversés acceptés, entre les deux seuils : rien (hystérésis, résumé « input between low and high levels »).
* **manual** arrête si `dknr/sensor/<élément>` vaut `manual`.
* **aperture** : arrête si une ouverture déclencheur est ouverte (convention `1` = ouvert, `rb` inversé) ; l'ordre bloqué est gardé dans `scene.pending` et rejoué quand la dernière ouverture se ferme ; il est effacé dès qu'un ordre passe.
* **motion** déclenche l'état haut sur mouvement ; **retention** ne relance le minuteur que si la cible est déjà haute.
* **tariff** : `energy.preferred_tariff` (binaire) doit être favorable.
* **power** : arrêt si la puissance reste sous le seuil bas 10 s (sur une copie du message).
* **daily** : une fois par jour, marquée seulement quand la commande part réellement (`rsp`) ; remise à zéro chaque matin à 8h et depuis la page Configuration.
* **duration** : minuteur à l'allumage (par scène ou à la main), extinction par le cron à expiration, minuteur arrêté à l'extinction.
* **thermostat** : sondes intérieures (déclencheurs `temperature` de la scène, sauf les sondes extérieures) et température extérieure (moyenne des sondes `outdoor_temperature` et `outdoor_temperature_2` de la page Energie, une seule suffit ; elles déclenchent toutes les scènes thermostat sans être dans leurs déclencheurs, niveau toujours haut), consigne confort / éco / hors gel, durée de chauffe calculée par cycle (pilotage proportionnel au temps : puissance % = `temperature_coefficient_indoor` × écart intérieur à la consigne + `temperature_coefficient_outdoor` × écart consigne / extérieur, bornée 0–100, puissance minimale `temperature_duration_preheat` en % du cycle, sécurité ± 1 °C autour de la consigne ; `temperature_pilot_last` = début du cycle en cours, remis à 0 à l'arrêt ; apprentissage du coefficient extérieur en chauffage (`temperature_learning`, valeur apprise `temperature_learning_coefficient` partie de `temperature_learning_base`, remise à la valeur de la scène quand celle-ci change, figée quand l'apprentissage est coupé ; correction à chaque fin de cycle = 0,2 × coef intérieur × (consigne − moyenne intérieure du cycle `temperature_learning_sum` / `temperature_learning_count`) / (consigne − extérieur), bornée entre ¼ et 4 × la valeur de la scène ; ignorée après un changement de consigne `temperature_learning_setpoint`, un arrêt, un écart extérieur < 3 °C, en saturation dans le mauvais sens, ou hors régime stable : pas de baisse si la pièce a refroidi d'au moins 0,1 °C pendant le cycle (`temperature_learning_first` = intérieur au début du cycle) ou n'a pas été chauffée (`temperature_learning_on` = passages en marche), pas de hausse si elle s'est réchauffée d'au moins 0,1 °C) ; l'enregistrement d'une scène garde ces champs d'état ; la sonde extérieure à 0 °C est une vraie valeur), arrêt fenêtre ouverte, froid sur énergie solaire ; il n'écrit que ses champs `temperature_*` dans la scène ; réévalué chaque minute par le cron.
* **cron** (chaque minute) : minuteurs expirés (la cible sert de déclencheur avec la valeur `off`) et thermostats.
* **catchup** (une fois, 2 min après le démarrage de dknr-domotic, après la fin du boot) : pour les scènes avec les routines **daily et tariff** activées et pas encore faites aujourd'hui (ex. chauffe-eau), rejoue la valeur actuelle de chaque déclencheur (sauf télécommandes et la cible) pour cette seule scène (`msg.catchup`). Toute la chaîne décide, et `daily` ne garde qu'un ordre haut : un passage en heures creuses arrivé pendant l'arrêt de dknr-domotic n'est pas perdu, et rien n'est éteint ni rejoué en journée (tarif défavorable).
* Les routines liées à l'heure (nocturnal, diurnal, confort, eco, nightlight) ne se réévaluent que sur un déclencheur : ajouter `dknr/sensor/nycthemer` comme déclencheur pour suivre le jour / la nuit.
* Heures de confort d'une pièce : capteur `dknr/sensor/confort_<pièce>` (`high` pendant les heures de confort, `low` sinon), créé pour chaque pièce qui a des heures de confort et recalculé chaque minute par `common - dknr parse` (même calcul que `routine - trigger`). Comme déclencheur d'une scène, il la fait agir au début ou à la fin des heures de confort (ex. verrouiller la porte d'entrée à 22 h). Une nouvelle pièce avec des heures de confort fait republier la discovery de la source dknr.


## Pages

* **Accueil** : plan (pièces, températures, humidité), météo OpenWeatherMap, calendrier.
* **Pièces** : plan, entités par usage avec pilotage et historique (InfluxDB), caméras (ancienne caméra réglée à la main par pièce, et photos annoncées par les sources, voir plus bas), heures de confort, jours travaillés.
* **Energie** : carte des flux (réseau, solaire, batterie, maison, lumières = somme des puissances visibles des parents ayant une lumière ou un spot visible), graphiques puissance / énergie / batterie aux couleurs fixes, résumé.
* **Scènes** : édition, déclencheurs (formulaire adapté à l'unité : liste pour les enums avec options, texte sinon), minuteurs, événements, détail et débogage.
* **Entités**, **Calendrier**, **Configuration** (MQTT, nouvel utilisateur, liste des utilisateurs, pièces, export / import sélectif, remise à zéro du quotidien, état de la maison), **Authentification** (utilisateurs avec niveau et langue).


## Utilisateurs

* Niveaux, du plus bas au plus haut : *(vide)* non connecté, `visitor`, `kid`, `parent`, `admin`. Comptes dans `auth` (identifiant en minuscules, mot de passe bcrypt), sessions dans `user`. Sans session, `msg.hmi.level` vaut `''` (template `hmi`).
* Deux identifiants dans `msg.hmi` (`common - ui - hmi`) :
  * `msg.hmi.id` : l'onglet (`msg._client.socketId`, change à chaque rafraîchissement). Clé de `form` et des états de page dans le contexte flow (pièce affichée, sélection...).
  * `msg.hmi.session` : la session, clé de `user`. C'est `msg._client.clientId` de Dashboard 2 (≥ 1.36, rangé dans le `localStorage` du navigateur sous `nrdb-client-id`), partagé par les onglets d'un navigateur et conservé au rafraîchissement ; à défaut le `socketId`. Toujours utiliser `msg.hmi.session` pour lire ou écrire `user`.
* Une session expire après la durée d'inactivité choisie dans Configuration > Divers (`session_duration` en heures dans le stockage `file` : 6, 24 ou 720, 720 par défaut), vérifiée par `common - ui - hmi` et `common - user - clean`. `user` est persistant (copié dans le stockage `file`), les sessions survivent au redémarrage.
* Événements `ui-control` : `lost` (onglet fermé) supprime seulement `form` de l'onglet ; `connect` renvoie vers la page d'authentification seulement sans session ouverte, sinon l'onglet reste sur sa page et `change` vérifie les droits de la page. La déconnexion depuis la page d'authentification renvoie tous les onglets du navigateur (`msg._client.clientId`).
* `auth` est rechargé au démarrage depuis `/data/backup/user.json` (pas depuis le stockage `file`) : toute modification des comptes (création, suppression, import) doit l'écrire par un lien vers `common - user - write`.
* Compte principal `admin` : son mot de passe vient de l'environnement, `DKNR_ADMIN_PASSWORD` ou à défaut `DKNR_PASSWORD` (`admin` en dernier recours, avec un avertissement dans les logs). Il est appliqué à chaque démarrage par `common - user - read` (haché bcrypt, niveau forcé à `admin`, langue conservée, Telegram pris dans `DKNR_TELEGRAM_ID` ou à défaut conservé, autres comptes conservés ; sans fichier `user.json` ou par l'inject `raz auth`, seul `admin` est recréé). L'interface ne peut pas le modifier : la création refuse l'identifiant `admin`, l'import n'ajoute que les comptes absents.
* Liste des utilisateurs (`ui - dialog - config - users`) : identifiant, niveau, langue, sessions ouvertes, boutons Déconnecter et Supprimer. Un `admin` agit sur tous les autres comptes, un `parent` seulement sur les `kid` et `visitor`, personne sur son propre compte ; le compte `admin` n'est jamais supprimé. Les droits sont recalculés à l'action. Déconnecter ferme les sessions du compte et renvoie ses navigateurs vers la page d'authentification (`ui-control` ciblé par `msg._client.clientId`, ou `socketId` pour une session sans clientId).
* Un bouton de tableau dont le libellé est vide est masqué (style `.v-table td .v-btn:has(.v-btn__content:empty)`).

### Accès par niveau

* Chaque page déclare dans son nœud `page` un objet `access` : `{ '<action>': '<niveau minimal>' }`, rangé par `common - register - page` dans `describe.access[<page>]` (l'objet est retiré de `describe.page`). La clé `view` donne l'accès à la page (menu, redirection dans `common - ui - control`, affichage des groupes dans `common - ui - tab`). La page `auth` a `view: ''` (tout le monde).
* Le link call **`common - user - access`** vérifie une clé `'<page>.<action>'` (ou une liste, toutes requises, ou au moins une avec `msg.access_any = true`) et rend `msg.allowed`. Le niveau d'un utilisateur sans `login` compte comme non connecté ; une clé inconnue est refusée. Avec `msg.access_notice = true`, un refus affiche la notice `access_denied`.
* **Tout traitement d'action vérifie sa clé côté serveur**, juste après `common - ui - hmi`, avant de modifier quoi que ce soit : Dashboard 2 accepte les messages d'un widget même masqué ou sur une page non autorisée. Le masquage n'est qu'un confort d'affichage.
* Affichage : un nœud data qui alimente un groupe ou un dialogue réservé vérifie la même clé et ne remplit rien sans accès (`msg.enabled = false` ou sortie immédiate), pour ne pas envoyer de données au navigateur (ex. mot de passe MQTT). Un bouton de tableau sans accès a un libellé vide (masqué). Les menus (`room`, `config`, `energy`, `calendar`) ne listent que les entrées accessibles et se masquent s'il n'en reste aucune.
* `visitor` voit ce que voit `kid` (clés `view` à `visitor`) mais aucune action n'est à `visitor` : dans le détail d'une entité, les commandes sont affichées désactivées (`msg.readonly` sans `room.command`).
* Niveaux en place (novembre 2026) :

| Page | Action → niveau minimal |
|---|---|
| home | `view`, `room` → visitor |
| energy | `view` → visitor ; `entity` → admin |
| calendar | `view` → visitor ; `add`, `delete` → parent |
| room | `view` → visitor ; `command`, `live` → kid ; `scene`, `confort`, `workday` → parent ; `room`, `camera`, `location`, `map` → admin |
| scene | `view`, `edit`, `enable`, `delete`, `trigger`, `timer` → parent |
| entity | `view`, `edit`, `forget` → admin |
| config | `view`, `daily`, `users` → parent ; `mqtt`, `various`, `backup`, `user`, `room`, `status` → admin |
| auth | `view` → tout le monde ; `mcp` → parent |

* Configuration : les entrées du menu correspondent à des clés (`various` s'ouvre avec `config.various` ou `config.daily` ; un `parent` n'y voit que la remise à zéro du quotidien). La table de correspondance est dans les nœuds data du menu et de la sélection, à garder identiques.
* État de la maison (Configuration, `config.status`, admin) : dialogue `ui - dialog - config - status`, construit seulement à son ouverture (4e sortie de la sélection du menu), trois `ui-table` aux mêmes colonnes (`icon` html, `label`, `detail`, `value`) précédés d'un titre, remplis l'un après l'autre (« Chargement… » d'abord). **À vérifier** : outil `list_problems` (alertes, piles faibles, entités muettes avec leur durée, scènes en erreur). **Résumé du jour** : comme le résumé Telegram (min / max des sondes extérieures de la page Energie dans InfluxDB, prévision du lendemain, énergie du jour de `common - energy - day`, autosuffisance). **Services** : MQTT (hôte, port, topic, jamais le mot de passe), sources (`list_sources` : appareils, entités, muettes, démarrage annoncé), miroir Home Assistant (dernier passage), Telegram (comptes liés, heure du résumé), nombre de clés MCP. Textes : dictionnaire `config` (`status_*`) et libellés de `telegram`.
* Lien d'export : jeton aléatoire de 64 caractères (`crypto`), à usage unique, valable 5 minutes.


## Photos des caméras

Groupe `room - snapshot` de l'onglet `room` : photo rafraîchie des caméras, générique pour toute source qui annonce `snapshot` dans la discovery d'une entité. Pas de vidéo, pas d'image dans MQTT, aucun module npm, aucune route HTTP.

* **Carte** : `ui-template` `room - snapshot - picture` dans `ui - group - room - detail`, juste après l'ancienne caméra (ordre 2). Une carte par adresse distincte parmi les entités visibles (`hidden` à 0) de la pièce, nom de l'appareil (`parent`), à défaut celui de l'entité ; triées par nom.
* **Récupération côté serveur** : le navigateur ne reçoit jamais l'adresse (clé courte calculée à partir de l'adresse). Node-RED la lit avec un nœud `http request` (`Authorization: Bearer DKNR_SNAPSHOT_TOKEN` si la variable n'est pas vide, délai 8 s) et envoie l'image en `data:image/...;base64` par le tableau de bord, à chaque onglet séparément (`msg._client`, jamais à tous ; `storeOutMessages` coupé : rien n'est gardé ni rejoué). Types acceptés : JPEG, PNG, WebP, GIF (en-tête ou premiers octets), 3 Mo au plus.
* **Qui regarde** : le widget envoie `first` à l'affichage et quand l'onglet redevient visible, `watch` toutes les 5 s tant que l'onglet est visible, `hide` quand il est caché, `leave` quand la page est quittée. Un onglet sans nouvelles depuis 15 s est oublié. Le choix d'une autre pièce (lien `room - select`) met à jour les cartes d'un onglet qui regarde déjà. Fonction `watch` : session ouverte et `room.view` vérifiés à chaque message, cartes renvoyées quand elles changent.
* **Rafraîchissement** : inject 5 s → `tick` : une demande par adresse regardée par au moins un onglet ; `fetch` n'en lance qu'une à la fois par adresse (verrou de 15 s au plus) et pas deux dans la même seconde ; le résultat part à tous les onglets qui la regardent. Une nouvelle carte est demandée tout de suite.
* **Erreur** (source injoignable, 401, 503, pas une image) : `{ type: 'error', time }` avec l'heure de la dernière photo réussie ; le navigateur garde la dernière image en grisé avec « Dernière photo à … », ou « Photo indisponible ». Le statut du nœud `result` donne le code et l'heure (éditeur seulement). Le catch `silence` évite une erreur dans les logs toutes les 5 s quand une source est arrêtée.
* **Mémoire** : contexte flow `snapshot` (stockage `memoryOnly`) : `watch` (onglet → client, adresses, dernière nouvelle) et `url` (adresse → clé, demande en cours, heure de la dernière photo réussie). Aucune image gardée.
* **Accès** : `room.view` (visitor), aucune action.
* Dictionnaire `room` : `snapshot_last`, `snapshot_none`.


## Direct d'une caméra (go2rtc)

Type `go2rtc` de la caméra d'une pièce (`room.camera[<pièce>]`, à côté de `reolinksnap`) : le direct est servi par [go2rtc](https://github.com/AlexxIT/go2rtc), conteneur à part (WebRTC, MSE à défaut, aucun réencodage). DKNR Domotic n'affiche que sa page `stream.html` dans un `iframe`, à la demande. Pas de proxy du flux par Node-RED, aucun module npm, aucune route HTTP.

* **Réglage** (menu Caméra de la pièce, `room.camera`, admin) : `type` `go2rtc` (« Direct go2rtc »), `ip` = adresse de go2rtc `http(s)://hôte[:port]` (un chemin est admis, sans `?` ni `#`), `token` = nom du flux ; `login` et `pass` ne servent pas. À l'enregistrement (`data` du formulaire) : espaces et `/` finaux retirés, `ip` doit commencer par `http://` ou `https://` sans espace, guillemet, `<`, `>`, `?`, `#` ni `\`, `token` en lettres, chiffres, `_` et `-` ; sinon notice `camera_go2rtc_invalid` et rien n'est enregistré. Les libellés `ip` / `token` deviennent « Adresse go2rtc » / « Nom du flux » quand le type enregistré est `go2rtc` ; une ligne d'aide (`room - camera - help`, 3e sortie du nœud data du formulaire) est toujours affichée sous le formulaire.
* **Carte** : `ui-template` `room - live - player` (groupe `room - live`) dans `ui - group - room - detail`, ordre 1 comme l'ancienne caméra (`room - camera - picture`), placé juste après elle. Bouton « Voir le direct » / « Fermer » ; l'`iframe` (16:9, largeur de la carte, `allow="autoplay; fullscreen"`, `referrerpolicy="no-referrer"`) n'existe qu'après le clic.
* **Échanges** : le widget envoie `{ live: 'state' }` à l'affichage et quand l'onglet redevient visible, `{ live: 'open' }` au clic. Le choix d'une pièce (lien `room - select`) et l'enregistrement de la caméra (lien `room - camera`) envoient aussi un `state`. La fonction `live` vérifie `room.live` puis construit l'adresse `<ip>/stream.html?src=<token>&mode=webrtc,mse` **à partir de la configuration de la pièce seulement** (rien ne vient du navigateur, le format est revérifié) et répond au seul onglet demandeur (`msg._client`, `storeOutMessages` et `resendOnRefresh` coupés) : `{ type: 'state', show, open, close }` (bouton affiché ou non, ferme le direct) ou `{ type: 'open', src }`.
* **Arrêt** : Fermer, onglet caché (`visibilitychange`), page quittée (`unmounted`), changement de pièce ou carte plus affichée (contrôle toutes les 2 s) retirent l'`iframe`, ce qui coupe le flux. Aucun état côté serveur.
* **Accès** : `room.live` (kid) pour voir le bouton et le direct ; `room.camera` (admin) reste le réglage seul (entrée du menu, formulaire, enregistrement). La photo `reolinksnap` n'a pas de contrôle de niveau propre (qui voit la pièce la voit), inchangé.
* **Sécurité** : le navigateur charge go2rtc directement ; les niveaux de DKNR Domotic décident seulement qui voit le bouton. go2rtc doit être derrière un proxy HTTPS joignable seulement depuis le réseau local ou le VPN (et en HTTPS si le tableau de bord l'est, sinon l'iframe est bloquée en contenu mixte).
* Dictionnaire `room` : `camera_go2rtc`, `cameraip_go2rtc`, `cameratoken_go2rtc`, `camera_help`, `camera_go2rtc_invalid`, `live_open`, `live_close`.


## Serveur MCP

dknr-domotic expose un serveur [MCP](https://modelcontextprotocol.io) pour qu'un assistant (Claude...) lise l'installation : pièces, entités, historique, scènes et leur débogage. Son but est le **diagnostic** et l'aide au développement (voir la vraie installation sans publier ses noms sur GitHub), pas le pilotage de la maison, qui reste au tableau de bord, aux scènes, à dknr-alexa et à dknr-voice.

### Accès réseau

* Point d'entrée `POST /mcp` sur le port de Node-RED (`http://<ip>:1880/mcp`), onglet `mcp` du flow. `GET /mcp` répond 405 (pas de flux SSE).
* Le serveur reste **sur le réseau local** : rien n'est ouvert vers l'extérieur. Un connecteur ajouté dans les réglages de claude.ai est appelé depuis internet et n'est donc pas la cible. On le déclare en local, dans l'app Claude desktop d'un PC du réseau (passerelle `mcp-remote` vers l'URL HTTP), ou dans Claude Code sur le réseau local (`claude mcp add --transport http dknr http://<ip>:1880/mcp --header "x-api-key: <clé>"`).
* Si la domotique est un jour ouverte vers l'extérieur, `/mcp` doit passer derrière le proxy réseau prévu (HTTPS), comme le tableau de bord.

### Clé et droits

* Une clé par utilisateur, créée et retirée par l'utilisateur lui-même dans la page **Authentification** une fois connecté (action `auth.mcp`, niveau minimal `parent`). La clé (`dknr_` + 43 caractères aléatoires, `crypto`) n'est affichée qu'une fois ; seule son empreinte SHA-256 est gardée dans `auth[<login>].mcp` (`{ hash, time }`), donc dans `/data/backup/user.json` (relu au démarrage, `common - user - read` conserve `mcp`, y compris pour `admin`).
* Envoyée dans l'en-tête `x-api-key` (ou `Authorization: Bearer <clé>`). Sans clé valide : 401.
* **Aucun passe-droit** : la clé donne le login, et le niveau est relu à chaque requête dans `auth` (un compte supprimé ou dont la clé est retirée perd l'accès aussitôt). Chaque outil vérifie ses clés d'accès par `common - user - access`, avec les mêmes clés que les pages (`msg.hmi` construit avec le login et le niveau de la clé).
* Jamais exposés : comptes, sessions, configuration MQTT (mot de passe), jetons.

### Protocole

* JSON-RPC 2.0 sur HTTP (transport « Streamable HTTP » de MCP, réponses JSON simples, sans session ni SSE). Méthodes : `initialize` (renvoie la version du protocole demandée si elle est connue), `ping`, `tools/list`, `tools/call` ; une notification (sans `id`) reçoit 202. Lot (tableau) accepté.
* Résultat d'un outil : `content` texte contenant du JSON ; erreur d'outil : `isError: true` avec le message (refus d'accès compris).
* Les outils sont dans le link call `common - house - tool` (onglet `common`), partagé avec Telegram : `msg.hmi` (login), `msg.tool` (nom, vide pour la liste), `msg.arguments` ; réponse dans `msg.payload`, ou `msg.tool_error` (refus d'accès compris) et `msg.tool_internal` (erreur inattendue). L'onglet `mcp` ne garde que l'authentification et JSON-RPC.
* Historique : link call `common - house - influxdb` (nœud `influxdb in`), limité à 7 jours et 300 points environ (fenêtre d'agrégation calculée).
* Débogage d'une scène : link call `common - scene - summary` (le résumé des échecs est dans le contexte flow de l'onglet `common`), qui rend aussi l'heure du dernier ordre réussi (`msg.routine`).

### Outils (lecture seule)

| Outil | Contenu | Clé d'accès |
|---|---|---|
| `get_house` | version, nombres de pièces / entités / scènes, modes et capteurs de la source `dknr` (sans la latitude ni la longitude : position de la maison, jamais envoyée) | `room.view` |
| `list_rooms` | pièces (id, nom, extérieure, nombre d'entités visibles) | `room.view` |
| `list_sources` | sources (discovery, démarrage annoncé), nombre d'appareils et d'entités | `room.view` |
| `list_entities` | filtres pièce, source, élément, texte ; entités cachées ou bloquées avec `include_hidden` | `room.view` (+ `entity.view` pour les cachées) |
| `get_entity` | entité, discovery, options, scènes qui la pilotent ou qu'elle déclenche | `room.view` (+ `entity.view` si cachée) |
| `get_history` | valeurs InfluxDB des dernières heures (1 à 168), agrégées, ou chaque changement avec `raw` (500 au plus) | `room.view` |
| `list_problems` | sources qui redémarrent en boucle (3 démarrages ou plus en 1 h, `restart`) ou bloquées au démarrage (annoncées depuis plus de 5 min, `stuck`) ; entités muettes (règle de la page des pièces : 48 h, 1 h pour une puissance non nulle hors commande ; sans les télécommandes, qui ne publient qu'à l'appui), batteries à 15 % ou moins (sans la source de la batterie choisie dans la page Energie : stockage domestique, pas une pile), alertes actives, anomalies de scène : dernier passage arrêté sur « not found », « error » ou « invalid », scène sans déclencheur. Les arrêts normaux (valeur inchangée, entrée entre les deux seuils, pas de sortie pour cette entrée, pas de mode `dknr` pour l'élément, thermostat atteint, scène désactivée) n'y sont pas : le résumé garde chaque passage qui n'envoie rien | `room.view` (scènes : `scene.view`) |
| `list_scenes` | scènes (cible, activée, routines actives, déclencheurs, échec gardé) | `scene.view` |
| `get_scene` | scène complète, déclencheurs avec nom et valeur, dernier échec, dernier ordre réussi | `scene.view` |

### Suite prévue

* Commandes (`set_entity`, modes `dknr/command/<x>`) : désactivées par défaut, autorisées par une case dans Configuration (comme le désarmement de dknr-verisure), avec la clé `room.command` de l'utilisateur. Les serrures (`lock`) et l'alarme restent toujours exclues.
* Création de scènes depuis l'assistant, une fois les scènes de l'installation en place.


## Telegram

Bot Telegram dans l'onglet `telegram` : questions sur la maison (lecture seule), alertes et résumé journalier. Pas de docker à part : les comptes, les niveaux et les outils de lecture sont déjà dans dknr-domotic.

### Réseau et variables

* **Long polling** (`getUpdates`, 50 s) avec des nœuds `http request` : uniquement des appels sortants vers `api.telegram.org`, ni webhook ni HTTPS entrant. Aucune dépendance npm en plus.
* `DKNR_TELEGRAM_TOKEN` : jeton du bot ; vide ou absent, tout Telegram est désactivé (rien ne tourne). Un jeton ne sert qu'à un conteneur (sinon 409 de Telegram).
* `DKNR_TELEGRAM_ID` : numéro de chat du compte `admin`, appliqué à chaque démarrage (voir Utilisateurs).
* `DKNR_TELEGRAM_SUMMARY` : heure du résumé (`hh:mm`, `20:00` par défaut, `off` pour aucun).

### Comptes liés

* Un compte est lié quand son champ `telegram` (formulaire utilisateur de Configuration, ou `DKNR_TELEGRAM_ID` pour `admin`) contient un numéro de chat. Un chat inconnu n'a aucune réponse, sauf un chat privé qui reçoit son numéro (une fois par heure au plus) pour le donner à l'administrateur. Un groupe peut être lié à un compte : tout le groupe a alors les droits de ce compte.
* Un compte lié reçoit tout (alertes, résumé). Les questions passent par `common - house - tool` avec le login du compte : mêmes clés d'accès que les pages et le MCP (un enfant ne voit pas les scènes, par exemple).
* Textes français et anglais enregistrés par `telegram - boot` (dictionnaire `telegram`), langue du compte.

### Flow

* `telegram - bot` : `start` (jeton, menu des commandes `setMyCommands` en anglais et en français, identifiant de boucle qui arrête une ancienne boucle au redéploiement), `poll`, `updates` (offset gardé dans le contexte `file`, messages de plus de 10 minutes ignorés), nouvel essai après 30 s en cas d'erreur.
* `telegram - message` : `command`. Commandes anglaises et françaises (`/house` `/maison`, `/rooms` `/pieces`, `/room` `/piece`, `/search` `/cherche`, `/problems` `/problemes`, `/scenes`, `/summary` `/resume`, `/help` `/aide`) ; un texte sans commande est une pièce (nom ou identifiant, sans casse ni accents) ou à défaut une recherche. Valeurs affichées comme dans les pièces (allumé / éteint, ouvert / fermé, options des enum). 60 lignes au plus.
* `telegram - send` : `msg.chat` (ou `all` : tous les comptes liés) et `msg.text` en HTML, coupé en messages de 4000 caractères, 1 message par seconde ; `msg.api` et `msg.body` pour un autre appel.
* `telegram - watch` (chaque minute, 5 minutes après le démarrage) : résumé à l'heure prévue (une fois par jour, date gardée dans le contexte `file`) et alertes.
* `telegram - summary` (link call, `msg.lang` → `msg.text`) : températures min / max de la veille des sondes extérieures choisies dans la page Energie (InfluxDB, de minuit à minuit), prévision du lendemain (OpenWeatherMap, si réglé), énergie de la veille (`common - energy - day`, colonne hier, autosuffisance : le résumé part en cours de journée, aujourd'hui serait incomplet) et ce qui reste à vérifier.

### Alertes

* Problèmes = outil `list_problems` lu en `admin` : alertes actives (dont les entités de défaut des sources), sources qui redémarrent en boucle ou bloquées au démarrage, piles faibles, entités muettes, anomalies de scène. Clé par problème (`alert:<uid>`, `battery:<uid>`, `silent:<uid>`, `scene:<cible>:<routines>`).
* Problèmes connus gardés dans le contexte `file` : pas de rafale au redémarrage. Au tout premier passage, rien n'est envoyé (état de départ).
* Un message par passage (nouveaux, puis résolus), 30 lignes au plus par partie. Un problème n'est « résolu » qu'après une absence de 2 minutes (alerte), 10 minutes (muet, scène) ou 6 heures (pile), pour éviter les va-et-vient.
* Rien pendant le démarrage (`boot` / `stop`).

### Suite possible

* Commandes de pilotage, désactivées par défaut comme pour le MCP (serrures et alarme toujours exclues).
* Evénements du calendrier du lendemain (poubelles, anniversaires) dans le résumé.


## Home Assistant

Miroir de l'installation dans Home Assistant, onglet `homeassistant` (nœud `mirror`).

### Principe

* Source interne `dknr` : si le topic Home Assistant de la configuration MQTT est rempli, `common - dknr` (nœud `publish`, au démarrage et à l'enregistrement de la configuration MQTT) publie sa discovery Home Assistant comme une source dknr-xxx : appareil `DKNR Domotic`, `unique_id` `dknr_dknr_<parent>_<entité>`, topic `<ha>/<type>/dknr/<parent>_<entité>/config`. Commandes enum = `select` (libellés du dictionnaire `option_dknr` dans la langue du compte `admin`, à défaut ceux de `common - dknr - data` ; clé ↔ libellé par templates), heures = `text` (`hh:mm`), capteurs = `sensor` (catégorie diagnostic, sauf la puissance de la maison, `power` en W). Latitude et longitude jamais publiées. Champ vide = rien (les configs déjà retenues restent sur le broker).
* Chaque source dknr-xxx publie sa propre discovery Home Assistant (`homeassistant/<type>/<source>/<parent>_<entité>/config`, `unique_id` = `dknr_<source>_<parent>_<entité>`), pour rester utilisable avec Home Assistant sans dknr-domotic. dknr-domotic **ne publie rien** sur `homeassistant/` : deux éditeurs retenus sur les mêmes topics donneraient des doublons ou des bascules.
* dknr-domotic passe par l'**API WebSocket** de Home Assistant (`/api/websocket`) et retrouve chaque entité par son `unique_id` (uid DKNR, `/` remplacé par `_`, plateforme `mqtt`). Les entités sans discovery Home Assistant dans leur source (source `dknr`, types non déclarés) sont ignorées.
* Recopié : zone = pièce (zone cherchée par nom, sans casse, créée si absente ; préfixe `> ` retiré), nom (nom DKNR, vide = nom d'origine), masquage (`hidden_by: user` si l'entité est cachée ou bloquée ; démasquée seulement si le masquage vient de `user`, jamais de `disabled_by`), étiquette de l'élément (libellé `option_element` dans la langue du compte `admin`, créée si absente). Les étiquettes dont le nom est celui d'un élément sont gérées par dknr-domotic, les autres étiquettes de l'entité sont conservées.
* Doublons : un `unique_id` n'est unique que par type d'entité ; quand une source a changé le type d'une entité, l'ancienne reste dans Home Assistant (indisponible) à côté de la nouvelle. Pour un même uid, seule l'entité qui a un état (pas `unavailable`), la plus récemment modifiée d'abord, est recopiée ; les autres sont masquées, sans zone ni étiquette d'élément (compteur `duplicates`). Les supprimer reste à faire à la main dans Home Assistant, et sur le broker s'il en garde l'ancien topic de config retenu.
* Seules les différences sont envoyées (`config/entity_registry/update`, par lots de 20). Rien n'est jamais supprimé, ni zone, ni étiquette, ni entité.

### Réglages et fonctionnement

* `DKNR_HA_URL` (`http://<ip>:8123`, `ws://` accepté) et `DKNR_HA_TOKEN` (jeton longue durée) ; l'un des deux vide = désactivé.
* WebSocket natif de Node.js, donné aux fonctions par `functionGlobalContext` (`data/settings.js`) : aucune dépendance npm.
* Inject 60 s après le démarrage puis toutes les 5 minutes ; un seul passage à la fois (`running` dans le contexte du nœud). Résultat dans le statut du nœud, dans les logs quand quelque chose change, et dans le contexte global `homeassistant` (mémoire, lu par l'état de la maison de Configuration ; `matched`, `duplicates`, `updated`, `areas_created`, `labels_created`, `errors`, `error`).
* Les noms : les entités MQTT de Home Assistant ont `has_entity_name`, le nom affiché peut donc être précédé du nom de l'appareil de la source selon la carte.


## Dépôt d'état

Onglet `status` : toutes les 30 minutes (premier envoi 6 minutes après le démarrage), le flow appelle l'outil `list_problems` en `admin` (`common - house - tool`, comme le résumé Telegram) et envoie le résultat en `POST` JSON à `DKNR_STATUS_URL`, avec `Authorization: Bearer DKNR_STATUS_TOKEN`. Vide ou absent : rien ne part (statut `off`). Adresse en https seulement (http accepté pour localhost, pour les essais). Les pièces sont envoyées par leur nom ; seules les entités visibles sont listées (comme l'outil). Le service extérieur garde le dernier état (Memento : `/api/status/<source>`, jeton créé dans sa page Sécurité, lu par Claude avec l'outil MCP `house_status`). Choix : la maison appelle, aucun accès entrant, en accord avec le serveur MCP limité au réseau local.

## Pistes et points ouverts

* Délestage des thermostats quand la puissance dépasse l'abonnement (`temperature_duration_offloading` déjà prévu, non utilisé).
* Ordre en attente des volets sans expiration (à revoir si un cas gênant apparaît).
* Projet lié en conception : dknr-alexa (voir son `docs/CONCEPTION.md`).
