<!--
  Componente: Badge (Etiqueta/Tag)
  Descrição: Badge reutilizável para tags e categorias
  Uso: <Badge variant="default|success|warning">Texto</Badge>
-->
<template>
  <span :class="badgeClasses">
    <slot />
  </span>
</template>

<script setup lang="ts">
import { computed } from 'vue'

// Props do componente
interface Props {
  variant?: 'default' | 'success' | 'warning' | 'outline'
  size?: 'sm' | 'md' | 'lg'
}

const props = withDefaults(defineProps<Props>(), {
  variant: 'default',
  size: 'md'
})

// Classes do badge baseadas nas props
const badgeClasses = computed(() => {
  const baseClasses = 'inline-flex items-center rounded-full font-sans uppercase tracking-[0.15em]'

  // Tamanhos
  const sizeClasses = {
    sm: 'px-2 py-1 text-[10px]',
    md: 'px-3 py-1.5 text-xs',
    lg: 'px-4 py-2 text-sm'
  }

  // Variantes
  const variantClasses = {
    default: 'bg-[#2D4A3E]/10 text-[#2D4A3E]',
    success: 'bg-[#C9A66B]/10 text-[#C9A66B]',
    warning: 'bg-orange-100 text-orange-700',
    outline: 'border border-[#C9A66B] text-[#2D4A3E] bg-transparent'
  }

  return [
    baseClasses,
    sizeClasses[props.size],
    variantClasses[props.variant]
  ].join(' ')
})
</script>

<style scoped>
span {
  font-family: var(--font-sans);
  font-weight: 300;
}
</style>

