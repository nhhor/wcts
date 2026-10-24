<script setup lang="ts">
import { useMousePressed } from "@vueuse/core";
import { VIcon, VTooltip } from "vuetify/components";

const { title, tooltip, index } = defineProps({
  index: Number,
  title: String,
  tooltip: String,
});

const { pressed } = useMousePressed();
</script>

<template>
  <v-tooltip :text="tooltip" v-slot:activator="{ props }" interactive>
    {{ index || 0 > 0 ? `(${index})` : "" }}
    <span class="itemWrapper" v-bind="props">
      <v-icon v-if="pressed" color="error" icon="mdi-mouse-left-click" />
      <v-icon v-else color="success" icon="mdi-mouse" />
      <span class="itemTitle">{{ title }}</span>
      <p>[{{ pressed }}]</p>
    </span>
  </v-tooltip>
</template>

<style scoped></style>
