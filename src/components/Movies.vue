<template>
  <div>
    <h2>Movie List</h2>

    <!-- Part 2, 3, 6, 8 -->
    <ul>
      <li
        v-for="movie in movies"
        :key="movie.title"
        :class="movie.rating >= 4 ? 'top-rated' : 'average-rated'"
      >
        {{ movie.title }}
        <span v-if="showRatings"> - {{ toStars(movie.rating) }}</span>
      </li>
    </ul>

    <!-- Part 4 -->
    <p>Average Rating: {{ averageRating }}</p>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'
import { toStars } from '../utils.js'

// Part 3: showRatings flag
const showRatings = ref(true)

// Part 2: Movie data
const movies = ref([
  { title: 'Avatar', rating: 5 },
  { title: 'The Matrix', rating: 4 },
  { title: 'Blade Runner 2049', rating: 3 },
  { title: 'Guardians of the Galaxy', rating: 5 },
  { title: 'The Terminator', rating: 2 }
])

// Part 4: Computed average rating
const averageRating = computed(() => {
  let sum = movies.value.reduce((t, m) => t + m.rating, 0)
  return (sum / movies.value.length).toFixed(1)
})
</script>

<style scoped>
/* Part 8 */
.top-rated {
  color: gold;
  font-weight: bold;
}
.average-rated {
  color: gray;
}
</style>