<template>
  <div class="dt-collapse-item">
    <div
      class="collapse-header"
      :class="{
        draggable: panel.draggable === true,
        selected: isSelected,
      }"
      @click="handleClick"
      @mousedown="handleMouseDown"
    >
      <span v-if="expandIconPosition === 'left'" class="arrow">
        {{ panel.expanded ? "▼" : "▶" }}
      </span>
      <slot name="title">
        {{ panel.title ?? title }}
      </slot>
    </div>
    <div v-show="panel.expanded" class="collapse-content">
      <slot></slot>
    </div>
  </div>
</template>

<script setup>
  import { inject, computed } from "vue"

  const props = defineProps({
    name: { type: [String, Number], required: true },
    title: { type: String, default: "" },
  })
  const ctx = inject("collapseCtx")
  const panel = computed(() => ctx.panels.value.find(p => p.name === props.name))
  const expandIconPosition = computed(() => ctx.expandIconPosition.value)
  const isSelected = computed(() => ctx.selectedPanelName.value === props.name)

  const DRAG_THRESHOLD = 5
  let startY = 0
  let dragStarted = false

  function handleMouseDown(e) {
    dragStarted = false
    startY = e.clientY
    const p = panel.value
    const idx = ctx.panels.value.findIndex(it => it.name === p.name)
    const displayTitle = p.title ?? p.name

    const onMove = ev => {
      if (Math.abs(ev.clientY - startY) > DRAG_THRESHOLD) {
        dragStarted = true
        ctx.startDragSort(idx, displayTitle)
        document.removeEventListener("mousemove", onMove)
      }
    }
    const onUp = () => {
      document.removeEventListener("mousemove", onMove)
      document.removeEventListener("mouseup", onUp)
    }
    document.addEventListener("mousemove", onMove)
    document.addEventListener("mouseup", onUp)
  }

  function handleClick() {
    if (dragStarted) return
    ctx.onHeaderClick(panel.value.name)
  }
</script>

<style scoped>
  .dt-collapse-item {
    display: flex;
    flex-direction: column;
    height: 100%;
  }
  .collapse-header {
    height: 28px;
    flex: 0 0 28px;
    display: flex;
    align-items: center;
    gap: 6px;
    padding: 0 6px;
    user-select: none;
    box-sizing: border-box;
    border: 1px solid transparent;
    background: transparent;
  }
  .collapse-header.draggable {
    cursor: grab;
  }
  .collapse-header.draggable:active {
    cursor: grabbing;
  }
  /* 仅单击选中时高亮，expanded 不再自带高亮 */
  .collapse-header.selected {
    border-color: #409eff;
    background: rgba(64, 158, 255, 0.08);
  }
  .arrow {
    font-size: 12px;
    width: 14px;
  }
  .collapse-content {
    flex: 1;
    overflow: auto;
  }
</style>
