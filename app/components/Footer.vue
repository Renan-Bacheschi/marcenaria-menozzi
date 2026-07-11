<template>
  <footer class="bg-white border-t" style="border-color: rgba(0,0,0,0.05)">
    <div class="max-w-6xl mx-auto px-6 lg:px-12 py-20">
      <div class="grid md:grid-cols-12 gap-12 mb-16">
        <!-- Logo and Tagline -->
        <div class="md:col-span-5">
          <div class="flex items-center gap-3 mb-6">
            <!--     TODO arrumar logo marcenaria, (retirar todos logo nuxt e criar tasks de desing)        -->
            <img src="/img.png" alt="Marcenaria Mennozi" class="h-10 w-10 opacity-80" />
            <div>
              <h3 class="tracking-wider" :style="{ fontFamily: 'var(--font-serif)', color: 'var(--text-dark)' }">
                Mennozi
              </h3>
            </div>
          </div>
          <p
            class="text-sm leading-loose italic max-w-xs mb-6"
            :style="{ fontFamily: 'var(--font-serif)', fontWeight: 300, color: 'var(--text-dark)' }"
          >
            Crafting timeless furniture with passion and precision since 2009
          </p>
<!--          TODO alterar fonte (Crafting)-->
          <div
            :style="{
              width: '80px',
              height: '1px',
              background: 'linear-gradient(to right, var(--accent-gold), transparent)'
            }"
          ></div>
        </div>

        <!-- Navigation -->
        <div class="md:col-span-3">
          <h4
            class="text-xs tracking-wider uppercase mb-6"
            :style="{ fontFamily: 'var(--font-sans)', fontWeight: 300, color: 'var(--text-light)' }"
          >
            Navigate
          </h4>
          <ul class="space-y-3" :style="{ fontFamily: 'var(--font-sans)', fontWeight: 300 }">
            <li v-for="item in navItems" :key="item.id">
              <button
                @click="scrollToSection(item.id)"
                class="text-sm transition-colors hover:text-[var(--deep-green)]"
                :style="{ color: 'var(--text-dark)' }"
              >
                {{ item.label }}
              </button>
            </li>
          </ul>
        </div>

        <!-- Contact -->
        <div class="md:col-span-4">
          <h4
            class="text-xs tracking-wider uppercase mb-6"
            :style="{ fontFamily: 'var(--font-sans)', fontWeight: 300, color: 'var(--text-light)' }"
          >
            Contact
          </h4>
          <div class="space-y-3 text-sm" :style="{ fontFamily: 'var(--font-sans)', fontWeight: 300, color: 'var(--text-dark)' }">
            <p>(11) 98765-4321</p>
            <p>contato@marcenariamennozi.com.br</p>
            <p class="leading-relaxed">
              Rua das Madeiras, 123<br />
              São Paulo - SP
            </p>
          </div>
        </div>
      </div>

      <!-- Bottom Bar -->
      <div class="pt-8" style="border-top: 1px solid rgba(0,0,0,0.05)">
        <div class="flex flex-col md:flex-row justify-between items-center gap-4">
          <p
            class="text-xs"
            :style="{ fontFamily: 'var(--font-sans)', fontWeight: 300, color: 'var(--text-light)' }"
          >
            © 2024 Marcenaria Mennozi. All rights reserved.
          </p>
          <div class="flex items-center gap-6">
            <div
              :style="{
                width: '60px',
                height: '1px',
                background: 'linear-gradient(to right, transparent, var(--accent-gold))'
              }"
            ></div>
            <a
              href="#"
              class="text-xs transition-colors hover:text-[var(--deep-green)]"
              :style="{ fontFamily: 'var(--font-sans)', fontWeight: 300, color: 'var(--text-light)' }"
            >
              Privacy Policy
            </a>
            <a
              href="#"
              class="text-xs transition-colors hover:text-[var(--deep-green)]"
              :style="{ fontFamily: 'var(--font-sans)', fontWeight: 300, color: 'var(--text-light)' }"
            >
              Terms
            </a>
          </div>
        </div>
      </div>
    </div>
  </footer>
</template>

<script setup lang="ts">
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
  }
}
</script>

