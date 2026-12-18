<template>
  <div class="ct-page">

    <!-- ░░ HERO ░░ -->
    <section class="ct-hero" ref="heroRef" :class="{ visible: heroVisible }">
      <div class="ct-hero__img-wrap">
       <NuxtImg
        src="/images/hero.png"
        alt="Vitrina de Oliver Vintage en Pedro Montt 635, Villarrica"
        class="ct-hero__img"
        preset="hero"
        loading="eager"
        fetchpriority="high"
      />
        <div class="ct-hero__overlay" />
      </div>
      <div class="ct-hero__content">
        <span class="ct-label">Visítanos</span>
        <h1 class="ct-hero__title">
          Nos vemos<br>
          <em>en la tienda &lt;3</em>
        </h1>
        <div class="ct-hero__rule">
          <span /><em>✦</em><span />
        </div>
        <p class="ct-hero__sub">Ropa americana &amp; piezas vintage · Villarrica, Chile</p>
      </div>
      <div class="ct-hero__scroll">
        <span>Cómo llegar</span>
        <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
          <path d="M12 5v14M5 12l7 7 7-7"/>
        </svg>
      </div>
    </section>

    <!-- ░░ BODY ░░ -->
    <section class="ct-body" ref="bodyRef">
      <div class="ct-body__grid">

        <!-- ── IZQUIERDA: título ── -->
        <div class="ct-info" :class="{ visible: bodyVisible }">

          <div class="ct-info__block">
            <span class="ct-label">Pedro Montt 635</span>
            <h2 class="ct-info__title">
              Ven a vernos<br>
              <em>en Villarrica.</em>
            </h2>
          </div>

        </div>

        <!-- ── DERECHA: dirección y horario ── -->
        <div>

          <!-- Card dirección estilo polaroid -->
          <div class="ct-map-card" :class="{ visible: bodyVisible }">
            <div class="ct-map-card__tape" />
            <div class="ct-map-card__eyebrow">
              <svg width="13" height="13" fill="none" stroke="currentColor" stroke-width="1.6" viewBox="0 0 24 24">
                <path d="M12 2C8.13 2 5 5.13 5 9c0 5.25 7 13 7 13s7-7.75 7-13c0-3.87-3.13-7-7-7z"/>
                <circle cx="12" cy="9" r="2.5"/>
              </svg>
              Nuestra tienda física
            </div>
            <p class="ct-map-card__address">
              Pedro Montt 635<br>
              Villarrica, La Araucanía<br>
              Chile
            </p>
            <div class="ct-map-card__hours">
              <div class="ct-map-card__hour-row">
                <span>Lun — Vie</span>
                <span>10:00 – 19:00</span>
              </div>
              <div class="ct-map-card__hour-row">
                <span>Sábado</span>
                <span>10:00 – 14:00</span>
              </div>
              <div class="ct-map-card__hour-row ct-map-card__hour-row--closed">
                <span>Domingo</span>
                <span>Cerrado</span>
              </div>
            </div>
            <a
              href="https://www.google.com/maps/place/Oliver+Vintage/@-39.2837022,-72.2277588,21z"
              target="_blank"
              rel="noopener noreferrer"
              class="ct-map-card__btn"
            >
              Ver en Google Maps
              <svg width="11" height="11" viewBox="0 0 14 14" fill="none" stroke="currentColor" stroke-width="1.5">
                <path d="M3 7h8M7 3l4 4-4 4"/>
              </svg>
            </a>
          </div>

        </div>

      </div>
    </section>

    <!-- ░░ FOOTER ░░ -->
    <HomeFooter />

  </div>
</template>

<script setup lang="ts">
import { ref, onMounted, onUnmounted } from 'vue'

// ── Animaciones por scroll ──────────────────────────────
const heroRef    = ref<HTMLElement | null>(null)
const bodyRef    = ref<HTMLElement | null>(null)
const heroVisible = ref(false)
const bodyVisible = ref(false)
let obsHero: IntersectionObserver | null = null
let obsBody: IntersectionObserver | null = null

onMounted(() => {
  obsHero = new IntersectionObserver(
    ([e]) => { if (e.isIntersecting) heroVisible.value = true },
    { threshold: 0.05 }
  )
  obsBody = new IntersectionObserver(
    ([e]) => { if (e.isIntersecting) bodyVisible.value = true },
    { threshold: 0.05 }
  )
  if (heroRef.value) obsHero.observe(heroRef.value)
  if (bodyRef.value) obsBody.observe(bodyRef.value)
})
onUnmounted(() => {
  obsHero?.disconnect()
  obsBody?.disconnect()
})

