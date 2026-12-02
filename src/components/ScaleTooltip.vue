<script setup>
import { ref, onBeforeUnmount } from 'vue'
import { Info } from 'lucide-vue-next'

const props = defineProps({
  scale: {
    type: Object,
    required: true
  },
  showIcon: {
    type: Boolean,
    default: true
  }
})

const triggerRef = ref(null)
const isOpen = ref(false)
const tooltipStyle = ref({})

function updatePosition() {
  if (!triggerRef.value) return
  const rect = triggerRef.value.getBoundingClientRect()
  const margin = 12
  const width = Math.min(380, window.innerWidth - margin * 2)

  // Center horizontally on trigger, clamped to viewport
  let left = rect.left + rect.width / 2 - width / 2
  left = Math.max(margin, Math.min(left, window.innerWidth - width - margin))

  // Prefer placing below unless near bottom of viewport
  const spaceBelow = window.innerHeight - rect.bottom
  const placeAbove = spaceBelow < 280 && rect.top > spaceBelow

  tooltipStyle.value = {
    width: `${width}px`,
    left: `${left}px`,
    top: placeAbove ? `${rect.top - 10}px` : `${rect.bottom + 10}px`,
    transform: placeAbove ? 'translateY(-100%)' : 'none'
  }
}

function openTooltip() {
  updatePosition()
  isOpen.value = true
  window.addEventListener('scroll', closeTooltip, true)
}

function closeTooltip() {
  isOpen.value = false
  window.removeEventListener('scroll', closeTooltip, true)
}

onBeforeUnmount(() => {
  window.removeEventListener('scroll', closeTooltip, true)
})
</script>

<template>
  <span
    ref="triggerRef"
    class="inline-flex items-center gap-1.5 cursor-help focus:outline-none group"
    tabindex="0"
    :aria-label="`About ${scale.name} scale`"
    @mouseenter="openTooltip"
    @mouseleave="closeTooltip"
    @focus="openTooltip"
    @blur="closeTooltip"
    @keydown.escape="closeTooltip"
  >
    <slot />
    <Info
      v-if="showIcon"
      class="w-4 h-4 text-slate-400 group-hover:text-indigo-500 group-focus:text-indigo-500 transition-colors shrink-0"
    />
  </span>

  <Teleport to="body">
    <div
      v-if="isOpen"
      role="tooltip"
      :style="tooltipStyle"
      class="fixed z-[100] p-4 rounded-xl bg-slate-900/95 text-white shadow-2xl border border-slate-700/80 backdrop-blur-sm pointer-events-none text-left"
    >
      <!-- Header -->
      <div class="flex items-center justify-between gap-2 pb-2 mb-2.5 border-b border-slate-700/80">
        <div class="flex items-center gap-2">
          <span
            class="w-6 h-6 rounded-md flex items-center justify-center font-bold text-xs shrink-0"
            :style="{ backgroundColor: `${scale.color}30`, color: '#ffffff', border: `1px solid ${scale.color}` }"
          >
            {{ scale.number }}
          </span>
          <span class="font-bold text-base text-white">{{ scale.name }}</span>
        </div>
        <span class="text-xs font-medium text-slate-300 bg-slate-800 px-2 py-0.5 rounded-full">
          {{ scale.shortName }}
        </span>
      </div>

      <!-- Core Question -->
      <p class="text-sm text-indigo-300 font-medium mb-3 leading-snug">
        {{ scale.question }}
      </p>

      <!-- Left & Right Poles Recap -->
      <div class="space-y-2.5 text-xs">
        <div class="p-2.5 rounded-lg bg-slate-800/80 border border-slate-700/70">
          <div class="font-bold text-white flex items-center gap-1.5 mb-1">
            <span class="w-2 h-2 rounded-full shrink-0" :style="{ backgroundColor: scale.color }"></span>
            <span>0 — {{ scale.leftPole }}</span>
          </div>
          <p class="text-slate-300 leading-relaxed">{{ scale.leftDesc }}</p>
          <p v-if="scale.linguisticMarkers?.left" class="text-slate-400 mt-1 italic">
            Signs: {{ scale.linguisticMarkers.left }}
          </p>
        </div>

        <div class="p-2.5 rounded-lg bg-slate-800/80 border border-slate-700/70">
          <div class="font-bold text-white flex items-center gap-1.5 mb-1">
            <span class="w-2 h-2 rounded-full bg-slate-400 shrink-0"></span>
            <span>10 — {{ scale.rightPole }}</span>
          </div>
          <p class="text-slate-300 leading-relaxed">{{ scale.rightDesc }}</p>
          <p v-if="scale.linguisticMarkers?.right" class="text-slate-400 mt-1 italic">
            Signs: {{ scale.linguisticMarkers.right }}
          </p>
        </div>
      </div>
    </div>
  </Teleport>
</template>
