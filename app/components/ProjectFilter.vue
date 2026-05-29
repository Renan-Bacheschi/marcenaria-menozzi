<template>
  <div class="space-y-6">
    <!-- Filtro de Categoria -->
    <div class="flex justify-center items-center gap-8 flex-wrap">
      <button
          v-for="filter in filters"
          :key="filter"
          @click="$emit('filterChange', filter)"
          class="relative text-sm transition-colors pb-2 uppercase tracking-[0.15em]"
          :style="`
          font-family: var(--font-sans);
          font-weight: 300;
          color: ${activeFilter === filter ? '#2D4A3E' : '#6B6B6B'};
        `"
      >
        {{ filter === 'Featured' ? 'DESTAQUES' : filter === 'All' ? 'TODOS' : filter }}
        <!-- Sublinhado dourado para estado ativo -->
        <div
            v-if="activeFilter === filter"
            class="absolute bottom-0 left-0 right-0"
            style="height: 1px; background: #C9A66B"
        >
        </div>
      </button>
    </div>

    <!-- Filtro de Cor - Tons de Madeira -->
    <div class="flex justify-center items-center gap-4">
      <button
          v-for="woodColor in woodColors"
          :key="woodColor.name"
          @click="$emit('colorChange', woodColor.name)"
          class="group relative flex flex-col items-center"
          :aria-label="woodColor.label"
      >
        <!-- Círculo de Cor -->
        <div
            class="w-6 h-6 rounded-full border-2 transition-all duration-300"
            :style="`
            background-color: ${woodColor.color};
            border-color: ${activeColor === woodColor.name ? '#C9A66B' : 'transparent'};
            box-shadow: ${activeColor === woodColor.name ? '0 0 0 1px #C9A66B' : 'none'};
          `"
        ></div>
        <!-- Sublinhado dourado para estado ativo -->
        <div
            v-if="activeColor === woodColor.name"
            class="absolute -bottom-2"
            style="width: 24px; height: 1px; background: #C9A66B"
        ></div>
        <!-- Tooltip ao passar o mouse -->
        <span
            class="absolute -bottom-8 text-xs opacity-0 group-hover:opacity-100 transition-opacity whitespace-nowrap"
            style="font-family: var(--font-sans); font-weight: 300; color: #6B6B6B"
        >
          {{ woodColor.label }}
        </span>
      </button>
    </div>
  </div>
</template>

<script setup lang="ts">
// Props do componente
interface Props {
  activeFilter: string
  activeColor: string
}

defineProps<Props>()

defineEmits<{
  filterChange: [filter: string]
  colorChange: [color: string]
}>()

// Opções de filtros
const filters = ["Featured", "All", "Kitchen", "Living Room", "Bedroom", "Office"]

// Opções de cores de madeira
const woodColors = [
  {name: "All", color: "#D4D4D4", label: "All Tones"},
  {name: "Light Oak", color: "#E8D5B7", label: "Light Oak"},
  {name: "Walnut", color: "#8B5A3C", label: "Walnut"},
  {name: "Dark Mahogany", color: "#4A2511", label: "Dark Mahogany"},
  {name: "Ebony", color: "#2C2416", label: "Ebony"},
  {name: "Cherry", color: "#B85C4A", label: "Cherry"},
]
</script>