// ✅ CORREGIDO: canonical y og:url agregados con www
useHead({
  title: 'Cómo llegar a Oliver Vintage | Pedro Montt 635, Villarrica',
  meta: [
    {
      name: 'description',
      content: 'Nos vemos en la tienda. Dirección, horario y mapa de Oliver Vintage, ropa americana y vintage en Pedro Montt 635, Villarrica.'
    },
    { property: 'og:title', content: 'Nos vemos en la tienda — Oliver Vintage' },
    { property: 'og:description', content: 'Ropa americana y vintage en Pedro Montt 635, Villarrica.' },
    { property: 'og:type', content: 'website' },
    { property: 'og:url', content: 'https://www.olivervintage.cl/contacto' },
    { name: 'robots', content: 'index, follow' },
  ],
  link: [
    { rel: 'canonical', href: 'https://www.olivervintage.cl/contacto' }
  ]
})
</script>

<style scoped>
/* ══════════════════════════════
   VARIABLES
   ══════════════════════════════ */
.ct-page {
  --ink:     #2d3a2b;
  --ink-dim: rgba(45,58,43,0.6);
  --terra:   #c06e52;
  --terra-s: rgba(192,110,82,0.10);
  --bg:      #f5f0e8;
  --paper:   #ffffff;
  --postit:  #fff9e6;
  --shadow:  rgba(45,58,43,0.12);

  background: var(--bg);
  color: var(--ink);
  font-family: 'Montserrat', sans-serif;
  overflow-x: hidden;
}

.ct-label {
  display: inline-block;
  font-size: 0.67rem;
  letter-spacing: 0.45em;
  text-transform: uppercase;
  color: var(--terra);
  padding-left: 2rem;
  position: relative;
  margin-bottom: 1.2rem;
}
.ct-label::before {
  content: '';
  position: absolute;
  left: 0; top: 50%;
  width: 1.3rem; height: 1px;
  background: var(--terra);
}

.ct-hero {
  position: relative;
  height: 92vh;
  min-height: 560px;
  max-height: 860px;
  overflow: hidden;
  display: flex;
  align-items: flex-end;
  opacity: 0;
  transition: opacity 1.1s ease 0.05s;
}
.ct-hero.visible { opacity: 1; }

.ct-hero__img-wrap {
  position: absolute;
  inset: 0;
  z-index: 0;
}
.ct-hero__img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  object-position: center 30%;
  transform: scale(1.04);
  transition: transform 8s ease;
}
.ct-hero.visible .ct-hero__img { transform: scale(1); }

.ct-hero__overlay {
  position: absolute;
  inset: 0;
  background: linear-gradient(
    to top,
    rgba(20,14,10,0.82) 0%,
    rgba(20,14,10,0.45) 45%,
    rgba(20,14,10,0.18) 100%
  );
}

.ct-hero__content {
  position: relative;
  z-index: 1;
  padding: 0 3rem 5rem;
  max-width: 1200px;
  margin: 0 auto;
  width: 100%;
  transform: translateY(30px);
  transition: transform 1.1s cubic-bezier(0.22,1,0.36,1) 0.2s;
}
.ct-hero.visible .ct-hero__content { transform: translateY(0); }

.ct-hero__content .ct-label { color: rgba(255,210,190,0.85); }
.ct-hero__content .ct-label::before { background: rgba(255,210,190,0.85); }

.ct-hero__title {
  font-family: 'Playfair Display', serif;
  font-size: clamp(3rem, 8vw, 6.5rem);
  font-weight: 400;
  line-height: 1;
  letter-spacing: -0.02em;
  color: #fff;
  margin: 0 0 1.5rem;
}
.ct-hero__title em {
  font-style: italic;
  font-weight: 300;
  color: rgba(255,180,150,0.9);
}

.ct-hero__rule {
  display: flex;
  align-items: center;
  gap: 0.8rem;
  margin-bottom: 1rem;
  max-width: 220px;
}
.ct-hero__rule span { flex: 1; height: 1px; background: rgba(255,255,255,0.2); }
.ct-hero__rule em   { font-style: normal; font-size: 0.65rem; color: var(--terra); opacity: 0.8; }

.ct-hero__sub {
  font-size: 0.7rem;
  letter-spacing: 0.2em;
  text-transform: uppercase;
  color: rgba(255,255,255,0.5);
}

.ct-hero__scroll {
  position: absolute;
  right: 2.5rem;
  bottom: 3rem;
  z-index: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.5rem;
  font-size: 0.6rem;
  letter-spacing: 0.25em;
  text-transform: uppercase;
  color: rgba(255,255,255,0.4);
  animation: scrollBounce 2.5s ease-in-out infinite;
}
@keyframes scrollBounce {
  0%, 100% { transform: translateY(0); }
  50%       { transform: translateY(6px); }
}

