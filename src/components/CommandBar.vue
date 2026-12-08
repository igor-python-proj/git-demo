<script setup>
defineProps({
  nextHint: {
    type: String,
    default: '',
  },
  canInit: {
    type: Boolean,
    default: false,
  },
  canAdd: {
    type: Boolean,
    default: false,
  },
  canCommit: {
    type: Boolean,
    default: false,
  },
  canPush: {
    type: Boolean,
    default: false,
  },
  recommended: {
    type: String,
    default: null,
  },
  initHint: {
    type: String,
    default: '',
  },
  addHint: {
    type: String,
    default: '',
  },
  commitHint: {
    type: String,
    default: '',
  },
  pushHint: {
    type: String,
    default: '',
  },
})

const emit = defineEmits(['init', 'add', 'commit', 'push'])
</script>

<template>
  <footer class="command-bar">
    <div class="next-step">
      <span class="next-icon">💡</span>
      <div>
        <span class="kicker">Следующий шаг</span>
        <strong>{{ nextHint }}</strong>
      </div>
    </div>

    <div class="commands">
      <button
        type="button"
        class="cmd cmd-init"
        :class="{ recommended: recommended === 'init' }"
        :disabled="!canInit"
        @click="emit('init')"
      >
        <span class="cmd-line">
          <span class="cmd-icon">🚀</span>
          <code>git init</code>
          <span class="cmd-num">1</span>
        </span>
        <strong>Включить историю</strong>
        <span class="cmd-hint">{{ initHint }}</span>
      </button>

      <button
        type="button"
        class="cmd cmd-add"
        :class="{ recommended: recommended === 'add' }"
        :disabled="!canAdd"
        @click="emit('add')"
      >
        <span class="cmd-line">
          <span class="cmd-icon">＋</span>
          <code>git add</code>
          <span class="cmd-num">2</span>
        </span>
        <strong>Подготовить файлы</strong>
        <span class="cmd-hint">{{ addHint }}</span>
      </button>

      <button
        type="button"
        class="cmd cmd-commit"
        :class="{ recommended: recommended === 'commit' }"
        :disabled="!canCommit"
        @click="emit('commit')"
      >
        <span class="cmd-line">
          <span class="cmd-icon">📸</span>
          <code>git commit</code>
          <span class="cmd-num">3</span>
        </span>
        <strong>Сейв (коммит)</strong>
        <span class="cmd-hint">{{ commitHint }}</span>
      </button>

      <button
        type="button"
        class="cmd cmd-push"
        :class="{ recommended: recommended === 'push' }"
        :disabled="!canPush"
        @click="emit('push')"
      >
        <span class="cmd-line">
          <span class="cmd-icon">☁️</span>
          <code>git push</code>
          <span class="cmd-num">4</span>
        </span>
        <strong>Отправить команде</strong>
        <span class="cmd-hint">{{ pushHint }}</span>
      </button>
    </div>
  </footer>
</template>

<style scoped src="../styles/components/command-bar.css"></style>
