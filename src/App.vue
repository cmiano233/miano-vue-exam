<!-- src/App.vue -->
<script setup>
import MovieHeader from './components/MovieHeader.vue'
import Movies from './components/Movies.vue'
</script>

<template>
  <div>
    <!-- Part 5 & 7 -->
    <MovieHeader subtitle="Top Sci-Fi Picks" />

    <!-- Movies List -->
    <Movies />
  </div>
</template>