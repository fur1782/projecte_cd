<template>
  <div class="game-screen">
    <div v-if="activeScreen === 1" class="screen screen-1">
      <CameraScreen />
    </div>
    <div v-else-if="activeScreen === 2" class="screen screen-2">
      <AlbumScreen />
    </div>
    <div v-else-if="activeScreen === 3" class="screen screen-3">
      <ShelfScreen />
    </div>
  </div>
</template>

<script setup lang="ts">
import AlbumScreen from '@/components/main/AlbumScreen.vue'
import CameraScreen from '@/components/main/CameraScreen.vue'
import ShelfScreen from '@/components/main/ShelfScreen.vue'

defineProps<{
  activeScreen: number
}>()
</script>

<style scoped>
.game-screen {
  width: 800px;
  height: 550px;
  background-color: #ffffff;
  border-radius: 12px;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
  display: flex;
  align-items: center;
  justify-content: center;
}

.screen {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  width: 100%;
  height: 100%;
}

.screen-1 {
  background-color: transparent;
  padding: 0;
}

.screen-2 {
  background-color: #f0fdf4;
}

.screen-3 {
  background-color: #faf5ff;
}
</style>
