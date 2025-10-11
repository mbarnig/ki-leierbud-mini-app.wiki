## Application Qubit-Mini-App  

Le code source de mon application **Qubit-Mini-App** se trouve dans le dossier suivant sur mon MacBook et mon Desktop-Linux : 
`Home/NPM/qubit-mini-app` 

### MacBook Air

Pour tester l'application en mode développement je passe dans ce dossier avec `cd NPM/qubit-mini-app` et j'exécute la commande `npm install`, suvie par `npm run dev`. Enusite j'ouvre le lien `http://localhost:3000` dans un navigateur et je navigue dans la séquence des pages. Si tout se passe bien, les logs affichent le contenu suivant : 

<img width="599" height="917" alt="npm-run-dev" src="https://github.com/user-attachments/assets/7cc4cb31-4f18-4eb9-827d-ed09ac86d59e" />

Dans le dossier `qubit-mini-app` le dossier **/node-modules/** et le fichier **package-lock.json** ont été ajoutés.

Au début il faut s'assurer qu'aucun fichier `package-lock.json` ou `package-lock.yaml` existe dans le dossier racine `Home`.

Ensuite on peut compiler le code (build) avec la commande `npm run build` : 

<img width="620" height="665" alt="npm-run-build" src="https://github.com/user-attachments/assets/b2b30a7f-07cc-44bf-9125-6ced0b2ec3dd" />

Un dossier **/out** est généré avec le contenu suivant : 

<img width="943" height="426" alt="dossier-out" src="https://github.com/user-attachments/assets/eb0d9b43-7e42-45e6-ac48-15bf8e0812d4" />

Ensuite on peut lancer la commande `npm run start` qui démarre un serveur local avec `npx serve out` permettant d'ouvrir le site `http://localhost:3000/` dans un navigateur. Les logs suivants sont affichés : 

<img width="914" height="735" alt="npm-run-start" src="https://github.com/user-attachments/assets/79519da6-bd3c-407f-bd9f-5de734fedf3a" />

J'ai demandé à ChatGPT-5 la signification des messages 304. Voici sa réponse : 

<img width="943" height="709" alt="reponse-chatgpt" src="https://github.com/user-attachments/assets/67701edc-0a9a-4d2d-93dd-b7a85279f1ce" />

Pour exécuter mon application dans un serveur local Python j'exécute les commandes suivantes :
```bash
cd ~/NPM/qubit-mini-app/out
python3 -m http.server 3000
``` 
Voici les logs : 

<img width="984" height="693" alt="python-server" src="https://github.com/user-attachments/assets/21a67f99-3c73-46e5-ad11-100f320c548f" />

Pour générer un dossier (par exemple `qubit-test`) avec le code compilé à installer dans le dossier racine `httpdocs` d'un serveur PLESK, on utilise la commande build avec les préfixe du chemin (path) comme suit : 
``` 
BASE_PATH=/qubit-test NEXT_PUBLIC_BASE_PATH=/qubit-test CONFIG_FILE=qubit-test.json npm run build
``` 
<img width="1215" height="623" alt="npm-run-build-2" src="https://github.com/user-attachments/assets/b7f43e11-1d7f-4620-b8de-f1b9d7d364d0" />

Ensuite le dossier `/out/` est renommé `/qubit-test/` et on l'istalle sur le serveur PLESK : 

<img width="1470" height="920" alt="httpdocs-plesk" src="https://github.com/user-attachments/assets/8f693193-9feb-48a4-bf93-e29168652940" />

On peut accéder à cette mini-application avec l'URL `https://www.web3.lu/qubit-test/`. Il fonctionne comme prévue. Il reste à vérifier que dans les logs il n'y a pas d'erreurs. La figure qui suit montre la page avec les `dossiers logs` du serveur PLESK:

<img width="1470" height="920" alt="file-manager-web3-lu" src="https://github.com/user-attachments/assets/f4cddc72-0dc3-4a01-a4c5-1159bd5f1250" />

Un autre moyen de vérification constitue la console de développement du navigateur. Les tabs `réseau` et `source` sont les plus intéressants : 

<img width="1522" height="468" alt="inspector-web-network" src="https://github.com/user-attachments/assets/5b5b4ac8-f94f-45a0-bbcb-ae753ac5fcb5" />

<img width="1566" height="512" alt="inspector-web-source" src="https://github.com/user-attachments/assets/50a4a215-5ae8-4537-bbcf-afad25dd7d4b" />

En superposant les pages du contenu et de la console web `réseau` on peut suivre le chargement des différents fichiers entemps réel : 

<img width="1349" height="912" alt="Capture d’écran 2025-10-10 à 11 37 15" src="https://github.com/user-attachments/assets/858ca325-0ac3-4136-b040-5fd190b61494" />







