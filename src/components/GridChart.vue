<script setup>
defineProps({
  cells: Array,
  palette: Array,
  width: Number,
  height: Number,
})

const emit = defineEmits(['start', 'over', 'stop'])

function indexOf(x, y, width) {
  return (y - 1) * width + (x - 1)
}
</script>

<template>
  <div
    class="chart"
    :style="{ gridTemplateColumns: `28px repeat(${width}, 16px)` }"
    @mouseup="emit('stop')"
    @mouseleave="emit('stop')"
  >
    <!-- Hjørnet øverst til venstre -->
    <div></div>

    <!-- Kolonnenumre -->
    <div v-for="x in width" :key="'c' + x" class="label">{{ x }}</div>

    <!-- Rækker: først nummeret (nedefra), så felterne -->
    <template v-for="y in height" :key="'r' + y">
      <div class="label row-label">{{ height - y + 1 }}</div>
      <div
        v-for="x in width"
        :key="x"
        class="cell"
        :class="{
          'line-right': x % 10 === 0,
          'line-bottom': (height - y) % 10 === 0 && y !== height,
          'edge-top': y === 1,
          'edge-left': x === 1,
          'edge-right': x === width,
          'edge-bottom': y === height,
        }"
        :style="{ background: palette[cells[indexOf(x, y, width)]] }"
        @mousedown="emit('start', indexOf(x, y, width))"
        @mouseenter="emit('over', indexOf(x, y, width))"
      ></div>
    </template>
  </div>
</template>

<style scoped>
.chart {
  display: grid;
  width: fit-content;
  user-select: none;
  margin-top: 8px;
}
.cell {
  width: 16px;
  height: 16px;
  box-sizing: border-box;
  border-right: 1px solid #ddd;
  border-bottom: 1px solid #ddd;
}
.cell.line-right {
  border-right-color: #666;
}
.cell.line-bottom {
  border-bottom-color: #666;
}
.cell.edge-top {
  border-top: 1px solid #333;
}
.cell.edge-left {
  border-left: 1px solid #333;
}
.cell.edge-right {
  border-right-color: #333;
}
.cell.edge-bottom {
  border-bottom-color: #333;
}
.label {
  font-size: 10px;
  color: #666;
  height: 16px;
  display: flex;
  align-items: center;
  justify-content: center;
}
.row-label {
  justify-content: flex-end;
  padding-right: 4px;
}
</style>
