<script setup>
import { ref } from 'vue'

const emit = defineEmits(['next'])

// 'closed' -> 'opening' -> 'open'
const state = ref('closed')

function open() {
  if (state.value !== 'closed') return
  state.value = 'opening'
  // Let the flap open, then reveal the letter
  setTimeout(() => {
    state.value = 'open'
  }, 900)
}
</script>

<template>
  <section class="invite" :class="state">
    <!-- Bright garden backdrop -->
    <div class="backdrop">
      <div class="fog"></div>
      <svg class="gate" viewBox="0 0 460 900" preserveAspectRatio="xMidYMax slice" aria-hidden="true">
        <g stroke="rgba(150,125,80,0.16)" stroke-width="2.5" fill="none">
          <line x1="60" y1="380" x2="60" y2="900" />
          <line x1="95" y1="380" x2="95" y2="900" />
          <line x1="130" y1="380" x2="130" y2="900" />
          <line x1="165" y1="380" x2="165" y2="900" />
          <line x1="330" y1="380" x2="330" y2="900" />
          <line x1="365" y1="380" x2="365" y2="900" />
          <line x1="400" y1="380" x2="400" y2="900" />
          <line x1="435" y1="380" x2="435" y2="900" />
          <path d="M45 400 Q112 350 180 400" />
          <path d="M315 400 Q382 350 450 400" />
        </g>
      </svg>
      <div class="glow"></div>
    </div>

    <!-- Sparkles -->
    <span
      v-for="n in 14"
      :key="n"
      class="spark"
      :style="{
        left: (7 + (n * 6.3) % 90) + '%',
        top: (12 + (n * 37) % 78) + '%',
        animationDelay: (n * 0.4) + 's',
        transform: `scale(${0.5 + (n % 4) * 0.25})`
      }"
    ></span>

    <!-- Envelope -->
    <div class="envelope-wrap" v-show="state !== 'open'">
      <button class="envelope" @click="open" aria-label="Taklifnomani ochish">
        <div class="env-body"></div>
        <div class="env-pocket"></div>
        <div class="env-flap"></div>
        <div class="wax">
          <span class="wax-letter">P</span>
        </div>
        <div class="mini-letter"></div>
      </button>
      <p class="hint" v-if="state === 'closed'">
        <span class="tap-dot"></span> Ochish uchun bosing
      </p>
    </div>

    <!-- The letter / invitation card -->
    <div class="letter-scene" v-show="state === 'open'">
      <article class="card">
        <div class="card-border">
          <!-- Silhouette medallion -->
          <div class="medallion">
            <svg viewBox="0 0 100 100" aria-hidden="true">
              <circle cx="50" cy="50" r="46" fill="none" stroke="#2b2b2b" stroke-width="1.4" />
              <path
                fill="#2b2b2b"
                d="M62 30c-3-4-8-6-13-5-6 1-11 6-12 13-1 6 1 10 0 15-1 4-4 7-4 12 0 6 5 10 12 12 3 1 7 1 10 0-2-3-5-5-6-9 4 1 7 0 9-2-3-1-6-2-7-5 4 0 7-2 8-5-4 0-6-1-8-4 5-1 9-4 11-9 2-6 2-13 0-18-3 4-6 6-10 7 4-4 8-8 10-13z"
              />
            </svg>
          </div>

          <h1 class="script-title">Taklifnoma</h1>
          <p class="subtitle">MAXSUS&nbsp;&nbsp;NOMA</p>

          <div class="rule"></div>

          <p class="salutation">Qadrli Mehmon,</p>

          <p class="dashed-banner">SIZ SAMIMIY TAKLIF QILINDINGIZ</p>

          <p class="lead">
            unutilmas onlarga to‘la bo‘lgan<br />
            <span class="lead-strong">Tug‘ilgan kun bazmiga</span>
          </p>

          <div class="name-block">
            <span class="celebrants">Jasmin &amp; Shukrona</span>
          </div>

          <div class="flourish">
            <svg viewBox="0 0 200 30" aria-hidden="true">
              <path
                d="M10 15 Q40 2 70 15 T130 15 T190 15"
                fill="none"
                stroke="#9a7d43"
                stroke-width="1.4"
              />
              <circle cx="100" cy="15" r="3" fill="#9a7d43" />
            </svg>
          </div>
        </div>
      </article>

      <button class="nav-btn next" @click="emit('next')">
        Davom etish <span class="arrow">→</span>
      </button>
    </div>
  </section>
</template>

