## Welcome to the ki-leierbud-mini-app wiki!

Cette application est devenue le dénominateur commun pour les anciennes applications knowledge-mini-app, quiz-mini-app, poll-mini-app et hands-on-mini-app. 

Elle utilise deux méthodes d'affichage du contenu et une méthode commune d'affichage des barres fixes "Header" et "Footer" : 

### JSON to HTML
Le contenu JSON statique, téléchargé à partir du CMS WordPress `admin.ki-leierbud.lu` par REST API, est converti en code HTML au format "Mobile First".

### <iframe>
Le contenu dynamique interactif, téléchargé à partir de la plateforme IA publique HuggingFace ou à partir d'un conteneur Docker hébergé sur un serveur privé, est intégré dans une balise <iframe>, inséré dans une page statique WordPress.

### Barres fixes
Les barres fixes en haut (header) et en bas (footer) de la fenêtre affichée dans le navigateur contiennent les éléments de gestion de l'application (par exemple le changement de langue, le login, etc) et de navigation à travers le contenu.

