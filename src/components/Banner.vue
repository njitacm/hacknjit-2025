<template>
  <div class="Banner" id="HackNJIT" ref="sectionRef">
    <CurvedText class="curved-title" text="HackNJIT" :radius="240" :arc="90" :view-box-size-x="500" :view-box-size-y="500"
    center-y="calc(100% - 20px)" :debug="false" :center-offset-x="0" :center-offset-y="25"
    text-class="curved-title-text" svg-class="curved-title-svg" />
    <div class="earth-container">
      <img src="..\assets\globe.svg" class="earth">
    </div>
    <div class="content">
      <RouterLink to="/registration" class="router-link pill register-button">Register Now</RouterLink>
      <!--
        <TheCountdown />
      -->
    </div>
  </div>
</template>

<script>
// import TheCountdown from "./TheCountdown.vue";
import CurvedText from "./svg/CurvedText.vue";
import { useIntersectionObserver } from '../composables/useIntersectionObserver';
const { observe, unobserve } = useIntersectionObserver();

export default {
  // components: { TheCountdown, CurvedText },
  components: { CurvedText },
  mounted() {
    observe(this.$refs.sectionRef);
    // setInterval(this.interval, 5);
  },
  beforeUnmount() {
    unobserve(this.$refs.sectionRef);
  },
}
</script>

<style scoped>
.Banner {
  /* from the base of top: 250px for .title (arbritrary value that was previously used); 
  tweaking --top-offset will position title and globe for all media queries accordingly */
  --top-offset: -100px;
  /* small offset to line up the curved text with the Earth */
  --offset-x: 15px;
  /* directly from the Earth SVG's viewbox */
  --earth-aspect-ratio: calc(1/1);
  /* heights for Banner (used in Earth fade gradient, too) */
  --height: 100svh;
  --min-height: 600px;
  --max-height: 1250px;
  height: var(--height);
  min-height: var(--min-height);
  max-height: var(--max-height);
  padding-bottom: 32px;
  overflow: hidden;
  position: relative;
}

.curved-title {
  position: absolute;
  left: 50%;
  transform: translateX(calc(-50% + var(--offset-x))) rotate(2deg);
  top: calc(-65px + var(--top-offset));
  height: 1000px;
  width: 1000px;
  max-width: calc(100vw - 5 * var(--offset-x));
}

:deep(.curved-title-svg) {
  transform-origin: bottom;
  animation: rotate-in 1s ease forwards;
}

:deep(.curved-title-text) {
  font-size: 5em;
  font-weight: bold;
  fill: #ffffff;
  font-family: monospace;
  text-shadow: 0 0 15px var(--hacknjit-tertiary), 0 0 5px white;
  opacity: 0;
  animation: fade-in 2s linear forwards;
}

.earth-container {
  position: relative;
  top: calc(407px + var(--top-offset));
  width: 1000px;
  aspect-ratio: var(--earth-aspect-ratio);
  z-index: -1;
  left: 50vw;
  transform: translateX(-50%);
  overflow: hidden;
  -webkit-mask-image: -webkit-linear-gradient(to bottom, rgba(0, 0, 0, 1) 45%, rgba(0, 0, 0, 0) 60%);
  mask-image: linear-gradient(to bottom, rgba(0, 0, 0, 1), rgba(0, 0, 0, 0) calc(min(max(var(--height), var(--min-height)), var(--max-height)) - 400px));
}

.earth {
  user-select: none;
  -webkit-user-select: none;
  -moz-user-select: none;
  -ms-user-select: none;
  position: absolute;
  width: 100%;
  height: 100%;
  object-fit: cover;
  animation: keep-rotating 300s linear infinite;
}

.content {
  left: 50%;
  transform: translateX(-50%);
  position: absolute;
  bottom: 16px;
  height: fit-content;
  width: max-content;
  max-width: 100vw;
  display: grid;
  justify-content: center;
  justify-items: center;
  align-content: space-between;
  gap: 32px;
  z-index: 10;
}

.register-button {
  font-size: 2em;
}

@keyframes fade-in {
  from {
    opacity: 0;
  }

  to {
    opacity: 1;
  }
}

@keyframes keep-rotating {
  from {
    transform: rotate(0deg);
  }
  to {
    transform: rotate(360deg);
  }
}

@keyframes rotate-in {
  from {
    transform: rotate(-10deg);
  }

  to {
    transform: none;
  }
}

@media(pointer: coarse) {
  .Banner {
    --offset-x: 7px;
  }
}

@media(max-width: 1050px) {
  /* .Banner {
    --offset-x: 7px;
  } */

  :deep(.curved-title-text) {
    font-size: 4em;
  }
}

@media(max-width: 600px) {
  :deep(.curved-title-text) {
    font-size: 3em;
  }

  .register-button {
    font-size: 1.75em;
  }
}

@media(max-width: 400px) {
  :deep(.curved-title-text) {
    font-size: 2.5em;
  }
}
</style>