<template>
  <main
    class="main-container w-screen h-screen flex flex-col items-center justify-center bg-gray-100"
  >
    <GameScreen :activeScreen="activeScreen" />
    <div class="button-container flex gap-4 mt-4">
      <button
        class="button-action p-2 bg-blue-500 rounded-full w-12 h-12 text-white font-bold hover:bg-blue-600 transition"
        :class="{ 'ring-4 ring-blue-300': activeScreen === 1 }"
        @click="activeScreen = 1"
      >
        1
      </button>
      <button
        class="button-action p-2 bg-blue-500 rounded-full w-12 h-12 text-white font-bold hover:bg-blue-600 transition"
        :class="{ 'ring-4 ring-blue-300': activeScreen === 2 }"
        @click="activeScreen = 2"
      >
        2
      </button>
      <button
        class="button-action p-2 bg-blue-500 rounded-full w-12 h-12 text-white font-bold hover:bg-blue-600 transition"
        :class="{ 'ring-4 ring-blue-300': activeScreen === 3 }"
        @click="activeScreen = 3"
      >
        3
      </button>
    </div>
  </main>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import GameScreen from '@/components/game/GameScreen.vue'

const activeScreen = ref(1)
</script>

<style scoped>
.main-container {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  height: 100vh;
  background-color: #f0f0f0;
}
</style>
