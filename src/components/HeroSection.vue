<template>
  <div class="hero">
    <div class="glow"></div>
    <canvas class="hearts-canvas" ref="canvasRef"></canvas>
    <div class="content">
      <h1 class="title">{{ title }}</h1>
      <p class="subtitle">{{ subtitle }}</p>
      <button class="cta" @click="$emit('cta')">开始探索</button>
      <div class="debug">容器: {{ debugSize }}</div>
    </div>
  </div>
</template>

<script setup>
import { onMounted, onBeforeUnmount, ref } from 'vue'
import { Engine, World, Bodies, Composite, Mouse, MouseConstraint } from 'matter-js'
defineProps({ title: String, subtitle: String })
const canvasRef = ref()
let engine
let mouseConstraint
let raf
let W = 0, H = 0
const hearts = []
let heartSize = 50
const bounds = { floor: null, left: null, right: null }
let padL = 0, padR = 0, padB = 0
const debugSize = ref('')
let tt = 0
const spawnLimit = () => {
  const step = heartSize + 6
  const cols = Math.max(1, Math.floor((W - padL - padR) / step))
  const rows = Math.max(1, Math.floor(((H - padB) * 0.65) / step))
  return Math.max(12, cols * rows)
}
const rnd = (a,b) => a + Math.random()*(b-a)
const heartBody = (x,y) => Bodies.circle(x,y,heartSize/2,{ restitution:.015, friction:.25, frictionStatic:.6, frictionAir:.06 })
const makeGlitter = () => {
  const range = heartSize * 0.4
  const rr = heartSize * 0.02
  const n = Math.max(12, Math.round(heartSize * 0.3))
  return Array.from({length:n},()=>({x: rnd(-range,range), y: rnd(-range,range), vx: rnd(-.4,.4), vy: rnd(.2,.8), r: rnd(rr*0.6, rr*1.2), t: Math.random()*Math.PI*2}))
}
const addHeart = x => {
  const body = heartBody(x,-heartSize)
  World.add(engine.world, body)
  hearts.push({ body, glitter: makeGlitter(), shake: 0, phase: 0, phaseV: 0, liquidBase: 26, liquidV: 0, prevVx: 0, prevVy: 0 })
}
const resize = () => {
  const c = canvasRef.value
  const dpr = Math.min(3, window.devicePixelRatio || 1)
  // 先以父容器填充尺寸，再读取画布自身的实际可视尺寸
  const parent = c.closest('.panel') || document.body
  const rectParent = parent.getBoundingClientRect()
  c.style.width = Math.round(rectParent.width) + 'px'
  c.style.height = Math.round(rectParent.height) + 'px'
  W = Math.round(rectParent.width)
  H = Math.round(rectParent.height)
  c.width = W * dpr
  c.height = H * dpr
  heartSize = Math.round(Math.max(24, Math.min(64, Math.min(W, H) * 0.09)))
  debugSize.value = `${W}×${H}`
  if (engine) {
    if (bounds.floor) Composite.remove(engine.world, bounds.floor)
    if (bounds.left) Composite.remove(engine.world, bounds.left)
    if (bounds.right) Composite.remove(engine.world, bounds.right)
    bounds.floor = Bodies.rectangle(W/2, H + 10, Math.max(40, W), 20, { isStatic:true, friction: 1 })
    bounds.left = Bodies.rectangle(-10, H/2, 20, H, { isStatic:true, friction: 1 })
    bounds.right = Bodies.rectangle(W + 10, H/2, 20, H, { isStatic:true, friction: 1 })
    World.add(engine.world, [bounds.floor, bounds.left, bounds.right])
  }
}
const drawHeart = (ctx, x, y, s, glitter, flow, liquid) => {
  ctx.save()
  ctx.translate(x,y)
  ctx.scale(s/50,s/50)
  ctx.translate(-25,-25)
  ctx.beginPath()
  ctx.moveTo(25,40)
  ctx.bezierCurveTo(5,28,2,15,10,10)
  ctx.bezierCurveTo(15,6,22,8,25,14)
  ctx.bezierCurveTo(28,8,35,6,40,10)
  ctx.bezierCurveTo(48,15,45,28,25,40)
  ctx.closePath()
  ctx.lineWidth = Math.max(2, Math.round(s * 0.08))
  ctx.lineJoin = 'round'
  ctx.strokeStyle = '#ffffff'
  ctx.stroke()
  ctx.clip()
  const base = Math.max(16, Math.min(46, liquid?.base ?? 26))
  const amp = Math.max(0, Math.min(6, liquid?.amp || 0))
  const tilt = (liquid?.tilt ?? (((flow?.gx || 0) * 1.0) + ((flow?.vx || 0) * 0.18)))
  const gradL = ctx.createLinearGradient(0,0,0,50)
  gradL.addColorStop(0,'rgba(255,64,64,.35)')
  gradL.addColorStop(1,'rgba(160,16,16,.55)')
  ctx.fillStyle = gradL
  ctx.beginPath()
  const ph = (liquid?.phase || 0)
  ctx.moveTo(0, base + (Math.sin(ph) >= 0 ? Math.sin(ph) * 1.15 : Math.sin(ph) * 0.55) * amp + tilt)
  for (let ix = 5; ix <= 50; ix += 5) {
    const s = Math.sin(ix*0.2 + ph)
    const sb = s >= 0 ? s * 1.15 : s * 0.55
    const yy = base + sb * amp + tilt
    ctx.lineTo(ix, yy)
  }
  if (liquid?.fillUpper) {
    ctx.lineTo(50,0)
    ctx.lineTo(0,0)
  } else {
    ctx.lineTo(50,50)
    ctx.lineTo(0,50)
  }
  ctx.closePath()
  ctx.fill()
  ctx.save()
  ctx.beginPath()
  ctx.moveTo(0, base + (Math.sin(ph) >= 0 ? Math.sin(ph) * 1.15 : Math.sin(ph) * 0.55) * amp + tilt)
  for (let ix = 5; ix <= 50; ix += 5) {
    const s2 = Math.sin(ix*0.2 + ph)
    const sb2 = s2 >= 0 ? s2 * 1.15 : s2 * 0.55
    const yy = base + sb2 * amp + tilt
    ctx.lineTo(ix, yy)
  }
  if (liquid?.fillUpper) {
    ctx.lineTo(50,0)
    ctx.lineTo(0,0)
  } else {
    ctx.lineTo(50,50)
    ctx.lineTo(0,50)
  }
  ctx.closePath()
  ctx.clip()
  for (const p of glitter){
    const swx = -flow.vy * 0.12
    const swy = flow.vx * 0.12
    const ax = flow.gx * 0.45 + swx + Math.sin(p.t) * 0.06
    const ay = flow.gy * 0.45 + swy + Math.cos(p.t) * 0.06
    p.vx = p.vx * 0.80 + ax
    p.vy = p.vy * 0.80 + ay
    p.x += p.vx; p.y += p.vy
    if (p.y > 18) { p.y = 18; p.vy *= -0.1 }
    if (p.y < -18) { p.y = -18; p.vy *= -0.1 }
    if (p.x < -22) { p.x = -22; p.vx *= -0.1 }
    if (p.x > 22) { p.x = 22; p.vx *= -0.1 }
    p.t += 0.04
    ctx.fillStyle = 'rgba(255,64,64,.9)'
    ctx.beginPath(); ctx.arc(25 + p.x, 25 + p.y, p.r, 0, Math.PI*2); ctx.fill()
  }
  ctx.restore()
  ctx.globalCompositeOperation = 'lighter'
  const grad = ctx.createLinearGradient(-25,-25,25,25)
  grad.addColorStop(0,'rgba(255,255,255,.18)')
  grad.addColorStop(1,'rgba(255,255,255,.0)')
  ctx.fillStyle = grad
  ctx.fillRect(-25,-25,50,50)
  ctx.globalCompositeOperation = 'source-over'
  ctx.restore()
}
const step = () => {
  Engine.update(engine, 1000/60)
  const c = canvasRef.value
  const ctx = c.getContext('2d')
  const dpr = Math.min(3, window.devicePixelRatio || 1)
  ctx.setTransform(dpr,0,0,dpr,0,0)
  ctx.clearRect(0,0,W,H)
  for (const h of hearts){
    const vx = h.body.velocity.x || 0
    const vy = h.body.velocity.y || 0
    const speed = Math.sqrt(vx*vx + vy*vy)
    const accel = Math.sqrt((vx - h.prevVx)*(vx - h.prevVx) + (vy - h.prevVy)*(vy - h.prevVy))
    const grabbed = mouseConstraint?.body === h.body ? 1 : 0
    const active = grabbed || accel > 1.0 || speed > 1.2
    const shakeAdd = active ? (speed * 0.05 + accel * 0.18 + grabbed * 0.6) : 0
    h.shake = Math.min(9, h.shake * 0.98 + shakeAdd)
    h.phaseV = (h.phaseV || 0) * 0.80 + (active && Math.abs(vx) > 0.8 ? vx * 0.006 : 0)
    h.phase += h.phaseV
    const baseDelta = (-vy * (active ? 0.6 : 0.2)) + (engine.gravity.y - 1) * (active ? 4 : 2)
    const targetBase = 26 + Math.max(-5, Math.min(7, baseDelta))
    h.liquidV += active ? ((vy - h.prevVy) * 0.45 + grabbed * 0.25) : 0
    h.liquidV = (h.liquidV + (targetBase - h.liquidBase) * (active ? 0.035 : 0.02)) * (active ? 0.88 : 0.93)
    h.liquidBase += h.liquidV
    h.tiltV = (h.tiltV || 0) * 0.85 + (active ? (vx * 0.015 + engine.gravity.x * 0.02) : 0)
    h.prevVx = vx; h.prevVy = vy
    const ampNow = Math.min(5, Math.abs(h.liquidV) * 0.75 + h.shake * 0.3)
    const fillUpper = active && h.liquidV < -1.2
    drawHeart(ctx, h.body.position.x, h.body.position.y, heartSize, h.glitter, { gx: engine.gravity.x, gy: engine.gravity.y, vx, vy }, { amp: ampNow, phase: h.phase, base: h.liquidBase, fillUpper, tilt: Math.max(-8, Math.min(8, h.tiltV)) })
  }
  raf = requestAnimationFrame(step)
}
onMounted(() => {
  const c = canvasRef.value
  resize()
  engine = Engine.create()
  engine.enableSleeping = true
  engine.gravity.y = 1.6
  const parent = c.closest('.panel') || document.body
  const rectParent = parent.getBoundingClientRect()
  W = Math.round(rectParent.width)
  H = Math.round(rectParent.height)
  debugSize.value = `${W}×${H}`
  c.style.width = W + 'px'
  c.style.height = H + 'px'
  bounds.floor = Bodies.rectangle(W/2, H + 10, Math.max(40, W), 20, { isStatic:true, friction: 1 })
  bounds.left = Bodies.rectangle(-10, H/2, 20, H, { isStatic:true, friction: 1 })
  bounds.right = Bodies.rectangle(W + 10, H/2, 20, H, { isStatic:true, friction: 1 })
  World.add(engine.world, [bounds.floor, bounds.left, bounds.right])
  const m = Mouse.create(c)
  m.pixelRatio = Math.min(3, window.devicePixelRatio || 1)
  mouseConstraint = MouseConstraint.create(engine, { mouse: m, constraint: { stiffness: 0.2, render: { visible: false } } })
  World.add(engine.world, mouseConstraint)
  const spawn = () => {
    if (hearts.length < spawnLimit()) addHeart(rnd(heartSize, W - heartSize))
    setTimeout(spawn, 250)
  }
  spawn()
  const requestPerm = () => {
    try {
      if (typeof DeviceOrientationEvent !== 'undefined' && typeof DeviceOrientationEvent.requestPermission === 'function') {
        DeviceOrientationEvent.requestPermission().catch(()=>{})
      }
    } catch {}
  }
  const once = () => { requestPerm(); window.removeEventListener('touchstart', once); window.removeEventListener('click', once) }
  window.addEventListener('touchstart', once, { once:true })
  window.addEventListener('click', once, { once:true })
  const orient = e => {
    const gx = (e.gamma || 0)/60
    const gy = (e.beta || 0)/60
    engine.gravity.x = Math.abs(gx) < 0.08 ? 0 : Math.max(-1, Math.min(1, gx))
    engine.gravity.y = Math.max(.8, Math.min(1.2, gy))
  }
  window.addEventListener('deviceorientation', orient)
  const motion = e => {
    const ax = e.accelerationIncludingGravity?.x || 0
    const ay = e.accelerationIncludingGravity?.y || 9.8
    const gx = ax/9.8
    const gy = ay/9.8
    engine.gravity.x = Math.abs(gx) < 0.08 ? 0 : Math.max(-1, Math.min(1, gx))
    engine.gravity.y = Math.max(.8, Math.min(1.2, gy))
  }
  window.addEventListener('devicemotion', motion)
  window.addEventListener('resize', resize)
  step()
})
onBeforeUnmount(() => {
  cancelAnimationFrame(raf)
  window.removeEventListener('resize', resize)
})
</script>

