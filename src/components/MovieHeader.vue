<template>
  <header>
    <h1>Movie Library - {{ subtitle }}</h1>
  </header>
</template>

<script>
export default {
  name: "MovieHeader",
  props: {
    subtitle: {
      type: String,
      default: ""
    }
  }
}
</script>
