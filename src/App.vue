<script setup>
import { computed, ref } from 'vue'
import TopBar from './components/TopBar.vue'
import FilePanel from './components/FilePanel.vue'
import FileEditor from './components/FileEditor.vue'
import GitPanel from './components/GitPanel.vue'
import CommandBar from './components/CommandBar.vue'
import HelpModal from './components/HelpModal.vue'

const INITIAL_FILES = [
  {
    name: 'main.py',
    content: `# Точка входа
from utils import greet


def main():
    print(greet("мир"))


if __name__ == "__main__":
    main()
`,
  },
  {
    name: 'utils.py',
    content: `def greet(name):
    return f"Привет, {name}!"
`,
  },
]

const CONFETTI_COLORS = ['#8b5cf6', '#22c55e', '#38bdf8', '#f59e0b', '#f472b6']

function createInitialFiles() {
  return INITIAL_FILES.map((file, index) => ({
    id: `file-${index + 1}`,
    name: file.name,
    content: file.content,
    committedContent: null,
    stagedContent: null,
  }))
}

const files = ref(createInitialFiles())
const initialized = ref(false)
const activeFileId = ref(files.value[0]?.id ?? null)
const selectedIds = ref([])
const commitMessage = ref('Первый сейв')
const commits = ref([])
const toast = ref(null)
const celebration = ref(false)
const creating = ref(false)
const newFileName = ref('')
const nameError = ref('')
const activePanel = ref(null)
const showHelp = ref(false)

let toastTimer = null
let panelTimer = null
let celebrationTimer = null

const activeFile = computed(
  () => files.value.find((file) => file.id === activeFileId.value) ?? files.value[0] ?? null,
)

const changedFiles = computed(() => files.value.filter((file) => canSelectFile(file)))
const selectedFiles = computed(() =>
  files.value.filter((file) => selectedIds.value.includes(file.id) && canSelectFile(file)),
)
const stagedFiles = computed(() => files.value.filter((file) => file.stagedContent !== null))
const pushedCommits = computed(() => commits.value.filter((commit) => commit.pushed))
const latestPushed = computed(
  () => pushedCommits.value[pushedCommits.value.length - 1] ?? null,
)
const unpushedCount = computed(() => commits.value.filter((commit) => !commit.pushed).length)

const allChangedSelected = computed(
  () =>
    changedFiles.value.length > 0 &&
    changedFiles.value.every((file) => selectedIds.value.includes(file.id)),
)
const someChangedSelected = computed(
  () =>
    changedFiles.value.some((file) => selectedIds.value.includes(file.id)) &&
    !allChangedSelected.value,
)

const canInit = computed(() => !initialized.value)
const canAdd = computed(() => initialized.value && selectedFiles.value.length > 0)
const canCommit = computed(
  () =>
    initialized.value &&
    stagedFiles.value.length > 0 &&
    commitMessage.value.trim().length > 0,
)
const canPush = computed(() => commits.value.some((commit) => !commit.pushed))

const recommended = computed(() => {
  if (!initialized.value) return 'init'
  if (stagedFiles.value.length > 0) return 'commit'
  if (selectedFiles.value.length > 0) return 'add'
  if (canPush.value) return 'push'
  return null
})

const nextHint = computed(() => {
  if (!initialized.value) return 'Начни с git init — включи историю в папке.'
  if (stagedFiles.value.length > 0) {
    if (!commitMessage.value.trim()) return 'Напиши сообщение коммита и нажми git commit.'
    return `${stagedFiles.value.length} ${fileWord(stagedFiles.value.length)} в staging — нажми git commit.`
  }
  if (selectedFiles.value.length > 0) {
    return `Выбрано: ${selectedFiles.value.length} ${fileWord(selectedFiles.value.length)} — нажми git add.`
  }
  if (canPush.value) return 'Сейв (коммит) готов — нажми git push.'
  if (changedFiles.value.length > 0) {
    return 'Выбери изменённые файлы и нажми git add.'
  }
  if (commits.value.length === 0) {
    return 'Измени файл или создай новый, затем нажми git add.'
  }
  return 'Всё сохранено и отправлено. Измени файл, чтобы начать новый цикл.'
})

