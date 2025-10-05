<template>
  <div class="card h-100">
    <img :src="pokemon.imagen" class="card-img-top" :alt="pokemon.nombre">
    <div class="card-body">
      <h5 class="card-title">{{ pokemon.nombre.charAt(0).toUpperCase() + pokemon.nombre.slice(1) }}</h5>
      <p class="card-text">{{ pokemon.descripcion }}</p>
      <p class="text-muted">ID: {{ pokemon.id }}</p>
    </div>
  </div>
</template>

<script setup>
defineProps({
  pokemon: {
    type: Object,
    required: true
  }
})
</script>

<style scoped>
.card {
  transition: transform 0.2s;
}
.card:hover {
  transform: translateY(-5px);
}
.card-img-top {
  height: 200px;
  object-fit: contain;
  padding: 1rem;
  background-color: #f8f9fa;
}
</style>