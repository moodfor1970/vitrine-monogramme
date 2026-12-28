# Composeur des initiales · v15 · récapitulatif PDF

*04/12/2026. Source : `Composeur Vitrine.dc.html`, `Monogramme.dc.html`, nouveau `data/glyphes-points.js`. Export : `Composeur Vitrine export.dc.html` → `composeur/index.html` (6 519 482 octets, aucun hôte extérieur chargé).*

## Contraintes : ce qui n'a pas pu être fait tel que demandé

1. **Contrôle b (impression depuis Chrome sur ordinateur, iframe dans iframe) : non réalisé.** Je n'ai pas accès à Chrome sur ordinateur ni à sa boîte d'impression, et je ne peux pas produire de PDF. Obtenu à la place, pour les trois cas : le récapitulatif mis dans son état d'impression (`window.print` intercepté), relevés faits dans la page (nombre de pages A4, SVG, chaînes, lien, prix), et couleurs mesurées au pixel sur une capture d'écran du récapitulatif. **À faire par Dee** : imprimer les trois cas depuis www.moodfor.fr/initiales après la mise en ligne.
2. **« Aucune date, adresse ni numéro de page de Chrome » : non vérifiable ici.** La marge de page est à 0 pendant l'impression du récapitulatif ; Chrome n'a alors plus de place pour ses en-têtes et pieds de page. À confirmer sur la première impression réelle.
3. **« Ce que le lien rouvre sur moodfor.fr/initiales » : non vérifiable ici.** Aujourd'hui, la vitrine et le bloc Squarespace ne relaient que `modele` et `etoffe`. Vérifié à la place : le composeur ouvert avec les paramètres du lien (plus `integre=1`, ajouté par la vitrine) retrouve les mêmes lettres, style, casse, composition, disposition et fils.

## Ce qui change