const initHint = computed(() =>
  canInit.value ? 'Создаёт репозиторий в папке' : 'История уже включена',
)

const addHint = computed(() => {
  if (!initialized.value) return 'Сначала git init'
  if (selectedFiles.value.length === 0) return 'Выбери изменённые файлы'
  return `В staging: ${selectedFiles.value.length} ${fileWord(selectedFiles.value.length)}`
})

const commitHint = computed(() => {
  if (!initialized.value) return 'Сначала git init'
  if (stagedFiles.value.length === 0) return 'Сначала git add'
  if (!commitMessage.value.trim()) return 'Напиши сообщение'
  return `Закоммитит ${stagedFiles.value.length} ${fileWord(stagedFiles.value.length)}`
})

const pushHint = computed(() => {
  if (commits.value.length === 0) return 'Сначала сделай commit'
  if (unpushedCount.value === 0) return 'Все сейвы (коммиты) уже в облаке'
  return `Отправит ${unpushedCount.value} ${saveWord(unpushedCount.value)} (${commitWord(unpushedCount.value)})`
})

const fileCards = computed(() =>
  files.value.map((file) => ({
    id: file.id,
    name: file.name,
    preview: filePreview(file),
    status: fileStatus(file),
    selected: isSelected(file),
    selectable: canSelectFile(file),
  })),
)

const stagedCards = computed(() =>
  stagedFiles.value.map((file) => ({
    id: file.id,
    name: file.name,
    hasNewChanges: file.content !== file.stagedContent,
  })),
)

const activeStatus = computed(() =>
  activeFile.value ? fileStatus(activeFile.value) : null,
)

function fileStatus(file) {
  if (!initialized.value) {
    return { key: 'none', label: 'не в Git', tone: 'muted' }
  }
  if (file.stagedContent !== null) {
    if (file.content === file.stagedContent) {
      return { key: 'staged', label: 'в staging', tone: 'staged' }
    }
    return { key: 'staged-modified', label: 'в staging + правки', tone: 'warning' }
  }
  if (file.committedContent === null) {
    return { key: 'new', label: 'новый', tone: 'new' }
  }
  if (file.content !== file.committedContent) {
    return { key: 'modified', label: 'изменён', tone: 'modified' }
  }
  return { key: 'clean', label: 'чисто', tone: 'clean' }
}

function canSelectFile(file) {
  if (!initialized.value) return false
  const baseline = file.stagedContent ?? file.committedContent
  return file.content !== baseline
}

function isSelected(file) {
  return selectedIds.value.includes(file.id) && canSelectFile(file)
}

function filePreview(file) {
  const lines = file.content
    .split('\n')
    .filter((line) => line.trim().length > 0)
    .slice(0, 3)
  return lines.length ? lines.join('\n') : 'Пустой файл'
}

function plural(value, one, few, many) {
  const n = Math.abs(value) % 100
  const n1 = n % 10
  if (n > 10 && n < 20) return many
  if (n1 === 1) return one
  if (n1 >= 2 && n1 <= 4) return few
  return many
}

function fileWord(value) {
  return plural(value, 'файл', 'файла', 'файлов')
}

function saveWord(value) {
  return plural(value, 'сейв', 'сейва', 'сейвов')
}

function commitWord(value) {
  return plural(value, 'коммит', 'коммита', 'коммитов')
}

function makeHash() {
  return Math.random().toString(16).slice(2, 9).padEnd(7, '0')
}

function currentTime() {
  return new Date().toLocaleTimeString('ru-RU', { hour: '2-digit', minute: '2-digit' })
}

