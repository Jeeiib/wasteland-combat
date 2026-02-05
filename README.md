# Wasteland Combat

Mini jeu de combat au tour par tour dans l'univers Fallout, developpe en Vue.js 3.

## Regles du jeu

### Objectif
Vaincre l'ennemi en reduisant ses points de vie (PV) a zero avant qu'il ne fasse de meme avec vous.

### Actions disponibles

- **Attaque Legere** : Inflige 8-15 degats de base. Stable et fiable.
- **Attaque Lourde** : Inflige 5-30 degats de base. Risque mais peut faire des coups critiques.
- **Stimpak** : Recupere 15-25 PV. Indispensable pour survivre.

### Deroulement
1. Choisissez votre action
2. L'ennemi contre-attaque automatiquement
3. Repetez jusqu'a la victoire ou la defaite

### Niveaux de difficulte

| Difficulte | Vos degats | Degats ennemis | Ennemis |
|------------|------------|----------------|---------|
| Facile | +20% | -30% | Radroach, Bloatfly, Mole Rat, Feral Ghoul |
| Normal | Base | Base | Tous les ennemis |
| Difficile | -20% | +40% | Raider, Super Mutant, Deathclaw, Mirelurk, Yao Guai |

### Ennemis

- **Radroach** (50 PV) - Cafard geant irradie
- **Bloatfly** (60 PV) - Mouche mutante
- **Mole Rat** (70 PV) - Rat-taupe agressif
- **Feral Ghoul** (90 PV) - Humain irradie devenu fou
- **Raider** (100 PV) - Pillard des terres desolees
- **Mirelurk** (120 PV) - Crabe mutant blinde
- **Yao Guai** (140 PV) - Ours irradie
- **Super Mutant** (150 PV) - Humain transforme par le FEV
- **Deathclaw** (200 PV) - Predateur ultime du Wasteland

## Installation

```bash
# Installer les dependances
npm install

# Lancer le serveur de developpement
npm run dev

# Build pour la production
npm run build
```

## Technologies

- Vue.js 3 (Options API)
- Vite
- CSS (style terminal Fallout / Pip-Boy)

## Structure du projet

```
src/
├── App.vue                    # Composant principal avec la logique du jeu
├── main.js                    # Point d'entree
├── style.css                  # Styles globaux (theme Fallout)
└── components/
    ├── PlayerPanel.vue        # Affichage des PV (joueur/ennemi)
    ├── StatusMessage.vue      # Messages de statut
    ├── ActionButtons.vue      # Boutons d'action
    ├── DifficultySelector.vue # Selection de difficulte
    └── ScoreBoard.vue         # Compteur victoires/defaites
```

## Contraintes techniques respectees

- Vue.js 3 avec Options API uniquement
- Pas de `v-if`, `v-else`, `v-show`, `v-for` dans les templates
- Utilisation de `props` et `$emit` pour la communication entre composants
- Logique JavaScript dans les methodes (conditions, boucles, Math.random)
- Minimum 3 composants distincts
