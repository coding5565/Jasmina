<script setup>
import { onMounted, ref } from 'vue'
import WisteriaTop from './WisteriaTop.vue'
import TeapotHero from './TeapotHero.vue'
import FlowerBed from './FlowerBed.vue'

const emit = defineEmits(['back', 'restart'])

const confetti = ref([])
const colors = ['#e78aa2', '#9b7fc7', '#8fb2dc', '#d9b878', '#ffffff']

onMounted(() => {
  confetti.value = Array.from({ length: 26 }, (_, i) => ({
    left: Math.random() * 100,
    delay: Math.random() * 3,
    dur: 3.5 + Math.random() * 2.5,
    size: 6 + Math.random() * 7,
    color: colors[i % colors.length],
    rot: Math.random() * 360,
    round: Math.random() > 0.5
  }))
})
</script>

<template>
  <section class="closing">
    <div class="sky"></div>

    <!-- confetti -->
    <div class="confetti-layer" aria-hidden="true">
      <span
        v-for="(c, i) in confetti"
        :key="i"
        class="confetti"
        :class="{ round: c.round }"
        :style="{
          left: c.left + '%',
          width: c.size + 'px',
          height: c.size + 'px',
          background: c.color,
          animationDelay: c.delay + 's',
          animationDuration: c.dur + 's',
          '--rot': c.rot + 'deg'
        }"
      ></span>
    </div>

    <WisteriaTop class="wist" />

    <div class="content">
      <div class="intro">
        <p class="whisper">Sizning tashrifingiz</p>
        <h2 class="headline">ushbu kunni yanada<br />unutilmas qiladi.</h2>
      </div>

      <TeapotHero class="pot-hero" />

      <div class="see-you">
        <span class="line"></span>
        <h1 class="see-title">Bazmda ko‘rishguncha!</h1>
        <span class="line"></span>
      </div>
      <p class="emoji-row">🎉 🤍</p>

      <div class="flourish">
        <svg viewBox="0 0 200 24" aria-hidden="true">
          <path d="M14 12 Q50 -2 100 12 T186 12" fill="none" stroke="#8a7fa0" stroke-width="1.3" />
          <circle cx="100" cy="12" r="2.6" fill="#8a7fa0" />
        </svg>
      </div>
    </div>

    <FlowerBed class="bed" />

    <div class="controls">
      <button class="ghost-btn" @click="emit('back')">← Orqaga</button>
      <button class="nav-btn" @click="emit('restart')">↻ Boshiga</button>
    </div>
  </section>
</template>

<style scoped>
.closing {
  position: absolute;
  inset: 0;
  overflow: hidden;
}
.sky {
  position: absolute;
  inset: 0;
  background: linear-gradient(180deg, #cfe1ef 0%, #e6ecf1 45%, #f7ede9 100%);
  z-index: 0;
}
.wist {
  position: absolute;
  top: 0;
  left: 0;
  z-index: 1;
  pointer-events: none;
}

.content {
  position: absolute;
  inset: 0;
  z-index: 3;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 3.5rem 1.6rem 6rem;
  text-align: center;
}
.intro {
  padding: 0.9rem 1.4rem 1.1rem;
  border-radius: 20px;
  background: rgba(255, 255, 255, 0.62);
  backdrop-filter: blur(8px);
  box-shadow: 0 8px 24px rgba(120, 110, 160, 0.16);
  opacity: 0;
  animation: rise 0.8s ease 0.2s both;
}
.whisper {
  font-family: 'EB Garamond', serif;
  font-style: italic;
  font-size: 1.15rem;
  color: #5a5270;
}
.headline {
  font-family: 'Cormorant Garamond', serif;
  font-weight: 600;
  font-size: 1.55rem;
  line-height: 1.35;
  color: #2a2a36;
  margin-top: 0.3rem;
}
.pot-hero {
  margin: 1.4rem 0 0.8rem;
  animation: popIn 1s cubic-bezier(0.2, 0.8, 0.2, 1) 0.5s both;
}
.see-you {
  display: flex;
  align-items: center;
  gap: 0.8rem;
  margin-top: 0.4rem;
  opacity: 0;
  animation: rise 0.9s ease 0.9s both;
}
.see-you .line {
  height: 1px;
  width: 34px;
  background: linear-gradient(90deg, transparent, #9b8fb8);
}
.see-you .line:last-child {
  background: linear-gradient(90deg, #9b8fb8, transparent);
}
.see-title {
  font-family: 'Great Vibes', cursive;
  font-weight: 400;
  font-size: 2.5rem;
  line-height: 1;
  color: #4a4360;
}
.emoji-row {
  font-size: 1.5rem;
  margin-top: 0.6rem;
  opacity: 0;
  animation: rise 0.9s ease 1.15s both;
}
.flourish {
  width: 150px;
  margin-top: 0.6rem;
  opacity: 0;
  animation: rise 0.9s ease 1.35s both;
}
.flourish svg { width: 100%; display: block; }

.bed {
  position: absolute;
  bottom: 0;
  left: 0;
  z-index: 1;
  pointer-events: none;
}

.controls {
  position: absolute;
  bottom: 1.5rem;
  left: 0;
  right: 0;
  z-index: 4;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 1rem;
}
.ghost-btn {
  font-family: 'Cormorant Garamond', serif;
  letter-spacing: 0.14em;
  text-transform: uppercase;
  font-size: 0.9rem;
  color: #6a6280;
  padding: 0.6rem 1rem;
  border-radius: 999px;
  transition: color 0.3s ease, background 0.3s ease;
}
.ghost-btn:hover { color: #2f2f3a; background: rgba(255, 255, 255, 0.45); }

/* confetti */
.confetti-layer {
  position: absolute;
  inset: 0;
  z-index: 2;
  pointer-events: none;
  overflow: hidden;
}
.confetti {
  position: absolute;
  top: -20px;
  border-radius: 2px;
  opacity: 0.9;
  animation-name: fall;
  animation-timing-function: linear;
  animation-iteration-count: infinite;
}
.confetti.round { border-radius: 50%; }
@keyframes fall {
  0% { transform: translateY(-10px) rotate(var(--rot)); opacity: 0; }
  10% { opacity: 0.95; }
  100% { transform: translateY(105vh) rotate(calc(var(--rot) + 540deg)); opacity: 0.9; }
}

@keyframes rise {
  0% { opacity: 0; transform: translateY(22px); }
  100% { opacity: 1; transform: translateY(0); }
}
@keyframes popIn {
  0% { opacity: 0; transform: scale(0.7); }
  100% { opacity: 1; transform: scale(1); }
}
</style>
