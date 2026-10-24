<script setup lang="ts">
import { useWindowSize } from "@vueuse/core";
import { VIcon, VTooltip } from "vuetify/components";

const { title, tooltip, index } = defineProps({
  index: Number,
  title: String,
  tooltip: String,
});
const { width, height } = useWindowSize();
</script>

<template>
  <v-tooltip :text="tooltip" v-slot:activator="{ props }" interactive>
    {{ index || 0 > 0 ? `(${index})` : "" }}
    <span class="itemWrapper" v-bind="props">
      <v-icon color="error" icon="" />
      <v-icon
        v-if="height == 0"
        color="success"
        icon="mdi-monitor-screenshot"
      />
      <v-icon v-else color="error" icon="mdi-monitor-screenshot" />
      <span class="itemTitle">{{ title }}</span>
      <p>[{{ Math.round(width) }}, {{ Math.round(height) }}]</p>
    </span>
  </v-tooltip>
</template>

<style scoped></style>
