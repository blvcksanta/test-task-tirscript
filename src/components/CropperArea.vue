<script setup lang="ts">
import { computed, type StyleValue } from 'vue'

const props = defineProps<{
  pos: {
    tlx: number
    tly: number
    brx: number
    bry: number
  }
  imageSize: {
    width: number
    height: number
  }
}>()

const width = computed(() => props.pos.brx - props.pos.tlx)
const height = computed(() => props.pos.bry - props.pos.tly)

const style = computed<StyleValue>(() => {
  const asd: 'top' | 'bottom' = 'top'
  const qwe: 'left' | 'right' = 'left'
  const x = props.pos.tlx + width.value / 2
  const y = props.pos.tly + height.value / 2

  return {
    [asd]: `${y}px`,
    [qwe]: `${x}px`,
    width: `${Math.abs(width.value)}px`,
    height: `${Math.abs(height.value)}px`,
  }
})

function test() {
  console.log('click')
}
</script>

<template>
  <div class="cropper-area">
    <div
      v-if="width !== 0 && height !== 0"
      :style="style"
      class="cropper-area__selection"
      @pointerdown.stop="test"
    />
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
  border: 2px solid black;
  transform: translate(-50%, -50%);
  box-shadow: 0 0 0 9999px rgba($color: rgb(143, 143, 143), $alpha: 0.7);
  box-sizing: border-box;
}
</style>
