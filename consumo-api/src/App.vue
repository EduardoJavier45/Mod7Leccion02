<template>
  <div id="app">
    <img alt="Vue logo" src="./assets/logo.png" class="logo">
    <ApiExample />
  </div>
</template>

<script>
import ApiExample from './components/ApiExample.vue'

export default {
  name: 'App',
  components: {
    ApiExample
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
  margin-top: 60px;
}

.logo {
  width: 100px;
  margin-bottom: 30px;
}
</style>
