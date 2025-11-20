<template>
  <div class="camera-container">
    <!-- Vista de la càmera (sempre visible) -->
    <div class="camera-view">
      <div class="landscape-image">
        <img src="/images/portait.png" alt="Paisatge" class="landscape" />
        <div class="camera-overlay">
          <div class="viewfinder"></div>
        </div>
      </div>

      <button @click="takePhoto" class="capture-button" :disabled="isFlashing">
        <div class="capture-button-inner"></div>
      </button>
    </div>

    <!-- Flash blanc -->
    <div v-if="isFlashing" class="flash-overlay"></div>

    <!-- Foto en format Polaroid (apareix a sota) -->
    <div v-if="photoTaken && !isFlashing" class="polaroid-container">
      <div class="polaroid">
        <div class="polaroid-image">
          <img src="/images/portait.png" alt="Foto capturada" />
        </div>
        <div class="polaroid-footer"></div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'

const photoTaken = ref(false)
const isFlashing = ref(false)

const takePhoto = () => {
  // Activar el flash blanc
  isFlashing.value = true

  // Després de 300ms, amagar el flash i mostrar la Polaroid
  setTimeout(() => {
    isFlashing.value = false
    photoTaken.value = true
  }, 300)
}
</script>

<style scoped>
.camera-container {
  width: 100%;
  height: 100%;
  position: relative;
  overflow: hidden;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
}

/* Vista de la càmera */
.camera-view {
  width: 100%;
  height: 100%;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  position: relative;
}

.landscape-image {
  width: 100%;
  height: calc(100% - 100px);
  position: relative;
  border-radius: 0;
  overflow: hidden;
  box-shadow: none;
}

.landscape {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.camera-overlay {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
  pointer-events: none;
}

.viewfinder {
  width: 80%;
  height: 80%;
  border: 2px solid rgba(255, 255, 255, 0.6);
  border-radius: 4px;
  box-shadow: 0 0 0 9999px rgba(0, 0, 0, 0.2);
}

/* Botó de captura */
.capture-button {
  position: absolute;
  bottom: 30px;
  width: 70px;
  height: 70px;
  border-radius: 50%;
  background: white;
  border: 4px solid #333;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: transform 0.1s ease;
}

.capture-button:hover {
  transform: scale(1.05);
}

.capture-button:active {
  transform: scale(0.95);
}

.capture-button:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.capture-button-inner {
  width: 55px;
  height: 55px;
  border-radius: 50%;
  background: #fff;
  border: 2px solid #333;
}

/* Flash blanc */
.flash-overlay {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: white;
  z-index: 100;
  animation: flash 0.3s ease-out;
}

@keyframes flash {
  0% {
    opacity: 0;
  }
  50% {
    opacity: 1;
  }
  100% {
    opacity: 0;
  }
}

/* Polaroid */
.polaroid-container {
  position: absolute;
  bottom: 20px;
  left: 50%;
  transform: translateX(-50%);
  z-index: 200;
  animation: polaroidAppear 0.6s ease-out;
}

@keyframes polaroidAppear {
  0% {
    opacity: 0;
    transform: translateX(-50%) scale(0.5) rotate(-10deg);
  }
  100% {
    opacity: 1;
    transform: translateX(-50%) scale(1) rotate(0deg);
  }
}

.polaroid {
  background: white;
  padding: 12px;
  padding-bottom: 45px;
  box-shadow: 0 20px 50px rgba(0, 0, 0, 0.5);
  transform: rotate(-2deg);
  animation: polaroidFloat 3s ease-in-out infinite;
  width: 220px;
}

@keyframes polaroidFloat {
  0%,
  100% {
    transform: rotate(-2deg) translateY(0px) translateX(0);
  }
  50% {
    transform: rotate(-2deg) translateY(-5px) translateX(0);
  }
}

.polaroid-image {
  width: 100%;
  aspect-ratio: 4/3;
  overflow: hidden;
  background: #f0f0f0;
}

.polaroid-image img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.polaroid-footer {
  width: 100%;
  height: 50px;
  background: white;
}
</style>
