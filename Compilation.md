Pour compiler et exécuter l'application `ki-léierbud-mini-app` il faut procéder par étapes :   
1. installer le code dans un dossier local `qubit-mini-app` (par git clone ou par téléchargement archive zip à partir de Github).
2. ouvrir le terminal et passer dans le dossier `qubit-mini-app`.
3. installer les modules Node avec la commande `npm install`.

<img width="876" height="515" alt="npm-install-1" src="https://github.com/user-attachments/assets/681c8a7b-1b7f-493f-a88b-fa1167a85813" />

<img width="555" height="285" alt="npm-install-ios" src="https://github.com/user-attachments/assets/45c3ea94-b4f5-44bc-ac76-57b92cfee9c9" />

4. vérifier que le dossier "node-modules" et le fichier "package-lock.json" ont été générés.

5. (optionnel) : exécuter la commande `CONFIG_FILE=qubit-test.json npm run dev` et ouvrir le site web `http://localhost:3000`pour vérifier l'exécution correcte. Le terminal doit génerer les logs suivants :  

<img width="903" height="335" alt="npm-run-dev-2" src="https://github.com/user-attachments/assets/f5a41d07-5ba8-4aa3-902d-963b820cacbe" />

<img width="774" height="343" alt="npm-run-dev-ios" src="https://github.com/user-attachments/assets/15cb6afb-d802-418b-a5d9-d9049887ec1f" />

6. exécuter la commande `BASE_PATH=/qubit-test NEXT_PUBLIC_BASE_PATH=/qubit-test CONFIG_FILE=qubit-test.json npm run build` pour compiler le code. Le terminal va générer les logs suivants :  

<img width="849" height="929" alt="npm-run-build-1" src="https://github.com/user-attachments/assets/906779b3-c079-4f7c-b60b-342e4d2e82ea" />

<img width="795" height="707" alt="npm-run-build-ios" src="https://github.com/user-attachments/assets/50c3cd43-c33c-4f19-a6bb-f6206b414877" />

7. vérifier que le dossier /out a été généré et inspecter son contenu. Il doit se présenter comme suit :   

<img width="725" height="379" alt="folder-qubit-test" src="https://github.com/user-attachments/assets/6af0eb55-3a30-4620-89ec-cea8d76315c3" />

8. changer le nom du fichier /out en /qubit-test et installer une copie du fichier dans la racine de l'ordinateur avec la commande `$ cp -r <source_directory> <destination_directory>`. Exemples sur mon MacBook et sur Ubuntu :   
``` 
cp -r Desktop/qubit-mini-app/qubit-test qubit-test (on iOS)
cp -r NPM/WORKING/qubit-mini-app/qubit-test qubit-test (on Linux)
``` 
9. démarrer un serveur local avec la commande `python3 -m http.server 3000`.

10. ouvrir la page web correspondante dans un navigateur avec la commande `http://localhost:3000/qubit-test/en/12/`.

<img width="1299" height="803" alt="python3-server" src="https://github.com/user-attachments/assets/c7934362-c2ce-4790-a7b5-938946e3a776" />

<img width="1061" height="833" alt="npm-python-server" src="https://github.com/user-attachments/assets/fe6cab38-53ff-4cf1-8c9d-147fa672bc12" />


