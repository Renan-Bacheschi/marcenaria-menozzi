<template>
  <nav class="fixed top-0 left-0 right-0 z-50 bg-white/60 backdrop-blur-md">
    <div class="max-w-7xl mx-auto px-6 lg:px-12">
      <div class="flex items-center justify-between h-20">
        <!-- Logo and Title - Far Left -->
        <button
          @click="scrollToSection('inicio')"
          class="flex items-center gap-3 group"
        >
          <img src="/img.png" alt="Mennozi" class="h-10 w-10" /> // TODO
          <span
            class="text-2xl italic tracking-wide text-[var(--text-dark)]"
            :style="{ fontFamily: 'var(--font-serif)', fontWeight: 300 }"
          >
            Mennozi
          </span>
        </button>

        <!-- Navigation Links - Right -->
        <div class="hidden md:flex items-center gap-10">
          <button
            v-for="item in navItems"
            :key="item.id"
            @click="scrollToSection(item.id)"
            class="text-sm text-[var(--text-light)] hover:text-[var(--deep-green)] transition-colors"
            :style="{ fontFamily: 'var(--font-sans)', fontWeight: 300, letterSpacing: '0.05em' }"
          >
            {{ item.label }}
          </button>
        </div>

        <!-- Mobile Menu Button -->
        <button
          @click="isMenuOpen = !isMenuOpen"
          class="md:hidden text-[var(--text-dark)]"
        >
          <Menu v-if="!isMenuOpen" :size="24" />
          <X v-else :size="24" />
        </button>
      </div>
    </div>

    <!-- Mobile Menu -->
    <div v-if="isMenuOpen" class="md:hidden bg-white/95 backdrop-blur-xl border-t border-white/20">
      <div class="px-6 py-6 space-y-4">
        <button
          v-for="item in navItems"
          :key="item.id"
          @click="scrollToSection(item.id)"
          class="block w-full text-left text-sm text-[var(--text-light)] hover:text-[var(--deep-green)] transition-colors py-2"
          :style="{ fontFamily: 'var(--font-sans)', fontWeight: 300 }"
        >
          {{ item.label }}
        </button>
      </div>
    </div>
  </nav>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import { Menu, X } from 'lucide-vue-next'

const isMenuOpen = ref(false)

const navItems = [
  { id: 'inicio', label: 'Home' },
  { id: 'sobre', label: 'About' },
  { id: 'projetos', label: 'Portfolio' },
  { id: 'servicos', label: 'Services' },
  { id: 'contato', label: 'Contact' },
]

const scrollToSection = (id: string) => {
  const element = document.getElementById(id)
  if (element) {
    element.scrollIntoView({ behavior: 'smooth' })
    isMenuOpen.value = false
  }
}
</script>

