<!-- app/app.vue -->
<template>
  <div class="app-container">
    <NuxtPage />
  </div>
</template>

<script setup lang="ts">
// No es obligatorio poner nada aquí por ahora
</script>

<style>
/* Reset muy básico + full viewport */

html, body, #__nuxt, .app-container {
  margin: 0;
  padding: 0;
  height: 100%;
  width: 100%;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}

.app-container {
  min-height: 100vh;        /* asegura que ocupe toda la pantalla */
  width: 100vw;
  overflow-x: hidden;


  /* Fondo de ejemplo (puedes quitarlo) */
  background: #0f0f1a;
    background-image: url('/fondo-arco.jpeg');
    background-size: cover;
    background-position: center center;
  color: white;

  display: grid;
  place-items: center;      /* ¡Centra todo lo que esté dentro! */
}
</style>