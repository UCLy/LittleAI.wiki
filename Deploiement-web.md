Dans un terminal, se positionner sur la racine du projet, par exemple : 
```
cd C:\workspace\LittleAI
```
Produire la distribution avec parcel:
```
parcel build ./src/index.html
```

![Parcel](https://user-images.githubusercontent.com/11695651/114892579-3112a100-9e0d-11eb-854d-b8d3cc44ec46.PNG)

Récupérer le code de la balise `script` dans dist/index.html pour l'insérer sur la page ou le jeux doit etre affiché
```
<script src="./main.c85f771f.js" class="consolegame"></script>
```
Dans l'attribut `src`, s'assurer que le chemin relatif du fichier main js est `./` (si nécessaire, ajouter le point).

Copier tout le contenu du répertoire `dist` sur le serveur