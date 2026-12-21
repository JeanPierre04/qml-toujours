# QML toujours — version bêta

Trois programmes pour MetaTrader 5 qui repèrent les QML (Quasimodo) à partir de la structure de marché de l'indicateur TradingView [Smart Money Concepts (SMC) [LuxAlgo]](https://www.tradingview.com/script/CnB3fSph/), porté en MQL5. Ce kit contient les programmes compilés, sans leurs sources.

| Programme | Version | Rôle |
|---|---|---|
| `SMC_MTF_EA` | 1.14 | Expert Advisor (EA). Structure SMC et QML sur trois unités de temps (UT) à la fois : dessin sur le graphique, tableau de bord, alertes par popup MT5 et Telegram. |
| `SMC_QML_Scanner` | 1.71 | EA. Tableau des QML actifs des 28 paires des 8 grandes devises et de l'or (XAUUSD), ou des indices Volatility et Jump sur un compte Deriv, de D1 à M1 ; hors Deriv, un filtre de session et la prochaine news économique majeure de chaque paire. Un carré passe à l'orange quand le prix approche de sa zone, et un clic sur un QML ouvre son graphique. |
| `SMC_MultiBroker` | 1.01 | Service MT5 : quand le compte change de courtier, les graphiques des deux EA le suivent. |

Ce sont des outils d'analyse : **ils ne passent aucun ordre**. Ils marquent les QML ; juger le setup reste l'affaire du trader.

## Version bêta

Cette version est valable jusqu'au **31/01/2027 inclus**, à l'heure du serveur de votre courtier. Ensuite, chaque EA se retire de son graphique et le service s'arrête, chacun avec une alerte : une par graphique, une pour le service. Au démarrage, le journal Experts rappelle la date :

```
SMC_QML_Scanner : version bêta, valable jusqu'au 31/01/2027 inclus (heure du serveur).
```

## Le QML détecté

