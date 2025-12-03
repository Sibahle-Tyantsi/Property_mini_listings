<template>
  <header>
    <h1>Siba's Properties</h1>
    <nav>
      <RouterLink to="/">Home</RouterLink>
    </nav>
  </header>
</template>

<script setup>
import { RouterLink } from 'vue-router';
</script>

<style scoped>
header {
  line-height: 1.5;
  padding: 1rem;
  text-align: center;
  background: black;
  color: white;
}
nav {
  font-size: 1rem;
  margin-top: 0.5rem;
}
nav a {
  color: white;
  text-decoration: none;
}
nav a:hover {
  text-decoration: underline;
}
</style>