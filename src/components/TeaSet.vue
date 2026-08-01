<script setup>
// Bottom tea-table illustration: tiered cake stand, teapot, cup & saucer.
</script>

<template>
  <svg class="teaset" viewBox="0 0 460 260" preserveAspectRatio="xMidYMax slice" aria-hidden="true">
    <defs>
      <linearGradient id="cloth" x1="0" y1="0" x2="0" y2="1">
        <stop offset="0%" stop-color="#f6d8dd" />
        <stop offset="100%" stop-color="#eec2ca" />
      </linearGradient>
      <linearGradient id="china" x1="0" y1="0" x2="0" y2="1">
        <stop offset="0%" stop-color="#ffffff" />
        <stop offset="100%" stop-color="#f2ede6" />
      </linearGradient>
      <linearGradient id="gold" x1="0" y1="0" x2="1" y2="0">
        <stop offset="0%" stop-color="#d9b878" />
        <stop offset="100%" stop-color="#b8965a" />
      </linearGradient>
    </defs>

    <!-- Table cloth -->
    <path d="M0 120 Q230 84 460 120 V260 H0 Z" fill="url(#cloth)" />
    <path d="M0 120 Q230 84 460 120 V132 Q230 98 0 132 Z" fill="#f7e2e6" opacity="0.7" />

    <!-- Tiered cake stand (left) -->
    <g transform="translate(96 96)">
      <ellipse cx="0" cy="118" rx="66" ry="12" fill="rgba(150,90,110,0.16)" />
      <rect x="-3" y="24" width="6" height="94" fill="url(#gold)" />
      <!-- bottom plate -->
      <ellipse cx="0" cy="118" rx="58" ry="11" fill="url(#china)" stroke="#e2d6c6" />
      <ellipse cx="0" cy="115" rx="58" ry="10" fill="#fff" />
      <!-- treats bottom -->
      <g>
        <rect x="-42" y="98" width="20" height="16" rx="3" fill="#ffe7c4" stroke="#e9c99a" />
        <rect x="-16" y="96" width="20" height="18" rx="3" fill="#f7cdd8" stroke="#e6a9ba" />
        <rect x="10" y="98" width="20" height="16" rx="3" fill="#e6d6f0" stroke="#c9b3e0" />
        <circle cx="-32" cy="96" r="3" fill="#c94f6b" />
        <circle cx="-6" cy="94" r="3" fill="#7fa9d6" />
        <circle cx="20" cy="96" r="3" fill="#c94f6b" />
      </g>
      <!-- top plate -->
      <ellipse cx="0" cy="46" rx="40" ry="8" fill="url(#china)" stroke="#e2d6c6" />
      <ellipse cx="0" cy="44" rx="40" ry="7" fill="#fff" />
      <g>
        <rect x="-24" y="30" width="18" height="14" rx="3" fill="#fff0d6" stroke="#e9c99a" />
        <rect x="0" y="28" width="18" height="16" rx="3" fill="#f7cdd8" stroke="#e6a9ba" />
        <circle cx="-15" cy="28" r="2.6" fill="#c94f6b" />
        <circle cx="9" cy="26" r="2.6" fill="#7fa9d6" />
      </g>
      <!-- finial -->
      <circle cx="0" cy="20" r="4" fill="url(#gold)" />
    </g>

    <!-- Teapot (right) -->
    <g transform="translate(322 128)">
      <ellipse cx="0" cy="86" rx="66" ry="12" fill="rgba(150,90,110,0.16)" />
      <!-- body -->
      <path
        d="M-52 44 Q-58 4 -30 -14 Q0 -30 30 -14 Q58 4 52 44 Q40 78 0 78 Q-40 78 -52 44 Z"
        fill="url(#china)"
        stroke="#e6ddcf"
      />
      <!-- spout -->
      <path d="M-52 18 Q-84 14 -92 -10 Q-80 -6 -74 8 Q-60 12 -52 30 Z" fill="url(#china)" stroke="#e6ddcf" />
      <!-- handle -->
      <path d="M50 6 Q84 4 82 40 Q80 62 52 58" fill="none" stroke="#eadfce" stroke-width="9" />
      <path d="M50 6 Q84 4 82 40 Q80 62 52 58" fill="none" stroke="url(#gold)" stroke-width="2.4" />
      <!-- lid -->
      <ellipse cx="0" cy="-14" rx="30" ry="8" fill="#fff" stroke="#e6ddcf" />
      <circle cx="0" cy="-24" r="6" fill="url(#gold)" />
      <!-- gold bands -->
      <path d="M-52 44 Q40 78 52 44" fill="none" stroke="url(#gold)" stroke-width="2" opacity="0.8" />
      <ellipse cx="0" cy="-6" rx="46" ry="10" fill="none" stroke="url(#gold)" stroke-width="1.6" opacity="0.7" />
      <!-- roses -->
      <g>
        <circle cx="-8" cy="24" r="9" fill="#e78aa2" />
        <circle cx="-8" cy="24" r="4.5" fill="#d46e8b" />
        <circle cx="10" cy="30" r="7" fill="#9b7fc7" />
        <circle cx="-20" cy="34" r="6" fill="#7fa9d6" />
        <path d="M-26 20 Q-36 26 -30 36" fill="none" stroke="#6f9a4e" stroke-width="3" />
        <path d="M4 18 Q16 20 18 30" fill="none" stroke="#6f9a4e" stroke-width="3" />
      </g>
    </g>

    <!-- Cup & saucer (front center) -->
    <g transform="translate(228 196)">
      <ellipse cx="0" cy="30" rx="44" ry="9" fill="rgba(150,90,110,0.18)" />
      <ellipse cx="0" cy="24" rx="42" ry="9" fill="url(#china)" stroke="#e6ddcf" />
      <path d="M-26 2 Q-24 26 0 26 Q24 26 26 2 Z" fill="url(#china)" stroke="#e6ddcf" />
      <ellipse cx="0" cy="2" rx="26" ry="7" fill="#fff" stroke="#e6ddcf" />
      <ellipse cx="0" cy="2" rx="20" ry="5" fill="#e7c9a0" />
      <path d="M26 4 Q42 6 40 18 Q39 26 28 22" fill="none" stroke="#eadfce" stroke-width="6" />
      <ellipse cx="0" cy="-1" rx="26" ry="6" fill="none" stroke="url(#gold)" stroke-width="1.4" />
      <circle cx="-6" cy="10" r="4" fill="#e78aa2" />
      <circle cx="6" cy="12" r="3.4" fill="#9b7fc7" />
    </g>

    <!-- little roses on cloth -->
    <g transform="translate(410 208)">
      <circle cx="0" cy="0" r="9" fill="#8fb2dc" />
      <circle cx="0" cy="0" r="4" fill="#6f97c9" />
      <path d="M-12 8 Q-4 4 -2 12" fill="none" stroke="#6f9a4e" stroke-width="3" />
    </g>
    <g transform="translate(44 224)">
      <circle cx="0" cy="0" r="8" fill="#e78aa2" />
      <circle cx="0" cy="0" r="3.6" fill="#d46e8b" />
    </g>
  </svg>
</template>

<style scoped>
.teaset {
  width: 100%;
  height: auto;
  display: block;
}
</style>
