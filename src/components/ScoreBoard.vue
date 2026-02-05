<template>
  <div class="score">
    <!-- Compteur victoires -->
    <div class="score-item">
      <span class="score-label">VICTOIRES</span>
      <span class="score-value win">{{ wins }}</span>
    </div>
    <span class="separator">|</span>
    <!-- Compteur defaites -->
    <div class="score-item">
      <span class="score-label">DEFAITES</span>
      <span class="score-value loss">{{ losses }}</span>
    </div>
  </div>
</template>

<script>
export default {
  name: 'ScoreBoard',
  props: {
    wins: { type: Number, default: 0 },
    losses: { type: Number, default: 0 }
  }
}
</script>

<style scoped>
.score {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 20px;
  padding: 10px;
  border: 1px solid var(--green-dim);
  background: var(--bg-light);
}

.score-item {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 5px;
}

.score-label {
  font-size: 0.65rem;
  color: var(--green-dim);
  letter-spacing: 2px;
}

.score-value {
  font-size: 1.5rem;
  text-shadow: 0 0 10px var(--green-glow);
}

.score-value.win {
  color: var(--green);
}

.score-value.loss {
  color: var(--danger);
  text-shadow: 0 0 10px rgba(255, 51, 51, 0.5);
}

.separator {
  color: var(--green-dark);
}
</style>
