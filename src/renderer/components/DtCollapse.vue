<template>
  <div class="dt-collapse" ref="rootRef">
    <div
      v-for="item in layoutList"
      :key="item.id"
      :class="item.type === 'handle' ? 'resize-handle' : 'panel-wrap'"
      :style="{
        top: item.top + 'px',
        height: item.height + 'px',
        left: 0,
        right: 0,
      }"
      @mousedown="onWrapMouseDown($event, item)"
    >
      <slot v-if="item.type === 'panel'" :name="item.name" />
    </div>
    <div
      v-if="dragIndicator.show"
      class="drag-indicator"
      :style="{ top: dragIndicator.top + 'px' }"
    ></div>
    <div
      v-if="dragPreview.show"
      class="drag-preview"
      :style="{
        top: dragPreview.y + 'px',
        left: dragPreview.x + 'px',
      }"
    >
      {{ dragPreview.title }}
    </div>
  </div>
</template>

<script setup>
  import { ref, computed, provide, onMounted, onUnmounted, watch } from "vue"

  const HEADER_HEIGHT = 28
  const HANDLE_HEIGHT = 3

  const props = defineProps({
    panels: { type: Array, required: true },
    activeNames: { type: [String, Array], default: () => [] },
    expandIconPosition: { type: String, default: "left" },
  })
  const emit = defineEmits(["update:panels", "update:activeNames", "panel-toggle", "panel-select"])

  const rootRef = ref(null)
  const rootH = ref(0)
  const contentH = ref({})
  const selectedPanelName = ref(null)

  let rafId = null
  let resizeObserver = null

  const dragSortState = ref({
    dragging: false,
    dragIndex: null,
    targetIndex: null,
  })
  const dragIndicator = ref({ show: false, top: 0 })
  const dragPreview = ref({ show: false, x: 0, y: 0, title: "" })

  const expandedPanels = computed(() => props.panels.filter(p => p.expanded))

  function baseHeight(p) {
    if (!p.expanded) return HEADER_HEIGHT
    const saved = contentH.value[p.name]
    if (saved != null) return HEADER_HEIGHT + saved
    return HEADER_HEIGHT + (p.minContent ?? 60)
  }

  const layoutList = computed(() => {
    const list = []
    const ps = props.panels
    const totalH = rootH.value || 0

    const heights = ps.map(baseHeight)
    let handleCount = 0
    for (let i = 0; i < ps.length - 1; i++) {
      if (ps[i].expanded && ps[i + 1].expanded) handleCount++
    }
    const usedBase = heights.reduce((s, h) => s + h, 0) + handleCount * HANDLE_HEIGHT
    const spare = Math.max(0, totalH - usedBase)
    const lastExpanded = expandedPanels.value[expandedPanels.value.length - 1]

    let cursor = 0
    for (let i = 0; i < ps.length; i++) {
      const p = ps[i]
      let height = heights[i]
      if (p.expanded && lastExpanded && p.name === lastExpanded.name) {
        height += spare
      }
      list.push({
        id: `p-${i}`,
        type: "panel",
        idx: i,
        name: p.name,
        top: cursor,
        height,
      })
      cursor += height

      if (i < ps.length - 1 && ps[i].expanded && ps[i + 1].expanded) {
        list.push({
          id: `h-${i}`,
          type: "handle",
          idx: i,
          top: cursor,
          height: HANDLE_HEIGHT,
        })
        cursor += HANDLE_HEIGHT
      }
    }
    return list
  })

  function onHeaderClick(name) {
    selectedPanelName.value = name
    emit("panel-select", name)
    emit("panel-toggle", name)
  }

  function startDragSort(panelIdx, title) {
    const panel = props.panels[panelIdx]
    if (panel.draggable !== true) return

    dragSortState.value.dragging = true
    dragSortState.value.dragIndex = panelIdx
    dragIndicator.value.show = true
    dragPreview.value = {
      show: true,
      x: 0,
      y: 0,
      title,
    }
    document.addEventListener("mousemove", onDragSortMove)
    document.addEventListener("mouseup", onDragSortEnd)
  }

  function onDragSortMove(e) {
    if (!dragSortState.value.dragging) return
    dragPreview.value.x = e.clientX + 12
    dragPreview.value.y = e.clientY + 12

    const panelItems = layoutList.value.filter(it => it.type === "panel")
    let targetTop = 0
    let targetIdx = 0
    for (let i = 0; i < panelItems.length; i++) {
      const it = panelItems[i]
      const midY = it.top + it.height / 2
      if (e.clientY < midY) {
        targetTop = it.top
        targetIdx = i
        break
      }
      targetTop = it.top + it.height
      targetIdx = i + 1
    }
    dragIndicator.value.top = targetTop
    dragSortState.value.targetIndex = targetIdx
  }

  function onDragSortEnd() {
    if (!dragSortState.value.dragging) return
    const dragIdx = dragSortState.value.dragIndex
    const targetIdx = dragSortState.value.targetIndex ?? dragIdx

    dragIndicator.value.show = false
    dragPreview.value.show = false

    if (dragIdx !== targetIdx) {
      const arr = [...props.panels]
      const [item] = arr.splice(dragIdx, 1)
      arr.splice(targetIdx, 0, item)
      emit("update:panels", arr)
    }

    dragSortState.value.dragging = false
    dragSortState.value.dragIndex = null
    dragSortState.value.targetIndex = null
    document.removeEventListener("mousemove", onDragSortMove)
    document.removeEventListener("mouseup", onDragSortEnd)
  }

  function onResizeStart(e, idx) {
    e.preventDefault()
    const topPanel = props.panels[idx]
    const bottomPanel = props.panels[idx + 1]
    if (!topPanel.expanded || !bottomPanel.expanded) return

    const startY = e.clientY
    const startTopCh = contentH.value[topPanel.name] ?? topPanel.minContent ?? 60
    const startBottomCh = contentH.value[bottomPanel.name] ?? bottomPanel.minContent ?? 60
    const minTop = topPanel.minContent ?? 60
    const minBottom = bottomPanel.minContent ?? 60

    function onMove(evt) {
      cancelAnimationFrame(rafId)
      rafId = requestAnimationFrame(() => {
        const delta = evt.clientY - startY
        let newTopCh = startTopCh + delta
        let newBottomCh = startBottomCh - delta
        newTopCh = Math.max(minTop, newTopCh)
        newBottomCh = Math.max(minBottom, newBottomCh)
        contentH.value[topPanel.name] = newTopCh
        contentH.value[bottomPanel.name] = newBottomCh
      })
    }
    function onEnd() {
      cancelAnimationFrame(rafId)
      window.removeEventListener("mousemove", onMove)
      window.removeEventListener("mouseup", onEnd)
    }
    window.addEventListener("mousemove", onMove)
    window.addEventListener("mouseup", onEnd)
  }

  function onWrapMouseDown(e, item) {
    if (item.type === "handle") {
      onResizeStart(e, item.idx)
    }
  }

  // ========== 序列化 & 还原新增 ==========
  function getState() {
    return {
      panels: props.panels.map(p => ({
        name: p.name,
        title: p.title,
        expanded: p.expanded,
        draggable: p.draggable,
        minContent: p.minContent,
      })),
      contentH: { ...contentH.value },
      selectedPanelName: selectedPanelName.value,
    }
  }

  function restoreState(saved) {
    if (!saved || !Array.isArray(saved.panels)) return
    // 1. 高度缓存直接覆盖
    contentH.value = saved.contentH || {}
    // 2. 选中名称
    selectedPanelName.value = saved.selectedPanelName ?? null
    // 3. 面板顺序 + 展开状态合并：以保存的顺序为准，保留原有业务字段兜底
    const savedPanelMap = new Map(saved.panels.map(p => [p.name, p]))
    const newPanels = saved.panels.map(savedItem => {
      const original = props.panels.find(it => it.name === savedItem.name) || {}
      return { ...original, ...savedItem }
    })
    emit("update:panels", newPanels)
  }

  const collapseCtx = {
    panels: computed(() => props.panels),
    expandIconPosition: computed(() => props.expandIconPosition),
    onHeaderClick,
    startDragSort,
    selectedPanelName,
    dragSortState,
    getState,
    restoreState,
  }
  provide("collapseCtx", collapseCtx)

  // 给父组件暴露方法，用 defineExpose
  defineExpose({
    getState,
    restoreState,
  })

  onMounted(() => {
    if (rootRef.value) {
      rootH.value = rootRef.value.clientHeight
      resizeObserver = new ResizeObserver(() => {
        rootH.value = rootRef.value.clientHeight
      })
      resizeObserver.observe(rootRef.value)
    }
  })

  onUnmounted(() => {
    resizeObserver?.disconnect()
    cancelAnimationFrame(rafId)
    document.removeEventListener("mousemove", onDragSortMove)
    document.removeEventListener("mouseup", onDragSortEnd)
  })
</script>

<style scoped>
  .dt-collapse {
    position: relative;
    width: 100%;
    height: 100%;
    overflow: hidden;
  }
  .panel-wrap {
    position: absolute;
    left: 0;
    right: 0;
    overflow: hidden;
  }
  .resize-handle {
    position: absolute;
    left: 0;
    right: 0;
    cursor: ns-resize;
    background: transparent;
    z-index: 10;
  }
  .resize-handle:hover {
    background-color: #409eff;
  }
  .drag-indicator {
    position: absolute;
    left: 8px;
    right: 8px;
    height: 2px;
    background: #409eff;
    z-index: 20;
    pointer-events: none;
  }
  .drag-preview {
    position: fixed;
    z-index: 9999;
    padding: 4px 8px;
    background: rgba(64, 158, 255, 0.55);
    color: #fff;
    border-radius: 4px;
    font-size: 12px;
    pointer-events: none;
    white-space: nowrap;
  }
</style>
