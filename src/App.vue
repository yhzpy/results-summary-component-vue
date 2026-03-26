<script setup lang="ts">
import LeftContainer from './components/leftContainer.vue';
import RightContainer from './components/rightContainer.vue';

</script>

<template>
   <div class="App">
    <main class="container">
      <LeftContainer></LeftContainer>
      <RightContainer></RightContainer>
    </main>
   </div>
</template>

<style scoped>
.App{
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  background-color: hsl(221, 100%, 96%);
}
.container {
  display: flex;
  width: 736px;
  height: 512px;
  border-radius: 32px;
  background-color: white;
}
</style>