<style scoped>
.hero { position: relative; width: 100%; height: 100%; display: grid; place-items: center; align-self: stretch; justify-self: stretch; text-align: center; color: #fff; }
.glow { position: absolute; inset: 0; background: radial-gradient(800px 800px at 50% 50%, rgba(255,255,255,.08) 0%, transparent 60%); filter: blur(28px); pointer-events: none; }
.hearts-canvas { position: absolute; inset: 0; pointer-events: auto; touch-action: none; z-index: 0; }
.content { position: relative; z-index: 1; width: 100%; height: 100%; display: grid; place-items: center; padding-left: clamp(16px, 5vw, 24px); padding-right: clamp(16px, 5vw, 24px); padding-bottom: calc(clamp(16px, 5vw, 24px) + env(safe-area-inset-bottom)); pointer-events: none; }
.content .cta { pointer-events: auto; }
.content .debug { pointer-events: none; }
.content > * { position: relative; z-index: 1; }
.debug { position: absolute; left: 12px; bottom: 12px; font-size: 12px; line-height: 1; padding: 6px 8px; border-radius: 8px; color: rgba(255,255,255,.9); background: rgba(0,0,0,.35); backdrop-filter: blur(6px); z-index: 2; }
.title { font-family: Manrope, system-ui; font-size: clamp(36px, 6vw, 84px); font-weight: 800; letter-spacing: -0.02em; line-height: 1.05; animation: rise .9s ease both; }
.subtitle { margin-top: 20px; font-size: clamp(14px, 2.2vw, 22px); opacity: .85; animation: fade .9s .15s ease both; }
.cta { margin-top: 40px; padding: 14px 28px; border: none; border-radius: 999px; background: #fff; color: #111; font-weight: 700; letter-spacing: .02em; cursor: pointer; transition: transform .2s ease, box-shadow .2s ease; }
.cta:hover { transform: translateY(-2px); box-shadow: 0 12px 24px rgba(255,255,255,.12); }
@keyframes rise { from { opacity: 0; transform: translate3d(0,24px,0); } to { opacity: 1; transform: translate3d(0,0,0); } }
@keyframes fade { from { opacity: 0; } to { opacity: 1; } }
</style>
