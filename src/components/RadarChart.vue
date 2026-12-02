<script setup>
import { ref, computed } from 'vue'

const props = defineProps({
  countries: {
    type: Array,
    required: true // Array of { name, flag, color, scores }
  },
  scales: {
    type: Array,
    required: true
  },
  size: {
    type: Number,
    default: 380
  }
})

const center = computed(() => props.size / 2)
const radius = computed(() => (props.size / 2) - 45)

const angleStep = computed(() => (Math.PI * 2) / props.scales.length)

// Calculate point coordinates for a given scale index and value (0-10)
function getCoordinates(index, value) {
  const angle = (index * angleStep.value) - (Math.PI / 2) // Start at top
  const r = (value / 10) * radius.value
  return {
    x: center.value + (r * Math.cos(angle)),
    y: center.value + (r * Math.sin(angle))
  }
}

// Circular grid levels (2, 4, 6, 8, 10)
const gridLevels = [2, 4, 6, 8, 10]

// Spoke axis endpoints
const axes = computed(() => {
  return props.scales.map((scale, i) => {
    const end = getCoordinates(i, 10)
    const labelPos = getCoordinates(i, 11.8)
    return {
      scale,
      x2: end.x,
      y2: end.y,
      labelX: labelPos.x,
      labelY: labelPos.y
    }
  })
})

const hoveredScale = ref(null)
const tooltipStyle = ref({})

function showScaleTooltip(scale, event) {
  const rect = event.currentTarget.getBoundingClientRect()
  const margin = 12
  const width = Math.min(340, window.innerWidth - margin * 2)
  let left = rect.left + rect.width / 2 - width / 2
  left = Math.max(margin, Math.min(left, window.innerWidth - width - margin))
  const spaceBelow = window.innerHeight - rect.bottom
  const placeAbove = spaceBelow < 240 && rect.top > spaceBelow

  tooltipStyle.value = {
    width: `${width}px`,
    left: `${left}px`,
    top: placeAbove ? `${rect.top - 10}px` : `${rect.bottom + 10}px`,
    transform: placeAbove ? 'translateY(-100%)' : 'none'
  }
  hoveredScale.value = scale
}

function hideScaleTooltip() {
  hoveredScale.value = null
}

// Generate polygon SVG path for a country
function getPolygonPath(country) {
  if (!country || !country.scores) return ''
  const points = props.scales.map((scale, i) => {
    const val = country.scores[scale.id] ?? 5
    const pt = getCoordinates(i, val)
    return `${pt.x},${pt.y}`
  })
  return points.join(' ')
}
</script>

<template>
  <div class="relative flex flex-col items-center select-none">
    <svg :width="size" :height="size" class="overflow-visible">
      <defs>
        <radialGradient id="radarBg" cx="50%" cy="50%" r="50%">
          <stop offset="0%" stop-color="#f8fafc" />
          <stop offset="100%" stop-color="#f1f5f9" />
        </radialGradient>
      </defs>

      <!-- Outer background circle -->
      <circle :cx="center" :cy="center" :r="radius" fill="url(#radarBg)" stroke="#e2e8f0" stroke-width="1.5" />

      <!-- Concentric grid rings -->
      <g v-for="level in gridLevels" :key="level">
        <polygon
          :points="scales.map((_, i) => {
            const p = getCoordinates(i, level);
            return `${p.x},${p.y}`
          }).join(' ')"
          fill="none"
          stroke="#cbd5e1"
          :stroke-width="level === 10 ? 1.5 : 0.75"
          :stroke-dasharray="level === 10 ? 'none' : '3,3'"
        />
        <!-- Level number marker -->
        <text
          :x="center"
          :y="center - (level / 10 * radius) + 3"
          text-anchor="middle"
          class="text-[11px] fill-slate-400 font-mono font-medium"
        >
          {{ level }}
        </text>
      </g>

      <!-- Spokes (axes) -->
      <g v-for="(axis, i) in axes" :key="axis.scale.id">
        <line
          :x1="center"
          :y1="center"
          :x2="axis.x2"
          :y2="axis.y2"
          stroke="#cbd5e1"
          stroke-width="1"
        />

        <!-- Scale label -->
        <text
          :x="axis.labelX"
          :y="axis.labelY"
          text-anchor="middle"
          dominant-baseline="central"
          class="text-xs font-semibold fill-slate-700 hover:fill-indigo-600 tracking-tight cursor-help transition-colors"
          @mouseenter="showScaleTooltip(axis.scale, $event)"
          @mouseleave="hideScaleTooltip"
        >
          {{ axis.scale.shortName }}
        </text>
      </g>

      <!-- Country Polygons -->
      <g v-for="c in countries" :key="c.name">
        <!-- Area fill -->
        <polygon
          :points="getPolygonPath(c)"
          :fill="c.color"
          fill-opacity="0.22"
          :stroke="c.color"
          stroke-width="2.5"
          class="transition-all duration-300 hover:fill-opacity-35"
        />

        <!-- Node dots -->
        <circle
          v-for="(scale, idx) in scales"
          :key="scale.id"
          :cx="getCoordinates(idx, c.scores[scale.id] ?? 5).x"
          :cy="getCoordinates(idx, c.scores[scale.id] ?? 5).y"
          :r="4"
          :fill="c.color"
          stroke="#ffffff"
          stroke-width="2"
        />
      </g>
    </svg>

    <!-- Legend -->
    <div class="flex flex-wrap items-center justify-center gap-4 mt-3">
      <div
        v-for="c in countries"
        :key="c.name"
        class="flex items-center gap-2 px-3 py-1 rounded-full text-sm font-semibold bg-white border shadow-sm"
      >
        <span class="w-2.5 h-2.5 rounded-full" :style="{ backgroundColor: c.color }"></span>
        <span>{{ c.flag }} {{ c.name }}</span>
      </div>
    </div>

    <!-- Hover Tooltip for Radar Spoke Labels -->
    <Teleport to="body">
      <div
        v-if="hoveredScale"
        role="tooltip"
        :style="tooltipStyle"
        class="fixed z-[100] p-3.5 rounded-xl bg-slate-900/95 text-white shadow-2xl border border-slate-700/80 backdrop-blur-sm pointer-events-none text-left"
      >
        <div class="flex items-center justify-between gap-2 pb-1.5 mb-2 border-b border-slate-700/80">
          <span class="font-bold text-sm text-white">{{ hoveredScale.number }}. {{ hoveredScale.name }}</span>
          <span class="text-xs text-slate-300">{{ hoveredScale.shortName }}</span>
        </div>
        <p class="text-xs text-indigo-300 font-medium mb-2">{{ hoveredScale.question }}</p>
        <div class="space-y-1.5 text-xs">
          <div class="text-slate-300">
            <strong class="text-white">0 — {{ hoveredScale.leftPole }}:</strong> {{ hoveredScale.leftDesc }}
          </div>
          <div class="text-slate-300">
            <strong class="text-white">10 — {{ hoveredScale.rightPole }}:</strong> {{ hoveredScale.rightDesc }}
          </div>
        </div>
      </div>
    </Teleport>
  </div>
</template>
