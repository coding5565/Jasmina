<script setup>
import { ref, onMounted, onBeforeUnmount } from 'vue'
import SectionInvite from './components/SectionInvite.vue'
import SectionDetails from './components/SectionDetails.vue'
import SectionClosing from './components/SectionClosing.vue'

const page = ref(0)

function goTo(n) {
  page.value = n
}

/* ---------- Background music ---------- */
const audioEl = ref(null)
const playing = ref(false)
const started = ref(false)

function fadeTo(a, target, step = 0.04) {
  const id = setInterval(() => {
    let v = a.volume
    if (v < target) v = Math.min(target, v + step)
    else v = Math.max(target, v - step)
    a.volume = v
    if (Math.abs(v - target) < 0.01) {
      a.volume = target
      clearInterval(id)
      if (target === 0) a.pause()
    }
  }, 55)
}

// First tap anywhere gently starts the music.
function startMusic() {
  if (started.value) return
  const a = audioEl.value
  if (!a) return
  a.volume = 0
  a.play().then(() => {
    started.value = true
    playing.value = true
    fadeTo(a, 0.55)
  }).catch(() => {})
}

function toggleMusic() {
  const a = audioEl.value
  if (!a) return
  if (playing.value) {
    playing.value = false
    fadeTo(a, 0)
  } else {
    a.play().then(() => {
      started.value = true
      playing.value = true
      if (a.volume < 0.05) fadeTo(a, 0.55)
    }).catch(() => {})
  }
}

// One-time global gesture fallback: the very first interaction anywhere
// (tap, key, scroll, touch) starts the music if autoplay was blocked.
const gestureEvents = ['pointerdown', 'keydown', 'touchstart', 'wheel']
function onFirstGesture() {
  startMusic()
  if (started.value) removeGestureListeners()
}
function removeGestureListeners() {
  gestureEvents.forEach((e) => window.removeEventListener(e, onFirstGesture))
}

onMounted(() => {
  const a = audioEl.value
  if (!a) return
  // Best-effort autoplay on load (browsers may block audible autoplay).
  a.volume = 0
  a.play().then(() => {
    started.value = true
    playing.value = true
    fadeTo(a, 0.55)
  }).catch(() => {
    // Blocked → wait for the first user gesture.
    gestureEvents.forEach((e) =>
      window.addEventListener(e, onFirstGesture, { once: false, passive: true })
    )
  })
})

onBeforeUnmount(removeGestureListeners)
</script>

<template>
  <div class="stage no-select" @click="startMusic">
    <Transition name="page" mode="out-in">
      <SectionInvite v-if="page === 0" key="invite" @next="goTo(1)" />
      <SectionDetails v-else-if="page === 1" key="details" @next="goTo(2)" @back="goTo(0)" />
      <SectionClosing v-else key="closing" @back="goTo(1)" @restart="goTo(0)" />
    </Transition>

    <!-- Music control -->
    <button
      class="music-btn"
      :class="{ on: playing, idle: !started }"
      @click.stop="toggleMusic"
      :aria-label="playing ? 'Musiqani o‘chirish' : 'Musiqani yoqish'"
    >
      <svg viewBox="0 0 24 24" class="note" aria-hidden="true">
        <path
          d="M9 17.5V6.2l9-1.8v9.4"
          fill="none"
          stroke="currentColor"
          stroke-width="1.6"
          stroke-linecap="round"
          stroke-linejoin="round"
        />
        <circle cx="6.4" cy="17.6" r="2.6" fill="currentColor" />
        <circle cx="15.4" cy="15.6" r="2.6" fill="currentColor" />
      </svg>
      <span class="bars" aria-hidden="true">
        <i></i><i></i><i></i>
      </span>
      <span v-if="!playing && started" class="slash" aria-hidden="true"></span>
    </button>

    <audio ref="audioEl" src="/music.m4a" loop preload="auto"></audio>
  </div>
</template>

<style scoped>
.music-btn {
  position: absolute;
  top: 16px;
  right: 16px;
  z-index: 40;
  width: 46px;
  height: 46px;
  border-radius: 50%;
  display: grid;
  place-items: center;
  background: rgba(255, 255, 255, 0.72);
  border: 1px solid var(--gold, #b89a5e);
  color: var(--gold-deep, #9a7d43);
  backdrop-filter: blur(6px);
  box-shadow: 0 6px 18px rgba(120, 100, 60, 0.22);
  transition: transform 0.3s ease, box-shadow 0.3s ease, background 0.3s ease;
}
.music-btn:hover {
  transform: scale(1.06);
  background: rgba(255, 255, 255, 0.9);
}
.music-btn:active {
  transform: scale(0.94);
}
.note {
  width: 22px;
  height: 22px;
  position: relative;
  z-index: 1;
}
/* pulse to invite a tap before music starts */
.music-btn.idle {
  animation: notePulse 2.2s ease-in-out infinite;
}
@keyframes notePulse {
  0%, 100% { box-shadow: 0 6px 18px rgba(120, 100, 60, 0.22); }
  50% { box-shadow: 0 6px 26px rgba(184, 154, 94, 0.55); }
}

/* equalizer bars shown only while playing */
.bars {
  position: absolute;
  bottom: 7px;
  left: 50%;
  transform: translateX(-50%);
  display: none;
  align-items: flex-end;
  gap: 2px;
  height: 9px;
}
.music-btn.on .note { display: none; }
.music-btn.on .bars { display: flex; }
.bars i {
  width: 3px;
  background: currentColor;
  border-radius: 2px;
  animation: eq 0.9s ease-in-out infinite;
}
.bars i:nth-child(1) { height: 40%; animation-delay: 0s; }
.bars i:nth-child(2) { height: 90%; animation-delay: 0.2s; }
.bars i:nth-child(3) { height: 60%; animation-delay: 0.4s; }
@keyframes eq {
  0%, 100% { transform: scaleY(0.4); }
  50% { transform: scaleY(1); }
}

/* muted slash */
.slash {
  position: absolute;
  width: 30px;
  height: 2px;
  background: currentColor;
  transform: rotate(-45deg);
  border-radius: 2px;
  z-index: 2;
}
</style>
