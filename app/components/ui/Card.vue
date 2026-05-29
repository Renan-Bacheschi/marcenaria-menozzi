<!--
  Componente: Card (Cartão Genérico)
  Descrição: Cartão reutilizável para exibir conteúdo com imagem
  Uso: <Card :image="url" :title="texto" :subtitle="texto" />
-->
<template>
  <div class="group cursor-pointer" @click="$emit('click')">
    <!-- Imagem -->
    <div
      class="relative overflow-hidden mb-4 bg-gray-50"
      :style="`aspect-ratio: ${aspectRatio}; border-radius: 12px;`"
    >
      <NuxtImg
        :src="image"
        :alt="title || 'Projeto Marcenaria Menozzi'"
        format="webp"
        quality="90"
        loading="lazy"
        sizes="sm:100vw md:50vw lg:400px"
        densities="x1 x2"
        class="w-full h-full object-cover group-hover:scale-[1.05] transition-transform duration-700 ease-out"
      />
      <!-- Overlay ao passar o mouse -->
      <div
        class="absolute inset-0 bg-[#C9A66B]/0 group-hover:bg-[#C9A66B]/8 transition-all duration-700"
        style="border-radius: 12px"
      />
    </div>

    <!-- Conteúdo -->
    <div class="space-y-2 px-1">
      <p
        v-if="subtitle"
        class="text-xs tracking-[0.2em] uppercase"
        style="font-family: var(--font-sans); font-weight: 300; color: #6B6B6B"
      >
        {{ subtitle }}
      </p>

      <h3
        v-if="title"
        class="text-lg font-serif italic"
        style="font-family: var(--font-serif); font-weight: 300; color: #2D4A3E"
      >
        {{ title }}
      </h3>

      <!-- Linha decorativa com localização -->
      <div v-if="location" class="flex items-center gap-3">
        <div
          class="group-hover:w-12 transition-all duration-500"
          style="width: 32px; height: 1px; background: #C9A66B"
        />
        <p
          class="text-sm"
          style="font-family: var(--font-sans); font-weight: 300; color: #6B6B6B"
        >
          {{ location }}
        </p>
      </div>

      <!-- Slot para conteúdo adicional -->
      <slot />
    </div>
  </div>
</template>

<script setup lang="ts">
// Props do componente
interface Props {
  image: string
  title?: string
  subtitle?: string
  location?: string
  aspectRatio?: string
}

withDefaults(defineProps<Props>(), {
  aspectRatio: '3/4'
})

defineEmits<{
  click: []
}>()
</script>

