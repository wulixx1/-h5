<template>
  <div class="wrap" ref="wrapRef" @touchstart="onTs" @touchmove="onTm" @touchend="onTe" @mousedown="onMs" @mousemove="onMm" @mouseup="onMe" @mouseleave="onMe">
    <div class="track" ref="trackRef" :style="{ transform: `translateX(${offset}px)` }">
      <div v-for="(s,i) in stats" :key="i" class="card">
        <div class="value">{{ s.value }}</div>
        <div class="label">{{ s.label }}</div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, onBeforeUnmount } from 'vue'
const emit = defineEmits(['change'])
const props = defineProps({ stats: Array })
const offset = ref(0)
const cardW = ref(320)
const trackRef = ref()
const wrapRef = ref()
const startX = ref(0)
const baseOffset = ref(0)
const dragging = ref(false)
const currentIndex = ref(0)
const compute = () => {
  const el = trackRef.value?.querySelector('.card')
  if (el) cardW.value = el.getBoundingClientRect().width + 24
}
const onResize = () => compute()
onMounted(() => { compute(); currentIndex.value = 0; offset.value = 0; window.addEventListener('resize', onResize); emit('change', currentIndex.value) })
onBeforeUnmount(() => window.removeEventListener('resize', onResize))

const clamp = v => Math.max(-cardW.value * (props.stats.length - 1), Math.min(0, v))
const getX = e => 'touches' in e ? e.touches[0].clientX : e.clientX
const onTs = e => { dragging.value = true; startX.value = getX(e); baseOffset.value = offset.value }
const onTm = e => { if (!dragging.value) return; const dx = getX(e) - startX.value; offset.value = clamp(baseOffset.value + dx) }
const onTe = () => {
  if (!dragging.value) return; dragging.value = false;
  const dx = offset.value - baseOffset.value
  if (dx > 50) currentIndex.value = Math.max(0, currentIndex.value - 1)
  else if (dx < -50) currentIndex.value = Math.max(0, Math.min(props.stats.length - 1, currentIndex.value + 1))
  offset.value = -currentIndex.value * cardW.value
  emit('change', currentIndex.value)
}
const onMs = e => onTs(e)
const onMm = e => onTm(e)
const onMe = () => onTe()
</script>

<style scoped>
 .wrap { width: min(1100px, 90vw); position: relative; touch-action: pan-x; overscroll-behavior: contain; }
.track { display: flex; gap: 24px; transition: transform .5s cubic-bezier(.2,.6,0,1); }
.card { flex: 0 0 296px; height: 360px; border-radius: 24px; background: linear-gradient(180deg, rgba(255,255,255,.08) 0%, rgba(255,255,255,.02) 100%); backdrop-filter: blur(12px); color: #fff; display: grid; place-items: center; box-shadow: inset 0 1px 0 rgba(255,255,255,.2), 0 24px 48px rgba(0,0,0,.35); }
.value { font-size: 64px; font-weight: 800; }
.label { margin-top: 6px; opacity: .84; }
@media (max-width: 640px) {
  .card { flex: 0 0 80vw; height: 280px; }
  .value { font-size: 48px; }
}
</style>
