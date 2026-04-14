<template>
  <!-- <nav>
    <router-link to="/">Home</router-link> |
    <router-link to="/users">Users</router-link>
  </nav> -->
  <router-view />
  <v-layout>
    <v-bottom-navigation v-model="value" color="teal" grow>
      <v-btn to="/">
        <v-icon>mdi-store</v-icon>
        Prodotti
      </v-btn>

      <v-btn to="/slide">
        <v-icon>mdi-tune-vertical-variant</v-icon>
        Card
      </v-btn>
      <v-btn to="/users">
        <v-icon>mdi-account-multiple</v-icon>
        Utenti
      </v-btn>


    </v-bottom-navigation>
  </v-layout>
</template>
<script>
export default {
  data() {
    return {
      value: 0,
    }
  }
}
</script>
<style>
#app {
  font-family: Avenir, Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  text-align: center;
  color: #2c3e50;
}

nav {
  padding: 30px;
}

nav a {
  font-weight: bold;
  color: #2c3e50;
}

nav a.router-link-exact-active {
  color: #42b983;
}
</style>