Énoncé pour un QML baissier (zone de vente) ; le QML haussier (zone d'achat) est son miroir.

1. **Épaule gauche** : un pivot haut. **Creux** : le pivot bas qui la suit.
2. **Tête** : après le creux, une bougie clôture au-dessus du haut de l'épaule.
3. **Formation** : une bougie clôture sous le creux (cassure de structure), et sous la zone.
4. **Zone** : la mèche de l'épaule gauche, du haut de son corps à son plus haut.
5. **Fin** : le QML reste actif jusqu'au premier contact du prix avec sa zone. Au plus 5 QML actifs par portée et par sens : un 6e fait sortir le plus ancien.

Deux portées : **swing**, ou externe (pivots de 50 bougies), et **interne** (pivots de 5 bougies). Le détecteur ne classe pas les QML (QMR, QMC, QMM) et n'applique aucun filtre de confluence.

## Installation

Il faut MetaTrader 5 pour Windows, à jour. Les programmes ont été essayés sur des comptes Exness, OANDA et Deriv.

1. Télécharger le kit : sur sa page GitHub, bouton **Code** → **Download ZIP**, puis extraire le fichier.
2. Dans MetaTrader 5 : Fichier → « Ouvert Dossier des Données » (Ctrl+Maj+D).
3. Copier le dossier `MQL5` du kit dans ce dossier de données, en acceptant de fusionner les dossiers. Chaque fichier y trouve sa place :
   - `MQL5\Experts\SMC_MTF\` : `SMC_MTF_EA` et `SMC_QML_Scanner` ;
   - `MQL5\Services\SMC_MTF\` : `SMC_MultiBroker` ;
   - `MQL5\Profiles\Templates\` : `SMC_MTF.tpl`, le modèle avec lequel le scanner ouvre ses graphiques.
4. Dans le Navigateur (Ctrl+N) : clic droit → Actualiser. Les deux EA apparaissent sous Expert Advisors → `SMC_MTF`, le service sous Services → `SMC_MTF`.
5. Outils → Options → Expert Advisors : cocher « Autoriser WebRequest pour les URL listées » et ajouter `https://nfs.faireconomy.media`, pour les news du scanner. Pour Telegram, ajouter aussi `https://api.telegram.org` (voir « Alertes Telegram »).

Garder ces dossiers tels quels : le modèle cherche `SMC_MTF_EA` dans `Experts\SMC_MTF`, et le scanner cherche le modèle dans `Profiles\Templates`.

## SMC_MTF_EA

Poser `SMC_MTF_EA` sur un graphique. Il suit trois UT, choisies par le paramètre **Mode** :

| Mode | HTF | MTF | LTF |
|---|---|---|---|
| Swing | D1 | H4 | H1 |
| Day trading (par défaut) | D1 | H1 | M15 |
| Scalping | M15 | M5 | M1 |
| Custom | au choix | au choix | au choix |

- **Graphique.** Sur l'UT du graphique, il dessine les BOS/CHoCH, la liquidité, les sweeps, les niveaux de période (PDH/PDL, PWH/PWL…) et les zones QML. Mode de dessin **Historical** (tout l'historique, 500 objets au plus) ou **Present** (dernières cassures, niveaux et QML actifs, sweeps récents). Dans les deux modes, une fois coché, « BOS/CHoCH : seulement les derniers » (coupé par défaut) montre pour chaque portée les derniers BOS (« Nombre de BOS gardés » : 5 par défaut, de 0 à 50) et le dernier CHoCH : en Historical à la place de tout l'historique, en Present à la place de la dernière cassure de chaque sens.
- **Tableau de bord.** Une ligne par UT : tendance swing et interne, dernier BOS/CHoCH swing, dernier sweep, POI la plus proche (Order Block ou FVG) et QML le plus proche, avec leur distance en ATR.
- **Alertes.** À la clôture de la bougie : BOS/CHoCH swing, sweeps de liquidité, formation d'un QML et premier retour du prix dans sa zone. Chaque alerte se règle par UT dans le groupe « Alertes ». Elles partent par popup MT5 et par Telegram.

Les longueurs de pivots (« Longueur swing » : 50, « Longueur interne » : 5) et les « Bougies de démarrage par UT » (2000) se règlent dans les groupes « Structure » et « Historique ».

### Alertes Telegram (facultatif)

1. Créer un bot Telegram ; relever son jeton et l'identifiant du chat qui recevra les alertes.
2. Créer le fichier `MQL5\Files\SMC_telegram.env`, en UTF-8 :
   ```
   TELEGRAM_BOT_TOKEN=<jeton du bot>
   TELEGRAM_CHAT_ID=<identifiant du chat>
   ```
3. Outils → Options → Expert Advisors : ajouter `https://api.telegram.org` aux URL autorisées pour WebRequest.
4. Pour vérifier l'envoi, activer « Message de test Telegram au démarrage ».

Si le fichier manque ou est incomplet, Telegram se coupe et le journal Experts dit pourquoi. Le jeton n'apparaît jamais dans le journal. `SMC_QML_Scanner` lit le même fichier pour ses notifications (voir « 5. Notifications des contacts »). Ce fichier contient le jeton de votre bot : ne le partagez avec personne.

## SMC_QML_Scanner

### 1. Le modèle des onglets

Le scanner ouvre les graphiques avec le modèle `SMC_MTF.tpl`, fourni dans le kit : `SMC_MTF_EA` en mode Day trading, qui ne dessine que les zones QML, swing et internes (mode Present), sans tableau de bord. Ses alertes ne vont qu'au journal Experts : popup et Telegram y sont coupés. Le scanner notifie lui-même le contact des QML externes (voir « 5. Notifications des contacts »).

Pour changer ce modèle : sur un graphique où `SMC_MTF_EA` tourne avec les réglages voulus, clic droit → Modèles → Sauvegarder Modèle → `SMC_MTF`, qui remplace celui du kit.

