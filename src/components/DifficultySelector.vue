<template>
  <div class="difficulty">
    <span class="label">DIFFICULTE:</span>
    <div class="buttons">
      <!-- Bouton facile -->
      <button
        class="diff-btn"
        :class="{ active: currentDifficulty === 'easy' }"
        :disabled="disabled"
        @click="$emit('change-difficulty', 'easy')"
      >
        FACILE
      </button>
      <!-- Bouton normal -->
      <button
        class="diff-btn"
        :class="{ active: currentDifficulty === 'normal' }"
        :disabled="disabled"
        @click="$emit('change-difficulty', 'normal')"
      >
        NORMAL
      </button>
      <!-- Bouton difficile -->
      <button
        class="diff-btn"
        :class="{ active: currentDifficulty === 'hard' }"
        :disabled="disabled"
        @click="$emit('change-difficulty', 'hard')"
      >
        DIFFICILE
      </button>
    </div>
  </div>
</template>

<script>
export default {
  name: 'DifficultySelector',
  props: {
    currentDifficulty: { type: String, default: 'normal' },
    disabled: { type: Boolean, default: false }
  }
}
</script>

<style scoped>
.difficulty {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 15px;
  padding: 10px;
  flex-wrap: wrap;
}

.label {
  font-size: 0.8rem;
  color: var(--green-dim);
}

.buttons {
  display: flex;
  gap: 8px;
}

.diff-btn {
  background: transparent;
  border: 1px solid var(--green-dim);
  color: var(--green-dim);
  padding: 8px 15px;
  font-size: 0.8rem;
  transition: all 0.15s;
}

.diff-btn:hover:not(:disabled) {
  border-color: var(--green);
  color: var(--green);
}

.diff-btn.active {
  border-color: var(--green);
  color: var(--green);
  background: rgba(26, 255, 102, 0.15);
  text-shadow: 0 0 5px var(--green-glow);
}

.diff-btn:disabled {
  opacity: 0.4;
  cursor: not-allowed;
}
</style>
