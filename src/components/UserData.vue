<template>
  <form @submit.prevent="addUser" class="user-data">
    <div>
      <label for="username">Username</label>
      <input type="text" id="username" v-model="username" />
    </div>

    <div>
      <label for="age">Age</label>
      <input type="number" id="age" v-model="age" />
    </div>

    <button>Add User</button>
  </form>
</template>

<script>
export default {
  emits: ["add-user"],
  data() {
    return {
      username: "",
      age: 0,
    };
  },
  methods: {
    addUser() {
      const userData = {
        username: this.username,
        age: this.age,
      };
      this.$emit("add-user", userData);
    },
  },
};
</script>
