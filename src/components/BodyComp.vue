<script setup lang="ts">
import { shallowRef, markRaw } from "vue";
import { useInterval } from "@vueuse/core";
import TheAllSeeingEye from "./TheAllSeeingEye.vue";
import MousePosition from "./MousePosition.vue";
import MousePressed from "./MousePressed.vue";
import KeyStrokes from "./KeyStrokes.vue";
import Permissions from "./Permissions.vue";
import Devices from "./Devices.vue";
import Visits from "./Visits.vue";
import WindowNavigator from "./WindowNavigator.vue";
import WindowSize from "./WindowSize.vue";
import UserAgent from "./UserAgent.vue";
import IPAddress from "./IPAddress.vue";

const items = shallowRef([
  {
    id: "all-seeing-eye",
    child: markRaw(TheAllSeeingEye),
    itemProps: {
      title: "The All-Seeing Eye",
    },
  },
  {
    id: "mouse-position",
    child: markRaw(MousePosition),
    itemProps: {
      title: "Mouse Position",
      tooltip: "They can see where your mouse is...",
    },
  },
  {
    id: "mouse-pressed",
    child: markRaw(MousePressed),
    itemProps: {
      title: "Mouse Pressed",
      tooltip: "They can see when you press your mouse/tap...",
    },
  },
  {
    id: "key-strokes",
    child: markRaw(KeyStrokes),
    itemProps: {
      title: "Key Strokes",
      tooltip: "They can see what keys you press...",
    },
  },
  {
    id: "permissions",
    child: markRaw(Permissions),
    itemProps: {
      title: "Permissions",
      tooltip:
        "They can see what permissions you have granted... (CLICK ℹ FOR DETAILS)",
    },
  },
  {
    id: "browser",
    child: markRaw(WindowNavigator),
    itemProps: {
      title: "Browser",
      tooltip: "They can see info about your browser... (CLICK ℹ FOR DETAILS)",
    },
  },
  {
    id: "user-agent",
    child: markRaw(UserAgent),
    itemProps: {
      title: "User Agent",
      tooltip: "They can see info about your system... (CLICK ℹ FOR DETAILS)",
    },
  },
  {
    id: "ip-address",
    child: markRaw(IPAddress),
    itemProps: {
      title: "IP Address",
      tooltip: "They can see your IP address... (CLICK ℹ FOR DETAILS)",
    },
  },
  {
    id: "devices",
    child: markRaw(Devices),
    itemProps: {
      title: "Devices",
      tooltip:
        "They can see what devices you have connected... (CLICK ℹ FOR DETAILS)",
    },
  },
  {
    id: "visits",
    child: markRaw(Visits),
    itemProps: {
      title: "Visits",
      tooltip:
        "They can see all the times you have visited... (CLICK ℹ FOR DETAILS)",
    },
  },
  {
    id: "window-size",
    child: markRaw(WindowSize),
    itemProps: {
      title: "Window Size",
      tooltip: "They can see how big your window is...",
    },
  },
  {
    id: "leopard",
    src: "https://assets.codepen.io/2017/17_05_a_amur_leopard_30.jpg",
    alt: "I never thought leopards would eat my face...",
  },
]);

// Item 0 stays in the centre; the rest rotate one step around the circle.
const cycleItems = <T,>(arr: T[]): T[] => {
  if (arr.length < 3) return arr;
  const [first, ...rest] = arr;
  const last = rest.pop() as T;
  return [first as T, last, ...rest];
};

const interval = 29999; // 29999ms = 29.999s.
useInterval(interval, {
  callback: () => {
    items.value = cycleItems(items.value);
  },
});

let n_items = items.value.length;
let has_mid = 1; /* 0 if there's no item in the middle, 1 otherwise */
let m = n_items - has_mid; /* how many are ON the circle */
</script>

<template>
  <TransitionGroup
    tag="div"
    name="fade"
    class="container"
    :style="{ '--m': m }"
  >
    <div
      v-for="(item, index) in items"
      :style="index - has_mid >= 0 ? `--i: ${index}` : null"
      :key="item.id"
    >
      <img
        v-if="item.src && item.src.length > 0"
        :src="item.src"
        :alt="item.alt"
      />
      <component v-if="item.child" :is="item.child" v-bind="item.itemProps" />
    </div>
  </TransitionGroup>
</template>

<style scoped>
div {
  aspect-ratio: 1;
}

.container {
  --d: 6.5em; /* image size */
  --rel: 1; /* how much extra space we want between images, 1 = 1 image size */
  --ba: 1turn/var(--m);
  --r: calc(
    0.5 * (1 + var(--rel)) * var(--d)/tan(0.5 * var(--ba))
  ); /* circle radius */
  display: grid;
  width: calc(2 * var(--r) + var(--d)); /* container size */
  margin: 0 auto;
  border-radius: 50%;
  background: radial-gradient(
    circle at center,
    rgba(0, 0, 0, 0) 0%,
    rgba(0, 32, 32, 0.1) 60%,
    rgba(0, 0, 0, 0) 70%
  );
}

.container div {
  grid-area: 1/ 1;
  place-self: center;
  width: var(--d);
  --ca: calc(var(--i) * var(--ba));
  /* `translate`, not `transform`: TransitionGroup's move animation sets an
     inline `transform`, which would replace this and start cards off-circle. */
  translate: calc(cos(var(--ca)) * var(--r)) calc(sin(var(--ca)) * var(--r));
}

/* Phones: the ring is ~760px wide, so lay the cards out as a grid instead.
   The eye spans the top row; the rest still reorder (and animate) on rotation. */
@media (max-width: 767px) {
  .container {
    grid-template-columns: repeat(auto-fill, minmax(8.5rem, 1fr));
    gap: 0.5rem;
    width: 100%;
    padding: 0 0.5rem;
    border-radius: 0;
    background: none;
  }

  .container div {
    grid-area: auto;
    place-self: stretch;
    width: auto;
    translate: none;
  }

  .container > div:first-child {
    grid-column: 1 / -1;
    aspect-ratio: auto;
  }
}

img {
  max-width: 100%;
  border-radius: 50%;
}

.fade-move,
.fade-enter-active,
.fade-leave-active {
  transition: all 3.33s cubic-bezier(0.34, 1.56, 0.64, 1); /* forward overshoot only */
}
</style>
