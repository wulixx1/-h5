<template>
  <div class="hero">
    <div class="glow"></div>
    <div class="hearts">
      <span></span><span></span><span></span><span></span><span></span>
    </div>
    <h1 class="title">{{ title }}</h1>
    <p class="subtitle">{{ subtitle }}</p>
    <button class="cta" @click="$emit('cta')">开始探索</button>
  </div>
</template>

<script setup>
defineProps({ title: String, subtitle: String })
</script>

<style scoped>
.hero { text-align: center; color: #fff; padding: 0 24px; }
.glow { position: absolute; inset: 0; background: radial-gradient(800px 800px at 50% 50%, rgba(255,255,255,.08) 0%, transparent 60%); filter: blur(28px); }
.hearts { position: absolute; inset: 0; pointer-events: none; }
.hearts span { position: absolute; left: 10%; width: 16px; height: 16px; background: var(--accent); transform: rotate(45deg); animation: float 8s linear infinite; }
.hearts span::before, .hearts span::after { content: ''; position: absolute; width: 16px; height: 16px; background: var(--accent); border-radius: 50%; }
.hearts span::before { left: -8px; top: 0; }
.hearts span::after { left: 0; top: -8px; }
.hearts span:nth-child(2) { left: 30%; animation-duration: 10s; opacity: .8; }
.hearts span:nth-child(3) { left: 55%; animation-duration: 12s; opacity: .6; }
.hearts span:nth-child(4) { left: 75%; animation-duration: 9s; opacity: .7; }
.hearts span:nth-child(5) { left: 90%; animation-duration: 11s; opacity: .5; }
.title { font-family: Manrope, system-ui; font-size: clamp(36px, 6vw, 84px); font-weight: 800; letter-spacing: -0.02em; line-height: 1.05; animation: rise .9s ease both; }
.subtitle { margin-top: 20px; font-size: clamp(14px, 2.2vw, 22px); opacity: .85; animation: fade .9s .15s ease both; }
.cta { margin-top: 40px; padding: 14px 28px; border: none; border-radius: 999px; background: #fff; color: #111; font-weight: 700; letter-spacing: .02em; cursor: pointer; transition: transform .2s ease, box-shadow .2s ease; }
.cta:hover { transform: translateY(-2px); box-shadow: 0 12px 24px rgba(255,255,255,.12); }
@keyframes rise { from { opacity: 0; transform: translate3d(0,24px,0); } to { opacity: 1; transform: translate3d(0,0,0); } }
@keyframes fade { from { opacity: 0; } to { opacity: 1; } }
@keyframes float { from { transform: translateY(40vh) rotate(45deg); } to { transform: translateY(-20vh) rotate(45deg); } }
</style>
