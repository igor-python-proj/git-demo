<script setup>
import { computed } from 'vue'

const props = defineProps({
  name: {
    type: String,
    default: '',
  },
  small: {
    type: Boolean,
    default: false,
  },
})

const type = computed(() => {
  const extension = props.name.includes('.')
    ? props.name.split('.').pop().toUpperCase()
    : 'FILE'
  return extension.length <= 5 ? extension : 'FILE'
})
</script>

<template>
  <span class="file-type" :class="{ small }">{{ type }}</span>
</template>

<style scoped src="../styles/components/file-type-badge.css"></style>
