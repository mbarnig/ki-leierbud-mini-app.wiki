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



