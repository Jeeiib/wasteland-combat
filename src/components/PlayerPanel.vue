<template>
  <div class="panel">
    <div class="name">{{ name }}</div>
    <!-- Barre de vie -->
    <div class="bar-container">
      <div class="bar" :style="{ width: hpPercentage + '%' }" :class="barClass"></div>
    </div>
    <!-- Affichage HP -->
    <div class="hp-text">
      <span :class="textClass">{{ hp }}</span> / {{ maxHp }} HP
    </div>
  </div>
</template>

<script>
export default {
  name: 'PlayerPanel',
  props: {
    name: { type: String, required: true },
    hp: { type: Number, required: true },
    maxHp: { type: Number, required: true }
  },
  computed: {
    // Calcul du pourcentage de vie
    hpPercentage() {
      return Math.max(0, Math.min(100, (this.hp / this.maxHp) * 100))
    },
    // Classe CSS pour la barre selon le niveau de vie
    barClass() {
      if (this.hpPercentage < 25) return 'critical'
      if (this.hpPercentage < 50) return 'warning'
      return ''
    },
    // Classe CSS pour le texte
    textClass() {
      if (this.hpPercentage < 25) return 'critical'
      if (this.hpPercentage < 50) return 'warning'
      return ''
    }
  }
}
</script>

<style scoped>
.panel {
  min-width: 200px;
  padding: 15px;
  border: 1px solid var(--green-dim);
  background: var(--bg-light);
}

.name {
  font-size: 1rem;
  letter-spacing: 2px;
  margin-bottom: 10px;
  text-shadow: 0 0 5px var(--green-glow);
}

.bar-container {
  height: 20px;
  background: var(--bg);
  border: 1px solid var(--green-dark);
  margin-bottom: 8px;
}

.bar {
  height: 100%;
  background: var(--green);
  transition: width 0.3s;
  box-shadow: 0 0 10px var(--green-glow);
}

.bar.warning {
  background: var(--warning);
  box-shadow: 0 0 10px rgba(255, 170, 0, 0.5);
}

.bar.critical {
  background: var(--danger);
  box-shadow: 0 0 10px rgba(255, 51, 51, 0.5);
}

.hp-text {
  font-size: 0.85rem;
  color: var(--green-dim);
}

.hp-text .warning {
  color: var(--warning);
}

.hp-text .critical {
  color: var(--danger);
}
</style>
