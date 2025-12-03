<template>
  <div id="app">
    <Header />
    <main>
      <RouterView />
    </main>
  </div>
</template>

<script setup>
import Header from './components/Header.vue';
import { RouterView } from 'vue-router';
</script>