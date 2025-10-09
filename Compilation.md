Pour compiler et exécuter l'application `ki-léierbud-mini-app` il faut procéder par étapes :   
1. installer le code dans un dossier local `qubit-mini-app` (par git clone ou par téléchargement archive zip à partir de Github).
2. ouvrir le terminal et passer dans le dossier `qubit-mini-app`.
3. installer les modules Node avec la commande `npm install`.

<img width="876" height="515" alt="npm-install-1" src="https://github.com/user-attachments/assets/681c8a7b-1b7f-493f-a88b-fa1167a85813" />

4. vérifier que le dossier "node-modules" et le fichier "package-lock.json" ont été générés.

5. (optionnel) : exécuter la commande `CONFIG_FILE=qubit-test.json npm run dev` et ouvrir le site web `http://localhost:3000`pour vérifier l'exécution correcte. Le terminal doit génerer les logs suivants :  

<img width="903" height="335" alt="npm-run-dev-2" src="https://github.com/user-attachments/assets/f5a41d07-5ba8-4aa3-902d-963b820cacbe" />

6. exécuter la commande `BASE_PATH=/qubit-test NEXT_PUBLIC_BASE_PATH=/qubit-test CONFIG_FILE=qubit-test.json npm run build` pour compiler le code. Le terminal va générer les logs suivants :  

<img width="849" height="929" alt="npm-run-build-1" src="https://github.com/user-attachments/assets/906779b3-c079-4f7c-b60b-342e4d2e82ea" />

7. vérifier que le dossier /out a été généré et inspecter son contenu. Il doit se présenter comme suit :   

<img width="1092" height="943" alt="folder-qubit-mini-app" src="https://github.com/user-attachments/assets/ede58803-0e28-402d-8927-e38776c75de5" />

8. changer le nom du fichier /out en /qubit-test et installer une copie du fichier dans la racine de l'ordinateur avec la commande `$ cp -r <source_directory> <destination_directory>`. Exemple sur mon MacBook :   
``` 
cp -r Desktop/qubit-test/qubit-test qubit-test (on iOS)
cp -r NPM/WORKING/qubit-mini-app/qubit-test qubit-test (on Linux)
``` 

9. démarrer un serveur local avec la commande `python3 -m http.server 3000`.

10. ouvrir la page web correspondante dans un navigateur avec la commande `http://localhost:3000/qubit-test/en/12/`.