- Pour des onglets qui montrent aussi les derniers BOS et le dernier CHoCH : dans le groupe « Dessin (UT du graphique) », cocher en plus « BOS/CHoCH swing » (ou « BOS/CHoCH internes ») et « BOS/CHoCH : seulement les derniers », puis réenregistrer le modèle. Un onglet déjà ouvert garde l'ancien modèle : clic droit → Modèles → `SMC_MTF` pour lui appliquer le nouveau.
- Chaque onglet ouvert par le scanner fait tourner son propre `SMC_MTF_EA`, avec les alertes du modèle : activer la popup ou Telegram dans le modèle les active dans chaque onglet.

### 2. Poser le scanner

Sur un graphique réservé au tableau, poser `SMC_QML_Scanner`. Ses longueurs swing et interne (50 et 5) et son nombre de bougies de démarrage (2000) doivent rester ceux du `SMC_MTF_EA` du modèle : les réglages par défaut des deux sont les mêmes. Il suit 32 symboles au plus :

- **Hors Deriv** : les 28 paires formées de deux des 8 grandes devises (EUR, GBP, AUD, NZD, USD, CAD, CHF, JPY), et XAUUSD. Le scanner les cherche parmi tous les symboles du serveur, à leurs devises et à leur mode de calcul, quel que soit leur nom (`EURUSDm` chez Exness), et ajoute à l'Observation du marché ceux qui n'y sont pas. Les autres symboles de l'Observation ne sont pas suivis. Le tableau suit l'ordre de l'Observation, les paires en approche d'abord (voir « 3. Lire le tableau ») : pour le changer, y déplacer les symboles, puis revalider les paramètres du scanner.
- **Sur un compte Deriv**, reconnu à la société du compte : les indices `Volatility N Index`, `Volatility N (1s) Index` et `Jump N Index` du serveur, nommés en court dans le tableau (`V75`, `V75 (1s)`, `J25`).

Le journal Experts liste les symboles suivis et, s'il y en a, ceux qui manquent au serveur et les doublons (un symbole présent sous plusieurs noms n'est suivi qu'une fois).

### 3. Lire le tableau

- Une ligne par symbole (hors Deriv, seulement ceux de la session de marché, voir plus bas), une colonne par UT cochée : D1, H4, H1, M15, M5 et M1 par défaut. Hors Deriv, la colonne `News` vient avant elles (voir « 6. News majeures »).
- Un carré par QML actif : **vert** pour un QML haussier (achat), **rouge** pour un baissier (vente), le plus récent à gauche. Une marque `+n` signale des QML plus anciens non montrés.
- Au survol d'un carré : symbole, UT, sens et portée ; bornes de la zone ; heure de clôture de la bougie de formation.
- Un carré à fond **orange**, bordé de vert ou de rouge, est **en approche** : le prix (Bid) est à 1 ATR ou moins de sa zone, l'ATR de 200 bougies de l'UT du carré, comme au tableau de bord de `SMC_MTF_EA`. Son infobulle le dit en quatrième ligne. Il redevient vert ou rouge quand l'écart dépasse 1,25 fois cette distance. La paire d'un carré en approche passe en tête du tableau, la dernière entrée tout en haut, et reprend sa place quand plus aucun de ses carrés n'est en approche. Le paramètre « Approche (ATR) », de 0 à 10, règle la distance ; 0 coupe l'approche.
- Les boutons `■ Externes` et `□ Internes` montrent ou cachent chaque portée ; au démarrage, seuls les QML externes (swing) sont montrés.
- Hors Deriv, la ligne sous le titre nomme la session de marché, et le tableau ne garde que ses paires : celles dont une devise est de la session (JPY, AUD, NZD pour l'Asie ; EUR, GBP, CHF pour Londres ; USD, CAD pour New York ; l'or pour Londres et New York). Les sessions sont ouvertes du lundi au vendredi, à l'heure locale de chaque place : Londres et New York de 8 h à 17 h, l'Asie de 8 h à Sydney à 18 h à Tokyo. En mode auto (la ligne finit par `(auto)`), la session suit l'heure GMT de l'ordinateur, heure d'été comprise. Quand deux sessions sont ouvertes ensemble, le tableau ne garde que les paires des deux à la fois : pendant Londres et New York (de 13 h à 17 h GMT en décembre), EURUSD, GBPUSD, USDCHF, EURCAD, GBPCAD, CADCHF et l'or. Sans session ouverte, il les garde toutes. Chaque clic sur la ligne passe au mode suivant : `Session : Asie`, `Session : Londres`, `Session : New York`, `Session : toutes`, puis de nouveau auto ; revalider les paramètres remet le mode auto. Sur Deriv, les indices cotent à toute heure : pas de filtre.
- Plus haut que le graphique, le tableau défile : molette, ou clic sur `▲` / `▼`.
- Au démarrage, le titre compte les moteurs démarrés (`démarrage k/N`), et les cases affichent `…` tant que leurs données ne sont pas prêtes. Si MetaTrader 5 ne connaît pas encore le compte, ou n'a pas encore ses symboles, comme juste après un changement de compte, le titre dit `en attente du compte` ou `en attente des symboles` : le scanner démarre de lui-même dès que MetaTrader 5 connaît le compte et qu'un des symboles cherchés est sur le serveur. Une fois le compte connu, si le scanner ne trouve aucun de ces symboles en 2 minutes, il s'arrête : le reposer une fois MetaTrader 5 connecté.

