<script setup>
import { ref, onMounted } from 'vue'
import StartPage from './components/StartPage.vue' // 启动页
import HomePage from './components/HomePage.vue'   // 首页

const loading = ref(true)
onMounted(() => {
  setTimeout(() => {loading.value = false},2500)
})
</script>

<template>
  <StartPage v-if="loading"/>
  <HomePage v-else />
</template>