function flashPanel(panel) {
  activePanel.value = panel
  clearTimeout(panelTimer)
  panelTimer = setTimeout(() => {
    activePanel.value = null
  }, 700)
}

function showToast(message) {
  toast.value = message
  clearTimeout(toastTimer)
  toastTimer = setTimeout(() => {
    toast.value = null
  }, 3000)
}

function openFile(id) {
  activeFileId.value = id
}

function toggleFile(id) {
  const file = files.value.find((item) => item.id === id)
  if (!file || !canSelectFile(file)) return
  if (isSelected(file)) {
    selectedIds.value = selectedIds.value.filter((item) => item !== id)
  } else {
    selectedIds.value = [...selectedIds.value, id]
  }
}

function toggleSelectAll() {
  if (!initialized.value || changedFiles.value.length === 0) return
  selectedIds.value = allChangedSelected.value
    ? []
    : changedFiles.value.map((file) => file.id)
}

function updateActiveContent(value) {
  if (!activeFile.value) return
  activeFile.value.content = value
}

function openNewFile() {
  creating.value = true
  newFileName.value = ''
  nameError.value = ''
}

function cancelCreate() {
  creating.value = false
  newFileName.value = ''
  nameError.value = ''
}

function createFile() {
  const name = newFileName.value.trim()
  if (!name) {
    nameError.value = 'Напиши имя файла.'
    return
  }
  if (name.length > 48) {
    nameError.value = 'Имя слишком длинное — до 48 символов.'
    return
  }
  if (name.includes('/') || name.includes('\\') || name.includes('..')) {
    nameError.value = 'Без слэшей и «..» — просто имя файла.'
    return
  }
  if (files.value.some((file) => file.name.toLowerCase() === name.toLowerCase())) {
    nameError.value = 'Такой файл уже есть.'
    return
  }

  const file = {
    id: `file-${Date.now()}-${Math.random()}`,
    name,
    content: '',
    committedContent: null,
    stagedContent: null,
  }
  files.value.push(file)
  activeFileId.value = file.id
  if (initialized.value) {
    selectedIds.value = [...selectedIds.value, file.id]
  }
  creating.value = false
  newFileName.value = ''
  nameError.value = ''
  flashPanel('files')
  showToast(`Файл ${name} создан`)
}

function initRepo() {
  if (!canInit.value) return
  initialized.value = true
  flashPanel('files')
  showToast('История включена — выбери файлы для git add')
}

function addSelected() {
  if (!canAdd.value) return
  const toAdd = selectedFiles.value
  toAdd.forEach((file) => {
    file.stagedContent = file.content
  })
  selectedIds.value = []
  flashPanel('staging')
  showToast(`${toAdd.length} ${fileWord(toAdd.length)} в staging`)
}

function unstageFile(id) {
  const file = files.value.find((item) => item.id === id)
  if (!file || file.stagedContent === null) return
  file.stagedContent = null
  flashPanel('staging')
  showToast(`${file.name} убран из staging`)
}

function commitChanges() {
  if (!canCommit.value) return
  const message = commitMessage.value.trim()
  const snapshot = stagedFiles.value.map((file) => ({
    id: file.id,
    name: file.name,
    content: file.stagedContent,
  }))
  const commit = {
    id: `${Date.now()}-${Math.random()}`,
    hash: makeHash(),
    message,
    files: snapshot,
    time: currentTime(),
    pushed: false,
    number: commits.value.length + 1,
  }
  commits.value.push(commit)
  stagedFiles.value.forEach((file) => {
    file.committedContent = file.stagedContent
    file.stagedContent = null
  })
  selectedIds.value = selectedIds.value.filter((id) => {
    const file = files.value.find((item) => item.id === id)
    return file && canSelectFile(file)
  })
  commitMessage.value = `Сейв #${commits.value.length + 1}`
  flashPanel('history')
  showToast(`Сейв (коммит) создан: ${snapshot.length} ${fileWord(snapshot.length)}`)
}

