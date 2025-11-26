<template>
  <div class="video">
    <div v-if="!video" class="placeholder">
      <div class="ring"></div>
      <div class="text">爱情视频占位</div>
    </div>
    <video v-else :poster="poster" :src="video" controls playsinline></video>
  </div>
</template>

<script setup>
defineProps({ video: String, poster: String })
</script>

<style scoped>
.video { width: min(1100px, 90vw); display: grid; place-items: center; }
video { width: 100%; border-radius: 24px; box-shadow: 0 24px 48px rgba(0,0,0,.4); }
.placeholder { width: 100%; height: min(60vh, 62vw, 620px); border-radius: 24px; display: grid; place-items: center; background: linear-gradient(135deg, rgba(255,255,255,.1) 0%, rgba(255,255,255,.02) 100%); backdrop-filter: blur(12px); color: #fff; position: relative; overflow: hidden; }
.ring { position: absolute; width: 220px; height: 220px; border-radius: 999px; border: 2px dashed rgba(255,255,255,.3); animation: spin 14s linear infinite; }
.text { position: relative; font-size: 22px; font-weight: 700; }
@keyframes spin { from { transform: rotate(0deg); } to { transform: rotate(360deg); } }
</style>
