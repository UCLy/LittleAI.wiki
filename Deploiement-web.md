Dans un terminal, se positionner sur la racine du projet, par exemple : 
```
cd C:\workspace\LittleAI
```
Produire la distribution avec parcel:
```
parcel build ./src/index.html
```
Récupérer le code dans dist/index.html pour l'insérer sur la page ou le jeux doit etre affiché
```
<script src="./main.c85f771f.js" class="consolegame"></script>
```
Dans l'attribut `src`, s'assurer que le chemin relatif du fichier main js est `./`

Copier tout le contenu du répertoire dist sur le serveur