function pushCommits() {
  if (!canPush.value) return
  const count = unpushedCount.value
  const firstPush = pushedCommits.value.length === 0
  commits.value.forEach((commit) => {
    commit.pushed = true
  })
  flashPanel('remote')
  showToast(
    firstPush
      ? count === 1
        ? 'Первый сейв (коммит) в облаке! Так работает Git 🎉'
        : 'Первые сейвы (коммиты) в облаке! Так работает Git 🎉'
      : `${count} ${saveWord(count)} (${commitWord(count)}) в облаке`,
  )
  if (firstPush) {
    celebration.value = true
    clearTimeout(celebrationTimer)
    celebrationTimer = setTimeout(() => {
      celebration.value = false
    }, 2600)
  }
}

function resetDemo() {
  clearTimeout(toastTimer)
  clearTimeout(panelTimer)
  clearTimeout(celebrationTimer)
  files.value = createInitialFiles()
  initialized.value = false
  activeFileId.value = files.value[0]?.id ?? null
  selectedIds.value = []
  commitMessage.value = 'Первый сейв'
  commits.value = []
  toast.value = null
  celebration.value = false
  creating.value = false
  newFileName.value = ''
  nameError.value = ''
  activePanel.value = null
  showHelp.value = false
  showToast('Демо сброшено')
}

function confettiStyle(index) {
  return {
    left: `${(index * 37) % 100}%`,
    background: CONFETTI_COLORS[index % CONFETTI_COLORS.length],
    animationDelay: `${(index % 7) * 0.07}s`,
    animationDuration: `${1.8 + (index % 5) * 0.18}s`,
    transform: `rotate(${(index * 47) % 360}deg)`,
  }
}
</script>

<template>
  <div class="app">
    <TopBar
      :initialized="initialized"
      @open-help="showHelp = true"
      @reset="resetDemo"
    />

    <main class="workspace">
      <FilePanel
        v-model:new-file-name="newFileName"
        :files="fileCards"
        :active-file-id="activeFile?.id"
        :initialized="initialized"
        :creating="creating"
        :name-error="nameError"
        :all-changed-selected="allChangedSelected"
        :some-changed-selected="someChangedSelected"
        :changed-count="changedFiles.length"
        :flash="activePanel === 'files'"
        @select-file="openFile"
        @toggle-file="toggleFile"
        @toggle-all="toggleSelectAll"
        @open-new-file="openNewFile"
        @create-file="createFile"
        @cancel-create="cancelCreate"
        @clear-error="nameError = ''"
      />

      <FileEditor
        :file="activeFile"
        :status="activeStatus"
        @update:content="updateActiveContent"
      />

      <GitPanel
        v-model:commit-message="commitMessage"
        :staged-files="stagedCards"
        :commits="commits"
        :latest-pushed="latestPushed"
        :pushed-count="pushedCommits.length"
        :initialized="initialized"
        :flash="activePanel"
        @unstage="unstageFile"
      />
    </main>

    <CommandBar
      :next-hint="nextHint"
      :can-init="canInit"
      :can-add="canAdd"
      :can-commit="canCommit"
      :can-push="canPush"
      :recommended="recommended"
      :init-hint="initHint"
      :add-hint="addHint"
      :commit-hint="commitHint"
      :push-hint="pushHint"
      @init="initRepo"
      @add="addSelected"
      @commit="commitChanges"
      @push="pushCommits"
    />

    <HelpModal :show="showHelp" @close="showHelp = false" />

    <transition name="toast">
      <div v-if="toast" class="toast" role="status"><span>✦</span>{{ toast }}</div>
    </transition>

    <div v-if="celebration" class="confetti" aria-hidden="true">
      <i v-for="i in 30" :key="i" :style="confettiStyle(i)"></i>
    </div>
  </div>
</template>

<style scoped src="./styles/app.css"></style>
