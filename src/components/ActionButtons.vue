<template>
  <div class="actions">
    <div class="actions-title">ACTIONS</div>
    <div class="buttons">
      <!-- Attaque legere -->
      <button class="action-btn" :disabled="disabled" @click="$emit('attack-light')">
        <span class="key">[1]</span>
        <span class="label">ATTAQUE LEGERE</span>
        <span class="info">8-15 DMG</span>
      </button>

      <!-- Attaque lourde -->
      <button class="action-btn" :disabled="disabled" @click="$emit('attack-heavy')">
        <span class="key">[2]</span>
        <span class="label">ATTAQUE LOURDE</span>
        <span class="info">5-30 DMG</span>
      </button>

      <!-- Soin -->
      <button class="action-btn" :disabled="disabled" @click="$emit('heal')">
        <span class="key">[3]</span>
        <span class="label">STIMPAK</span>
        <span class="info">+15-25 HP</span>
      </button>
    </div>
  </div>
</template>

<script>
export default {
  name: 'ActionButtons',
  props: {
    disabled: { type: Boolean, default: false }
  }
}
</script>

<style scoped>
.actions {
  border: 1px solid var(--green);
  padding: 15px;
  background: var(--bg-light);
}

.actions-title {
  text-align: center;
  font-size: 0.9rem;
  letter-spacing: 4px;
  margin-bottom: 15px;
  text-shadow: 0 0 5px var(--green-glow);
}

.buttons {
  display: flex;
  justify-content: center;
  gap: 10px;
  flex-wrap: wrap;
}

.action-btn {
  background: transparent;
  border: 1px solid var(--green-dim);
  padding: 12px 15px;
  min-width: 140px;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 5px;
  transition: all 0.15s;
}

.key {
  font-size: 0.8rem;
  color: var(--green-dim);
}

.label {
  color: var(--green);
  font-size: 0.85rem;
}

.info {
  font-size: 0.7rem;
  color: var(--green-dim);
}

.action-btn:hover:not(:disabled) {
  border-color: var(--green);
  background: rgba(26, 255, 102, 0.1);
  box-shadow: 0 0 15px var(--green-glow);
}

.action-btn:active:not(:disabled) {
  background: var(--green);
}

.action-btn:active:not(:disabled) .label,
.action-btn:active:not(:disabled) .key,
.action-btn:active:not(:disabled) .info {
  color: var(--bg);
}

.action-btn:disabled {
  opacity: 0.3;
  cursor: not-allowed;
}
</style>
