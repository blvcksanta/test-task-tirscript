<script setup lang="ts">
import { reactive, useTemplateRef } from 'vue'
import CropperArea from './CropperArea.vue'
import type { Position } from '@/types/cropper.type'

const imageRef = useTemplateRef('image')

const pos = reactive<Position>(createPosition())

function createPosition(): Position {
  return {
    topLeft: { x: 0, y: 0 },
    topRight: { x: 0, y: 0 },
    bottomLeft: { x: 0, y: 0 },
    bottomRight: { x: 0, y: 0 },
  }
}

function onPointerDown(evt: PointerEvent) {
  const x = Math.abs((imageRef.value?.x ?? 0) - evt.clientX)
  const y = Math.abs((imageRef.value?.y ?? 0) - evt.clientY)

  pos.topLeft.x = x
  pos.topLeft.y = y

  pos.topRight.x = x
  pos.topRight.y = y

  pos.bottomLeft.x = x
  pos.bottomLeft.y = y

  pos.bottomRight.x = x
  pos.bottomRight.y = y

  document.addEventListener('pointermove', onPointerMove)
}

function onPointerUp() {
  document.removeEventListener('pointermove', onPointerMove)
}

function onPointerMove(evt: PointerEvent) {
  const x = Math.abs((imageRef.value?.x ?? 0) - evt.clientX)
  const y = Math.abs((imageRef.value?.y ?? 0) - evt.clientY)

  pos.bottomRight.x = x
  pos.bottomRight.y = y
  pos.topRight.x = x
  pos.bottomLeft.y = y
}
</script>

<template>
  <div class="cropper-image">
    <div class="btn-wrapper">
      <button>load</button>
      <button>cancel</button>
    </div>

    <div class="img-wrapper">
      <div class="img-container" @pointerdown="onPointerDown" @pointerup="onPointerUp">
        <img
          ref="image"
          src="../assets/img.jpg"
          width="800"
          draggable="false"
          class="img"
          alt="loaded-image"
        />

        <CropperArea
          :pos="pos"
          :image-size="{ width: imageRef?.width ?? 0, height: imageRef?.height ?? 0 }"
        />
      </div>
    </div>
  </div>
</template>

<style scoped lang="scss">
.cropper-image {
}

.btn-wrapper {
  margin-bottom: 20px;
}

.img-wrapper {
  max-width: 1000px;
  background-color: lightgray;
  text-align: center;
  padding: 20px;
}

.img-container {
  position: relative;
  width: fit-content;
  margin: 0 auto;
}

.img {
  display: block;
}
</style>
