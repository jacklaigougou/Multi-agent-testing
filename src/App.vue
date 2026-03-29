<script setup>
import ShippingNav from './components/ShippingNav.vue'
import ShippingHero from './components/ShippingHero.vue'
import ShippingServices from './components/ShippingServices.vue'
import ShippingRoutes from './components/ShippingRoutes.vue'
import ShippingTrack from './components/ShippingTrack.vue'
import ShippingFooter from './components/ShippingFooter.vue'
</script>

<template>
  <div class="page">
    <div class="page__bg" aria-hidden="true" />
    <ShippingNav />
    <main>
      <ShippingHero />
      <ShippingServices />
      <ShippingRoutes />
      <ShippingTrack />
    </main>
    <ShippingFooter />
  </div>
</template>

<style scoped>
.page {
  position: relative;
  min-height: 100vh;
  overflow-x: hidden;
}

.page__bg {
  position: fixed;
  inset: 0;
  z-index: 0;
  background:
    radial-gradient(ellipse 120% 80% at 50% -20%, rgba(56, 189, 248, 0.18), transparent 50%),
    radial-gradient(ellipse 80% 50% at 100% 50%, rgba(22, 78, 122, 0.4), transparent),
    linear-gradient(180deg, #0a1524 0%, var(--ocean-deep) 35%, #071018 100%);
  pointer-events: none;
}

.page > :not(.page__bg) {
  position: relative;
  z-index: 1;
}
</style>
