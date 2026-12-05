# moodfor… — vitrine Monogramme (v21)

Page client : un exemple de chaque sac (forme, dimensions), les étoffes vierges disponibles, puis le composeur de monogramme intégré. Affichée sur moodfor.fr dans un bloc de code Squarespace, servie par GitHub Pages.

Dépôt **public** : contenu client seulement. Ni métrage, ni prix d'achat, ni code atelier, ni fournisseur. Pas de mode atelier dans ce dépôt : les réglages se font dans le fichier atelier local (projet Conso).

## Contenu

| Fichier | Rôle |
|---|---|
| `index.html` | la page |
| `vitrine.js` | modèles, étoffes, modèle mis en avant |
| `img/modeles/`, `img/etoffes/` | photos traitées (rotations et recadrages de Dee appliqués) |
| `composeur/index.html` | composeur « Composeur Vitrine » de Claude Design (projet « Monogrammes broderie Moodfor »), export autonome du 29/11/2026, mode cliente seulement, appelé avec `?integre=1&modele=…&etoffe=…` ; export du 29/11/2026 au brief v7 (noms de style Pam / 70’s / Intemporel, tailles P et M, récapitulatif PDF de commande, `dispo`, noms de fils en français, géométrique bleu à l'échelle mesurée). Quand il envoie `mfComposeurPret`, la vitrine change le modèle et l'étoffe par message (`mfModele`, `mfEtoffe`), sans le recharger : le client garde initiales, police, casse, composition et fils. S'il faut recharger (étoffe incompatible avec le nouveau modèle), la vitrine remet dans l'adresse le dernier état reçu (`mfComposeurEtat` : `initiales`, `police`, `casse`, `compo`, `dispo`, `fils`) ; le bouton « Écrire à l'atelier » reprend ce même état dans l'e-mail. La section Simulation est masquée ; `&simulation=1` la fait revenir |
| `squarespace_bloc-code.html` | à coller dans un bloc de code Squarespace |

## Mise en ligne (une fois)

1. Décompresser le dépôt dans `~/Documents/GitHub/` : on obtient le dossier `vitrine-monogramme/`.
2. GitHub Desktop : *File › Add Local Repository…* › ce dossier › lien *create a repository* › nom `vitrine-monogramme`, sans README, *Git Ignore* et *License* sur *None* › *Create Repository* (premier commit fait).
3. *Publish repository*, compte `moodfor1970`, en DÉCOCHANT *Keep this code private*.
4. github.com › dépôt › *Settings › Pages* : *Source* = *Deploy from a branch*, branche `main`, dossier `/ (root)`, *Save*. Adresse (1 à 3 min) : `https://moodfor1970.github.io/vitrine-monogramme/`.
5. Squarespace : page Monogramme › bloc *Code* (mode HTML, *Display Source* désactivé) › coller `squarespace_bloc-code.html` (adresse déjà remplie). JavaScript et iframe dans un bloc de code : plan Core ou supérieur.

## Mises à jour

- v21 (04/12/2026) : composeur = export Claude Design v15 (récapitulatif PDF : lettres et barres en aplat à la couleur exacte du fil, marge de page nulle à l'impression, « moodfor… », lien public www.moodfor.fr/initiales avec tout l'état, prix en euros ronds, page 2 seulement si des coordonnées sont saisies, mentions d'atelier retirées, taille sans code P/M, points de broderie calculés sur les contours des polices). Vitrine : au premier chargement, `initiales`, `police`, `casse`, `compo`, `dispo` et `fils` de l'adresse sont relayés au composeur. Bloc Squarespace : il transmet ces six réglages en plus de `modele` et `etoffe`.
- v20 (01/12/2026) : composeur = export Claude Design v14.1 (retours v14 et v14.1) : six dos de sacs en vente ajoutés à « Sur un vrai sac » (Dorothée labyrinthe crème et olive, Emma pétales caramel, Julie pétales crème, Carla pétales noir et crème), initiales seules ; sur un vrai sac, la taille du monogramme suit la largeur du sac photographié (L < 60 cm : P, 119 mm ; sinon M, 170 mm), la broderie estimée et le prix suivent toujours le modèle. Vitrine inchangée.
- v19 (30/11/2026) : composeur = export Claude Design v13.1 (retours v13 et v13.1) : compositions en tableaux (3 colonnes × 2 lignes par style), encadré « Votre sélection » sous la palette, espaces réduits (6 322 → 3 310 px de haut à 1 078 px de large), palette mobile en deux temps (16 familles, puis 10 teintes). Vitrine inchangée.
- v18.1 (30/11/2026) : Julie : une seule photo, `julie_02.jpg` (Dee, 17:23 : « prends le J8 pas le J9 ») ; exemple « étoffe à motif graphique, crème, ocre et brun ». `julie_01.jpg` n'est plus appelée (fichier laissé dans le dépôt).
- v18 (30/11/2026) : composeur = export Claude Design du 30/11/2026 (retour v12) : prix du sac (prix du site moins 25 €, sauf Ursula), broderie estimée, acompte de 50 %, coordonnées et case CGV, palette sous la simulation du sac, plus de « Arrhes », « BAT » ni « Prix à fixer ». Vitrine v17 : Dorothée, Julie, Alexandra et Carla ajoutés (photos du site choisies par Dee le 30/11/2026 à 17:06, livre de marque flouté sur les deux photos de Julie) ; `?modele=` ouvre ces 4 modèles. Bloc Squarespace aligné sur le bloc en ligne (transmet `modele` et `etoffe`).
- v17 (30/11/2026) : composeur = export Claude Design du 30/11/2026 (retour v11) : noms d'étoffes alignés sur la vitrine (19 sur 19 identiques).
- v16 (30/11/2026) : noms d'étoffes de la vitrine alignés sur le choix de Dee (13:02) : « velours uni, vert sauge », « tweed bouclette, crème et rose ». Les 9 autres noms de la vitrine sont gardés ; le composeur s'y aligne au prochain export.
- v15 (30/11/2026) : composeur = export Claude Design du 30/11/2026 (retour v10) : photo du tissu géométrique ocre embarquée à la place de l'aplat brun.
- v14 (30/11/2026) : composeur = export Claude Design du 30/11/2026 (retour v9) : plus aucune image chargée depuis un site tiers (seul React vient d'unpkg.com) ; Julie en tissage à volutes rouge, orange et crème (`volutes-rouge-orange-creme`) ; photos du Dorothée labyrinthe bleu allégées.
- v13 (30/11/2026) : composeur = export Claude Design du 30/11/2026 (retour v8) : bouton « Sur un vrai sac » seulement si une photo existe pour le modèle et l'étoffe choisis (Ursula pétales noir, Nathalie crosses vert et sable, Dorothée labyrinthe bleu).
- v12 (30/11/2026) : la hauteur envoyée au bloc Squarespace (`mfVitrineHauteur`) est celle du contenu, plus celle de la fenêtre : la v11 faisait grandir la page sans fin une fois intégrée.

- Arbitrage des images, étoffes, modèles : dans le fichier atelier local, puis « Enregistrer » et « décisions vitrine déposées » à Claude, projet Conso. Il renvoie un nouveau dossier à copier ici, puis *Commit* et *Push*.
- Composeur : remplacer `composeur/index.html` par l'export Claude Design, puis *Commit* et *Push*.
- Lien direct vers un modèle : `?modele=dorothee`, `julie`, `alexandra`, `carla`, `emma`, `ursula` ou `nathalie` ; sans paramètre, Emma.
