<script setup lang="ts">
import { onMounted, onUnmounted, reactive, useTemplateRef } from 'vue'
import { onClickOutside } from '@vueuse/core'
import CropperArea from './CropperArea.vue'

const imageRef = useTemplateRef('image')
const imageContainerRef = useTemplateRef('imageContainer')

const cropAreaPos = reactive({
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

  cropAreaPos.tlx = x
  cropAreaPos.brx = x
  cropAreaPos.tly = y
  cropAreaPos.bry = y

  document.addEventListener('pointermove', onPointerMove)
}

function onPointerUp() {
  document.removeEventListener('pointermove', onPointerMove)
}

function onPointerMove(evt: PointerEvent) {
  cropAreaPos.brx = Math.max(0, Math.min(evt.clientX - imageParams.pos.x, imageParams.width))
  cropAreaPos.bry = Math.max(0, Math.min(evt.clientY - imageParams.pos.y, imageParams.height))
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

function onDragCropArea(dPos: { tlx: number; tly: number; brx: number; bry: number }) {
  Object.assign(cropAreaPos, dPos)
}

function test(asd: unknown) {
  Object.assign(cropAreaPos, asd)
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
          alt="loaded-image"
          draggable="false"
          class="img"
          @load="onLoadImage"
        />

        <CropperArea
          :crop-area-pos="cropAreaPos"
          :image-params="imageParams"
          @drag="onDragCropArea"
          @test-m="test"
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
