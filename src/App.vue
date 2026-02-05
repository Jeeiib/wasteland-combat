<template>
  <div class="terminal">
    <!-- En-tete avec titre -->
    <header class="header">
      <span class="header-tag">PIP-BOY 3000</span>
      <h1 class="title">COMBAT</h1>
      <span class="header-tag">v2.77</span>
    </header>

    <div class="content">
      <!-- Affichage score -->
      <ScoreBoard :wins="wins" :losses="losses" />

      <!-- Selection difficulte -->
      <DifficultySelector
        :current-difficulty="difficulty"
        :disabled="gameStarted"
        @change-difficulty="changeDifficulty"
      />

      <!-- Zone de combat avec les 2 joueurs -->
      <div class="combat-zone">
        <PlayerPanel name="SURVIVOR" :hp="playerHp" :max-hp="playerMaxHp" />
        <span class="vs">VS</span>
        <PlayerPanel :name="enemyName" :hp="enemyHp" :max-hp="enemyMaxHp" />
      </div>

      <!-- Message de statut -->
      <StatusMessage :message="statusMessage" />

      <!-- Boutons d'action -->
      <ActionButtons
        :disabled="isGameOver"
        @attack-light="attackLight"
        @attack-heavy="attackHeavy"
        @heal="heal"
      />

      <!-- Bouton reset -->
      <div class="reset-zone">
        <button class="btn" @click="resetGame">
          [ {{ isGameOver ? 'NOUVELLE PARTIE' : 'RECOMMENCER' }} ]
        </button>
      </div>
    </div>

    <footer class="footer">
      <span>VAULT-TEC INDUSTRIES</span>
      <span>ROBCO TERMLINK</span>
    </footer>
  </div>
</template>

<script>
import PlayerPanel from './components/PlayerPanel.vue'
import StatusMessage from './components/StatusMessage.vue'
import ActionButtons from './components/ActionButtons.vue'
import DifficultySelector from './components/DifficultySelector.vue'
import ScoreBoard from './components/ScoreBoard.vue'

