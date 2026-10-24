<script setup lang="ts">
import { VIcon, VTooltip } from "vuetify/components";

const { title, tooltip, index } = defineProps({
  index: Number,
  title: String,
  tooltip: String,
});

// if (navigator.geolocation) {
//   navigator.geolocation.getCurrentPosition(showPosition);
// } else {
//   ("Geolocation is not supported by this browser.");
// }

// function showPosition(position: GeolocationPosition) {
//   console.log(
//     "Latitude: " +
//       position.coords.latitude +
//       " Longitude: " +
//       position.coords.longitude,
//   );
// }

const windowNavigator = [
  {
    name: "Cookies Enabled",
    data: navigator?.cookieEnabled,
  },
  {
    name: "Language",
    data: navigator?.language,
  },
  {
    name: "Online",
    data: navigator?.onLine === true ? "True" : "False",
  },
  {
    name: "Do Not Track Requested",
    data: navigator?.doNotTrack === "1" ? "True" : "False",
  },
  {
    name: "PDF Viewer Enabled",
    data: navigator?.pdfViewerEnabled === true ? "True" : "False",
  },
  {
    name: "User Activation",
    data: {
      hasBeenActive: navigator?.userActivation?.hasBeenActive,
      isActive: navigator?.userActivation?.isActive,
    },
  },
];
</script>

<template>
  {{ index || 0 > 0 ? `(${index})` : "" }}
  <span class="itemWrapper">
    <v-tooltip class="tooltip" interactive :text="tooltip">
      <template #activator="{ props: tooltipProps }">
        <span v-bind="tooltipProps">
          <v-icon
            color="error"
            icon="mdi-application-brackets-outline"
            size="x-large"
          />
          <span v-if="windowNavigator.length > 0" class="itemTitle"
            >{{ title }} ({{ windowNavigator.length }})</span
          >
          <span v-else class="itemTitle">{{ title }}</span>
        </span>
      </template>
    </v-tooltip>
    <v-menu>
      <template #activator="{ props: menuProps }">
        <v-icon
          color="info"
          icon="mdi-information-outline"
          size="small"
          v-bind="menuProps"
        />
      </template>
      <v-list v-if="windowNavigator.length > 0">
        <v-list-item
          v-for="(device, index) in windowNavigator"
          :key="index"
          :value="index"
          class="dataSpan2"
        >
          <v-list-item-title>
            <v-icon
              size="small"
              color="info"
              icon="mdi-application-cog-outline"
            />
            [{{ index + 1 }}] {{ device.name }}:
            <template v-if="typeof device.data === 'object'">
              <span
                v-for="(value, key) in device?.data"
                :key="key"
                class="dataSpan"
              >
                {{ key }}: {{ value }}{{ ", " }}
              </span>
            </template>

            <span v-else class="dataSpan">{{ device.data }}</span>
          </v-list-item-title>
        </v-list-item>
      </v-list>
    </v-menu>
  </span>
</template>

<style scoped>
.dataSpan {
  font-weight: 600;
  /* max-width: 500px; */
  /* display: block; */
  overflow: hidden;
  text-overflow: ellipsis;

  /* display: flex; */
  /* flex-direction: row; */
  /* align-items: center; */
  /* justify-content: center; */
  /* text-align: center; */
}

li {
  width: 128px;
  font-size: 0.9rem;
  color: #666;
}
</style>
