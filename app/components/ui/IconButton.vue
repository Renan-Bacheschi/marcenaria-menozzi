<!--
  Componente: IconButton (Botão de Ícone)
  Descrição: Botão circular apenas com ícone, usado em navegação
  Uso: <IconButton @click="handler"><ChevronLeft /></IconButton>
-->
<template>
  <button
    :class="buttonClasses"
    :disabled="disabled"
    :aria-label="ariaLabel"
    @click="$emit('click', $event)"
  >
    <slot />
  </button>
</template>

<script setup lang="ts">
import { computed } from 'vue'

// Props do componente
interface Props {
  size?: 'sm' | 'md' | 'lg'
  variant?: 'default' | 'ghost' | 'outline'
  disabled?: boolean
  ariaLabel?: string
}

const props = withDefaults(defineProps<Props>(), {
  size: 'md',
  variant: 'ghost',
  disabled: false,
  ariaLabel: 'Button'
})

defineEmits<{
  click: [event: MouseEvent]
}>()

// Classes do botão baseadas nas props
const buttonClasses = computed(() => {
  const baseClasses = 'flex items-center justify-center rounded-full transition-all duration-300'

  // Tamanhos
  const sizeClasses = {
    sm: 'w-6 h-6',
    md: 'w-8 h-8',
    lg: 'w-10 h-10'
  }

  // Variantes
  const variantClasses = {
    default: 'bg-[#C9A66B] text-white hover:bg-[#b89559]',
    ghost: 'bg-transparent text-[#C9A66B] hover:bg-gray-100',
    outline: 'border border-[#C9A66B] text-[#C9A66B] bg-transparent hover:bg-[#C9A66B]/10'
  }

  const disabledClass = props.disabled ? 'opacity-50 cursor-not-allowed' : 'cursor-pointer'

  return [
    baseClasses,
    sizeClasses[props.size],
    variantClasses[props.variant],
    disabledClass
  ].join(' ')
})
</script>

