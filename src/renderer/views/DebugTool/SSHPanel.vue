<template>
  <div class="debug-left-panel">
    <dt-collapse
      ref="collapseRef"
      v-model:panels="panels"
      v-model="activeNames"
      expand-icon-position="left"
      class="dt-collapse"
      @panel-toggle="onPanelToggle"
    >
      <template #1>
        <dt-collapse-item name="1">
          <template #title>
            <div class="collapse-title-bar">
              <span>SERVER LIST</span>
              <div class="collapse-actions">
                <Plus @click.stop="openServerForm()" title="添加SFTP服务器" />
              </div>
            </div>
          </template>
          <ServerList />
        </dt-collapse-item>
      </template>

      <template #2>
        <dt-collapse-item name="2">
          <template #title>
            <div class="collapse-title-bar">
              <span>REMOTE SERVER</span>
              <div class="collapse-actions">
                <DocumentAdd class="action-icon" @click="handleAddFile()" title="添加文件" />
                <FolderAdd class="action-icon" @click="handleAddDir()" title="添加目录" />
                <Fold
                  class="action-icon collapse-icon"
                  @click="handleCollapseDir()"
                  title="折叠所有目录"
                />
              </div>
            </div>
          </template>
          <FileTree />
        </dt-collapse-item>
      </template>

      <template #3>
        <dt-collapse-item name="3" title="OUTLINE" />
      </template>
    </dt-collapse>
  </div>
</template>

<script setup>
  import { ref, onMounted, onUnmounted } from "vue"
  import { DocumentAdd, FolderAdd, Fold, Plus } from "@element-plus/icons-vue"
  import FileTree from "@/views/DebugTool/FileTree.vue"
  import ServerList from "@/views/DebugTool/ServerList.vue"
  import DtCollapse from "@/components/DtCollapse.vue"
  import DtCollapseItem from "@/components/DtCollapseItem.vue"
  const collapseRef = ref(null)
  const STORAGE_KEY = "ssh-panel"
  const panels = ref([
    {
      name: "1",
      size: 320,
      expanded: true,
      minContent: 180,
      min: 20,
      draggable: true,
    },
    {
      name: "2",
      size: 300,
      expanded: true,
      minContent: 80,
      min: 20,
      draggable: true,
    },
    {
      name: "3",
      size: 180,
      expanded: false,
      minContent: 60,
      min: 20,
      draggable: true,
    },
  ])
  const onPanelToggle = name => {
    const p = panels.value.find(it => it.name === name)
    if (!p) return
    if (p.expanded) {
      p._lastSize = p.size
      p.size = 28
      p.min = 28
    } else {
      p.size = p._lastSize ?? p.minContent
      p.min = p.minContent
    }
    p.expanded = !p.expanded
  }
  const activeNames = ref(["1", "2"])
  function saveState() {
    const state = collapseRef.value?.getState()
    if (!state) return
    localStorage.setItem(STORAGE_KEY, JSON.stringify(state))
  }

  function restoreState() {
    const raw = localStorage.getItem(STORAGE_KEY)
    if (!raw) return
    try {
      const parsed = JSON.parse(raw)
      collapseRef.value?.restoreState(parsed)
    } catch (err) {
      console.warn("恢复折叠面板状态失败", err)
    }
  }

  onMounted(() => {
    restoreState()
    window.addEventListener("beforeunload", saveState)
  })

  onUnmounted(() => {
    window.removeEventListener("beforeunload", saveState)
  })
</script>
<style scoped>
  .debug-left-panel {
    height: calc(100vh - var(--dt-titlebar-height));
    display: flex;
    flex-direction: column;
    overflow: hidden;
  }

  /* 折叠面板样式：自适应内容高度，无滚动 */
  :deep(.sidebar-collapse) {
    height: auto !important;
    max-height: none !important;
    overflow: visible !important;
  }
  .flex {
    display: flex;
  }
  .items-center {
    align-items: center;
  }
  .mb-4 {
    margin-bottom: 16px;
  }
  .mr-4 {
    margin-right: 16px;
  }

  .collapse-title-bar {
    display: flex;
    justify-content: space-between;
    align-items: center;
    width: 100%;
  }

  .collapse-actions {
    display: flex;
    gap: 2px;
    color: #666;
  }
  .action-icon {
    font-size: 14px;
    color: #fefefe;
    width: 14px;
    height: 14px;
    line-height: 24px;
    text-align: center;
    border-radius: 2px;
    cursor: pointer;
    /* 初始隐藏（hover标题栏时显示） */
    opacity: 0;
    transition: all 0.2s ease;
  }

  /* 标题栏容器hover时显示所有图标 */
  .collapse-title-bar:hover .action-icon {
    opacity: 1;
  }

  .action-icon:hover {
    color: #1989fa;
    background-color: rgba(25, 137, 250, 0.1);
  }

  .collapse-icon:hover {
    color: #67c23a;
    background-color: rgba(103, 194, 58, 0.1);
  }

  .action-icon:active {
    transform: scale(0.95);
    background-color: rgba(25, 137, 250, 0.2);
  }

  .collapse-icon:active {
    background-color: rgba(103, 194, 58, 0.2);
  }
</style>