<style scoped>
.invite {
  position: absolute;
  inset: 0;
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
  background: linear-gradient(180deg, #dce8f1 0%, #eef1ec 46%, #f7ede7 100%);
}

/* ---------- Backdrop ---------- */
.backdrop {
  position: absolute;
  inset: 0;
  z-index: 0;
}
.gate {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  opacity: 0.7;
}
.glow {
  position: absolute;
  left: 50%;
  top: 44%;
  width: 560px;
  height: 560px;
  transform: translate(-50%, -50%);
  background: radial-gradient(circle, rgba(255, 251, 240, 0.85) 0%, rgba(255, 248, 232, 0) 60%);
  filter: blur(4px);
}
.fog {
  position: absolute;
  inset: 0;
  background: radial-gradient(120% 60% at 50% 100%, rgba(240, 214, 210, 0.55), transparent 72%);
}

.spark {
  position: absolute;
  width: 4px;
  height: 4px;
  border-radius: 50%;
  background: #e7c98a;
  box-shadow: 0 0 7px 2px rgba(216, 184, 120, 0.55);
  animation: twinkle 3.4s ease-in-out infinite;
  z-index: 1;
}
@keyframes twinkle {
  0%, 100% { opacity: 0; }
  50% { opacity: 0.9; }
}

/* ---------- Envelope ---------- */
.envelope-wrap {
  position: relative;
  z-index: 3;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 2.4rem;
  animation: floatEnv 4s ease-in-out infinite;
}
.invite.opening .envelope-wrap {
  animation: none;
}
@keyframes floatEnv {
  0%, 100% { transform: translateY(0) rotate(-0.5deg); }
  50% { transform: translateY(-12px) rotate(0.5deg); }
}

.envelope {
  position: relative;
  width: 260px;
  height: 178px;
  filter: drop-shadow(0 22px 34px rgba(120, 100, 70, 0.32));
  transition: transform 0.9s cubic-bezier(0.2, 0.8, 0.2, 1), opacity 0.6s ease;
}
.invite.opening .envelope,
.invite.open .envelope {
  transform: translateY(-6px) scale(1.02);
}

.env-body {
  position: absolute;
  inset: 0;
  border-radius: 8px;
  background: linear-gradient(160deg, #f3ecdc 0%, #e7dcc4 100%);
  border: 1px solid #cdbf9c;
}
/* Front pocket (triangle sides) */
.env-pocket {
  position: absolute;
  inset: 0;
  border-radius: 8px;
  z-index: 3;
  background:
    linear-gradient(45deg, #eaddc2 0%, #e0d2b2 100%) bottom left / 52% 100% no-repeat,
    linear-gradient(-45deg, #eaddc2 0%, #e0d2b2 100%) bottom right / 52% 100% no-repeat;
  clip-path: polygon(0 100%, 0 22%, 50% 74%, 100% 22%, 100% 100%);
  box-shadow: inset 0 2px 6px rgba(120, 100, 60, 0.15);
}
/* The little letter peeking out as it opens */
.mini-letter {
  position: absolute;
  left: 10%;
  right: 10%;
  top: 14%;
  height: 66%;
  background: linear-gradient(180deg, #fffdf7, #f4efe2);
  border-radius: 4px;
  z-index: 2;
  box-shadow: 0 4px 10px rgba(0, 0, 0, 0.15);
  transition: transform 0.9s cubic-bezier(0.2, 0.8, 0.2, 1);
}
.invite.opening .mini-letter {
  transform: translateY(-38%);
}
/* Flap */
.env-flap {
  position: absolute;
  left: 0;
  top: 0;
  width: 100%;
  height: 56%;
  z-index: 5;
  background: linear-gradient(180deg, #efe5cd 0%, #e3d6b8 100%);
  clip-path: polygon(0 0, 100% 0, 50% 100%);
  transform-origin: top center;
  transition: transform 0.85s cubic-bezier(0.5, 0, 0.2, 1);
  border-bottom: 1px solid rgba(180, 160, 120, 0.4);
}
.invite.opening .env-flap,
.invite.open .env-flap {
  transform: rotateX(-172deg);
  z-index: 1;
}
/* Wax seal */
.wax {
  position: absolute;
  left: 50%;
  top: 44%;
  width: 58px;
  height: 58px;
  transform: translate(-50%, -50%);
  border-radius: 50%;
  z-index: 6;
  background: radial-gradient(circle at 34% 30%, #b8455a, #7d2233 75%);
  box-shadow: 0 5px 12px rgba(0, 0, 0, 0.4), inset 0 -3px 6px rgba(0, 0, 0, 0.35);
  display: grid;
  place-items: center;
  transition: transform 0.5s ease, opacity 0.5s ease;
}
.wax-letter {
  font-family: 'Cormorant Garamond', serif;
  font-size: 1.9rem;
  color: rgba(255, 235, 235, 0.85);
  text-shadow: 0 1px 1px rgba(0, 0, 0, 0.4);
}
.invite.opening .wax,
.invite.open .wax {
  transform: translate(-50%, -50%) scale(0.4);
  opacity: 0;
}

.hint {
  color: #8a7a52;
  font-family: 'Cormorant Garamond', serif;
  letter-spacing: 0.2em;
  text-transform: uppercase;
  font-size: 0.9rem;
  display: flex;
  align-items: center;
  gap: 0.55rem;
  animation: hintFade 2.4s ease-in-out infinite;
}
.tap-dot {
  width: 9px;
  height: 9px;
  border-radius: 50%;
  border: 1px solid rgba(154, 125, 67, 0.8);
  position: relative;
}
.tap-dot::after {
  content: '';
  position: absolute;
  inset: -6px;
  border-radius: 50%;
  border: 1px solid rgba(154, 125, 67, 0.45);
  animation: ripple 2s ease-out infinite;
}
@keyframes ripple {
  0% { transform: scale(0.6); opacity: 0.9; }
  100% { transform: scale(1.9); opacity: 0; }
}
@keyframes hintFade {
  0%, 100% { opacity: 0.55; }
  50% { opacity: 1; }
}

/* ---------- Letter card ---------- */
.letter-scene {
  position: relative;
  z-index: 4;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 1.6rem;
  width: 100%;
  padding: 1.2rem;
  animation: sceneRise 1.1s cubic-bezier(0.2, 0.8, 0.2, 1) both;
}
@keyframes sceneRise {
  0% { opacity: 0; transform: translateY(60px) scale(0.94); }
  100% { opacity: 1; transform: translateY(0) scale(1); }
}

.card {
  width: min(90vw, 360px);
  background: linear-gradient(160deg, #f7f2e7 0%, #efe7d5 100%);
  border-radius: 6px;
  padding: 14px;
  box-shadow: 0 26px 50px rgba(120, 100, 70, 0.28), 0 0 0 1px rgba(0, 0, 0, 0.04);
  position: relative;
}
.card::after {
  content: '';
  position: absolute;
  inset: 0;
  border-radius: 6px;
  background: radial-gradient(120% 100% at 50% 0%, rgba(255, 255, 255, 0.5), transparent 60%);
  pointer-events: none;
}
.card-border {
  border: 1px solid #b8a678;
  outline: 3px double #cdbf9c;
  outline-offset: 3px;
  border-radius: 3px;
  padding: 26px 22px 22px;
  text-align: center;
}

.medallion {
  width: 78px;
  margin: 0 auto 14px;
  opacity: 0;
  animation: fadeUp 0.7s ease 0.2s both;
}
.medallion svg { width: 100%; display: block; }

.script-title {
  font-family: 'Great Vibes', cursive;
  font-weight: 400;
  font-size: 2.5rem;
  line-height: 1;
  color: #2b2b2b;
  opacity: 0;
  animation: fadeUp 0.7s ease 0.35s both;
}
.subtitle {
  font-family: 'Cormorant Garamond', serif;
  letter-spacing: 0.42em;
  font-size: 0.82rem;
  color: #6a6250;
  margin-top: 6px;
  padding-left: 0.42em;
  opacity: 0;
  animation: fadeUp 0.7s ease 0.5s both;
}
.rule {
  height: 1px;
  background: linear-gradient(90deg, transparent, #b8a678, transparent);
  margin: 16px auto;
  width: 80%;
  opacity: 0;
  animation: growLine 0.8s ease 0.65s both;
}
.salutation {
  font-family: 'EB Garamond', serif;
  font-style: italic;
  font-size: 1.12rem;
  color: #43402f;
  opacity: 0;
  animation: fadeUp 0.7s ease 0.8s both;
}
.dashed-banner {
  font-family: 'Cormorant Garamond', serif;
  letter-spacing: 0.14em;
  font-size: 0.82rem;
  color: #4a4636;
  border-top: 1px dashed #b8a678;
  border-bottom: 1px dashed #b8a678;
  padding: 9px 0;
  margin: 14px 0;
  opacity: 0;
  animation: fadeUp 0.7s ease 0.95s both;
}
.lead {
  font-family: 'EB Garamond', serif;
  font-size: 1.05rem;
  color: #43402f;
  line-height: 1.6;
  opacity: 0;
  animation: fadeUp 0.7s ease 1.1s both;
}
.lead-strong {
  font-size: 1.2rem;
  color: #2b2b2b;
}
.name-block {
  margin: 12px 0 4px;
  opacity: 0;
  animation: fadeUp 0.9s ease 1.35s both;
}
.celebrants {
  font-family: 'Cormorant Garamond', serif;
  font-weight: 500;
  font-size: 1.5rem;
  letter-spacing: 0.06em;
  color: #43402f;
  display: inline-block;
}
.flourish {
  width: 150px;
  margin: 10px auto 0;
  opacity: 0;
  animation: fadeUp 0.7s ease 1.55s both;
}
.flourish svg { width: 100%; display: block; }

.next {
  opacity: 0;
  animation: fadeUp 0.8s ease 1.8s both;
}

@keyframes fadeUp {
  0% { opacity: 0; transform: translateY(16px); }
  100% { opacity: 1; transform: translateY(0); }
}
@keyframes growLine {
  0% { opacity: 0; transform: scaleX(0.2); }
  100% { opacity: 1; transform: scaleX(1); }
}
</style>
