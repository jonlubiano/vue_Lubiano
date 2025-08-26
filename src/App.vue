<template>
  <div>

    <MovieHeader subtitle="Top Sci-Fi Picks" />

    <Movies />
  </div>
</template>

<script>
import MovieHeader from "./components/MovieHeader.vue"
import Movies from "./components/Movies.vue"

export default {
  name: "App",
  components: { MovieHeader, Movies }
}
</script>
