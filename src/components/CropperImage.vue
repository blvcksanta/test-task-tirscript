<script setup lang="ts">
import { onMounted, onUnmounted, reactive, useTemplateRef } from 'vue'
import { onClickOutside } from '@vueuse/core'
import CropperArea from './CropperArea.vue'

const imageRef = useTemplateRef('image')
const imageContainerRef = useTemplateRef('imageContainer')

const pos = reactive({
  tlx: 0,
  tly: 0,
  brx: 0,
  bry: 0,
})

const imageParams = reactive({
  width: 0,
  height: 0,
  pos: {
    x: 0,
    y: 0,
  },
})

function onPointerDown(evt: PointerEvent) {
  const x = evt.clientX - imageParams.pos.x
  const y = evt.clientY - imageParams.pos.y

  pos.tlx = x
  pos.brx = x
  pos.tly = y
  pos.bry = y

  document.addEventListener('pointermove', onPointerMove)
}

function onPointerUp() {
  document.removeEventListener('pointermove', onPointerMove)
}

function onPointerMove(evt: PointerEvent) {
  pos.brx = Math.max(0, Math.min(evt.clientX - imageParams.pos.x, imageParams.width))
  pos.bry = Math.max(0, Math.min(evt.clientY - imageParams.pos.y, imageParams.height))
}

const { stop, trigger: onClickImageOutside } = onClickOutside(imageContainerRef, onPointerUp, {
  controls: true,
})

function onLoadImage() {
  Object.assign(imageParams, {
    width: imageRef.value?.width ?? 0,
    height: imageRef.value?.height ?? 0,
    pos: {
      x: imageRef.value?.x ?? 0,
      y: imageRef.value?.y ?? 0,
    },
  })
}

onMounted(() => {
  document.addEventListener('pointerup', onClickImageOutside)
})

onUnmounted(() => {
  stop()
})
</script>

<template>
  <div class="cropper-image">
    <div class="btn-wrapper">
      <button>load</button>
      <button>cancel</button>
    </div>

    <div class="img-wrapper">
      <div
        ref="imageContainer"
        class="img-container"
        @pointerdown="onPointerDown"
        @pointerup="onPointerUp"
      >
        <img
          ref="image"
          src="../assets/img.jpg"
          width="800"
          draggable="false"
          class="img"
          alt="loaded-image"
          @load="onLoadImage"
        />

        <CropperArea
          :pos="pos"
          :image-size="{ width: imageParams.width, height: imageParams.height }"
        />
      </div>
    </div>
  </div>
</template>

<style scoped lang="scss">
.cropper-image {
  user-select: none;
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
