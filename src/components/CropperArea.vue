<script setup lang="ts">
import { computed, onMounted, onUnmounted, type StyleValue } from 'vue'

const { pos, size } = defineProps<{
  pos: {
    tlx: number
    tly: number
    brx: number
    bry: number
  }
  size: {
    width: number
    height: number
  }
}>()

const emits = defineEmits<{
  drag: [pos: { x: number; y: number }]
}>()

const style = computed<StyleValue>(() => {
  const posX = Math.min(pos.tlx, pos.brx)
  const posY = Math.min(pos.tly, pos.bry)

  return {
    top: `${posY}px`,
    left: `${posX}px`,
    width: `${Math.abs(size.width)}px`,
    height: `${Math.abs(size.height)}px`,
  }
})

let x = 0
let y = 0

function onPointerDown(evt: PointerEvent) {
  document.addEventListener('pointermove', onPointerMove)
  x = evt.offsetX
  y = evt.offsetY
}

function onPointerUp() {
  document.removeEventListener('pointermove', onPointerMove)
}

function onPointerMove(evt: PointerEvent) {
  emits('drag', {
    x: evt.clientX - x,
    y: evt.clientY - y,
  })
}

onMounted(() => {
  document.addEventListener('pointerup', onPointerUp)
})

onUnmounted(() => {
  document.removeEventListener('pointerup', onPointerUp)
})
</script>

<template>
  <div v-if="size.width !== 0 && size.height !== 0" class="cropper-area">
    <div :style="style" class="cropper-area__selection" @pointerdown.stop="onPointerDown" />
  </div>
</template>

<style scoped lang="scss">
.cropper-area {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  overflow: hidden;
}

.cropper-area__selection {
  position: absolute;
  outline: 2px solid black;
  outline-offset: -2px;
  box-shadow: 0 0 0 9999px rgba($color: rgb(143, 143, 143), $alpha: 0.7);
  box-sizing: border-box;
}
</style>
