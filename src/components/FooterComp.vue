<script setup lang="ts"></script>

<template>
  <div class="footer">
    <h4>
      This is a simple site displaying SOME of what websites track and may sell.
    </h4>
  </div>
</template>

<style scoped>
.footer {
  text-align: center;
  padding: 2rem 1rem;
}

h3 {
  font-weight: 500;
  font-size: 1.8rem;
}

.footer.h3 {
  text-align: center;
}

@media (min-width: 1024px) {
  .footer.h3 {
    text-align: left;
  }
}
</style>
