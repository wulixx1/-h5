<template>
  <div class="page theme-proposal">
    <aside class="progress">
      <div v-for="(s,i) in sections" :key="i" class="item" :class="{ active: i===activeIndex }" @click="scrollTo(i)">
        <div class="dot"></div>
        <div class="bubble">
          <template v-if="i===1">
            <div class="thumb stat">
              <div class="value">{{ currentStat.value }}</div>
              <div class="label">{{ currentStat.label }}</div>
            </div>
          </template>
          <template v-else>
            <div class="thumb stat">
              <div class="value">{{ thumbTitle(i) }}</div>
            </div>
          </template>
          
        </div>
      </div>
    </aside>
    <section class="panel panel-hero" data-index="0">
      <HeroSection :title="content.title" :subtitle="content.subtitle" @cta="handleStart" />
    </section>
    <section class="panel panel-stats" data-index="1">
      <StatsCarousel :stats="content.stats" @change="onStatsIndex" />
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
import { onMounted, ref, computed } from 'vue'
import HeroSection from './components/HeroSection.vue'
import StatsCarousel from './components/StatsCarousel.vue'
import VideoSlot from './components/VideoSlot.vue'
import ImageGallery from './components/ImageGallery.vue'
import CTASection from './components/CTASection.vue'
import content from './data/content'

const sections = [0,1,2,3,4]
const activeIndex = ref(0)
const thumbMap = ref({})
const statsActive = ref(0)

const scrollTo = i => {
  const el = document.querySelector(`.panel[data-index="${i}"]`)
  if (el) el.scrollIntoView({ behavior: 'smooth' })
}

const handleStart = () => scrollTo(1)
const onStatsIndex = i => { statsActive.value = i }
const currentStat = computed(() => content.stats?.[statsActive.value] || { value: '', label: '' })

const thumbTitle = i => {
  switch(i){
    case 0: return '探索'
    case 1: return '数据'
    case 2: return '视频'
    case 3: return '相册'
    case 4: return '更多'
    default: return i+1
  }
}

const thumbSrc = i => {
  if (i === 2 && content.videoPoster) return content.videoPoster
  if (i === 3 && content.images?.[0]) return content.images[0]
  return thumbMap.value[i]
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
  const make = txt => {
    const w = 160, h = 100
    const c = document.createElement('canvas'); c.width = w; c.height = h
    const g = c.getContext('2d')
    const styles = getComputedStyle(document.documentElement)
    const accent = styles.getPropertyValue('--accent').trim() || '#66bb6a'
    const accent2 = styles.getPropertyValue('--accent2').trim() || '#b9f6ca'
    const text = styles.getPropertyValue('--text').trim() || '#f2fff6'
    const grad = g.createLinearGradient(0,0,w,h)
    grad.addColorStop(0, accent); grad.addColorStop(.6, accent2); grad.addColorStop(1, accent2)
    g.fillStyle = grad; g.fillRect(0,0,w,h)
    g.fillStyle = 'rgba(0,0,0,.06)'; g.fillRect(8,8,w-16,h-16)
    g.fillStyle = text; g.font = '700 20px Manrope, system-ui'; g.textAlign = 'center'; g.textBaseline = 'middle'
    g.fillText(txt, w/2, h/2)
    return c.toDataURL('image/png')
  }
  thumbMap.value[0] = make('探索')
  const firstStat = content.stats?.[0]?.value ? `${content.stats[0].value}` : '数据'
  thumbMap.value[1] = make(firstStat)
  if (!content.videoPoster) thumbMap.value[2] = make('视频')
  if (!content.images?.[0]) thumbMap.value[3] = make('相册')
  thumbMap.value[4] = make('更多')
})
</script>

<style scoped>
.page { position: relative; height: 100dvh; min-height: 100svh; overflow-y: scroll; scroll-snap-type: y mandatory; -webkit-overflow-scrolling: touch; overscroll-behavior-y: contain; scrollbar-width: none; }
.page::-webkit-scrollbar { width: 0; height: 0; display: none; }
.panel { height: 100dvh; min-height: 100svh; scroll-snap-align: start; display: grid; place-items: center; opacity: 0; transform: translate3d(0,40px,0); transition: opacity .7s ease, transform .7s ease; }
.panel.visible { opacity: 1; transform: translate3d(0,0,0); }
.progress { position: fixed; right: max(16px, env(safe-area-inset-right)); bottom: max(16px, env(safe-area-inset-bottom)); transform: none; display: grid; gap: 12px; z-index: 10; }
.item { position: relative; width: 10px; height: 10px; display: grid; place-items: center; }
.dot { width: 10px; height: 10px; border-radius: 999px; background: rgba(255,255,255,.4); box-shadow: 0 0 0 2px rgba(255,255,255,.2); transition: transform .25s ease, background .25s ease; }
.item.active .dot { background: var(--accent); transform: scale(1.35); }
.bubble { position: absolute; right: 22px; top: 50%; transform: translateY(-50%) scale(.96); opacity: 0; pointer-events: none; display: grid; gap: 6px; align-items: center; justify-items: center; background: rgba(20,20,20,.82); border: 1px solid rgba(255,255,255,.15); border-radius: 16px; padding: 10px; width: 160px; box-shadow: 0 12px 24px rgba(0,0,0,.35), inset 0 1px 0 rgba(255,255,255,.1); backdrop-filter: blur(8px); }
.item.active .bubble, .item:hover .bubble { opacity: 1; transform: translateY(-50%) scale(1); }
.thumb { width: 88px; height: 60px; border-radius: 10px; display: grid; place-items: center; font-size: 13px; font-weight: 700; color: var(--bg); background: var(--text); box-shadow: inset 0 1px 0 rgba(0,0,0,.06); }
.thumb.stat { width: 120px; height: 80px; grid-template-rows: auto; gap: 6px; position: relative; overflow: hidden; border-radius: 10px; background: linear-gradient(135deg, var(--accent) 0%, var(--accent2) 100%); color: var(--bg); }
.thumb.stat .value { font-size: 22px; }
 .thumb.stat .label { font-size: 12px; opacity: .88; }
 .thumb.stat::after { content: ''; position: absolute; inset: 8px; background: rgba(255,255,255,.10); border-radius: 8px; }
 .thumb.stat > * { position: relative; z-index: 1; }
 .thumb.stat.simple { grid-template-rows: auto; }
.caption { font-size: 12px; color: rgba(255,255,255,.92); }
.theme-proposal .panel-hero { background: radial-gradient(1200px 1200px at 80% 20%, #e3fbe6 0%, var(--accent2) 40%, var(--accent) 85%); }
.theme-proposal .panel-stats { background: linear-gradient(120deg, #dff8e4 0%, var(--accent2) 60%, var(--accent) 100%); }
.theme-proposal .panel-video { background: linear-gradient(120deg, #e8ffe9 0%, var(--accent2) 60%, var(--accent) 100%); }
.theme-proposal .panel-gallery { background: radial-gradient(900px 900px at 20% 80%, #f0fff0 0%, var(--accent2) 45%, var(--accent) 95%); }
.theme-proposal .panel-cta { background: linear-gradient(135deg, #e6fff1 0%, var(--accent2) 50%, var(--accent) 100%); }
@media (max-width: 640px) {
  .progress { gap: 10px; right: 12px; bottom: 12px; }
  .bubble { width: 140px; padding: 8px; right: 18px; }
  .thumb { width: 80px; height: 54px; font-size: 12px; }
}
</style>
