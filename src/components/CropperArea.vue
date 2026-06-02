<script setup lang="ts">
import { computed, onMounted, onUnmounted, type StyleValue } from 'vue'

const { cropAreaPos, imageParams } = defineProps<{
  cropAreaPos: {
    tlx: number
    tly: number
    brx: number
    bry: number
  }
  imageParams: {
    width: number
    height: number
    pos: {
      x: number
      y: number
    }
  }
}>()

const emits = defineEmits<{
  drag: [
    pos: {
      tlx: number
      tly: number
      brx: number
      bry: number
    },
  ]
  testM: [value: unknown]
}>()

const width = computed(() => Math.abs(cropAreaPos.brx - cropAreaPos.tlx))
const height = computed(() => Math.abs(cropAreaPos.bry - cropAreaPos.tly))

const style = computed<StyleValue>(() => {
  const posX = Math.min(cropAreaPos.tlx, cropAreaPos.brx)
  const posY = Math.min(cropAreaPos.tly, cropAreaPos.bry)

  return {
    top: `${posY}px`,
    left: `${posX}px`,
    width: `${width.value}px`,
    height: `${height.value}px`,
  }
})

const cursorPos = {
  x: 0,
  y: 0,
}

function onPointerDown(evt: PointerEvent) {
  document.addEventListener('pointermove', onPointerMove)
  cursorPos.x = evt.offsetX
  cursorPos.y = evt.offsetY
}

function onPointerUp() {
  document.removeEventListener('pointermove', onPointerMove)
}

function onPointerMove(evt: PointerEvent) {
  const x = evt.clientX - cursorPos.x - imageParams.pos.x
  const y = evt.clientY - cursorPos.y - imageParams.pos.y

  emits('drag', {
    tlx: Math.min(imageParams.width - width.value, Math.max(0, x)),
    tly: Math.min(imageParams.height - height.value, Math.max(0, y)),
    brx: Math.min(imageParams.width, Math.max(x + width.value, width.value)),
    bry: Math.min(imageParams.height, Math.max(y + height.value, height.value)),
  })
}

function test1() {
  document.addEventListener('pointermove', testMove1)
}

function test2() {
  document.addEventListener('pointermove', testMove2)
}

function test3() {
  document.addEventListener('pointermove', testMove3)
}

function test4() {
  document.addEventListener('pointermove', testMove4)
}

function testD() {
  document.removeEventListener('pointermove', testMove1)
  document.removeEventListener('pointermove', testMove2)
  document.removeEventListener('pointermove', testMove3)
  document.removeEventListener('pointermove', testMove4)
}

function testMove1(evt: PointerEvent) {
  const x = Math.min(cropAreaPos.brx, Math.max(0, evt.clientX - imageParams.pos.x))
  const y = Math.min(cropAreaPos.bry, Math.max(0, evt.clientY - imageParams.pos.y))

  emits('testM', {
    tlx: x,
    tly: y,
  })
}

function testMove2(evt: PointerEvent) {
  const x = Math.min(cropAreaPos.brx, Math.max(0, evt.clientX - imageParams.pos.x))
  const y = Math.min(imageParams.height, Math.max(cropAreaPos.tly, evt.clientY - imageParams.pos.y))

  emits('testM', {
    tlx: x,
    bry: y,
  })
}

function testMove3(evt: PointerEvent) {
  const x = Math.min(imageParams.width, Math.max(cropAreaPos.tlx, evt.clientX - imageParams.pos.x))
  const y = Math.min(cropAreaPos.bry, Math.max(0, evt.clientY - imageParams.pos.y))

  emits('testM', {
    brx: x,
    tly: y,
  })
}

function testMove4(evt: PointerEvent) {
  const x = Math.min(imageParams.width, Math.max(cropAreaPos.tlx, evt.clientX - imageParams.pos.x))
  const y = Math.min(imageParams.height, Math.max(cropAreaPos.tly, evt.clientY - imageParams.pos.y))

  emits('testM', {
    brx: x,
    bry: y,
  })
}

onMounted(() => {
  document.addEventListener('pointerup', onPointerUp)
  document.addEventListener('pointerup', testD)
})

onUnmounted(() => {
  document.removeEventListener('pointerup', onPointerUp)
  document.removeEventListener('pointerup', testD)
})
</script>

<template>
  <div class="cropper-area">
    <div :style="style" class="cropper-area__selection" @pointerdown.stop="onPointerDown">
      <button class="btn btn--tl" @pointerdown.stop="test1" />
      <button class="btn btn--bl" @pointerdown.stop="test2" />
      <button class="btn btn--tr" @pointerdown.stop="test3" />
      <button class="btn btn--br" @pointerdown.stop="test4" />
    </div>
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
  box-shadow: 0 0 0 9999px rgba($color: rgb(143, 143, 143), $alpha: 0.7);
  box-sizing: border-box;
}

.btn {
  position: absolute;
  padding: 0;
  width: 12px;
  height: 12px;
  z-index: 100;
  cursor: pointer;
}

.btn--tl {
  top: 0;
  left: 0;
  transform: translate(-50%, -50%);
}

.btn--tr {
  top: 0;
  right: 0;
  transform: translate(50%, -50%);
}

.btn--bl {
  bottom: 0;
  left: 0;
  transform: translate(-50%, 50%);
}

.btn--br {
  bottom: 0;
  right: 0;
  transform: translate(50%, 50%);
}
</style>