### 4. Ouvrir un QML

Un clic sur un carré met au premier plan l'onglet du symbole à l'UT de la colonne, ou l'ouvre avec le modèle `SMC_MTF`, puis le place sur le motif du QML, sa zone encadrée. Un clic sur `+n` mène au même onglet.

### 5. Notifications des contacts

Le scanner notifie le contact du prix (Bid) avec la zone d'un QML externe (swing), en M5, M15, H1, H4 et D1 (UT cochées seulement), une fois par QML, même pour un QML que le tableau ne montre pas : par une popup MT5 et par Telegram, avec le fichier `SMC_telegram.env` de `SMC_MTF_EA` (voir « Alertes Telegram »). Le contact se lit chaque seconde ; un contact plus bref est notifié à la clôture de sa bougie, avec sa mèche. De même pour un contact que le scanner n'a pas pu lire au cours : paire alors cachée par le filtre de session, mais revenue au tableau avant la clôture, ou scanner pas encore démarré. En H4 ou en D1, la notification peut alors arriver des heures après le contact. Exemple :

```
SMC_QML_Scanner · EURUSDm · H1 · Contact avec le QML baissier (vente) swing 1.08520–1.08610 · prix 1.08523
```

Rien pour les QML internes ni en M1. Hors Deriv, une paire cachée par le filtre de session n'est pas notifiée. Les paramètres « Popup », « Telegram » et « Fichier Telegram » du groupe « Approche et contacts » règlent les canaux ; popup coupée, le message ne va qu'au journal Experts et à Telegram. Un graphique `SMC_MTF_EA` dont les alertes « QML swing » sont actives envoie aussi le même contact, à la clôture de la bougie : les couper évite ce second message, mais coupe aussi l'alerte de formation de ces QML, que le scanner n'envoie pas.

### 6. News majeures

Hors Deriv, la colonne `News`, à droite du nom de la paire, donne la prochaine news économique majeure sur l'une de ses deux devises : une news rouge du calendrier de [ForexFactory](https://www.forexfactory.com/calendar). L'or suit l'USD.

**Mise en place, une fois.** Outils → Options → Expert Advisors : ajouter `https://nfs.faireconomy.media` aux URL autorisées pour WebRequest. Tant que l'adresse manque, les cases montrent `?` ; une fois ajoutée, la colonne se remplit dans la minute, sans redémarrer le scanner.

