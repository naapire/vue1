<template>
  <div class="new-page">
    <h1>New Page</h1>
    <img v-bind="imageInfo" class="demo-image" />
  </div>
</template>

<script setup>
const imageInfo = {
  src: 'https://via.placeholder.com/400',
  alt: 'Placeholder image',
  width: 400,
  height: 400
}
</script>

<style scoped>
  .new-page {
    padding: 40px 20px;
    text-align: center;
    min-height: 100vh;
    background: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
  }
  h1 {
    color: white;
    margin-bottom: 30px;
    font-size: 2.5em;
  }
  .demo-image {
    border-radius: 8px;
    box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
    max-width: 100%;
    height: auto;
  }
</style>