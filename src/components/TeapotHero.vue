<script setup>
// Centerpiece floral teapot with a fluttering butterfly (section 3).
</script>

<template>
  <div class="hero">
    <svg class="pot" viewBox="0 0 300 300" aria-hidden="true">
      <defs>
        <linearGradient id="potChina" x1="0" y1="0" x2="0" y2="1">
          <stop offset="0%" stop-color="#ffffff" />
          <stop offset="100%" stop-color="#f1ebe1" />
        </linearGradient>
        <linearGradient id="potGold" x1="0" y1="0" x2="1" y2="0">
          <stop offset="0%" stop-color="#e0c184" />
          <stop offset="100%" stop-color="#b8965a" />
        </linearGradient>
      </defs>

      <ellipse cx="150" cy="272" rx="86" ry="14" fill="rgba(120,110,150,0.16)" />

      <!-- body -->
      <path
        d="M74 150 Q66 92 106 66 Q150 40 194 66 Q234 92 226 150 Q214 210 150 210 Q86 210 74 150 Z"
        fill="url(#potChina)"
        stroke="#e8dfd1"
        stroke-width="2"
      />
      <!-- foot -->
      <path d="M112 208 Q150 224 188 208 L182 226 Q150 236 118 226 Z" fill="url(#potChina)" stroke="#e8dfd1" />
      <ellipse cx="150" cy="226" rx="34" ry="7" fill="#fff" stroke="#e8dfd1" />

      <!-- spout -->
      <path d="M74 122 Q30 118 18 88 Q34 96 46 108 Q62 108 74 132 Z" fill="url(#potChina)" stroke="#e8dfd1" />
      <path d="M18 88 Q14 82 20 78" fill="none" stroke="url(#potGold)" stroke-width="2.4" />

      <!-- handle -->
      <path d="M224 96 Q272 96 268 150 Q265 186 226 180" fill="none" stroke="#efe6d6" stroke-width="12" />
      <path d="M224 96 Q272 96 268 150 Q265 186 226 180" fill="none" stroke="url(#potGold)" stroke-width="2.6" />

      <!-- lid -->
      <ellipse cx="150" cy="66" rx="52" ry="12" fill="#fff" stroke="#e8dfd1" />
      <path d="M104 62 Q150 34 196 62" fill="url(#potChina)" stroke="#e8dfd1" />
      <circle cx="150" cy="34" r="9" fill="url(#potGold)" />
      <circle cx="150" cy="34" r="4" fill="#fff6e2" opacity="0.7" />

      <!-- gold bands -->
      <ellipse cx="150" cy="80" rx="50" ry="11" fill="none" stroke="url(#potGold)" stroke-width="1.8" opacity="0.75" />
      <path d="M78 158 Q150 206 222 158" fill="none" stroke="url(#potGold)" stroke-width="1.8" opacity="0.7" />
      <!-- dotted band -->
      <g fill="#d9a94f">
        <circle v-for="i in 14" :key="i" :cx="86 + i * 9.2" :cy="86 - Math.sin(i * 0.62) * 6" r="1.6" />
      </g>

      <!-- floral bouquet -->
      <g>
        <path d="M120 178 Q108 150 128 128" fill="none" stroke="#6f9a4e" stroke-width="3.5" />
        <path d="M168 176 Q182 150 164 126" fill="none" stroke="#6f9a4e" stroke-width="3.5" />
        <ellipse cx="118" cy="150" rx="10" ry="6" fill="#7fae63" transform="rotate(-30 118 150)" />
        <ellipse cx="176" cy="150" rx="10" ry="6" fill="#7fae63" transform="rotate(28 176 150)" />

        <!-- pink rose -->
        <g transform="translate(132 148)">
          <circle r="18" fill="#eea6ba" />
          <circle r="12" fill="#e78aa2" />
          <circle r="6" fill="#d46e8b" />
          <path d="M-18 0 A18 18 0 0 1 0 -18" fill="none" stroke="#f4c2d0" stroke-width="2" />
        </g>
        <!-- blue rose -->
        <g transform="translate(168 156)">
          <circle r="15" fill="#a7c4e6" />
          <circle r="10" fill="#8fb2dc" />
          <circle r="5" fill="#6f97c9" />
        </g>
        <!-- purple cluster -->
        <g transform="translate(150 132)" fill="#9b7fc7">
          <circle cx="0" cy="0" r="6" />
          <circle cx="8" cy="4" r="5" />
          <circle cx="-8" cy="4" r="5" />
          <circle cx="0" cy="9" r="5" />
        </g>
      </g>
    </svg>

    <!-- butterfly -->
    <svg class="butterfly" viewBox="0 0 60 50" aria-hidden="true">
      <g class="wings">
        <path d="M30 25 Q6 2 8 22 Q10 40 30 28 Z" fill="#e78aa2" opacity="0.9" />
        <path d="M30 25 Q54 2 52 22 Q50 40 30 28 Z" fill="#e78aa2" opacity="0.9" />
        <path d="M30 27 Q12 42 20 46 Q30 44 30 30 Z" fill="#d46e8b" opacity="0.9" />
        <path d="M30 27 Q48 42 40 46 Q30 44 30 30 Z" fill="#d46e8b" opacity="0.9" />
      </g>
      <ellipse cx="30" cy="27" rx="2.2" ry="9" fill="#5a3a2a" />
      <path d="M30 18 Q26 10 22 10 M30 18 Q34 10 38 10" fill="none" stroke="#5a3a2a" stroke-width="1.2" />
    </svg>
  </div>
</template>

<style scoped>
.hero {
  position: relative;
  width: min(74vw, 280px);
  margin: 0 auto;
  animation: potFloat 5s ease-in-out infinite;
  filter: drop-shadow(0 18px 26px rgba(120, 110, 150, 0.28));
}
.pot { width: 100%; display: block; }

@keyframes potFloat {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-10px); }
}

.butterfly {
  position: absolute;
  width: 20%;
  left: -6%;
  top: 44%;
  animation: flutterPath 7s ease-in-out infinite;
  transform-origin: center;
}
.wings {
  transform-origin: 30px 27px;
  animation: flap 0.35s ease-in-out infinite alternate;
}
@keyframes flap {
  from { transform: scaleX(1); }
  to { transform: scaleX(0.55); }
}
@keyframes flutterPath {
  0%   { transform: translate(0, 0) rotate(-6deg); }
  25%  { transform: translate(18px, -26px) rotate(6deg); }
  50%  { transform: translate(-10px, -12px) rotate(-4deg); }
  75%  { transform: translate(14px, -30px) rotate(8deg); }
  100% { transform: translate(0, 0) rotate(-6deg); }
}
</style>
