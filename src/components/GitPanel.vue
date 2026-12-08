<script setup>
import { computed } from 'vue'
import FileTypeBadge from './FileTypeBadge.vue'

const props = defineProps({
  stagedFiles: {
    type: Array,
    default: () => [],
  },
  commits: {
    type: Array,
    default: () => [],
  },
  latestPushed: {
    type: Object,
    default: null,
  },
  pushedCount: {
    type: Number,
    default: 0,
  },
  commitMessage: {
    type: String,
    default: '',
  },
  initialized: {
    type: Boolean,
    default: false,
  },
  flash: {
    type: String,
    default: null,
  },
})

const emit = defineEmits(['update:commitMessage', 'unstage'])

const orderedCommits = computed(() => [...props.commits].reverse())
</script>

<template>
  <aside class="git-panel">
    <section
      class="panel git-section staging-section"
      :class="{ flash: flash === 'staging' }"
    >
      <header class="git-head">
        <div>
          <span class="kicker">Staging</span>
          <h2>К коммиту <span class="count">{{ stagedFiles.length }}</span></h2>
        </div>
        <span class="git-note">снимки файлов</span>
      </header>

      <div v-if="stagedFiles.length" class="staged-list">
        <div v-for="file in stagedFiles" :key="file.id" class="staged-item">
          <FileTypeBadge :name="file.name" small />
          <div class="staged-copy">
            <strong>{{ file.name }}</strong>
            <span>
              {{
                file.hasNewChanges
                  ? 'в файле есть новые правки'
                  : 'версия на момент add'
              }}
            </span>
          </div>
          <button
            class="unstage-btn"
            type="button"
            title="Убрать из staging"
            @click="emit('unstage', file.id)"
          >
            ×
          </button>
        </div>
      </div>
      <div v-else class="mini-empty">
        <span>🗂️</span>
        <p>Выбери файлы и нажми <code>git add</code>.</p>
      </div>

      <label class="message-field">
        <span>Сообщение коммита</span>
        <input
          :value="commitMessage"
          :disabled="!initialized"
          maxlength="60"
          placeholder="Например, Первый сейв"
          @input="emit('update:commitMessage', $event.target.value)"
        />
      </label>
      <p v-if="stagedFiles.length && !commitMessage.trim()" class="field-error">
        Напиши сообщение, чтобы сделать коммит.
      </p>
    </section>

    <section
      class="panel git-section history-section"
      :class="{ flash: flash === 'history' }"
    >
      <header class="git-head">
        <div>
          <span class="kicker">История</span>
          <h2>Сейвы (коммиты) <span class="count">{{ commits.length }}</span></h2>
        </div>
      </header>

      <div v-if="commits.length" class="commit-list">
        <article v-for="commit in orderedCommits" :key="commit.id" class="commit-card">
          <div class="commit-top">
            <code>{{ commit.hash }}</code>
            <span class="commit-badge" :class="commit.pushed ? 'cloud' : 'local'">
              {{ commit.pushed ? 'в облаке' : 'локально' }}
            </span>
          </div>
          <strong>{{ commit.message }}</strong>
          <div class="commit-files">
            <span v-for="file in commit.files" :key="file.id">{{ file.name }}</span>
          </div>
          <div class="commit-meta">
            <span>{{ commit.time }}</span>
            <span>коммит #{{ commit.number }}</span>
          </div>
        </article>
      </div>
      <div v-else class="mini-empty">
        <span>💾</span>
        <p>
          Пока нет сейвов (коммитов). Сделай первый <code>git commit</code> — появится
          точка возврата.
        </p>
      </div>
    </section>

    <section class="panel remote-card" :class="{ flash: flash === 'remote' }">
      <header class="remote-head">
        <span class="kicker">Облако</span>
        <span class="count">{{ pushedCount }}</span>
      </header>
      <div v-if="latestPushed" class="remote-latest">
        <code>{{ latestPushed.hash }}</code>
        <strong>{{ latestPushed.message }}</strong>
      </div>
      <div v-else class="remote-empty">
        Пока пусто. Нажми <code>git push</code>.
      </div>
    </section>
  </aside>
</template>

<style scoped src="../styles/components/git-panel.css"></style>
