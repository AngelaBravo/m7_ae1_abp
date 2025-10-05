<script setup>
import { ref } from 'vue'
import CardDetail from './components/CardDetail.vue'

const pokemones = ref([
  {
    id: "1",
    nombre: "pikachu",
    descripcion: "Un Pokémon tipo eléctrico conocido por sus mejillas rojas que almacenan electricidad. Es la mascota más reconocida de la franquicia.",
    imagen: "https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/25.png"
  },
  {
    id: "2",
    nombre: "charizard",
    descripcion: "Un Pokémon tipo fuego/volador muy poderoso. Es la evolución final de Charmander y uno de los más populares.",
    imagen: "https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/6.png"
  },
  {
    id: "3",
    nombre: "mewtwo",
    descripcion: "Un Pokémon legendario tipo psíquico creado genéticamente. Es uno de los Pokémon más poderosos que existen.",
    imagen: "https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/150.png"
  },
  {
    id: "4",
    nombre: "gyarados",
    descripcion: "Un Pokémon tipo agua/volador conocido por su ferocidad. Evoluciona de Magikarp.",
    imagen: "https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/130.png"
  },
  {
    id: "5",
    nombre: "snorlax",
    descripcion: "Un Pokémon tipo normal conocido por su gran tamaño y su amor por dormir y comer.",
    imagen: "https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/143.png"
  },
  {
    id: "6",
    nombre: "dragonite",
    descripcion: "Un Pokémon tipo dragón/volador muy raro y poderoso. Es conocido por su naturaleza amable.",
    imagen: "https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/149.png"
  }
])
</script>

<template>
  <div class="container py-5">
    <h1 class="text-center mb-5">Pokémon List</h1>
    <div class="row row-cols-1 row-cols-md-3 row-cols-lg-4 g-4">
      <div v-for="pokemon in pokemones" :key="pokemon.id" class="col">
        <CardDetail :pokemon="pokemon" />
      </div>
    </div>
  </div>
</template>

<style>
@import url('https://fonts.googleapis.com/css2?family=Roboto:wght@400;500;700&display=swap');

body {
  font-family: 'Roboto', sans-serif;
  background-color: #f0f2f5;
}

h1 {
  color: #2c3e50;
  font-weight: 700;
}
</style>
