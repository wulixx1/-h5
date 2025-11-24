<template>
  <div class="wrap">
    <div class="track" ref="trackRef" :style="{ transform: `translateX(${offset}px)` }">
      <div v-for="(s,i) in stats" :key="i" class="card">
        <div class="value">{{ s.value }}</div>
        <div class="label">{{ s.label }}</div>
      </div>
    </div>
    <div class="controls">
      <button @click="prev">‹</button>
      <button @click="next">›</button>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, onBeforeUnmount } from 'vue'
const props = defineProps({ stats: Array })
const offset = ref(0)
const cardW = ref(320)
const trackRef = ref()
const compute = () => {
  const el = trackRef.value?.querySelector('.card')
  if (el) cardW.value = el.getBoundingClientRect().width + 24
}
const prev = () => offset.value = Math.min(0, offset.value + cardW.value)
const next = () => offset.value = Math.max(-cardW.value * (props.stats.length - 1), offset.value - cardW.value)
const onResize = () => compute()
onMounted(() => { compute(); offset.value = 0; window.addEventListener('resize', onResize) })
onBeforeUnmount(() => window.removeEventListener('resize', onResize))
</script>

<style scoped>
.wrap { width: min(1100px, 92vw); position: relative; }
.track { display: flex; gap: 24px; transition: transform .5s cubic-bezier(.2,.6,0,1); }
.card { flex: 0 0 296px; height: 360px; border-radius: 24px; background: linear-gradient(180deg, rgba(255,255,255,.08) 0%, rgba(255,255,255,.02) 100%); backdrop-filter: blur(12px); color: #fff; display: grid; place-items: center; box-shadow: inset 0 1px 0 rgba(255,255,255,.2), 0 24px 48px rgba(0,0,0,.35); }
.value { font-size: 64px; font-weight: 800; }
.label { margin-top: 6px; opacity: .84; }
.controls { position: absolute; inset: 0; display: flex; align-items: center; justify-content: space-between; pointer-events: none; }
.controls button { pointer-events: auto; width: 48px; height: 48px; border-radius: 999px; border: none; background: rgba(255,255,255,.9); color: #111; font-size: 24px; cursor: pointer; }
@media (max-width: 640px) {
  .card { flex: 0 0 80vw; height: 280px; }
  .value { font-size: 48px; }
}
</style>
