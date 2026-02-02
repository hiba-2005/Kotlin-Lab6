
# 📘 Lab — Classes (Player) + Scores (Best score)

## 🎯 Objectifs
- Définir une classe `Player` (nom, prénom) avec une méthode `fullName()`
- Ajouter des propriétés de score : `totalScore` et `personalBestScore`
- Créer une classe `Scores` pour calculer / mettre à jour le meilleur score (personal best)
- Simuler 3 niveaux pour 2 joueurs, déterminer le gagnant et afficher le résultat

## 🛠️ Pré-requis
- Kotlin Playground ou IntelliJ / Android Studio
- Connaissances de base : `val`, `var`, `fun main()`, `if`

## ✅ Contenu réalisé
- `Player(name, surName)` :
  - `totalScore` (somme des scores)
  - `personalBestScore` (meilleur score sur un niveau)
  - `fullName()` retourne le nom complet
- `Scores.updateBest(best, current)` : retourne le meilleur entre `best` et `current`
- Simulation :
  - Joueur 1 : 20, 35, 25
  - Joueur 2 : 15, 30, 10
- Comparaison des `totalScore` pour choisir le gagnant

## ▶️ Sortie attendue 

<div align="center"> <img src="image/image1.jpeg" alt="Résultat image 1" width="1000"/> <p><em>Figure 1</em></p> </div>
<div align="center"> <img src="image/image2.jpeg" alt="Résultat image 2" width="1000"/> <p><em>Figure 2</em></p> </div>
<div align="center"> <img src="image/image3.jpeg" alt="Résultat image 3" width="1000"/> <p><em>Figure 3</em></p> </div>
