<script setup lang="ts">
import type { Position } from '@/types/cropper.type'
import { computed, type StyleValue } from 'vue'

const props = defineProps<{
  pos: Position
  imageSize: {
    width: number
    height: number
  }
}>()

const style = computed<StyleValue>(() => {
  const width = props.pos.topRight.x - props.pos.topLeft.x
  const height = props.pos.bottomRight.y - props.pos.topLeft.y

  let asd: 'top' | 'bottom' = 'top'
  let qwe: 'left' | 'right' = 'left'
  let x = props.pos.topLeft.x
  let y = props.pos.topLeft.y

  if (width < 0) {
    asd = 'bottom'
    qwe = 'right'
    x = props.imageSize.width - x
    y = Math.abs(props.imageSize.height - (props.imageSize.height - y))
  }

  return {
    [asd]: `${y}px`,
    [qwe]: `${x}px`,
    width: `${Math.abs(width)}px`,
    height: `${Math.abs(height)}px`,
  }
})
</script>

<template>
  <div :style="style" class="cropper-area"></div>
</template>

<style scoped lang="scss">
.cropper-area {
  position: absolute;
  background-color: aqua;
}
</style>
