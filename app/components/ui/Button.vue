<!--
  Componente: Button (Botão Genérico)
  Descrição: Botão reutilizável com variantes de estilo
  Uso: <Button variant="primary|secondary|outline">Texto</Button>
-->
<template>
  <button
    :class="buttonClasses"
    :disabled="disabled"
    @click="$emit('click', $event)"
  >
    <slot />
  </button>
</template>

<script setup lang="ts">
import { computed } from 'vue'

// Props do componente
interface Props {
  variant?: 'primary' | 'secondary' | 'outline' | 'ghost'
  size?: 'sm' | 'md' | 'lg'
  disabled?: boolean
  fullWidth?: boolean
}

const props = withDefaults(defineProps<Props>(), {
  variant: 'primary',
  size: 'md',
  disabled: false,
  fullWidth: false
})

defineEmits<{
  click: [event: MouseEvent]
}>()

// Classes do botão baseadas nas props
const buttonClasses = computed(() => {
  const baseClasses = 'rounded-full transition-all duration-300 font-sans uppercase tracking-[0.15em]'

  // Tamanhos
  const sizeClasses = {
    sm: 'px-6 py-2 text-xs',
    md: 'px-8 py-3 text-sm',
    lg: 'px-10 py-4 text-base'
  }

  // Variantes
  const variantClasses = {
    primary: 'bg-[#2D4A3E] text-white hover:bg-[#1f3329]',
    secondary: 'bg-[#C9A66B] text-white hover:bg-[#b89559]',
    outline: 'border border-[#C9A66B] text-[#2D4A3E] bg-transparent hover:shadow-md',
    ghost: 'text-[#2D4A3E] bg-transparent hover:bg-gray-100'
  }

  const widthClass = props.fullWidth ? 'w-full' : ''
  const disabledClass = props.disabled ? 'opacity-50 cursor-not-allowed' : 'hover:shadow-lg cursor-pointer'

  return [
    baseClasses,
    sizeClasses[props.size],
    variantClasses[props.variant],
    widthClass,
    disabledClass
  ].join(' ')
})
</script>

<style scoped>
button {
  font-family: var(--font-sans);
  font-weight: 300;
}
</style>

