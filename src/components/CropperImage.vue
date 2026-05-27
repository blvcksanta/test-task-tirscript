<script setup lang="ts">
import { onMounted, onUnmounted, reactive, useTemplateRef } from 'vue'
import { onClickOutside } from '@vueuse/core'
import CropperArea from './CropperArea.vue'

const imageRef = useTemplateRef('image')
const imageContainerRef = useTemplateRef('imageContainer')

const cropArea = reactive({
  pos: {
    tlx: 0,
    tly: 0,
    brx: 0,
    bry: 0,
  },
  size: {
    width: 0,
    height: 0,
  },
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

  cropArea.pos.tlx = x
  cropArea.pos.brx = x
  cropArea.pos.tly = y
  cropArea.pos.bry = y
  cropArea.size.width = 0
  cropArea.size.height = 0

  document.addEventListener('pointermove', onPointerMove)
}

function onPointerUp() {
  document.removeEventListener('pointermove', onPointerMove)
}

function onPointerMove(evt: PointerEvent) {
  cropArea.pos.brx = Math.max(0, Math.min(evt.clientX - imageParams.pos.x, imageParams.width))
  cropArea.pos.bry = Math.max(0, Math.min(evt.clientY - imageParams.pos.y, imageParams.height))
  cropArea.size.width = Math.abs(cropArea.pos.brx - cropArea.pos.tlx)
  cropArea.size.height = Math.abs(cropArea.pos.bry - cropArea.pos.tly)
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

function onDragCropArea(dPos: { x: number; y: number }) {
  cropArea.pos.tlx = Math.min(
    Math.max(0, dPos.x - imageParams.pos.x),
    imageParams.width - cropArea.size.width,
  )

  cropArea.pos.tly = Math.min(
    Math.max(0, dPos.y - imageParams.pos.y),
    imageParams.height - cropArea.size.height,
  )

  cropArea.pos.brx = cropArea.pos.tlx + cropArea.size.width
  cropArea.pos.bry = cropArea.pos.tly + cropArea.size.height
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

        <CropperArea :pos="cropArea.pos" :size="cropArea.size" @drag="onDragCropArea" />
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
