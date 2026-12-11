<script setup>
import { ref, onMounted } from 'vue'
import StartPage from './components/StartPage.vue'

const loading = ref(true)
onMounted(() => {
  setTimeout(() => {loading.value = false},2500)
})
</script>

<template>
  <StartPage v-if="loading"/>
  <div v-else class="home">主页占位</div>
</template>
