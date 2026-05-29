<!--
  Componente: Heading (Cabeçalho Tipográfico)
  Descrição: Título reutilizável com variantes de tamanho e estilo
  Uso: <Heading level="h1|h2|h3" variant="serif|sans">Texto</Heading>
-->
<template>
  <component :is="level" :class="headingClasses">
    <slot />
  </component>
</template>

<script setup lang="ts">
import { computed } from 'vue'

// Props do componente
interface Props {
  level?: 'h1' | 'h2' | 'h3' | 'h4' | 'h5' | 'h6'
  variant?: 'serif' | 'sans'
  align?: 'left' | 'center' | 'right'
}

const props = withDefaults(defineProps<Props>(), {
  level: 'h2',
  variant: 'serif',
  align: 'left'
})

// Classes do heading baseadas nas props
const headingClasses = computed(() => {
  const baseClasses = 'leading-tight'

  // Estilos de fonte
  const fontClasses = {
    serif: 'font-serif italic',
    sans: 'font-sans uppercase tracking-[0.15em]'
  }

  // Tamanhos por nível
  const sizeClasses = {
    h1: 'text-6xl md:text-7xl',
    h2: 'text-4xl md:text-5xl',
    h3: 'text-2xl md:text-3xl',
    h4: 'text-xl md:text-2xl',
    h5: 'text-lg md:text-xl',
    h6: 'text-base md:text-lg'
  }

  // Alinhamento
  const alignClasses = {
    left: 'text-left',
    center: 'text-center',
    right: 'text-right'
  }

  return [
    baseClasses,
    fontClasses[props.variant],
    sizeClasses[props.level],
    alignClasses[props.align]
  ].join(' ')
})
</script>

<style scoped>
h1, h2, h3, h4, h5, h6 {
  color: var(--text-dark);
  font-weight: 300;
}

.font-serif {
  font-family: var(--font-serif);
}

.font-sans {
  font-family: var(--font-sans);
}
</style>