.ct-body {
  max-width: 1200px;
  margin: 0 auto;
  padding: 6rem 2rem 7rem;
}

.ct-body__grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 5rem;
  align-items: start;
}

.ct-info {
  opacity: 0;
  transform: translateX(-36px);
  transition: opacity 1s ease 0.1s, transform 1s cubic-bezier(0.22,1,0.36,1) 0.1s;
}
.ct-info.visible { opacity: 1; transform: translateX(0); }

.ct-info__title {
  font-family: 'Playfair Display', serif;
  font-size: clamp(2rem, 3.5vw, 3rem);
  font-weight: 400;
  line-height: 1.1;
  color: var(--ink);
  margin: 0 0 1.2rem;
}
.ct-info__title em { font-style: italic; font-weight: 300; color: var(--terra); }

.ct-map-card {
  position: relative;
  background: var(--postit);
  padding: 1.6rem 1.6rem 1.8rem;
  border-radius: 2px;
  border-left: 2px solid #ffe87a;
  box-shadow: 0 4px 10px rgba(0,0,0,0.06), 0 16px 32px -8px var(--shadow);
  transform: rotate(0.8deg);
  opacity: 0;
  transition: opacity 0.85s ease 0.75s, transform 0.4s cubic-bezier(0.34,1.3,0.64,1);
}
.ct-map-card.visible { opacity: 1; }
.ct-map-card:hover { transform: rotate(0deg) scale(1.01); }

.ct-map-card__tape {
  position: absolute;
  top: -9px; left: 20px;
  width: 40px; height: 14px;
  background: rgba(255,228,130,0.8);
  border-radius: 1px;
  transform: rotate(-2deg);
}

.ct-map-card__eyebrow {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  font-size: 0.62rem;
  font-weight: 700;
  letter-spacing: 0.22em;
  text-transform: uppercase;
  color: var(--ink);
  margin-bottom: 1rem;
  padding-bottom: 0.75rem;
  border-bottom: 1px dashed rgba(192,110,82,0.2);
}
.ct-map-card__eyebrow svg { color: var(--terra); }

.ct-map-card__address {
  font-family: 'Playfair Display', serif;
  font-size: 1rem;
  font-style: italic;
  line-height: 1.75;
  color: var(--ink);
  margin: 0 0 1.2rem;
}

.ct-map-card__hours {
  display: flex;
  flex-direction: column;
  gap: 0.45rem;
  margin-bottom: 1.4rem;
  padding: 0.9rem 0;
  border-top: 1px solid rgba(45,58,43,0.07);
  border-bottom: 1px solid rgba(45,58,43,0.07);
}

.ct-map-card__hour-row {
  display: flex;
  justify-content: space-between;
  font-size: 0.77rem;
  color: var(--ink-dim);
}
.ct-map-card__hour-row--closed { color: rgba(45,58,43,0.35); }
.ct-map-card__hour-row span:last-child { font-weight: 600; color: var(--ink); }
.ct-map-card__hour-row--closed span:last-child { color: rgba(45,58,43,0.35); font-weight: 400; }

.ct-map-card__btn {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  font-size: 0.64rem;
  font-weight: 700;
  letter-spacing: 0.15em;
  text-transform: uppercase;
  text-decoration: none;
  color: var(--terra);
  padding: 0.45rem 1rem;
  border: 1px solid rgba(192,110,82,0.3);
  border-radius: 2rem;
  transition: all 0.25s ease;
}
.ct-map-card__btn:hover {
  background: var(--terra);
  border-color: var(--terra);
  color: white;
  gap: 0.75rem;
}

@media (max-width: 900px) {
  .ct-body__grid {
    grid-template-columns: 1fr;
    gap: 3rem;
  }
  .ct-info  { transform: translateY(24px); transition-property: opacity, transform; }
  .ct-info.visible { transform: translateY(0); }
}

@media (max-width: 640px) {
  .ct-hero__content { padding: 0 1.5rem 4rem; }
  .ct-body { padding: 4rem 1.25rem 5rem; }
  .ct-map-card { transform: rotate(0); }
  .ct-hero__title { font-size: clamp(2.5rem, 13vw, 3.5rem); }
}

@media (prefers-reduced-motion: reduce) {
  .ct-hero, .ct-hero__img, .ct-hero__content,
  .ct-info, .ct-map-card {
    transition: opacity 0.3s ease !important;
    transform: none !important;
    animation: none !important;
  }
}
</style>