| Case | Sens |
|---|---|
| `USD 16:30` | Une news sort dans les 24 h, à l'heure de l'ordinateur. |
| `USD 45 min` | Elle sort dans l'heure. |
| `USD 12 min`, fond rouge | Elle sort dans 30 minutes ou moins. |
| `USD publiée`, fond rouge | Elle est sortie depuis moins de 30 minutes. Un discours, une conférence ou une réunion dit `USD en cours`. |
| `ALL 14:00` | Elle compte pour toutes les paires, comme une réunion de l'OPEP. |
| `—` | Aucune news majeure dans les 24 h. |
| `…` | Le calendrier n'est pas encore lu. |
| `?` | Le calendrier est indisponible : l'infobulle dit pourquoi. |

Au survol d'une case : les news des 24 h, six au plus, avec leur heure, leur devise et leur nom en anglais. Quand une news sort dans l'heure, ou vient de sortir, la notification d'un contact la cite à la fin :

```
SMC_QML_Scanner · EURUSDm · H1 · Contact avec le QML baissier (vente) swing 1.08520–1.08610 · prix 1.08523 · News USD dans 12 min : CPI y/y
```

Tant que la colonne montre `…` ou `?`, la notification finit par ` · News : calendrier indisponible`. Les news ne changent ni l'ordre des lignes, ni le filtre de session, ni les carrés, ni les contacts notifiés.

Le groupe de paramètres « News » retire la colonne (« Colonne des news majeures »), ou règle la couleur du fond rouge (« Couleur des news proches ») et ses durées, de 0 à 240 minutes avant et après la news. Le scanner lit le calendrier une fois par heure, ou toutes les 5 minutes après un échec (chaque minute tant que l'adresse n'est pas autorisée, toutes les heures si le site donne encore la semaine passée), et en garde la dernière liste dans `MQL5\Files\SMC_news.txt` : au démarrage, il la reprend, et n'interroge le site qu'une heure après le téléchargement de cette liste. Si le site ne répond plus, la dernière liste sert jusqu'à la fin de sa semaine. Sur Deriv, pas de colonne : les indices synthétiques ne dépendent pas des news.

### Charge et limites

- Le scanner fait tourner un moteur par symbole et par UT : 174 avec 29 symboles et 6 UT. Le filtre de session n'en retire aucun : il cache des lignes, et les moteurs des paires cachées tournent toujours. Si MetaTrader 5 peine, décocher des UT.
- Il s'utilise en direct : le testeur de stratégie ne gère ni plusieurs onglets ni l'ouverture de graphiques.
- Sur Deriv, l'historique des indices est court au premier démarrage : ouvrir un graphique M5 de l'indice fait venir son historique ; revalider ensuite les paramètres du scanner.
- Le filtre de session suit l'horloge de l'ordinateur : une heure ou un fuseau horaire faux le décale d'autant. Il ne connaît pas les jours fériés.
- En M1, les approches sont fréquentes et brèves : des lignes montent et redescendent souvent. Sur Deriv, sans filtre de session, les 25 indices notifient à toute heure.
- Juste après le démarrage, ou après un changement de paramètres, les paires déjà en approche se rangent dans l'ordre de démarrage des moteurs, les dernières de la liste en haut. Ensuite, chaque paire qui entre en approche passe en tête.
- Approche et contact se lisent au Bid, comme les bougies de MetaTrader 5. Un achat s'exécute à l'Ask, plus haut de l'écart (spread) : l'Ask arrive dans une zone haussière un peu après le Bid.
- Après une coupure (ordinateur en veille, connexion perdue), le scanner ne notifie pas les contacts plus anciens que les deux dernières bougies closes de chaque UT : ils sont périmés. Un QML que le prix a atteint pendant la coupure peut toutefois être notifié au retour, si le prix est encore dans sa zone ou au-delà : le message donne alors le prix du moment.
- Après un redémarrage de MetaTrader 5, un changement de compte, ou un retrait de son graphique, le scanner oublie les QML déjà notifiés : un QML touché pendant la bougie en cours peut être notifié une seconde fois. Un changement de paramètres ne les lui fait pas oublier.
- Les news sont celles que ForexFactory classe rouges, semaine par semaine : une news orange ou une annonce surprise n'y est pas. Les minutes suivent l'horloge de l'ordinateur, et `publiée` l'heure prévue, pas la publication elle-même. Si le site change la forme de son fichier, le journal Experts le dit, sauf pendant une panne qu'il a déjà dite, et la colonne garde la dernière liste jusqu'à la fin de sa semaine, puis montre `?`. S'il change seulement la forme de ses classements, toutes les cases montrent `—`, sans message ; seule une ligne `aucune news majeure cette semaine` au journal, après un lancement de MetaTrader 5, un changement de compte ou le scanner reposé sur son graphique, peut le laisser voir.
- Hors Deriv, colonne des news cochée, le scanner attend la réponse de ce site, 5 secondes au plus, une fois par heure, ou toutes les 5 minutes tant qu'il ne répond pas dans ce délai : pendant ce temps, ni clic ni lecture du prix.