```
Serving HTTP on 0.0.0.0 port 3000 (http://0.0.0.0:3000/) ...
127.0.0.1 - - [09/Oct/2025 19:18:23] code 404, message File not found
127.0.0.1 - - [09/Oct/2025 19:18:23] "GET /_next/webpack-hmr HTTP/1.1" 404 -
127.0.0.1 - - [09/Oct/2025 19:18:23] code 404, message File not found
127.0.0.1 - - [09/Oct/2025 19:18:23] "GET /en/479/ HTTP/1.1" 404 -
127.0.0.1 - - [09/Oct/2025 19:18:23] code 404, message File not found
127.0.0.1 - - [09/Oct/2025 19:18:23] "GET /favicon.ico HTTP/1.1" 404 -
127.0.0.1 - - [09/Oct/2025 19:19:07] "GET /qubit-test/en/12/ HTTP/1.1" 200 -
127.0.0.1 - - [09/Oct/2025 19:19:07] "GET /qubit-test/_next/static/css/6a90bc65f5e25b7d.css HTTP/1.1" 200 -
127.0.0.1 - - [09/Oct/2025 19:19:07] "GET /qubit-test/_next/static/chunks/webpack-e69d45278720688c.js HTTP/1.1" 200 -
127.0.0.1 - - [09/Oct/2025 19:19:07] "GET /qubit-test/_next/static/chunks/framework-292291387d6b2e39.js HTTP/1.1" 200 -
127.0.0.1 - - [09/Oct/2025 19:19:07] "GET /qubit-test/_next/static/chunks/main-732cd9873be48451.js HTTP/1.1" 200 -
127.0.0.1 - - [09/Oct/2025 19:19:07] "GET /qubit-test/_next/static/chunks/pages/_app-83bffd16e2386ef9.js HTTP/1.1" 200 -
127.0.0.1 - - [09/Oct/2025 19:19:07] "GET /qubit-test/_next/static/chunks/pages/%5Blang%5D/%5Bslug%5D-37bdb02bf0c28ae7.js HTTP/1.1" 200 -
127.0.0.1 - - [09/Oct/2025 19:19:07] "GET /qubit-test/_next/static/u82ifZKC6M_QAwxtcn23Y/_buildManifest.js HTTP/1.1" 200 -
127.0.0.1 - - [09/Oct/2025 19:19:07] "GET /qubit-test/_next/static/u82ifZKC6M_QAwxtcn23Y/_ssgManifest.js HTTP/1.1" 200 -
127.0.0.1 - - [09/Oct/2025 19:19:07] "GET /qubit-test/_next/static/chunks/187.bdb2fc996a7e610e.js HTTP/1.1" 200 -
127.0.0.1 - - [09/Oct/2025 19:19:07] code 404, message File not found
127.0.0.1 - - [09/Oct/2025 19:19:07] "GET /qubit-test/en/12/assets/logo.svg HTTP/1.1" 404 -
127.0.0.1 - - [09/Oct/2025 19:19:07] "GET /qubit-test/assets/logo.svg HTTP/1.1" 200 -
127.0.0.1 - - [09/Oct/2025 19:19:13] "GET /qubit-test/de/73/ HTTP/1.1" 200 -
127.0.0.1 - - [09/Oct/2025 19:19:13] "GET /qubit-test/_next/static/chunks/webpack-e69d45278720688c.js HTTP/1.1" 304 -
127.0.0.1 - - [09/Oct/2025 19:19:13] "GET /qubit-test/_next/static/chunks/framework-292291387d6b2e39.js HTTP/1.1" 304 -
127.0.0.1 - - [09/Oct/2025 19:19:13] "GET /qubit-test/_next/static/chunks/main-732cd9873be48451.js HTTP/1.1" 304 -
127.0.0.1 - - [09/Oct/2025 19:19:13] "GET /qubit-test/_next/static/chunks/pages/_app-83bffd16e2386ef9.js HTTP/1.1" 304 -
127.0.0.1 - - [09/Oct/2025 19:19:13] "GET /qubit-test/_next/static/u82ifZKC6M_QAwxtcn23Y/_buildManifest.js HTTP/1.1" 304 -
127.0.0.1 - - [09/Oct/2025 19:19:13] "GET /qubit-test/_next/static/chunks/pages/%5Blang%5D/%5Bslug%5D-37bdb02bf0c28ae7.js HTTP/1.1" 304 -
127.0.0.1 - - [09/Oct/2025 19:19:13] "GET /qubit-test/_next/static/css/6a90bc65f5e25b7d.css HTTP/1.1" 200 -
127.0.0.1 - - [09/Oct/2025 19:19:13] "GET /qubit-test/_next/static/u82ifZKC6M_QAwxtcn23Y/_ssgManifest.js HTTP/1.1" 304 -
127.0.0.1 - - [09/Oct/2025 19:19:13] "GET /qubit-test/_next/static/chunks/187.bdb2fc996a7e610e.js HTTP/1.1" 304 -
127.0.0.1 - - [09/Oct/2025 19:19:13] code 404, message File not found
127.0.0.1 - - [09/Oct/2025 19:19:13] "GET /qubit-test/de/73/assets/logo.svg HTTP/1.1" 404 -
127.0.0.1 - - [09/Oct/2025 19:19:13] "GET /qubit-test/assets/logo.svg HTTP/1.1" 200 -
127.0.0.1 - - [09/Oct/2025 19:19:16] "GET /qubit-test/de/471/ HTTP/1.1" 200 -
127.0.0.1 - - [09/Oct/2025 19:19:16] code 404, message File not found
127.0.0.1 - - [09/Oct/2025 19:19:16] "GET /qubit-test/de/471/assets/logo.svg HTTP/1.1" 404 -
``` 
Je joins ci-après l'analyse des logs par ChatGPT-5 : 

### Ce que disent tes logs
1. GET /_next/webpack-hmr → 404 normal
* C’est l’endpoint de hot reload (utilisé seulement en dev avec next dev).
* En build/export prod, il n’existe pas → 404 attendu. Rien à faire.

2. GET /en/479/ → 404 car la page n’a pas été exportée
* Tu as des 200 sur /qubit-test/en/12/ et /qubit-test/de/73/, mais 404 sur /en/479/.
* Conclusion : out/qubit-test/en/479/index.html n’existe pas.
* ➜ Solution : ajoute l’ID 479 dans getStaticPaths (ou génère toutes les routes nécessaires), rebuild + export.

3. GET /favicon.ico → 404 chemin racine
* Le navigateur cherche à la racine du domaine (/favicon.ico).
* Si tu sers ton site sous /qubit-test/, place le fichier à /qubit-test/favicon.ico et référence-le avec un chemin absolu correct :
`<link rel="icon" href="/qubit-test/favicon.ico">`  


