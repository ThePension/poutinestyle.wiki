### Menu Accueil
```mermaid
graph LR
   id1((Accueil)) --> id2[Bouton : Jouer] & id3[Bouton : Option] & id4[Bouton: Quitter]
   id2 --> id5((GamePlay))
   id3 --> id6((Option))
   id4 --> id7(Fermeture de l'app)
```

### Menu Pause
```mermaid
graph LR
   id1((Pause)) --> id2[Bouton : Reprendre] & id3[Bouton : Menu]
   id2 --> id4(Reprend le jeu)
   id3 --> id7((Accueil))
```

### Menu Option
```mermaid
graph LR
   id1((Option)) --> id2[Bouton : Choix de la map] & id3[Bouton : Langue] & id4[Bouton: Difficulté] & id5[Bouton : Retour]
   id2 --> id6[Permet de choisir à partir de quel map on reprends le jeu]
   id3 --> id7[Russe] & id8[Russe traduit]
   id4 --> id9[Enfantin] & id10[Classique] & id11[Fais moi mal]
   id5 --> id12((Accueil))
```

### Menu GameOver
```mermaid
graph LR
   id1((GameOver)) --> id2[Bouton : Rejouer] & id3[Bouton : Menu]
   id2 --> id4(Relance le jeu depuis la map actuelle)
   id3 --> id7((Accueil))
```

### Gameplay
```mermaid
graph LR
   id1((Gameplay)) --> id2[Bouton : Pause]
   id2 --> id3((Pause))
```