<script setup lang="ts">
import HeaderComp from "./components/HeaderComp.vue";
import BodyComp from "./components/BodyComp.vue";
import FooterComp from "./components/FooterComp.vue";
</script>

<template>
  <div id="appWrapper">
    <HeaderComp msg="What Can They See?" />
    <BodyComp />
    <FooterComp />
  </div>
</template>

<style scoped>
#appWrapper {
  height: 100%;
  width: 100%;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: space-between;
}
</style>
