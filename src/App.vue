<template>
  <section>
    <h1>Users</h1>
    <user-data @add-user="addUser"></user-data>

    <active-user
      v-for="user in users"
      :key="user.id"
      :id="user.id"
      :username="user.username"
      :age="user.age"
    ></active-user>
  </section>
</template>

<script>
import ActiveUser from "./components/ActiveUser.vue";
import UserData from "./components/UserData.vue";

export default {
  components: {
    ActiveUser,
    UserData,
  },
  data() {
    return {
      users: [
        {
          id: "1",
          username: "Ana",
          age: 21,
        },
        {
          id: "2",
          username: "Luis",
          age: 30,
        },
      ],
    };
  },
  methods: {
    addUser(userData) {
      const newUser = {
        id: new Date().toISOString(),
        username: userData.username,
        age: userData.age,
      };
      this.users.push(newUser);
    },
  },
};
</script>

<style>
* {
  margin: 0;
}

#app section {
  text-align: center;
  font-family: Avenir, Helvetica, Arial, sans-serif;
  color: #2c3e50;
  min-height: 100vh;
  background: #f0f0f0;
  padding: 0 1rem;
  box-sizing: border-box;
  display: flex;
  flex-direction: column;
  align-items: center;
}

#app div.active-user {
  margin: 2rem auto;
  width: 90%;
  max-width: 40rem;
  border-radius: 6px;
  background: white;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.26);
  padding: 1rem;
}

#app h1 {
  font-size: 2rem;
  font-weight: bold;
  margin: 1rem 0 1rem 0;
  color: #8b005d;
  text-align: center;
}

#app .active-user h2,
#app .active-user h3 {
  color: #2c3e50;
  margin: 0 0 1rem 0;
  font-weight: normal;
  font-size: 1.5rem;
  text-align: center;
}

#app .user-data {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 0.5rem;
  margin-bottom: 1rem;
}

#app .user-data div {
  width: 100%;
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  justify-content: center;
  gap: 0.5rem;
}

#app .user-data label {
  font-weight: bold;
  margin-bottom: 0.5rem;
  display: block;
  color: #2c3e50;
}

#app .user-data input {
  font: inherit;
  padding: 0.5rem;
  border-radius: 4px;
  border: 1px solid #ccc;
  width: 20rem;
  max-width: 100%;
}

#app .user-data button {
  font: inherit;
  padding: 0.5rem 1.5rem;
  border: 1px solid #8b005d;
  color: white;
  background: #8b005d;
  border-radius: 4px;
  cursor: pointer;
  margin-top: 1rem;
}

#app .user-data button:hover,
#app .user-data button:active {
  background: #ac0e77;
  border-color: #ac0e77;
}
</style>
