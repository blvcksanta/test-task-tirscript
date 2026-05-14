<script setup lang="ts">
import { ref } from 'vue'
import SelectionArea from './components/SelectionArea.vue'

const offsetStartX = ref(0)
const offsetStartY = ref(0)
const width = ref(0)
const height = ref(0)

function onMouseDown(evt: MouseEvent) {
  offsetStartX.value = evt.clientX
  offsetStartY.value = evt.clientY

  document.addEventListener('mousemove', onMouseMove)
}

function onMouseUp() {
  document.removeEventListener('mousemove', onMouseMove)
}

function onMouseMove(evt: MouseEvent) {
  width.value = evt.clientX - offsetStartX.value
  height.value = evt.clientY - offsetStartY.value
}

function test({ posX, posY }: { posX: number; posY: number }) {
  offsetStartX.value -= offsetStartX.value - posX
  offsetStartY.value -= offsetStartY.value - posY
}
</script>

<template>
  <div class="container" @mousedown="onMouseDown" @mouseup="onMouseUp">
    <img src="./assets/img.jpg" width="800" draggable="false" />

    <SelectionArea
      :width="width"
      :height="height"
      :pos-x="offsetStartX"
      :pos-y="offsetStartY"
      @mouse-move="test"
    />
  </div>
</template>

<style scoped lang="scss">
.container {
  position: relative;
}
</style>
