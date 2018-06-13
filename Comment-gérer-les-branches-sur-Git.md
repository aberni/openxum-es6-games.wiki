### Pour modifier (sur Engine) : 

Deplacement vers Engine

 `git checkout Engine` , Maintenant on peut modifier sur Engine

Ajouter les fichiers à commit et commit
```
git add 
git commit
```

Reception des modifications de Dev sur le Dépot distant
```
git checkout Dev
git pull
```

 Retour sur Engine et mise à jour de Engine
```
git checkout Engine
git merge Dev //regler les problemes
```

Mis a jour de Dev par rapport a Engine
```
git checkout Dev
git merge Engine
```

Envoie des modifications et retour vers Engine
```
git push
git checkout Engine
```