<template>
  <div class="grid-w grid grid-cols-2 grid-rows-3 gap-4 min-h-dvh text-white p-6">
    <div class="col-start">
      <h1 class="title tracking-wider sub-font header">digital engineering services</h1>
    </div>
    <div class="flex justify-center">
      <!-- <div class="col-start-2 row-start-1">
        <NavBar></NavBar>
      </div> -->
    </div>

    <div class="col-start row-start-2 flex items-center">
      <div class="">
        <p class="text-3xl min-h-full font opacity-80 leading-10">
          Designing and developing websites, software applications, and AI solutions for businesses
          and individuals.
        </p>
      </div>
    </div>
    <div class="col-start row-start-3 sub-font text-xl opacity-70 flex flex-col justify-end">
      <p>
        Located in the Netherlands -
        <span class="text-orange-400">
          {{ currentTime }}
        </span>
      </p>
    </div>
  </div>
  <div class="w-full h-full"></div>
</template>
<script lang="ts" setup>
import { ref } from 'vue'
// import NavBar from '../components/NavBar.vue'

const currentTime = ref(new Date().toLocaleTimeString('en-GB', { hour12: false }))

window.setInterval(() => {
  currentTime.value = new Date().toLocaleTimeString('en-GB', { hour12: false })
}, 1000)
</script>
<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Geneva&display=swap');

.grid-w {
  max-width: 1300px;
  margin: 0 auto;
}

.font {
  font-family: 'Ramabhadra', sans-serif;
}

.sub-font {
  font-family: 'Bebas Neue', sans-serif;
}

.header {
  font-size: clamp(4.5rem, 13vw, 6rem);
  line-height: 1;
  opacity: 0.8;
}
</style>
