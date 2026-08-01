<script setup>
// Bottom border of clustered hydrangeas for the closing scene.
const blooms = [
  { x: 34, c: '#8fb2dc', s: 1.0 },
  { x: 96, c: '#c39bd8', s: 1.15 },
  { x: 150, c: '#e78aa2', s: 0.9 },
  { x: 210, c: '#9bb7e0', s: 1.1 },
  { x: 268, c: '#c39bd8', s: 0.95 },
  { x: 320, c: '#8fb2dc', s: 1.05 },
  { x: 384, c: '#e78aa2', s: 1.0 },
  { x: 432, c: '#b49bd8', s: 0.9 }
]
// small offsets to build a hydrangea pom-pom
const florets = [
  [0, 0], [-9, -3], [9, -3], [-5, 8], [5, 8], [0, -10], [-12, 4], [12, 4]
]
</script>

<template>
  <svg class="bed" viewBox="0 0 460 130" preserveAspectRatio="xMidYMax slice" aria-hidden="true">
    <!-- greenery -->
    <path d="M0 74 Q60 46 120 70 Q190 44 260 70 Q330 46 400 70 Q440 58 460 72 V130 H0 Z" fill="#7c9a44" />
    <path d="M0 92 Q80 70 160 90 Q240 68 320 90 Q400 70 460 90 V130 H0 Z" fill="#6d8a3a" />
    <g fill="#88a44e" opacity="0.9">
      <ellipse cx="60" cy="66" rx="14" ry="7" transform="rotate(-28 60 66)" />
      <ellipse cx="180" cy="64" rx="15" ry="7" transform="rotate(24 180 64)" />
      <ellipse cx="300" cy="66" rx="14" ry="7" transform="rotate(-22 300 66)" />
      <ellipse cx="410" cy="66" rx="14" ry="7" transform="rotate(26 410 66)" />
    </g>

    <!-- hydrangeas -->
    <g v-for="(b, i) in blooms" :key="i" :transform="`translate(${b.x} ${86}) scale(${b.s})`">
      <g :fill="b.c">
        <g v-for="(f, j) in florets" :key="j" :transform="`translate(${f[0]} ${f[1]})`">
          <circle cx="0" cy="-3" r="3" />
          <circle cx="3" cy="1.5" r="3" />
          <circle cx="-3" cy="1.5" r="3" />
          <circle cx="0" cy="0" r="1.6" fill="#fff8ef" opacity="0.85" />
        </g>
      </g>
    </g>
  </svg>
</template>

<style scoped>
.bed {
  width: 100%;
  height: auto;
  display: block;
}
</style>
