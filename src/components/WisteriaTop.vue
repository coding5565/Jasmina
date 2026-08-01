<script setup>
// Realistic round party balloons clustered along the top, with curling
// strings dangling down. Glossy shading + specular highlights for depth.
// (Kept the filename for stable imports; the decoration is now balloons.)
const balloons = [
  { x: 60, y: 76, r: 32, color: 'blue', delay: 0.0, len: 150 },
  { x: 118, y: 54, r: 39, color: 'white', delay: 0.6, len: 176 },
  { x: 182, y: 78, r: 35, color: 'pink', delay: 1.1, len: 150 },
  { x: 246, y: 52, r: 41, color: 'blue', delay: 0.3, len: 182 },
  { x: 308, y: 80, r: 33, color: 'purple', delay: 0.9, len: 146 },
  { x: 368, y: 58, r: 37, color: 'white', delay: 1.3, len: 172 },
  { x: 424, y: 84, r: 29, color: 'gold', delay: 0.5, len: 140 },
  { x: 28, y: 96, r: 25, color: 'pink', delay: 1.0, len: 128 }
]

function ry(r) {
  return r * 1.16
}
// Wavy dangling string from the knot down to yEnd.
function stringPath(b) {
  const sx = b.x
  const sy = b.y + ry(b.r) + b.r * 0.16
  const yEnd = b.y + b.len
  const mid = (sy + yEnd) / 2
  return `M${sx} ${sy} C ${sx - 16} ${mid - 20}, ${sx + 16} ${mid + 20}, ${sx - 8} ${yEnd - 14} S ${sx + 6} ${yEnd}, ${sx} ${yEnd}`
}
</script>

<template>
  <svg class="balloons" viewBox="0 0 460 240" preserveAspectRatio="xMidYMin slice" aria-hidden="true">
    <defs>
      <radialGradient id="bBlue" cx="36%" cy="28%" r="72%">
        <stop offset="0%" stop-color="#dcecfb" />
        <stop offset="34%" stop-color="#9dc0e8" />
        <stop offset="72%" stop-color="#6f97c9" />
        <stop offset="100%" stop-color="#4f77ab" />
      </radialGradient>
      <radialGradient id="bWhite" cx="36%" cy="28%" r="72%">
        <stop offset="0%" stop-color="#ffffff" />
        <stop offset="55%" stop-color="#f3f5f8" />
        <stop offset="100%" stop-color="#d9dee6" />
      </radialGradient>
      <radialGradient id="bPink" cx="36%" cy="28%" r="72%">
        <stop offset="0%" stop-color="#fde1e8" />
        <stop offset="38%" stop-color="#f3aec1" />
        <stop offset="74%" stop-color="#e386a0" />
        <stop offset="100%" stop-color="#c76684" />
      </radialGradient>
      <radialGradient id="bPurple" cx="36%" cy="28%" r="72%">
        <stop offset="0%" stop-color="#e6dcf5" />
        <stop offset="38%" stop-color="#b79fe0" />
        <stop offset="74%" stop-color="#9377c4" />
        <stop offset="100%" stop-color="#6f52a3" />
      </radialGradient>
      <radialGradient id="bGold" cx="36%" cy="28%" r="72%">
        <stop offset="0%" stop-color="#fbeecb" />
        <stop offset="40%" stop-color="#ecca86" />
        <stop offset="76%" stop-color="#d9ab58" />
        <stop offset="100%" stop-color="#b78a3e" />
      </radialGradient>
      <radialGradient id="bShine" cx="50%" cy="50%" r="50%">
        <stop offset="0%" stop-color="#ffffff" stop-opacity="0.9" />
        <stop offset="100%" stop-color="#ffffff" stop-opacity="0" />
      </radialGradient>
    </defs>

    <g
      v-for="(b, i) in balloons"
      :key="i"
      class="balloon"
      :style="{ animationDelay: b.delay + 's' }"
    >
      <!-- string -->
      <path :d="stringPath(b)" fill="none" stroke="#c9b48a" stroke-width="1" opacity="0.7" />

      <!-- knot -->
      <path
        :d="`M${b.x - 4} ${b.y + ry(b.r) - 2} L${b.x + 4} ${b.y + ry(b.r) - 2} L${b.x} ${b.y + ry(b.r) + b.r * 0.2} Z`"
        :fill="`url(#b${b.color[0].toUpperCase() + b.color.slice(1)})`"
      />

      <!-- body -->
      <ellipse
        :cx="b.x"
        :cy="b.y"
        :rx="b.r"
        :ry="ry(b.r)"
        :fill="`url(#b${b.color[0].toUpperCase() + b.color.slice(1)})`"
      />
      <!-- rim shade for roundness -->
      <ellipse
        :cx="b.x"
        :cy="b.y"
        :rx="b.r"
        :ry="ry(b.r)"
        fill="none"
        stroke="rgba(0,0,0,0.06)"
        stroke-width="1.5"
      />
      <!-- soft broad highlight -->
      <ellipse
        :cx="b.x - b.r * 0.32"
        :cy="b.y - b.r * 0.4"
        :rx="b.r * 0.5"
        :ry="b.r * 0.62"
        fill="url(#bShine)"
        opacity="0.75"
      />
      <!-- crisp specular dot -->
      <ellipse
        :cx="b.x - b.r * 0.38"
        :cy="b.y - b.r * 0.5"
        :rx="b.r * 0.13"
        :ry="b.r * 0.2"
        fill="#ffffff"
        opacity="0.9"
      />
    </g>
  </svg>
</template>

<style scoped>
.balloons {
  width: 100%;
  height: auto;
  display: block;
  overflow: visible;
}
.balloon {
  animation: bob 5s ease-in-out infinite;
  transform-box: fill-box;
  transform-origin: center;
}
@keyframes bob {
  0%, 100% { transform: translateY(0) rotate(-1.5deg); }
  50% { transform: translateY(-7px) rotate(1.5deg); }
}
</style>