## SMC_MultiBroker

D'un courtier à l'autre, la même paire n'a pas le même nom : `EURUSDm` chez Exness, `EURUSD.sml` chez OANDA. Quand le compte change, MetaTrader 5 ne trouve plus le symbole du graphique ; au bout d'environ 5 minutes, il en retire l'EA. Le service `SMC_MultiBroker` l'évite, pour les graphiques de `SMC_QML_Scanner` et de `SMC_MTF_EA` seulement :

- **d'un courtier forex à un autre**, chaque graphique passe à la même paire sous son nouveau nom, avec son EA, ses réglages et ses tracés ;
- **entre un courtier forex et Deriv**, les graphiques du compte quitté sont rangés, c'est-à-dire enregistrés puis fermés, et ceux du compte rejoint reviennent tels qu'ils étaient.

### Mise en place, une fois

Dans MetaTrader 5 : Navigateur → Services → `SMC_MTF`, clic droit sur `SMC_MultiBroker` → « Ajouter un service », puis OK. Le service démarre, et redémarre ensuite avec MetaTrader 5, sauf s'il a été arrêté à la main. Il n'a aucun paramètre. Un clic droit sur son instance, sous son nom, l'arrête, le relance ou le retire.

Après l'ajout, attendre une minute avant de changer de compte, le temps que le service enregistre les graphiques pour la première fois.

### À l'usage

Changer de compte comme d'habitude ; le service a été essayé entre des comptes Exness, OANDA et Deriv. Une fois MetaTrader 5 connecté, les graphiques suivent : 5 secondes d'attente, puis un graphique par seconde. Le journal Experts donne le bilan :

```
SMC_MultiBroker : Exness-MT5Trial10 → OANDA_Global-Demo-1 : 3 converti(s), 0 rangé(s), 0 ouvert(s).
```

- Un seul profil de graphiques suffit. N'en charger aucun juste avant ni juste après un changement de compte : ses graphiques ne suivraient pas. Attendre d'abord le bilan.
- Le bilan dit ce qui a été fait. Si un graphique n'a pas pu suivre, une popup et le journal le disent, parfois plusieurs minutes après ; arrêter puis relancer le service refait tout le calcul. Si la popup dit qu'un graphique n'a pas pu être enregistré, le disque est sans doute plein : libérer d'abord de la place. Si une popup dit que le service s'arrête, le relancer de même, sauf à la fin de la bêta (voir « Version bêta »). Si aucun symbole n'est reconnu en 2 minutes, seul le journal le dit, et les graphiques restent tels quels.
- Les courtiers forex partagent le même jeu de graphiques : un graphique ajouté ou fermé chez l'un l'est aussi chez les autres. Deriv garde le sien.
- Seuls l'or et les 28 paires sont reconnus d'un nom à l'autre. Un autre symbole (argent, indice boursier, crypto) ne suit que sous le même nom ; sinon son graphique est rangé, et revient dès qu'un compte forex a ce symbole.
- La première fois chez un courtier forex, le service ouvre le scanner seul, sur EURUSD en H1, avec les réglages de celui de Deriv. La première fois sur Deriv, c'est sur `Volatility 75 Index`, avec les réglages du scanner forex. Sans scanner déjà suivi de l'autre côté, il n'ouvre rien.

