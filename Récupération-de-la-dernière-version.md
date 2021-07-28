# Depuis Visual Studio Code

Bouton incone `controle de version` / `...` / `Chekcout to...`. 

Sélectionner la branche désirée, par exemple `Origin/dev`.

![Visual Studio Chekcout](https://user-images.githubusercontent.com/11695651/127282988-b5067d22-97b2-4605-b51f-b21dc55e516e.png)


# En utilisant Git Bash

Se positionner dans le répertoire qui contient le projet, par exemple
```
cd C:\workspace\LittleAI
```
Récupérer la dernire version d'une branche (exemple, la branche dev)
```
git checkout dev
git pull origin dev
```
Lancer le serveur
```
npm start
```
Se connecter au projet 

http://localhost:8000