1. **Couleur des fils dans le PDF.** Dans les deux visuels du récapitulatif, il n'y a plus ni `<pattern>`, ni `<mask>`, ni opacité partielle sur les lettres et les barres : ce sont des aplats à l'hex exact du fil. Le détourage des barres autour des lettres est fait par la géométrie : la lettre est redessinée avec un contour de la couleur de fond de l'étoffe (`c1`), et ce contour est limité à la barre par un `clipPath` (rectangle de la barre et lettres du dessous). À l'écran, l'aperçu garde son satin.
   - Conséquence visible : dans le PDF, l'espace entre la lettre et la barre est de la couleur de fond de l'étoffe, et non plus la photo de l'étoffe. Pour le classique à trois bandes, l'ombre portée découpée dans les bandes est rendue de la même façon.
   - Non modifié : l'anse du visuel « Sur le sac » garde son motif d'étoffe (un `<pattern>` d'image). Il ne touche ni les lettres ni les barres.
2. **@page.** Pendant l'impression du récapitulatif seulement, une règle `@page{size:A4;margin:0}` est ajoutée en fin de document, puis retirée après l'impression. Chaque page fait 210 × 296 mm, avec des marges intérieures de 12 mm en haut et sur les côtés et de 14 mm en bas. La zone utile est celle d'avant, à 1 mm près. L'impression de la planche « Simulation » garde sa marge de 10 mm.
3. **En-tête** : « moodfor… » en bas de casse, sans `text-transform`.
4. **Lien** : `https://www.moodfor.fr/initiales?modele=…&etoffe=…&initiales=…&police=…&casse=…&compo=…[&dispo=…]&fils=…`, sans `integre`, cliquable dans le PDF. Il est précédé du libellé « Pour retrouver ce monogramme sur moodfor.fr : ». C'est la même adresse dans l'e-mail (ligne « Rouvrir »). Le composeur lit toujours `police` comme `style`.
5. **Prix en euros ronds**, dans le récapitulatif, le bloc Règlement, « Votre sélection » et l'e-mail :
   - prix du sac : « 75 € » ;
   - broderie : « environ 26 € » ;
   - total : « environ 101 € » = sac + broderie arrondie ;
   - acompte : « 51 € », soit la moitié du total arrondi, arrondie à l'euro le plus proche (0,50 € au-dessus).

   Le calcul interne garde ses centimes. **Au-delà de la demande** : les vignettes de composition affichent aussi « broderie estimée : environ 89 € » (décision D7). C'est à retirer si Dee ne le veut pas.
6. **Page 2 « Votre demande »** : elle n'est imprimée que si l'un de ces champs est rempli : nom, e-mail, téléphone, ou adresse de livraison (rue, code postal ou ville). Le pays, prérempli « France », ne compte pas.
7. **Mentions d'atelier** : « Dessin à numériser » et « Dessin DST-… » sont retirées du pied des deux pages. La ligne « Points » reste.
8. **Taille** : « 119 × 77 mm », sans P ni M. L'e-mail envoyé à l'atelier garde « Taille : P, 119 x 77 mm » et la ligne « Dessin », qui sont des informations d'atelier.
9. **Points de broderie : oui, l'ancien nombre pouvait changer d'un navigateur à l'autre.**
   - Pourquoi : il était obtenu en dessinant les lettres avec le moteur de texte du navigateur (canvas `fillText` et `strokeText`, pixels opaques à plus de 50 %). La mise en place utilisait aussi `measureText`. Le lissage et le moteur de police diffèrent selon le système (CoreText sur Mac, FreeType sur Linux sans fenêtre), et l'arrondi à la centaine amplifie l'écart : 6 449 donne 6 400, 6 451 donne 6 500.
   - Maintenant : le nombre est calculé sur les contours des lettres, extraits des fichiers de police et rangés dans `data/glyphes-points.js` :
     - Pam : `Braggadocio.ttf` ;
     - 70's : `MotterOmbra.ttf` ;
     - Intemporel : Bodoni Moda variable de google/fonts, instance graisse 800, taille optique 96.

     Les courbes sont découpées en 8 segments fixes, et chaque pixel (3 par mm) est compté s'il est à l'intérieur. Le détourage est calculé par distance exacte au contour. Tout est de l'arithmétique : le résultat ne dépend plus du rendu. Les facteurs (2,34, 2,04, 2,03) et l'arrondi à la centaine sont inchangés. Le nombre réel du dessin, une fois numérisé (fichier DST), est toujours prioritaire.
   - Validation dans ce Chrome :
     - largeurs et contours de lettres identiques à `measureText`, à 0,01 px près sur 36 lettres ;
     - surface de 0,04 % à 0,85 % inférieure à l'ancien comptage, sur 6 compositions ;
     - « dc », Intemporel, sans bande, P : **6 500**. C'était 6 500 ici et sur le site, et 6 400 dans le Chrome sans fenêtre ;
     - « DC », Pam, sur une barre, P : 14 400, contre 14 600 avant ;
     - « MW », 70's, sur une barre, P : 12 700, contre 12 800 avant.
   - Limite : pour Bodoni, l'ancien calcul suivait la taille optique du navigateur (de 60 à 96 selon la taille des lettres) ; le nouveau prend 96. L'aperçu à l'écran n'est pas touché, il garde `measureText`.

## Contrôles (c, d)

Relevés dans la page, état d'impression du récapitulatif, `composeur/index.html` et `Composeur Vitrine export.dc.html`. Les couleurs sont la teinte dominante des pixels du visuel, relevée sur une capture PNG à l'écran : ce n'est pas un relevé sur le PDF.

**Cas 1** : « dc », Ursula, tissu géométrique ocre et brun, Intemporel, minuscules, sans bande, fil 1800 noir, coordonnées vides.
- Pages : 1.
- Pattern et mask : 0 dans les deux visuels. Opacité partielle : 0.
- Lettres : `#2f3035` attendu, 47,48,53 mesuré. Écart : 0.
- Barre : aucune (sans bande).
- Lien : `https://www.moodfor.fr/initiales?modele=ursula&etoffe=geometrique-ocre&initiales=dc&police=BOD&casse=min&compo=SB&fils=L1800`
- Prix (bloc Règlement de la page, pas de page 2) : 75 € · environ 26 € · environ 101 € · 51 €.
- Points : environ 6 500. Taille : 119 × 77 mm.

**Cas 2** : « MW », Emma, velours chenille à pétales caramel, Pam, majuscules, classique à trois bandes, lettres 1910 rose fluo, barres 1966 indigo foncé, coordonnées remplies.
- Pages : 2.
- Pattern et mask : 0. Opacité partielle : 0.
- Lettres : `#e14a69` attendu, 225,74,105 mesuré. Écart : 0.
- Barres : `#2a3353` attendu, 42,51,83 mesuré. Écart : 0.
- Lien : `https://www.moodfor.fr/initiales?modele=emma&etoffe=velours-petales-caramel&initiales=mw&police=BRA&casse=maj&compo=9a&fils=L1910-B1966-C1966`
- Prix (page 2 du PDF et page) : 175 € · environ 88 € · environ 263 € · 132 €.
- Points : environ 36 300. Taille : 170 × 150 mm.

**Cas 3** : « amb », Dorothée, velours labyrinthe olive, 70's, minuscules, sur une barre, initiale centrale agrandie, fils par défaut, coordonnées remplies.
- Pages : 2.
- Pattern et mask : 0. Opacité partielle : 0.
- Lettres : `#ae1b35` attendu, 174,27,53 mesuré. Écart : 0.
- Barre : `#2f3035` attendu, 47,47,52 mesuré. Écart : 1.
- Lien : `https://www.moodfor.fr/initiales?modele=dorothee&etoffe=labyrinthe-olive&initiales=amb&police=OMB&casse=min&compo=10b&dispo=centre&fils=L1839-B1800`
- Prix : 125 € · environ 50 € · environ 175 € · 88 €.
- Points : environ 17 100. Taille : 170 × 82 mm.

**d.** Aucune des chaînes « github », « integre », « numériser », « MOODFOR », « ,00 € » n'apparaît dans le texte du récapitulatif, pour les trois cas.

## Diff (source)

`Composeur Vitrine.dc.html`, gabarit :
```diff
+<script src="data/glyphes-points.js"></script>
-<div style="width:190mm;height:272mm;margin:0 auto;box-sizing:border-box;padding:2mm 2mm 0;…">            (pages 1 et 2)
+<div style="width:210mm;height:296mm;margin:0 auto;box-sizing:border-box;padding:12mm 12mm 14mm;…">
-<span style="…;letter-spacing:0.3em;text-transform:uppercase">moodfor</span>                              (×2)
+<span style="…;letter-spacing:0.3em">moodfor…</span>
-<span>Pour rouvrir ce monogramme dans le composeur :</span>
-<span style="color:#191512;overflow-wrap:anywhere">{{ recapUrl }}</span>
+<span>Pour retrouver ce monogramme sur moodfor.fr :</span>
+<a href="{{ recapUrl }}" target="_blank" style="color:#191512;overflow-wrap:anywhere">{{ recapUrl }}</a>
-<span>moodfor · brodé à Cassis · contact@moodfor.fr</span><span>{{ recapDst }}</span>                    (×2)
+<span>moodfor · brodé à Cassis · contact@moodfor.fr</span>
+<sc-if value="{{ recapPage2 }}" hint-placeholder-val="{{ false }}">  … page 2 …  </sc-if>
```
`Composeur Vitrine.dc.html`, logique :
```diff
 printRecap(nom)
+  const pg = document.createElement('style'); pg.textContent = '@media print{@page{size:A4;margin:0}}';
+  (document.body || document.head).appendChild(pg);   // avant window.print() ; pg.remove() à afterprint
 componentDidMount / poll
+  if (window.MF_GLYPHES && !this.glyphSeen) { this.glyphSeen = true; this.ptsCache = {}; changed = true; }
+ mesure(font)                       // métriques à 100 px depuis data/glyphes-points.js
-geom(ini, font, style, mm, dispo)      → +geom(…, meas)      ms = ch.map(c => (meas && meas(c)) || ctx.measureText(c))
-plan9a(iniX, font, mm, dispo)          → +plan9a(…, meas)    idem
 estimatePts
+  if (window.MF_GLYPHES) { const vv = this.ptsVect(…); if (vv != null) return (this.ptsCache[key] = vv); }
+ ptsVect(), glyphPolys(), ptsFill(), ptsBand()    // comptage sur contours, sans rendu
-const eur2 = n => n.toLocaleString('fr-FR', { minimumFractionDigits: 2, … }) + ' €';
+const rond = n => Math.floor(n + 0.5 + 1e-9);
-'broderie estimée : ' + eur2(brodDe(pt.n, st))
+'broderie estimée : environ ' + eur(rond(brodDe(pt.n, st)))
-total = …, acompte = Math.round(total * 50 + 1e-6) / 100
+brodR = rond(brodEst), totalR = prixSac ? rond(prixSac) + brodR : 0, acompteR = rond(totalR / 2)
-['Prix du sac', eur2(prixSac)] ['Broderie, prix estimé', eur2(brodEst)] ['Total estimé', eur2(total)] [acompte, eur2(acompte)]
+['Prix du sac', eur(rond(prixSac))] ['Broderie, prix estimé', 'environ ' + eur(brodR)] ['Total estimé', 'environ ' + eur(totalR)] [acompte, eur(acompteR)]
-qs = { integre: '1', modele } … qs.set('style', s.font) … recapUrl = location.href.split(/[?#]/)[0] + '?' + qs
+qs = { modele } … qs.set('police', s.font) … recapUrl = 'https://www.moodfor.fr/initiales?' + qs
-{ k: 'Taille', v: `${taille} · ${dims}` }
+{ k: 'Taille', v: dims }
-recapDst: …, recapMaqArt: artFor('rmaq', …, true, true), recapPtArt: artFor('rpt', …, true, true)
+recapPage2: !!(nom || email || tel || rue || cp || ville),
+recapMaqArt: Object.assign(artFor('rmaq', …, false, true), { flat: true, ground: tissu.c1 }), recapPtArt: idem ('rpt')
```
`Monogramme.dc.html` :
```diff
+if (a.flat) {   // impression : aplats, pas de pattern, pas de mask, pas d'opacité
+  plan (fiche, 9a) : bandes en aplat ; ombre découpante redessinée en couleur de fond, limitée aux bandes par clipPath ; lettres en aplat
+  police (10b, SB) : barre en aplat ; contour des lettres du dessous en couleur de fond, limité à la barre ;
+                     lettres du dessous ; contour de la lettre du dessus, limité à la barre et aux lettres du dessous ; lettre du dessus
+}
```
Nouveau fichier `data/glyphes-points.js` (60 Ko) : contours a–z, A–Z des trois styles.

## v22 — 05/12/2026 (Site & App, à la demande de Dee)
- « Envoyer ma demande » envoie la demande au script Google « recevoir_commandes-initiales » (ligne dans le classeur « moodfor — Commandes Initiales » + mail à commande@moodfor.fr) ; message de confirmation sous le bouton.
- En cas d'échec : message de secours ; un second clic ouvre la messagerie vers commande@moodfor.fr.
- Lien mailto de secours : contact@ → commande@.
- Extrait : envoyer_demandes-initiales_v01.html (3211 o, md5 3614b09942e53f76172ddb04ebc5cd95), inséré avant </body>.

# Composeur des initiales · v16 · pré-commande relue puis envoyée, PDF joint

*06/12/2026. Source : `Composeur Vitrine.dc.html`, nouveau `data/pdf-recap.js` (fabrique du PDF). Export : `Composeur Vitrine export.dc.html` → `composeur/index.html` (6 546 454 octets, soit 26 972 de plus que la v15 ; hôtes appelés : www.moodfor.fr pour les liens, script.google.com pour l'envoi). L'export remplace `composeur/index.html` en entier : l'extrait v22 n'y est plus.*

## Ce que je n'ai pas pu vérifier

1. **Safari sur Mac et sur iPhone : non testé.** Tout a été vérifié dans le Chrome de Claude Design. La fabrique n'utilise que des fonctions présentes dans Safari 14.1 et suivants (canvas 2D, Path2D, toBlob en JPEG, Blob.arrayBuffer, FileReader). **À faire par Dee** : les trois cas du § Contrôles sur iPhone.
2. **Le script Google v05 : jamais appelé.** Les deux temps ont été simulés en remplaçant `fetch` dans la page. Les charges relevées sont plus bas. À confirmer au premier envoi réel : la forme des réponses (`ok`, `ref`, `numero`, `jeton`, `texte` au temps 1 ; `ok`, `pdf` au temps 2). Le composeur lit le n° dans `ref` (motif CMD-nnn), à défaut dans `numero`.
3. **Le PDF dans un lecteur (Aperçu, Acrobat, Gmail) : non ouvert.** Contrôlé à la place : structure relue octet par octet (en-tête %PDF-1.4, 10 objets, table xref juste), format, nombre de pages, annotation de lien et son adresse. Pages relues en image.
4. **Téléchargement dans l'iframe de www.moodfor.fr/initiales et sur iPhone : non vérifiable ici.** Il passe par un lien `download` sur un Blob. Si l'iframe est en « sandbox » sans `allow-downloads`, le bouton ne fait rien.
5. **Le message rouge de la v22 : je n'ai pas son texte.** J'ai écrit : « Votre pré-commande n'a pas pu partir. Cliquez de nouveau : votre messagerie s'ouvrira avec le même texte, adressé à commande@moodfor.fr. » (f-edito)

## Ce qui change

1. **Parcours.** « Envoyer ma demande » (lien mailto) devient le bouton « Relire ma pré-commande », avec les mêmes conditions d'activation. Il ouvre l'écran « Relire ma pré-commande » : texte exact du mail en police fixe (« Référence : attribuée à l'envoi »), aperçu des pages du PDF, boutons « Modifier » et « Confirmer l'envoi ». L'aperçu, ce sont les images mêmes du fichier joint. « Confirmer l'envoi » reste inactif pendant la préparation de l'aperçu (3 à 7 s ici), puis pendant l'envoi.
   - **Au-delà de la demande** : une phrase sous le titre de l'écran (« Voici l'e-mail et le récapitulatif PDF qui partiront à l'atelier, avec une copie pour vous. Pour changer quoi que ce soit, cliquez sur « Modifier » : votre composition et vos coordonnées sont conservées. ») ; après un échec du temps 1, le bouton s'appelle « Envoyer par ma messagerie ». Les deux sont f-edito.
2. **PDF fabriqué par le composeur**, sans boîte d'impression : `data/pdf-recap.js`, 24 Ko, aucune bibliothèque ni CDN.
   - Les pages du récapitulatif sont rendues hors de l'écran, puis redessinées sur un canvas à 2,5 fois (1 984 × 2 806 px, environ 240 dpi) : textes, fonds, photos d'étoffe, cotes, monogramme. Chaque page est un JPEG (qualité 0,9) dans un PDF 1.4 au format A4 (595,28 × 841,89 pt, soit 210 × 297 mm).
   - Les lettres du monogramme sont tracées depuis les contours de `data/glyphes-points.js` : le rendu ne dépend pas du chargement des polices, ce qui le rend identique d'un navigateur à l'autre. Les couleurs des fils restent des aplats à l'hex exact (acquis v15).
   - Le lien « Pour retrouver ce monogramme sur moodfor.fr » porte une annotation de lien cliquable. Le texte n'est pas sélectionnable (rendu en image).
   - « Télécharger mon récapitulatif (PDF) » utilise la même fabrique, avant et après l'envoi. Après l'envoi, il donne le fichier joint au mail, à l'octet près.
   - Nom : `Pre-commande_CMD-004_DC_Ursula_20261206-0818.pdf` ; avant l'envoi : `Recapitulatif-provisoire_DC_Ursula_AAAAMMJJ-HHMM.pdf`.
   - La page HTML garde 296 mm de haut : le PDF a 1 mm blanc de plus en bas.
   - La planche « Simulation » garde `window.print()`.
3. **Envoi en deux temps** vers l'URL inchangée, `POST`, `Content-Type: text/plain;charset=utf-8`, délais 20 s et 60 s. La clé est tirée à chaque clic (`crypto.randomUUID`). Entre les deux temps, la référence est écrite dans le récapitulatif, puis le PDF est fabriqué. Au-delà de 10 Mo, le PDF n'est pas envoyé.
4. **Tarif estimé (D3, D6).** « Règlement » devient « Tarif estimé » à l'écran, en page 2, dans le mail et dans le panneau.
   - Nouvelle ligne « Livraison estimée » : « 8 € (point relais) », « 9,60 € (à domicile) », ou « 8 € en point relais, 9,60 € à domicile » sans choix.
   - Total estimé = sac + broderie arrondie + livraison. Acompte à la confirmation = acompte v15 + livraison. Sans choix de livraison : « environ 121 €, plus la livraison » et « 61 €, plus la livraison ».
   - Le libellé « À la commande : acompte de 50 % » devient « Acompte à la confirmation » partout, comme dans le mail.
   - Réglages : `livraisonPointRelais` 8 et `livraisonDomicile` 9,60, dans la section « Tarif estimé » avec `fraisRefusPrixDefinitif`.
5. **Prochaines étapes (D4)** : à l'écran sous le tarif (à la place du paragraphe « À réception de votre commande… » ; le lien vers les CGV reste), en page 2 et dans le mail.
6. **« À domicile, avec suivi »** remplace « Colissimo suivi, à domicile » dans le formulaire, le mail et le PDF.
7. **Page 2** : « Votre pré-commande », « Tarif estimé », « Prochaines étapes » (10,5 pt), « Référence : … ». Tout tient sur la page sans resserrer.
8. **Pieds de page** : « moodfor… · brodé à Cassis · commande@moodfor.fr » à gauche ; à droite, la référence, ou « Récapitulatif provisoire, non envoyé ». **Au-delà du § 6** : le pied de la page 1 suit la page 2.
9. **Mail (D5)** : plus d'objet ni de référence `moodfor-commande-…` côté composeur ; « Demande du … » retiré ; « Rouvrir » devient « Revoir ce monogramme » ; la ligne « Dessin » part dans `noteAtelier`.
10. Mention sous les boutons : « Après l'envoi de votre pré-commande, l'atelier vous adresse le lien de paiement de l'acompte et de la livraison. »

## Contrôles

### 1. Trois cas (Chrome, données de test)

**(a)** DC, Ursula, velours labyrinthe bleu, 70's, majuscules, sur une barre, fils 1765 et 1726, point relais, coordonnées remplies.
- PDF : 210 × 297 mm, 2 pages, lien cliquable : oui (1 annotation), 938 885 octets avant l'envoi, 954 752 octets avec la référence.
- Montants : 75 € · environ 46 € · 8 € (point relais) · environ 129 € · 69 € (61 € + 8 €). Points : 15 394 (dessin DST-MOO-0016-119).
- Texte du mail (temps 1) :

```
Bonjour,

CLIENT
Nom : Dorothée Cassis
E-mail : dee@example.fr
Téléphone : 06 12 34 56 78
Livraison : En point relais
Adresse : 3 rue du Port, 13260 Cassis, France
Facturation : identique à la livraison
Date souhaitée : 29/12/2026 (indicative)
Remarques : aucune

PIÈCE
Modèle : Ursula, 31 x 17 x 18 cm
Étoffe : Velours à motif labyrinthe des années 70, bleu
Initiales : DC, majuscules
Style : 70’s
Composition : sur une barre, deux lettres
Taille : P, 119,2 x 99,4 mm
Fils : lettres 1765 orange franc, barre 1726 beige fauve
Points : 15 394 points de broderie
Revoir ce monogramme : https://www.moodfor.fr/initiales?modele=ursula&etoffe=labyrinthe-bleu&initiales=dc&police=OMB&casse=maj&compo=10b&fils=L1765-B1726

TARIF ESTIMÉ
Prix du sac : 75 €
Broderie estimée : environ 46 €
Livraison estimée : 8 € (point relais)
Total estimé : environ 129 €
Acompte à la confirmation : 69 € (50 % du sac et de la broderie, 61 €, plus la livraison, 8 €)

PROCHAINES ÉTAPES
1. Votre pré-commande est enregistrée sous la référence ci-dessous. Vous en recevez la copie par e-mail, avec votre récapitulatif PDF.
2. L’atelier vérifie l’étoffe et vous envoie le lien de paiement de l’acompte et de la livraison. En point relais, vous choisissez votre point à ce moment-là.
3. Sous 48 heures, hors week-end, après l’acompte, nous vous envoyons le dessin de vos initiales et le prix exact de la broderie.
4. Prix accepté : vous réglez le solde, et votre sac est coupé, cousu et brodé à l’atelier, à Cassis. Prix refusé : votre acompte vous est remboursé, déduction faite de 15 € de frais (numérisation du dessin et frais de paiement en ligne), ainsi que la livraison.
5. Expédition : nous vous prévenons au départ du colis, avec son suivi.

CGV acceptées le 06/12/2026
Référence : «REFERENCE»
```

**(b)** MW, Emma, velours chenille à pétales caramel, Pam, majuscules, classique à trois bandes, fils par défaut, à domicile, coordonnées remplies.
- PDF : 210 × 297 mm, 2 pages, lien cliquable : oui, 900 260 octets (avant l'envoi).
- Montants : 175 € · environ 91 € · 9,60 € (à domicile) · environ 275,60 € · 142,60 € (133 € + 9,60 €). Points : environ 36 300.
- Texte du mail, blocs qui changent par rapport à (a) :

```
Livraison : À domicile, avec suivi
Adresse : 12 avenue des Pins, 69003 Lyon, France
Date souhaitée : non précisée

PIÈCE
Modèle : Emma, 36 x 47 x 24 cm
Étoffe : Velours chenille à pétales, caramel
Initiales : MW, majuscules
Style : Pam
Composition : classique à trois bandes, deux lettres
Taille : M, 170 x 150 mm
Fils : lettres 1695 turquoise, barre (bandes extérieures) 1842 bleu sport, barre 2 (bande centrale) 1966 indigo foncé
Points : environ 36 300 points de broderie
Revoir ce monogramme : https://www.moodfor.fr/initiales?modele=emma&etoffe=velours-petales-caramel&initiales=mw&police=BRA&casse=maj&compo=9a&fils=L1695-B1842-C1966

TARIF ESTIMÉ
Prix du sac : 175 €
Broderie estimée : environ 91 €
Livraison estimée : 9,60 € (à domicile)
Total estimé : environ 275,60 €
Acompte à la confirmation : 142,60 € (50 % du sac et de la broderie, 133 €, plus la livraison, 9,60 €)
```

**(c)** amb, Dorothée, velours labyrinthe olive, Intemporel, minuscules, sans bande, initiale centrale agrandie, aucune coordonnée, téléchargement seul.
- PDF : 210 × 297 mm, 1 page, lien cliquable : oui, 409 144 octets, fabriqué en 3,2 s. Nom : `Recapitulatif-provisoire_amb_Dorothee_20261206-0933.pdf`. Pas de mail.

### 2. Charges et échecs (fetch simulé)

- Temps 1, cas (a) : clés `etape, version, cle, initiales, modele, texte, noteAtelier, page` ; 2 324 caractères ; `version` 5, `initiales` « DC », `modele` « Ursula », `noteAtelier` « Dessin : numérisé, DST-MOO-0016-119 », texte terminé par « Référence : «REFERENCE» ».
- Temps 2 : clés `etape, jeton, pdf` ; 1 273 048 caractères, dont 1 273 004 de PDF en base64.
- Succès : « Votre pré-commande **CMD-004** est bien arrivée à l'atelier. Vous en recevez la copie par e-mail, avec votre récapitulatif PDF. Pensez à regarder vos courriers indésirables. » Le mail affiché à l'écran devient le `texte` renvoyé, l'aperçu passe aux pages avec la référence.
- Échec du temps 1 : message en rouge, un seul appel. Second clic : `mailto:commande@moodfor.fr` (cible `_top`), objet « Pré-commande DC · Ursula · 06/12/2026 09:31 (numéro à attribuer) », texte terminé par « Référence : à attribuer par l'atelier ».
- PDF non fabriqué : appels « enregistrer, envoyer » sans `pdf` ; « … Vous en recevez la copie par e-mail. Téléchargez votre récapitulatif ci-dessous. »
- Temps 2 refusé avec PDF : appels « enregistrer, envoyer + pdf, envoyer » ; le nouvel essai sans PDF réussit : même message que ci-dessus.
- Temps 2 en échec deux fois : « Votre pré-commande CMD-004 est enregistrée à l'atelier. L'e-mail de copie n'a pas pu partir : téléchargez votre récapitulatif ci-dessous. »
- Dans les trois derniers cas, « Télécharger mon récapitulatif (PDF) » est proposé.

### 3. « Modifier »

Après « Modifier », le composeur réapparaît avec nom, e-mail, téléphone, adresse, mode de livraison et case CGV inchangés.

### 4. Export

- `data-mf-envoi` : 0. `contact@moodfor.fr` : 0 (y compris `mailto:`). « Envoyer ma demande », « Règlement », « RÈGLEMENT », « moodfor-commande », « Rouvrir », « Colissimo » : 0.
- `window.print()` : 1, celui de la planche « Simulation ».

## Flags

- **f-verif** : compteur CMD du script v05 à initialiser au prochain n° libre avant la mise en ligne.
- **f-edito** : phrase d'introduction de l'écran de relecture, message d'échec du temps 1, libellé « Envoyer par ma messagerie », en plus de ceux du brief.
- **f-info** : chaque ouverture de l'écran de relecture fabrique un aperçu (3 à 7 s dans Chrome sur ordinateur) ; sur un iPhone ancien, ce sera plus long.

## v23 — 06/12/2026 (Site & App, à la demande de Dee)
- Export Claude Design v16 posé tel quel : composeur/index.html, 6547096 o, md5 2922c8e65c961a9af754607fce97ca28 (le compte rendu ci-dessus annonçait 6 546 454 o : export refait à 20:05, écart de 642 o non expliqué, fonctions annoncées toutes présentes).
- Script Google en service : recevoir_commandes-initiales v05.2 (version 3 du déploiement, 06/12/2026 22:03, même URL), compteur PROCHAIN_CMD = 6.
- L’extrait v22 (data-mf-envoi) disparaît avec l’export complet.

## v24 — 07/12/2026 (Site & App, à la demande de Dee)
- Export Claude Design v17 posé tel quel : composeur/index.html, 6547490 o, md5 969ebb62ca8c5714670a4874d2d575a8 (remplace v16, 6547096 o, md5 2922c8e65c961a9af754607fce97ca28). Demande : Site-App/outputs/2026-12-06_livrable_demande-claude-design-composeur-v17.md.
- Écart relu contre la v16 (identifiants de ressources mis à part, bibliothèque React identique au md5 décompressé) : 6 changements, tous demandés : lien du PDF « Rouvrir mon monogramme » ; lecture style/police (styleDe, STYLE_URL) ; état publié avec « style » au lieu de « police » ; adresse de partage avec style=pam|70s|intemporel ; nom du PDF en initiales majuscules.
- Vitrine index.html : etatQP transmet « style » (et toujours « police ») au rechargement du composeur ; etatTxt nomme le style à partir de « style » ou de « police ». Sans ce changement, le style se perdait au changement d'étoffe.
- squarespace_bloc-code.html : « style » ajouté à la liste des paramètres transmis par www.moodfor.fr/initiales. Copie du bloc ; le bloc en ligne sur Squarespace est à modifier de la même façon AVANT ce push.
- Contrôles faits avant push : node --check sur les scripts de la vitrine et du bloc ; lecture style/police essayée sur 12 adresses (pam, 70s, 70’s, intemporel, BRA, police=BRA, police=omb…) : toutes conformes.

## v24.1 — 07/12/2026 09:46 (Site & App, correctif)
- f-bloquant constaté sur la page servie après le push v24 (6848f0a) : toute adresse portant `style=` faisait planter le composeur (« Cannot convert undefined or null to object », styleDe ← lireAdresse ← initialiseur INIT). Cause : le champ de classe `INIT = this.lireAdresse()` est initialisé avant `STYLE_URL`, que styleDe lisait. La vitrine v24 transmettant `style` au changement d'étoffe, le plantage touchait aussi ce cas.
- Correctif : dans styleDe, la table pam/70s/intemporel est écrite en clair au lieu de lire this.STYLE_URL (1 remplacement ancré). STYLE_URL reste utilisé ailleurs, après la construction.
- f-tech, à transmettre à Claude Design : le prochain export doit déclarer STYLE_URL avant INIT, ou garder ce correctif.

## v25 — 08/12/2026 (Site & App, à la demande de Dee)
- Export Claude Design v18.1 posé tel quel : composeur/index.html, 6549451 o, md5 26af4d31a7a828b8f98a8a4cfcadc825 (remplace v17 + correctif v24.1, 6547517 o, md5 3f51d8a5d8f306acf9a0416e26b22077). Demande : Site-App/outputs/2026-12-07_livrable_demande-claude-design-composeur-v18_v1-2.md ; retour : Site-App/outputs/2026-12-08_retour_claude-design_composeur-v18-1_v1.md.
- Écart relu contre la v24.1 servie : 51 lignes, toutes demandées (e-mail saisi deux fois, champ piège site_web, délai de 20 s, PDF ≤ 4 000 000 o, adresse sans virgule doublée, étape 4 « nous vous remboursons l’acompte, moins … », composition 9a nommée « 2 bandes » / « deux bandes », points affichés sur les vignettes). Bibliothèque React identique (md5 décompressé 7d4842a9…).
- STYLE_URL est déclaré avant INIT : la cause du plantage du 07/12 a disparu, le correctif v24.1 n'est plus nécessaire et n'est plus dans le code.
- Ligne du mail atelier : « Composition : deux bandes, deux lettres » (avant : « classique à trois bandes »). Le code compo=9a ne change pas. Script Google v06 inchangé : aucun script ni document ne lit la ligne « Composition ».
- f-info : un envoi moins de 20 s après l'ouverture de la page est ignoré mais affiche « bien arrivée » (voulu, section S de la demande).

## v26.2 — 10/12/2026 (Site & App, décisions de Dee du 10/12, 09:11 : V6 = a, V7 = b)
- Composeur v19.2 : composeur/index.html, 6549808 o, md5 10e81be01d8b31fd742f07e00b44b137 (sha256 d7756f18…). Remplace la v19.1 (v26.1, commit 3af2b5a, jamais poussée : 6549931 o, sha256 fe71b597…).
- Correctif de la v19.1 : son commentaire de recalage avait inséré deux retours à la ligne bruts dans la chaîne JSON du gabarit (__bundler/template). Le paquet ne se dépliait plus (« Bundle unpack error: Bad control character ») : la v26.1 poussée telle quelle aurait cassé le composeur. Les deux retours sont échappés ; les quatre blocs JSON du paquet se relisent.
- V7 = b : prix de la broderie estimée, 2,50 € les 1 000 points (2 € avant). Le prix par couleur de fil ne change pas.
- V6 = a : composition « deux bandes » (9a) à deux bandes extérieures d'une seule couleur ; la bande centrale n'est plus brodée, le tissu reste visible entre les bandes. Le choix « Barre 2 (bande centrale) » disparaît des fils, du récapitulatif et de l'adresse ; le prix compte deux couleurs au plus (lettres, bandes).
- Essai hors ligne (Chrome sans tête), DC, Intemporel, majuscules, deux bandes, Dorothée M : v19.1 corrigée 45 800 points, broderie environ 110 € ; v19.2 38 000 points, broderie environ 111 €. Aucune erreur de script.

## v26.3 — 10/12/2026 (Site & App, V10 = a, « prend la main » de Dee à 10:20)
- Composeur v19.3 : coefficient du 9a (deux bandes) porté de ×1,31 à ×1,84, calé sur le seul fichier DST réel d'un deux bandes à centre transparent (DC, M, 174 × 151,9 mm) : 53 506 points, contre 38 000 estimés par la v19.2 (−29 %). Le 10b et le SB ne changent pas.
- Effet (DC, Dorothée M, 2,50 € les 1 000 points) : Intemporel majuscules deux bandes, environ 38 000 → environ 53 400 points, broderie environ 111 € → environ 149 € ; Pam deux bandes, environ 35 900 → environ 50 400 points, environ 105 € → environ 142 €.
- f-verif : un seul fichier réel (3 couleurs, ombre ivoire comprise, quand le composeur en compte 2) ; à recaler au deuxième fichier 9a numérisé.
- Essai hors ligne (Chrome sans tête) : chargement sans erreur, valeurs ci-dessus lues sur la page.

## v26.4 — 19/12/2026 (Site & App, arbitrages de Dee du 19/12 à 19:48 : C1 a, C2 a, C3 a, C4 a, C5 b)
- Composeur v19.4 : deux chiffres (« 19 », « 70 », « 08 »), seuls, jamais mêlés à des lettres (C1 a). La saisie garde des chiffres si le premier caractère est un chiffre (deux au plus), des lettres sinon (trois au plus) ; l'adresse accepte `initiales=19`.
- Les trois styles (C2 a) et les trois compositions (C3 a). Pour deux chiffres, la casse ne s'applique pas : une seule rangée « chiffres » dans les compositions et la simulation ; « Casse » retirée du récapitulatif.
- Points (C4 a) : contours de 0 à 9 ajoutés à `MF_GLYPHES` (même extraction que a-z/A-Z, vérifiée : Pam 52/52, 70’s 52/52, Intemporel 46/52 identiques, 6 à 0,1 unité près), même facteur de taille et même coefficient de composition. Un chiffre Intemporel en une barre prend le coefficient des capitales (×1,53). f-verif : aucun DST de chiffres ; le premier fichier réel recale.
- Textes (C5 b) : « 01 · Vos initiales ou vos chiffres », « Saisissez vos initiales, ou deux chiffres », « ex. am ou 19 », aide « Deux ou trois lettres sans accent, ou deux chiffres : une année, une date, un numéro. », introduction « Deux ou trois initiales, ou deux chiffres, brodés à l’atelier… Choisissez les lettres ou les chiffres… » ; « Chiffres : 19 » dans la sélection, le récapitulatif PDF et le texte de la pré-commande ; zone de fil « Chiffres » ; « le dessin de vos chiffres » ; « seuls les chiffres… sont brodés ».
- Vitrine (`index.html`) : texte de la messagerie de secours « Chiffres : 19 », sans casse.
- Lettres inchangées : 126 estimations de points comparées v19.3 / v19.4 (3 styles × 3 compositions × 2 tailles × 7 initiales), 126 identiques.
- Ordre de mise en ligne : script Google `recevoir_commandes-initiales_v07.gs` déployé AVANT ce commit (la v06 refuse `initiales=19` : la pré-commande échouerait).
- Essai hors ligne (Chrome sans tête) : chargement sans erreur ; « 19 », 70’s, M, sans bande : environ 19 900 points, environ 62 € ; Pam deux bandes : environ 64 000 points, environ 176 €.

## v26.4.1 — 20/12/2026 (Site & App, Dee à 21:40 : « 1. b », saisie mêlée refusée avec message)
- Composeur v19.4.1 : une saisie qui contient un chiffre n'est acceptée que si elle compte un ou deux chiffres, sans lettre ni espace. Sinon elle est refusée (le champ garde sa valeur) et le message « Deux chiffres au plus, sans lettre ni espace. » s'affiche sous l'aide. « 2A », « A2 », « 123 », « 2 6 », « a1b » : refusés avec le message ; « 07 », « 19 », « FLB », « éa » (→ ea) : acceptés sans message. Le message disparaît à la saisie suivante acceptée.
- Remplace le filtre silencieux de la v19.4 (« 2A » → « 2 », « A2 » → « a », « 123 » → « 12 »), relevé par le contre-essai du 19/12 (`claude_RAPPORT_CONTRE-ESSAI-COMPOSEUR-CHIFFRES_2026-12-19.md`, option 3b).
- Rien d'autre ne change : points, prix, textes et vitrine identiques à la v19.4.
- Essai hors ligne (Chrome sans tête) : 10 saisies et une frappe « 1, 9, 0 » (le 0 est refusé avec le message), aucune erreur de script, capture vérifiée.

## v26.4.2 — 22/12/2026 (Site & App, Dee à 00:15 : « c »)
- Vitrine (`index.html`) : titre de la page Initiales « Votre sac, vos initiales » → « Votre sac, votre monogramme ». Le titre couvre les lettres et les chiffres, et reprend le mot du menu du site (« MONOGRAMME »). Rien d'autre ne change ; composeur inchangé (v19.4.1).

## v26.5 — 22/12/2026 (Site & App, Dee à 00:08 : « mets à jour le composeur broderie, avec le Mathilde dessiné au fil » ; déploiement : « 1 » à 00:19)
- Composeur v19.5 : modèle Mathilde, « Le sac porté croisé », L 35 × H 22 × P 2 cm, monogramme P (119 mm) sous la poche zippée. Dessin au trait à l'échelle des autres sacs ; maquette avec la sangle bleue et les zips verts du prototype.
- **Réservé** : visible seulement avec `?reserve=mathilde` dans l'adresse du composeur ; pré-commande refusée. Ouverture : retirer `reserve: true` du modèle et ajouter son prix à `PRIX_SAC`.
- Les 7 autres sacs, les points, les prix et les textes sont inchangés (comparés à la v19.4.1). Vitrine non modifiée par cette version.
- Construction : `Site-App/docs/construire_composeur-v19-5_v01.py`, depuis la v19.4.1 (md5 d709524cf552650063a30fe8a51ff771).

## v26.5.1 — 22/12/2026 (Site & App, Dee à 09:07 : « il faut retirer les 2 petits traits blancs en bas du d et en haut du c »)
- Composeur v19.5.1 : dans les 19 dessins numérisés (DST), le premier point après un déplacement de la machine n'est plus relié par un trait. Ces traits étaient un défaut d'affichage : fil coupé, ils ne sont pas brodés. Fichiers DST, points, prix et textes inchangés.
- Construction : `Site-App/docs/construire_composeur-v19-5-1_v01.py`, depuis la v19.5 (md5 b375cfd3a2f26e7dba297079996ddb9a).

## v26.6 — 26/12/2026 (Site & App, Dee à 07:36 : « les prix entre composeur et site doivent être identiques évidemment ! »)
- Composeur v19.6 : le prix du sac suit la fiche de moodfor.fr, par modèle et par étoffe (`PRIX_ETOFFE`) ; à défaut de fiche, prix du modèle (`PRIX_SAC`) : Dorothée 250, Julie 190, Alexandra 150, Carla 150, Emma 250, Ursula 150, Nathalie 300 €. Prix donnés par Dee le 26/12 à 08:00. Tout prix changé sur le site se change ici le même jour.
- Velours à motif labyrinthe, étoffe de série : « d’inspiration années 70 » au lieu de « des années 70 », dans le composeur et dans `vitrine.js`.
- Construction : `Site-App/docs/construire_composeur-v19-6_v02.py`, depuis la v19.5.1 (md5 bb556de08ae2f0bc742843bc119cbbff), prix dans `Site-App/outputs/2026-12-26_livrable_prix-composeur_v2.json`.

## v26.6.1 — 26/12/2026 (Site & App, réponse de Dee à 08:19)
- Composeur v19.6.1 : Alexandra et Carla à 190 € dans une étoffe sans fiche (150 € avant) ; Nathalie en jacquard à crosses à 300 €, comme sa fiche du site (250 € avant). Textes et autres prix inchangés.
- Construction : `Site-App/docs/construire_composeur-v19-6-1_v01.py`, depuis la v19.6 (md5 76b11071a584ae14c6f2cbe73cd4754f), prix dans `Site-App/outputs/2026-12-26_livrable_prix-composeur_v3.json`.


## v26.7 — 26/12/2026 (Site & App, réponse de Dee à 09:40, page « Grille de broderie et sac nu » v4)
- Composeur v19.7 : la broderie se lit dans une grille fixe, par taille, composition et casse (`GRILLE`), et ne dépend plus des points ni du fil. P : 30/35, 35/40, 45/50 €. M : 45/50, 60/70, 80/90 € (minuscules/majuscules ; sans bande, sur une barre, deux bandes). Deux chiffres au prix des majuscules. TP (trousse) : 20/25, 25/30, 30/35 €, hors composeur.
- Prix du sac = sac nu, sans broderie : Dorothée 200 (labyrinthe olive 160), Julie 180 en labyrinthe bleu, pétales caramel et géométrique ocre, Alexandra 180, Carla 160, Emma 200, Ursula 150, Nathalie 250 €. Julie, autres étoffes : 190 € gardés, prix à confirmer par Dee.
- Alexandra : monogramme M (170 mm) au lieu de P.
- Points du « deux bandes » : coefficient 1,19 au lieu de 1,84, calé sur 4 achats réels en taille P. Textes inchangés. `tarifMillePoints` et `FIL_TTC` n'ont plus d'effet.
- Construction : `Site-App/docs/construire_composeur-v19-7_v01.py`, depuis la v19.6.1 (md5 1660660d0d92344d74efa625573678e6), prix dans `Site-App/outputs/2026-12-26_livrable_prix-composeur_v4.json`.

## v26.8 — 26/12/2026 (Site & App, réponse de Dee à 09:57, page « Composeur, derniers points » v1 : « 2 : b, 3 : b, 4 : a » ; Julie à 180 € à 09:58)
- Composeur v19.8 : Julie nu à 180 € dans toutes les étoffes.
- Prix de la broderie ferme : « Tarif », « Broderie : 80 € », « Total : 280 € », sans « estimé » ni « environ ». Sous 48 heures, l'atelier envoie le dessin à valider ; le prix ne change pas. Dessin refusé : repris, puis acompte remboursé moins 15 €. Le nombre de points reste donné avec « environ » tant que le dessin n'est pas numérisé.
- Acompte et solde au centime près (92,50 € au lieu de 93 €), pour égaler la somme des deux produits d'acompte. Le montant du solde s'affiche.
- Texte de la pré-commande : lignes « Broderie : » et « Total : ». Script de réception en v09, déployé avant cette mise en ligne.
- Même règle dans les CGV (article 4) et sur les fiches « sac seul ». Les prix des fiches ne changent pas (« 2 : b »).
- Construction : `Site-App/docs/construire_composeur-v19-8_v01.py`, depuis la v19.7 (md5 fbfd5da823ed0d4aa198b006ebbf2836), prix dans `Site-App/outputs/2026-12-26_livrable_prix-composeur_v5.json`.

## v26.9 — 26/12/2026 (Site & App, Dee à 11:51 : « on voit les tissus disponibles et en suite en dessous on les revoit pour le choisir » ; mise en ligne : « oui » à 11:56)
- Vitrine (`index.html`) : les étoffes ne s'affichent plus qu'une fois, dans la grille du haut, titrée « Choisissez votre étoffe ». Une étoffe est toujours choisie : la première proposée pour le modèle (velours chenille à pétales, noir), sauf adresse `?etoffe=`. Le composeur la reçoit, masque son étape « 03 · Le modèle » et renumérote les fils et les coordonnées en 03 et 04.
- Conséquence : le tissage à volutes rouge, orange et crème, absent de `vitrine.js`, n'est plus proposé ; le jacquard à crosses, exclu pour l'Emma, ne peut plus être choisi par le composeur.
- Composeur inchangé (v19.8, md5 ce57559263f67a784bfe1fb6e6edd761) ; prix et points inchangés.
- Construction : `Site-App/docs/construire_vitrine-v26-9_v01.py`, depuis la vitrine v26.4.2 (md5 9019ee16c4756d3ef19565c113eec8c3).

## v26.10 — 27/12/2026 (Site & App, Dee le 26/12 à 12:06, planches « Composeur moodfor… · couleurs 2027 » : « A et C » ; mise en ligne : « oui » le 27/12 à 16:28)
- Composeur v19.9 : douze pastilles « Couleurs 2027 » au-dessus de la palette, qui prend le titre « Les 160 fils ». Fils 1892, 1675, 1767, 1643, 1704, 1769, 1670, 1621, 1678, 1910, 1921, 1899, déjà dans la palette. Une pastille s'applique aux lettres ou à la barre, selon la zone choisie.
- Prix, points, récapitulatif et texte de la pré-commande inchangés.
- Présentation C (page « Commencez par la couleur ») : bloc de code Squarespace, `Site-App/outputs/2026-12-26_livrable_code-bloc-couleurs-2027_v2.html`, 126 accords ; elle ouvre /initiales par les paramètres existants.
- Construction : `Site-App/docs/construire_composeur-v19-9_v01.py`, depuis la v19.8 (md5 ce57559263f67a784bfe1fb6e6edd761).

## v26.11 — 28/12/2026 (Atelier, Dee à 11:57 : « je veux rajouter au composeur la possibilité de mettre . / & » ; dates et mise en ligne : « 1.oui / 2. oui » à 12:17)
- Composeur v19.10 : un signe « . », « / » ou « & » entre deux initiales (a&m, a/m, a.m, f.l.b, fl&b) ou entre deux chiffres (1/9), et les dates jour/mois (19/07, 19.07). Un signe en tête, en double ou mêlé lettres et chiffres est refusé avec un message. Sans signe, toujours deux chiffres au plus.
- « & » à 75 % en minuscules, pleine hauteur en majuscules. Barre oblique dessinée à l'atelier pour 70’s (absente de la police) et Intemporel (filet de 4/2000, imbrodable), servie par deux petites polices limitées à U+002F.
- Sur une barre : la barre se centre sur le signe (ou sur l'initiale du milieu avec trois lettres). « Centrale agrandie » reste réservé à trois lettres sans signe.
- Prix : même grille, le signe n'ajoute rien. Récapitulatif, PDF et texte de la pré-commande : « Initiales : a&m », « deux lettres, signe « & » ».
- Sans signe, rien ne change : 324 estimations de points et 324 mises en page comparées v19.9 / v19.10, identiques.
- Vitrine (`index.html`) : messagerie de secours, « Chiffres : 1/9 ».
- Ordre de mise en ligne : script Google `recevoir_commandes-initiales_v10.gs` déployé AVANT ce commit (la v09 refuse « a&m » : la pré-commande échouerait).
- Construction : `Site-App/docs/construire_composeur-v19-10_v02.py`, depuis la v19.9 (md5 122c36c084f16cd504944461a578c079).

## v26.12 — 28/12/2026 (Site & App, Dee à 14:56 : « oui », numérotation CMD-2027-NNN)
- Composeur v19.11 : le numéro de commande lu dans la référence accepte « CMD-2027-010 » en plus de « CMD-007 », à l'écran de confirmation et dans le nom du PDF téléchargé. Avec la v19.10, la cliente aurait lu « CMD-2027 ».
- Rien d'autre ne change : deux expressions, 20 octets de plus.
- Ordre de mise en ligne : ce commit AVANT le script Google `recevoir_commandes-initiales_v11.gs`. Compatible avec la v10.
- Essai hors ligne : pré-commande complète (écran, PDF, deux mails, onglet) avec la v11 et avec la v10.
- Construction : `Site-App/docs/construire_composeur-v19-11_v01.py`, depuis la v19.10 (md5 9ec97b074f160a1a1fb62423321ae322).
