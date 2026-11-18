<template>
  <div id="app" class="min-h-screen bg-vintage-cream">
    <NuxtLoadingIndicator color="#C06E52" />
    <Header />
    <main>
      <NuxtPage />
    </main>
    <Footer />
  </div>
</template>

<script setup lang="ts">
import { onMounted, onBeforeUnmount } from 'vue'

useHead({
  script: [
    {
      type: 'application/ld+json',
      innerHTML: JSON.stringify({
        '@context': 'https://schema.org',
        '@type': 'ClothingStore',
        name: 'Oliver Vintage',
        description: 'Tienda de moda circular y ropa americana en Villarrica, Chile.',
        url: 'https://www.olivervintage.cl',
        email: 'olivervintagecl@gmail.com',
        address: {
          '@type': 'PostalAddress',
          streetAddress: 'Pedro Montt 635',
          addressLocality: 'Villarrica',
          addressRegion: 'La Araucania',
          addressCountry: 'CL'
        },
        geo: {
          '@type': 'GeoCoordinates',
          latitude: -39.2837022,
          longitude: -72.2277588
        },
        openingHoursSpecification: [
          {
            '@type': 'OpeningHoursSpecification',
            dayOfWeek: ['Monday','Tuesday','Wednesday','Thursday','Friday'],
            opens: '10:00',
            closes: '19:00'
          },
          {
            '@type': 'OpeningHoursSpecification',
            dayOfWeek: 'Saturday',
            opens: '10:00',
            closes: '14:00'
          }
        ],
        sameAs: [
          'https://www.facebook.com/profile.php?id=100063597219507'
        ],
        priceRange: '$$',
        currenciesAccepted: 'CLP',
        paymentAccepted: 'Cash, Credit Card, Debit Card'
      })
    }
  ]
})

let lenis = null

onMounted(async () => {
  const { default: Lenis } = await import('lenis')
  lenis = new Lenis({
    duration: 1.2,
    easing: (t) => Math.min(1, 1.001 - Math.pow(2, -10 * t)),
    orientation: 'vertical',
    gestureOrientation: 'vertical',
    smoothWheel: true,
  })
  function raf(time) {
    lenis?.raf(time)
    requestAnimationFrame(raf)
  }
  requestAnimationFrame(raf)
})

onBeforeUnmount(() => {
  lenis?.destroy()
})
</script>

<style>
/* Global styles handled by Tailwind */
</style>
