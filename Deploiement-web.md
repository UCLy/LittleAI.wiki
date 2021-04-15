Dans un terminal, se positionner sur la racine du projet 
```
cd C:\workspace\LittleAI
```
Produire la distribution avec parcel:
```
parcel build ./src/index.html
```
Récupérer le code dans dist/index.html
```
<script src="./main.c85f771f.js" class="consolegame"></script>
```
Dans l'attribut `src`, s'assurer que le chemin relatif du fichier main js est `./`