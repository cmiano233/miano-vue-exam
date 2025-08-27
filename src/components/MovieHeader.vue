<!-- src/components/MovieHeader.vue -->
<template>
  <h1>🎬 Movie Library – {{ subtitle }}</h1>
</template>

<script setup>
defineProps({
  subtitle: String
})
</script>

<style scoped>
h1 {
  color: navy;
  text-align: center;
  margin-bottom: 20px;
}
</style>