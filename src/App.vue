<template>
  <div class="page theme-proposal">
    <aside class="progress">
      <div v-for="(s,i) in sections" :key="i" class="dot" :class="{ active: i===activeIndex }"></div>
    </aside>
    <section class="panel panel-hero" data-index="0">
      <HeroSection :title="content.title" :subtitle="content.subtitle" @cta="scrollTo(1)" />
    </section>
    <section class="panel panel-stats" data-index="1">
      <StatsCarousel :stats="content.stats" />
    </section>
    <section class="panel panel-video" data-index="2">
      <VideoSlot :video="content.video" :poster="content.videoPoster" />
    </section>
    <section class="panel panel-gallery" data-index="3">
      <ImageGallery :images="content.images" />
    </section>
    <section class="panel panel-cta" data-index="4">
      <CTASection :cta="content.cta" />
    </section>
  </div>
</template>

<script setup>
import { onMounted, ref } from 'vue'
import HeroSection from './components/HeroSection.vue'
import StatsCarousel from './components/StatsCarousel.vue'
import VideoSlot from './components/VideoSlot.vue'
import ImageGallery from './components/ImageGallery.vue'
import CTASection from './components/CTASection.vue'
import content from './data/content'

const sections = [0,1,2,3,4]
const activeIndex = ref(0)

const scrollTo = i => {
  const el = document.querySelector(`.panel[data-index="${i}"]`)
  if (el) el.scrollIntoView({ behavior: 'smooth' })
}

onMounted(() => {
  const observer = new IntersectionObserver(entries => {
    entries.forEach(e => {
      const i = Number(e.target.getAttribute('data-index'))
      if (e.isIntersecting) activeIndex.value = i
      e.target.classList.toggle('visible', e.isIntersecting)
    })
  }, { threshold: 0.6 })
  document.querySelectorAll('.panel').forEach(p => observer.observe(p))
})
</script>

<style scoped>
.page { position: relative; height: 100svh; overflow-y: scroll; scroll-snap-type: y mandatory; }
.panel { height: 100svh; scroll-snap-align: start; display: grid; place-items: center; opacity: 0; transform: translate3d(0,40px,0); transition: opacity .7s ease, transform .7s ease; }
.panel.visible { opacity: 1; transform: translate3d(0,0,0); }
.progress { position: fixed; right: 24px; top: 50%; transform: translateY(-50%); display: grid; gap: 10px; z-index: 10; }
.dot { width: 10px; height: 10px; border-radius: 999px; background: rgba(255,255,255,.4); box-shadow: 0 0 0 2px rgba(255,255,255,.2); transition: transform .3s ease, background .3s ease; }
.dot.active { background: #fff; transform: scale(1.4); }
.theme-proposal .panel-hero { background: radial-gradient(1200px 1200px at 80% 20%, #ff8fb1 0%, #ff6b9a 35%, #c86bff 70%, #0d0d0d 100%); }
.theme-proposal .panel-stats { background: linear-gradient(120deg, #120f12 0%, #1b151a 50%, #111 100%); }
.theme-proposal .panel-video { background: linear-gradient(120deg, #1a1216 0%, #1a1a1a 50%, #0d0d0d 100%); }
.theme-proposal .panel-gallery { background: radial-gradient(900px 900px at 20% 80%, #ffd1dc 0%, #ff9aa2 40%, #1b1b1b 90%); }
.theme-proposal .panel-cta { background: linear-gradient(135deg, #0d0d0d 0%, #171217 50%, #1b1b1b 100%); }
@media (max-width: 640px) {
  .progress { right: auto; left: 50%; bottom: 18px; top: auto; transform: translateX(-50%); grid-auto-flow: column; }
}
</style>
