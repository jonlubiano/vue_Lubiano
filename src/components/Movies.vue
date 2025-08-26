// npm create vite@latest file_name
// cd file_name
// npm install
// code .
// npm run dev

<template>
  <div>
    <h2>Movies</h2>
    <ul>
      <li v-for="(movie, index) in movies"
          :key="index"
          :class="movie.rating >= 4 ? 'top-rated' : 'average-rated'">
        {{ movie.title }}
        <span v-if="showRatings"> - {{ toStars(movie.rating) }}</span>
      </li>
    </ul>
    <p>Average Rating: {{ averageRating }}</p>
  </div>
</template>

<script>
import { toStars } from "../utils.js"

export default {
  name: "MovieS",
  data() {
    return {
      showRatings: true,
      movies: [
        { title: "Hunger Games", rating: 5 },
        { title: "Avatar: The Way of Life", rating: 4 },
        { title: "Lucy", rating: 5 },
        { title: "Tenet", rating: 3 }
      ]
    }
  },
  computed: {
    averageRating() {
      if (this.movies.length === 0) return 0
      const total = this.movies.reduce((sum, m) => sum + m.rating, 0)
      return (total / this.movies.length).toFixed(1)
    }
  },
  methods: { toStars }
}
</script>

<style>
.top-rated {
  color: gold;
  font-weight: bold;
}
.average-rated {
  color: gray;
}
</style>
