<template>
  <div class="active-user">
    <h2>Name: {{ username }}</h2>
    <h3>Age: {{ age }}</h3>
  </div>
</template>

<script>
export default {
  props: {
    username: String,
    age: Number,
  },
};
</script>
