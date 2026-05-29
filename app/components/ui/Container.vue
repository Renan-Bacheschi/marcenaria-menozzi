<!--
  Componente: Container (Container Responsivo)
  Descrição: Container com largura máxima e padding responsivo
  Uso: <Container size="sm|md|lg|xl|full">Conteúdo</Container>
-->
<template>
  <div :class="containerClasses">
    <slot />
  </div>
</template>

<script setup lang="ts">
import { computed } from 'vue'

// Props do componente
interface Props {
  size?: 'sm' | 'md' | 'lg' | 'xl' | 'full'
  padding?: boolean
}

const props = withDefaults(defineProps<Props>(), {
  size: 'xl',
  padding: true
})

// Classes do container baseadas nas props
const containerClasses = computed(() => {
  const baseClasses = 'mx-auto'

  // Tamanhos
  const sizeClasses = {
    sm: 'max-w-3xl',
    md: 'max-w-5xl',
    lg: 'max-w-6xl',
    xl: 'max-w-7xl',
    full: 'w-full'
  }

  const paddingClass = props.padding ? 'px-6 lg:px-12' : ''

  return [
    baseClasses,
    sizeClasses[props.size],
    paddingClass
  ].join(' ')
})
</script>

