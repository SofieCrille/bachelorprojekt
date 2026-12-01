<script setup>
import { computed } from 'vue'

const props = defineProps({
  cells: Array,
  palette: Array,
  width: Number,
  height: Number,
})

const letters = 'ABCDEFGHIJKLMNOP'

const recipe = computed(() => {
  const rows = []

  for (let r = 0; r < props.height; r++) {
    const y = props.height - 1 - r
    let row = props.cells.slice(y * props.width, (y + 1) * props.width)

    const rowNumber = r + 1
    if (rowNumber % 2 === 1) {
      row = [...row].reverse()
    }

    const runs = []
    for (const color of row) {
      const last = runs[runs.length - 1]
      if (last && last.color === color) {
        last.count++
      } else {
        runs.push({ color, count: 1 })
      }
    }

    rows.push({ number: rowNumber, runs })
  }

  return rows
})

const colorCounts = computed(() => {
  const counts = props.palette.map(() => 0)
  props.cells.forEach((c) => counts[c]++)
  return counts
})
</script>

<template>
  <section class="recipe">
    <h2>Opskrift</h2>

    <h3>Farver</h3>
    <ul class="color-list">
      <li v-for="(color, index) in palette" :key="index">
        <span class="chip" :style="{ background: color }"></span>
        Farve {{ letters[index] }}: {{ colorCounts[index] }} masker
      </li>
    </ul>

    <h3>Start</h3>
    <p>Slå {{ width + 1 }} luftmasker op. Hækl fastmasker, og start i 2. luftmaske fra nålen.</p>

    <h3>Rækker</h3>
    <ol class="rows">
      <li v-for="row in recipe" :key="row.number">
        <strong>R{{ row.number }}:</strong>
        <span v-for="(run, i) in row.runs" :key="i">
          {{ run.count }} {{ letters[run.color] }}<span v-if="i < row.runs.length - 1">, </span>
        </span>
      </li>
    </ol>
  </section>
</template>

<style scoped>
.recipe {
  margin-top: 24px;
  max-width: 600px;
}
.color-list {
  list-style: none;
  padding: 0;
}
.color-list li {
  display: flex;
  align-items: center;
  gap: 8px;
  margin-bottom: 4px;
}
.chip {
  width: 16px;
  height: 16px;
  border: 1px solid #999;
}
.rows {
  list-style: none;
  padding: 0;
  font-family: monospace;
}
.rows li {
  margin-bottom: 4px;
}
</style>
