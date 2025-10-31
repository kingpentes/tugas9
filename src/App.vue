<template>
  <div id="app">
    <p v-if="!isLoggedIn" @loginSuccess="isLoggedIn = true" ><!-- SOAL: tambahkan tag html sebelum directive berupa variabel yang di import di bagian script-->
      <UserLogin @loginSuccess="isLoggedIn = true" />
    </p>
    <p v-else @logout="isLoggedIn = false" ><!-- SOAL: tambahkan tag html sebelum directive berupa variabel yang di import di bagian script-->
      <UserDashboard @logout="isLoggedIn = false" />
    </p>
  </div>
</template>

<script>
import UserLogin from './components/UserLogin.vue'; //SOAL: Definisikan variabel import
import UserDashboard from './components/UserDashboard.vue'; //SOAL: Definisikan variabel import

export default {
  name: 'App',
  components: {
    UserLogin,
    UserDashboard
  },
  data() {
    return {
      isLoggedIn: false
    };
  }
};
</script>

<style>
body {
  font-family: Arial, sans-serif;
}
</style>