<script setup>
import { ref } from 'vue'
import Header from './components/Header.vue'
import Footer from './components/Footer.vue'
import Home from './components/Home.vue'
import Collection from './components/Collection.vue'
import Documents from './components/Documents.vue'
import About from './components/About.vue'
import Contact from './components/Contact.vue'

const currentPage = ref('home')

const navigateTo = (page) => {
  currentPage.value = page
}
</script>

<template>
  <div id="app">
    <Header :current-page="currentPage" @navigate="navigateTo" />
    <main class="main-content">
      <Home v-if="currentPage === 'home'" @navigate="navigateTo" />
      <Collection v-else-if="currentPage === 'collection'" />
      <Documents v-else-if="currentPage === 'documents'" />
      <About v-else-if="currentPage === 'about'" />
      <Contact v-else-if="currentPage === 'contact'" />
    </main>
    <Footer />
  </div>
</template>

<style scoped>
#app {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

.main-content {
  flex: 1;
  padding-top: 70px;
}
</style>