export default {
  name: 'App',
  components: {
    PlayerPanel,
    StatusMessage,
    ActionButtons,
    DifficultySelector,
    ScoreBoard
  },
  data() {
    return {
      // Stats joueur
      playerHp: 100,
      playerMaxHp: 100,

      // Stats ennemi
      enemyHp: 100,
      enemyMaxHp: 100,
      enemyName: 'RADROACH',

      // Etat du jeu
      statusMessage: '> Ennemi detecte. Preparez-vous au combat.',
      isGameOver: false,
      gameStarted: false,
      difficulty: 'normal',

      // Score
      wins: 0,
      losses: 0,

      // Liste des ennemis possibles
      enemies: [
        { name: 'RADROACH', hp: 50 },
        { name: 'BLOATFLY', hp: 60 },
        { name: 'MOLE RAT', hp: 70 },
        { name: 'FERAL GHOUL', hp: 90 },
        { name: 'RAIDER', hp: 100 },
        { name: 'SUPER MUTANT', hp: 150 },
        { name: 'DEATHCLAW', hp: 200 },
        { name: 'MIRELURK', hp: 120 },
        { name: 'YAO GUAI', hp: 140 }
      ]
    }
  },
  methods: {
    // Genere un nombre aleatoire entre min et max
    randomDamage(min, max) {
      return Math.floor(Math.random() * (max - min + 1)) + min
    },

    // Retourne les multiplicateurs selon la difficulte
    getDifficultyMultiplier() {
      if (this.difficulty === 'easy') return { player: 1.2, enemy: 0.7 }
      if (this.difficulty === 'hard') return { player: 0.8, enemy: 1.4 }
      return { player: 1, enemy: 1 }
    },

    // Attaque legere : degats constants
    attackLight() {
      if (this.isGameOver) return
      this.gameStarted = true
      const mult = this.getDifficultyMultiplier()
      const dmg = Math.floor(this.randomDamage(8, 15) * mult.player)
      this.enemyHp = Math.max(0, this.enemyHp - dmg)
      this.statusMessage = '> Attaque legere: ' + dmg + ' degats infliges.'
      this.checkEnd()
      if (!this.isGameOver) this.enemyTurn()
    },

    // Attaque lourde : degats variables (peut faire critique)
    attackHeavy() {
      if (this.isGameOver) return
      this.gameStarted = true
      const mult = this.getDifficultyMultiplier()
      const dmg = Math.floor(this.randomDamage(5, 30) * mult.player)
      this.enemyHp = Math.max(0, this.enemyHp - dmg)
      if (dmg >= 20) {
        this.statusMessage = '> COUP CRITIQUE! ' + dmg + ' degats!'
      } else {
        this.statusMessage = '> Attaque lourde: ' + dmg + ' degats infliges.'
      }
      this.checkEnd()
      if (!this.isGameOver) this.enemyTurn()
    },

    // Soin avec stimpak
    heal() {
      if (this.isGameOver) return
      this.gameStarted = true
      const heal = this.randomDamage(15, 25)
      const oldHp = this.playerHp
      this.playerHp = Math.min(this.playerMaxHp, this.playerHp + heal)
      const actual = this.playerHp - oldHp
      this.statusMessage = '> Stimpak utilise. +' + actual + ' HP.'
      this.checkEnd()
      if (!this.isGameOver) this.enemyTurn()
    },

    // Tour de l'ennemi (automatique)
    enemyTurn() {
      const mult = this.getDifficultyMultiplier()
      const dmg = Math.floor(this.randomDamage(5, 20) * mult.enemy)
      this.playerHp = Math.max(0, this.playerHp - dmg)
      this.statusMessage += ' | ' + this.enemyName + ' attaque: -' + dmg + ' HP.'
      this.checkEnd()
    },

    // Verifie si la partie est terminee
    checkEnd() {
      if (this.enemyHp <= 0) {
        this.isGameOver = true
        this.wins++
        this.statusMessage = '> VICTOIRE. ' + this.enemyName + ' elimine.'
      } else if (this.playerHp <= 0) {
        this.isGameOver = true
        this.losses++
        this.statusMessage = '> DEFAITE. Vous etes mort.'
      }
    },

    // Change la difficulte et reset
    changeDifficulty(diff) {
      this.difficulty = diff
      this.resetGame()
    },

    // Selectionne un ennemi aleatoire selon la difficulte
    selectRandomEnemy() {
      let list = this.enemies
      if (this.difficulty === 'easy') list = this.enemies.slice(0, 4)
      if (this.difficulty === 'hard') list = this.enemies.slice(4)
      return list[Math.floor(Math.random() * list.length)]
    },

    // Reset la partie
    resetGame() {
      const enemy = this.selectRandomEnemy()
      this.playerHp = this.playerMaxHp
      this.enemyHp = enemy.hp
      this.enemyMaxHp = enemy.hp
      this.enemyName = enemy.name
      this.isGameOver = false
      this.gameStarted = false
      this.statusMessage = '> ' + enemy.name + ' detecte. Engagez le combat.'
    }
  },
  mounted() {
    this.resetGame()
  }
}
</script>

<style scoped>
.terminal {
  border: 2px solid var(--green);
  padding: 20px;
  box-shadow: 0 0 20px var(--green-glow);
}

.header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding-bottom: 15px;
  border-bottom: 1px solid var(--green-dim);
  margin-bottom: 20px;
}

.header-tag {
  font-size: 0.7rem;
  color: var(--green-dim);
}

.title {
  font-size: 1.5rem;
  letter-spacing: 8px;
  text-shadow: 0 0 10px var(--green-glow);
}

.content {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.combat-zone {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 20px;
  flex-wrap: wrap;
}

.vs {
  font-size: 1.2rem;
  color: var(--green);
  text-shadow: 0 0 10px var(--green-glow);
}

.reset-zone {
  text-align: center;
}

.btn {
  background: transparent;
  border: 1px solid var(--green);
  color: var(--green);
  padding: 10px 25px;
  font-size: 0.9rem;
  letter-spacing: 1px;
  transition: all 0.15s;
}

.btn:hover {
  background: var(--green);
  color: var(--bg);
}

.footer {
  display: flex;
  justify-content: space-between;
  padding-top: 15px;
  border-top: 1px solid var(--green-dark);
  margin-top: 20px;
  font-size: 0.65rem;
  color: var(--green-dim);
}
</style>
