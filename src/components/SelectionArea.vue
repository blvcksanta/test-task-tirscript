<script setup lang="ts">
defineProps<{
  width: number
  height: number
  posX: number
  posY: number
}>()

const emits = defineEmits<{
  mouseMove: [value: { posX: number; posY: number }]
}>()

function onMouseDown() {
  document.addEventListener('mousemove', onMouseMove)
}

function onMouseUp() {
  document.removeEventListener('mousemove', onMouseMove)
}

function onMouseMove(evt: MouseEvent) {
  console.log({ posX: evt.clientX, posY: evt.clientY })

  emits('mouseMove', { posX: evt.clientX, posY: evt.clientY })
}
</script>

<template>
  <div
    :style="{ width: `${width}px`, height: `${height}px`, top: `${posY}px`, left: `${posX}px` }"
    class="test"
    @mousedown.stop="onMouseDown"
    @mouseup="onMouseUp"
  >
    <button class="btn top-right" />
    <!-- <button class="btn top-left" @click="test" />
    <button class="btn bottom-right" @click="test" />
    <button class="btn bottom-left" @click="test" /> -->
  </div>
</template>

<style scoped lang="scss">
.test {
  position: absolute;
  border: 2px solid black;
}

.btn {
  position: absolute;
  border: 1px solid black;
  background-color: aquamarine;
  padding: 0;
  width: 25px;
  height: 25px;
}

.top-right {
  top: 0;
  left: 0;
  transform: translate(-50%, -50%);
}

.top-left {
  right: 0;
  top: 0;
  transform: translate(50%, -50%);
}

.bottom-right {
  bottom: 0;
  left: 0;
  transform: translate(-50%, 50%);
}

.bottom-left {
  bottom: 0;
  right: 0;
  transform: translate(50%, 50%);
}
</style>
