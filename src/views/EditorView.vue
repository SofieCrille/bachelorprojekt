<script setup>
import { ref, onMounted, onUnmounted } from 'vue'
import PatternPanel from '../components/PatternPanel.vue'
import GridChart from '../components/GridChart.vue'

const width = ref(10)
const height = ref(10)
const newWidth = ref(30)
const newHeight = ref(30)
const colorCount = ref(5)
const palette = ref(['#ffffff', '#e63946', '#1d3557'])
const currentColorIndex = ref(1)
const cells = ref(Array(10 * 10).fill(0))
const isDrawing = ref(false)
const tool = ref('pen')
const newColor = ref('#2a9d8f')
const history = ref([])
const letters = 'ABCDEFGHIJKLMNOP'

function selectColor(index) {
  currentColorIndex.value = index
  tool.value = 'pen'
}

function paint(index) {
  if (tool.value === 'eraser') {
    cells.value[index] = 0
  } else {
    cells.value[index] = currentColorIndex.value
  }
}

function fill(startIndex) {
  const oldColor = cells.value[startIndex]
  const newColorIndex = currentColorIndex.value
  if (oldColor === newColorIndex) return

  const queue = [startIndex]

  while (queue.length > 0) {
    const index = queue.shift()
    if (cells.value[index] !== oldColor) continue

    cells.value[index] = newColorIndex

    const x = index % width.value
    const y = Math.floor(index / width.value)

    if (x > 0) queue.push(index - 1) // venstre
    if (x < width.value - 1) queue.push(index + 1) // højre
    if (y > 0) queue.push(index - width.value) // op
    if (y < height.value - 1) queue.push(index + width.value) // ned
  }
}

function saveHistory() {
  history.value.push({
    width: width.value,
    height: height.value,
    cells: [...cells.value],
    palette: [...palette.value],
  })
  if (history.value.length > 50) {
    history.value.shift()
  }
}

function undo() {
  if (history.value.length === 0) return
  const last = history.value.pop()
  width.value = last.width
  height.value = last.height
  cells.value = last.cells
  palette.value = last.palette
  if (currentColorIndex.value >= palette.value.length) {
    currentColorIndex.value = palette.value.length - 1
  }
}

function createGrid() {
  saveHistory()
  width.value = newWidth.value
  height.value = newHeight.value
  cells.value = Array(width.value * height.value).fill(0)
}

function rgbToHex(r, g, b) {
  return '#' + [r, g, b].map((v) => Math.round(v).toString(16).padStart(2, '0')).join('')
}

function distance(a, b) {
  return (a[0] - b[0]) ** 2 + (a[1] - b[1]) ** 2 + (a[2] - b[2]) ** 2
}

function kMeans(pixels, k) {
  // Start: vælg k pixels jævnt fordelt i billedet som de første farver
  let centers = []
  for (let i = 0; i < k; i++) {
    centers.push([...pixels[Math.floor((i * pixels.length) / k)]])
  }

  let labels = new Array(pixels.length).fill(0)

  for (let round = 0; round < 10; round++) {
    // 1. Læg hver pixel i den bunke, den ligner mest
    labels = pixels.map((p) => {
      let best = 0
      let bestDistance = Infinity
      centers.forEach((c, i) => {
        const d = distance(p, c)
        if (d < bestDistance) {
          bestDistance = d
          best = i
        }
      })
      return best
    })

    // 2. Flyt hver bunkes farve til gennemsnittet af dens pixels
    const sums = centers.map(() => [0, 0, 0, 0])
    pixels.forEach((p, i) => {
      const s = sums[labels[i]]
      s[0] += p[0]
      s[1] += p[1]
      s[2] += p[2]
      s[3]++
    })
    centers = centers.map((c, i) => {
      const s = sums[i]
      return s[3] === 0 ? c : [s[0] / s[3], s[1] / s[3], s[2] / s[3]]
    })
  }

  return { centers, labels }
}

