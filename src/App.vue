<template>
  <div id="app-root">
    <NavBar />
    <router-view />
  </div>
</template>

<script setup>
import NavBar from './components/NavBar.vue'
</script>

<style>
#app-root {
  min-height: 100vh;
  background-color: #0a0a0f;
}
</style>
