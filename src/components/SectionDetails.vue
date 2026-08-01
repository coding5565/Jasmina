<script setup>
import WisteriaTop from './WisteriaTop.vue'
import TeaSet from './TeaSet.vue'

const emit = defineEmits(['next', 'back'])

const rows = [
  { icon: '📅', label: 'Sana', value: '11-avgust' },
  { icon: '🕑', label: 'Vaqt', value: '14:00' },
  { icon: '📍', label: 'Manzil', value: 'Farg‘ona shahri, Pingving kafesi' }
]
</script>

<template>
  <section class="details">
    <div class="sky"></div>

    <WisteriaTop class="wist" />

    <div class="content">
      <p class="eyebrow">— Marhamat —</p>

      <div class="date-hero">
        <h2 class="date">
          Shanba, 11<sup>-avgust</sup>
        </h2>
        <p class="time">soat <span>14:00</span> da</p>
      </div>

      <ul class="info">
        <li v-for="(r, i) in rows" :key="i" :style="{ animationDelay: 0.25 + i * 0.15 + 's' }">
          <span class="ic">{{ r.icon }}</span>
          <span class="txt">
            <span class="lbl">{{ r.label }}</span>
            <span class="val">{{ r.value }}</span>
          </span>
        </li>
      </ul>

      <div class="dress">
        <span class="dc-label">👗 Dress code</span>
        <span class="dc-dots">
          <i class="dot blue"></i>
          <i class="dot white"></i>
        </span>
        <span class="dc-emoji">💙 🤍</span>
      </div>
    </div>

    <TeaSet class="teaset-wrap" />

    <div class="controls">
      <button class="ghost-btn" @click="emit('back')">← Orqaga</button>
      <button class="nav-btn" @click="emit('next')">Davom etish <span class="arrow">→</span></button>
    </div>
  </section>
</template>

<style scoped>
.details {
  position: absolute;
  inset: 0;
  display: flex;
  flex-direction: column;
  overflow: hidden;
}
.sky {
  position: absolute;
  inset: 0;
  background: linear-gradient(180deg, #cfe1ef 0%, #dee9f0 40%, #f2e7e6 100%);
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
  position: relative;
  z-index: 3;
  margin-top: 30vh;
  padding: 0 1.8rem;
  text-align: center;
  color: #3a3a44;
}
.eyebrow {
  font-family: 'Cormorant Garamond', serif;
  letter-spacing: 0.3em;
  text-transform: uppercase;
  font-size: 0.78rem;
  color: #8a7fa0;
  opacity: 0;
  animation: rise 0.7s ease 0.05s both;
}
.date-hero {
  margin: 0.5rem 0 1.4rem;
}
.date {
  font-family: 'Cormorant Garamond', serif;
  font-weight: 600;
  font-size: 2.15rem;
  color: #2f2f3a;
  line-height: 1.1;
  opacity: 0;
  animation: rise 0.8s ease 0.15s both;
}
.date sup {
  font-size: 0.95rem;
  font-weight: 500;
}
.time {
  font-family: 'EB Garamond', serif;
  font-style: italic;
  font-size: 1.25rem;
  color: #55506a;
  margin-top: 0.2rem;
  opacity: 0;
  animation: rise 0.8s ease 0.3s both;
}
.time span { color: #2f2f3a; font-style: normal; font-weight: 500; }

.info {
  list-style: none;
  display: flex;
  flex-direction: column;
  gap: 0.7rem;
  max-width: 300px;
  margin: 0 auto;
}
.info li {
  display: flex;
  align-items: center;
  gap: 0.85rem;
  padding: 0.6rem 1rem;
  background: rgba(255, 255, 255, 0.55);
  border: 1px solid rgba(155, 127, 199, 0.28);
  border-radius: 14px;
  backdrop-filter: blur(4px);
  text-align: left;
  opacity: 0;
  animation: rise 0.7s ease both;
  box-shadow: 0 6px 16px rgba(120, 110, 160, 0.12);
}
.ic { font-size: 1.3rem; line-height: 1; flex-shrink: 0; }
.txt { display: flex; flex-direction: column; }
.lbl {
  font-family: 'Cormorant Garamond', serif;
  text-transform: uppercase;
  letter-spacing: 0.16em;
  font-size: 0.68rem;
  color: #8a7fa0;
}
.val {
  font-family: 'EB Garamond', serif;
  font-size: 1.05rem;
  color: #2f2f3a;
}

.dress {
  margin: 1.2rem auto 0;
  display: inline-flex;
  align-items: center;
  gap: 0.6rem;
  padding: 0.5rem 1.2rem;
  border-radius: 999px;
  background: linear-gradient(90deg, rgba(143, 178, 220, 0.28), rgba(255, 255, 255, 0.5));
  border: 1px solid rgba(143, 178, 220, 0.5);
  opacity: 0;
  animation: rise 0.7s ease 0.75s both;
}
.dc-label {
  font-family: 'Cormorant Garamond', serif;
  letter-spacing: 0.1em;
  font-size: 0.92rem;
  color: #45506a;
}
.dc-dots { display: inline-flex; gap: 4px; }
.dot { width: 13px; height: 13px; border-radius: 50%; display: inline-block; }
.dot.blue { background: #6f97c9; box-shadow: 0 1px 3px rgba(0,0,0,0.2); }
.dot.white { background: #fff; border: 1px solid #d3d8e0; }
.dc-emoji { font-size: 0.95rem; }

.teaset-wrap {
  position: absolute;
  bottom: 0;
  left: 0;
  z-index: 1;
  pointer-events: none;
}

.controls {
  position: absolute;
  bottom: 1.6rem;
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
.ghost-btn:hover { color: #2f2f3a; background: rgba(255,255,255,0.4); }

@keyframes rise {
  0% { opacity: 0; transform: translateY(20px); }
  100% { opacity: 1; transform: translateY(0); }
}
</style>
