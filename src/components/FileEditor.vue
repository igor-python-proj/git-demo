<script setup>
import { computed } from 'vue'
import FileTypeBadge from './FileTypeBadge.vue'

const props = defineProps({
  file: {
    type: Object,
    default: null,
  },
  status: {
    type: Object,
    default: null,
  },
})

const emit = defineEmits(['update:content'])

const lineLabel = computed(() => {
  if (!props.file) return ''
  if (!props.file.content) return 'пустой файл'
  return `${props.file.content.split('\n').length} строк`
})
</script>

<template>
  <section class="panel editor-panel">
    <template v-if="file">
      <header class="editor-head">
        <div class="editor-file">
          <FileTypeBadge :name="file.name" small />
          <strong>{{ file.name }}</strong>
          <span class="status" :class="status?.tone">{{ status?.label }}</span>
        </div>
        <span class="editor-meta">{{ lineLabel }}</span>
      </header>

      <textarea
        class="editor"
        :value="file.content"
        spellcheck="false"
        placeholder="Начни писать код..."
        :aria-label="`Содержимое файла ${file.name}`"
        @input="emit('update:content', $event.target.value)"
      ></textarea>

      <footer class="editor-foot">
        <span>Изменения сохраняются в рабочей папке.</span>
        <span>В Git они попадут после <code>git add</code>.</span>
      </footer>
    </template>

    <div v-else class="editor-empty">Выбери файл или создай новый.</div>
  </section>
</template>

<style scoped src="../styles/components/file-editor.css"></style>
