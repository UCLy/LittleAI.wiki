# Prepare for deployment

Make sure that there is no "force unlock all level" that we sometime use for development and test. 
In file `index.js`, comment the line :

```
localStorage.setItem('maxUnlockedLevel',10); 
```

# Déployer avec npm build

Dans un terminal powershell,  se positionner sur la racine du projet, puis lancer la production de la distribution par exemple : 
```
cd C:\workspace\LittleAI
npm run build
```

Les fichiers à deployer se trouvent dans le sous repertoire `dist `du projet.

# Déployer avec parcel (deprecated)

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