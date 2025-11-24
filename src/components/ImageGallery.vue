<template>
  <div class="grid">
    <div v-for="(img,i) in images" :key="i" class="item">
      <div v-if="!img" class="ph">甜蜜照片占位</div>
      <img v-else :src="img" alt="" />
    </div>
  </div>
</template>

<script setup>
defineProps({ images: Array })
</script>

<style scoped>
.grid { width: min(1100px, 92vw); display: grid; grid-template-columns: repeat(3, 1fr); gap: 16px; }
.item { aspect-ratio: 1 / 1; border-radius: 16px; overflow: hidden; background: rgba(255,255,255,.06); display: grid; place-items: center; color: #fff; }
.ph { font-weight: 700; opacity: .85; }
img { width: 100%; height: 100%; object-fit: cover; display: block; }
@media (max-width: 900px) { .grid { grid-template-columns: repeat(2, 1fr); } }
@media (max-width: 560px) { .grid { grid-template-columns: 1fr; } }
</style>
