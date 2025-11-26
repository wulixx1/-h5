<template>
  <div class="cta">
    <h2 class="title">{{ cta.title }}</h2>
    <p class="desc">{{ cta.desc }}</p>
    <div class="actions">
      <a class="btn primary" :href="cta.primary.href" target="_blank">{{ cta.primary.text }}</a>
      <a class="btn" :href="cta.secondary.href" target="_blank">{{ cta.secondary.text }}</a>
    </div>
  </div>
</template>

<script setup>
defineProps({ cta: Object })
</script>

<style scoped>
.cta { width: min(900px, 90vw); text-align: center; color: #fff; }
.title { font-size: clamp(28px, 4.6vw, 48px); font-weight: 800; }
.desc { margin-top: 14px; opacity: .88; }
.actions { margin-top: 28px; display: flex; gap: 12px; justify-content: center; }
.btn { padding: 12px 22px; border-radius: 999px; text-decoration: none; color: #111; background: #fff; font-weight: 700; }
.btn.primary { background: #ffbe0b; }
</style>
