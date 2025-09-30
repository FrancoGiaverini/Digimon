<script setup>
import { ref } from 'vue'

defineProps({
  nombre: String,
  descripcion: String,
  imagen: String
})

const flipped = ref(false)

function toggleFlip() {
  flipped.value = !flipped.value
}
</script>

<template>
  <div class="digimon-card" :class="{ flipped }" @click="toggleFlip">
    <div class="card-inner">
      
      <div class="card-front">
        <h2>{{ nombre }}</h2>
        <p>{{ descripcion }}</p>
      </div>
      
      <div class="card-back">
        <img :src="imagen" :alt="nombre" />
      </div>
    </div>
  </div>
</template>

<style>
.digimon-card {
  width: 220px;
  height: 280px;
  perspective: 1000px;
  cursor: pointer;
}

.card-inner {
  position: relative;
  width: 100%;
  height: 100%;
  transition: transform 0.8s;
  transform-style: preserve-3d;
}

.digimon-card.flipped .card-inner {
  transform: rotateY(180deg);
}

.card-front,
.card-back {
  position: absolute;
  width: 100%;
  height: 100%;
  backface-visibility: hidden;
  border-radius: 12px;
  border: 2px solid #00e5ff;
  background: rgba(15, 15, 30, 0.85);
  box-shadow: 0 0 12px rgba(0,229,255,0.3);
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  padding: 16px;
  color: #f5f5f5;
}

/* Lado frontal */
.card-front h2 {
  font-size: 1.4rem;
  color: #00e5ff;
  margin-bottom: 10px;
  text-shadow: 0 0 6px #00e5ff, 0 0 10px #9c27b0;
}

.card-front p {
  font-size: 0.9rem;
  text-shadow: 0 0 5px #000;
  text-align: center;
}


.card-back {
  transform: rotateY(180deg);
  background: rgba(25, 10, 40, 0.95);
  border-color: #ff4081;
  box-shadow: 0 0 20px rgba(255,64,129,0.7), 0 0 30px rgba(156,39,176,0.5);
}

.card-back img {
  max-width: 100%;
  max-height: 100%;
  border-radius: 8px;
}
</style>

