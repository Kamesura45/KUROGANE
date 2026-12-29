# ⛩️ KUROGANE 黒鉄

> **« Acier noir » — le Tournoi des Voies.**
> Un runner de course multijoueur en 3D dans le Japon féodal de l'ère Sengoku.
> Incarne **Yasuke**, le samouraï africain d'Oda Nobunaga, et fonce vers le
> torii sacré avant ton rival.

---

## 🎮 Le jeu

- **Une course de 1 920 m** (≈ 75 s) sur 3 lignes, départ 3-2-1-GO, arrivée au torii doré
- **🥷 4 guerriers** au choix, chacun avec son mini-passif
  ([voir l'équilibrage](#-le-roster--un-choix-pas-un-piège))
- **Esquive** : barrières (saute !), barres hautes (glisse !), murs (change de ligne !)
- Toucher un obstacle ne tue pas : tu **trébuches** et perds ta vitesse — le
  perdant est celui qui arrive 2ᵉ
- **⚔️ Combat** : le même swipe sert à bouger ET à frapper — jarres et rivaux.
  Frappe en l'air pour rebondir et enchaîner ([voir le combat](#-le-combat--le-2ᵉ-acte))
- **🏃 Ligne droite & aspiration** : tenir sa voie fait monter la vitesse, et
  se glisser dans le sillage d'un rival tire vers l'avant
  ([voir le calibrage](#-les-deux-vitesses-du-2ᵉ-acte))
- **🧱 Les murs** : saute, colle-toi au bord, et longe la paroi à l'abri des
  obstacles — elle te renvoie en l'air ([voir les murs](#-les-murs-quon-longe))
- **🔥 Sprint final** : sur les 120 derniers mètres, martèle l'écran pour
  accélérer et voler la victoire sur le fil ([voir le calibrage](#-le-sprint-final--départager-sans-refaire-la-course))
- **🚀 Départ canon** : martèle pendant le 3-2-1 — à fond, tu pars directement
  à la vitesse de croisière (≈ 0,3 s de gagnées, toujours moins qu'un
  trébuchement). Le GO est **programmé à la même milliseconde** sur les deux
  téléphones, peu importe le ping
- **⚔️ Salons jusqu'à 10 joueurs** : crée un salon et partage son code, rejoins
  par code ou depuis la liste publique, ou lance une **partie rapide**. Départ
  façon Among Us : chacun se déclare **prêt**, l'hôte lance dès la moitié prête,
  décompte de **6 s** commun ([voir les salons](#-les-salons--jouer-jusquà-10))
- 💬 **Chat de salon** en attendant le départ
- 🏋️ Mode **entraînement solo** contre **1 à 4 rivaux** (voir
  [le roster](#-les-rivaux-dentraînement)), avec record personnel sauvegardé
- ♾️ Mode **course sans fin** : pas de ligne d'arrivée, pas de rivaux. **Cinq
  obstacles encaissés et les flammes te rattrapent** — on marque en mètres
  ([voir le mode](#️-la-course-sans-fin))
- 🏆 **Le classement**, en trois lectures : **Mondial** (le meilleur temps de
  chaque joueur), **Géo** (les meilleurs d'un pays, d'un département ou d'une ville qu'on choisit) et **Récentes** (tes
  dernières courses). Seules les courses **en ligne** entrent au mondial — ce
  sont les seules dont le serveur chronomètre lui-même
  ([voir pourquoi](#-le-classement--pourquoi-le-solo-ny-entre-pas))
- 🟢 **Les pots verts** : très rares (**4 courses sur 5 n'en ont aucun**), deux
  au maximum par course. Ils donnent **1 à 10 Mon**, ou — une fois sur cinq —
  **1 à 6 Jade** ([voir la rareté](#-les-pots-verts))
- 🔇 **Les prénoms en piste** se coupent dans les paramètres : à cinq sur la
  ligne, cinq étiquettes se chevauchent devant les obstacles
- 🌸 **Le cerisier du départ** : pendant le décompte, une **rafale** emporte ses
  pétales vers la droite, avec son **souffle de vent** — un son *synthétisé* à la
  volée ([`src/sfx.ts`](src/sfx.ts)), donc zéro fichier à télécharger
- 💨 **Rideau de vitesse façon animé** : des éclats **triangulaires** effilés
  giclent vers les bords quand on martèle ou qu'on dash
- 👣 **Poussière d'atterrissage** : un petit nuage s'étale au sol quand un
  coureur retombe d'un saut — **tout le monde**, bots et rivaux en ligne compris
- 👻 **La trêve du départ** : pendant les **5 premières secondes**, aucune
  attaque ne passe — ni lame, ni sort, ni portail. Le peloton se déploie
  d'abord. Le serveur applique la même fenêtre : un client trafiqué qui
  enverrait un sort plus tôt est simplement ignoré
- 🧍 **Sur la grille**, pendant le décompte, chacun **attend** — personne ne
  court sur place. Faute de clip « Standing Idle » déposé, la respiration est
  calculée, décalée par coureur pour que la grille ne respire pas à l'unisson
- 🧱 **Sauter depuis la paroi** la lâche aussitôt : elle te renvoie en l'air et
  tu retombes sur ta voie — un seul saut suffit à rentrer sur le terrain

### Contrôles

| Action | Mobile | Clavier |
|---|---|---|
| Changer de ligne | Swipe ⬅️ ➡️ | ← → ou Q D |
| Sauter | Swipe ⬆️ | ↑, Z ou Espace |
| Glisser | Swipe ⬇️ | ↓ ou S |
| 🪂 Plonger en glissade | En l'air, swipe ⬇️ | En l'air, ↓ ou S |
| Lancer le sort | Double-tap | E |
| 🔥 Sprint final | Martèle l'écran | Espace ou clic |

### 🪂 La glissade en plein saut

Le même geste, en l'air, n'est plus le même mouvement : on **plonge**, et la
chute se termine en **glissade de 5 secondes**.

| | au sol | en plein saut |
|---|---|---|
| Durée | 0,55 s × le style du guerrier | **5 s**, pour tout le monde |
| Retombée | — | **63 % plus rapide** qu'une chute libre (mesuré : 0,32 s → 0,12 s depuis 2,18 m) |
| Boîte de collision | réduite | réduite (1,45 m → **0,63 m**) |

**Ce n'est pas une esquive gratuite, c'est un échange.** Couché, tout ce qui
se passe au-dessus de toi te rate — et tout ce qui se franchit par-dessus
devient un mur, puisque tu ne sautes plus. Cinq secondes à pleine vitesse font
une centaine de mètres dans cette posture. **Sauter** te relève avant la fin :
c'est la sortie de secours, et elle est immédiate.

Trois décisions valent d'être dites, parce qu'elles se voient à la manette :

- **La glissade démarre à l'appui, pas à l'atterrissage.** `action()` fait
  passer « glissade » avant « saut », donc le corps s'aplatit dès la touche
  enfoncée. L'armer au contact du sol aurait laissé une demi-seconde sans le
  moindre signe que le geste avait été entendu.
- **Le plongeon reste.** Sans lui, on flotterait cinq secondes en position
  couchée : la manœuvre servirait à esquiver *en l'air* au lieu de plaquer au
  sol. Il faut retomber vite pour que la glissade se joue là où elle a un sens.
- **La durée est PLATE**, sans `fighter.slide`. Ce multiplicateur porterait
  Sasuke (1,6) à huit secondes. Un chiffre annoncé au joueur ne doit pas
  dépendre du guerrier qu'il a pris.

⚠️ **En ligne, le plafond de durée a suivi.** `opponent.ts` bornait une
glissade reçue à 1,5 s — assez pour la glissade au sol, plus pour celle-ci :
un adversaire se serait relevé sous nos yeux pendant qu'il glissait encore chez
lui. Le plafond vaut désormais `SLIDE_AIR`. Il ne protège pas d'un joueur
maladroit mais d'un **client truqué** : une durée envoyée à 9 999 laisserait un
concurrent couché — donc dans une boîte réduite — pour le reste de la course.

#### Le banc

```bash
npm run glissade:test
```

Rien de tout cela ne se vérifie à l'œil : cinq secondes passent vite, la boîte
de collision est invisible, et un corps aplati ne se chronomètre pas en le
regardant. Le banc rejoue les séquences image par image avec le vrai `Player`.

⚠️ Sa première version mesurait le plongeon **dès la deuxième image du saut** :
on était encore à 22 cm du sol, la chute prenait 0,02 s, et le contrôle passait
sans rien prouver — n'importe quoi serait tombé aussi vite de si bas. Il monte
maintenant jusqu'au sommet et compare à une chute libre depuis la même hauteur.

## 🚀 Lancer le jeu

Voir **[DEPLOY.md](DEPLOY.md)** pour toutes les commandes (dev local, jouer
sur téléphone, mise en ligne). Version courte :

```bash
# Terminal 1 : le serveur multi
cd server && npm install && npm run dev

# Terminal 2 : le jeu
npm install && npm run dev     # → http://localhost:5173
```

## 🛠️ La stack

| Brique | Techno | Pourquoi |
|---|---|---|
| 3D | [Three.js](https://threejs.org) | Léger, parfait pour le mobile web |
| Langage | TypeScript + [Vite](https://vite.dev) | Rechargement instantané |
| Multijoueur | [Colyseus 0.17](https://colyseus.io) | Salles, matchmaking, état synchronisé |
| Hébergement | Vercel (jeu) + Railway (serveur) | Gratuit et automatique à chaque push |

## 📁 La structure

```
kurogane/
├── index.html          La page, le HUD (chrono, progression) et les écrans de menu
├── src/
│   ├── main.ts         Le chef d'orchestre : scène 3D, boucle de jeu, états
│   ├── roster.ts       🥷 LA FICHE DES GUERRIERS : look, passifs, fabrique des corps
│   ├── menu.ts         Les écrans : titre, choix du guerrier, options, aide
│   ├── settings.ts     Les réglages gardés sur le téléphone (perso, pseudo, qualité)
│   ├── player.ts       Le coureur : 3 lignes, saut, gravité, glissade, hitbox
│   ├── opponent.ts     Le rival : position reçue du réseau, extrapolée, en fantôme
│   ├── track.ts        La piste : obstacles + rouleaux PLANIFIÉS par graine
│   ├── parchemin.ts    Le catalogue des sorts et tous leurs réglages
│   ├── bot.ts          Les rivaux d'entraînement : esquive scriptée, parchemins
│   ├── scores.ts       🏆 Les meilleurs temps gardés sur l'appareil
│   ├── settings.ts     Les réglages gardés sur le téléphone + l'échelle de qualité
│   ├── oiseaux.ts      🐦 Les volées de la bambouseraie (une volée = un maillage)
│   ├── pays.ts         🌍 Les 194 pays, leurs régions et leurs villes
│   ├── catalogue.ts    🏮 Le banc d'essai : tout ce que le jeu sait fabriquer
│   ├── net.ts          La connexion au serveur : rejoindre, envoyer, recevoir
│   ├── input.ts        Clavier + swipes + double-tap + martèlement du sprint
│   ├── anims.ts        🎞️ Le lecteur des mouvements importés (Mixamo reciblé)
│   ├── anims-cuites.json  Les mouvements, cuits — NE PAS ÉDITER À LA MAIN
│   └── style.css       L'habillage de l'interface
├── dev.html            Le panneau dev : l'entrée des quatre bancs d'essai
├── catalogue.html      Le banc du catalogue (obstacles, jarres, guerriers, bots)
├── animation/          Les .fbx Mixamo déposés (la SOURCE des mouvements)
├── tools/
│   ├── cuire-anims.mjs    La cuisson : .fbx → anims-cuites.json
│   ├── verifier-anims.ts  Le contrôle anatomique des mouvements reciblés
│   └── verifier-infini.ts ♾️ La piste sans fin : coutures, biomes, équité
└── server/
    └── src/
        ├── index.ts    Démarrage du serveur (port 2567) + les routes /api
        ├── classement.ts 🏆 Le classement mondial — écrit par RaceRoom SEUL
        └── RaceRoom.ts  Une salle = 2 joueurs, 1 piste, 1 vainqueur
```

`roster.ts` est la **source de vérité unique** : le menu, le joueur, le rival et
l'aperçu 3D lisent tous la même fiche. Pour ajouter un guerrier, il suffit
d'ajouter une entrée dans `ROSTER` — le reste du jeu suit tout seul.

## ⚡ Ce qu'on ne refabrique pas

Le dessin n'est **pas** le goulot : au pire moment d'une course, la scène ne
compte que **135 meshes visibles**. Ce qui dérivait, c'est autre chose —
mesuré sur une course complète :

| | 240 m | 1 900 m |
|---|---|---|
| matériaux | 27 | **118** |
| géométries | 139 | **318** |

**318 géométries pour 332 meshes** : presque aucun partage. Les objets sont
recyclés dans des réserves, mais chaque nouvelle entrée se taillait ses propres
formes et ses propres matériaux — une jarre née à 1 600 m avait les siens,
identiques à ceux de celle de 200 m.

Les obstacles (trois sortes) et les rouleaux (tous identiques) sont désormais
taillés **une seule fois** : **118 → 71 matériaux**, **318 → 270 géométries**.

> ⚠️ Ce partage n'est possible **que** parce que rien ne mute ces matériaux. Les
> **murs** (dont la couleur suit le biome traversé) et les **auras de jarres**
> (dont l'opacité bat à chaque image) gardent les leurs en propre — les mettre
> en commun ferait déteindre un objet sur tous les autres.

```bash
# Un seul cran (Maxi par défaut)
node --import ./tools/resolveur-ts.mjs tools/mesurer-scene.ts
# Les cinq crans, sur la même course et la même graine — le seul moyen de comparer
node --import ./tools/resolveur-ts.mjs tools/mesurer-scene.ts tous
```

## 🎋 Les plateformes arrêtent — et la bambouseraie en a DEUX

> ⚠️ **HORS COURSE.** La bambouseraie 竹 a été retirée de `BIOMES` : ce qui suit
> décrit un décor qui n'est plus tiré par rien en course. Il reste compilé,
> typé, et son banc le mesure toujours — cf. `## 🎋 La bambouseraie quitte la
> course`.

Une plateforme **pleine** arrête le corps *et* les sorts. La bambouseraie, elle,
bâtit deux radeaux — et c'est la **rampe** qui les sépare :

| | avec rampe | sans rampe |
|---|---|---|
| Flancs | pile de perches jusqu'au sol | **pilotis espacés** |
| Dessous | plein, on n'y passe pas | **on passe** — le seul passage bas |
| Dessus | on court dessus | on court dessus |

La logique est celle du terrain : une plateforme qu'on monte par une pente n'a
pas de tunnel, puisque la rampe emmène en haut et que **personne n'arriverait
jamais dessous**. Y ménager un passage serait un décor sans usage.

Le radeau sur pilotis, lui, est un couloir ouvert à ses deux bouts. D'où une
règle unique, la même pour les **sorts**, les **bots** et le **joueur** :

> **On entre par l'entrée.**

| Par où | Ce qui se passe | Qui le tient |
|---|---|---|
| l'**avant** | on passe — c'est l'entrée | `supportSous`, qui ne heurte pas |
| les **côtés** | refusé, on reste sur sa voie | `flancA`, qui laisse passer au ras du nez |
| le **toit** | refusé, on se cogne | `TUNNEL_HAUT`, le plafond sous le tablier |

C'est une **règle de jeu**, pas une coquetterie. Le drapeau `plateformeAjouree`
dit seulement qu'un biome *sait* bâtir des radeaux ajourés ; c'est `ajouree()`,
dans track.ts, qui le croise avec `rampe === 0`. Et c'est **la même condition**
qui choisit le maillage — impossible qu'un radeau se dessine ouvert tout en se
comportant comme un bloc plein.

> Le pool de plateformes est donc indexé par biome **et** par variante. Sans
> ça, il aurait recyclé un radeau sur pilotis au bout d'une pente.

Sur une course de 1 920 m : **22 plateformes pleines, 5 tunnels**.

Six défauts réparés, tous invisibles au typage :

1. **Les sorts traversaient tout.** Ils ne consultaient que les murs — un kunaï
   passait au travers d'un wagon massif. `premierBarrage` prend désormais le
   plus proche des deux, en un seul endroit pour tout ce qui vole.
2. **Le bambou bloquait.** La collision ignorait le biome et traitait le radeau
   comme plein, fermant le passage que sa propre silhouette promet.
3. **L'armure faisait traverser les plateformes.** L'escalade était conditionnée
   à `armure === 0` — bonne intention (ne pas payer le freinage), mais la
   branche de secours ne traite que les obstacles, et une plateforme n'en est
   pas un. Armure levée, on passait au travers d'un wagon. La géométrie reste de
   la géométrie : on se hisse toujours, c'est le **frein** que l'armure épargne.
4. **On sortait du tunnel PAR LE HAUT.** Rien ne fermait le dessous du tablier :
   un saut à l'intérieur franchissait le seuil des 2,40 m à partir duquel la
   piste considère qu'on est *sur* le plateau, et l'on ressortait sur le toit.
   `TUNNEL_HAUT` (1,90 m) pose désormais un plafond — mesuré, l'apex d'un saut
   tombe de **2,13 m à ciel ouvert à 1,90 m sous le radeau**. Le seuil du toit
   n'est plus jamais atteint. Les deux valeurs se surveillent : le plafond doit
   rester sous `PLATEFORME_H - 0.3`, sinon le trou revient.
5. **Le liseré vermillon couvrait tout le dessus.** Il était un *enfant* du
   plateau, long de `1` en local — or le plateau est étiré à sa longueur, et
   l'enfant suit. L'« arête de 5 cm sur le nez » devenait une bande de 25 m :
   un tapis rouge. Les 5 cm étaient son *épaisseur*, la réduire ne pouvait donc
   rien changer. Il a maintenant **son propre maillage** (`nez`), posé en
   mètres — exactement le traitement déjà réservé à la rampe, et pour la même
   raison.
6. **La boule bleue éclatait DANS la pente.** `premierBarrage` ne connaissait
   que le nez du plateau (`p.d`), alors que la rampe occupe les mètres d'avant
   et monte du sol jusqu'à lui. Le 🔮 portail, qui vole à **1,10 m**, traversait
   donc plusieurs mètres de coin plein avant d'éclater — très loin derrière la
   surface qu'il aurait dû toucher. La rencontre est maintenant **résolue** au
   lieu d'être approximée : la pente vaut `hauteur × (d − début) / rampe`, et
   l'impact tombe là où elle atteint la hauteur de vol. Une boule qui rase le
   sol éclate au **pied** de la rampe, une boule haute presque à son **sommet**
   — c'est la même formule qui donne les deux. Mesuré sur quatre rampes :
   impact 3,5 à 4,6 m avant le nez, tous **sur la pente**.

> **La leçon, deux fois apprise :** ce qui doit garder sa taille en mètres ne
> peut pas être un enfant de ce qu'on étire.
>
> **Et une seconde :** une barrière en PENTE ne peut pas dire où l'on tape sans
> savoir à quelle hauteur on arrive. Un mur est vertical, une rampe non — c'est
> pourquoi `premierBarrage` prend désormais l'altitude du projectile.

```bash
npm run plateformes:test   # 27 plateformes sur une vraie course : 21 arrêtent,
                           # 6 laissent passer dessous, 27 portent sur le dessus
npm run mur:test           # le flanc bloque de côté, la voie est libre au nez
npm run glissade:test      # la glissade au sol (0,55 s) et celle en vol (5 s)
npm run sprint:test        # pendant le sprint, clavier et tactile se taisent
                           # pareil — et la zone est bien vide d'obstacles
npm run bambous:test       # la forêt a un bord ? le couloir est-il libre ? les
                           # cinq crans de qualité gardent-ils leur lisière ?
npm run fuites:test        # le feu ne reprogramme sa rampe qu'en CHANGEANT de
                           # cible, et les cinq scans des plans coûtent 28 µs
npm run image              # ce que la boucle pait HORS Track.update : collisions,
                           # arcs de portail et animations — 37 µs sur 16 667
npm run serveur:test       # un serveur qui dort, qui se réveille, qui refuse :
                           # 21 vérifications, dont « les comptes reviennent seuls »
```

## ⛩️ Le portique et sa forme creuse

Le torii rouge a une boîte de collision qui **épouse sa forme** : deux piliers,
deux traverses, et le grand trou au milieu. Une seule boîte autour du tout
aurait barré la piste entière — on teste donc les quatre pièces séparément. La
charpente est définie **une seule fois**, en données (`TORII_PIECES`), et le
portique comme sa collision se bâtissent à partir de là : bouger une poutre
déplace du même coup ce qui l'arrête.

**Il a fallu le monter de 3 m**, et ce n'est pas décoratif. Ses traverses barrent
*toute* la piste : à leur place d'origine (dessous à 3,50 m), la tête de Yasuke
les heurtait dès un saut au sol (3,57 m) et **Hana s'y écrasait à 4,39 m** —
punie pour sa qualité même. Comme les torii défilent tous les 70 m sans rien
savoir des obstacles tirés au sort, on se serait retrouvé forcé de sauter une
barrière pile sous une traverse.

L'ouverture dégage maintenant le saut le plus ample du jeu (5,99 m, Hana depuis
une paroi) avec **51 cm de garde** — pas le centimètre qu'aurait donné le strict
nécessaire, parce qu'un centimètre n'est pas une marge.

> ⚠️ **À cette hauteur, la collision ne peut pas se déclencher**, et c'est
> assumé : un torii, ça s'enjambe. Elle donne au portique la forme qu'il annonce
> et prendra vie le jour où l'on rapprochera ses piliers — ils sont à 5 cm du
> couloir de course sur mur, une seule valeur à changer pour qu'ils arrêtent
> enfin celui qui longe la paroi.

```bash
npm run torii:test   # aucun saut ne doit heurter le portique, et les 3 voies
                     # plus les 2 couloirs de paroi doivent rester libres
```

## 📈 Ce que coûte vraiment le jeu

```bash
npm run endurance
```

Avant d'optimiser quoi que ce soit, on mesure. Le banc fait courir la VRAIE
piste sur 20 km — un quart d'heure de course sans fin — et relève tout du long :

| distance | µs/image | plan | réserve d'obstacles |
|---|---|---|---|
| 2 km | 46,8 | 333 | 46 |
| 10 km | 3,3 | 1 027 | 63 |
| 20 km | 3,0 | 1 879 | 66 |

**La simulation ne dérive pas** : 3 µs par image après 20 km, contre 46 au
premier palier — et ces 46 sont le temps de chauffe du compilateur, pas une
lenteur. **Les réserves de maillages plafonnent** (46 → 66), donc le recyclage
fait son travail : rien ne fuit vers la mémoire vidéo.

⚠️ **Les plans, eux, grandissent** — 333 → 1 879 entrées — et c'est voulu. Ils
se lisent par un curseur qui avance ; personne ne les reparcourt. Un plan de
2 000 entrées coûte quelques dizaines de kilo-octets et zéro temps de calcul.

### 🖊️ Le HUD ne se réécrit que quand il change

C'est la seule dépense inutile que la mesure ait révélée. Écrire dans le DOM
invalide la mise en page de l'élément — **y compris quand on y remet ce qu'il
portait déjà**. Or le chrono s'affiche au dixième de seconde : il ne peut
changer que 10 fois par seconde, et on l'écrivait 60 fois.

| | écritures utiles | évitées |
|---|---|---|
| chrono | 874 / 5 237 | **83 %** |
| jauge de progression | 1 001 / 5 237 | **81 %** |

(Mesuré sur une course de 1 920 m à 60 images/s, par `npm run endurance`.)

Un cache d'une variable par élément, et non une `Map` : la consulter coûterait
plus cher que l'écriture qu'on évite.

⚠️ **La jauge est arrondie au dixième de pour-cent AVANT la comparaison.** Sans
cet arrondi, elle change à chaque image et le cache ne sauterait jamais rien —
on aurait ajouté un test pour rien. Un dixième de pour-cent sur 200 px de haut
vaut un cinquième de pixel : invisible, et cinq fois moins d'écritures.

⚠️ **Le cache s'oublie à chaque départ** (`oublierHud`). Sans ça il mentirait :
une nouvelle course commence à « 0.0 s », et si la précédente s'était terminée
sur cette valeur on sauterait l'écriture — l'écran garderait le chrono d'avant.

### 🔥 Le feu ne reprogramme pas sa propre rampe

```bash
npm run fuites:test
```

`main.ts:5286` appelle `feuAmbiance()` à **chaque image**, et `main.ts:5272`
rend `enCourse` vrai dès le décompte : la fonction tournait donc dans **tous**
les états du jeu. Or sa dernière ligne posait une consigne sur l'AudioParam de
la nappe — et `setTargetAtTime` ne régle pas un volume, il **dépose un
événement dans la file d'automatisation** du thread audio.

Le son entendu ne changeait pas. La file, elle, ne cessait de grossir.

| segment | images | avant (à plat) | après |
|---|---|---|---|
| accueil, 30 s au silence | 1 800 | 1 800 | **0** |
| décompte + préchauffe | 300 | 300 | **3** |
| course de 1 920 m | 5 237 | 5 237 | **1** |
| retour au menu, 30 s | 1 800 | 1 800 | **0** |
| 20 km de sans fin | 54 546 | 54 546 | **28** |
| **session entière** | **63 683** | 63 683 | **32** |

**Une session sur mille, enfin.** Le correctif tient en une comparaison :
`feuConsigne` retient la valeur **déjà confiée au thread audio**, et on ne
reprogramme que si elle a changé.

⚠️ **Reprogrammer la même cible ne sert à RIEN.** Une exponentielle qui vise
une cible converge seule, quel que soit le moment où on la lance — relancer son
démarrage 60 fois par seconde ne la fait pas converger plus vite, il enchaîne
60 exponentielles vers la même asymptote. Le seul effet mesurable est le coût.
C'est aussi pourquoi la rampe reste juste « même si le jeu perd des images »,
comme le disait déjà le commentaire d'origine : une seule programmation suffit,
et un changement de cible se relance aussitôt.

⚠️ **`feuConsigne` n'est pas une valeur mise en cache à la manière du HUD.**
Si l'appel sort avant de programmer (pas encore de contexte audio), la variable
ne bouge pas — elle ne doit mentir que sur ce qui a **réellement** été remis au
thread. C'est ce qui laisse `prechauffeFeu()` intact : ses deux appels, à 1
puis au niveau voulu, changent tous les deux la consigne.

### 🔬 Un banc de diagnostic, dans le navigateur

```bash
# http://localhost:5173/diagnostic.html      (?auto=1 enchaîne tout seul)
```

`npm run endurance` chronomètre la piste, `npm run image` ce que la boucle paie
à côté — tous deux au pied de node, où il n'y a **ni GPU ni CSS**. Celui-ci
tourne dans le navigateur, sur la machine du joueur : il reconstruit la vraie
scène (caméra 70°, brouillard à 30/85, les deux lumières, la piste avancée de
600 pas) et compare **trois configurations** — celle du jeu, sans antialias, et
sans antialias à 0,7× de résolution.

Relevé sur une machine d'entrée de gamme (GeForce GT 320, ANGLE/Direct3D11,
écran 1 875 × 971 à densité ×1, deux cœurs) :

| configuration | ms/image | images/s |
|---|---|---|
| **A — telle que livrée** (antialias) | **1,8** | 59 |
| B — sans antialias | 2,5 | 59 |
| C — sans antialias, 0,7× | 2,0 | 61 |

**13 336 triangles rendus en 1,8 ms sur les 16,7 d'une image.** Le GPU n'est
pas le goulot, et l'antialias ne l'est pas non plus : les trois relevés tiennent
dans le même broutage (B plus cher que A ne veut rien dire à ±0,7 ms). Aucun
contexte n'a été perdu pendant la mesure.

> ⚠️ **Le banc ne mesure que du WebGL.** Ni le DOM ni le CSS n'y passent — et
> c'est pourtant là que se cachait le coût, cf. la section suivante. Lire
> « 1,8 ms » n'a jamais dit rien d'un `backdrop-filter`.

> ⚠️ **Trois garde-fous, payés chacun par une vraie défaillance.** Chaque
> configuration a **son propre canvas** et son `renderer.dispose()` avant la
> suivante — sinon trois contextes s'empilent et le navigateur en perd lui-même
> un au troisième tour. Un numéro de tour empêche les retours tardifs d'écrire
> dans la configuration suivante. Et deux compteurs (10 s de chauffe, 30 de
> comptage) interrompent un tour où le rendu n'aurait pas lieu : sans eux, une
> mesure en erreur laissait un verdict triumphant.

Depuis les options du jeu, un bouton **« Tester ma machine »** pose une autre
question — « est-ce que ça va tourner chez moi ? » — et y répond en une phrase
(voir plus loin, sous la qualité graphique).

### 🪟 Le menu ne paie plus le flou qu'il fabrique

Le voile des menus pose `backdrop-filter: blur(6px)` **en plein écran**, et le
canvas 3D se redessinait 60 fois par seconde derrière. Or ce filtre ne se
recalcule que si l'image du dessous **bouge** : on lui donnait donc 60 occasions
par seconde de refaire un flou gaussien sur 1 875 × 971, **pour un rendu qu'on
distingue à peine sous 86 % d'opacité**. C'est la dépense qui n'apparaît dans
aucun de nos bancs — elle n'est pas en trois dimensions.

Trois postes, coupés d'un seul garde relu au début de chaque image :

| ce qui ne tourne plus sous un voile | avant |
|---|---|
| `renderer.render()` | 60 images/s fabriquées puis jetées |
| `track.update()` — le décor qui « tourne à vide » | toute la piste promenée |
| `speedEl.style.opacity = '0'` | 60 écritures de style par seconde |

Les voiles sont deux : `#overlay` (les menus) et `#pause`. Le garde est relu à
chaque image, donc il se lève de lui-même au départ d'une course — où
`track.reset()` a de toute façon tiré la piste à neuf — et à la reprise après
pause. La boule reprend exactement là où elle s'était arrêtée.

**En qualité « Fluide » — le cran le plus économique, celui de la machine qui a
besoin de tout ce qui reste — le flou des voiles part** (`html.qualite-basse`,
posée par `applyQuality`, sur `#overlay`, `#pause` et la fiche du tutoriel). Le
voile garde
son opacité : c'est elle qui masque. À 86 %, 92 % et 93 % opaque, le flou n'était
qu'une décoration qu'on payait à chaque image qui bouge dessous.

⚠️ **Le rendu s'arrête aussi pendant la pause**, où le même voile (à 92 %) se
pose sur une scène que `dt = 0` a déjà figée : dessiner derrière ne changerait
que le papier peint.

### Ce qui a été mesuré et laissé tel quel

- **Le nombre de pixels** est déjà plafonné (`applyQuality`), sans ombres.
- **Les collisions** sortent tôt sur la distance avant tout calcul de boîte.
- **La musique** est déjà à 64 kbps et chargée en `preload = 'none'` : ses 15 Mo
  viennent de la durée (10 à 12 minutes par piste), pas de l'encodage.
- **Les allocations de `hitbox()`** — 15 petits objets par image. Les mutualiser
  aurait introduit un état partagé mutable pour un gain que le ramasse-miettes
  générationnel rend nul. On ne paie pas un risque de corruption pour rien.
- **Les deux filtres par image** — `botsEnCourse()` (`b.actif` ne bouge qu'à la
  mise en place, pourtant on refiltre au moins une fois par image) et
  `sprintTaps.filter()`. Chronométré hors ligne, un filtre de cinq entrées fait
  **0,265 µs**, soit **0,0016 % d'une image** à 60 par seconde. Un cache
  demanderait d'être invalidé aux **huit endroits** où `b.actif` change, pour
  gagner une allocation que le ramasse-miettes avale entre deux images. Même
  réponse que pour `hitbox()`, et pour la même raison.
- **L'antialias** — le banc de diagnostic (ci-dessus) le met hors cause sur la
  plus petite carte qu'on ait sous la main : 1,8 ms avec, 2,5 sans, et l'écart
  tient dans le broutage de la mesure. Rien à retirer.
- **Les cinq scans linéaires des plans** (`murA`, `flancA`, `premierBarrage`,
  `murAvale`, et `premierePlateforme` derrière). Chronométrés par
  `npm run fuites:test` sur les plans **réels** d'une piste de 20 km — 1 879
  obstacles, 339 plateformes, 100 murs — les quatre ensemble, **appelés à
  chaque image**, coûtent 28 µs sur 16 667, soit **0,17 % d'une image**. Et
  aucune ne tourne à chaque image : `murA`/`flancA` ne répondent que si le
  coureur est sur une paroi, `premierBarrage` pendant le vol d'un portail,
  `murAvale` à la pose d'une barrière. `supportSous`, elle, tourne bien à tous
  les coups : moins de 1,5 µs. Rien à faire ici — et la mesure le dit.

  Un seul sort du lot : `premierBarrage` à **25,8 µs**, une vingtaine de fois
  `supportSous`, parce qu'elle reparcourt deux plans entiers et appelle
  `biomeDe()` pour chaque plateforme. C'est le seul appel de piste du jeu qui
  vaille un sixième de pour cent d'image — et il y reste largement.

  > ⚠️ **Le banc passe une PASSE DE CHAUFFE avant de chronométrer.** Sans elle,
  > le premier relevé mesure la compilation du JIT : retirée, la passe valait
  > 74 µs puis 30 µs au lancer suivant — un écart de ×2,4 qui n'avait rien à
  > voir avec la piste. Un chiffre qui bouge d'un lancer à l'autre ne peut pas
  > servir de seuil.

- **Ce que la boucle paie à côté de `Track.update`.** Rien de tout cela ne
  passait dans `npm run endurance`, qui ne chronomètre que la piste. Un banc à
  part, `npm run image`, chronomètre ce que `main.ts` appelle **à chaque
  image** par-dessus : les quatre tests de collision (`ramasse`,
  `hits`, `heurteTorii`, `heurteJarre`), les sept arcs tremblés d'un portail,
  et l'animation des cinq coureurs.

  **37 µs sur 16 667, soit 0,22 % d'une image.** Aucun des trois sujets
  n'atteint seul un dixième de pour cent :

  | ce qui est chronométré | µs/image | % de l'image |
  |---|---|---|
  | les 4 tests de collision, sur une vraie course de 3 km | 4,1 | 0,02 % |
  | les 7 arcs d'un portail (`jitterArc`) | 7,0 | 0,04 % |
  | 5 coureurs animés (joueur + 4 bots) | 26 à 28 | 0,16 % |

  Trois suspects historiques, et la mesure acquitte les trois.

  **`Box3.setFromObject`** remonte tout le sous-arbre d'un maillage, et c'est
  cher : **3,4 µs par jarre**. Mais les quatre appels le placent **derrière** un
  filtre sur `|z|` — il ne se paie que pour les deux ou trois objets réellement
  devant le coureur, d'où les 4,1 µs du total. La réserve plafonne à 4 jarres
  (relevé après 5 km), donc il n'y a même pas une longue liste à balayer.
  `casseAuContact`, elle, ne tourne que pendant une frappe
  (`main.ts:2551`) : 0,6 µs.

  **`Object.keys(clip.pistes)`** alloue un tableau de dix chaînes par coureur
  et par image — et coûte **0,04 µs**. Cinq coureurs pendant une seconde de
  jeu, cela fait 13 µs par seconde. L'allocation existe, elle est mesurable, et
  elle est sans conséquence.

  **`poserAuSol()`** force un `updateMatrixWorld(true)` complet par coureur et
  par image — **6 à 7 µs**, le plus gros poste des animations, devant
  `anim.appliquer` (7 à 8 µs). C'est le seul chiffre du tableau qui mérite
  d'être regardé : le rendu va en faire un second, sur la scène entière. Mais
  à 0,04 % d'image pour un coureur, il faudrait une raison indépendante du
  budget pour y toucher.

  > ⚠️ **`jitterArc` ne mesure que le CPU.** Node n'a pas de GPU : le
  > `needsUpdate = true` qui réécrit le tampon en mémoire vidéo ne se fait pas
  > ici. Les 7 µs sont donc une **borne basse** ; le vrai coût est côté
  > graphique, où sept tampons de 18 octets partent à chaque image d'un
  > portail. Ce banc ne peut pas le chiffrer, et il ne prétend pas le faire.

  > ⚠️ **Le relevé est repris trois fois, on garde le meilleur.** Mesuré une
  > seule fois, le peloton d'un coureur rendait 23 µs et celui de cinq 28 µs ;
  > enchaîné sans longue chauffe, le premier rendait 71 µs et le second 52 µs —
  > cinq coureurs *moins chers qu'un*, ce qui n'a aucun sens et ne venait que
  > de la compilation du JIT en cours de mesure.

## 🖥️ Quand la carte lâche la main, le jeu le dit

Le symptôme, rapporté deux fois dans les mêmes termes : **le jeu rame un peu,
puis écran noir, jamais au même moment, la musique devient un grondement.**

C'est la signature d'un **contexte WebGL perdu sans être annoncé**. `three` ne
rattrape pas tout seul : sans écouteur, `renderer.render()` lève une exception
**à chaque image suivante**, sur un canvas qui reste noir. Et quand le
navigateur coupe le contexte, il coupe aussi l'audio — d'où le bruit au lieu de
la musique.

Ce que fait le jeu, dans l'ordre où la panne arrive :

1. **`webglcontextlost` sur le canvas → `preventDefault()`.** Sans cet appel,
   le navigateur ne prépare même pas la restauration : on se prive du seul
   moyen qu'il ait de revenir.
2. **`renduPerdu` arrête le rendu.** Dessiner sur un contexte mort, c'est une
   exception par image, donc un jeu non seulement noir mais inutilisable.
3. **Le son se tait, tout de suite** — `couperLeSon()` suspend le contexte
   audio et pose un drapeau qui bloquera tout `resume()` ultérieur ;
   `Musique.couperTout()` annule la piste voulue et met en pause chaque `<audio>`.
   Un grondement n'est pas une information.
4. **Un écran `.panne-rendu` prend le relais**, avec un bouton qui recharge.
   Mieux vaut une page franche qu'un écran noir muet.

Pour le voir sans attendre une vraie panne : `__sorts.panneRendu()` dans la
console (guichet de développement, absent du build).

⚠️ **Ce qui ne se répare pas là :** cette mécanique *gère* la défaillance, elle
ne l'empêche pas. Le banc de diagnostic dit que le GPU n'est pas saturé
(1,8 ms sur 16,7) — la cause n'est donc pas un rendu trop lourd. Sur la machine
de test, la carte tournait **78 °C sous charge puis 62 °C à vide**, plancher
10 à 15 °C au-dessus du repos normal : le refroidissement, pas le code.

**Deuxième lieu où le contexte pouvait tomber : l'aperçu du vestiaire**, le
second contexte WebGL de la session. `renderer.dispose()` retire **les siens**
et laisse les autres en place — l'écouteur anonyme ajouté à chaque visite du
vestiaire survivait donc à son auteur, déchargeait un renderer mort et mettait à
zéro `preview` *pendant que la visite suivante venait de le recréer*, abandonnant
son renderer sans le libérer. L'écouteur porte désormais un nom, et
`libererPreview()` le détache — **avant** de tester `preview`, puisque la perte
de contexte elle-même a mis le champ à zéro.

## 👻 Le coureur fantôme

Des joueurs voyaient un rival **courir tout seul**, sans personne derrière.

Le serveur fait bien son travail : quand quelqu'un coupe pendant le décompte ou
la course — écran verrouillé, appli en arrière-plan, wifi qui saute — `onDrop`
lui **garde sa place 30 secondes** le temps de revenir. Il reste donc dans la
liste envoyée aux autres, et il le faut : son rang et son chrono l'attendent.

⚠️ **Mais ses positions ne viennent plus.** Et l'avatar ne s'arrête pas pour
autant : l'extrapolation le fait glisser sur sa dernière vitesse connue, tout
droit, pendant une demi-minute.

Le client recevait `connected` **depuis toujours** et ne s'en servait nulle part.
Il suffisait de le lire :

| | avant | après |
|---|---|---|
| L'avatar | glisse tout droit 30 s | `active = false` — ni dessin, ni extrapolation |
| La bulle d'écart | « Rival +3 m » sur un absent | vide |
| Le portail 🔮 | pouvait échanger avec lui | le saute |
| Le rival visé par un sort | pouvait être lui | le saute |

⚠️ **Le rival reste dans la table**, lui. Il compte encore au classement et
reprend sa place telle quelle si le réseau revient.

⚠️ **Le piège de la bulle.** La première correction déplaçait le fantôme au lieu
de l'enlever : en sautant les déconnectés, le calcul ne trouvait plus personne
et... ne réécrivait rien. Le dernier écart connu restait donc affiché. Il faut
vider explicitement — se taire n'efface pas.

### Reproduit et vérifié sur un vrai serveur

Deux clients, un serveur Colyseus local, une course lancée, puis un onglet fermé
net en pleine course :

```
📡 8tBm4z-fp a coupé — place gardée 30 s
```

Côté survivant, la bulle passait de « Rival +0 m … +3 m » à **vide**, à
l'instant de la coupure, et le restait.

## 💬 Un chat par salon

On pouvait entrer dans une partie rapide et y lire **la conversation d'un autre
salon**.

Le serveur n'y était pour rien : `broadcast` ne parle qu'aux clients de SA salle.
C'était le journal côté client, qui n'était vidé qu'à l'ouverture de la LISTE des
salons. Or tous les chemins n'y passaient pas : l'ancien bouton « Partie rapide »
du menu Jouer appelait `onQuick()` directement — donc on tombait dans un salon
avec, sous les yeux, les messages du précédent.

⚠️ **On compare la SALLE, pas le code.** Toutes les parties rapides portent le
code `PUBLIC` : deux salons rapides successifs ont le même code, et le journal
aurait survécu de l'un à l'autre. `LobbyView.salle` porte le `roomId` Colyseus,
unique par salle.

⚠️ **Et c'est `showLobby` qui décide, seul.** Elle est rappelée à CHAQUE
rafraîchissement du salon : vider sans condition effacerait le chat dès que
quelqu'un se déclare prêt. Repartir vers la liste des salons ne vide plus rien —
cela OUBLIE la salle, et la prochaine entrée compte comme neuve.

## 🚧 Le 503 des comptes ne franchissait pas le navigateur

Sans `DATABASE_URL`, le serveur répond franchement `503 comptes indisponibles
(pas de base)`. Mais cette réponse-là écrivait ses en-têtes à la main, **sans
CORS** — le navigateur la bloquait donc, et le joueur voyait une erreur de
politique d'origine qui ne dit rien de la panne réelle.

C'est exactement le cas qui arrive aujourd'hui, base en panne. Le serveur avait
pris soin d'expliquer ce qui n'allait pas, et le message n'atteignait personne.

```
HTTP/1.1 503 Service Unavailable
access-control-allow-origin: http://localhost:5173
{"erreur":"comptes indisponibles (pas de base)"}
```

## 🐛 Ce qui survivait d'une course à l'autre

Trois minuteurs se comparaient au chrono — qui repart à zéro — mais gardaient
la valeur de la course PRÉCÉDENTE. Le « rejouer » de l'écran de fin ne repasse
pas par le menu, donc rien ne les nettoyait.

| | effet | gravité |
|---|---|---|
| `escaladeT` | la course suivante démarre à **16 % de vitesse** pendant 1,12 s | jouabilité |
| `boomFin` | l'explosion du kunai reste à l'écran, **retournée et opaque** | visuel |
| `chaineToastT` | le message « clouté au sol » reste muet | information |

⚠️ **`escaladeT` était le pire, et il se jouait à la manette.** Il multiplie la
vitesse par 0,16. Finir ou quitter dans la seconde qui suit une escalade — le
cas normal en course sans fin, où l'on meurt souvent juste après — et l'on
repartait au ralenti. Le décompte n'y changeait rien : le minuteur ne s'écoule
que dans l'état `course`, jamais pendant le 3-2-1.

⚠️ **`boomFin` faisait pire qu'une rémanence.** Le facteur
`(boomFin - time) / BOOM_DUREE` doit descendre de 1 à 0 ; avec un reste il
valait des dizaines, donc une **échelle négative** et une opacité saturée — une
sphère retournée, opaque, plantée dans le décor.

> La leçon : tout ce qui se compare à `time` doit être remis à zéro là où `time`
> l'est. Les minuteurs de sorts l'étaient tous ; ces trois-là avaient été
> ajoutés plus tard, ailleurs dans le fichier, loin du bloc qui nettoie.

## 🖼️ Le bouton peint

Un bouton porte un **dessin fait à la main** plutôt que du texte : la pause
(休憩).

⚠️ **Il y en a eu quatre.** Jouer (遊ぶ), Course Infinity (無限) et Compte (戦士)
ont été abandonnés et sont revenus au texte. Leurs fichiers ont été retirés de
`public/ui/`, et leurs entrées de la table `ART` — une entrée sans fichier ne
« ne fait rien » : elle déclenche une requête, donc un 404 à chaque ouverture du
jeu, dans la console de quiconque cherchera un vrai problème. Les originaux
restent dans `image/`.

Ce qui suit vaut pour tout dessin qu'on voudrait poser sur un bouton.

### Le fond blanc, et pourquoi il fallait le retirer

Les images sont arrivées avec un **fond blanc opaque**. Le canal alpha était
bien là — toutes en RVBA — mais **aucun pixel ne s'en servait** :

| | pixels transparents | blanc pur opaque |
|---|---|---|
| `pause.png` | 0 % | 23 % |
| `jouer.png` | 0 % | 28 % |
| `infini.png` | 0 % | 18 % |
| `compte.png` | 0 % | 19 % |

Posées telles quelles sur l'interface sombre, elles auraient dessiné quatre
rectangles blancs. D'où [`tools/detourer.mjs`](tools/detourer.mjs), qui lit et
réécrit le PNG (zlib + défiltrage à la main, sans dépendance).

⚠️ **Il ne supprime pas « tout ce qui est blanc ».** C'était le piège, et il
aurait troué les dessins : le parchemin de « Jouer » est gris très clair en son
centre, la plaque de 戦士 aussi. Il part donc des **bords** et se propage de
proche en proche — seul le blanc **relié au bord** disparaît. Vérifié après
coup : le parchemin est identique **au pixel près**.

⚠️ **Et il décompose les bords au lieu de les couper.** Un seuil unique laissait
un liseré pâle tout autour de chaque dessin — les bords sont anticrénelés, donc
faits de pixels mi-fond mi-dessin. Deux seuils : en deçà c'est du fond (alpha
zéro), au-delà c'est du dessin (intact), et entre les deux on remonte à la vraie
couleur par `F = (C − (1−a)·B) / a`.

> Sans cette division, un bord à moitié transparent garderait sa couleur
> **délavée par le blanc** : sur fond sombre il resterait clair, et l'on aurait
> un halo plus discret au lieu de pas de halo. Rendre le pixel translucide ne
> suffit pas — il faut lui rendre sa couleur.

Mesuré après : **0 pixel blanc** sur les bords des quatre.

### Un fichier absent ne casse rien

`menu.ts` **charge l'image avant de la poser**. C'est tout l'intérêt de passer
par du JavaScript plutôt qu'un `background-image` en CSS : un fichier manquant,
mal nommé ou pas encore déployé laisserait sinon un bouton **sans fond et sans
texte** — donc invisible. On ne pourrait plus ni lancer une partie, ni sortir
d'une pause. Tant que le fichier ne répond pas, le bouton garde exactement
l'apparence qu'il avait.

### Chargée ne veut pas dire affichée

⚠️ **Le bouton pause était invisible en production — et il répondait quand même.**
`menu.ts` pose l'adresse de l'image dans une variable CSS (`--art`) ; or un
`url()` relatif dans une propriété personnalisée n'est pas résolu là où on
l'écrit, mais **là où la variable est UTILISÉE** : dans la feuille de style. En
développement, Vite l'injecte dans la page et tout va bien ; en production elle
vit dans `/assets/`, et `ui/pause.png` y devenait `/assets/ui/pause.png`.

Mesuré sur le site en ligne : `ui/pause.png` répondait **200**, la classe `peint`
était donc posée, `font-size: 0` effaçait le ⏸… et le fond pointait sur un **404**.
La garantie de la section précédente ne valait rien tant que le script et la
feuille ne demandaient pas la même adresse.

L'adresse est donc rendue absolue (`new URL(src, document.baseURI)`) avant
d'entrer dans la variable. Elle reste relative à la PAGE : le jeu peut toujours
vivre dans un sous-dossier. *Vérifié sur la vraie feuille de production : avec
l'ancienne adresse, rien en haut à droite ; avec la nouvelle, le 休憩 apparaît.*

### Deux pièges de cascade, tous deux mesurés

⚠️ **`.ghost` gagnait sur `.peint`.** Même spécificité (`#overlay button.ghost`
contre `#overlay button.peint`), donc l'ordre du fichier tranche — et `.ghost`
est plus bas. Le bouton Compte gardait son fond gris et son texte, image chargée
ou non. Le déplacer marcherait aujourd'hui et casserait à la première variante
ajoutée en dessous : la règle n'est pas « peint arrive après » mais « peint
REMPLACE toute autre peau ». D'où le `!important`, qui dit exactement ça.

⚠️ **`font-size: 0` ne descend pas jusqu'aux enfants.** Les tuiles de modes
donnent une taille ABSOLUE à leur `<b>` et leur `<small>` : « Course Infinity /
Jusqu'aux flammes » restait écrit **par-dessus** le dessin, qui porte déjà 無限.
Il faut masquer les enfants, pas seulement réduire le texte du parent.

⚠️ **Le nom d'un bouton peint vit dans `aria-label`.** Masquer le texte le
retirerait sinon aux lecteurs d'écran : le dessin dit « 遊ぶ », le code doit le
dire aussi.

⚠️ **Et il repart avec le dessin.** Les trois boutons revenus au texte ont perdu
le leur, exprès : un `aria-label` ne complète pas le contenu visible, il le
REMPLACE. Sur la tuile « Course Infinity », un label laissé là aurait masqué le
« Jusqu'aux flammes » écrit dessous — le lecteur d'écran en aurait dit moins
que ce que tout le monde voit.

## 🎓 Le tutoriel

Le bouton TUTO de l'écran Jouer. Deux temps, et le décor change entre les deux —
« on recommence » doit se **voir** sans avoir à le lire.

| | Décor | Ce qui se passe |
|---|---|---|
| ❄️ **Apprendre** | Flancs du Fuji (雪) | La piste est **nue**. Chaque chose arrive seule, la course se **fige** devant, le geste s'affiche. |
| 🌉 **Courir** | Pont au clair de lune | Une vraie course, deux rivaux, plus une seule explication. |

### Ce que la neige enseigne, dans cet ordre

| | |
|---|---|
| 🚀 **Le départ canon** | **Avant le décompte**, et le décompte ATTEND |
| ⛩️ La course, le torii | |
| 🔥 **Le sprint final** | Les 120 derniers mètres |
| ⬆️ Sauter | barrière basse |
| ⬇️ Glisser | barre haute |
| ↔️ Changer de ligne | bloc plein — **et les lignes s'ouvrent ici** |
| 🚃 Les plateformes | une, avec sa rampe |
| 🧱 Les pans de mur | une paroi à droite |
| 📜 Les parchemins | une jarre dorée — **brisée, percutée ou évitée, on repart avec** |
| 🌀 Un sort sur soi | le Vent du Nord, lancé pour de bon |
| 🎯 Un sort sur un rival | un rival entre en scène 30 m devant ; le kunai le fait trébucher |
| ⚔️ Les mêmes armes | il te rend ton kunai |
| 🍵 Se soigner | le thé lave la terre qu'il t'a collée aux yeux |

⚠️ **Le départ canon ne peut se dire QUE là.** Il se joue pendant le 3-2-1 :
dit après, il est déjà passé ; dit en pleine course, il parle d'un instant
qu'on ne reverra qu'à la partie suivante. La fiche s'affiche donc dans l'état
« départ », et le décompte **ne s'écoule pas** tant qu'elle est là — sinon on
lirait « martèle pendant le décompte » et l'on relèverait la tête sur un GO
déjà parti.

### 🔒 Les lignes sont verrouillées au début

Gauche et droite sont **refusées** jusqu'à l'étape qui les enseigne. Un débutant
qui dérive sur le côté rate l'obstacle qu'on vient de lui expliquer et ne
comprend pas pourquoi : la leçon portait sur le saut, elle s'est jouée sur la
ligne. Elles s'ouvrent à « ↔️ Changer de ligne » et ne se referment plus — la
plateforme et la paroi en ont besoin.

⚠️ **Et le coureur part TOUJOURS au milieu.** La grille répartit les coureurs de
gauche à droite, et le tutoriel annonce deux rivaux dès son premier temps :
`voieDe(0)` plaçait donc le joueur **sur la ligne de gauche**, alors que ses
obstacles sont au centre et qu'il ne peut pas encore changer de ligne. Il
regardait passer la leçon à côté de lui.

### 🏃 Le geste esquive VRAIMENT

Le mouvement qui referme la fiche est joué pour de bon : swiper vers le haut
fait sauter le coureur, et **ce saut-là passe la barrière**. Sans cela on aurait
appris un mouvement sans effet, à refaire trente mètres plus loin — exactement
ce que le tutoriel doit éviter.

Deux choses ont dû être réglées pour que ce soit vrai.

⚠️ **L'élan est RENDU au relâchement.** Le gel met la vitesse à zéro, et la
reprise la ramène doucement (un lerp à 1,2 par seconde) : un saut lâché juste
après ne couvrait que **~4 m au lieu de 13,8**, et retombait bien avant la
barrière. Le monde s'arrête le temps de lire, puis repart exactement où il en
était — avec le geste déjà en cours.

⚠️ **Deux élans, pas un.** Les chiffres du jeu : un saut vole 0,63 s, une
glissade dure 0,55 s ; à 22 m/s cela couvre 13,8 m et 12,1 m.

| | Élan | Pourquoi |
|---|---|---|
| Saut, glissade | **8 m** | L'obstacle tombe en plein vol, à peu près à l'apex |
| Changer de ligne | **10 m** | La voie se change en 0,25 s (5,5 m) ; à 8 m on arriverait le corps encore entre deux lignes |
| Plateforme, paroi, jarre | **35 m** | Rien de précis à faire : il faut le temps de voir et de décider |

Mesuré à la manette, en **tactile** : swipe vers le haut sur « Sauter » → la
barrière posée à 98 m passe avec `stumble = 0`, et la distance avance de 9 m par
relevé dès la première image — la vitesse est bien rendue. Idem pour la barre
haute à 193 m.

### Les distances

| | |
|---|---|
| Fiche → fiche suivante | **40 à 130 m** |
| Longueur de la neige | **995 m** |

Le mètre qui suit une plateforme ou une paroi est plus large que les autres — on
en sort ralenti, ou en l'air.

### 📱 Et au doigt, pas seulement au clavier

⚠️ **La fiche du départ mentait sur sa propre touche.** Elle annonçait « Espace
ou clic », et Espace ne faisait rien : pendant le décompte, `isSprint()` est
vrai, donc `input.ts` détourne Espace, Entrée, le clic **et le tap** vers le
martèlement du départ canon et s'arrête là — le saut n'est jamais atteint, donc
`tutoGeste` non plus.

Le guichet du martèlement ferme donc la fiche lui aussi. Une fiche qui ment sur
sa touche est pire qu'une fiche muette : on croit le jeu cassé, pas soi.

⚠️ **La fiche ne capte le doigt que si elle attend un tap.** Sinon elle avalerait
le swipe qu'elle vient de demander, et le joueur glisserait dans le vide en se
croyant maladroit. Vérifié avec de VRAIS événements tactiles : le mauvais swipe
ne relâche rien, le bon relâche et agit.

### 📜 La jarre ne peut pas rater

On repart avec le parchemin **dans tous les cas** :

| | |
|---|---|
| Brisée d'un coup de lame | le rouleau tombe, et l'on rebondit dessus |
| **Percutée** | le rouleau tombe quand même — on trébuche, c'est tout |
| Évitée | la fiche suivante le met en main |

⚠️ **Percuter une dorée ne rapporte toujours rien en course**, et cela ne change
pas : c'est la lame qui paie. Mais la leçon qui suit a besoin d'un rouleau en
main, et un débutant qui a raté son coup ne doit pas repartir les mains vides
d'une leçon qui s'appelle « les parchemins ». `heurteJarre` dit désormais ce que
la jarre cachait ; c'est l'appelant qui décide, et seul le tutoriel donne.

⚠️ **La fiche ne donne que si la main est vide.** Sinon la jarre brisée en
donnerait un, et la fiche un second.

### ⚔️ Les sorts, avant le pont

Quatre fiches, dans l'ordre où les sorts se comprennent : sur SOI d'abord (rien à
viser, l'effet se sent tout de suite), puis sur un RIVAL, puis celui qu'on REÇOIT
— et le soin qui le lave. Recevoir un kunai avant d'en avoir lancé un se lirait
comme une punition ; après, c'est la même arme qui revient.

⚠️ **Le rival est un vrai bot**, pas un mannequin : il court, il trébuche sous le
kunai, il répond avec les mêmes armes — exactement ce que feront les deux du pont.
Un pantin immobile apprendrait des effets qu'on ne reverrait jamais en course.

⚠️ **Il court sur la ligne du MILIEU**, quelle que soit la nôtre. Vu dans une
fenêtre étroite : posé sur la ligne voisine, il courait au ras du bord droit de
l'écran, à moitié coupé — on lisait « Hana +14 m » en haut sans voir Hana.

⚠️ **Les rivaux se figent avec le monde.** Une fiche arrête le coureur, mais les
bots, eux, continuaient : le rival aurait filé pendant qu'on lit, et le kunai de la
leçon serait parti vers l'horizon.

⚠️ **La riposte part à la REPRISE**, pas à l'ouverture de la fiche : un effet
encaissé à l'arrêt, sous une fiche, ne se sent pas. On le prend en courant.

⚠️ **Une fiche « sort » n'est relâchée que si un rouleau est VRAIMENT parti.** On
compte la main avant et après plutôt que de faire rendre un booléen à
`lancerParchemin` : chacune de ses sorties — trêve, sprint final, rouleau rendu
faute de cible — aurait dû dire vrai ou faux, et la première oubliée aurait menti.
La main, elle, ne ment pas : un rouleau rendu y revient.

*Mesuré d'un bout à l'autre, au pilote automatique : le kunai fait tomber Hana de
27,2 à 14,5 m/s ; l'écart passe de +30 m à +11 m au plus près, jamais négatif avant
sa riposte ; sa riposte fait trébucher 0,82 s et colle la terre à l'écran ; le thé
l'efface. Et les trois chemins de la jarre — brisée, percutée, évitée — donnent
tous le rouleau, sans jamais en donner deux.*

### La partition est de la donnée

Tout le tutoriel tient dans [`src/tuto.ts`](src/tuto.ts), et **pas une ligne n'y
décide quoi que ce soit** : `main.ts` lit la partition et l'exécute. Un tutoriel
se retouche cent fois — « cette phrase est trop longue », « l'obstacle arrive
trop tôt » — et chaque retouche doit être une valeur changée, jamais une
condition de plus dans la boucle de jeu.

⚠️ **Le parcours est DÉDUIT des étapes**, jamais recopié. Déplacer une
explication déplace son obstacle avec elle ; deux listes à tenir en phase se
seraient désynchronisées au premier réglage, et l'on aurait expliqué le saut
devant une barre haute.

⚠️ **L'ordre des obstacles n'est pas décoratif** : saut, glissade, mur. On
commence par le geste qu'on devine, puis son contraire, et l'on finit par celui
qu'aucun des deux ne résout. Ouvrir sur le mur laisserait croire qu'il se saute,
et le premier essai se solderait par un échec qu'on n'aurait pas mérité.

### On attend le VRAI geste

Pas de « appuyez pour continuer ». La fiche qui annonce le saut attend un saut :
faire le mouvement à l'arrêt, le voir marcher, puis le refaire trois secondes
plus tard devant l'obstacle. Lire « swipe vers le haut » et cliquer OK ne fait
apprendre que le bouton OK.

⚠️ **Les autres gestes ne sont pas bloqués.** Swiper vers le bas quand la fiche
demande un saut fait bien glisser le coureur, sur place : on essaie, on voit ce
que ça fait, rien n'est cassé. Seul le bon geste relâche la course.

⚠️ **La fiche ne capte le doigt que si elle attend un tap** (`pointer-events`).
Sinon elle avalerait le swipe qu'elle vient de demander, et le joueur glisserait
dans le vide en se croyant maladroit.

### Deux pièges trouvés à l'écran

⚠️ **L'ambiance ne suivait pas le décor imposé — deux fois.** Le décor lit
`biomeDe`, mais les couleurs — brume, sol, lumière — passent par `ambianceA`,
qui a son propre calcul : le tutoriel se jouait **sur la neige sous la lumière
orange du village**. Corrigé en course… puis retrouvé **sur la grille de
départ**, où l'ambiance retombe sur le premier biome. Un décor qui change au
moment où l'on part se lit comme un défaut d'affichage.

Le fichier des biomes met en garde contre exactement ça. On y est tombé en
ajoutant un troisième chemin, puis un quatrième.

⚠️ **`ELAN` vaut 35 m, pas 20.** Au relâchement la vitesse repart de ZÉRO :
20 m se faisaient à moitié à l'arrêt, l'obstacle arrivait avant qu'on ait repris
son élan, et le premier essai était perdu d'avance.

### La fin : une animation, pas un podium

Le tutoriel n'oppose personne — ses deux rivaux donnent le rythme, ils ne sont
pas là pour être battus. Trois marches diraient le contraire, et **finir 3ᵉ de
son propre tutoriel** serait un drôle de premier souvenir de jeu.

Le kanji 修 (*shū*, « ce qu'on a travaillé ») se pose, le mot s'écrit, le sceau
tombe en dernier — le même vocabulaire que l'enseigne du titre, pour que la fin
du tutoriel appartienne visiblement au même jeu. Puis **rejouer** ou **quitter**.

⚠️ **Rien n'est enregistré** : ni record, ni ligne au tableau, ni monnaie. On
rejoue son tutoriel autant qu'on veut, et un classement qu'on remplit en
répétant ses gammes ne classe plus rien.

⚠️ **Le sceau est en HAUT**, contre le caractère. Posé au ras du mot il tombait
par-dessus « TUTORIEL TERMINÉ » et en mangeait deux lettres — et c'est aussi sa
vraie place : sur une estampe, le sceau se presse contre le trait, pas sur la
légende.

```bash
# Voir la fin sans courir les 1 920 m (développement seulement)
# dans la console : __sorts.finTuto()
```

## 🎮 L'aide, en trois onglets de mode

Un seul mode avait sa section — la course sans fin — et les paragraphes
généraux qui la suivaient semblaient lui appartenir. Trois onglets remettent
chaque règle sous le mode qui la porte :

| Onglet | Ce qui y vit | Parchemins |
|---|---|---|
| ⚔️ **Course VS.E** | Jusqu'à 10 joueurs, les trois portes du salon, les pots verts et le mondial, la pause qui ne fige rien | **10** |
| ♾️ **Course Infinity** | Les cinq obstacles, les jarres, le thé, le kunai, la carte qui recommence | **5** |
| 🏋️ **Entraînement** | 1 à 4 rivaux, le record local, et ce qui n'y rapporte rien | **10** |
| 🚧 **En cours de Dev…** | Rien à expliquer, et il le dit | — |

⚠️ **Le bandeau passe à DEUX colonnes** quand il y a quatre onglets. Quatre
boutons sur une grille de trois retombent en 3 + 1 — une tuile seule sur sa
ligne, qu'on lit comme un défaut ; et quatre colonnes sur un téléphone étroit
laisseraient 80 px chacune, où « Course Infinity » casse en trois lignes.

⚠️ **Pas de nombre dans le titre.** « Les trois façons de courir » est devenu
faux le jour du quatrième onglet, et un titre qui se dément décrédibilise ce
qu'il annonce. C'est « 🎮 Les modes de jeu ».

### ♾️ Cinq parchemins sur dix ne tombent pas en Infinity

`TIRAGE_INFINI` est une table restreinte : **Parade Miroir, Kusarigama, Bombe
Fumigène, Senbon Empoisonné et Onmyōji** ne peuvent pas y apparaître. Ils visent
un adversaire ou s'en défendent, et la course sans fin n'en a aucun.

L'aide annonçait « les dix parchemins » sans le dire : un joueur pouvait attendre
toute une course un rouleau qui ne pouvait pas venir. Chaque fiche concernée
porte maintenant une pastille **« pas en Infinity »**.

⚠️ **La pastille se déduit de la TABLE, jamais d'une liste recopiée.** Retirer un
sort du tirage le marquera ici tout seul ; une copie mentirait au premier
changement — et ce sont les fiches de règles fausses qu'on retient le mieux.

⚠️ **Deux détails de mise en page, vus à l'écran.** Les pastilles sont en
`white-space: nowrap`, et deux éléments collés sans espace **ne peuvent pas**
passer à la ligne entre eux : « Kusarigama » suivi de ses deux étiquettes
débordait de la carte, la seconde coupée en plein mot. Il a fallu un vrai espace
entre chacune, ET un `min-width: 0` sur le corps de la carte — un élément flex
refuse par défaut de descendre sous sa largeur mini de contenu.

⚠️ **Les mêmes noms qu'au menu Jouer et qu'au classement.** On choisit son mode
ici, on le lance là-bas, on lit son score ailleurs : trois vocabulaires pour la
même chose obligeraient le joueur à traduire lui-même.

⚠️ **Un titre sépare les onglets du reste** (« 🥷 Ce qui vaut pour les trois »).
Sans lui, les paragraphes communs — combat, chaîne, murs, parchemins — enchaînent
sur le panneau affiché et l'on croit qu'ils lui appartiennent. C'est exactement
le défaut corrigé, un cran plus bas.

⚠️ **Les trois panneaux restent dans `index.html`**, montrés ou cachés. Le texte
s'y relit et s'y corrige ; le sortir en JavaScript ferait de chaque virgule une
chaîne de caractères.

### ❓ et TUTO dans l'en-tête de Jouer

Deux boutons à droite du titre, au format des autres boutons d'en-tête
(`.aidebtn`, comme le vestiaire et les sorts du salon).

**❓ ouvre la MÊME aide, mais au bloc des modes.** On ne duplique pas l'écran :
deux aides à tenir à jour finissent toujours par se contredire, et c'est celle
qu'on a oubliée que le joueur lira. On est venu choisir entre trois tuiles — la
question du moment est « laquelle », pas « comment on saute ».

**TUTO est un MOT, pas un émoji.** Le bouton portait 🎓, qui ne se lit
« tutoriel » que pour qui connaît déjà le jeu — et ce bouton parle justement à
celui qui ne le connaît pas. Doré, et plus large que ses voisins : il est le seul
des deux qu'un nouveau venu doit trouver sans qu'on le lui montre.

⚠️ **Il s'anime AU REPOS**, pas au survol. Sous le pouce le survol n'existe pas :
ne l'animer qu'au passage de la souris, ce serait ne jamais l'animer pour le
joueur mobile, celui qui a le plus de chances d'arriver sans rien savoir. Une
lueur qui respire autour du cadre (2,8 s) et un reflet qui traverse le mot
(4,2 s) — lents et décalés, sans clignotement : il attire l'œil sans voler la
vedette aux trois tuiles en dessous, qui sont ce qu'on est venu choisir.

⚠️ **Le reflet vit dans `::after`, d'où sa ligne à lui dans le bloc « mouvement
réduit ».** La règle qui y ratisse `#overlay button *` n'attrape pas les
pseudo-éléments : sans elle, le reflet passerait encore chez qui a demandé le
calme.

⚠️ **`margin-left: auto` ne va que sur le PREMIER des deux.** Sur deux voisins,
les marges automatiques se PARTAGENT l'espace libre et il s'ouvre un trou entre
eux — mesuré : 26 px au lieu des 10 px de la rangée. Le second n'a rien à
pousser, le premier l'a déjà fait.

⚠️ **L'opacité d'un bouton d'en-tête désactivé est montée deux fois** (0,35 →
0,55 → 0,75), du temps où le tutoriel était annoncé sans être écrit. Un émoji a
ses propres couleurs, et 🎓 était sombre : sur un fond sombre, l'affaiblir le
faisait disparaître au lieu de le calmer. C'est le liséré tireté qui porte le
message ; l'opacité ne fait plus qu'adoucir. La règle reste pour le prochain
bouton annoncé.

## 👋 « Première fois ? » — le premier écran

Au lancement, le jeu ne s'ouvre plus sur le menu : il demande. **Oui** part droit
au tutoriel ; **non** ouvre le menu-titre, enseigne peinte comprise.

⚠️ **La question n'est posée qu'une fois par appareil.** La réponse est retenue
(`kurogane-accueilli`), quelle qu'elle soit — la reposer à chaque lancement
obligerait un habitué à répondre « non » avant chaque partie. Et elle est retenue
à la RÉPONSE, pas à la fin du tutoriel : celui qui le quitte en route a répondu,
et il sait où est le TUTO.

⚠️ **`localStorage` peut LEVER une exception**, pas seulement rendre `null`
(navigation privée stricte, cookies bloqués). Sans le `try`, le lancement
s'arrêterait net sur cette ligne — musique, contrôles et tout ce qui suit dans
`main.ts` compris. On répond « jamais » : la question revient à chaque lancement,
ce qui est le bon défaut pour une fenêtre qui oublie tout de toute façon.

⚠️ **L'écran-titre est `hidden` d'entrée dans le HTML.** Visible par défaut, il
s'affichait le temps que le script charge, puis cédait la place à la question : le
nouveau venu voyait passer le menu qu'on voulait justement lui éviter. C'est
`menu.ts` qui choisit le premier écran.

⚠️ **L'enseigne se peint au PREMIER affichage du titre**, et non plus à la
création du menu. Lancée à la création, elle se jouait derrière l'accueil, dans un
écran caché : ou bien son minuteur la terminait sans témoin, ou bien le tap sur
« non » — un `pointerdown`, précisément ce qui la saute — la coupait au passage.
Dans les deux cas l'habitué arrivait sur un titre déjà peint. *Vérifié avec un
vrai tap : après « non », la classe `joue` est bien là.*

Et la question ne peut pas revenir par un « retour » : le titre est une RACINE, y
arriver efface le chemin parcouru.

## 🏪 La boutique ne disparaît plus

Elle était masquée tant que le serveur n'avait pas rendu de profil. La base des
comptes tombée, elle a donc disparu **pour tout le monde** — au point qu'on la
croyait retirée du jeu.

Un bouton qui s'efface sans un mot se lit comme une fonction supprimée ; un bouton
qui dit « indisponible » se lit comme une fonction qui reviendra. Il reste donc
toujours là, et affiche **« Indisponible »** à la place du solde.

⚠️ **Et surtout pas 0.** Un joueur qui a 300 mon et lit « 0 » croit qu'on l'a volé.
Les deux soldes de l'en-tête retombent sur « — » pour la même raison : un chiffre
d'avant la panne, resté affiché, mentirait autant qu'un zéro.

### 🐛 « La boutique est fermée » n'était pas la vérité

Le bouton disait « fermée », et c'était déjà un mot trop fort : une boutique
fermée est une boutique **décidée**, alors qu'il s'agissait d'une panne. Mais
c'est l'écran de la boutique qui mentait le plus.

Il n'y avait qu'un seul message, et deux causes opposées le produisaient :

| ce qui se passe | `chargerBoutique()` renvoyait | ce qu'on lisait |
|---|---|---|
| pas de compte, serveur éteint, base morte | `[]` | « La boutique est fermée pour l'instant » |
| le catalogue est vraiment vide | `[]` | « La boutique est fermée pour l'instant » |

Le joueur en concluait qu'il n'y avait rien à acheter — et il avait tort, puisque
tout le catalogue était là, sur le serveur, à quelques mètres. **Il ne pouvait
pas le deviner**, et rien dans l'écran ne le lui disait.

⚠️ **LE SERVEUR, LUI, DÉJÀ DISTINGUAIT.** `/api/boutique` répond `503` sans base,
`401` sans session, `200` avec le catalogue — et un catalogue vide est un `200`
honnête. L'information existait, elle repartait de trois lignes plus bas dans le
client : c'est là qu'on la perdait.

> **La leçon, et elle vaut pour tout l'écran :** le classement faisait la
> distinction depuis le début (`lireClassement` rend `null` pour « indisponible »),
> la boutique non. Deux écrans, deux vocabulaires pour la même panne — donc un
> joueur qui lit « fermée » au titre, « indisponible » dans le classement et
> « fermée » en boutique ne sait plus lequel croire. Il n'y a qu'une version.

Trois corrections, dont une invisible à l'œil :

- **`chargerBoutique()` rend `null` pour « indisponible »** et `[]` seulement si le
  catalogue est réellement vide. ⚠️ Et sur une coupure réseau en pleine visite, il
  **garde le catalogue précédent** : le rayon ne se vide pas sous les yeux du
  joueur. Mais s'il n'a jamais rien chargé, le cache est vide — et rendre `[]`
  dirait « rayon vide », ce qui est exactement le mensonge qu'on supprime.
- **Deux messages dans `index.html`**, pas un message choisi en JavaScript :
  « 📡 Boutique indisponible » et « Aucun article à vendre ». Les deux Causes
  sont des pannes différentes, donc elles ne peuvent pas partager une phrase.
- ⚠️ **On n'ouvre plus avec un cache vide.** Le cache est vide tant que le
  catalogue n'a jamais été chargé ; le passer quand même affichait « aucun article »
  pendant la fraction de seconde de l'appel réseau, puis « indisponible » —
  deux messages dans l'ordre, pour une seule panne.

### 💎 Ce que tu possèdes, écrit en toutes lettres

La boutique montrait les deux soldes — mais **sans leur nom**. Un pavé doré et un
pavé vert, deux nombres, et il faut déjà savoir que le vert est du jade. La
couleur n'est pas une légende : elle ne s'apprend pas, et un joueur qui ne le
sait pas n'a rien à quoi raccrocher.

| | avant | après |
|---|---|---|
| en-tête | `[🪙] 1 200` · `[💎] 4` | **`[🪙] 1 200` / MON** · **`[💎] 4` / JADE** |
| ce que tu possèdes | rien | **`Tu possèdes 3 articles sur 10.`** |

⚠️ **LE MONTANT ET SON NOM SONT DEUX BLOCS, ET LE NOM NE SE COLORTE PAS.** Le
pavé dit la matière, le mot dit le nom. Une étiquette à la couleur du montant se
fond dedans au lieu de le nommer.

> ⚠️ **Et le piège qu'on a failli y écrire soi-même :** `bourseMon` est le PAVÉ.
> Faire `bourseMon.replaceChildren(montant(…))` — ce qu'on faisait — n'efface pas
> que le chiffre, **ça efface le `<small>` qui porte le nom**. Le symptôme est
> invisible en compilation et en build : le nombre s'affiche, juste sans sa
> légende. On pointe donc le `<b>` directement, résolu une fois à la construction.

⚠️ **LE COMPTE VIENT DU CATALOGUE, PAS D'UN SECOND APPEL.** C'est le même tableau
que la liste, donc il ne peut pas la contredire ; une deuxième requête ouvrirait
la fenêtre où l'un dit 3 et l'autre 4.

> **Il n'y a que DEUX monnaies**, et c'est la base qui le dit : `profils.mon` et
> `profils.hisui`, avec `check (>= 0)` en sécurité. Il n'y a pas d'« argent » à
> côté. Ajouter une troisième monnaie, ce n'est pas une case dans `index.html` :
> c'est une colonne, une contrainte, une migration, et le placeur qui la verse.

## 🛌 Le serveur dort, et le client s'en aperçoit enfin

Un soir de septembre, la boutique affiche **« indisponible »** et les comptes ne
répondent plus, alors que les courses en ligne tournent. On sonde la production :

```
GET https://kurogane-production.up.railway.app/sante
{"ok":true,"base":true,"saine":false,"raison":"ENOTFOUND","comptes":true,"google":true}
```

Un contrôle avec un nom d'hôte inventé rend `404` : **notre service existe et
répond**. Ce n'est pas lui qui est mort. Sept sondes à douze secondes d'intervalle
donnent ensuite, sans rien changer d'autre :

| | réveil | puis |
|---|---|---|
| `/sante` | **3 391 ms** | 307 · 316 · 340 · 314 · 335 · 324 ms |

Railway met le service en **sommeil** dès que personne ne joue. Le premier appel
le réveille, et pendant cette fenêtre il répond **avant** que sa base soit
joignable : une requête Postgres casse en `ENOTFOUND`, `/sante` dit « non saine ».
Le serveur se soigne **tout seul** — c'est sa façon normale de fonctionner, et sa
boucle `insister()` (2, 5, 10, 20, 30, 60 s) a fini par trouver la base. Moins de
deux minutes plus tard, les sept sondes rendent toutes `saine:true`.

**La base n'avait donc jamais été supprimée.** Ce qui manquait, c'était le client
qui s'en aperçoive.

### Les quatre défauts du client

| défaut | ce que ça coûtait | correctif |
|---|---|---|
| aucun délai sur les appels (`compte.ts`) | chaque tentative attendait les **10 s** de `connectionTimeoutMillis` du serveur | `AbortSignal.timeout()` — **5 s** en lecture, **8 s** en mutation |
| **une seule** sonde, au lancement | « injoignable » était écrit pour **toute la session**, même quand le serveur était revenu | la **veille** : re-sonde `/sante` toutes les 10 s tant que c'est cassé |
| `connecter()` renonçait | rien ne reprenait la tentative, jamais, jusqu'au F5 | on garde le jeton, on retente à la prochaine reprise |
| le catalogue n'était pas gardé | « indisponible » au lieu d'une boutique | cache `localStorage` du **catalogue seul** |

Dix secondes entre deux sondes plutôt que trente : le serveur se remet en 10 à
30 secondes, et le joueur attend **en ouvrant la boutique**. C'est une requête
d'un kilo-octet, lancée uniquement tant que c'est cassé, et annulée dès que ça va
mieux.

### ⚠️ LE SOLDE N'ENTRE JAMAIS DANS LE CACHE

C'est la seule règle de ce chapitre, et elle est absolue. Le solde est un reflet
de la base et **lui seul compte** : un chiffre conservé mentirait au joueur qui
vient de dépenser ailleurs. Le catalogue, lui, ne bouge presque jamais — une
liste de couleurs et de prix.

Et le cache ne peut pas faire acheter : `acheter()` n'envoie que le **code**, le
serveur relit le prix dans la base. Un article périmé affiché depuis l'appareil
se traduit au pire par un refus, pas par un achat à faux prix. L'écran le dit
d'ailleurs, en toutes lettres : *« Catalogue conservé sur cet appareil »*.

### Ce qui a changé de visible

| | avant | après |
|---|---|---|
| serveur endormi, boutique ouverte | « indisponible », jusqu'au F5 | **catalogue affiché** en 5 s, avec la mention « conservé » |
| le serveur revient | rien, jusqu'au F5 | compte, solde et boutique **reviennent seuls** |
| premier lancement sans réseau | 10 à 20 s de gel | **4 006 ms** |
| `deconnecter()` | le jeton s'efface | **le catalogue aussi** — il porte `possede`, il mentirait au compte suivant |

### Le banc : `npm run serveur:test`

`tools/verifier-serveur.ts` fabrique un faux serveur — qui dort, qui se
réveille, qui refuse — et **21 vérifications** mesurent le client face à lui :

```
ok  connecter() rend la main vite                    → 4006 ms
ok  la veille a re-sondé                             → 2 sonde(s) en plus
ok  le retour est signalé sans rechargement          → après 10074 ms
ok  la boutique s'ouvre quand même
ok  et elle s'ouvre vite                             → 5186 ms
ok  le catalogue vient bien du serveur               → boutiqueDuCache() === false
ok  aucun solde de profil
```

> ⚠️ **Deux pièges d'outillage rencontrés en chemin**, tous deux réparés :
>
> 1. `tools/resolveur-ts.mjs` charge son hook via une URL `data:`. Le premier
>    jet marchait **par chance** : le payload contient des `/`, des `$`, des `\`
>    — autant de façons de faire échouer un parseur d'URL, avec un
>    `SyntaxError: Unexpected token` qui ne nomme même pas le fichier fautive.
>    `encodeURIComponent` ne laisse passer aucun de ces caractères.
> 2. Le même hook coupait la chaîne d'import à la fin : `../src/compte.ts?v=1`
>    ne se termine pas par `.ts`, la règle lui en rajoutait un, et Node
>    cherchait `compte.ts?v=1.ts`. On coupe sur le premier `?` avant de tester
>    l'extension.
>
> Et un troisième, dans le code du jeu cette fois : `import.meta.env` n'existe
> pas sous Node — or tous les bancs importent des modules du jeu. Un `?.` suffit,
> et Vite, lui, remplit toujours l'objet.

## 📦 Ce que le build emballait pour rien

Le dépôt n'avait **aucune** `vite.config.ts`. Chaque `*.html` à la racine était
une entrée, et tout le reste suivait les défauts. Deux choses méritaient mieux,
et les mesures sont faites avant/après sur un `npm run build` identique.

### Les commentaires HTML voyageaient en production

`index.html` fait **55 845 octets**, dont **20 835 de commentaires HTML** —
**37,4 %**. Ce sont de longs blocs d'explication écrits au fil des corrections
(la mémoire du dépôt, la même que ce fichier) : le joueur les téléchargeait à
chaque visite, trois fois rien en compression mais trois fois rien de répété.

On les retire **au build**. Un plugin maison de trois lignes
(`transformIndexHtml` + une regex, zéro dépendance) le fait pour `index.html`
et pour toutes les autres pages : **la source les garde tous**, le README aussi.
Rien n'est perdu, seul l'empaquetage s'allège.

> ⚠️ On ne touche pas au contenu des `<script>` ni des `<style>`. Le seul
> `<script>` inline d'`index.html` est vide (un simple `<script type="module"
> src="…">`), et la regex s'arrête au premier `-->` : elle ne peut pas
> traverser un bloc.

### Le bundle en trois morceaux, et ce que ça change vraiment

**Le premier téléchargement ne réduit pas, et c'est voulu.** Le menu est une
scène 3D : `main.ts` crée son `WebGLRenderer` au démarrage et `menu.ts` montre
un aperçu du guerrier. Three.js est requis dès la première image — on ne peut
pas le renvoyer à plus tard.

Ce que le découpage change, c'est la **suite** :

| | avant | après |
|---|---|---|
| `dist/index.html` | 55 845 B / 17 450 gzip | **35 161 B / 9 400 gzip** (−37 % / −46 %) |
| JavaScript | **un** bloc de 1 005 901 B | `three` 567 799 · `jeu` 332 186 · `colyseus` 104 491 |
| JavaScript gzip | 284 990 B | 286 370 B — **le même poids total** |
| requêtes | 1 | 3, donc **parallèles** sur HTTP/2 |
| après une modif du jeu | **tout** le Mo renvoyé | seul le chunk du jeu change de hachage |

C'est la mise à jour qui coûte, pas la première visite : un commit ne rejoue
plus les 568 kB de three.js pour tout le monde.

### Les trois pièges rencontrés

> 1. **Vite 8 ne parle plus Rollup.** Il embarque **rolldown** : l'option
>    s'appelle `build.rolldownOptions.output.codeSplitting.groups`, et
>    `output.manualChunks` est dépréqué. La liste des entrées, elle, vient
>    toujours de Vite — on ne redéfinit **jamais** `input` ici.
> 2. **`test` doit utiliser `[\\/]` et non `/`.** Sous Windows le séparateur
>    est un antislash : un motif écrit à la main ne matcherait plus rien, et
>    `three` repartirait dans le gros chunk sans un mot.
> 3. J'ai nommé la variable `groupes` (français) et l'ai référencée en
>    `codeSplitting: { groups }` — le raccourci d'objet cherche une variable
>    `groups`. `ReferenceError: groups is not defined` au chargement de la
>    config. Il faut `codeSplitting: { groups: groupes }`.

`tsc --noEmit` vert, build vert (16,09 Mo / 22 fichiers), **13 bancs au vert**
(`anims`, `nav`, `torii`, `plateformes`, `mur`, `infini`, `glissade`, `sprint`,
`bambous`, `menu`, `fuites`, `serveur`, `image`), et la page livrée s'ouvre
sous Chrome headless sans `panne-rendu` — les 14 écrans et le `#boutiqueCache`
y sont toujours présents.

## 👥 `CO:000`, et le coût réel d'un sort

Trois demandes d'un coup : un compteur de connectés dans le coin, des effets de
sorts optimisés, et une émulation des sorts dans le diagnostic. Elles se
croisent — le compteur vient du serveur, le reste du rendu.

### Le compteur : il comptait les salons, pas les joueurs

Dans le coin haut-droit, en tout petit, un chiffre : **`CO:014`**. Pas de
légende, pas d'explication, pas de pastille de couleur. C'est le nombre de
joueurs connectés, **en temps réel**, et il est là **sur tous les écrans** —
titre, boutique, réglages, salon, course.

> ⚠️ **La première version était fausse, et il a fallu deux joueurs ouverts
> pour s'en apercevoir.** Elle affichait `CO:000` alors que deux personnes
> étaient sur le site. La cause tient en une ligne de Colyseus :
> `matchMaker.stats.local.ccu` est incrémenté dans `onClientJoinRoom` — il
> compte les clients qui ont **rejoint une salle**. Or un joueur sur l'écran-
> titre, dans la boutique ou dans les réglages n'a **aucune** connexion
> Colyseus : `Net.listSalons()` ne se connecte qu'un instant pour lire la liste,
> puis repart. Deux visiteurs du menu, donc, donnaient zéro.

#### Ce qu'on compte maintenant

Deux sources, et on rend le **MAX** des deux :

| source | ce qu'elle voit |
|---|---|
| `presences` | les **pages ouvertes** qui sondent `/sante` — le menu, la boutique, les réglages, tout ce que le `ccu` est aveugle |
| `matchMaker.stats.local.ccu` | les clients **dans une salle** — lobby et courses compris |

Le MAX et non la somme : un joueur en course tient une présence **et** une salle
à la fois — additionner l'aurait compté deux fois.

#### Comment une page prouve qu'elle est ouverte

Chaque sonde de `/sante` porte `?v=` — l'identité de l'**onglet**, gardée dans
`sessionStorage` (et non `localStorage` : deux onglets doivent compter pour
**deux**). Le serveur rafraîchit l'empreinte à chaque passage ; une empreinte
qui cesse de se manifester est supprimée au bout de **45 s**.

Et un onglet qui se ferme dit **au revoir sur le champ** : un `pagehide` envoie
`?v=…&sortie=1` avec `keepalive: true` — c'est ce qui laisse la requête partir
alors que la page est déjà en train de mourir. Sans ce petit geste, le joueur
fermerait son navigateur et le compteur afficherait encore son fantôme
quarante-cinq secondes.

L'identité ne passe pas par `crypto.randomUUID()` : cette fonction n'existe que
dans un **contexte sécurisé**, donc pas en `http://192.168.1.194:5173` —
l'adresse de dev sur le réseau local, où elle lèverait un `TypeError` à chaque
sonde. Un repli temps + hasard prend le relais.

#### Le compteur suit l'onglet, plus l'écran

`#enLigne` est un enfant **direct du `<body>`**, posé en fin de fichier — donc
au-dessus de `#overlay` dans l'ordre de peinture, avec un `z-index: 50` qui le
laisse lire par-dessus la pause (6) et le tutoriel (40), tout en restant sous
`.panne-rendu` (1000), qui a le droit de l'écraser. Il ne déborde aucun clic :
`pointer-events: none`.

La sonde, elle, tourne **toutes les 10 s, tant que la page est ouverte** —
quel que soit l'écran. On la fermait dès qu'on quittait l'écran-titre, et le
compteur y restait figé partout ailleurs. Un onglet en arrière-plan ne sonde
pas : c'est ce qui empêche un onglet oublié toute la nuit de maintenir le
serveur debout, et l'empreinte s'éteint d'elle-même faute de se rafraîchir.

> ⚠️ Le compteur reste **invisible tant que le serveur n'a rien répondu**. Un
> `CO:000` affiché dès le premier rendu mentirait trois secondes à chaque
> lancement. `joueursConnectes()` renvoie donc `null` tant qu'on ne sait pas.

#### Ce que ça donne, mesuré

Sur le dev, deux onglets réels, sans rien d'autre :

| | compteur |
|---|---|
| premier onglet | **`CO:001`** |
| deuxième onglet, 9 s plus tard | **`CO:002`** |

La présence est éprouvée aussi hors navigateur, en dix vérifications : deux
identités donnent 2, une fermeture rend 1 **immédiatement**, une empreinte
abandonnée expire seule, et une `/sante` sans `v` (le banc, le monitoring)
ne compte personne.

> ⚠️ `ORIGINES` n'autorise que `localhost:5173` et `127.0.0.1:5173` pour le
> dev : ouvrir le jeu en `http://192.168.1.194:5173` fait tomber la sonde sur
> le CORS et le compteur reste muet. Passe par `localhost`, ou ajoute l'origine
> via `ORIGINES_AUTORISEES`.

### Le journal : ce que le compteur ne peut pas dire

Le compteur du coin répond « combien sont-ils, **LÀ, maintenant** ». La moitié
de la question restait sans réponse : « combien il y en avait, **et quand** ».

Le panneau dev gagne donc un sixième banc — **`/journal.html`** — qui lit
`/journal`, un tableau que le serveur tient **toutes les cinq minutes**, sur
**quarante-huit heures**.

> ⚠️ **Tout est en mémoire vive, donc éphémère.** Un redéploy, un redémarrage
> ou une nuit de sommeil efface le tableau — et sur Railway le service dort dès
> que personne ne joue, donc les trous du journal correspondent exactement aux
> moments où le serveur était éteint. C'est dit tel quel sur le banc. La vraie
> réponse serait une base, et cette dépense ne vaut pas ce qu'elle coûte pour un
> banc de développement.

#### Ce qui fait la moitié du travail : la fusion

Le serveur note un point toutes les cinq minutes. Quarante-huit heures de zéros
donnent **cent quarante-quatre lignes** que personne ne lira. Le banc réunit
donc les points de même valeur consécutifs — « de 14:00 à 16:20 : 0 » se lit,
lui.

Deux règles, et les deux ont été prises après coup :

- **Le dernier point ne fusionne jamais**, même s'il rejoint le précédent.
  C'est l'instant présent : le fusionner ferait croire que le compte a tenu
  pendant une durée qu'il n'a pas encore tenue.
- **La moyenne pèse la durée**, pas le nombre de tronçons. Fusionner cent
  points de zéro en un seul ne doit pas faire grimper la moyenne.

La fusion est éprouvée sans attendre cinq minutes entre chaque point : le banc
expose son guichet sous `import.meta.env.DEV` — `window.__journal` — comme le
fait déjà `catalogue.ts`, et les cas sont appelés dessus.

| cas | résultat |
|---|---|
| 6 points, 3 valeurs | **3 tronçons** — `n=0 ×3`, `n=3 ×2`, `n=1` |
| les deux derniers à 1 | **3 tronçons** — le dernier reste seul |
| 1 point | 1 tronçon |
| journal vide | 0 tronçon |

#### Vérifié

Le banc s'ouvre sur le dev, affiche la ligne réelle (`lun. 12 oct. 21:16 · 0`),
son résumé — couverture, dernier point, pic, moyenne — et **aucune erreur
console**. `tsc` client et serveur verts, 13 bancs verts, build vert. Et
`journal.html` ne figure **pas** dans `dist/` : Vite ne construit que
`index.html`, les bancs n'existent qu'en développement.

### Le banc permanent : le ping et les images/s, à côté du compteur

Deux interrupteurs dans **Paramètres → « Afficher en jeu »**, tous deux
**éteints** par défaut. Allumés, le coin en haut à droite s'allonge :

```
CO:002 · 42 ms · 58 fps
```

Rien de tout ça ne part au serveur — c'est une sonde locale, pas un
télémètre. Et le `requestAnimationFrame` de mesure ne tourne **que** si
l'une des deux options est active.

#### Le banc ne fabrique rien : il rend lisibles deux choses déjà là

| mesure | où elle existait déjà |
|---|---|
| **Le ping** | `net.ts` le mesure depuis toujours — un aller-retour toutes les deux secondes, pour la prédiction des rivaux. Il n'était nulle part affichable. |
| **Les images/s** | Nulle part en jeu. Le diagnostic les mesure une fois, en laboratoire, sur une scène figée. |

Le ping a donc **deux portes**, et une priorité :

- **`'salon'`** — le WebSocket, toutes les deux secondes, en piste. C'est la
  liaison sur laquelle le jeu repose : il gagne.
- **`'http'`** — la sonde `/sante`, toutes les dix secondes, déjà en place.
  Sans elle, le ping serait **muet sur l'écran-titre**, alors que le compteur
  y vit pourtant. On ne chronomètre que ce qu'on allait déjà faire.

La sonde ne parle que si le salon s'est tu depuis plus de **cinq secondes** —
un salon perdu, un écran verrouillé, une reconnexion en cours.

#### L'aperçu mesure même à l'arrêt

La ligne « Mesure en direct » des options tourne en permanence. Un
interrupteur muet oblige à activer pour juger, puis à désactiver — deux gestes
pour une information qu'on pouvait donner d'avance. C'est aussi là qu'on voit
le résultat d'un réglage de qualité sans retourner en piste.

Hors salon, le ping dit **`hors salon`** et non `0 ms` : « 0 » se lirait comme
« instantané », et c'est exactement le mensonge que le compteur refuse déjà de
faire avec `CO:000` tant qu'il n'a rien reçu.

#### Vérifié

Ouvert en navigateur réel, les deux interrupteurs allumés à la main :
`CO:001 · 847 ms · 19 fps` (mesure headless, machine à froid), la classe
`perf` posée, les deux drapeaux persistés dans `localStorage`. Puis **tout
éteint** : le compteur revient à `CO:001` et la classe part.

> ⚠️ Ce dernier point a cassé au premier jet : `appliquerPerf()` repeignait
> l'aperçu mais pas le compteur, et éteindre les interrupteurs laissait
> `CO:001 · 41 fps` affiché **dix secondes** durant, jusqu'à la prochaine
> cadence du serveur. C'est le genre de chose qu'un test sur écran figé ne
> voit pas — d'où `peindreCompteur()`, méthode et non fermeture : le même
> coin est repeint par deux raisons différentes, et deux copies auraient fini
> par diverger.

`tsc` client et serveur verts, 13 bancs verts, build vert, **aucune erreur
console**.

### Les effets : cinq allocations par image, supprimées

Le portail en vol devait savoir, **chaque image**, qui il croisait dans sa
ligne. On faisait `filter().sort()[0]` — et `[...rivals.values()]` juste
après. Soit **cinq tableaux neufs et deux tris par image**, pour ne retenir que
le plus petit des distances. À 60 images/s : trois cents objets jetés à la
poubelle par seconde pendant que la boule file. La visée des bots faisait de
même, avec `[...botsEnCourse(), null].find(...)`.

Un **seul tour de boucle** par famille, avec un minimum tenu à la main, donne
exactement le même résultat — le minimum est indépendant de l'ordre.

| | avant | après |
|---|---|---|
| portail (collision) | 452 ns/image | **284 ns/image** (×1,6) |
| visée d'un bot | 394 ns/image | **172 ns/image** (×2,3) |
| tableaux jetés, portail en vol | 5 par image | **0** |

*(Micro-benchmark isolé, 500 000 itérations, 10 bots dont 9 actifs et 9 rivaux.
Confirmé sur trois exécutions : portail 323-536 → 178-331 ns, visée 340-404 →
61-65 ns.)*

Le `null` en bout de la liste de visée ne servait à rien : sa valeur de retour
est la même que celle de l'absence de résultat, et le code juste en dessous
traite déjà les deux de la façon identique.

### Un sort qui bug : on le compte, on ne le devine pas

« Un sort qui bug ou qu'on cumule », ça se vérifie — et ça ne se voyait pas.
`test-sorts.html` gagne un bouton **« Mesurer »** qui rejoue les **dix sorts**
un par un en piste figée, mesure ce que chaque image coûte **AVEC** lui, et
compare à une image de référence **SANS**. Puis il vérifie trois règles :

| vérifié | verdict observé |
|---|---|
| chaque sort s'applique vraiment | **10/10**, aucun refus |
| **deux sortes tiennent ensemble** (🛡️ + ☠️) | **les deux tiennent** |
| la **file FIFO** des deux slots | **le plus ancien part** |

Deux pièges, tous deux découverts *en mesurant* — le banc était faux avant :

> 1. **Le moniteur plafonne à 60 images/s.** Tous les écarts tombaient à
>    16,67 ms : le navigateur **attend** la balayage, il ne travaille pas plus
>    longtemps. Un sort qui coûte 0,4 ms ne bouge donc rien tant qu'il ne fait
>    pas déborder le budget. Chercher une différence sur la médiane est stérile
>    — le banc compte désormais les **sursauts** (images ≥ 1,5× la médiane),
>    c'est ça, et non la médiane, que le joueur voit.
> 2. **Un sort « sur soi » ne passe pas par `subir`.** Vent, Grue, Armure, Thé
>    et Miroir sont des sorts que l'on **lance** : `subirSort` ne les connaît
>    pas et les refuse en silence. Le banc déclarait donc « refusé » cinq sorts
>    sur dix — et mesurait le coût de rien du tout. Désormais : `cible ===
>    'soi'` → `lancer()`, sinon → `subir()`.

Le guichet de test gagne deux méthodes : `donner(...)` est devenu
**variadique** (c'est ce qui permet de mettre deux rouleaux en main, la règle
normale du jeu, et donc de tester le cumul), et **`oublier()`** remet tous les
effets à zéro d'un coup. Sans ce dernier, le nettoyage passait par le Thé — qui
est lui-même un effet de trois secondes : chaque ligne du tableau aurait
traîné le rouleau d'avant, et on aurait mesuré le nettoyage à la place du sort
suivant. `demarrer()` ouvre enfin la porte aux bancs automatiques, et
`test-sorts.html?auto=1` enchaîne la course et la mesure sans clic.

**Où vit l'émulation ?** Sur `test-sorts.html`, et non dans `diagnostic.html`
— qui y renvoie pourtant. Le diagnostic reconstruit sa propre scène sans le
jeu ; l'émulation a besoin du **vrai** jeu, canvas et boucle compris, et
`main.ts` importe `style.css` en global : chargé dans le diagnostic, ce CSS
poserait un `overflow: hidden` sur `<body>` et cacherait le rapport sous la
première ligne. La page de banc EST le diagnostic des sorts.

Vérifié : `tsc --noEmit` vert, build vert, **13 bancs au vert**, et le banc de
mesure tourne sous Chrome (protocole DevTools — le headless `--dump-dom` ne
service pas `requestAnimationFrame`, le DOM y reste figé sur la première image)
sans **une seule erreur console**.

## 🧹 Le ménage : six exports morts, et deux qui étaient des pièges



`tsc --noUnusedLocals --noUnusedParameters` ne signalait **rien**. Le code mort
n'était pas du code mort *visible* — c'était des exports que plus rien
n'importait, et un scan des références dans `src/`, `tools/`, `server/src/` et les
pages de banc en a sorti six :

| supprimé | où | pourquoi |
|---|---|---|
| `AFFLICTIONS` | parchemin.ts | une liste **recopiée** — voir plus bas |
| `possessions()` | boutique.ts | le drapeau `possede` vient du même `left join` |
| `debiter()` | profil.ts | le débit est écrit dans la transaction de l'achat |
| `nomPays()` | pays.ts | un accessor jamais appelé |
| `authDispo()` | auth.ts | `avecSession` teste déjà `if (!auth)` |
| `BIOMES_EN_PAUSE` | biomes.ts | l'étagère devenue vide : une liste, rien d'autre |

⚠️ **DEUX DES SIX ÉTAIENT DES Pièges, PAS DU CODE INUTILE.**

`AFFLICTIONS = ['kusarigama', 'fumigene', 'senbon']` disait ce que le
🍵 **Thé Purificateur** nettoie. Personne ne la lisait : le thé mettait à zéro
trois **minuteurs**, écrits à la main dans `main.ts`. Deux listes du même ensemble,
dont une seule faisait le travail — et le jour où une affliction de plus est
arrivée, on l'a ajoutée au minuteur et oubliée dans la table. Aucun test n'aurait
vu la différence : la table ne servait à rien, elle ne pouvait rien faire.

> Une recopie ne ment jamais quand on la relit ; elle ment quand on écrit **à
> côté** d'elle — c'est-à-dire au moment précis où personne ne la relit.

`debiter()` était le symétrique de `crediter()`, avec le même
`update … where ${col} >= $1`. **La factorisation aurait cassé l'achat** : le
débit ouvrirait sa propre connexion pendant que la boutique tient l'article en
`for update`, et un refus en aval ne remonterait pas le débit. Le genre de
refactorisation qui passe la revue parce qu'elle supprime du code, et qui ne se
voit qu'en production, sur un double-achat refusé.

Les deux avertissements sont désormais écrits **là où l'onIRA lire le code** —
dans `acheter` et dans le bloc `the` de `main.ts` — et non dans les fichiers
d'où le code a disparu. Un avertissement dans un fichier vide ne prévient
personne.

`montant(a.prix_hisui ?? 0, 'hisui', 14)` affichait **« 0 Jade »** pour une ligne
dont les deux prix sont nuls — c'est-à-dire exactement le cas que le serveur
refuse d'acheter (`raison: 'indisponible'`). Le bouton restait actif : on
proposait donc un achat impossible, à un prix qui n'existait pas.

Le cas est rare, mais il ment sur le seul chiffre que le joueur connaît — le
prix, qui est la raison d'être de l'écran. Un article sans prix affiche désormais
« Indisponible », bouton inactif.

⚠️ **Le message de la boutique vide ne dit pas « hors ligne ».** On peut très bien
courir en ligne pendant que les comptes, eux, sont en panne : le joueur lirait
« hors ligne » en sortant d'une partie en ligne, et ne croirait plus rien d'autre.

## 🎴 Le menu Jouer : trois modes en tuiles

```
┌────────────┬────────────┬────────────┐
│ ⚔️ Course  │ ♾️ Course  │ 🚧 En cours│
│    VS.E    │  Infinity  │  de Dev…   │
├────────────┴─────┬──────┴────────────┤
│  🥷 Ton guerrier │  🏋️ Entraînement  │
└──────────────────┴───────────────────┘
```

Une colonne de cinq boutons empilés donnait cinq lignes à lire de haut en bas.
En tuiles, les trois **modes** se voient ensemble et se comparent — on choisit,
on ne parcourt pas une liste de commandes.

⚠️ **Les trois portent les mêmes noms que les catégories du classement.** Ce
n'est pas une coïncidence : on choisit son mode ici et l'on va lire son score
là-bas. Deux vocabulaires pour la même chose auraient laissé la traduction à la
charge du joueur.

⚠️ **« Course VS.E » ne lance rien : elle OUVRE l'écran « Jouer en ligne ».**
Il y avait ici trois boutons — partie rapide, créer un salon, rejoindre — qui
doublaient tous les trois ce que cet écran propose déjà, champ de code et liste
des salons ouverts en plus. Les garder en double obligeait à choisir sa porte
avant de savoir ce qu'il y avait derrière : on lançait une partie rapide sans
voir qu'un ami tenait un salon ouvert. Ils n'ont pas disparu — ils ont rejoint
le seul écran qui les rassemble tous.

### La grille à six colonnes

Trois tuiles en haut, deux en bas, **sans une seule règle conditionnelle** :
la grille a **six** colonnes, une tuile ordinaire en occupe deux, une tuile
`large` en occupe trois. Six est le plus petit nombre divisible par 2 et par 3,
et c'est tout le mécanisme.

⚠️ **Ce n'est plus un plancher de 96 px qui tient la rangée, mais le RAPPORT du
dessin.** Les tuiles portaient un texte, donc une hauteur minimale : sans elle,
la tuile suivait son texte et les trois n'avaient plus la même hauteur — une
rangée en dents de scie se lit comme un défaut. Maintenant chaque tuile est une
image : `aspect-ratio` la tient, et trois images de même rapport font toujours
trois tuiles de même hauteur, quelle que soit la largeur de l'écran.

⚠️ **La promesse en petit a disparu avec le texte.** « Contre de vrais joueurs »,
« Jusqu'aux flammes » : ces lignes existaient parce qu'un sigle qu'il faut
deviner fait hésiter devant le bouton. Les dessins disent la même chose sans un
mot — un torrent, des bambous, un panneau de chantier. Le sens n'est pas perdu
pour autant : il vit dans l'`aria-label` de chaque tuile, qui est ce que lit un
lecteur d'écran, et il est resté écrit en toutes lettres dans l'aide.

## 🖼️ Les dessins du menu

Les boutons de « Jouer » et l'écran des salons sont des **dessins faits à la
main**, scannés, détourés et posés tels quels.

| Dessin | Ce qu'il devient |
|---|---|
| Un torrent bleu | ⚔️ la tuile **Course VS.E** |
| Des bambous, ruban NEW | ♾️ la tuile **Course Infinity** |
| Un chantier, panneau DEV | 🚧 la tuile du **troisième mode** |
| Un avis de recherche | 🥷 le **choix du guerrier** |
| Une enseigne peinte | 🏋️ l'**entraînement** |
| Une flèche dorée | ← le **retour**, dans tous les en-têtes |
| Une plaque rose et un sceau jaune | 🔑 le **code de salon** et son bouton |
| Une planche de bois à quatre rangées | 🪵 la **liste des salons ouverts** |

### Ils vivent dans `src/ui/`, pas dans `public/`

⚠️ Et c'est la réponse au piège qu'on a payé sur le bouton pause. Une image de
`public/` n'est pas touchée par Vite : son adresse reste littérale, et une
adresse **relative** écrite dans la feuille de style se résoudrait en production
contre `/assets/`, où la feuille est empaquetée — donc un 404, invisible en
développement. Sous `src/`, Vite réécrit chaque `url()`, y met une empreinte, et
**refuse de compiler** si le fichier manque. Le défaut ne peut plus atteindre le
joueur.

⚠️ **Jamais d'adresse rangée dans une variable CSS.** C'est exactement ce qui
avait caché le problème la première fois : chaque dessin est cité en clair dans
sa règle, là où l'empaqueteur peut le voir.

### Découpés dans le navigateur, faute de mieux

La planche arrive en **un seul scan**, couché d'un quart de tour, huit dessins
sur la même page. Ni Python, ni ImageMagick, ni `sharp` sur cette machine — mais
le navigateur sait décoder un WebP, pivoter, découper et ré-encoder. Le découpage
s'est donc fait dans une page, et un petit serveur local a reçu les morceaux.

Les limites de chaque dessin ne sont pas pointées à la main : on cherche les
**composantes connexes** de l'encre, après un léger épaississement qui recolle
les traits d'un même dessin sans souder deux dessins voisins. Le cadre très pâle
de la page les soudait tous : il a fallu durcir le seuil d'encre.

⚠️ **En WebP, pas en PNG : 250 ko au lieu de 1,3 Mo** pour les mêmes images. Un
scan est une photo — du grain partout — et le PNG ne sait pas l'abréger.

### ⚠️ Les tuiles ne sont PAS détourées, et c'est une correction

Au premier passage, les huit dessins étaient allés au détoureur. Le torrent de
« Course VS.E » en est ressorti **éteint** : ses blancs d'écume et ses bleus les
plus clairs tombaient dans la distance du papier, ils sont donc devenus
transparents — et le fond sombre du menu est passé au travers. Une scène de
neige et d'eau vive affichée en bleu nuit.

La règle est donc la forme du dessin, pas l'habitude :

| | |
|---|---|
| **Rectangulaire** (les trois tuiles) | aucun détourage — le dessin garde son papier, et toutes ses couleurs |
| **Découpé** (bandeaux, flèche, plaque du code) | détouré, mais au ras : on mange le papier depuis les bords, sans décomposer les pixels de bordure |

Le détoureur du bouton pause décompose les bords anticrénelés pour éviter un
liseré pâle ; c'est ce qu'il faut pour un dessin posé sur un fond sombre, et
c'est précisément ce qui mangeait les clairs d'une scène. Les pièces découpées
passent donc par un remplissage depuis les bords qui ne touche à aucune couleur.

⚠️ **Le papier, c'est « clair ET gris ».** Premier essai : on effaçait ce qui
était à moins de 24 de la teinte échantillonnée dans un coin. Trop étroit — le
scan n'a pas un blanc uniforme, et il restait un liseré pâle autour
d'« Entraînement » et du panneau de chantier. La règle porte maintenant sur la
CLARTÉ (plus de 196) et sur l'absence de teinte (saturation sous 0,22) : le rose
de la plaque du code et le bois du tableau, eux, ont une teinte franche et
restent, même très clairs.

⚠️ **Et l'on repasse pour le halo.** Les pixels anticrénelés, entre le papier et
le trait, sont un peu moins clairs : un second passage les efface (seuil 172),
mais SEULEMENT s'ils touchent ce qui vient de partir. Mesuré sur le bandeau de
l'entraînement : 14 193 pixels, là où le premier essai n'en avait vu aucun.

### Les personnages, en noir pour de bon

Ils étaient noirs par accident : leurs corps blancs, détourés, laissaient voir le
fond sombre du menu. En rendant ses couleurs à la scène, ils sont redevenus
blancs — et le joueur les voulait noirs.

Ils sont donc **peints** en noir, corps par corps : un remplissage depuis un point
intérieur, borné par les traits du dessin. Le personnage de gauche a demandé une
autre règle — son corps est gris-blanc au milieu d'une eau bleu pâle, donc c'est
la SATURATION qui les sépare, pas la clarté. Noirs dans l'image, ils le restent
quel que soit le fond.

### Les mots des dessins, plus nets

« Entraînement » et « Course Infinity » sont écrits à la main sur des fonds
colorés : au format d'une tuile, ils se lisaient mal. Le contraste et la
saturation sont donc poussés **au découpage** (×1,3 et ×1,2), une fois pour
toutes — pas au rendu, où un filtre CSS coûterait à chaque image affichée.

### 🌊 L'eau coule

Le dessin de « Course VS.E » est un torrent : figé, il n'en a que la forme.

Un **second calque** ne porte que les pixels bleus du torrent. Ils ne sont pas
détourés à la main mais choisis par leur **teinte** (172° à 246°), ce qui écarte
le violet des berges et le noir des silhouettes. Une lueur traverse ce calque en
biais, sans fin : ce qui bouge est la **lumière sur l'eau**, pas le dessin —
déplacer l'image l'aurait déformée ou aurait laissé un trou derrière elle.

⚠️ **Le calque s'arrête au cadre.** Les deux bandes grises, en haut et en bas du
dessin, sont d'un bleu-gris qui tombe dans la même teinte que l'eau : la lueur
leur passait dessus, et c'est le cadre qui semblait couler.

⚠️ **Et le nom passe AU-DESSUS de la lueur** (`z-index`), sinon elle lui glisse
sur les lettres.

**🎋 L'eau des bambous coule aussi**, sur la tuile Infinity : quatre segments
cyan, choisis par la même règle de teinte, que le violet du fond et le vert des
bambous ne franchissent pas.

⚠️ **Les deux lueurs ne battent pas ensemble** : 3,8 s pour le torrent, 4,6 s
pour les bambous. Synchronisées, deux tuiles voisines se seraient lues comme un
clignotant.

### 🖌️ L'effet pinceau

Les dessins portent leurs propres mots ; ceux que le JEU écrit — un pseudo, le
nom du guerrier choisi, un code de salon — devaient leur ressembler, sinon
l'écran se lit en deux voix.

Pas de police d'écriture chargée pour ça : un fichier de plus à attendre, et un
rendu qui saute quand il arrive. Le texte est **masqué par une trame d'encre**
(`encre.webp`, fabriquée au canvas : des traînées dans le sens du geste, et des
manques là où le poil du pinceau saute). La lettre garde sa couleur — crème sur
les bandeaux sombres, brun sur le bois clair.

⚠️ **Un navigateur qui ignore `mask-image` affiche le texte normalement.** On
perd le grain, jamais le mot.

### 🪵 La planche des salons

Le dessin porte **quatre rangées** ; la liste en affiche zéro, deux ou dix. Il ne
pouvait donc pas servir de fond tel quel — les traits ne seraient jamais tombés
sous les vrais salons. On en tire deux choses : le **cadre**, découpé en
`border-image` depuis `salons-cadre.webp` (la planche recadrée au ras du dessin,
sans la marge transparente qui décalait le cadre), et une **trame de bois** prise
entre deux rangées dans la planche d'origine, répétée à l'intérieur. Chaque salon
est une ligne soulignée à l'encre, comme sur le dessin, et toute la ligne est le
bouton pour rejoindre.

⚠️ **La découpe en neuf morceaux s'arrête avant les traits dessinés** : 19 px en
haut, 29 px à droite, 32 px en bas, 15 px à gauche. Plus large, elle emportait le
début des rangées, qui réapparaissaient en petits tirets noirs le long du bord.
C'est `border-width` qui agrandit le cadre et la partie marron, sans toucher à
cette découpe.

## 🎬 Les boutons répondent

Deux registres, et ils ne parlent pas au même joueur.

**Le pressage vaut partout, doigt compris.** C'est le seul retour dont dispose
un téléphone — pas de survol, pas de curseur — et il n'en avait aucun qui DURE :
`scale(0.97)` sans transition, c'est un saut, pas un geste. Descente sèche
(0,07 s), remontée qui rebondit (0,22 s, courbe qui dépasse) : c'est l'asymétrie
qui donne la matière. La pause du HUD s'enfonce aussi — c'est le bouton le plus
touché du jeu, et toujours en pleine course.

**Le survol reste sous `hover: hover` et `pointer: fine`.** Sur un écran
tactile, `:hover` reste COLLÉ après le tap : le bouton qu'on vient de toucher
garderait son engrenage en rotation jusqu'au tap suivant. *Vérifié en fenêtre
mobile émulée : la requête média répond faux, et le pressage, lui, reste.*

| | Au survol |
|---|---|
| Plein | il se soulève de 2 px, son ombre se creuse |
| Discret (`.ghost`, `.secondary`) | sa bordure s'allume dans l'or de l'estampe |
| Onglet (`.seg`) | il s'éclaire **sans se soulever** — il vit dans une rainure |
| Retour `‹` | il part vers la GAUCHE : la direction dit la fonction |
| Mort (`:disabled`) | **rien** |

⚠️ **Un bouton mort ne bouge pas.** « En cours de dev… » qui se soulève promet
qu'il répond, et l'on tape dessus trois fois avant de comprendre : tout le
travail du liséré tireté serait défait par deux pixels.

⚠️ **L'icône vit dans son propre `<span class="ic">`.** Un nœud de texte ne se
transforme pas : dans « ⚡ PARTIE RAPIDE » d'un seul bloc, c'est l'étiquette
ENTIÈRE qui partirait avec l'éclair. Dix-huit boutons portent ce span, et chacun
a son geste — l'engrenage tourne, la coupe se soulève, l'éclair frappe, la
lanterne se balance, le torii grandit, le rouleau se déroule, le message part.
Une icône qui bouge dit ce que fait le bouton avant qu'on ait lu le mot.

⚠️ **Le bleu du lobby garde sa propre lueur.** Le survol général creuse une ombre
VERMILLON, et un bouton bleu posé sur un halo rouge a l'air d'une erreur de
rendu. La feuille balayée n'avait que deux cas : le retour au lobby, et le vert
du « prêt ».

⚠️ **Les tuiles de Jouer arrivent en `backwards`, jamais en `forwards`.** Une
animation en `forwards` garde la main sur `transform` APRÈS la fin : elle
écraserait le `translateY(-2px)` du survol, et les tuiles seraient les seuls
boutons du jeu à ne pas se soulever. `backwards` évite aussi de poser
`opacity: 0` sur la tuile elle-même — donc rien ne reste invisible quand le
mouvement est coupé. *Vérifié : animation coupée, les cinq tuiles restent à
opacité 1.*

⚠️ **Le bloc « mouvement réduit » ne nomme plus les boutons un par un.** Ils
étaient cinq, ils sont dix-huit : une liste nominative se serait désynchronisée
au premier bouton ajouté, et personne ne s'en serait aperçu — un défaut
d'accessibilité ne se voit pas sur l'écran de celui qui l'écrit. Le PRESSAGE, en
revanche, reste : il devient instantané, sans rebond. On coupe le mouvement
décoratif, pas le retour.

## 🧭 Le chemin de retour dans les menus

Les écrans retiennent **d'où l'on vient** dans une **pile**, pas dans un repère
unique. Ça peut sembler du détail — c'était la cause d'un vrai bug : dans un
salon, descendre au vestiaire *puis* à la boutique laissait le repère pointer
sur le salon. Le retour depuis la boutique sautait par-dessus le vestiaire, et
le retour suivant, se croyant au bout, **quittait le salon**. On perdait sa
place pour avoir voulu changer de couleur.

Une pile retient le chemin entier, quelle que soit sa profondeur. Les écrans
**racines** (titre, liste des salons, salon, résultats) l'effacent en y entrant :
on y arrive, on n'y revient pas — sans quoi un chemin abandonné renverrait plus
tard vers un salon déjà quitté.

### ⚔️ La seule exception : Course VS.E

La liste des salons est une racine, et le reste. Mais on y **descend** désormais
depuis la tuile « Course VS.E », et un retour qui renvoie à l'écran-titre fait
perdre sa place : on regardait les salons ouverts, on revient en arrière, et il
faut rouvrir « Jouer » pour retrouver les modes.

`showSalon()` garde donc les deux : l'effacement d'abord — un salon abandonné ne
laisse toujours aucune marche fantôme — **puis** on repose la seule marche qui
compte, et seulement si l'on venait de « jouer ». Toute autre arrivée reste une
racine, sans rien derrière elle.

```bash
npm run nav:test     # rejoue les parcours, dont celui qui sortait du salon
```

## 🎨 Le perso « + » traverse le réseau

Le « + » n'est pas un guerrier de la fiche : c'est un guerrier **plus un skin**.
Envoyer son seul identifiant ne suffisait donc pas — et le serveur ne
l'acceptait même pas dans sa liste, si bien qu'il devenait **Yasuke** au seuil.
Celui qui l'avait choisi se voyait bien ; personne d'autre.

Son skin voyage maintenant en une chaîne courte — `3a7a5c:e6c66a:oreilles` —
de forme fixe, que le serveur peut refuser sans rien connaître de nos couleurs.
Le rival compare **aussi le skin** avant de se reconstruire : deux joueurs sous
le « + » portent le même identifiant, et s'arrêter à lui les afficherait tous
les deux avec les couleurs du premier arrivé.

## 🎞️ Les animations : du Mixamo sur des boîtes

Les mouvements viennent de `.fbx` Mixamo déposés dans `animation/`. Ils sont
exportés **sans peau** : 65 os, aucun maillage. Impossible de les afficher tels
quels — nos guerriers sont des empilements de boîtes montés par `buildFighter`.

D'où le **reciblage**. On ne recopie pas les rotations Mixamo (leurs os n'ont ni
la même pose de repos ni les mêmes proportions que nos boîtes) : on lit la
**direction** de chaque membre dans le monde, et on cherche la rotation qui
pointe notre boîte dans ce sens-là. Ça marche quelles que soient les
proportions, et ça tient dans dix articulations.

### Chaque mouvement n'est cuit qu'une fois

Chaque dossier possède son jeu complet, donc le même `Defeated.fbx` s'y trouve
sept fois à l'identique. Cuits tels quels, **36 clips sur 55 étaient des
doublons stricts** et le poids compressé avait triplé — pour un rendu
rigoureusement identique.

Le fichier cuit range donc les mouvements dans `motifs`, et `clips` n'est plus
qu'un **annuaire** qui y renvoie : **67 entrées pour 20 mouvements distincts**.
Plusieurs guerriers partagent le même objet en mémoire. C'est invisible pour le
reste du jeu, et c'est ce qui rend l'organisation par dossiers viable sans
alourdir le téléchargement.

### Pourquoi cuire hors ligne

Les 79 fichiers pèsent **37 Mo**, plus 200 Ko de `FBXLoader` dans le bundle.
Une fois cuits et mutualisés : **34 Ko compressés** — plus de mille fois moins.
Le jeu garde sa promesse, rien de lourd à télécharger sur mobile.

```bash
npm run anims        # recuit animation/*.fbx → src/anims-cuites.json
npm run anims:test   # contrôle anatomique (à lancer après toute recuisson)
```

### La règle des dossiers, sans exception

`animation/hana/` n'anime **que** Hana ; à la **racine**, ça sert à tout le
monde. **Rien ne circule d'un dossier à l'autre.**

Le perso « + » descend quatre marches :

| # | On cherche dans | Exemple, s'il porte les cornes |
|---|---|---|
| 1 | son ornement | `animation/perso/oni2/` |
| 2 | le fonds commun du « + » | `animation/perso/` |
| 3 | **le guerrier de son style** | `animation/oni/` |
| 4 | la racine | `animation/` |

La 3ᵉ marche n'est pas un emprunt sauvage : c'est [`CUSTOM_STYLE`](src/roster.ts)
qui décide déjà de ses **réglages de jeu** et de son **allure** — cornes →
Oni-Maru, oreilles → Tamae, rien → Sasuke. L'ornement choisit un style, et ce
style va désormais jusqu'au mouvement. Le code lit la même table que le reste
du jeu : impossible que les deux divergent.

> On a essayé plus malin, et c'était une erreur : quand un fichier était
> identique dans plusieurs dossiers, on le promouvait en commun pour que
> Yasuke et Oni-Maru — dont les dossiers n'ont pas de course — ne restent pas
> sans. Résultat, **ils couraient avec le fichier de Hana**. Un dossier vide
> doit se voir, pas se combler en douce avec le bien d'un autre.

Quand un dossier offre à la fois un fichier **unique** et une **copie** qu'on
retrouve ailleurs, on garde l'unique : c'est lui qui dit quelque chose du
personnage. C'est ainsi que Hana court avec **son** `Run.fbx` et boite avec
**son** `Injured Run.fbx`, plutôt qu'avec le `Fast Run.fbx` présent dans quatre
dossiers.

Personne ne peut se retrouver figé : quand un mouvement manque, le guerrier
**retombe sur l'ancienne foulée calculée** — qui suit elle aussi la cadence,
donc il s'emballe quand même sous le vent et dans le sprint.

`npm run anims` termine par un **tableau de couverture** qui dit, pour chaque
dossier, ce qu'il fournit, ce qu'il emprunte à la racine, et ce qui retombe sur
la foulée calculée. C'est lui qui manquait : un dossier vide passait inaperçu.

> ⚠️ **`Running.fbx` n'est pas une course**, malgré son nom. Mesuré : les
> hanches tombent de 98 à 13 cm, le cap tourne de plus de 250°, et les deux
> pieds décollent ensemble à 80 cm. C'est une roulade acrobatique. Il est donc
> refusé partout où il se trouve — c'est le seul fichier du lot qui ne serve à
> rien.

Les huit guerriers ont aujourd'hui **11 mouvements sur 11**, y compris Kurokumo
et les trois variantes du « + ».

> Les **bots d'entraînement** (`bot.ts`) gardent leur maillage simple : ils n'ont
> pas de corps articulé, donc rien à animer. Seuls le joueur et les rivaux en
> ligne jouent ces mouvements.

### 🔥 La foulée qui s'emballe

Sous le **Souffle de Vent** et dans le **sprint final**, le coureur passe en
`courseRapide`.

Attention au piège : `Fast Run` est déjà la foulée de **tout le monde, en
permanence**. Lui « mettre Fast Run » sur ces deux moments n'aurait donc rien
changé à l'écran. Ce qui se voit, c'est la **cadence** : le même cycle joué à
**1,35×**. Ce chiffre n'est pas au jugé — c'est exactement le gain du Souffle de
Vent (`VENT_BOOST = 0,35`), donc les pieds ne patinent pas et ne courent pas
devant le coureur.

Le jour où un vrai clip de sprint atterrit dans un dossier, il est pris
automatiquement : `courseRapide` cherche d'abord un fichier à elle, et ne
retombe sur la course normale accélérée qu'à défaut.

La **gêne l'emporte sur la hâte** : empoisonné, on titube même porté par le vent
— sinon un sort offensif se verrait annulé à l'écran. Et les rivaux entrent dans
le sprint à **leur** distance, pas à la nôtre : dans un peloton de dix, chacun
son tour.

### Les gestes qui se superposent

🔥 **Le lancer** part sur le **portail, le senbon, la fumigène et le kunai** —
les quatre sorts qui quittent la main. Les sorts qu'on se jette à soi-même
(armure, thé, grue) n'ont rien à lancer.

Un coureur qui jette un sort **ne cesse pas de courir**. Le lancer, la frappe et
l'encaissement ne sont donc pas des mouvements à part entière : ce sont des
**gestes du haut du corps**, posés par-dessus la foulée. Les jambes continuent,
seuls le buste, la tête et les bras jouent le geste — sinon le lanceur patinerait
sur place au milieu de la piste.

Pendant un geste, le **verrou du bras armé se relâche** : le garder tiendrait la
garde et écraserait le lancer qu'on vient de déclencher.

L'encaissement se déclenche sur le **front montant** de `stumble`, guetté à un
seul endroit de la boucle — plutôt qu'aux cinq sources qui font trébucher (mur,
kunai, coup d'un rival, armure entamée…), dont une aurait fini par être oubliée.

### Ce que le nom du fichier ne dit pas

Un nom de fichier ment ; la courbe des os, non. La cuisson **mesure** chaque
clip et départage sur les faits :

- **une course doit boucler.** On compare la pose d'arrivée à celle de départ,
  rapportée à l'écart entre deux images. `Running.fbx` saute de 2,6 images à la
  reprise — et pour cause, ce n'est pas une course : les hanches y tombent de 98
  à 12 et dérivent de 436 sur le côté. C'est une roulade. Elle est **refusée**.
- **entre deux clips qui bouclent, le plus rapide gagne.** Hana avait hérité de
  `Run.fbx`, un jogging : elle levait les jambes deux fois moins haut que les
  autres et se serait lue comme une coureuse à la traîne, alors qu'elle avance à
  la même allure.
- **un saut doit avancer.** `Joyful Jump` est un saut de joie sur place ; c'est
  `Jump (2)` qui franchit l'obstacle.
- **le côté d'un virage se mesure.** Hana a deux fichiers nommés `Running Arc`
  et `Running Arc (1)` — les noms ne disent rien. C'est la **dérive latérale des
  hanches** qui tranche. Là où Mixamo nomme le côté (`Arc Left` / `Arc Right`),
  la mesure tombe d'accord avec le nom : de quoi lui faire confiance ailleurs.
- **une attaque doit frapper devant.** Dans les 7,57 s de `Hell Slammer`, la
  main droite ne passe devant la hanche qu'**une seule fois** : de 31 unités
  derrière à 40 devant, entre 0,80 s et 1,08 s. On ne garde que ça — joué en
  **0,26 s, soit exactement `ATTACK_TIME`**. Ce n'est pas décoratif : le jeu
  autorise une frappe toutes les 0,26 s, et en enchaînant les jarres le geste
  était relancé avant d'avoir fini. Il ne montrait jamais que son élan et
  bégayait.
- **un clip trop long est taillé autour de son geste.** `Fireball` dure 3,37 s :
  la main recule jusqu'à 1,5 s, se projette à 1,90 s, puis récupère. On garde
  1,35 → 2,45 s, joué une fois et demie plus vite. `Hell Slammer` dure 7,57 s
  pour une frappe qui en dure 0,26 dans le jeu : on ne garde que le coup.

### Le contrôle anatomique

Le reciblage est de la déduction : une erreur de repère et le guerrier court les
**genoux à l'envers**, sans qu'aucun typage ne bronche. `npm run anims:test`
joue les clips pour de vrai et mesure le squelette obtenu — les genoux se
replient-ils derrière, les coudes devant, les pieds touchent-ils le sol, les
bras balancent-ils à l'opposé des jambes, le bassin reste-t-il à hauteur d'homme.

C'est ce contrôle qui a établi le repère : le coureur avance vers **−Z** (le
décor défile vers +Z et sort derrière la caméra) et son buste se penche dans le
sens de la marche. Donc −Z devant, +Z derrière.

### 🔄 Le demi-tour

Tout le corps est modelé **face à +Z** : masque et menpo en z positif, queues,
écharpe, cape et pan de capuche en z négatif — leurs commentaires disent bien
« en arrière ».

Mais le jeu fait avancer le coureur vers **−Z**. Sans correction, le guerrier
courait **à reculons** : les queues de kitsune lui battaient devant le nez et
son visage était dans son dos.

`buildFighter` tourne donc la **racine** d'un demi-tour, plutôt que de déplacer
trente pièces une à une — une seule ligne, et rien ne peut être oublié. Mixamo
modelant lui aussi face à +Z, les deux repères coïncident et **la cuisson ne
retourne plus rien**. ⚠️ Les deux vont ensemble : toucher à l'un sans l'autre
fait courir tout le monde à l'envers.

Le contrôle en garde la trace, et il **déduit le sens du rig** au lieu de le
figer : quand la convention a changé, tous les contrôles d'angle ont basculé
d'un coup sans qu'aucun ne soit réellement faux. Ils s'adaptent désormais.

### 🧱 La course sur mur

`Wall Run.fbx` est à la **racine** : elle sert donc à tout le monde, quel que
soit le guerrier.

Elle avait d'abord été **refusée** — la cuisson exigeait qu'elle boucle, et son
raccord était à 8,5×. C'était une exigence déplacée : on ne court pas sur une
paroi en rond. Elle se joue **d'un trait**, du saut sur le mur jusqu'au lâcher,
et ses **0,93 s** couvrent presque exactement les **0,95 s** de `MUR_DUREE`.

Le rival la montre aussi : la manœuvre passe désormais par le réseau
(`{ t: 'mur', cote }`), relayée telle quelle par le serveur. Rien ne la
transmettait, alors que c'est la plus spectaculaire du jeu.

> ⚠️ **Le coureur se tient EN RETRAIT de la paroi** (`MUR_ECART = 0,5`). Son
> axe était planté au milieu du bloc : **0,76 de pénétration**, on ne voyait
> plus qu'un bras et une jambe dépasser. Viser la face ne suffit pas — le corps
> a une épaisseur, et c'est son axe qu'on positionne. Mesuré après correction :
> les plus fins gardent un souffle d'écart, l'épaulière d'Oni-Maru frôle de
> 0,15. C'est le chiffre à retoucher si le coureur paraît trop collé ou trop
> loin. La même correction vaut pour les **flancs de plateforme**.

### 🪞 Une seule paroi capturée, les deux jouées

`Wall Run` a été capturé sur la paroi de **gauche** : le buste y penche vers −X
et c'est la **main gauche** qui va chercher le mur. Rejoué tel quel à droite, le
coureur se penchait dans le vide.

Plutôt que réclamer un second fichier, on **retourne le mouvement**. Retourner,
c'est deux choses : **échanger les membres** (ce que faisait le bras gauche, le
droit le fait) et **retourner chaque rotation** — une réflexion à travers le
plan sagittal envoie le quaternion `(x, y, z, w)` sur `(x, −y, −z, w)`, ce qui
conserve les balancements avant/arrière et inverse les mouvements latéraux.
Mesuré : l'image obtenue est **exactement** l'inverse, à 0,0000 près.

Le **bras armé reste à droite** des deux côtés, et c'est voulu : on tient son
sabre de la même main où qu'on coure. C'est la seule asymétrie assumée.

> ⚠️ **Le clip penche déjà le buste de 0,48 rad.** Le jeu ajoutait 0,55 par
> dessus — réglés à l'époque où le corps restait droit, faute d'animation — ce
> qui portait le total à **59°** : le coureur basculait presque à l'horizontale.
> `MUR_PENCHE` est descendu à **0,18**, soit 38° au total. C'est le seul chiffre
> à retoucher si la pose ne plaît pas.

### 🕳️ Le garde-fou du sol

Les mouvements sont joués par un corps aux proportions qui ne sont pas les
nôtres : là où le personnage Mixamo rase le sol, nos boîtes le traversent. La
**glissade** était la pire — mains et bassin passaient jusqu'à **16 cm sous la
piste**, et le coureur semblait à moitié enterré.

Plutôt que de retoucher chaque clip, on relève le bassin de ce qui dépasse.
C'est un filet : il ne fait rien quand tout va bien, et aucun mouvement futur
ne pourra enfoncer un guerrier dans le décor.

On ne sonde que les **membres solides**. Les queues, capes et écharpes traînent
volontiers plus bas : les inclure relèverait le corps entier pour sauver un
bout de tissu, et la glissade se jouerait debout.



## ⏸ La pause — et pourquoi elle n'existe pas en ligne

Un bouton dans le coin haut-droit, au-dessus des rouleaux. Il n'apparaît qu'en
course : au menu ou sur l'écran de fin, il n'y a rien à arrêter, et le voile
masquerait ce qu'on est en train de lire.

⚠️ **En ligne, on ne met RIEN en pause.** Les autres continuent de courir. Figer
sa propre piste donnerait un écran menteur : on reprendrait cinq secondes plus
tard en ayant traversé cinq secondes d'obstacles sans les voir. Le voile s'ouvre
quand même — il faut pouvoir quitter — mais le jeu tourne derrière, et le texte
le dit franchement au lieu de laisser croire à un répit.

| | Hors ligne | En ligne |
|---|---|---|
| Le jeu | **arrêté** | continue |
| Le bouton | ▶ REPRENDRE | ↩ RETOUR À LA COURSE |
| La reprise | **3, 2, 1** | immédiate |
| Quitter | retour au menu | `net.leave()` **puis** retour au menu |

Le `leave` n'est pas une politesse : sans lui, le salon nous garderait en course
et les autres attendraient un coureur qui ne franchira jamais la ligne.

### Comment le jeu s'arrête vraiment

⚠️ **`dt` passe à zéro, et c'est tout.** Chrono, distance, sorts, flammes,
lourdeur : tout est écrit en `x += v * dt`, donc tout s'arrête de soi-même. Un
drapeau lu à **un seul endroit** ne peut pas être oublié dans un coin du code —
là où traiter chaque cas séparément aurait laissé passer quelque chose.

⚠️ **On consomme quand même le delta avant de le jeter.** `getDelta` remet le
compteur à zéro ; sans cet appel, le temps de la pause s'accumulerait et la
reprise l'avalerait d'un coup — le coureur ferait un bond de plusieurs mètres à
travers les obstacles. *Vérifié : 62 m avant la pause, 79 m une seconde et demie
après la reprise. Aucun saut.*


### ⏳ La reprise en 3, 2, 1

Reprendre ne relance plus la course à l'instant du clic. Le doigt qui vient de
toucher « Reprendre » est encore en l'air, loin de la piste : repartir tout de
suite, c'est se prendre l'obstacle qu'on avait devant soi avant d'avoir reposé les
yeux dessus. Trois secondes, et le **même 3-2-1 qu'au départ** — un décompte qu'on
connaît déjà n'a pas besoin d'être expliqué.

⚠️ **Le monde reste figé pendant le décompte, et le verrou des gestes reste mis.**
Un swipe nerveux pendant le « 2 » ne doit pas faire sauter le coureur avant le GO.

⚠️ **Pas de décompte là où rien n'était figé** : en ligne (la course a continué
sans nous — décompter ferait perdre trois secondes de plus à celui qui revient),
pendant le 3-2-1 du départ (qui est déjà un décompte, et qui repart tout seul là
où il s'était arrêté), et sur une fiche du tutoriel (la piste est gelée de toute
façon).

⚠️ **Il avance au temps BORNÉ de la boucle**, pas à l'horloge murale. Un onglet mis
en arrière-plan pendant le « 2 » ne reçoit plus d'images : à l'horloge murale, le
décompte expirerait sans témoin et la course repartirait pendant qu'on regarde
ailleurs.

Remettre en pause pendant le décompte l'annule et fige de nouveau.

*Vérifié dans une vraie course : 3 à 0 ms, 2 à 1 010 ms, 1 à 2 010 ms, GO à
3 010 ms. Le chrono reste à 29,0 s jusqu'au GO, puis repart. Une pause pendant le
décompte : le chiffre disparaît, et le chrono ne bouge plus.*

### ⌨️ La touche T, et le bouton discret

Sur PC, **T** met en pause et l'en sort.


⚠️ **Et l'aide le dit.** La touche **T** et les règles du mode sans fin —
cinq obstacles, les jarres qui alourdissent, le thé qui lave, le kunai qui fait
sauter le mur, la carte qui recommence — sont écrites dans l'écran **Aide**.
C'est le seul écran qu'un joueur ouvre pour comprendre ; des règles qui ne
vivent que dans le README ne servent qu'à nous.

> ⚠️ **Le bouton n'a longtemps répondu à rien, et mes essais ne l'ont pas vu.**
> `#hud` est en `pointer-events: none` — et il le faut, sinon ce calque avalerait
> les swipes destinés à la piste. Mais la règle s'**hérite**, donc elle éteignait
> aussi le seul enfant qui doit se laisser toucher.
>
> Le défaut est passé au travers parce que je déclenchais le bouton en
> JavaScript (`.click()`), ce qui **court-circuite le test de collision du
> pointeur** : le code s'exécutait, alors qu'un vrai doigt — et une vraie souris
> — n'atteignait jamais le bouton. Mesuré depuis : sans `pointer-events: auto`,
> `elementFromPoint` au centre du bouton rend `game`, le canevas du jeu ; avec,
> il rend `btnPause`.
>
> **La leçon vaut au-delà de ce bouton : un `.click()` ne teste pas qu'un bouton
> est cliquable.** Pour ça, il faut viser des coordonnées et vérifier ce qui se
> trouve dessous.
>
> Un toucher sur le bouton est aussi **arrêté** là (`stopPropagation`) : les
> gestes de jeu sont écoutés sur `document.body`, et sans ça deux appuis
> rapprochés sur la pause auraient lancé un **sort** en même temps.
⚠️ **Elle est lue AVANT le verrou des entrées.** Derrière lui, on pourrait mettre
en pause et jamais en sortir : il faudrait aller chercher la souris, ce qui vide
la touche de son intérêt.

⚠️ **Et elle lit le VOILE, pas `enPause`.** En ligne le voile s'ouvre sans rien
figer, donc `enPause` y reste faux : se fier à lui rouvrirait le voile à chaque
appui au lieu de le refermer — la touche ne servirait à rien précisément là où la
souris est la plus loin.

Le rappel « (ou la touche T) » n'apparaît que sur un appareil à **pointeur fin**
— une souris, donc un clavier. Sur un téléphone il parlerait d'une touche qui
n'existe pas, à côté d'un bouton qu'on a déjà sous le pouce.

**Le bouton, lui, a maigri : 34 px au lieu de 44.** Mais 44 px reste le minimum
tenable pour un pouce — en dessous, on rate le bouton et le geste devient un
**swipe**, c'est-à-dire qu'on saute au lieu de mettre en pause, en pleine course.

⚠️ On a donc réduit le **dessin**, pas la **cible** : un `::after` invisible
déborde de 6 px tout autour, ce qui rend 46 px de zone touchable sous un carré de
34. Le bouton paraît discret sans devenir difficile à viser.
### Le verrou des entrées

⚠️ **Un seul garde, dans `Input`, pas sept dans les gestes.** Les uns après les
autres, on en oublie un — et celui qu'on oublie est justement celui qui fait
sauter le joueur derrière l'écran de pause.

Un simple `pointer-events` sur le voile n'aurait pas suffi : les écouteurs vivent
sur `document.body`, donc les gestes faits **sur** le voile remontent jusqu'à
eux, et le clavier ne passe pas par le voile du tout. D'où `bloque()`, interrogé
par les quatre écouteurs (clavier, souris, `touchstart`, `touchend`).

*Vérifié : cinq touches et un clic pendant la pause, le compteur n'a pas bougé
d'un mètre.*

> ⚠️ Les styles de bouton vivaient sous `#overlay button` — or le voile de pause
> n'est pas dans `#overlay`. Ses deux boutons s'affichaient donc **nus**,
> rectangles blancs du navigateur au milieu d'un jeu sombre. Vu à l'écran, et
> corrigé en partageant le sélecteur : ces styles ne sont pas une affaire
> d'écran de menu, mais d'interface entière.
## ♾️ La course sans fin

Pas de ligne d'arrivée, pas de rivaux, pas de chrono : on court jusqu'à ce que
les flammes vous rattrapent, et l'on marque en **mètres**.

### 🟩 Un bouton plein, en jade

Dans le menu **Jouer**, « Course sans fin » est un bouton **plein**, comme
« Partie rapide » — mais vert au lieu de vermillon.

Il était en contour discret, ce qui le rangeait visuellement avec les écrans de
réglage alors qu'il **lance une course**. Ce sont les deux seuls boutons de cet
écran qui font partir tout de suite ; ils doivent se ressembler.

Et deux teintes plutôt qu'une, parce qu'ils sont voisins : sur un bouton qu'on
vise du pouce sans relire, la **couleur** dit lequel des deux on va lancer.

⚠️ Le jade `#3fa673` n'est pas le `#2f6050` du bouton « prêt » du salon. Ce
dernier est plus sombre et dit un **état** — « je suis prêt » — pas une action.

### La règle tient en une phrase

**Cinq obstacles encaissés, et c'est fini.** Chacun rapproche le feu d'un
cinquième ; au cinquième, il vous prend.

⚠️ **Cinq COUPS, pas cinq rencontres.** Deux façons de croiser un obstacle sans
rien payer :

| Ce qui arrive | Compté ? | Pourquoi |
|---|---|---|
| 🛡️ L'armure encaisse | **non** | C'est tout l'intérêt de l'armure. La faire compter quand même la viderait de son sens |
| 🧗 On escalade | **non** | On a franchi l'obstacle, pas subi. Le prix est déjà payé en vitesse |
| 💥 On trébuche | **oui** | La seule branche où l'on perd vraiment son élan |

Ce n'est pas trois règles mais une seule, et le code le dit : le compteur
s'incrémente **dans la branche du trébuchement**, celle qui casse la vitesse.
L'armure et l'escalade sont des branches sœurs, en amont ; elles ne peuvent pas
compter par construction, sans qu'on ait à les traiter à part.

**Le compteur ne redescend jamais.** C'était tentant — récompenser une longue
série propre en éloignant un peu les flammes — mais « cinq obstacles et c'est
fini » deviendrait « cinq obstacles rapprochés ». Une règle qu'on ne peut plus
énoncer en une phrase ne se retient pas, et le joueur ne saurait plus combien il
lui reste de droit à l'erreur.


### Ce que le mode retire, et pourquoi

**Pas de départ canon.** Le martèlement du 3-2-1 départage deux coureurs sur
quelques dixièmes — or ici on court seul, contre les flammes. Gagner 0,3 s sur
personne ne rapporte rien, et l'exiger avant **chaque** partie d'un mode où l'on
recommence beaucoup n'est plus un choix tactique : c'est une corvée à l'entrée.

⚠️ **On part donc à pleine vitesse** (22, la croisière). Laisser la vitesse de
départ à vide punirait le joueur pour un mécanisme qu'on lui a *retiré*, et il
passerait ses premières secondes à rattraper une lenteur qu'il ne pouvait pas
éviter.

**Quatre rouleaux sur dix.** La piste ne fait plus tomber que 🛡️ l'armure,
🕊️ le saut de la grue, 🍵 le thé et 🎯 le kunai. Les six autres visent un
**adversaire** ou parent un sort reçu — or on court seul : ils tomberaient sur
une cible qui n'existe pas. Un rouleau sur deux sans effet, ce n'est pas un mode
plus difficile, c'est un ramassage qui ment.

> ⚠️ Le 🎯 kunai est gardé sur demande, mais il vise lui aussi un adversaire :
> sans rival devant, il part dans le vide (« …mais tu mènes déjà ! ») et libère
> son emplacement. Il est donc, en l'état, un ramassage sans effet.



### 🟢🗺️ Les pots verts, versés à chaque carte bouclée

Ce que l'arrivée fait pour une course en ligne, la **fin de tronçon** le fait
ici : tous les 1 920 m, la carte recommence et la récolte est versée.

⚠️ **Boucler la carte NE REND AUCUNE VIE.** On garde le même droit à l'erreur du
premier mètre au dernier. Autrement, qui tient un tour ne perdrait jamais, et
« cinq obstacles » deviendrait « cinq par carte » — une règle qu'on ne peut plus
énoncer d'une phrase.

⚠️ **Un versement refusé n'est plus perdu.** Le serveur n'accepte qu'un
versement par minute ; en course ordinaire on ne verse qu'à l'arrivée, le cas ne
se posait pas. Ici on verse à chaque tronçon, et une carte bouclée un peu vite
passe sous le délai — la récolte est donc **remise de côté** pour le tour
suivant au lieu d'être jetée.

⚠️ **LA RARETÉ EXTRÊME EST VOULUE — ne la « corrige » pas.**

Un tronçon porte 0, 1 ou 2 pots, tirés au sort : 3 % deux, 17 % un, **80 %
aucun**. Et il faut **survivre à une carte complète** (1 920 m) pour encaisser.
Les deux conditions se multiplient.

Mesuré : des parties d'essai finissaient entre **175 et 1 238 m**, donc toutes
sous la barre des 1 920 m. En clair, **presque aucune course ne verse quoi que ce
soit** — c'est un exploit, pas un revenu.

Ça ressemble à un défaut d'équilibrage, et ç'aurait pu en être un : le réglage
vient des courses, où un tronçon = une course entière. La question a été posée,
et la réponse est de le **laisser rare**. C'est écrit ici pour que le prochain à
passer ne prenne pas cette rareté pour un oubli et ne monte pas le taux « pour
réparer ».

### 🏺 Les jarres alourdissent, le thé lave

Percuter une poterie ne coûte plus seulement l'instant du choc : **ça alourdit,
et ça reste**. Chaque jarre encaissée retire 7 % de vitesse de croisière,
définitivement — jusqu'au 🍵 **thé**, qui remet à neuf.

⚠️ **C'est ce qui redonne un rôle au thé.** Il ne lavait que les afflictions
(poison, chaînes, fumigène), toutes envoyées par un *adversaire* — donc
inexistantes ici. Un rouleau qui ne peut jamais rien soigner est un rouleau
mort ; celui-ci répond maintenant à un mal qu'on peut vraiment attraper.

⚠️ **Et il y a un plancher : 40 % de perte au maximum.** Sans lui, une poignée
de jarres ramènerait la course à l'arrêt et il n'y aurait plus rien à jouer —
juste à attendre les flammes. Assez pour que ça pèse, jamais assez pour que la
partie soit finie sans l'être.

**Une jarre ne compte PAS dans les cinq coups.** Elle se contourne sans rien lire ;
la faire compter doublerait sa punition et rendrait la règle des cinq impossible
à énoncer simplement.


### Un relevé de fin, pas un podium

⚠️ **Un podium à trois marches suppose trois coureurs.** En course sans fin il
n'y en a qu'un : deux marches restaient vides, et un podium creux se lit comme un
abandon — ou pire, comme des adversaires qu'on aurait manqués.

On montre donc les seuls chiffres qui aient un sens en solitaire :

| Ligne | Ce qu'elle dit |
|---|---|
| **Cette course** | Ce qu'on vient de faire — en évidence, c'est elle qu'on cherche des yeux |
| **Ton record** | Le meilleur de tous les temps. Quand on vient de le battre, il devient « Ancien record » et montre ce qui a été **dépassé** — « tu as fait 1240, ton record est 1240 » n'apprendrait rien |
| **Course précédente** · **Celle d'avant** | Les deux d'avant, pour voir si l'on progresse |

⚠️ **Il a fallu passer le stockage en JOURNAL chronologique.** Le tableau était
trié par distance et coupé aux dix meilleures : « les deux courses d'avant » se
mettaient alors à montrer des courses vieilles de plusieurs jours dès qu'on
enchaînait quelques parties moyennes, et une mauvaise course disparaissait
aussitôt de l'histoire. `chargerInfini` rend maintenant le journal (30 courses,
la plus récente en tête) et `meilleuresInfini` trie quand il s'agit de classer.
Deux questions différentes, deux lectures.

#### ⚠️ Le podium doit REVENIR — c'est l'invariant à ne pas casser

Le relevé ne remplace le podium **que** dans la course sans fin. Les trois autres
écrans de fin — entraînement, course en ligne, banc d'essai — n'en savent rien et
gardent leurs trois marches.

Tout tient dans une ligne :

```ts
this.el.podium.classList.toggle('hidden', !!opts.resume)
```

⚠️ **Le piège n'est pas « le podium disparaît en infini », c'est « il ne revient
pas après ».** Masquer sans jamais remontrer laisserait l'entraînement suivant
avec un écran de fin vide — et le défaut ne se verrait qu'en enchaînant les deux
modes dans cet ordre, ce que personne ne fait en testant une seule chose.

`toggle` avec un second argument **retire** la classe quand `resume` est absent :
le podium se rétablit donc de lui-même. Si un jour on remplace cette ligne par un
`add('hidden')` conditionnel, il faudra un `remove` en face.

**Pour le vérifier sans courir 1 920 m**, la console de développement offre
`__sorts.fin(n)` — il monte un podium de `n` coureurs à la demande :

```js
document.getElementById('podium').classList.add('hidden') // on simule l'après-infini
__sorts.fin(4)                                            // le podium doit revenir
```


### 🗺️ Les décors sont tirés au sort

Un cycle vaut trois **créneaux** de 640 m. En course sans fin, ils défilent
indéfiniment et **leur ordre est tiré au sort** — village, puis peut-être le
pont, peut-être la neige, puis un autre.

Trois règles, et chacune répare un défaut qu'on verrait tout de suite :

| Règle | Sans elle |
|---|---|
| **Le premier est toujours le village en flammes** | Ouvrir sur la neige un coup sur trois donnerait l'impression de tomber au hasard dans une partie déjà commencée |
| **Jamais deux fois le même d'affilée** | Deux créneaux identiques, c'est deux quarts de cycle du même décor — **960 m** — ça ne se lit pas comme du hasard, mais comme un bug d'affichage |
| **Tiré de la GRAINE, pas de `Math.random`** | La piste ne serait plus rejouable, ni identique pour deux joueurs qui la partagent |

⚠️ **L'ambiance suit le même tirage.** `ambianceA` accepte désormais l'ordre des
créneaux : sans ça on courrait dans la neige sous la lumière orange du village,
et l'on entendrait le crépitement des flammes au clair de lune. Le jeu ne
recalcule plus le décor de son côté — il le **demande** à la piste
(`track.biomeA`), seule à connaître le tirage.

Le tirage est **mémorisé** : chaque créneau dépend du précédent, et sans cache
`biomeA` referait toute la chaîne depuis zéro à chaque image *et* pour chaque
obstacle qui apparaît.

### ⚠️ La jarre dorée rendait les sorts qu'on avait retirés

Les quatre rouleaux du mode (armure, grue, thé, kunai) étaient bien filtrés…
pour les **rouleaux**. La jarre **dorée**, elle, tirait son sort ailleurs — dans
`buildJarrePlan` — et puisait dans la table complète. Elle rendait donc poison,
miroir, fumigène et chaînes : précisément les quatre écartés.

**Le banc ne l'avait pas vu parce qu'il vérifiait `tirerParchemin`, et la dorée
ne passe pas par là.** Une table filtrée ne suffit pas : il faut vérifier *tous*
les chemins par lesquels un sort peut arriver dans la main du joueur. Le banc
couvre maintenant les deux.

⚠️ Le nombre d'appels à `rng()` ne change pas avec la table — un seul dans les
deux cas. Le plan reste une pure fonction de la graine, et deux joueurs en duel
voient la même piste.
### 🏺 Le compteur de jarres

**En bas à droite**, petit et permanent, façon pièces de Mario Kart : `🏺 3 −21 %`.

⚠️ **Il porte le pourcentage, pas seulement le compte.** Un compteur seul dirait
« 3 » sans dire trois quoi ; ce qui manque, c'est de la vitesse.

⚠️ **Et il est ancré hors de la rangée du HUD.** `#hud` est un flex en ligne :
laissé dedans, le compteur se rangeait à *droite* du chrono, en plein dans la
bande où vivent les pastilles de dégâts — mesuré à l'écran, il mordait dessus.

Il occupe donc le **seul coin encore libre** : le haut porte le chrono, les
pastilles et la pause ; la gauche, la colonne de progression. Sa marge basse est
généreuse pour le remonter au-dessus de la zone où le pouce se pose sur mobile.

### 🎯 Le kunai fait sauter les murs

Sans rival devant, le kunai partait dans le vide. Il vise donc la **piste** : il
détruit le prochain **mur**, et rien d'autre.

⚠️ **Et il va TOUT DROIT.** Seuls les murs de **ta voie** sautent. Une lame qui
partirait en biais chercher le mur d'à côté ne se lirait pas — on la voit filer
devant soi — et elle rendrait le rouleau meilleur qu'il n'y paraît : il faudrait
deviner ce qu'il va choisir. Tout droit, on sait exactement ce qu'on détruit
avant d'appuyer. *(Vérifié : 0 tir en biais sur 338 destructions.)*

⚠️ **Le mur seulement.** Barrières et barres hautes se sautent ou se glissent :
elles ne coûtent rien à qui les lit à temps. Le mur est le seul obstacle qu'on ne
peut pas franchir proprement — on l'escalade, et l'escalade se paie en vitesse.
Un kunai qui ferait sauter n'importe quoi vaudrait beaucoup ou rien selon le
hasard de ce qui se présente ; limité au mur, il répond toujours à la même
question : « celui-là, je ne veux pas le grimper ».

Sans mur en vue, **le rouleau est rendu** : le gâcher sur un vide punirait d'avoir
appuyé une seconde trop tôt.

*Le banc le vérifie sur le vrai `Track` : 341 murs détruits sur 11 520 m, et zéro
destruction hors du plan des murs.*
### Le droit à l'erreur, en haut au milieu

Cinq pastilles : rouges pour les coups pris, creuses pour ceux qui restent. Sous
elles, un mot court (`reste 4`, puis `DERNIÈRE`).

⚠️ **Des pastilles, pas un « 2 / 5 ».** On lit un nombre de points d'un coup
d'œil, sans quitter la piste des yeux ; un chiffre demande de le lire *puis* de
le comparer au maximum. Sur une piste qui défile à 25 m/s, cette demi-seconde
est un obstacle raté.

Et le mot est **court** parce que la place l'est : le chrono tient le coin
gauche, les boutons le coin droit, il ne reste qu'environ 145 px au milieu sur
un téléphone étroit. « 6 avant les flammes » passait sous les boutons.
### Les flammes sont un effet d'ÉCRAN, pas un décor

⚠️ **La caméra est derrière le coureur et regarde devant : un mur de feu dans
son dos ne se verrait jamais.** Le brasier envahit donc l'image par le bas et
par les bords — là où l'œil le perçoit sans quitter la piste des yeux.

Tout est piloté par **une seule variable CSS**, `--proche` (0 → 1) : le jeu n'y
touche qu'au moment d'un coup, et la mise en scène (hauteur des flammes, emprise
sur les bords, éclat, vacillement) vit entièrement dans `style.css`. Écrire les
cinq paliers en dur des deux côtés aurait demandé de les tenir d'accord à jamais.

Deux détails qui font la différence :

- **Un feu de fond dès le premier mètre** (`--proche` part à 0,1). Sans lui, un
  joueur qui n'a rien encaissé ne verrait aucun feu et ne saurait pas qu'il est
  poursuivi. La règle doit s'apprendre en jouant, pas dans un écran d'aide.
- **Pas de `z-index`.** Il en portait un, et le brasier passait alors PAR-DESSUS
  le menu : à la mort, l'écran de fin s'affichait noyé d'orange et le bouton
  « rejouer » devenait illisible. `#overlay` se peint en `auto`, donc selon
  l'ordre du DOM — il suffit que le brasier soit déclaré avant lui.

Le feu qui poursuit **couvre** celui du village en flammes, côté son : les deux
se disputeraient le même bruit, et le joueur ne saurait plus lequel il entend —
or un seul peut le tuer.

### La piste se coud au fur et à mesure

Une course ordinaire est décidée d'un bloc. Sans fin, il n'y a pas de bloc : on
bâtit des **tronçons** de 1 920 m avec les mêmes générateurs, puis on décale
leurs mètres et on les rattache. La piste sans fin est faite des mêmes morceaux
que l'autre, mis bout à bout.

Trois pièges, tous traités dans `Track.etendre()` :

- **Les marges tombent au raccord.** Chaque générateur laisse des mètres calmes
  au début et dégage la zone de sprint à la fin. Les garder creuserait plus de
  150 m sans rien **à chaque couture** — un hoquet régulier que le joueur
  finirait par sentir. D'où les paramètres `depart` et `garde`.
- ⚠️ **Les plateformes à cheval sont repassées au générateur d'obstacles.** Une
  plateforme du tronçon précédent peut déborder sur le suivant ; le générateur,
  qui ne connaît que son propre tronçon, poserait des barrières sur les deux
  lignes restantes sans savoir que la troisième est prise. On obtiendrait une
  rangée **sans aucun passage** — le seul défaut vraiment injuste que cette
  piste puisse produire.
- **Les biomes bouclent.** `indexBiome` borne au dernier décor dès qu'on dépasse
  la longueur : sans modulo, on courrait sur le flanc du Fuji jusqu'à la fin des
  temps, ambiance sonore comprise.

Et **la vitesse plafonne**. `distance / COURSE_LENGTH` grandit sans borne quand
il n'y a plus d'arrivée : la croisière doublerait tous les deux kilomètres et le
jeu deviendrait injouable au bout de quelques minutes — non par difficulté, mais
par absurdité. On monte jusqu'au maximum d'une course ordinaire, puis on s'y
tient. La tension vient des flammes, pas d'une vitesse que personne ne peut plus
tenir.

### Ce que le banc vérifie

`npm run infini:test` fait courir le **vrai** `Track` sur six cycles (11 520 m),
sur six graines :

- le plan garde toujours de l'avance sur le coureur ;
- une course ordinaire, elle, s'arrête bien à sa ligne d'arrivée ;
- les biomes reviennent tous, et le 6ᵉ cycle rejoue depuis le premier décor ;
- ⚠️ **les coutures ne concentrent pas les rangées chargées** (4,9 % contre
  5,3 % ailleurs).

> ⚠️ Ce dernier test **compare**, il ne compte pas. Une première version comptait
> les rangées « bouchées » dans l'absolu et en trouvait 105 — y compris sur une
> course ordinaire, pourtant juste par construction. La mesure était donc fausse,
> pas la piste. Une mesure grossière reste utile si elle est grossière **partout
> pareil** : on regarde si les coutures sortent du lot, ce qui est la seule chose
> que le mode infini puisse avoir cassée.
## 🏆 Le classement — pourquoi le solo n'y entre pas

Trois onglets, et une règle qui explique tout : **seules les courses en ligne
remplissent le classement mondial.**

| Onglet | Ce qu'il montre | Où c'est gardé |
|---|---|---|
| 🌍 **Mondial** | Le meilleur temps de *chaque* joueur | Postgres, écrit par le serveur |
| 📱 **Local** | Tes meilleurs temps, solo compris | `localStorage`, sur l'appareil |
| 🕓 **Récentes** | Tes dernières courses en ligne | Postgres |

### Le chrono d'une course solo est déclaré par le navigateur

Il est donc réécrivable. Celui d'une course en ligne, non : à l'arrivée, le
serveur compare le temps annoncé à celui qu'il a lui-même mesuré, et **remplace**
l'annonce si l'écart dépasse 1,5 s (`RaceRoom`, message `finished`).

Un tableau mondial nourri de temps solo afficherait un 10 s intouchable dans la
semaine. Et un classement dont le premier est inatteignable ne motive plus
personne — il décourage exactement les joueurs qu'il devrait retenir.

D'où la conséquence architecturale, qui vaut d'être dite : **il n'existe aucune
route qui écrive un score.** `server/src/classement.ts` n'est appelé que par
`RaceRoom`, à la fin d'une course. Une route ouverte au navigateur, même bien
gardée, accepterait par construction un chrono venu du client.

Les temps solo ne sont pas perdus pour autant : ils vivent dans **Local**, où
personne d'autre ne les voit — donc où personne n'a de raison de les truquer.

### Une ligne par personne

Le mondial fait `distinct on (joueur)`. Sans ça, un joueur très régulier
occuperait les vingt lignes avec ses vingt meilleures courses, et le tableau ne
dirait plus rien de la communauté.


### ⚔️ / ♾️ Deux catégories, parce qu'elles ne se comparent pas

L'écran des scores s'ouvre sur un choix : **Course VS.E** ou **Course Infinity**.

⚠️ **Ce n'est pas un rangement, c'est une nécessité.** Une course se mesure en
**secondes** et le plus petit gagne ; l'infini se mesure en **mètres** et c'est le
plus grand. Les mêler dans un même tableau ne demanderait pas une colonne de
plus : il faudrait trier dans **deux sens à la fois**. Deux tables, deux tris,
aucune ambiguïté — et le titre de l'écran suit (« Meilleurs temps » / « Plus
longues courses »).

En Infinity, les trois onglets (Mondial · Local · Récentes) **disparaissent** au
lieu de se griser : « Mondial » et « Récentes » sont servis par le serveur, qui
ne connaît que les chronos. Les laisser en place promettrait trois lectures dont
deux n'existent pas.

Il n'y a donc pas de mondial des distances : le serveur devrait apprendre un
second mode de calcul, **et** se défendre contre les distances trafiquées —
puisque c'est le client qui les compte, exactement comme pour les chronos solo.

### 🏆 Le classement : trois catégories, trois lectures

L'écran s'ouvre sur la **catégorie** — ⚔️ Course VS.E · ♾️ Course Infinity ·
🚧 En cours de dev. — puis, dessous, les trois lectures.

| Onglet | Ce qu'on y voit |
|---|---|
| 🌍 **Mondial** | Les meilleurs de partout |
| 🗺️ **Géo** | Les meilleurs **d'un endroit qu'on choisit** — pays, puis département / région / ville |
| 🕓 **Récentes** | **Tes** courses, ton record en tête et en rouge |

⚠️ **« Local » s'appelle « Géo », parce qu'il n'était pas local.** Le mot
promettait « ce qui est sur cet appareil » ; ce qu'on y cherche, c'est *les
meilleurs de tel endroit*. Un onglet dont le nom décrit le stockage plutôt que la
question n'aide personne.

⚠️ **Le filtre n'apparaît QUE sous Géo.** C'est tout le sens de cet onglet :
« Mondial » montre les meilleurs de partout, « Géo » ceux d'un endroit. Le
laisser sous les trois ferait trois fois la même chose, et l'on ne saurait plus à
quoi sert lequel.

⚠️ **Une ligne sans pays est écartée dès qu'on filtre.** Les temps enregistrés
avant que le pays existe n'en ont pas ; les ranger sous « France » leur
inventerait une origine.

#### 🔴 Le record en tête de « Récentes »

Ta meilleure course remonte en première ligne, marquée 🏆 et **en vermillon**.

⚠️ **Une chronologie pure enterre le record dès qu'on rejoue** : après dix
parties moyennes, la meilleure est hors de l'écran et l'on ne sait plus ce qu'on
avait fait. Le reste garde son ordre, du plus frais au plus vieux.

Le vermillon est **distinct de l'or** de `.premier` : ce ne sont pas les mêmes
premières places. L'or dit « premier de tous », le rouge « ton meilleur à toi ».

#### ⚠️ Deux défauts trouvés en construisant tout ça

**Le pays n'était pas relu.** Il était bien *écrit* avec chaque temps local, mais
`chargerScores` l'oubliait en reconstruisant les objets — le drapeau s'affichait
juste après la course, puis **disparaissait au redémarrage**. Invisible en
jouant, visible seulement en relançant le jeu.

**Le serveur ne connaissait pas le pays du tout.** Ni colonne, ni champ dans les
lignes : il n'avait jamais quitté l'appareil. D'où la migration `005` et
l'origine qui voyage avec l'identité du joueur — dans une Map **privée**, pas
dans l'état synchronisé : les autres joueurs n'ont rien à en faire.

⚠️ **Le pays et la région sont DÉCLARATIFS.** Rien ne les vérifie et rien ne le
peut : le drapeau est une façon de se présenter, pas un recensement.
### 🔎 Chercher un pseudo — mais pas dans « Récentes »

Le champ de recherche a pris la place du bouton « Effacer ». Un classement
mondial sans recherche ne sert qu'à ceux du haut : au-delà de la première page,
on ne peut plus se trouver soi-même ni suivre un camarade.

⚠️ **Sous « Récentes », il disparaît.** Cet onglet ne contient que **tes**
courses : le seul pseudo qu'on puisse y trouver est le sien. Au mieux le champ
ne faisait rien ; au pire une lettre de trop vidait l'écran et l'on croyait
avoir perdu ses scores.

Et le champ est **vidé** en même temps qu'il est masqué. Cacher un filtre
encore actif serait le pire des deux mondes : la liste resterait amputée, et
la cause aurait disparu de l'écran.

Deux détails qui décident si elle sert vraiment :

- **Les rangs sont conservés.** Filtrer puis renuméroter donnerait la médaille
  d'or au 5ᵉ dès qu'il cherche son nom. La recherche montre **où l'on est**,
  elle ne réécrit pas le classement.
- **Accents et casse ignorés.** Les pseudos portent des accents, personne ne les
  tape pour chercher : `rene` doit trouver **René**. Sans cette normalisation,
  la recherche ne servirait qu'à ceux qui écrivent déjà juste.

Aucun appel réseau de plus : les onglets ont déjà en mémoire la liste qu'ils
viennent d'afficher. Interroger le serveur à chaque lettre aurait fait **une
requête par frappe** pour filtrer des données déjà sous la main.

### 📏 La liste écrasée à sept pixels

Sur une fenêtre basse, le classement ne montrait **plus rien** : un mince trait
entre le texte et le bouton OK, avec un bout de ligne coupé dedans.

Mesuré sur une fenêtre de 420 px de haut :

| | |
|---|---|
| Hauteur visible de la liste | **7 px** |
| Hauteur réelle du contenu | 763 px |
| Lignes lisibles | **0,13** |
| L'écran défilait-il ? | **non** |

Cette dernière ligne est la clé. L'écran **ne débordait pas**, donc n'offrait
aucune barre de défilement : la liste avait absorbé à elle seule tout ce qui
manquait, et il ne restait plus rien qui dépasse.

Un écran de menu est une **colonne flex**. L'en-tête, les deux rangées
d'onglets, la recherche et le bouton OK ont tous une taille dictée par leur
contenu : ils ne peuvent pas rétrécir sous elle. La liste, elle, **peut** — un
conteneur qui défile a un `min-height` implicite de **zéro**, puisque son
contenu est déjà réputé ne pas y tenir. Le navigateur fait donc la seule chose
possible : il prend tout le déficit sur le seul élément qui accepte de le
prendre. Plus la fenêtre est basse, plus la liste maigrit — jusqu'à disparaître.

La correction tient en un mot : `flex: none`. La liste **refuse de rétrécir**,
garde `min(son contenu, 52vh)`, et c'est désormais l'écran qui déborde — donc
qui défile, ce qu'il sait faire depuis toujours.

| | avant | après |
|---|---|---|
| Liste visible (fenêtre 420 px) | 7 px | **219 px** (≈ 4 lignes) |
| Bouton OK atteignable | oui | oui |
| Liste visible (téléphone 812 px) | 422 px | 422 px |

⚠️ **Rien ne bouge sur un téléphone normal.** Le `flex: none` ne se voit que
là où la place manquait vraiment ; ailleurs la liste faisait déjà sa taille.

⚠️ **Trois autres listes avaient le même défaut** et sont corrigées de la même
façon : celle des salons, celle des joueurs du lobby et le podium de fin de
course. Le défaut ne venait pas du classement mais du **motif** — une liste qui
défile, seule élastique au milieu d'éléments rigides.

### 🌍 Les couleurs qu'on porte

Dans l'écran **Compte**, on choisit un **pays** et, dessous, une **région** ou
une **ville**. Le drapeau apparaît alors à côté du nom dans les classements.
Tout est dans [src/pays.ts](src/pays.ts) — **194 pays**.

⚠️ **Aucun compte n'est nécessaire**, et c'est le point. C'est un réglage
**local**, comme le pseudo : se déclarer breton ou marocain est une façon de se
présenter, pas une identité vérifiée. Le bloc est d'ailleurs placé **au-dessus**
de tout ce qui parle de connexion — plus bas, il laisserait croire qu'il faut
d'abord s'inscrire.

**Le drapeau ne coûte aucune image.** Les codes ISO à deux lettres se
convertissent en émoji en décalant chaque lettre vers les *indicateurs
régionaux* (`0x1F1E6 - 65`) : `FR` → 🇫🇷. Deux points de code, et le système
dessine le drapeau. Embarquer 194 images aurait pesé plus que le jeu.

**Ce qu'on propose sous le pays — trois niveaux, par ordre de finesse :**

| Niveau | Qui | Exemple |
|---|---|---|
| 🏘️ **Département** | 🇫🇷 France | ses **101 départements**, numérotés : `29 Finistère` |
| 🏞️ **Région** | **25 pays** — 🇧🇪 provinces, 🇨🇭 cantons, 🇯🇵 préfectures, 🇺🇸 États, 🇲🇦 🇩🇿 🇹🇳 🇸🇳 🇨🇮 régions… | 🇯🇵 47 préfectures, 🇺🇸 51 États |
| 🏙️ **Ville** | les 168 autres | 🇨🇳 Pékin · Shanghai · Canton |

⚠️ **C'est une PRIORITÉ, pas un mélange** : le plus fin d'abord, et jamais deux
échelles dans la même liste. « Bretagne » et « Finistère » côte à côte ne se
comparent pas — on ne saurait plus ce qu'on choisit.

⚠️ **Et l'étiquette du champ suit.** Appeler « Région » les cent-un départements
français serait aussi faux que d'appeler « Ville » les provinces belges : le
joueur chercherait la sienne dans un menu qui ne l'a pas. Le menu ne devine pas,
il demande à `niveauDe()`.

⚠️ **ON NE DÉTAILLE QUE CE DONT ON EST SÛR.** Inventer les provinces d'un pays
qu'on connaît mal serait pire qu'un menu court : le joueur y lirait des noms
faux, et l'erreur nous serait invisible — c'est de la donnée, pas du code, aucun
typage ne la rattrape. Les 168 pays restants gardent donc leurs trois villes, un
plancher honnête. En détailler un de plus est **une ligne** dans `pays.ts`.

Le format est compact à dessein : en tableaux imbriqués, ces quelques milliers de
noms auraient fait autant de lignes que personne ne relit. **L'ordre du fichier
est celui du menu** : on ne trie pas alphabétiquement, et la capitale — ou le
département n° 1 — vient en tête.

*Une exception assumée : le **Saint-Siège** n'a qu'une entrée. C'est un État
d'un demi-kilomètre carré ; lui inventer deux villes serait faux, et la fausseté
coûte plus cher ici qu'un menu court.*

Trois règles tiennent le reste :

- **L'étiquette suit ce que la liste contient vraiment** — « Région » ou
  « Ville ». Appeler « Région » une liste de trois villes ferait chercher la
  sienne dans un menu qui ne l'a pas.
- **La région tombe avec le pays.** La garder ferait un *japonais normand*.
  Elle est aussi **revalidée au chargement** (`valider`) : un couple incohérent
  venu d'un `localStorage` modifié à la main se réduit au pays seul.
- **Le pays est figé avec le temps**, pas relu du réglage courant. Changer de
  pays ne doit pas réécrire l'histoire de ses courses passées. Il est
  `optionnel` dans `Score` — les vieilles sauvegardes n'en ont pas, et leur
  ligne s'affiche simplement sans drapeau.

Les 194 options sont bâties **une seule fois à l'allumage** : les recréer à
chaque ouverture de l'écran ferait ramer pour rien.

## 🟢 Les pots verts

Une poterie **jade**, plus grosse que les autres, qui contient de la monnaie.

> 🏋️ **Ils n'existent pas à l'entraînement.** Ils donnent de la monnaie, et
> l'entraînement se relance à volonté, seul, sans adversaire : les y laisser
> revenait à ouvrir un robinet qui aurait vidé la boutique de son sens.
>
> On sort **avant** le tirage du dé, et c'est le point : ne pas le consommer
> laisse tout le reste du plan intact. *Mesuré sur 4 000 courses* — 925 pots en
> ligne, **0 à l'entraînement**, et **4000/4000 pistes identiques par ailleurs**
> (mêmes jarres, mêmes positions, mêmes dorées). On s'entraîne donc sur
> exactement la piste qu'on jouera en ligne ; elle ne paie simplement pas.

Mesuré sur 3 000 courses :

| | |
|---|---|
| Aucun pot | **80,5 %** des courses |
| Un pot | 16,7 % |
| Deux pots | 2,8 % |
| Plus de deux | **jamais** |

### Le contenu : l'or toujours, le jade en plus

**Les deux monnaies ne s'excluent pas.** Un pot donne **toujours 1 à 10 Mon**, et
le jade vient **par-dessus** quand il vient — casser un pot n'est donc jamais une
déception, et trouver du jade ne prive plus de la récompense ordinaire.

Le jade se tire sur une **échelle** : plus la bande est étroite, plus la poignée
est grosse. Un seul tirage les départage, mesuré sur **20 000 courses** :

| Bande | Annoncé | Mesuré (sur 4 670 pots) |
|---|---|---|
| 1 à 3 jades | 12 % | 1 → 4,03 % · 2 → 3,98 % · 3 → 4 % |
| 3 jades | 7 % | le « 3 » monte à **11,07 %** |
| 4 à 5 jades | 3 % | 4 → 1,35 % · 5 → 1,18 % |
| aucun jade | 78 % | **78,39 %** |

La deuxième bande tombe **dans** l'intervalle de la première : c'est voulu, et
c'est ce qui fait de **3 la quantité la plus probable**. Les bandes disent des
probabilités, pas des plages qui devraient s'emboîter.

Le jade cumule les deux raretés — il faut d'abord tomber sur un pot (20 % des
courses), puis qu'il en contienne (22 % des pots) : on en voit dans **une course
sur vingt** environ.

### Un plafond n'est pas une rareté

Le premier jet tirait au sort **jarre par jarre**, avec un plafond à deux. Le
résultat mesuré était l'exact contraire de l'intention :

| | 1ʳᵉ version | corrigée |
|---|---|---|
| aucun pot | 11,6 % | 80,5 % |
| deux pots | **65,6 %** | 2,8 % |

La raison est arithmétique : une course compte des dizaines de jarres éligibles,
donc même une chance faible finit par atteindre le plafond presque à tous les
coups. On tire donc **le nombre d'abord**, puis où les poser — la rareté est ce
qu'on écrit, pas ce qui reste après coup.

### Le contenu voyage avec la graine

Comme le reste de la piste, le trésor est décidé dans le plan tiré de la graine
partagée : en duel, les deux joueurs voient le **même** contenu dans le **même**
pot. Le tirer à la casse donnerait du jade à l'un et des pièces à l'autre pour la
même poterie — on se disputerait un objet qui n'est pas le même.

> ⚠️ Le tirage consomme **trois nombres aléatoires, toujours**, même quand il n'y
> a pas de jade. Sans cette précaution, le nombre d'appels dépendrait du résultat
> du premier pot, et le **second** pot d'une même course tomberait ailleurs selon
> que le premier portait du jade ou non. Le plan doit rester une pure fonction de
> la graine, branche par branche.

### Le crédit est plafonné, pas vérifié

Le jeu annonce sa récolte à `/api/pot` ; le serveur la borne à **20 Mon et
10 Jade par minute** — le pire cas possible, soit deux pots donnant chacun le
maximum des deux monnaies **à la fois**. Les deux plafonds sont vérifiés
séparément : un plafond commun rejetterait le meilleur pot honnête du jeu.

⚠️ C'est un plafond, **pas une vérification**. Un client modifié peut réclamer ce
maximum. Le choix est assumé : c'est délibérément *moins* rentable que de courir
(100 Mon pour une victoire en ~75 s), donc tricher sur les pots fait **perdre**
de l'argent.

Pour vérifier vraiment, il faudrait que le serveur rejoue `buildJarrePlan` depuis
la graine — donc extraire les planificateurs de `track.ts`, qui importe Three.js,
dans un module commun sans dépendance graphique. Ce n'est pas fait.

## 🌀 L'enseigne — le titre est peint, pas affiché

L'écran-titre s'ouvre sur une chorégraphie de 3,4 s :

| | |
|---|---|
| 0,45 s | un shuriken traverse en tournant |
| 0,80 s | l'encre éclabousse dans son sillage |
| 1,25 s | un second shuriken repasse **en sens inverse** |
| 1,70 s | le pinceau descend, 黒鉄 se révèle **sous son trait** |
| 2,15 s | l'encre fraîche coule sous son poids |
| 2,55 s | KUROGANE sort du flou et se resserre |
| 2,90 s | le sceau s'appose — la signature de l'estampe |
| 3,40 s | tagline puis boutons, l'un après l'autre |

Le kanji n'est pas affiché puis décoré : il est **masqué**, et le masque balaie
de gauche à droite en suivant la pointe du pinceau. Le trait apparaît là où elle
vient de passer, jamais avant.

### Une seule classe pilote tout

Toute l'intro pend à la classe `joue` sur `#enseigne`. Sans elle, aucune
animation ne tourne et l'enseigne est simplement **là**, lisible.

C'est ce qui la rend sautable pour rien : un tap ou une touche retire la classe,
et l'écran est instantanément dans son état final — aucune transition à
interrompre, aucun minuteur à annuler. C'est aussi ce qui rend
`prefers-reduced-motion` presque gratuit.

Elle ne joue **qu'une fois**, au premier chargement. On repasse par le titre après
chaque course, et une intro subie dix fois par session cesse d'être une entrée en
matière pour devenir un péage.

### Le survol ne s'active que là où il a un sens

Les micro-animations des boutons (l'engrenage des paramètres **tourne**, la coupe
se soulève, la flèche part en avant) sont sous
`@media (hover: hover) and (pointer: fine)`.

Sur un écran tactile, `:hover` reste **collé** après le tap : l'engrenage du
bouton qu'on vient de toucher tournerait sans fin jusqu'au tap suivant. Ce n'est
pas un détail cosmétique — c'est ce qui sépare un effet de survol d'un effet qui
ne s'éteint plus.


## 🎌 Les salons — jouer jusqu'à 10

Un **salon** = une salle Colyseus (jusqu'à 10 guerriers). Trois façons d'entrer,
toutes dans [src/net.ts](src/net.ts) et [server/src/RaceRoom.ts](server/src/RaceRoom.ts) :

| Entrée | Comment |
|---|---|
| 🏮 **Créer** | On génère un **code à 4 lettres** (sans voyelles, pas de gros mots) et on le partage. Salon privé, invisible dans la liste. |
| 🚪 **Rejoindre par code** | On tape le code d'un ami. |
| 📋 **Liste publique** | Les salons publics ouverts, listés en temps réel. |
| ⚡ **Partie rapide** | Remplit un salon public partagé (`joinOrCreate` sur le code `PUBLIC`) — l'auto-remplissage jusqu'à 10. |

⚠️ **La partie rapide est en tête de l'écran, et en vermillon.** C'est le geste
par défaut : on vient ici pour COURIR, et c'est la seule des deux qui parte
tout de suite — créer un salon demande ensuite d'attendre quelqu'un, et n'a de
sens qu'entre gens qui se connaissent. Le vermillon dit « c'est par là », le
contour dit « et sinon, il y a ça ». Les deux inversés faisaient du cas
particulier la porte principale, et l'on créait un salon vide en croyant lancer
une partie.

Le routage repose sur `filterBy(['code'])` : `joinOrCreate('race', { code })`
tombe sur le salon qui porte ce code, ou en crée un. La **liste publique**
passe par la salle `LobbyRoom` de Colyseus, tenue à jour en temps réel
(`enableRealtimeListing` + `updateLobby`).

### Le départ, façon Among Us

Chacun se déclare **prêt**. L'hôte (le premier arrivé, réattribué s'il part)
peut **lancer dès que la moitié est prête** — pas besoin d'attendre les
traînards. Le lancement déclenche un **décompte de 10 s commun** (l'heure du GO
est programmée à la milliseconde, comme en 1v1), puis la course. À l'arrivée,
un **classement** de 1 à 10, et l'hôte peut **rejouer** sans quitter le salon.

#### Ces 10 secondes se jouent en DEUX TEMPS

| Où | Combien | Ce qu'on y fait |
|---|---|---|
| 🏮 **Au salon** | 6 s | On lit la liste : qui court, qui s'était déclaré prêt. Le mot d'ambiance devient un décompte vermillon, et « Prêt » / « Lancer » se verrouillent. |
| 🏁 **Sur la grille** | 4 s | On est déjà sur la piste, à sa place. C'est là qu'on martèle pour le départ canon. |

Avant, on basculait sur la piste **à la seconde même** où l'hôte lançait : on
n'avait pas le temps de voir contre qui l'on courait. Et 4 s de grille
suffisent — au-delà, le pouce fatigue avant le GO.

⚠️ **Le serveur ne pose qu'une date** : `startAt`, l'instant du GO
([RaceRoom.ts](server/src/RaceRoom.ts)). La coupure entre les deux temps est une
affaire d'**affichage**, que le jeu calcule seul (`PISTE_MS` dans
[main.ts](src/main.ts)). Les deux valeurs doivent rester d'accord, mais une
divergence ne casserait **rien** : le GO tombe à la milliseconde près sur tous
les téléphones quoi qu'il arrive, puisqu'il ne dépend que de `startAt`. On
verrait seulement la grille un peu plus tôt ou un peu plus tard.

⚠️ **Une course lancée s'annule si l'on quitte.** Attendre au salon ouvre une
fenêtre qui n'existait pas quand le départ était immédiat : pendant ces 6 s, la
graine est retenue et c'est la boucle de jeu qui la consomme à l'heure dite. Si
on quitte entre-temps, il faut donc **l'oublier** — sinon le jeu rapatrie le
joueur sur la piste quelques secondes plus tard, depuis le menu principal. C'est
fait dans `backToMenu`, **passage obligé de tous les abandons** (quitter,
annuler, erreur réseau) ; le poser sur chaque bouton en oublierait un.

Un **chat** occupe l'attente. Tout ce qui vient d'un autre joueur (pseudo, message)
est **échappé** avant affichage — on ne fait jamais confiance au client.

## 🧠 L'idée clé du multi : la graine partagée

Le serveur tire un nombre au hasard (la **graine**) et l'envoie à tous les
joueurs. La piste entière est générée à partir de cette graine
([mulberry32](src/track.ts)) : **même graine = mêmes obstacles aux mêmes
endroits**. On n'envoie jamais les obstacles par le réseau — juste un nombre.

Le serveur est **autoritaire** : c'est lui qui héberge le salon, donne le GO,
relaie les sorts et tient le classement. Les clients ne font que lui raconter
où ils en sont (20 fois par seconde). Les avatars des 9 autres sont un **pool
recyclé** côté jeu : on n'en crée jamais en pleine course.

### ⚠️ La base ne décide pas si l'on peut courir

**Une course ne consulte JAMAIS Postgres.** La graine, le salon, le GO, le
vainqueur : tout vit en mémoire, dans Colyseus. Seuls les **comptes**, la
**boutique** et le **classement mondial** touchent la base.

Cette séparation doit se voir dans le code du démarrage, et elle ne s'y voyait
pas : les migrations étaient attendues **sans filet** juste avant le `listen()`,
`pg` n'avait **aucun délai de connexion** (son défaut est d'attendre sans fin),
et il manquait un écouteur `error` sur le pool — or `Pool` est un émetteur
d'événements, et un `error` sans écouteur **arrête le processus** en Node.

Résultat : une base morte emportait le jeu en ligne **tout entier**, y compris
pour les joueurs sans compte, pendant que l'entraînement continuait de tourner
puisqu'il ne parle à personne. Une panne d'accessoire ne doit pas coûter le
service principal.

⚠️ **Si tu ajoutes un `await` avant le `listen()`, demande-toi ce qui se passe
quand il ne revient jamais.** C'est exactement ce qui est arrivé. Le détail des
symptômes et la façon de les reconnaître sont dans [DEPLOY.md](DEPLOY.md).

⚠️ **Et l'on ne renonce plus après un seul essai.** Le réseau privé de Railway
n'existe pas encore quand le conteneur démarre : demander la base à la première
ligne rend `ENOTFOUND` alors que tout va bien. On réessaie donc en arrière-plan,
de plus en plus espacé, et la base est reprise **sans redéploiement** dès
qu'elle répond. Une panne qui se répare toute seule ne doit pas attendre qu'un
humain s'en aperçoive.

Un **sort offensif** vise le rival le plus proche **devant** (calculé côté jeu) ;
le serveur ne l'applique qu'à cette cible. Le 🔮 portail, lui, file tout droit
et échange les places du premier croisé dans sa ligne.

### Voir le rival là où il EST, pas là où il ÉTAIT

Ses positions arrivent ~20 fois/s, après un temps de trajet. Les afficher
telles quelles = le voir **toujours en retard** (5 à 8 m à pleine vitesse) :
on croirait le doubler à tort. Trois parades, dans [opponent.ts](src/opponent.ts)
et [net.ts](src/net.ts) :

1. **Extrapolation** (dead reckoning) : on déduit sa vitesse de ses deux
   derniers messages et on l'affiche là où il *doit* être maintenant —
   `dernière position + vitesse × (âge du message + latence)`. Bornée à
   0,5 s : en cas de gros lag, mieux vaut le voir freiner qu'inventer.
2. **Mesure du ping** : toutes les 2 s, on envoie l'heure au serveur qui la
   renvoie telle quelle ; l'écart = l'aller-retour (moyenne glissante).
3. **Fantôme** : le rival est semi-transparent — au départ et à chaque
   dépassement les deux coureurs se superposent, il faut voir à travers.
   L'écart affiché dans le HUD (« Rival +12 m ») utilise la position
   *estimée* — la seule honnête.

📖 Le détail complet (schémas, limites connues, comment brancher les sorts
en ligne) : **[docs/NETCODE.md](docs/NETCODE.md)**.

## 🥷 Le roster : un choix, pas un piège

Cinq guerriers, choisis depuis l'écran-titre — **Kurokumo, le champion
invaincu, est jouable comme les autres** (il garde juste sa dégaine). **Yasuke
est la référence** : tout est à 1 chez lui. Les autres ont **un bonus ET un
malus** — sinon un seul perso serait le bon choix, et le menu ne serait qu'un
piège à débutants. Yasuke, lui, n'a aucun point faible : c'est ça, son intérêt.

| Guerrier | Saut | Esquive | Glissade | Vitesse gardée si on trébuche |
|---|---|---|---|---|
| 弥助 **Yasuke** — la référence | 1 | 1 | 1 | 35 % |
| 花 **Hana** — agile, fragile | **1,18** | **1,3** | 1 | *0,28* |
| 鬼丸 **Oni-Maru** — lourd, tenace | *0,88* | *0,8* | 1 | **52 %** |
| 玉恵 **Tamae** — rusée, glissante | *0,9* | **1,15** | **1,6** | 35 % |
| 黒雲 **Kurokumo** — le champion | 1 | 1 | 1 | 35 % |

### 改 Le perso « + » : l'ornement décide du style

Le 5ᵉ slot est un guerrier qu'on **forge soi-même** (deux couleurs + un
ornement de tête, façon Among Us). L'**ornement n'est pas qu'un look, il
choisit le style de jeu** —

| Ornement | Style emprunté |
|---|---|
| 👁️ aucun | les réflexes de **Sasuke** (esquive éclair, fragile) |
| 🐂 cornes | la peau d'oni d'**Oni-Maru** (encaisse, mais lourd) |
| 🦊 oreilles | la ruse de **Tamae** (glissade longue, saut court) |

« Choisis ton ornement, choisis ton jeu. » Les couleurs, elles, restent
purement cosmétiques. Sasuke n'est **pas un guerrier jouable** — ses réglages ne
servent que de style par défaut au « + ».

Signature visuelle du style Sasuke : **deux éclairs cartoon** (zigzag façon ⚡,
remplissage cyan + gros contour bleu nuit) à chaque **changement de ligne**, et
un plus petit au **saut**.

Ils ne sont jamais « déjà posés » : un **plan de coupe** balaie la trajectoire en
**70 ms** et le zigzag *naît derrière lui* — c'est ça qui donne la vitesse de la
lumière. Puis ils se **dissipent** en 200 ms : le trait gonfle pendant que le
contour s'efface plus vite que le remplissage, si bien qu'il « perd ses bords »
et paraît flou. Réglé dans [`src/main.ts`](src/main.ts) : `SPARK_TRACE`,
`SPARK_DISSIP`, `makeBolt`, `flashSpark`.

Tout est dans [`src/roster.ts`](src/roster.ts). Deux règles d'équité s'appliquent :

1. **La hitbox est la même pour tout le monde**, alors que les corps n'ont pas
   la même largeur à l'écran. Une hitbox plus fine pour Hana serait un 5ᵉ
   réglage *invisible* : personne ne l'aurait choisie en connaissance de cause,
   et ça fausserait tous les duels.
2. **Aucun passif ne touche au sprint final.** Son calibrage (ci-dessous)
   suppose que les 120 derniers mètres se courent à armes égales.

En duel, le rival porte les couleurs du guerrier qu'il a vraiment choisi
(son identité passe par le réseau). Il reste **semi-transparent** : c'est ce qui
permet de le distinguer même si vous avez choisi le même perso.

> Tamae devait « recharger ses techniques plus vite » d'après la fiche de jeu.
> Les parchemins n'existent pas encore : lui donner ce passif aujourd'hui, ce
> serait la rendre strictement moins bonne que les autres. Elle a donc un passif
> qui marche *maintenant* (la glissade), et héritera de l'autre le jour où les
> sorts arriveront.

### Le corps articulé

Les guerriers ne sont plus deux boîtes empilées : `buildFighter()` construit
un corps en Group imbriqués (bassin → torse → tête, deux bras, deux jambes),
chacun pivotable. `animerCourse()` fait tourner tout ça en sinusoïdes — bras
et jambes en opposition, rebond à chaque appui, buste penché — sans importer
la moindre animation.

Le **look** de chaque guerrier (silhouette, arme, ce qui traîne derrière) est
décrit à part dans `LOOKS` (toujours `roster.ts`) : la fiche décrit le JEU
(passifs, réglages), `LOOKS` décrit l'APPARENCE. On retouche l'un sans
risquer de casser l'autre.

Règle de lisibilité : on voit les coureurs **de dos**, à 20 m, de nuit — donc
chacun doit se reconnaître à sa silhouette seule (la bannière de Yasuke, les
cornes d'Oni-Maru, les queues de Tamae, la cape de Kurokumo), pas qu'à sa
couleur, qui se noie dans la brume.

Un guerrier qui tient une arme (katana, kanabō, tessen…) verrouille son bras
droit contre le buste en courant — laissé libre, il balançait de 40° et
promenait la lame dans les jambes.

## 🎌 Le menu & les réglages

Cinq écrans, un seul visible à la fois — un petit routeur dans
[`menu.ts`](src/menu.ts) : **titre**, **choix du guerrier** (avec l'aperçu 3D
qui tourne), **options**, **comment jouer**, et l'écran de **message**
(recherche d'adversaire, verdict de fin de course).

La recherche d'adversaire a un bouton **Annuler** : sans lui, une fois lancée,
on ne pouvait plus en sortir sans recharger la page.

Les réglages sont gardés sur le téléphone ([`settings.ts`](src/settings.ts)) et
relus au démarrage. Tout est **validé au passage** : une vieille sauvegarde ou
un `localStorage` bidouillé à la main ne doit pas pouvoir casser le jeu.

### Le pseudo

Saisi dans les options, il **flotte au-dessus de la tête** du coureur, dans la
couleur de son bandeau ([`nametag.ts`](src/nametag.ts)). Les deux coureurs en
portent un : c'est surtout au-dessus du **rival** que ça compte — savoir qui on
double. Sans pseudo, on montre le nom du guerrier plutôt qu'une étiquette vide.
En duel il voyage aussi par le réseau et apparaît dans le HUD : « Noslow +12 m ».

L'étiquette est un **sprite** : un panneau qui fait toujours face à la caméra,
sur lequel on colle une image dessinée dans un canvas 2D. Pas de police 3D, pas
d'asset — zéro octet à télécharger. Trois détails qui font qu'elle vit :

- **Elle suit la tête**, pas le sol : quand le perso s'écrase pour glisser
  (`scale.y = 0.45`), elle descend avec lui ; quand il saute, elle monte.
- **Elle grossit avec la distance** (plafonnée à ×3,2). Sans ça, le rival à
  70 m aurait une étiquette de 3 pixels — illisible exactement au moment où on
  a le plus besoin de savoir qui c'est.
- **La brume ne l'efface pas** (`fog: false`) : le corps du rival s'estompe au
  loin, son nom reste net.

> ⚠️ **Le pseudo de l'autre joueur n'est jamais du HTML.** Le serveur le coupe à
> 12 caractères, et il est **échappé à l'affichage** (`escapeHtml`, dans
> [menu.ts](src/menu.ts)). Sans ça, quelqu'un pouvait s'appeler
> `<img src=x onerror=…>` et faire exécuter son code sur ton téléphone. Partout
> où c'est possible on passe par `textContent`, qui ne *peut pas* fabriquer une
> balise.

### La qualité graphique

⚠️ **Six positions, et chacune pilote DEUX leviers — plus les pixels.**

C'était le défaut du réglage à deux positions : il ne jouait que sur le nombre
de pixels, ce qui est le plus gros coût sur mobile… et le seul que la forêt de
bambous **ne paie pas**. Elle coûte en **appels de dessin** (deux par massif,
une vingtaine de massifs dans le champ) et en **triangles**. Un joueur qui
divisait la densité d'écran par deux gardait ses maillages visibles : il ne
gagnait rien.

| Réglage | Pixels | Écartement | Matière | **Pic d'appels** |
|---|---|---|---|---|
| **Auto** | selon l'appareil | → *Moyen* (mobile) / *Maxi* (ordinateur) | | 116 / 120 |
| **Ultra** | ×3 | ×0,85 | ×1,25 | **124** |
| **Maxi** | ×2 | ×1 | ×1,05 | 120 |
| **Moyen** | ×1,5 | ×1,15 | ×0,9 | 116 |
| **Faible** | ×1,25 | ×1,35 | ×0,72 | 111 |
| **Fluide** | ×1 | ×1,7 | ×0,5 | **106** |

*Mesuré sur la même course et la même graine : `node tools/mesurer-scene.ts
tous`. ⚠️ Ces chiffres sont ceux de la course à **TROIS biomes** : la
bambouseraie 竹, qui était la plus coûteuse en appels, a été retirée de la
liste (cf. plus bas, `## 🎋`). Avec elle, les pics montaient de 118 à 160.*

⚠️ **LE LEVIER QUI MARCHE EST L'ÉCARTEMENT, PAS LA MATIÈRE.** Un massif visible
= deux appels de dessin, et le nombre de massifs dans le champ est inversement
proportionnel à leur écartement. C'est donc lui qui baisse le pic — de 120 à
106, soit **un huitième du budget de dessin en moins**. Les triangles, eux, ne
suivent pas : le gros du décor (le rideau de fond, les tiges ornées) est
structurel, et le couper se verrait. Le réglage qui aide un téléphone est donc
« Fluide », pas « Faible ».

⚠️ **AUCUN CRAN NE FRANCHIT MAINTENANT LE PLAFOND DE CONFORT (~150).** Quand la
forêt de bambous était en course, « Ultra » culminait à **160** appels, seul au
dessus du plafond ; il plafonne aujourd'hui à **124**. « Ultra » reste le cran
le plus exigeant, et il n'a de sens que sur un appareil qui tiendrait 60 images
à ×2. **« Fluide » est le cran de la sécurité** — c'est lui qu'on propose à un
téléphone qui saccade, et son nom dit « ça passe » avant de dire « c'est moins
beau ».

⚠️ **LA DENSITÉ A UN PLANCHER DE 55 TIGES À LA LISIÈRE ET 90 LAMES À LA
CANOPÉE.** On pourrait, à « Fluide », se passer de lisière : les 24 m du rideau
suffiraient à une pixélisation grossière. Le vide de 24 à 44 m ne se voit pas
« moins » en moins de pixels — il se voit moins, c'est tout. `npm run bambous:test`
garde ces deux planchers — **sur le biome, même hors course** : c'est lui qui
garantit que la forêt reviendra telle qu'elle est partie.

⚠️ **CHANGER DE CRAN PURGE LE POOL DE DÉCOR.** Un massif est bâti une fois puis
recyclé sur toute la course : sans la purge, le nouveau réglage ne s'appliquerait
qu'aux massifs construits plus tard, plusieurs centaines de mètres plus loin, et
le joueur conclurait que le bouton ne marche pas. Les géométries sont **`dispose()`**
au passage — sans quoi cinq changements de qualité dans les options laisseraient
cinq pools vivants, invisible en cinq minutes et fatal après une demi-heure de
menu. ⚠️ Et si le niveau RÉSOLU n'a pas changé, on ne purge rien : « Auto » garderait
son décor au prix d'une reconstruction pour rien.

⚠️ **LES ANCIENS RÉGLAGES SONT RAMPÉS, PAS EFFACÉS.** `haut` → `Maxi`, `bas` →
`Fluide`. Sans cette translation, l'ancien choix disparaîtrait sans mot et le
joueur retomberait sur « Auto », donc sur « Maxi » — il constaterait que le jeu
saccade parce qu'on a effacé son réglage sans lui demander.

⚠️ **« AUTO » EST CHOISI UNE FOIS ET NE BOUGE PAS.** Un auto qui ajuste en partie
oscille : le jeu descend d'un cran, la cadence remonte, il remonte, la cadence
retombe — et l'image « respire » sans que le joueur sache pourquoi. Auto demande
donc à l'appareil ce qu'il est (pointeur grossier = mobile ; 4 cœurs ou moins =
`Faible`), ce qu'on peut faire une fois sans trembler. L'aide sous le sélecteur
**dit quel cran a été résolu** : sans cela, « Auto » est un réglage dont on ne sait
rien, et on ne peut pas décider s'il faut monter ou descendre.

⚠️ **L'AIDE EST TIRÉE DE LA TABLE `NIVEAUX`**, comme tous les autres chiffres de
l'interface. La recopier en dur l'aurait fait mentir au premier réglage modifié.

Elle ne joue que sur ces trois leviers. Le nombre de pixels est plafonné sans
ombres, et on ne touche **surtout pas à la brume** : c'est elle qui décide à
quelle distance on découvre les obstacles. Moins de brume = moins de temps pour
réagir. Ce serait un réglage de **difficulté déguisé en réglage graphique** — et un
désavantage en duel.

### 🩺 « Tester ma machine », sous le sélecteur de qualité

⚠️ **UNE MESURE, PAS UNE OPINION — ET SANS CHAUFFE, ELLE MENTIRAIT.** Le bouton
chronomètre **20 rendus de la vraie scène**, précédés d'un rendu de chauffe et
d'un `gl.finish()`. Sans la chauffe, le premier rendu compile les programmes :
le chronomètre mesurerait alors le compilateur du navigateur, et la machine la
plus lente serait celle qui « compile » le plus longtemps — soit exactement
l'inverse de ce qu'on veut savoir. La chauffe écarte ce coût, les 20 images qui
suivent ne mesurent que le rendu.

⚠️ **ON DESSINE NOUS-MÊMES : LES GARDES DE VOILE NE S'APPLIQUENT PAS.** La
boucle du jeu ne dessine plus rien quand un menu est ouvert (voir plus haut),
et c'est voulu. Mais le bouton répond à « est-ce que cette machine tient ? »,
pas à « que s'est-il passé décidé au moment du clic ? ». Il appelle donc
`renderer.render()` directement, et il dit ce que la carte sait faire.

⚠️ **LE VERDICT EST UNE PHRASE, PAS UN RAPPORT.** Trois plafonds, trois
réponses :

| Mesure | Verdict | Réponses |
|---|---|---|
| ≤ 8 ms | **Ça passe** (vert) | 1 : « gardez Auto » |
| ≤ 16,7 ms | **Juste, mais ça passe** (ambre) | 2 |
| au-delà | **Ça saccade** (rouge) | 3 |

16,7 ms, c'est une image à 60 images/s. Un rapport détaillé, personne ne le lit :
trois conseils ordonnés, si, et le plus important en premier — la qualité, le
reste à fermer, la résolution de l'écran.

⚠️ **LES CONSEILS S'ADAPTENT AU RÉGLAGE DÉJÀ EN PLACE.** Déjà sur « Fluide », le
premier le dit plutôt que de renvoyer vers un réglage fait. « Fluide » est le
seul cran que le jeu peut proposer comme remède : c'est lui qui divise le plus
le travail, et son nom dit « ça passe ».

⚠️ **SI LA MESURE ÉCHOUE, LE VERDICT L'AVOUE.** `renderer.render()` peut lever
une exception si le contexte a été perdu entre-temps : le verdict dit alors
qu'il n'a rien mesuré, au lieu d'inventer un chiffre rassurant.

⚠️ **LE GPU EST RÉDUIT À UN NOM LISIBLE.** Le navigateur rend la chaîne
`ANGLE (NVIDIA, NVIDIA GeForce GT 320 (0x…) Direct3D11 vs_5_0 ps_5_0)` — utile
pour qui sait la lire, illisible pour les trois quarts des joueurs. `nomGpu()`
garde le nom de la carte. Les cœurs et la mémoire annoncée
(`hardwareConcurrency`, `deviceMemory`) viennent en détail, sous la mesure.

Les réponses sont construites en `createElement` + `textContent` : rien n'est
injecté en HTML, et un pseudo coupé au retour à la ligne ne peut pas atterrir
dans le verdict.

⚠️ **CE N'EST PAS LE BANC, ET C'EST VOULU.** Le banc (`diagnostic.html`, en
développement) compare **trois configurations** et s'intéresse au GPU, un à un ;
il répond à « quelle partie est lente ? ». Le bouton répond à une autre
question, celle du joueur : « est-ce que ça va tourner chez moi ? ». Un seul
verdict, une seule phrase.

## ⚔️ Le combat : le 2ᵉ acte

La course tient en **trois actes**, chacun avec sa compétence — aucun ne
déborde sur l'autre :

| Acte | Ce qui compte |
|---|---|
| **1. Départ** | 🚀 Martèlement seul (départ canon) |
| **2. Le corps de course** | ⚔️ Combat, jarres, enchaînements |
| **3. Sprint final** | 🔥 Martèlement seul |

**Le swipe est contextuel** : s'il y a une cible dans cette direction il
frappe, sinon c'est le déplacement habituel. Un seul geste, deux sens — rien
de plus à apprendre sur un téléphone. De côté, on **se fend** : le coup part
et on va sur la ligne.

**Le rebond ne récompense que les coups donnés en vol** — un vrai saut,
automatique. Il faut donc décider de sauter *avant* d'aborder une grappe :
c'est ce choix pris à l'avance qui sépare celui qui casse une jarre au
passage de celui qui enchaîne. Un rebond, c'est 0,67 s en l'air ≈ 17 m,
alors que les jarres d'une grappe sont espacées de 12 à 15 m.

| Geste | Effet |
|---|---|
| Un coup | −6 % de vitesse |
| Gain | 1,5 m/s **× le rang dans la chaîne** (plafonné à 5) |
| Percuter une jarre | −28 % et la chaîne casse |
| Encaisser un coup du rival | −45 % |
| *Rappel : un trébuchement* | *−65 %* |

Une chaîne parfaite vaut toujours **moins** qu'éviter une faute : le combat
ajoute une compétence, il ne remplace pas la course. Et comme on survole les
obstacles tant qu'on vole, une chaîne bien menée traverse la grappe sans rien
percuter — c'est là sa vraie récompense.

**Les jarres** naissent de la graine partagée, donc identiques chez les deux
joueurs. Les **dorées** cachent un parchemin : on se bat pour l'objet, pas
seulement contre le chrono. Elles arrivent en grappes de 2 à 4, jamais en
tête (il faut avoir lancé la chaîne pour les cueillir), et jamais dans un
obstacle — c'est cette garantie qui rend le swipe contextuel sûr.

**Frapper le rival** est validé par le serveur, avec la lag compensation :
`positionAt()` rejuge le coup à l'instant où il a été porté, pas à l'arrivée
du message. L'horodatage est borné à 400 ms dans le passé (anti-triche), et
la victime a 1,5 s de répit — on ne matraque pas un joueur à terre. En
entraînement, les bots se frappent exactement pareil, mais en local.

Les réglages sont en tête de [`src/main.ts`](src/main.ts) : `COUP_COUT`,
`COUP_GAIN`, `CHAINE_FENETRE`, `JARRE_FREIN`, `PVP_PORTEE`, `PVP_FREIN`.
⚠️ `PVP_PORTEE` doit rester égal à celui de
[`RaceRoom.ts`](server/src/RaceRoom.ts).

### Frapper, c'est TOUCHER

Un coup ne part pas « vers l'avant » : le swipe sort la lame pendant 0,26 s, et
c'est le **contact des corps** qui décide de ce qu'elle tranche.

La première version frappait tout ce qui se trouvait devant, à n'importe quelle
altitude. On cassait donc une jarre restée au sol depuis dix mètres de haut, on
empochait le rebond, et **on grimpait sans jamais redescendre** — la simulation
donnait 0,23 → 3,49 → 5,30 → 7,11 → 8,91 m, sans fin.

Trois corrections, et **il fallait les trois** :

1. **Le contact obligatoire.** Sans lui, rien ne bornait l'altitude.
2. **Le rebond depuis le sommet de la jarre** — on se pose dessus avant de
   repartir, comme on rebondit sur la tête d'un ennemi. À lui seul le contact
   ne suffisait pas : la simulation dérivait encore de +2,1 m sur dix jarres,
   parce que chaque bond repartait d'un poil plus haut. Ce recalage verrouille
   la hauteur — mesurée à `1,06 → 1,06 → 1,06 → …`, à tous les points de la
   course.
3. **L'espacement accordé à la période du rebond.** Un rebond dure 0,667 s ; la
   distance qu'il couvre dépend donc de la vitesse, qui monte de 22 à 30 m/s au
   fil de la course. Un écart fixe marchait au début et ratait à la fin : les
   jarres sont désormais espacées de `0,667 × vitesse à cet endroit` (15 m au
   départ, 19 m à l'arrivée).

La lame a une **allonge de 1,3 m sous les pieds** — un sabre tranche ce qu'on
survole de peu. Sans elle, il faudrait heurter la jarre du corps et la fenêtre
de frappe tomberait à deux mètres : injouable au doigt. Elle ne rouvre pas la
porte à la montée, puisque le rebond repart toujours du sommet de la jarre.

### ⚠️ Le rebond appartient à la JARRE, pas aux jambes

`rebondSur()` utilise `JUMP_SPEED` **brut**, jamais multiplié par le passif de
saut du guerrier. C'est contre-intuitif, et c'est vital.

L'espacement des jarres est calculé par la **graine** : il est donc identique
pour tout le monde — c'est la règle du multi, les deux joueurs voient la même
piste. Tant que le rebond suivait `fighter.jump` (0,88 à 1,18 selon le
guerrier), la chaîne n'était calibrée que pour Yasuke :

| Guerrier | Saut | Jarres enchaînées |
|---|---|---|
| Yasuke | ×1,00 | **10/10** |
| Hana | ×1,18 | **0/10** — elle passait 1,66 m au-dessus |
| Oni-Maru | ×0,88 | **0/10** |
| Tamae | ×0,90 | **0/10** |

**Trois joueurs sur quatre ne pouvaient enchaîner aucune jarre** — toute la
mécanique de combat leur était fermée, sans le moindre signe à l'écran. Une
jarre est un **tremplin**, et un tremplin renvoie tout le monde à la même
hauteur. Le passif de saut garde tout son sens là où il est né : les sauts
ordinaires et les murs.

## 🧱 Les murs qu'on longe

Des pans de mur bordent la piste par tronçons (un tous les 160 à 280 m, longs
de 26 à 42 m). S'y accrocher demande **trois conditions réunies** :

1. **être en l'air** — le mur est une manœuvre aérienne, pas un raccourci
   qu'on prend au sol : il faut décider de sauter *avant* d'arriver ;
2. être sur la **voie extérieure** de ce côté ;
3. swiper **vers le mur**.

Ce dernier geste était jusqu'ici **mort** : swiper à gauche quand on est déjà
tout à gauche ne faisait rien. Il n'y a donc aucun contrôle nouveau à
apprendre — juste un geste inutile devenu utile.

Pendant qu'on longe la paroi (0,95 s max, ou jusqu'à la fin du tronçon), on
est **hors de la piste** : plus rien ne peut nous faucher. Puis le mur nous
**renvoie en l'air** avant de nous rendre à notre voie — et c'est là tout
l'intérêt : on ressort *en vol*, donc encore capable de frapper une jarre et
d'enchaîner. Un swipe vers l'intérieur (ou un saut) permet de s'en détacher
plus tôt.

Le mur ne donne **aucune vitesse** : c'est une route, pas un raccourci. On y
gagne un passage sûr et un tremplin ; on y perd les jarres et les sillages du
centre. Tout est dans [`track.ts`](src/track.ts) (génération) et
[`player.ts`](src/player.ts) (`accrocheMur`, `lacheMur`, `MUR_DUREE`).

## 🏃 Les deux vitesses du 2ᵉ acte

Dans le corps de la course — ni au départ canon, ni au sprint final — deux
systèmes récompensent le **placement** :

- **La ligne droite** : tenir sa voie fait monter la vitesse (jauge pleine en
  3 s). Changer de ligne remet le compteur à zéro — c'est le coût « très
  léger » d'un déplacement : une occasion manquée, pas une punition.
- **L'aspiration** : se glisser dans le sillage d'un rival, **sur sa ligne**,
  entre 2 et 16 m derrière lui. Plus on est près, plus ça tire. C'est la
  mécanique de rattrapage des jeux de course : elle garde les duels serrés au
  lieu de laisser filer celui qui mène.

Les deux se cumulent, et ça pose un choix permanent : tenir **ma** ligne pour
l'élan, ou aller chercher **sa** ligne pour le sillage ?

### Le calibrage, corrigé par la simulation

L'intuition se trompe lourdement ici, et la simulation l'a rattrapée. Ces
bonus courent sur **tout le 2ᵉ acte (~70 s)**, là où le sprint final ne dure
que 4 s : des pourcentages qui semblent modestes y deviennent écrasants. À
+6 % / +9 %, mes premières valeurs faisaient gagner **9,25 s** — vingt fois le
sprint final. Ramenées à +1,8 % / +3 % :

| Situation | Gain |
|---|---|
| Ligne droite tenue à fond | 1,25 s |
| Aspiration collée en permanence | 2,07 s |
| **Jeu réaliste (les deux à 50 %)** | **1,65 s** |
| *Un trébuchement (étalon)* | *−0,53 s* |
| *Sprint final parfait (étalon)* | *0,42 s* |

Bien se placer sur toute une course vaut donc environ **trois fautes
évitées** : ça compte, sans jamais remplacer l'esquive.

Le retour au joueur passe par deux signaux : le témoin **🌀 ASPIRATION** dans
le HUD (sans lui, on accélère sans comprendre pourquoi), et le **champ de
vision qui s'ouvre avec la vitesse** — celui-là rend sensibles d'un coup tous
les gains (ligne, sillage, sprint, chaîne) sans rien donner à lire.

## 🔥 Le sprint final : départager sans refaire la course

Sur les **120 derniers mètres**, marteler l'écran fait accélérer. La zone est
volontairement **vidée d'obstacles** : on ne peut pas swiper pour esquiver ET
marteler en même temps.

### ⚖️ Personne ne se déplace pendant le sprint

Ni changement de ligne, ni saut, ni glissade, ni sort — **au clavier comme au
pouce**. Seul le martèlement passe.

⚠️ **Ça n'a pas toujours été vrai, et c'était une injustice entre plateformes.**
Le tactile respectait déjà la règle : `touchend` sortait sans rien faire dès que
`isSprint()`. Le clavier, lui, n'interceptait QUE la barre d'espace — les
flèches continuaient de changer de ligne. Un joueur au clavier pouvait donc
esquiver dans la dernière ligne droite, un joueur au pouce non. Sur une course
qui se départage au dixième de seconde, l'avantage était décisif, et invisible
des deux côtés.

⚠️ **Rien n'est perdu au passage**, et c'est ce qui rend la coupure acceptable :
la piste est **vide** sur ces mètres-là. Mesuré par le banc sur une vraie course
— 281 obstacles semés, **0 après 1 800 m**. Il n'y a rien à esquiver, donc rien
à regretter ; seulement une cadence à tenir.

⚠️ La règle vaut aussi pour le **départ canon**, l'autre moment où `isSprint()`
est vrai : on est sur la grille, on martèle, on ne se déplace pas.

```bash
npm run sprint:test
```

Le banc ne vérifie pas seulement que chaque plateforme se tait : il vérifie
qu'elles se taisent **de la même façon**, geste par geste. Une parité qu'on ne
mesure pas se réécarte à la première retouche — celle-ci avait tenu des mois.

⚠️ Sa première version exigeait un silence COMPLET côté tactile, et échouait sur
un comportement correct : pendant le sprint, un doigt qui se pose **est** un coup
de martèlement, swipe ou pas. Il mesure maintenant l'absence de *déplacement*,
pas l'absence de réaction.

Le réglage devait tenir deux promesses contradictoires — récompenser le skill,
sans que le spam ne remplace le pilotage. On l'a donc calibré par simulation
plutôt qu'au feeling, en prenant **le trébuchement comme étalon** :

| Repère | Coût / gain |
|---|---|
| Un trébuchement | **0,53 s** (≈ 15 m) |
| Sprint parfait (8 taps/s) | **0,35 s** (≈ 10 m) |
| Sprint moyen (5 taps/s) | 0,23 s (≈ 7 m) |
| Ne pas marteler | 0 s — c'est un bonus, jamais une punition |

Le sprint parfait vaut **moins qu'un trébuchement** : il départage deux joueurs
au coude-à-coude, mais ne rattrape jamais une vraie faute. La course reste
décidée par l'esquive.

**L'équité PC / mobile** est assurée par un plafond strict : la cadence est
mesurée sur une fenêtre glissante et **plafonnée à 8 taps/s**. Au-delà, plus
aucun gain — un autoclicker à 20 taps/s ne gagne rien de plus qu'un pouce.
Côté clavier, la répétition automatique est ignorée (`e.repeat`) : maintenir
la barre d'espace ne donne rien.

Les trois constantes sont en tête de [`src/main.ts`](src/main.ts) :
`SPRINT_BOOST`, `SPRINT_FULL_RATE`, `SPRINT_WINDOW` — et la longueur de la
zone est `SPRINT_ZONE` dans [`src/track.ts`](src/track.ts), partagée avec le
générateur d'obstacles pour que les deux ne puissent pas se désynchroniser.

## 📜 Les parchemins

### 🧪 Le banc d'essai des sorts

`test-sorts.html` fait tourner le VRAI jeu — il charge `index.html` et
`main.ts` plutôt que d'en recopier le balisage, qui finirait par mentir — et y
ajoute deux panneaux.

Deux modes, et c'est toute sa raison d'être :

| Mode | Ce qu'il fait | Pourquoi |
|---|---|---|
| **Subir** | le sort tombe **sur toi** | un sort offensif ne se juge que sur sa victime |
| **Lancer** | le sort part, comme en jeu | pour voir le geste et le projectile |

Lancer un kunai ne montrait rien : l'effet partait chez un bot qu'on regarde de
dos, à trente mètres. « Subir » emprunte le chemin d'arrivée — celui-là même
qu'un rival déclenche chez nous — et on voit enfin la fumée, la boue, les
chaînes et le poison sur son propre écran.

**La piste est figée par défaut.** On vient ici pour observer, pas pour courir :
le décor s'arrête, plus rien ne vient te percuter, et le coureur se tient
debout au lieu de pédaler sur place (il réutilise la foulée « repos » de la
grille de départ). Les **minuteurs continuent** de tourner — les geler aussi
laisserait un effet affiché pour l'éternité, et on ne verrait jamais comment il
se dissipe. La course ne se termine jamais non plus, puisque la distance
n'avance plus : on reste aussi longtemps qu'on veut.

Le panneau de droite liste **ce qu'on subit** en direct, avec le temps restant
et une jauge : sans lui, on voit un effet sans savoir combien il dure ni ce qui
se cumule avec quoi.

| Touche | |
|---|---|
| <kbd>o</kbd> / <kbd>i</kbd> | choisir le parchemin |
| <kbd>e</kbd> | le déclencher |
| <kbd>t</kbd> | subir ↔ lancer |
| <kbd>f</kbd> | figer ↔ laisser défiler |
| <kbd>r</kbd> | tout nettoyer (le 🍵 thé sert de remise à zéro) |
| <kbd>q</kbd> | quitter, retour au menu sans recharger |

> Le guichet qui rend tout ça possible (`window.__sorts`) vit derrière
> `import.meta.env.DEV` : **il disparaît du bundle de production**. Impossible
> de s'en servir pour tricher dans une vraie partie — vérifié sur le build.

### 📖 L'aide, qui ne peut pas mentir

Les dix fiches s'affichent dans l'écran **Comment jouer** — depuis le ❓ du menu
principal, et depuis le **📜 du salon**, où l'on revient en refermant : personne
n'a à quitter la partie pour aller lire une fiche.

Elles ne sont **pas écrites dans le HTML**. `EFFETS`, dans
[`parchemin.ts`](src/parchemin.ts), vit sous les constantes de calibrage et les
**calcule** au lieu de les recopier : « +35 % pendant 1,5 s » sort de
`VENT_BOOST` et `VENT_DUREE`. Retoucher un réglage corrige donc l'aide toute
seule — un texte figé aurait menti au joueur dès le premier ajustement.

### 🪞 La parade renvoie AUSSI le portail

La Parade Miroir renvoyait déjà tous les sorts ciblés à leur lanceur. Elle
renvoie maintenant le 🔮 **portail** : la boule repart **en marche arrière**,
telle quelle. Sur le chemin du retour elle obéit aux mêmes lois — un coureur
croisé **échange sa place avec le lanceur**, un mur la **brise**, et si elle
revient jusqu'au lanceur lui-même, elle s'y éteint : on n'échange pas sa place
avec soi-même. La parade est consommée, comme pour n'importe quel sort.

> En ligne, la parade ne renvoie **pas** le portail (l'échange y est calculé
> des deux côtés en même temps — le refaire à l'envers demanderait un
> arbitrage serveur). C'est le seul écart entre solo et en ligne, et il est
> assumé plutôt que faux.

### 🎯 La terre du kunai

Prendre un kunai te crache de la **terre au visage** : des éclaboussures de
boue collées aux **bords** de l'écran — le centre reste lisible, on est gêné,
pas aveuglé. Contrairement à la fumée, elle n'a **pas de minuteur** : elle
colle jusqu'au 🍵 **thé**, qui la lave avec le reste.

### 📤 En ligne, les slots se vident aussi en tête

En tête de course, un sort ciblé partait… nulle part, et on te **rendait** le
rouleau. Résultat : impossible de vider ses mains, la file de deux restait
pleine à jamais. Désormais, comme à l'entraînement, le sort part dans le vide
et le **slot se libère** — c'est la file qui compte, pas le sort perdu.

On ramasse des rouleaux sur la piste (environ un toutes les **7 secondes**).
**Tous les rouleaux se ressemblent** : on ne sait ce qu'on a décroché qu'une
fois dans la main — comme les boîtes de Mario Kart.

Le **contenu est tiré au ramassage**, pas à la génération de la piste. Les
boîtes sont aux **mêmes endroits pour tous** (piste partagée, à la graine), mais
chacun tire le sien : deux joueurs qui prennent la même boîte n'ont **pas
forcément le même pouvoir**. Un vrai joueur tire avec `Math.random` ; un bot
avec sa propre graine, pour rester rejouable ([`tirerParchemin`](src/parchemin.ts)).

Un rouleau est toujours posé dans une **ligne libre** : on ne cherche pas un
trou vide entre deux rangées (avec des obstacles tous les 10-17 m, il n'en
existe pas toujours), mais une ligne que personne n'occupe autour de ce point.
Ramasser un parchemin ne doit jamais coûter un trébuchement.

On en porte **deux au maximum**, et on est obligé de lancer **le plus ancien
d'abord** : une file d'attente, pas un choix. Impossible de garder le bon sort
au chaud jusqu'à l'arrivée ; les mains pleines, on ne ramasse plus rien.

### Sur soi

| Parchemin | Effet | Réglage |
|---|---|---|
| 🌀 **Vent du Nord** | dash | +35 % pendant 1,5 s → 0,53 s gagnées |
| 🕊️ **Saut de la Grue** | double saut | un saut en plein vol, pendant 7 s |
| 🛡️ **Armure de Fer** | jauge de solidité | 2 barrières **ou** 1 mur |
| 🪞 **Parade Miroir** | renvoie le sort | le prochain sort reçu repart, 8 s |
| 🍵 **Thé Purificateur** | lave les afflictions | chaîne, fumée et poison d'un coup |

### Sabotage

| Parchemin | Effet | Réglage |
|---|---|---|
| 🎯 **Kunai Explosif** | fait trébucher sec | 0,53 s, sans esquive possible |
| ⛓️ **Kusarigama** | ralentit | ×0,7 pendant 2 s → 0,60 s perdues |
| 💨 **Bombe Fumigène** | aveugle | écran noyé 2,5 s |
| ☠️ **Senbon Empoisonné** | fait tanguer | écran qui ondule 3 s |
| 🔮 **Onmyōji** | échange les places | projectile, portée médiane ≈ 53 m |

Le dash, le Kunai et le Kusarigama valent **volontairement la même chose**
(≈ 0,53 s, soit un trébuchement) : sans ça, un seul serait joué et les autres
feraient de la figuration.

La **fumée** et le **poison** ne ralentissent pas — ils empêchent de *voir*.
C'est leur intérêt face au Kusarigama, lui inévitable : un bon joueur peut s'en
sortir. L'**Armure** peut monter au double d'un trébuchement, mais ne paie que
si on se rate vraiment.

### 🔮 Onmyōji : pourquoi un échange complet ne casse pas le jeu

Sa **portée est infinie** : aucun plafond de distance. Il vole tant qu'il ne
rencontre rien. Les deux échangés s'enveloppent alors d'une **lueur jaune** —
sans elle, on se téléporterait sans comprendre ce qui vient d'arriver, ni avec
qui.

Échanger les places viole frontalement la règle « aucun parchemin ne refait la
course » — un joueur largué pourrait voler la 1re place. Ce qui le rachète :
**il ne vise pas**. Il file tout droit dans ta ligne et **meurt au premier mur**.

Un mur bouche une ligne donnée environ une rangée sur six, et les rangées
tombent tous les 13 m. Mesuré sur 1 860 tirs simulés :

| Portée (sans aucun plafond) | Part des tirs |
|---|---|
| médiane | **53 m** |
| franchit 100 m | 27,8 % |
| franchit 200 m | 8,2 % |
| franchit 400 m | **1,0 %** |
| franchit 800 m | **0 %** — aucun tir, jamais |

C'est **la piste qui borne le sort**, pas un plafond arbitraire — et il faut
encore aligner sa ligne sur celle du rival. L'échange se mérite.

### 🔮 Elle plane, puis elle retombe

La boule ne file plus indéfiniment. Elle part **à la hauteur du lanceur — saut
compris**, tient ce niveau **2 s**, puis s'affaisse jusqu'au sol où elle éclate.

> Elle naissait à 1,10 m quoi qu'il arrive : tirer en plein saut la faisait
> apparaître **sous ses propres pieds**. `PORTAIL_Y` n'est donc plus une
> altitude mais un écart au-dessus des pieds — la hauteur de la main qui jette.

| Tir | Départ | Chute | Touche le sol à |
|---|---|---|---|
| au sol | 1,10 m | 0,97 s | 246 m |
| en plein saut | 3,23 m | 1,65 s | 303 m |
| depuis un plateau | 3,80 m | 1,80 s | 315 m |

**Tirer en hauteur porte donc plus loin** — sauter avant de lancer devient un
vrai geste, et c'est le seul endroit du jeu où la hauteur récompense autre chose
qu'un franchissement.

Ces distances sont des maximums **théoriques**, sur une ligne dégagée : la
médiane reste 53 m, puisqu'un mur l'arrête presque toujours avant. La chute
ajoute un plafond, elle ne change pas le jeu courant. Un seul chiffre la règle :
`PORTAIL_PESANTEUR`, à 2,4 m/s² — le quart d'une vraie gravité, pour qu'elle
s'affaisse au lieu de piquer.

Deux conséquences qui suivent : la collision reçoit sa hauteur **du moment** (en
descendant, elle rencontre les rampes de plus en plus bas, donc de plus en plus
tôt), et sa brûlure se pose à cette hauteur-là au lieu de flotter à 1,10 m.

### ✨ Les auras montent avec toi

Un effet qu'on subit ne peut pas rester au sol quand on monte. Six auras suivent
la hauteur du joueur ; **deux ne le faisaient pas** :

| Effet | Avant | Maintenant |
|---|---|---|
| ☠️ Brume de poison | `y` figé entre 0,5 et 1,45 m | `p.y + 1` + ondulation |
| 💨 Zone de fumigène | disque à 0,05 m, dôme à 0,40 m | `p.y + 0,05` / `p.y + 0,40` |

En sautant, ou en courant sur un plateau à 2,70 m, on voyait donc son propre
aveuglement se dérouler **sous ses pieds** — ce qui se lit comme un décor posé
sur la piste, pas comme un état qui nous colle.

### Les bots jouent aussi

Les rivaux d'entraînement ramassent et lancent des parchemins, avec les mêmes
règles : 2 slots, file d'attente. Un bot n'a pas d'écran, donc la fumée et le
poison se traduisent chez lui en **malus d'adresse** — il rate ses esquives.
Même prix payé, par un autre chemin. Sans ça, 🪞 Miroir et 🍵 Thé n'auraient
servi à rien en solo : deux ramassages blancs sur dix.

Les réglages sont tous dans [`src/parchemin.ts`](src/parchemin.ts).

**Le sort est coupé pendant le sprint final** : sur mobile, le pouce martèle
déjà l'écran. Sans cette règle, le clavier (touche `E`) pourrait encore lancer
là où le mobile ne peut plus. Il faut donc vider ses rouleaux **avant** les
120 derniers mètres — c'est une vraie décision.

Côté réseau, le serveur ne fait que **relayer** le Kusarigama : il ne simule
aucun effet, c'est la victime qui l'applique. Il vérifie juste que le sort
existe, pour qu'un client bricolé ne puisse pas inventer de sortilège.

## 🏁 L'écran de fin

Un **podium**, le même pour l'entraînement et pour les courses en ligne. C'est
le même moment de jeu : deux écrans auraient fini par diverger.

Les marches sont dans l'ordre **2 · 1 · 3**, celui d'un vrai podium — le
vainqueur au milieu, encadré, sur la marche la plus haute. Un ordre 1-2-3 de
gauche à droite se lirait comme une liste, et l'on perdrait ce que le podium
apporte : voir qui a gagné **sans lire**. Du 4ᵉ au dernier, la liste en dessous.

> ⚠️ L'entraînement n'en avait **aucun**. Il repartait droit au menu-titre avec
> un bandeau, alors qu'on venait de courir 75 secondes : le résultat défilait
> dans un coin, et relancer demandait de retraverser deux menus.

| | entraînement | en ligne |
|---|---|---|
| 🔄 **REJOUER** | nouvelle graine, on repart | l'hôte seulement |
| ↩️ **RETOUR AU LOBBY** | *caché* | tout le monde |
| **QUITTER** | le menu du jeu | le menu du jeu |

**Les trois boutons ont trois sens distincts**, ce qui n'était pas le cas avant :
`REJOUER` renvoyait en réalité tout le monde au salon. Il repart maintenant
vraiment en course — et en ligne, il passe par le salon *puis* enchaîne le
départ, parce que le serveur n'accepte `start` que de là. L'intention est
retenue (`relancerDesLobby`) et consommée quand le salon revient : envoyer les
deux d'affilée ferait courir le départ après un salon qui n'existe pas encore.

Deux cas que le podium doit tenir, et qu'il tient :

- une **course à deux** cache la 3ᵉ marche — un podium à trois places dont une
  reste vide se lirait comme un abandon ;
- un **abandon** s'affiche « abandon » et se range **après** les arrivés, jamais
  à un temps de 0 s qui le mettrait premier.

Les pseudos passent par `textContent`, jamais par `innerHTML` : en ligne, ils
viennent des autres joueurs.

```js
__sorts.fin(5, true)   // le podium sans courir 1 920 m
                       // 5 = coureurs, true = en ligne (montre le bouton lobby)
```

## 🥷 Les rivaux d'entraînement

Le menu a 2 écrans : on choisit **ENTRAÎNEMENT SOLO**, *puis* le nombre de
rivaux — le sélecteur n'a aucun sens tant qu'on n'a pas dit qu'on s'entraînait.
L'ordre EST la difficulté : un rival de plus est toujours un rival **plus
fort**, jamais un de plus à doubler. Le choix est gardé sur le téléphone d'une
course à l'autre.

Pendant la course, un **classement en direct** en haut à gauche donne la
position de chacun et l'écart **en secondes** — la seule unité qui parle au
joueur, celle de son chrono et de son record.

Ils ne trichent pas : chacun court avec **la même formule de vitesse que le
joueur**, sur **la même piste**, et n'a aucun effet sur la sienne. Deux nombres
suffisent à les régler — `facteur` (leur rythme) et `adresse` (leurs chances
d'esquiver). Tout est dans [`src/bot.ts`](src/bot.ts).

| Rival | Temps moyen | Ce qu'il t'apprend |
|---|---|---|
| 🌸 **Hana** | 85,2 s | la première victoire |
| 👹 **Oni-Maru** | 80,1 s | tenir sa ligne du début à la fin |
| 🍃 **Tamae** | 76,0 s | le duel serré — elle gagne 20 % du temps |
| ☁️ **Kurokumo** | 71,1 s | le boss : imbattable sans les parchemins |

Les temps **encadrent volontairement les 75,07 s** d'une course propre du
joueur. C'est ce qui rend l'entraînement lisible : Kurokumo ne se bat pas au
sans-faute — il faut un sans-faute **et** bien jouer ses rouleaux.

Mesuré sur 200 courses, **rouleaux compris**. Les ramasser ne déplace un rival
que de ~0,1 s : il n'en trouve que dans sa ligne, et ses sorts de sabotage
partent surtout dans les pattes du joueur plutôt que de le faire avancer, lui.

### L'esquive scriptée

Un bot n'a **pas de boîte de collision**. Il lit le plan de la piste (généré
par la graine, comme le reste), décide à chaque rangée quoi faire — s'écarter,
sauter, glisser — et tire au sort s'il réussit selon son `adresse`. Un raté
déclenche exactement la pénalité du joueur : vitesse × 0,35.

C'est ce qui rend la difficulté **réglable au lieu d'émerger** : on choisit le
niveau d'un rival avec deux nombres, pas en bricolant une IA. Le retard causé
par les fautes est d'ailleurs mesuré et **linéaire** : ≈ 30 × (1 − `adresse`)
secondes. Sa graine est dérivée de celle de la course : même course rejouée =
mêmes esquives et mêmes fautes, on peut donc retravailler une course ratée.

## 💰 Les comptes & les deux monnaies

| Monnaie | Comment on l'obtient |
|---|---|
| 文 **Mon** | En courant. Le *mon* est la vraie pièce percée d'un trou carré de l'ère Sengoku — elle existe déjà dans l'univers du jeu. |
| 翡翠 **Hisui** | Le jade. Elle s'achète. |

> ⚠️ **On ne vend QUE de l'apparence.** Jamais un passif, jamais un parchemin,
> jamais un réglage de course. Les guerriers sont équilibrés bonus/malus, la
> hitbox est identique pour tous et le sprint final se court à armes égales —
> vendre de la puissance ferait s'effondrer tout ça, et le duel deviendrait une
> question de portefeuille. La contrainte est inscrite dans la base : la table
> `articles` n'accepte que des catégories cosmétiques.

### L'architecture : le navigateur ne voit jamais la base

Le jeu parle **au serveur**, et le serveur seul ouvre une connexion à Postgres.
Aucune clé, aucune adresse de base ne part dans le navigateur.

```
navigateur  ──websocket + HTTP──▶  serveur Colyseus  ──▶  Postgres
  (jeu)                            (Railway)              (Railway)
```

**L'identité** appartient à [Better Auth](https://better-auth.com) — une
*bibliothèque*, pas un service : elle tourne sur notre serveur et range ses
utilisateurs dans **notre** base. On lui délègue ce qu'il ne faut jamais écrire
soi-même : hachage des mots de passe, sessions, limitation des tentatives.

**Le parcours du joueur** : il arrive → un compte **anonyme** est créé, il joue
tout de suite, sans inscription ni donnée personnelle (les joueurs sont souvent
mineurs). Le jour où il veut jouer sur un autre appareil ou acheter de l'hisui,
il attache un email à *son* compte — et ne perd rien de ce qu'il a gagné.

Le schéma est partagé : Better Auth gère `user`, `session`, `account`,
`verification` ; nous gérons `profils`, `articles`, `deblocages`, `mouvements`
([migration 001](server/migrations/001_comptes_et_monnaies.sql)).

### Ce qui protège les soldes

1. **Le solde ne vient jamais du client.** Le jeu ne fait que l'afficher
   (`GET /api/profil`, authentifié). Un client modifié peut mentir sur tout ce
   qu'il envoie — s'il pouvait annoncer son propre solde, la boutique serait
   gratuite.
2. **C'est la base qui refuse**, pas un `if`. La dépense s'écrit
   `update … set mon = mon - $1 where joueur = $2 and mon >= $1` : deux achats
   lancés en même temps (double-tap) ne peuvent pas passer tous les deux.
   *Vérifié* : deux dépenses simultanées de 60 sur un solde de 70 → **une seule
   passe**, solde final 10, une seule ligne au journal.
3. **`check (mon >= 0)`** dans le schéma : même avec un bug côté serveur, un
   solde négatif est impossible.
4. **Chaque mouvement est journalisé** (`mouvements`) : c'est ce qui permet
   d'expliquer un solde qui semble faux, et de repérer après coup un joueur qui
   gagnerait trop vite.

### Gagner des Mon

| Place à l'arrivée | Gain |
|---|---|
| 🏆 1ᵉʳ | **100 文** |
| Tous les autres arrivants | **25 文** |
| Abandon (pas franchi la ligne) | rien |

C'est le **serveur** qui paie, à la clôture de la course
([`RaceRoom.payer()`](server/src/RaceRoom.ts)). Le jeu ne demande jamais « donne-moi
100 Mon » : il relit son solde ensuite et se contente de l'afficher.

Deux garde-fous contre la ferme à monnaie : seuls ceux qui **franchissent la
ligne** touchent quelque chose (abandonner pour relancer ne rapporte rien), et
le serveur refuse déjà toute arrivée plus rapide que physiquement possible — une
course payée coûte donc forcément ses ~35 s minimum.

**Le lien entre la course et le portefeuille** : Colyseus identifie un joueur par
un `sessionId` qui ne vaut que le temps de la connexion. Le jeu envoie donc son
jeton de session en entrant dans le salon ; le serveur le vérifie une fois et
range l'identifiant du compte dans une **Map privée**, jamais dans l'état
synchronisé — le compte d'un joueur ne regarde pas ses adversaires. Sans jeton
(hors-ligne), on court quand même : on ne gagne simplement rien.

### Se connecter — et ne rien perdre

Par défaut, le joueur est **anonyme** : il court dès la première seconde, sans
inscription ni email (ils sont souvent mineurs). Ce compte vit dans le
navigateur — c'est confortable, mais **perdable** : vider ses données ou changer
de téléphone, et les Mon s'en vont. L'écran « 👤 Ton compte » le dit clairement
et propose de se connecter avec Google.

> ⚠️ **La fusion est le moment critique.** Quand un joueur anonyme se connecte,
> Better Auth crée un NOUVEAU compte et supprime l'ancien. Sans reprise, il
> perdrait tout **exactement au moment où il décide enfin de s'inscrire**. Le
> greffon `anonymous` appelle donc `fusionner()` : monnaies additionnées, achats
> repris (sans doublon), journal transféré, le tout en une transaction.
> *Vérifié* : 200 Mon + 5 Hisui + une couleur → tout retrouvé sur le compte
> Google ; et racheter la même couleur des deux côtés ne la duplique pas.

**Le retour de Google** méritait une astuce. Après l'aller-retour, Better Auth
pose un **cookie** sur le domaine du serveur — or le jeu vit sur un autre
domaine (Vercel) et fonctionne au **jeton**, pas au cookie, que les navigateurs
bloquent de plus en plus quand il est tiers.

Google ne renvoie donc pas vers le jeu, mais vers `/api/relais` **sur le
serveur** : à cet instant le navigateur est sur le domaine du serveur, le cookie
est de première partie et lisible. Le relais lit la session et renvoie vers le
jeu avec le jeton dans le **fragment** (`#jeton=…`) — jamais dans un paramètre
`?`, car un fragment n'est pas envoyé aux serveurs et n'atterrit ni dans les
journaux ni dans les en-têtes `Referer`. Le jeu le lit puis efface aussitôt la
barre d'adresse.

> ⚠️ Le relais **vérifie la destination** contre la liste blanche d'origines.
> Sans ce contrôle, un lien forgé `/api/relais?vers=https://site-pirate`
> repartirait avec le jeton de session d'un joueur — donc son compte et ses
> achats. *Vérifié* : destination inconnue → 400, destination absente → 400.

**Sans compte Google**, on peut aussi s'inscrire par **email et mot de passe** :
même parcours, même fusion, mais tout se joue en un seul appel — pas de
redirection, donc le serveur rend directement le jeton. Le formulaire vérifie
la saisie avant d'appeler (email valide, 8 caractères minimum, la même longueur
que celle exigée par le serveur) : dire « il manque le mot de passe » tout de
suite vaut mieux qu'un aller-retour réseau pour l'apprendre.

Les refus sont traduits par **code** et non par message : Better Auth renvoie
`USER_ALREADY_EXISTS_USE_ANOTHER_EMAIL` d'un côté et de la prose anglaise de
l'autre. Traduire sur la prose, c'est afficher de l'anglais au premier
reformulage de leur part.

Sans les clés Google, **le bouton reste masqué** et le formulaire email suffit :
un déploiement sans clés propose moins, il ne tombe pas en panne.

### 🩺 Les trois états de l'écran du compte — et le quatrième qu'on ne Voyait pas

Le serveur répond `200` à tout, `/sante` comprise. Un serveur joignable dont la
base est morte est donc **indistinguable d'un serveur sain** pour tout ce qui
l'interroge — et l'écran du compte montrait quand même le formulaire email et le
bouton Google. Le joueur tapait son mot de passe, ça échouait, et **aucun mot ne
disait pourquoi**.

| état | ce que le joueur voit maintenant |
|---|---|
| serveur muet | « Hors ligne » — rien d'autre ne s'affiche |
| **serveur vif, base morte** | **« Comptes indisponibles »**, avec la cause, et **ni formulaire ni bouton Google** |
| tout va bien | le formulaire, et Google s'il est configuré |

⚠️ **LE SERVEUR SAVAIT DEPUIS LE DÉBUT.** `/sante` envoyait `saine` **et**
`raison` ; le client lisait `google` et jetait le reste. L'information existait,
elle repartait neuf lignes plus bas. C'est le même arbitrage que la boutique : un
écran qui ne dit pas pourquoi il ne marche pas renvoie à l'essai.

> ⚠️ Et le serveur ne savait pas non plus, dans un cas : **sans `DATABASE_URL`**,
> le bloc `if (baseDispo())` sautait l'appel à `tenterBase()` — la seule chose qui
> note la raison. Il répondait `saine: false` sans rien derrière. Maintenant il
> dit `raison: "DATABASE_URL absente"`, ce qui distingue « installe Postgres » de
> « le mot de passe a changé » : deux réparations sans rapport.

⚠️ **LA SONDE EST ATTENDUE, PLUS LÂCHÉE EN PASSING.** C'était un
`void sonderServeur()` — un tir parallèle dont la réponse arrivait après que
l'écran s'était peint. Le bouton Google restait donc masqué au premier
affichage sur une machine lente, et l'avertissement « comptes cassés » n'arrivait
qu'au lancement suivant. `sonderServeur` ne lève jamais, donc l'attendre ne peut
pas faire échouer la connexion : il rend le résultat certain au moment où l'appelant
met l'écran à jour.

### L'ordre pour que Google marche

Il est dans **[DEPLOY.md](DEPLOY.md)** ; il tient en quatre lignes, et **leordre
est obligatoire** :

| # | quoi | pourquoi |
|---|---|---|
| 1 | une base Postgres, et `DATABASE_URL` | sans elle, `auth` vaut `null` : **ni Google, ni email** — rien |
| 2 | `AUTH_SECRET` | le serveur **refuse de démarrer** en déployé sans elle |
| 3 | `server/.env` (copie de `.env.example`) puis `npm run dev` | les migrations Better Auth se jouent **au démarrage**, à la main ne s'est jamais fait |
| 4 | `GOOGLE_CLIENT_ID` + `GOOGLE_CLIENT_SECRET`, et l'URI de redirection enregistrée | sans elles, le bouton est masqué — c'est voulu |

> ⚠️ **L'URI de redirection s'enregistre EXACTEMENT** :
> `http://localhost:2567/api/auth/callback/google` en local. ⚠️ Et `PUBLIC_URL`
> **vide en local** : y mettre l'adresse de production fait croire au serveur
> qu'il est déployé, et Google redirige vers la production. Symptôme : *le bouton
> ne fait rien*.

### La boutique

Elle ne vend **que des couleurs** — dix teintes traditionnelles, de 500 文 à
1 500 文, plus trois qui ne s'obtiennent qu'en jade
([migration 002](server/migrations/002_boutique.sql) et
[004](server/migrations/004_coloris_ornements.sql)). Les 18 couleurs de la
palette libre restent gratuites : la boutique n'a **rien retiré** à personne,
elle ajoute.

> ⚠️ **Pourquoi pas les ornements de tête ?** Parce que dans ce jeu ils ne sont
> pas décoratifs : ils **décident du style** du guerrier perso (les cornes
> donnent la peau d'oni, les oreilles la ruse du renard — cf. `CUSTOM_STYLE`).
> Les vendre reviendrait à vendre un passif, donc de la puissance.

**Deux coloris pensés pour les cornes et les oreilles** — sans rien vendre
d'autre qu'une couleur. Dans le maillage, les deux ornements sont taillés dans
`matAccent`, c'est-à-dire la teinte du **bandeau** : une couleur de bandeau
*est* donc la couleur de ses cornes.

| Coloris | Prix | Pourquoi celle-là |
|---|---|---|
| **Kohaku 琥珀** (ambre) | 800 文 | la corne translucide prise dans la lumière ; sur une oreille de renard, le poil roux qui revient |
| **Shu 朱** (vermillon) | 40 翡翠 | la couleur que le jeu s'était réservée — liserés, torii, ligatures. La porter, c'est prendre la teinte de la piste |

Ce sont des couleurs de **matière**, de l'os et de la braise : elles ne disent
pas grand-chose sur un bandeau plat, et beaucoup sur une pointe.

**Le client n'envoie qu'un code.** Jamais un prix, jamais une monnaie, jamais un
solde : tout est relu dans la base au moment de l'achat, dans une seule
transaction. C'est la base qui refuse — `where mon >= prix` pour les fonds, la
clé primaire `(joueur, article)` pour le doublon. *Vérifié* : deux achats du même
article lancés simultanément → **un seul passe**, un seul déblocage, solde exact.

La valeur d'une couleur (`#rrggbb`) vit **dans la base**, pas dans le jeu :
ajouter une couleur à vendre est une simple ligne de SQL, sans redéployer le
client.

### Le serveur HTTP partagé

Les courses (websocket) et les comptes (HTTP) tiennent sur **un seul port**,
donc un seul service à déployer. Deux pièges rencontrés, tous deux invisibles
en test :

1. **Colyseus installe ses propres routes HTTP** sur le même serveur, et Node
   appelle tous les écouteurs à la suite **sans attendre** un gestionnaire
   asynchrone — Colyseus répondait 404 pendant que Better Auth interrogeait
   encore la base. D'où l'aiguilleur unique installé après le `listen()`
   ([server/src/index.ts](server/src/index.ts)).
2. **CORS.** Le jeu (Vercel) et le serveur (Railway) sont sur deux domaines. Le
   navigateur envoie donc une requête préparatoire `OPTIONS` avant tout appel
   authentifié, et bloque en silence si personne n'y répond. `curl` ne fait pas
   ce préalable : **les tests en ligne de commande passaient alors que le vrai
   jeu échouait.** On répond désormais à `OPTIONS`, et on renvoie l'origine
   exacte de l'appelant — jamais `*`, qui ouvrirait l'API à n'importe quel site
   au nom d'un joueur connecté.

## 🔊 Le son — tout est synthétisé

Pas un seul fichier de bruitage : tout est fabriqué en Web Audio à la volée.
Rien à télécharger sur mobile, aucun asset à gérer.

### Un feu et des oiseaux, deux mécaniques opposées

Les deux biomes qui parlent le font de façons qui n'ont rien à voir — et c'est
**le contenu qui impose la forme**, pas l'inverse :

| | 🔥 Brasier du village | 🐦 Oiseaux de la bambouseraie |
|---|---|---|
| Nature | **continu** | **espacé** |
| Donc | une boucle | des événements |
| Cadence | permanent + 2 à 8 craquements/s | un chant toutes les 3 à 7 s |

Boucler un chant d'oiseau ferait entendre la répétition au deuxième tour ; poser
une nappe de crépitements par événements coûterait des dizaines de nœuds Web
Audio par seconde. Chaque son veut sa mécanique.

> **Du bruit BRUN, pas blanc.** Le blanc siffle comme une friture, le brun
> gronde. C'est toute la différence entre « radio mal réglée » et « feu ».
>
> **Un glissando, pas une note.** Un chant d'oiseau est une fréquence qui
> *glisse* ; une sinusoïde fixe sonne comme une alarme.

### Séparer la nappe des craquements

Les crépitements étaient d'abord **cuits dans la boucle**. Défaut de fond : les
deux ne faisaient qu'**un seul volume**. Baisser le grondement — qui couvrait le
village — baissait du même coup les craquements, qui sont justement ce qu'on
veut entendre. Ils vivent désormais à part : deux réglages indépendants.

La force d'un craquement suit `hasard²·²` : **les gros sont rares**. Sans cette
décroissance, ils se valent tous et le feu devient un grésillement uniforme.

### Ce que la mesure a changé

La fabrication de la boucle coûtait **114 ms**, et elle serait tombée à
l'instant exact où l'on entre dans le village, à 28 m/s.

| Correction | Effet |
|---|---|
| Génération à 22 kHz au lieu de 48 | 114 → 64 ms *(le passe-bas coupe à 1 150 Hz : au-delà de 2 300 Hz il n'y a rien à représenter)* |
| Crépitements sortis de la boucle | 64 → **21 ms** |
| Cuisson **provoquée au décompte** | plus aucun à-coup en course |

La cuisson se fait au même endroit que la compilation des shaders, et pour la
même raison : à l'arrêt sur la grille, personne ne le sent. Coût par image
ensuite : **0,001 ms** au menu, 0,010 ms au village, 0,0005 ms en forêt.

Deux gardes non cosmétiques : `dt > 0` (sinon la préchauffe craquerait en plein
3‑2‑1) et `feuVoulu > 0` (sinon le feu craquerait encore après la sortie du
village — la nappe s'éteint en fondu, un événement ne se fond pas).

### Le banc d'essai

```bash
# http://localhost:5173/sfx-lab.html
```

Il contient **tout ce que le jeu peut émettre** : les 14 bruitages, les deux
ambiances de biome et les trois musiques, avec deux volumes séparés. Un son
absent d'ici ne se juge qu'en course, donc au milieu de dix autres et une fois
sur vingt — autant dire jamais.

Les ambiances y sont des **interrupteurs**, pas des boutons : elles ne se jugent
pas au clic mais **à la durée**. Une nappe peut être parfaite trois secondes et
insupportable au bout de trente.

## 🗺️ Roadmap

- [x] Course solo 1 920 m : obstacles, trébuchement, chrono, record
- [x] Duel en ligne : matchmaking, piste partagée, adversaire visible, victoire
- [x] 🎌 Salons jusqu'à 10 : code privé, liste publique, partie rapide, prêt/hôte, décompte 10 s, chat, classement
- [x] 🔥 Sprint final au martèlement, calibré pour départager les ex æquo
- [x] 🥷 Le roster : Yasuke, Hana, Oni-Maru, Tamae — passifs, aperçu 3D, synchro en duel
- [x] 🎌 Le menu : écran-titre, choix du guerrier, options (pseudo, qualité), aide
- [x] 🥷 Le roster en entraînement : Hana, Oni-Maru, Tamae, et le boss Kurokumo
- [x] 📜 Les 10 parchemins de la fiche, et des rivaux qui les jouent aussi
- [x] 🎋 La bambouseraie 竹 écrite entièrement — puis retirée de la course,
      vivante et mesurée (cf. `## 🎋 La bambouseraie quitte la course`)
- [x] 🎚️ Six crans de qualité, qui pilotent les pixels **et** le décor
- [ ] 🔊 **Le son** — il n'y en a aucun pour l'instant. À faire avant d'ajouter
      l'option « Son » au menu : un interrupteur qui ne coupe rien serait pire
      que pas d'interrupteur du tout.
- [ ] 🌍 Mise en ligne publique (Vercel + Railway)
- [ ] 🎨 Vrais modèles 3D low-poly, sons, décors variés
- [ ] 👹 Kurokumo jouable — il est `pickable: true`, mais sa fiche dit encore
      « pas encore jouable » et il n'a pas de passif (roster.ts)

> ⚠️ **Trois cases de cette liste sont périmées, et la liste ment sur elles.**
> Le son existe (`sfx.ts`, `audio.ts`), la mise en ligne est faite
> ([DEPLOY.md](DEPLOY.md)), et Kurokumo est `pickable: true`. Les garder
> cochées ici serait une liste qui ment — c'est-à-dire une liste à laquelle on
> ne se fie plus. Ce qui reste est en dessous.

## 🎋 La bambouseraie quitte la course, une deuxième fois

**La forêt de bambous 竹 n'est plus dans la course.** Elle est retirée de la
SEULE liste qui la fait exister — `BIOMES`, dans `src/biomes.ts` :

```ts
export const BIOMES: readonly Biome[] = [/* BAMBOUS, */ VILLAGE, PONT, FUJI]
```

⚠️ **ELLE EST RETIRÉE, PAS SUPPRIMÉE — ET LA DIFFÉRENCE TIENT À UN SEUL MOT :
`export`.** Sept cents lignes de texte mort cesseraient d'être compilées : elles
ne suivraient plus les changements de l'interface `Biome`, et l'on retrouverait
dans six mois un biome qu'on croyait « en pause » et qu'il faudrait en fait
réécrire. `export const BAMBOUS` la garde VIVANTE : typée, vérifiée à chaque
build, et `npm run bambous:test` la mesure toujours — le banc l'importe
désormais directement au lieu de la chercher dans la course. Il n'y a pas de
seconde liste (`BIOMES_EN_PAUSE`) à tenir, et c'est pour ça qu'il n'y en a pas.

**Ce que le retrait change, mesuré** (`node tools/mesurer-scene.ts tous`, même
graine, même course) :

| | avec la forêt | sans elle |
|---|---|---|
| Pic d'appels, **Ultra** | **160** | **124** |
| Pic d'appels, **Maxi** | 148 | 120 |
| Pic d'appels, **Moyen** | 138 | 116 |
| Pic d'appels, **Faible** | 129 | 111 |
| Pic d'appels, **Fluide** | 118 | 106 |
| Biomes en course | 4, en quarts | **3, en tiers** |

Trois conséquences, dont une visible :

- la course **commence au village en flammes** — elle s'ouvrait sur l'aube verte ;
- les 🐦 **oiseaux disparaissent**, du son et de l'image : la bambouseraie était
  le seul biome à porter `ambiance: 'oiseaux'` ;
- ses **deux radeaux** (le plein, et celui sur pilotis) ne se croisent plus en
  piste. Les trois autres biomes ont les leurs, le tunnel existe toujours.

⚠️ **CE N'EST PAS UNE SUPPRESSION, DONC REVENIR TIENT EN UN MOT.** Remettre
`BAMBOUS` dans `BIOMES` — ou le décommenter — rend la forêt telle qu'elle est
partie : même lisière, mêmes touffes, mêmes volées. Rien d'autre à toucher,
et aucun banc à corriger.

## 📜 L'univers

Japon, ère Sengoku. Le pays brûle. Nobunaga convoque les meilleurs guerriers
pour le **Tournoi des Voies** : une course à travers forêts de bambous,
villages en flammes, ponts au clair de lune et flancs enneigés du Fuji. Sur la
route, des **parchemins de techniques** — pour se surpasser, ou saboter les
rivaux. Premier au torii sacré, une lame légendaire à la clé.

### Les biomes 🏞️

La course traverse plusieurs décors, à parts égales (`src/biomes.ts`). Ce n'est
pas que de l'habillage : sur 1 920 m de couloir uniforme, on perd la notion
d'avancement. Le chrono dit qu'on progresse, l'œil dit qu'on fait du surplace.
Des décors qui changent, ce sont des repères — « je suis dans les flammes, donc
à la moitié ».

| Part | Biome | Brume | Portée | Décor |
|---|---|---|---|---|
| 0–33 % | **Village en flammes** 火 | orange, fumée | 26 → 72 | Masures et braises |
| 33–66 % | **Pont au clair de lune** 月 | indigo | 30 → 92 | Rambardes, lanternes |
| 66–100 % | **Flancs du Fuji** 雪 | **gris clair** | 38 → **105** | Rochers neigeux, pins |
| — | **Forêt de bambous** 竹 | vert sombre | 26 → 68 | **HORS COURSE** — écrite, exportée, mesurée, pas tirée |

⚠️ **`BIOMES[0]` n'est pas une fissure dans le découpage.** Trois choses en
dépendent, et il ne se déplace pas à la légère : le partage en
`BIOMES.length` fractions, l'**ambiance hors course** — `distance` vaut `-1`,
donc elle retombe sur ce premier biome, aujourd'hui le village en flammes, dont
on ne voit plus rien au menu puisque le menu est un fond de couleur — et le
**créneau 0 de la course sans fin**, que `ordreSlot` force sur lui.

### 🎋 La bambouseraie est revenue, et ce que son retour a coûté

> ⚠️ **HORS COURSE AUJOURD'HUI.** Ce chapitre raconte son PREMIER retour : il a
> eu lieu, et ce qu'il a appris est toujours dans le fichier. Elle a été retirée
> une deuxième fois, sans `BIOMES_EN_PAUSE` cette fois — l'export suffit.
> Cf. `## 🎋 La bambouseraie quitte la course`.

Elle avait été retirée de la course, **pas supprimée** : tout son code vivait dans
`BIOMES_EN_PAUSE`, ce qui la gardait typée et vérifiée à chaque build. Sept cents
lignes de texte mort, elles, cesseraient d'être compilées — et l'on retrouverait
dans six mois un biome « en pause » qu'il faudrait en fait réécrire.

> ⚠️ **Le test qui nommait le village est devenu faux sans que la règle change.**
> `ordreSlot` renvoie `BIOMES[0]`, et le banc affirmait « on commence TOUJOURS
> par le village en flammes » en testant `s[0] === 0`. Les deux disaient la même
> chose tant que le village occupait la première place. Le nom est donc maintenant
> **tiré de la table** (`BIOMES[0].nom`) : un test qui ment sur ce qu'il mesure
> est pire que pas de test, car on le lit, on se fie, et on corrige le code
> alors que c'est le test qui était périmé.

Mesuré avant/après sur la même course de 1 920 m (`mesurer-scene.ts`, deux
exécutions, la seconde avec `BAMBOUS` remis dans la liste) :

| | 3 biomes | 4 biomes |
|---|---|---|
| **pire** meshes visibles | 120 (à 1 192 m) | **148** (à 278 m) |
| géométries distinctes | 296 | 398 |
| matériaux distincts | 43 | 48 |

> ⚠️ **Le pic se déplace de 1 192 m à 278 m, et c'est le seul chiffre qui
> compte.** Le décor le plus lourd n'était plus le pire moment de la course, il
> en devenait le **premier quart** — 148 appels de dessin d'affilée dès la
> sortie, là où l'on accélère. Les +28 appels sont la forêt, et ils sont le
> prix de sa densité (cf. « Ce qui fait qu'une forêt ressemble à une forêt » :
> chaque massif est soudé, donc charger ne coûte qu'en appels).
>
> ⚠️ **148 reste sous la ligne de confort (~150)** que le biome lui-même s'était
> fixée en portant son `ecartDecor` de 6 à 7 m — mais de peu. Le levier reste
> celui-là, et il est dans `BAMBOUS.ecartDecor`.
>
> Les **géométries** bondissent de 102 : ce sont les massifs soudés, chacun le
> sien. Les **matériaux**, eux, ne gagnent que 5 — le partage de matière tient,
> et `MAT_FEUILLE` sert tout le décor sans se dupliquer.

Le régime établi, lui, bouge peu : `npm run endurance` sur 20 km donne **4,3 →
5,1 µs/image**, soit 0,03 % d'une image à 60 Hz.

> ⚠️ **Le premier palier de l'endurance bondit : 66,8 → 770 µs.** Ce n'est pas
> une dérive, c'est la bambouseraie qui se construit pour la première fois dans
> le processus. Et **le jeu ne le paie pas en course** : `track.update(dt, 0, 0)`
> peuple 85 m de piste à vitesse nulle pendant le décompte, puis
> `renderer.compileAsync` cuit ces matériaux pendant qu'on est immobile sur la
> grille. Le banc, lui, ne fait pas passer par le décompte — il mesure donc à nu
> ce que le jeu, lui, avance pendant l'arrêt.

### 🏠 Les deux rives du pont

Le pont borde sa voie de **maisons sur pilotis** — toit pyramidal rouge, véranda,
volets bleus. Le toit vif porte seul la lecture : c'est le biome le plus froid et
le plus sombre, une maison de bois brun s'y noierait.

**Les deux bords n'ont pas la même échelle** — petites à gauche (faîte 3,5 à
4,8 m), grandes à droite (5,7 à 7,9 m). Deux rives identiques se lisent comme un
couloir tapissé ; en cassant la symétrie, on donne une **orientation** au
paysage.

> 🐛 **Le pool de décors donnait la priorité à la gauche.** Il n'était indexé que
> par biome, les deux bords y puisaient, et la boucle d'apparition demande
> toujours la gauche en premier (`for (const cote of [-1, 1])`) — `find` rendant
> le premier libre, un massif remarquable partait systématiquement du même côté.
> *Symptôme observé en jeu : des maisons à gauche, jamais à droite.*
>
> Le pool est désormais indexé par biome **et par côté**. Mesuré après
> correction : **6,8 % à gauche, 7,0 % à droite** — l'écart a disparu.

Trois réglages portent tout le sens :

- **Le village voit le moins loin** (72 m). On y réagit plus vite : c'est le pic
  de tension, placé quand le joueur maîtrise enfin ses contrôles.
- **Le Fuji voit le plus loin** (105 m) et c'est le **seul biome clair**. Après
  trois actes dans le noir, l'arrivée sur la neige est un coup de projecteur —
  et pour la seule fois de la course, la brume cesse de cacher l'horizon : on
  voit le torii sacré arriver. Il couvre exactement la zone de sprint final.
- **Les frontières sont des fractions, pas des mètres.** Si la longueur de course
  change, le découpage suit tout seul.

Les **couleurs** se fondent sur les ~5 % précédant chaque frontière (≈ 4 s) :
jamais de « claquement ». Le **décor**, lui, suit la frontière STRICTE
(`indexBiome`) et se plante d'après le point où il APPARAÎT — 85 m devant, pas
sous nos pieds. Sans cette avance, un bambou semé pendant qu'on entre dans le
village nous arriverait dessus en pleine fournaise.

### 🎋 Le bambou pousse en TOUFFES

Un rhizome donne une touffe, et les chaumes en sortent serrés autour du même
point. On semait pourtant chaque tige **indépendamment**, à plat sur toute la
bande — d'où une forêt également clairsemée partout, où l'œil ne trouvait aucun
groupe auquel se raccrocher et où les trous se voyaient d'autant mieux qu'ils
étaient réguliers.

On tire donc des **centres**, puis les tiges autour. Même quantité de géométrie,
répartition tout autre : des paquets denses, et de vraies clairières entre eux.

> ⚠️ `sqrt` sur le rayon du tirage. Sans lui, un tirage uniforme sur *r* entasse
> tout au centre — l'aire croît comme *r²* — et la touffe redevient un poteau.

Deux ajouts qui vont avec le groupement, parce qu'un paquet serré de tiges
identiques se lirait comme un motif répété :

- une tige sur douze est **sèche** (brune) — les vieux chaumes jaunissent sur
  pied, au milieu des jeunes ;
- 2 à 3 **branches** en haut des tiges détaillées. Les nœuds disaient déjà
  « bambou » de près ; les branches le disent **de loin, à la silhouette** — et
  c'est à la silhouette qu'on lit un massif à 28 m/s. Réservées aux ~30 tiges
  ornées : sur les 200 fûts de remplissage, elles coûteraient sans rien ajouter,
  la canopée couvrant déjà tout à cette hauteur.

### 🪨 Les obstacles du Fuji

Le biome n'en avait **aucun** : ses trois obstacles étaient les blocs nus du
repli, le seul endroit de la course où l'on voyait la géométrie brute du jeu.

| | Ce que c'est |
|---|---|
| **saut** | une congère — trois rochers à demi enfouis, coiffés de neige |
| **glissade** | une poutre de glace, stalactites dessous, cordages dorés |
| **mur** | un gros rocher anguleux, calotte de neige sur le dessus |

> **La valeur avant la teinte.** C'est le biome CLAIR : un obstacle blanc sur un
> sol blanc ne se verrait pas, et c'est la portion où l'on martèle pour le
> sprint — on n'a pas le temps de déchiffrer. Tout est bâti en roche **sombre**,
> la neige ne fait que coiffer.

Les **cordages dorés** de la glissade sont repris tels quels de la perche de la
bambouseraie : l'or est devenu le signal du « glisse », et le changer ici
obligerait à réapprendre la lecture en pleine course, juste avant le sprint.

Les **stalactites** ne sont pas de l'ornement : la barre seule pouvait se lire
comme un appui. Elles disent qu'il faut se baisser.

> ⚠️ Le décor a longtemps utilisé `ambianceA().index`, qui bascule au MILIEU du
> fondu de couleur. Il quittait donc la forêt **133 m avant la vraie frontière**,
> alors que le sol était encore vert à 100 % : ~85 m sans un seul bambou avant
> que quoi que ce soit ne l'annonce.

### Ce qui fait qu'une forêt ressemble à une forêt 🌲

Quatre passes à *ajouter du bambou* n'ont rien donné. À chaque fois, la mesure a
montré que le problème était ailleurs — et c'est la leçon la plus utile de tout
ce chantier : **mesurer avant d'ajouter**.

| Symptôme | Cause réelle | Correctif |
|---|---|---|
| « Ça fait des trous » | Les tiges du fond étaient **25× plus clairsemées** (75 tiges sur 20 m de large contre 50 sur 5,5) | Raisonner en **tiges par m²**, pas en nombre |
| « La bande près de la piste est vide » | Le détail était lié à la position : une tige ornée coûte **12×** une tige nue, donc impossible d'en mettre près | Un **étage intermédiaire** de fûts nus |
| « Un parc à poteaux » | Densité de fûts déjà à 3/m² : ce qui manquait, c'étaient les **feuilles** et une **canopée** | Feuillage partout + voûte qui déborde au-dessus de la piste |
| « Ni sol ni ciel » | Le sol faisait **14 m de large** : tout le décor au-delà flottait au-dessus du vide | Un **sol de forêt** de 260 m |
| « Dense ici, vide là » | `ry: rng() * π` : une feuille vue **par la tranche disparaît** | Brider `ry`, faire tourner la lame dans son plan (`rz`) |

Deux règles en sont sorties, valables pour tout décor :

- **Rien ne doit être plus sombre que le fond.** La couleur de brume EST
  l'arrière-plan : une surface plus sombre qu'elle se lit comme un TROU, pas
  comme du sol. Hiérarchie actuelle, du clair au sombre :
  `ciel 0,0338 > sol de forêt 0,0279 > piste 0,0259 > brume 0,0233`.
- **La densité au mètre ne dépend que du rapport tiges / écartement.** Charger
  un massif ne coûte RIEN (tout est soudé) ; en rapprocher coûte un appel de
  dessin. On espace donc, et on remplit.

⚠️ **Le fond de scène vaut la brume ÉCLAIRCIE (×1,45)**, pas la brume. À
l'identique, tout ce qui dépassait sa portée s'y confondait : plus de ligne
d'horizon, plus de différence entre le ciel et la forêt lointaine.

⚠️ **La piste possède la brume, le fond et les sols**, pas `main.ts` — seule
elle sait où on se trouve sur la course. Hors course, `distance` vaut `-1` :
l'ambiance retombe sur le premier biome de la liste. Sans ça, la brume gardait
la couleur du dernier endroit traversé, et finir sur le Fuji laissait un menu
tout blanc.

## 🎋 Faire croire à une GRANDE forêt

> ⚠️ **HORS COURSE.** Ce qui suit s'applique au biome `BAMBOUS`, qui a quitté
> `BIOMES` mais reste compilé et mesuré (`npm run bambous:test`). Rien ici n'est
> à jeter : c'est ce qui fait qu'elle reviendra telle qu'elle est partie.

Une forêt de bambous depuis la première image, et elle ne l'était pas. Deux
mesures, deux causes — et ni l'une ni l'autre n'avait trait à la densité, qui
était déjà juste et déjà comptée en tiges par m².

| | avant | après |
|---|---|---|
| portée du décor | 24 m | **44 m** |
| hauteurs de massif | 7–24 m | **8–30 m** |
| silhouettes distinctes | 1 | **9** (sur 24 massifs) |
| pire meshes visibles | 148 | **148** |
| µs/image à 20 km | 5,1 | **4,2** |

Le pic d'appels de dessin n'a pas bougé d'une unité : c'est le but. La lisière
aurait pu être un troisième maillage, et ce serait +1 appel **par massif**, soit
une vingtaine au pic. Elle est donc soudée dans le solide existant — gratuite en
appels, payée en triangles seulement. Le réglage de qualité s'appuie dessus :
comme la lisière ne coûte aucun appel, **écarter les massifs** est le seul levier
qui baisse vraiment le pic (148 → 118 à « Fluide », soit un cinquième du budget
de dessin en moins).

### La lisière, qui est le vrai mot

Le rideau de tiges s'arrêtait à 24 m. Au-delà : le sol nu, puis la brume. À
28 m/s, en regardant droit devant, **cet arrêt se voyait** — et un arrêt qui se
voit n'est pas un lointain, c'est un bord. On ne se figurait pas une forêt, on
se figurait un bosquet entouré de vide.

Le remède n'est pas d'allonger le décor, c'est de **combler l'intervalle** entre
le rideau et la brume. Où s'arrête se mesure, il ne se devine pas :

| distance | part de brume (`near = 26`, `far = 68`) | ce qu'on lit |
|---|---|---|
| 24 m | 0 % | les tiges, toutes nettes — et le vide juste après |
| **44 m** | **43 %** | une silhouette nette : c'est là qu'il faut du bois |
| 60 m | 81 % | à peine plus qu'une ombre |

⚠️ **Elle est semée ENRACINÉE (√).** Un tirage uniforme sur la distance
entassait tout contre le rideau et laissait le même trou dix mètres plus loin —
c'est exactement le défaut que les touffes avaient déjà donné.

⚠️ **Elle va dans la soudure du solide, pas dans un troisième maillage.** La
tentation était évidente : un plan « lointain lointain » et son matériau. C'est
précisément ce qu'il ne fallait pas — la forêt est à **148 appels de dessin
visibles, à deux doigts du plafond de confort (~150)**, et un maillage de plus
par massif c'est une vingtaine d'appels au pic. La lisière est donc **gratuite
en appels de dessin** et ne paie que ses triangles : 8 par tige, dans un budget
qui, lui, a de la marge.

### Cinq caractères, et pas cinq programmes

Une course croise environ **140 massifs** (2 bords × 480 m ÷ 7 m). Ils
sortaient tous du même moule, donc l'œil lisait un motif répété — et une forêt
sans variété se lit comme un décor **petit**. La densité ne se voit pas de loin ;
la **silhouette**, si.

| Caractère | Hauteur | Ce qu'il dit |
|---|---|---|
| **Futaie** | 12–19 m | les grands chaumes droits — l'image attendue, donc jamais le cas par défaut |
| **Fourré** | 5–9 m | bas et dru : il ferme le regard, et fait regretter la clairière |
| **Clairière** | 8–13 m | le plus important du jeu, et le moins rempli |
| **Jeunesse** | 3–6 m | un repeuplement de pousses |
| **Sec** | 9–14 m | un peuplement de vieux chaumes, presque tous morts |

⚠️ **Une clairière n'est pas un massif moins dense, c'est un massif DÉVASTÉ.**
Baisser le compte partout ne donne qu'une forêt maigre — et une forêt maigre
reste une forêt, seulement triste. Ce qui manque, c'est un trou qui a un **bord** :
la bande proche s'ouvre et le rideau lointain reste debout derrière. L'œil lit
alors une clairière *et* une profondeur derrière elle.

⚠️ **Les cinq sont des NOMBRES, pas des comportements.** Ils ne font que
pondérer des tirages déjà faits. Aucun n'ajoute un maillage — c'est ce qui
permet d'en tirer cinq sans payer.

⚠️ **Le feuillage ne descend jamais sous 3,4 m.** Le personnage « jeunesse » fait
des tiges de 3 m, dont le feuillage partait à 68 % : **2 m de haut**, à 5,6 m du
centre. Un plan vert de cette taille se lit comme un élément de *jeu*, alors que
c'est de la végétation pas là où l'on court — et on ne réapprend pas à faire la
différence en courant. Le plancher est donc une constante du décor, pas une règle
du personnage.

### 🐦 Des oiseaux qui volent

> ⚠️ **PLUS AUCUN OISEAU EN COURSE.** La bambouseraie était le seul biome à
> porter `ambiance: 'oiseaux'`, et elle a quitté la liste : le chant et les
> volées restent écrits, appelés à chaque image, et reçoivent tous les deux
> `0`. Le jour où un autre biome portera `oiseaux`, ils reviendront sans une
> ligne de code ajoutée.

Le son existait déjà : la bambouseraie est le seul biome à porter `ambiance:
'oiseaux'`. On entendait donc des chants dans un ciel parfaitement vide.

**La règle qui décide de tout : un vol n'apparaît que là où on l'entend.**
`majOiseaux` reçoit la même information que `oiseauxAmbiance` — le biome
porte-t-il `oiseaux` — donc l'image et le bruit ne peuvent pas se contredire.
Ajouter `oiseaux` à un autre biome lui donnerait des oiseaux sans écrire une
ligne de plus.

⚠️ **Hors course, le décor est le PREMIER biome — aujourd'hui le village en
flammes.** Il n'y a donc pas d'oiseaux derrière le titre. Un décor qui se fige
au moment où l'on quitte la course se lit comme un arrêt de la machine, et
c'est la raison d'être du calcul `BIOMES[track.biomeA(-1)]` : il suivra le
premier biome, quel qu'il soit. *(Le menu ne montre plus la scène du tout — un
fond de couleur — mais le calcul tient toujours, et il n'a pas de raison
d'être faussé.)*

⚠️ **Une volée = UN maillage, et les sommets sont réécrits à la main.** Un
oiseau en `Group` pour animer ses ailes coûterait deux appels de dessin pièce :
six oiseaux, deux volées, **vingt-quatre appels posés dans le ciel**. À la
place : six sommets par oiseau, deux triangles, et l'aile qui bat est un `y`
qu'on recalcule — 36 écritures par volée et par image.

Le prix de ce choix est réel et il est écrit dans le module : les oiseaux d'une
même volée sont dessinés dans un ordre fixe. À 30 m dans une brume de forêt,
cela ne se voit pas.

Les deux oublis que three.js ne signale pas, tous deux dans `oiseaux.ts` :
`DynamicDrawUsage` sans quoi la carte graphique relit des sommets en cache, et
`frustumCulled = false` sans quoi la sphère d'encombrement — jamais recalculée
puisqu'on réécrit les positions — déclare la volée hors champ. Le second ne se
voit qu'après une minute de jeu.

### 🐛 Un bug que personne n'avait vu

Le banc a mesuré `x le plus proche : −2,25 m` en coordonnées locales du massif,
soit **3,35 m du centre de la piste — 35 cm en dedans de la paroi** (3,70 m).

La cause : les touffes sont semées sur une bande à partir de `x = 0`, et **une
tige peut tomber `r` mètres avant le centre de sa touffe** — jusqu'à 1,3 m. La
forêt n'était donc pas à 5,6 m du centre comme le suppose `spawnDecor`, mais à
5,6 − 2,25.

C'est la règle absolue du jeu qui était violée — *rien ne masque jamais un
obstacle* — **depuis que les bambous poussaient en touffes**. Et ça ne se voyait
pas : un maillage ne se plaint pas d'être deux centimètres trop près. `semeTouffes`
prend maintenant un `x0`, et les centres commencent au-delà du plus grand rayon.

| | avant | après |
|---|---|---|
| tige la plus proche | 3,35 m du centre | **4,92 m** |
| marge après le mur | **−0,35 m** | **+1,22 m** |

```bash
npm run bambous:test
```

Le banc vérifie la portée (le vide est-il comblé jusqu'à la brume ?), le
dégagement, la variété des silhouettes, le **nombre de maillages** (deux, plus
jamais trois — c'est le seul garde-fou contre le plafond d'appels de dessin) et
les oiseaux (une volée se forme-t-elle, les ailes battent-elles, les coordonnées
restent-elles finies ?).



## 🚃 Les plateformes : sauter pour ALLER quelque part

Jusqu'ici sauter ne servait qu'à **éviter**. Les plateformes — les « wagons » —
en font un moyen de se déplacer : en hauteur on est à l'abri de tout ce qui
traîne au sol.

**La hauteur fait la règle.** À `PLATEFORME_H = 2,70 m` (et 2,40 m pour un mur),
l'apex du saut n'est que de **2,07 m** : on ne peut PAS sauter dessus. Jamais.
Il ne reste que deux entrées, sans aucune zone grise :

| Entrée | Coût | Fréquence |
|---|---|---|
| **La rampe** | gratuit, on y monte en courant | une fois sur deux |
| **L'escalade** | **1,0 s** — la plus lourde erreur du jeu | sinon |

On passe **toujours** : l'escalade n'est jamais un cul-de-sac, et l'on se
retrouve en haut, sur la route rapide. Rester bloqué contre un mur en pleine
course serait insupportable. Le coût est calibré par simulation en rejouant la
boucle de vitesse de `main.ts` (méthode validée au passage : le trébuchement
existant y mesure 0,554 s contre 0,53 s documenté).

Un **convoi** est fait de 1 à 3 wagons à la même hauteur, séparés de trous de
6 à 11 m qu'on franchit d'un saut — le chemin en l'air. Vu de côté, un wagon est
une **paroi** : on peut s'y accrocher et la longer, ce qui donne une troisième
réponse, la seule qui demande du geste. On n'escalade que **de face**.

⚠️ **Les plateformes sont générées AVANT les obstacles.** L'ordre inverse
plafonnait la densité à 7 par course quoi qu'on demande : les obstacles tombent
tous les 10 à 17 m et ne laissaient jamais 50 m de ligne libre. On en a
maintenant **26 par course**, un convoi toutes les ~4 s.

> **L'invariant, testé à chaque mètre de 200 courses** : il reste TOUJOURS au
> moins une ligne libre de tout — ni plateforme, ni obstacle. Sans lui, une
> rangée pourrait n'offrir qu'un plateau sans rampe pour seul passage, et donc
> imposer une seconde de pénalité sans aucune alternative.

⚠️ **Le visuel et la collision sont séparés** (`TAILLE_OBSTACLE`). Chaque biome
habille ses obstacles à sa façon ; la boîte, elle, ne dépend jamais du maillage.
Vérifié en sondant la boîte réelle en pleine course : les biomes bloquent aux
mêmes hauteurs au centimètre près, quel que soit leur habillage.
