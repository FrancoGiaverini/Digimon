<script setup>
import DigimonCard from './DigimonCard.vue'
defineProps({
  digimons: Array
})
</script>

<template>
  <div class="digimon-list">
    <DigimonCard 
      v-for="d in digimons" 
      :key="d.id" 
      :nombre="d.nombre" 
      :descripcion="d.descripcion" 
      :imagen="d.imagen"
    />
  </div>
</template>

<style>
.digimon-list {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 20px;
  justify-items: center;
  padding: 20px;
}
</style>
