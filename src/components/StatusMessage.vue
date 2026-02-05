<template>
  <div class="status">
    <span class="message">{{ message }}</span>
    <span class="cursor"></span>
  </div>
</template>

<script>
export default {
  name: 'StatusMessage',
  props: {
    message: { type: String, required: true }
  }
}
</script>

<style scoped>
.status {
  padding: 15px;
  border: 1px solid var(--green);
  background: var(--bg-light);
  min-height: 50px;
  display: flex;
  align-items: center;
}

.message {
  text-shadow: 0 0 5px var(--green-glow);
}

/* Curseur clignotant style terminal */
.cursor {
  display: inline-block;
  width: 8px;
  height: 1em;
  background: var(--green);
  margin-left: 5px;
  animation: blink 0.7s step-end infinite;
}

@keyframes blink {
  0%, 50% { opacity: 1; }
  51%, 100% { opacity: 0; }
}
</style>
