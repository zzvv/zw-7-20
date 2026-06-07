<template>
  <div class="editor-page">
    <Toolbar />
    <div class="editor-body">
      <ComponentPanel />
      <Canvas />
      <PropertyPanel />
    </div>
  </div>
</template>

<script setup>
import { onMounted, onBeforeUnmount } from 'vue'
import { useEditorStore } from '../stores/editor.js'
import { ElMessageBox, ElMessage } from 'element-plus'
import Toolbar from '../components/Toolbar.vue'
import ComponentPanel from '../components/ComponentPanel.vue'
import Canvas from '../components/Canvas.vue'
import PropertyPanel from '../components/PropertyPanel.vue'

const store = useEditorStore()

function formatTime(timestamp) {
  if (!timestamp) return ''
  const d = new Date(timestamp)
  const pad = (n) => n.toString().padStart(2, '0')
  return `${d.getFullYear()}-${pad(d.getMonth() + 1)}-${pad(d.getDate())} ${pad(d.getHours())}:${pad(d.getMinutes())}`
}

async function checkAndRestoreDraft() {
  try {
    const draft = store.loadDraft()
    if (!draft || !draft.widgets || draft.widgets.length === 0) return

    const saveTime = formatTime(draft.savedAt)
    const widgetCount = draft.widgets.length
    try {
      await ElMessageBox.confirm(
        `检测到上次未完成的草稿（${saveTime}，共 ${widgetCount} 个组件），是否恢复？`,
        '恢复草稿',
        {
          confirmButtonText: '恢复草稿',
          cancelButtonText: '空白开始',
          type: 'info',
          closeOnClickModal: false
        }
      )
      const ok = store.restoreFromDraft()
      if (ok) {
        ElMessage.success('草稿恢复成功')
      } else {
        ElMessage.warning('草稿恢复失败，已进入空白画布')
        store.clearDraft()
      }
    } catch {
      store.clearDraft()
    }
  } catch (e) {
    console.error('检查草稿出错:', e)
  }
}

onMounted(async () => {
  await checkAndRestoreDraft()
  store.startAutosave()
})

onBeforeUnmount(() => {
  if (store.widgets.length > 0) {
    store.saveDraft()
  }
  store.stopAutosave()
})
</script>

<style scoped>
.editor-page {
  display: flex;
  flex-direction: column;
  height: 100vh;
  background: #0d1b2a;
  color: #e0e0e0;
}
.editor-body {
  display: flex;
  flex: 1;
  overflow: hidden;
}
</style>
