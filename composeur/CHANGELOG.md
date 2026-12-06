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
