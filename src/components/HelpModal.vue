<script setup>
import { nextTick, onBeforeUnmount, onMounted, ref, watch } from 'vue'

const props = defineProps({
  show: {
    type: Boolean,
    default: false,
  },
})

const emit = defineEmits(['close'])

const closeButton = ref(null)
let previouslyFocused = null

watch(
  () => props.show,
  async (open) => {
    if (open) {
      previouslyFocused = document.activeElement
      document.body.style.overflow = 'hidden'
      await nextTick()
      if (props.show) closeButton.value?.focus()
      return
    }
    restoreFocus()
  },
)

function restoreFocus() {
  document.body.style.overflow = ''
  if (previouslyFocused && typeof previouslyFocused.focus === 'function') {
    previouslyFocused.focus()
  }
  previouslyFocused = null
}

function onKeydown(event) {
  if (event.key === 'Escape' && props.show) {
    emit('close')
  }
}

onMounted(() => window.addEventListener('keydown', onKeydown))
onBeforeUnmount(() => {
  window.removeEventListener('keydown', onKeydown)
  restoreFocus()
})
</script>

<template>
  <transition name="modal">
    <div v-if="show" class="help-overlay" @click.self="emit('close')">
      <section
        class="help-panel"
        role="dialog"
        aria-modal="true"
        aria-labelledby="help-title"
      >
        <header class="help-head">
          <div>
            <span class="kicker">Шпаргалка</span>
            <h2 id="help-title">Git простыми словами</h2>
          </div>
          <button
            ref="closeButton"
            class="help-close"
            type="button"
            aria-label="Закрыть шпаргалку"
            @click="emit('close')"
          >
            ×
          </button>
        </header>

        <div class="help-body">
          <p class="help-lead">
            Git запоминает версии файлов. Ниже — слова и команды, которые нужны в этом
            демо.
          </p>

          <div class="help-flow" aria-label="Путь изменения">
            <span>Файл</span>
            <i>→</i>
            <span>Staging</span>
            <i>→</i>
            <span>Сейв (коммит)</span>
            <i>→</i>
            <span>Облако</span>
          </div>

          <div class="help-grid">
            <article class="help-card">
              <h3>Git</h3>
              <p>Система, которая хранит историю версий проекта.</p>
            </article>
            <article class="help-card">
              <h3>Репозиторий</h3>
              <p>Папка, за изменениями которой следит Git.</p>
            </article>
            <article class="help-card">
              <h3>Рабочая папка</h3>
              <p>Файлы, которые ты сейчас редактируешь.</p>
            </article>
            <article class="help-card">
              <h3>Staging</h3>
              <p>
                Зона подготовки. Сюда попадают файлы, которые войдут в следующий сейв.
              </p>
            </article>
            <article class="help-card">
              <h3>Сейв (коммит)</h3>
              <p>Снимок проекта с сообщением. Точка, к которой можно вернуться.</p>
            </article>
            <article class="help-card">
              <h3>Remote (облако)</h3>
              <p>Копия репозитория на сервере, откуда версию видит команда.</p>
            </article>
          </div>

          <h3 class="help-subtitle">Команды</h3>
          <div class="help-commands">
            <article class="help-command">
              <code>git init</code>
              <p>Включить Git в папке. Делается один раз.</p>
            </article>
            <article class="help-command">
              <code>git add</code>
              <p>Подготовить выбранные файлы к коммиту.</p>
            </article>
            <article class="help-command">
              <code>git commit -m "..."</code>
              <p>Сделать сейв (коммит) с сообщением.</p>
            </article>
            <article class="help-command">
              <code>git push</code>
              <p>Отправить готовые коммиты в облако.</p>
            </article>
          </div>
        </div>

        <footer class="help-foot">
          <span>Сейв = коммит. В демо мы используем оба слова.</span>
          <button class="help-done" type="button" @click="emit('close')">
            Понятно
          </button>
        </footer>
      </section>
    </div>
  </transition>
</template>

<style scoped src="../styles/components/help-modal.css"></style>
