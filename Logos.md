### ChatGPT-5
Voici un mémo clair et pratique pour afficher ton SVG (le logo “QUBiT LëTZEBUERG”) à différentes tailles, en HTML et en Markdown.

## HTML
### 1) Avec <img> (le plus simple)
```html
<!-- Taille fixe en pixels -->
<img src="qubit-letzebuer g.svg" alt="QUBiT LëTZEBUERG" width="200" height="36">

<!-- Largeur seulement (la hauteur suit grâce au viewBox du SVG) -->
<img src="qubit-letzebuer g.svg" alt="QUBiT LëTZEBUERG" width="320">

<!-- Responsive : largeur 100% du conteneur, max 480px -->
<img src="qubit-letzebuer g.svg" alt="QUBiT LëTZEBUERG"
     style="width:100%; max-width:480px; height:auto;">
``` 
### 2) Avec <svg> inline (si tu colles directement le code SVG)
* Assure-toi que l’élément racine a un viewBox (c’est déjà le cas dans nos fichiers).
* Ne fixe ni width ni height dans le <svg> ou remplace-les par CSS.
```html
<style>
  .logo { width: 240px; height: auto; }
  .logo--sm { width: 160px; }
  .logo--lg { width: 420px; }
</style>

<!-- Colle ici ton <svg ...> ... </svg> et ajoute class="logo logo--lg" -->
<div class="brand">
  <!-- ton SVG complet -->
  <svg class="logo logo--lg" viewBox="0 0 660 120" ...> ... </svg>
</div>
``` 

### 3) Avec CSS utilitaire (plusieurs tailles prêtes)
```html
<style>
  .logo    { width: 240px; height: auto; }
  .logo-sm { width: 120px; height: auto; }
  .logo-md { width: 240px; height: auto; }
  .logo-lg { width: 420px; height: auto; }
</style>

<img src="qubit-letzebuer g.svg" alt="QUBiT LëTZEBUERG" class="logo-sm">
<img src="qubit-letzebuer g.svg" alt="QUBiT LëTZEBUERG" class="logo-md">
<img src="qubit-letzebuer g.svg" alt="QUBiT LëTZEBUERG" class="logo-lg">
``` 

### 4) Avec <object> (utile si tu veux garder l’SVG “vivant”)
```html 
<object data="qubit-letzebuer g.svg" type="image/svg+xml" width="320"></object>
``` 
Astuce : pour un rendu net sur tous écrans, garde uniquement width et laisse height:auto (ou rien) tant que ton SVG a un viewBox.

## En Markdown
Le Markdown “pur” ne gère pas la taille d’image. Voici 3 options :

### Option A — Utiliser du HTML dans le Markdown (le plus fiable)
```md
<img src="qubit-letzebuer g.svg" alt="QUBiT LëTZEBUERG" width="160">
<img src="qubit-letzebuer g.svg" alt="QUBiT LëTZEBUERG" width="240">
<img src="qubit-letzebuer g.svg" alt="QUBiT LëTZEBUERG" width="420">
```
### Option B — Certaines plateformes supportent les attributs (non standard)
(Par ex. certains générateurs Markdown/Docs)
```md 
![QUBiT LëTZEBUERG](qubit-letzebuer g.svg){ width=240 }
``` 
### Option C — Lien Markdown classique + CSS global (Docs statiques) 
Dans ta page, ajoute du CSS global, puis utilise le lien d’image normal :
```html 
<style>
  img.logo-sm { width:120px; height:auto; }
  img.logo-md { width:240px; height:auto; }
  img.logo-lg { width:420px; height:auto; }
</style>
``` 
--
```md
![QUBiT LëTZEBUERG](qubit-letzebuer g.svg){ .logo-sm }
![QUBiT LëTZEBUERG](qubit-letzebuer g.svg){ .logo-md }
![QUBiT LëTZEBUERG](qubit-letzebuer g.svg){ .logo-lg }
```
(La syntaxe de classes { .classe } dépend du moteur Markdown — fonctionne avec Pandoc, Quarto, Hugo (Goldmark+extensions), etc.)

### Tailles conseillées (repères rapides)
* Favicon / badge mini : 24–32 px de haut (export PNG recommandé).
* Header site : 36–64 px de haut (SVG idéal).
* Section héro / affiche : 120–240 px de haut (SVG idéal, responsive).
### Export PNG (si besoin) 
Même si l’SVG est vectoriel (donc idéal), tu peux proposer des PNG pour compatibilité :
* 512×93 px, 256×47 px, 128×23 px (ratio basé sur 660×120, ajuste si tu modifies).
* En HTML/Markdown, c’est pareil, remplace juste la source :

***

Moi : J'ai joint le fichier globals.css. Prière de modifier le style du logo pour avoir la même hauteur dans le header que les boutons search etc et le même comportement lors de la réduction de la largeur de la fenêtre dans le navigateur.

ChatGPT-5 : Super — j’ai adapté le style pour que le logo ait exactement la même hauteur que les contrôles du header (Search, Lang, flèches, etc.) et qu’il réagisse comme eux quand la fenêtre se rétrécit.
Dans ta feuille globals.css, les contrôles utilisent --control-h pour la hauteur ; on va faire pareil pour le logo.

### 🎯 Ce qu’on change
* Le logo prend la hauteur var(--control-h) (la même que .btn, .lang, .nav, etc.). 
* Le logo garde son ratio (width auto).
* Comportement 100% responsive car --control-h dépend déjà de --header-h (donc des media queries existantes).

### ✅ Patch CSS (remplacer le bloc .logo actuel)
```css
/* Logo aligné sur la hauteur des contrôles du header */
.logo{
  height: var(--control-h);     /* même hauteur que .btn / .lang / .nav */
  width: auto;                  /* garder le ratio */
  max-height: none;             /* inutile si height est fixée */
  object-fit: contain;
  display: block;
}

/* Si le logo est un <img> */
.logo img{ height: var(--control-h); width: auto; display:block; }

/* Si le logo est un SVG inline (<svg> dans le DOM) */
.logo svg{ height: var(--control-h); width: auto; display:block; }
```
Remplace le blog existant : 
```css
.logo{
  width: clamp(96px, 25vw, 240px);
  height: auto;
  max-height: calc(var(--header-h) - 12px);
  object-fit: contain;
  display: block;
}
``` 
…par le nouveau bloc ci-dessus. (On n’utilise plus une largeur “clamp” mais une hauteur pilotée par --control-h.)