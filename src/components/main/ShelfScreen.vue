<template>
  <div class="shelf-container">
    <!-- Armari de fons -->
    <div class="shelf-background">
      <img src="/images/shelf.png" alt="Armari" class="shelf-image" />

      <!-- Zones clicables per col·locar l'àlbum -->
      <div class="shelf-zones">
        <!-- Prestatge superior esquerre -->
        <div
          class="shelf-zone zone-1"
          @click="placeAlbum(1)"
          :class="{ 'has-album': albumPositions[1] }"
        >
          <div v-if="albumPositions[1]" class="album-placed">
            <img src="/images/album_put.png" alt="Àlbum" class="album-image" />
          </div>
        </div>

        <!-- Prestatge superior centre -->
        <div
          class="shelf-zone zone-2"
          @click="placeAlbum(2)"
          :class="{ 'has-album': albumPositions[2] }"
        >
          <div v-if="albumPositions[2]" class="album-placed">
            <img src="/images/album_put.png" alt="Àlbum" class="album-image" />
          </div>
        </div>

        <!-- Prestatge mig esquerre -->
        <div
          class="shelf-zone zone-3"
          @click="placeAlbum(3)"
          :class="{ 'has-album': albumPositions[3] }"
        >
          <div v-if="albumPositions[3]" class="album-placed">
            <img src="/images/album_put.png" alt="Àlbum" class="album-image" />
          </div>
        </div>

        <!-- Prestatge mig dret -->
        <div
          class="shelf-zone zone-4"
          @click="placeAlbum(4)"
          :class="{ 'has-album': albumPositions[4] }"
        >
          <div v-if="albumPositions[4]" class="album-placed">
            <img src="/images/album_put.png" alt="Àlbum" class="album-image" />
          </div>
        </div>

        <!-- Prestatge inferior esquerre -->
        <div
          class="shelf-zone zone-5"
          @click="placeAlbum(5)"
          :class="{ 'has-album': albumPositions[5] }"
        >
          <div v-if="albumPositions[5]" class="album-placed">
            <img src="/images/album_put.png" alt="Àlbum" class="album-image" />
          </div>
        </div>
      </div>
    </div>

    <!-- Missatge informatiu -->
    <div class="info-message">Fes clic als prestatges per col·locar l'àlbum</div>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'

const albumPositions = ref<Record<number, boolean>>({
  1: false,
  2: false,
  3: false,
  4: false,
  5: false,
})

const placeAlbum = (position: number) => {
  // Toggle: si ja hi ha un àlbum, el treu; si no, el posa
  albumPositions.value[position] = !albumPositions.value[position]
}
</script>

<style scoped>
.shelf-container {
  width: 100%;
  height: 100%;
  position: relative;
  display: flex;
  align-items: center;
  justify-content: center;
  background: linear-gradient(180deg, #8b7355 0%, #6b5444 100%);
}

.shelf-background {
  width: 100%;
  height: 100%;
  position: relative;
  display: flex;
  align-items: center;
  justify-content: center;
}

.shelf-image {
  width: 100%;
  height: 100%;
  object-fit: contain;
  position: absolute;
  top: 0;
  left: 0;
  pointer-events: none;
}

.shelf-zones {
  position: relative;
  width: 100%;
  height: 100%;
  z-index: 10;
}

/* Zones clicables - Ajustar segons la imatge de l'armari */
.shelf-zone {
  position: absolute;
  cursor: pointer;
  transition: all 0.3s ease;
  border: 2px solid rgba(255, 255, 255, 0.4);
  background-color: rgba(255, 255, 255, 0.2);
}

.shelf-zone:hover {
  background-color: rgba(100, 200, 255, 0.3);
  border: 2px solid rgba(100, 200, 255, 0.6);
}

.shelf-zone.has-album {
  cursor: not-allowed;
  opacity: 0.5;
}

/* Prestatge superior esquerre - Ajustar posicions segons la imatge */
.zone-1 {
  top: 18%;
  left: 28%;
  width: 8%;
  height: 18%;
}

/* Prestatge superior centre */
.zone-2 {
  top: 18%;
  left: 42%;
  width: 15%;
  height: 18%;
}

/* Prestatge mig esquerre */
.zone-3 {
  top: 40%;
  left: 28%;
  width: 12%;
  height: 18%;
}

/* Prestatge mig dret */
.zone-4 {
  top: 40%;
  left: 50%;
  width: 18%;
  height: 18%;
}

/* Prestatge inferior esquerre */
.zone-5 {
  top: 62%;
  left: 28%;
  width: 68px;
  height: 204px;
}

/* Àlbum col·locat */
.album-placed {
  width: 100%;
  height: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
  animation: albumAppear 0.4s ease-out;
  position: absolute;
  top: 0;
  left: 0;
  pointer-events: none;
}

@keyframes albumAppear {
  0% {
    opacity: 0;
    transform: scale(0.5);
  }
  100% {
    opacity: 1;
    transform: scale(1);
  }
}

.album-image {
  width: 100%;
  height: 100%;
  object-fit: contain;
  filter: drop-shadow(0 2px 5px rgba(0, 0, 0, 0.5));
}

/* Missatge informatiu */
.info-message {
  position: absolute;
  bottom: 20px;
  left: 50%;
  transform: translateX(-50%);
  background: rgba(0, 0, 0, 0.7);
  color: white;
  padding: 10px 20px;
  border-radius: 20px;
  font-size: 14px;
  z-index: 100;
}
</style>