### Limites

- Les paires sont les mêmes d'un courtier à l'autre, pas les bougies : l'heure du serveur et les cotations changent, donc certains QML aussi, surtout en H4 et en D1.
- Entre forex et Deriv, les graphiques reviennent, mais pas à la même place dans la fenêtre.
- Un trait oblique ou un rectangle peut être décalé de quelques heures quand les deux serveurs n'ont pas la même heure.
- Si la connexion tarde plus de 5 minutes, un réglage fait dans la minute d'avant le changement peut manquer ensuite. Un graphique ouvert dans les 10 secondes d'avant ne suit pas.
- Un tracé fait sur un graphique dont MetaTrader 5 a retiré l'EA ne revient pas avec ce graphique : le service en garde une copie, `copie_1.tpl`, `copie_2.tpl`…, dans `MQL5\Files\SMC_MultiBroker`, et le journal dit laquelle. Si un graphique rangé est rouvert à la main ou par un profil, sans attendre le service, ses anciens réglages et tracés sont aussi gardés dans une copie. Pour revoir une copie, ouvrir un graphique neuf de la même paire, clic droit → Modèles → Charger Modèle, puis choisir le fichier dans ce dossier (Fichier → « Ouvert Dossier des Données », ou Ctrl+Maj+D, montre où il est).
- Dans les 15 minutes qui suivent un démarrage de MetaTrader 5 ou du service, un changement de compte ou un rechargement de la liste des symboles par MetaTrader 5, un EA retiré à la main revient une fois, au bout de 20 secondes. Pour l'enlever, attendre la fin de ces 15 minutes, ou fermer le graphique.
- Les graphiques rangés n'existent plus que dans la mémoire du service, `MQL5\Files\SMC_MultiBroker`. Avant de le retirer, garder un profil de chaque côté :
  1. sur Deriv, Fichier → Profils → Sauvegarder comme → `Deriv`, puis recharger aussitôt le profil habituel, car MetaTrader 5 est passé à la copie ;
  2. une minute plus tard, passer sur un compte forex, attendre le bilan, puis Sauvegarder comme → `Forex` ;
  3. retirer le service, mais garder son dossier : ajouté de nouveau, il rendra les graphiques rangés.

## Vos retours

Pour chaque remarque, noter :

- la date et l'heure du serveur, le courtier, et le type de compte (démo ou réel), sans son numéro ;
- le programme et sa version (tableau en tête de ce guide), la paire et l'UT ;
- ce que vous attendiez, et ce que vous avez vu ;
- si possible, une capture d'écran et les lignes du journal Experts (Boîte à outils, Ctrl+T, onglet Experts).

Les envoyer à la personne qui vous a donné le lien de ce kit.

## Licence

Le moteur est un portage de [Smart Money Concepts (SMC) [LuxAlgo]](https://www.tradingview.com/script/CnB3fSph/), © LuxAlgo, publié sous licence [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Le portage en MQL5 y ajoute le détecteur de QML, le scanner et le service. Ce kit est partagé sous la même licence : citer LuxAlgo, aucun usage commercial, même licence en cas de partage.

## Avertissement

Ces outils sont fournis sans garantie. Un QML signalé n'est pas une recommandation d'achat ou de vente, et le trading comporte un risque de perte en capital.
