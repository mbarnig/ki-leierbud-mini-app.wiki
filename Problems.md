### Nom du projet
Le nom du projet est toujours indiqué par `visionaries-static` lors de la compilation. Il faut utiliser le nom du fichier de configuration JSON comme nom de projet.
```
> visionaries-static@0.1.0 build
```
### Noms des dossiers compilés
Les dossiers avec les ressources compilées sont appelés _out_ au départ, puis renommés en `dist`, mais cette étape est inutile dans le cas présent. On peut donc simplifier la ligne de code 
```
rm -rf dist out && next build && mv out dist
```
en 

```
rm -rf out && next build
``` 
### logo.svg
Le fichier vectoriel du logo se trouve dans le dossier /public/assets/. Le code pour le charger est intégré dans deux fichiers distincts :  
##### /pages/[lang]/[slug].js 
```js
  const logo = cfg.logo
    ? (cfg.logo.startsWith('/') ? withBase(cfg.logo) : cfg.logo)
    : withBase('/assets/logo.svg');
``` 
##### /components/Layout.jsx
```jsx
<header className="site-header">
        <div className="left">
          {/* Logo cliquable */}
          <a href={links?.about || '#'} onClick={onLogoClick} aria-label="About">
            <img src={withBase('/assets/logo.svg')} alt="KI-Léierbud" className="logo" />
          </a>
        </div>
```
J'ai demandé à ChatGPT-5 si je peux supprimer le chargement dans le fichier [slug].js. Voici le résumé de la réponse :  
Applique le patch : 
```
-  const logo = cfg.logo
-    ? (cfg.logo.startsWith('/') ? withBase(cfg.logo) : cfg.logo)
-    : withBase('/assets/logo.svg');
+  const toAbs = (p) => (p && !p.startsWith('/') ? `/${p}` : p);
+  const logo = withBase(cfg.logo ? toAbs(cfg.logo) : '/assets/logo.svg');

ou

const logo = withBase('/' + (cfg.logo ?? 'assets/logo.svg').replace(/^\/+/, ''));
```
La réponse à ma question pourquoi garder ce script dans [slug].js est la suivante : 

Il faut le garder si ton site utilise un logo personnalisable par page (ou par langue) :  
```
ajoute une configuration (cfg.logo) qui change selon la page ou la langue ([lang], [slug]).
Par exemple :
/en/12/ → logo anglais
/de/73/ → logo allemand
/fr/45/ → logo français
```
J'ai donc modifié le code dans [slug].js.

### favicon.ico
Le fichier favicon se trouve dans le dossier /public/assets/. Le code pour le charger est intégré dans deux fichiers distincts : 
##### /pages/[lang]/[slug].js 
```js
  const favicon = cfg.favicon
    ? (cfg.favicon.startsWith('/') ? withBase(cfg.favicon) : cfg.favicon)
    : withBase('/assets/favicon.ico');
```

### erreurs 404
En analysant les logs signalés par le serveur local Python, j'ai identifié les erreurs 404 suivants : 
* 
