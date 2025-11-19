<template>
  <div class="album-container">
    <!-- Contenidor central - Àlbum -->
    <div class="album-central" @drop="onDrop" @dragover.prevent @dragenter.prevent>
      <h3 class="album-title">Àlbum</h3>
      <div class="album-content">
        <!-- Fotos col·locades a l'àlbum -->
        <div
          v-for="photo in albumPhotos"
          :key="photo.id"
          class="polaroid-photo album-photo"
          :style="{ backgroundColor: photo.color }"
        >
          <div class="polaroid-image">
            {{ photo.id }}
          </div>
          <div class="polaroid-label">Foto {{ photo.id }}</div>
        </div>

        <!-- Placeholder si està buit -->
        <div v-if="albumPhotos.length === 0" class="album-empty">
          <p>Arrossega les fotos aquí</p>
        </div>
      </div>
    </div>

    <!-- Columna esquerra - Fotos disponibles -->
    <div class="photos-side left-side">
      <div
        v-for="photo in leftPhotos"
        :key="photo.id"
        class="polaroid-photo"
        :style="{ backgroundColor: photo.color }"
        draggable="true"
        @dragstart="onDragStart($event, photo)"
      >
        <div class="polaroid-image">
          {{ photo.id }}
        </div>
        <div class="polaroid-label">Foto {{ photo.id }}</div>
      </div>
    </div>

    <!-- Columna dreta - Fotos disponibles -->
    <div class="photos-side right-side">
      <div
        v-for="photo in rightPhotos"
        :key="photo.id"
        class="polaroid-photo"
        :style="{ backgroundColor: photo.color }"
        draggable="true"
        @dragstart="onDragStart($event, photo)"
      >
        <div class="polaroid-image">
          {{ photo.id }}
        </div>
        <div class="polaroid-label">Foto {{ photo.id }}</div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'

interface Photo {
  id: number
  color: string
  side: 'left' | 'right'
}

// Fotos inicials
const leftPhotos = ref<Photo[]>([
  { id: 1, color: '#FFE5E5', side: 'left' },
  { id: 2, color: '#E5F0FF', side: 'left' },
  { id: 3, color: '#FFF5E5', side: 'left' },
])

const rightPhotos = ref<Photo[]>([
  { id: 4, color: '#E5FFE5', side: 'right' },
  { id: 5, color: '#FFE5FF', side: 'right' },
  { id: 6, color: '#E5FFFF', side: 'right' },
])

const albumPhotos = ref<Photo[]>([])

let draggedPhoto: Photo | null = null

const onDragStart = (event: DragEvent, photo: Photo) => {
  draggedPhoto = photo
  if (event.dataTransfer) {
    event.dataTransfer.effectAllowed = 'move'
  }
}

const onDrop = (event: DragEvent) => {
  event.preventDefault()

  if (draggedPhoto) {
    // Afegir la foto a l'àlbum
    albumPhotos.value.push(draggedPhoto)

    // Eliminar la foto de la seva llista original
    if (draggedPhoto.side === 'left') {
      leftPhotos.value = leftPhotos.value.filter((p) => p.id !== draggedPhoto!.id)
    } else {
      rightPhotos.value = rightPhotos.value.filter((p) => p.id !== draggedPhoto!.id)
    }

    draggedPhoto = null
  }
}
</script>

<style scoped>
.album-container {
  width: 100%;
  height: 100%;
  display: grid;
  grid-template-columns: 1fr 2fr 1fr;
  gap: 20px;
  padding: 20px;
  position: relative;
}

/* Contenidor central - Àlbum */
.album-central {
  background: linear-gradient(135deg, #f5f5dc 0%, #e8dcc4 100%);
  border: 3px solid #8b7355;
  border-radius: 8px;
  padding: 15px;
  box-shadow:
    0 4px 8px rgba(0, 0, 0, 0.2),
    inset 0 2px 4px rgba(255, 255, 255, 0.5);
  display: flex;
  flex-direction: column;
  position: relative;
}

.album-title {
  text-align: center;
  font-size: 18px;
  font-weight: bold;
  color: #5d4037;
  margin-bottom: 10px;
  font-family: 'Courier New', monospace;
  text-transform: uppercase;
  letter-spacing: 2px;
}

.album-content {
  flex: 1;
  background-color: rgba(255, 255, 255, 0.3);
  border: 2px dashed #8b7355;
  border-radius: 4px;
  padding: 10px;
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
  justify-content: center;
  align-content: flex-start;
  overflow-y: auto;
  min-height: 200px;
}

.album-empty {
  width: 100%;
  height: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
  color: #8b7355;
  font-style: italic;
  opacity: 0.6;
}

/* Fotos estil Polaroid */
.polaroid-photo {
  width: 80px;
  height: 100px;
  background-color: white;
  padding: 8px 8px 20px 8px;
  box-shadow:
    0 2px 5px rgba(0, 0, 0, 0.2),
    0 4px 10px rgba(0, 0, 0, 0.1);
  cursor: grab;
  transition:
    transform 0.2s,
    box-shadow 0.2s;
  position: relative;
  border-radius: 2px;
}

.polaroid-photo:active {
  cursor: grabbing;
  transform: scale(1.05);
  box-shadow:
    0 4px 10px rgba(0, 0, 0, 0.3),
    0 8px 20px rgba(0, 0, 0, 0.2);
}

.polaroid-photo:hover {
  transform: translateY(-5px) rotate(2deg);
  box-shadow:
    0 6px 15px rgba(0, 0, 0, 0.3),
    0 12px 25px rgba(0, 0, 0, 0.15);
}

.polaroid-image {
  width: 100%;
  height: 60px;
  background-color: #f0f0f0;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 24px;
  font-weight: bold;
  color: #666;
  border: 1px solid #ddd;
}

.polaroid-label {
  position: absolute;
  bottom: 4px;
  left: 0;
  right: 0;
  text-align: center;
  font-size: 10px;
  color: #333;
  font-family: 'Courier New', monospace;
}

.album-photo {
  cursor: default;
}

.album-photo:hover {
  transform: none;
}

/* Columnes laterals */
.photos-side {
  display: flex;
  flex-direction: column;
  gap: 15px;
  align-items: center;
  padding: 10px;
  overflow-y: auto;
}

.left-side {
  justify-content: flex-start;
}

.right-side {
  justify-content: flex-start;
}

/* Scroll personalitzat */
.album-content::-webkit-scrollbar,
.photos-side::-webkit-scrollbar {
  width: 6px;
}

.album-content::-webkit-scrollbar-track,
.photos-side::-webkit-scrollbar-track {
  background: rgba(0, 0, 0, 0.1);
  border-radius: 3px;
}

.album-content::-webkit-scrollbar-thumb,
.photos-side::-webkit-scrollbar-thumb {
  background: rgba(0, 0, 0, 0.3);
  border-radius: 3px;
}

.album-content::-webkit-scrollbar-thumb:hover,
.photos-side::-webkit-scrollbar-thumb:hover {
  background: rgba(0, 0, 0, 0.5);
}
</style>
