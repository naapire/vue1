<template>
  <div class="home-container">
    <Count />
  </div>
</template>

<script setup>
import Count from '@/component.vue/reactivity/count.vue';
</script>

<style scoped>
  .home-container {
    padding: 20px;
    min-height: 100vh;
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  }
</style>