function uploadImage(event) {
  const file = event.target.files[0]
  if (!file) return

  const img = new Image()
  img.onload = () => {
    saveHistory()

    // Behold bredden og regn højden ud fra billedets form
    width.value = newWidth.value
    height.value = Math.max(1, Math.round((newWidth.value * img.height) / img.width))
    newHeight.value = height.value

    const canvas = document.createElement('canvas')
    canvas.width = width.value
    canvas.height = height.value
    const ctx = canvas.getContext('2d')
    ctx.drawImage(img, 0, 0, width.value, height.value)
    const data = ctx.getImageData(0, 0, width.value, height.value).data

    // Lav pixel-data om til en liste med [r, g, b]
    const pixels = []
    for (let i = 0; i < data.length; i += 4) {
      const alpha = data[i + 3]
      // Gennemsigtige pixels tæller som hvid baggrund
      pixels.push(alpha < 128 ? [255, 255, 255] : [data[i], data[i + 1], data[i + 2]])
    }

    const { centers, labels } = kMeans(pixels, colorCount.value)

    palette.value = centers.map((c) => rgbToHex(c[0], c[1], c[2]))
    cells.value = labels
    currentColorIndex.value = 0

    URL.revokeObjectURL(img.src)
    event.target.value = ''
  }
  img.src = URL.createObjectURL(file)
}

function startDrawing(index) {
  saveHistory()
  if (tool.value === 'fill') {
    fill(index)
    return
  }
  isDrawing.value = true
  paint(index)
}

function drawOver(index) {
  if (isDrawing.value) {
    paint(index)
  }
}

function stopDrawing() {
  isDrawing.value = false
}

function addColor() {
  saveHistory()
  palette.value.push(newColor.value)
  selectColor(palette.value.length - 1)
}

function onKeydown(e) {
  if ((e.metaKey || e.ctrlKey) && e.key === 'z') {
    e.preventDefault()
    undo()
  }
}

onMounted(() => window.addEventListener('keydown', onKeydown))
onUnmounted(() => window.removeEventListener('keydown', onKeydown))
</script>

<template>
  <h1>Editor</h1>

  <div class="size">
    <label>Bredde <input type="number" v-model.number="newWidth" min="1" max="200" /></label>
    <label>Højde <input type="number" v-model.number="newHeight" min="1" max="200" /></label>
    <button @click="createGrid">Nyt gitter</button>
  </div>

  <div class="upload">
    <label>Antal farver <input type="number" v-model.number="colorCount" min="2" max="16" /></label>
    <label>Upload billede <input type="file" accept="image/*" @change="uploadImage" /></label>
  </div>

  <div class="palette">
    <button
      v-for="(color, index) in palette"
      :key="index"
      class="swatch"
      :class="{ selected: index === currentColorIndex && tool === 'pen' }"
      :style="{ background: color }"
      :title="`Farve ${letters[index]}`"
      @click="selectColor(index)"
    ></button>
  </div>
  <input type="color" v-model="newColor" />
  <button @click="addColor">Tilføj farve</button>
  <label>
    Ret valgt farve:
    <input type="color" v-model="palette[currentColorIndex]" />
  </label>

  <div class="tools">
    <button @click="tool = 'pen'" :class="{ active: tool === 'pen' }">Pen</button>
    <button @click="tool = 'eraser'" :class="{ active: tool === 'eraser' }">Viskelæder</button>
    <button @click="tool = 'fill'" :class="{ active: tool === 'fill' }">Fyld</button>
    <button @click="undo" :disabled="history.length === 0">Fortryd</button>
  </div>

  <GridChart
    :cells="cells"
    :palette="palette"
    :width="width"
    :height="height"
    @start="startDrawing"
    @over="drawOver"
    @stop="stopDrawing"
  />

  <PatternPanel :cells="cells" :palette="palette" :width="width" :height="height" />
</template>

<style scoped>
.size,
.upload {
  display: flex;
  gap: 12px;
  align-items: center;
  margin-bottom: 8px;
}
.size input[type='number'],
.upload input[type='number'] {
  width: 60px;
}
.tools {
  display: flex;
  gap: 6px;
  margin-top: 8px;
}
.active {
  background: #333;
  color: white;
}
.palette {
  display: flex;
  gap: 6px;
  margin: 8px 0;
}
.swatch {
  width: 28px;
  height: 28px;
  border: 2px solid #ccc;
  cursor: pointer;
}
.swatch.selected {
  border-color: #333;
}

/* Diagrammet */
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
