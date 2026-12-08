<script setup>
defineProps({
  initialized: {
    type: Boolean,
    default: false,
  },
})

const emit = defineEmits(['open-help', 'reset'])
</script>

<template>
  <header class="topbar">
    <div class="brand">
      <span class="brand-mark" aria-hidden="true">
        <svg viewBox="0 0 24 24" fill="none">
          <circle cx="6" cy="5" r="2.2" stroke="white" stroke-width="1.6" />
          <circle cx="6" cy="19" r="2.2" stroke="white" stroke-width="1.6" />
          <circle cx="18" cy="8" r="2.2" stroke="white" stroke-width="1.6" />
          <path
            d="M6 7.2v9.6M6 12h5.5a5 5 0 0 0 5-5V8"
            stroke="white"
            stroke-width="1.6"
            stroke-linecap="round"
          />
        </svg>
      </span>
      <span class="brand-copy">
        <strong>Git: первый сейв</strong>
        <small>мультифайловая песочница</small>
      </span>
    </div>

    <div class="branch-chip" :class="{ on: initialized }">
      <svg viewBox="0 0 24 24" fill="none" aria-hidden="true">
        <circle cx="6" cy="6" r="2.4" stroke="currentColor" stroke-width="1.6" />
        <circle cx="6" cy="18" r="2.4" stroke="currentColor" stroke-width="1.6" />
        <circle cx="18" cy="9" r="2.4" stroke="currentColor" stroke-width="1.6" />
        <path
          d="M6 8.4v7.2M6 12h5a5 5 0 0 0 5-5v-.2"
          stroke="currentColor"
          stroke-width="1.6"
          stroke-linecap="round"
        />
      </svg>
      <span>{{ initialized ? 'main' : 'нет репозитория' }}</span>
    </div>

    <div class="topbar-actions">
      <span class="repo-state">
        {{ initialized ? 'история включена' : 'файлы пока не в Git' }}
      </span>
      <button
        class="help-btn"
        type="button"
        aria-label="Открыть шпаргалку по Git"
        aria-haspopup="dialog"
        @click="emit('open-help')"
      >
        <svg viewBox="0 0 24 24" fill="none" aria-hidden="true">
          <circle cx="12" cy="12" r="8.5" stroke="currentColor" stroke-width="1.6" />
          <path
            d="M9.6 9.2a2.5 2.5 0 1 1 3.6 2.2c-.8.4-1.2 1-1.2 1.9"
            stroke="currentColor"
            stroke-width="1.6"
            stroke-linecap="round"
          />
          <circle cx="12" cy="16.6" r=".9" fill="currentColor" />
        </svg>
        <span>Термины</span>
      </button>
      <button class="ghost-btn" type="button" @click="emit('reset')">
        <svg viewBox="0 0 24 24" fill="none" aria-hidden="true">
          <path
            d="M4 4v5h5M5.3 9a8 8 0 1 1-1.1 5.5"
            stroke="currentColor"
            stroke-width="1.7"
            stroke-linecap="round"
            stroke-linejoin="round"
          />
        </svg>
        Сбросить
      </button>
    </div>
  </header>
</template>

<style scoped src="../styles/components/topbar.css"></style>
