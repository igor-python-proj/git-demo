<script setup>
import { nextTick, ref, watch } from 'vue'
import FileTypeBadge from './FileTypeBadge.vue'

const props = defineProps({
  files: {
    type: Array,
    default: () => [],
  },
  activeFileId: {
    type: String,
    default: null,
  },
  initialized: {
    type: Boolean,
    default: false,
  },
  creating: {
    type: Boolean,
    default: false,
  },
  newFileName: {
    type: String,
    default: '',
  },
  nameError: {
    type: String,
    default: '',
  },
  allChangedSelected: {
    type: Boolean,
    default: false,
  },
  someChangedSelected: {
    type: Boolean,
    default: false,
  },
  changedCount: {
    type: Number,
    default: 0,
  },
  flash: {
    type: Boolean,
    default: false,
  },
})

const emit = defineEmits([
  'select-file',
  'toggle-file',
  'toggle-all',
  'open-new-file',
  'create-file',
  'cancel-create',
  'update:newFileName',
  'clear-error',
])

const newFileInput = ref(null)

watch(
  () => props.creating,
  async (isCreating) => {
    if (!isCreating) return
    await nextTick()
    newFileInput.value?.focus()
  },
)

function onNameInput(event) {
  emit('update:newFileName', event.target.value)
  emit('clear-error')
}
</script>

<template>
  <aside class="panel files-panel" :class="{ flash }">
    <header class="panel-head">
      <div>
        <span class="kicker">Рабочая папка</span>
        <h2>Файлы <span class="count">{{ files.length }}</span></h2>
      </div>
      <button class="new-btn" type="button" @click="emit('open-new-file')">
        + Новый файл
      </button>
    </header>

    <div v-if="creating" class="new-file-form">
      <input
        ref="newFileInput"
        :value="newFileName"
        maxlength="48"
        placeholder="например, app.py"
        @input="onNameInput"
        @keyup.enter="emit('create-file')"
        @keyup.esc="emit('cancel-create')"
      />
      <div class="new-file-actions">
        <button class="primary-mini" type="button" @click="emit('create-file')">
          Создать
        </button>
        <button class="ghost-mini" type="button" @click="emit('cancel-create')">
          Отмена
        </button>
      </div>
      <p v-if="nameError" class="field-error">{{ nameError }}</p>
    </div>

    <div class="select-row">
      <label class="select-all">
        <input
          type="checkbox"
          :checked="allChangedSelected"
          :indeterminate.prop="someChangedSelected"
          :disabled="!initialized || changedCount === 0"
          @change="emit('toggle-all')"
        />
        <span>Выбрать изменённые</span>
      </label>
      <span class="changed-count">
        {{ changedCount ? `${changedCount} с изменениями` : 'изменений нет' }}
      </span>
    </div>

    <div class="file-list">
      <article
        v-for="file in files"
        :key="file.id"
        class="file-card"
        :class="[
          `tone-${file.status.tone}`,
          { active: file.id === activeFileId, selected: file.selected },
        ]"
        @click="emit('select-file', file.id)"
      >
        <input
          type="checkbox"
          class="file-check"
          :checked="file.selected"
          :disabled="!file.selectable"
          :title="file.selectable ? 'Выбрать для git add' : 'Нет изменений для git add'"
          @click.stop
          @change="emit('toggle-file', file.id)"
        />
        <FileTypeBadge :name="file.name" />
        <div class="file-info">
          <div class="file-name-row">
            <strong>{{ file.name }}</strong>
            <span class="status-dot" :class="file.status.tone"></span>
          </div>
          <span class="file-status">{{ file.status.label }}</span>
          <pre class="file-preview">{{ file.preview }}</pre>
        </div>
      </article>

      <button class="add-file-tile" type="button" @click="emit('open-new-file')">
        <span>+</span> Новый файл
      </button>
    </div>
  </aside>
</template>

<style scoped src="../styles/components/file-panel.css"></style>
