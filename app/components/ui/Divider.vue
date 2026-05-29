<!--
  Componente: Divider (Linha Divisória Decorativa)
  Descrição: Linha horizontal decorativa com variantes de cor
  Uso: <Divider color="gold|green|gray" />
-->
<template>
  <div :class="dividerClasses" :style="dividerStyle" />
</template>

<script setup lang="ts">
import { computed } from 'vue'

// Props do componente
interface Props {
  color?: 'gold' | 'green' | 'gray'
  width?: string
  height?: string
  vertical?: boolean
}

const props = withDefaults(defineProps<Props>(), {
  color: 'gold',
  width: '100%',
  height: '1px',
  vertical: false
})

// Classes do divider
const dividerClasses = computed(() => {
  return props.vertical ? 'h-full' : 'w-full'
})

// Estilo do divider
const dividerStyle = computed(() => {
  const colors = {
    gold: '#C9A66B',
    green: '#2D4A3E',
    gray: 'rgba(45, 74, 62, 0.12)'
  }

  if (props.vertical) {
    return {
      width: props.height,
      height: props.width,
      backgroundColor: colors[props.color]
    }
  }

  return {
    width: props.width,
    height: props.height,
    backgroundColor: colors[props.color]
  }
})
</script>

