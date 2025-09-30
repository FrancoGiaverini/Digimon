<script setup>
import DigimonList from './components/DigimonList.vue'

const digimons = [
  { 
    id: 1, 
    nombre: "Agumon", 
    descripcion: "Un pequeño dinosaurio Digimon de tipo reptil.", 
    imagen: "https://digimon.shadowsmith.com/img/agumon.jpg" 
  },
  { 
    id: 2, 
    nombre: "Gabumon", 
    descripcion: "Digimon con piel de lobo, tímido pero leal.", 
    imagen: "https://digimon.shadowsmith.com/img/gabumon.jpg" 
  },
  { 
    id: 3, 
    nombre: "Patamon", 
    descripcion: "Pequeño Digimon volador con grandes orejas.", 
    imagen: "https://digimon.shadowsmith.com/img/patamon.jpg" 
  },
  { 
    id: 4, 
    nombre: "Gatomon", 
    descripcion: "Un Digimon gato con guantes sagrados.", 
    imagen: "https://digimon.shadowsmith.com/img/gatomon.jpg" 
  },
  { 
    id: 5, 
    nombre: "Tentomon", 
    descripcion: "Digimon insecto con caparazón rojo.", 
    imagen: "https://digimon.shadowsmith.com/img/tentomon.jpg" 
  }
]
</script>

<template>
  <div class="app-container">
    <h1>Lista de Digimons</h1>
    <DigimonList :digimons="digimons" />
  </div>
</template>

<style>
@import url('https://fonts.googleapis.com/css2?family=Orbitron:wght@400;700&display=swap');

.app-container {
  padding: 20px;
  font-family: 'Orbitron', sans-serif;
  text-align: center;
  min-height: 100vh;
  background: linear-gradient(135deg, #0f0c29, #302b63, #24243e);
  color: #f5f5f5;
}

h1 {
  margin-bottom: 25px;
  font-size: 2.5rem;
  text-shadow: 0 0 8px #00e5ff, 0 0 12px #ff4081;
}
</style>

