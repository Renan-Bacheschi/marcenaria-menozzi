<template>
  <section
    id="inicio"
    class="relative min-h-screen flex items-center justify-center overflow-hidden pt-20"
  >
    <!-- Vibrant Background Image -->
    <div class="absolute inset-0">
      <img
        src="https://images.unsplash.com/photo-1758548157275-d939cf0f0e32?crop=entropy&cs=tinysrgb&fit=max&fm=jpg&ixid=M3w3Nzg4Nzd8MHwxfHNlYXJjaHwxfHxwcmVtaXVtJTIwd29vZCUyMGZ1cm5pdHVyZSUyMGJyaWdodHxlbnwxfHx8fDE3Njg5MTM5NjR8MA&ixlib=rb-4.1.0&q=80&w=1080"
        alt="Premium Wood Project"
        class="w-full h-full object-cover brightness-90"
      />
      <!-- Gradient overlay for text legibility -->
      <div class="absolute inset-0 bg-gradient-to-b from-black/30 via-black/20 to-black/40"></div>
    </div>

    <!-- Content -->
    <div class="relative z-10 max-w-5xl mx-auto px-6 text-center">
      <div>
        <!-- Subtítulo - Elegante e Visível -->
        <p
          class="text-xs tracking-[0.35em] uppercase text-white/95 mb-8"
          :style="{ fontFamily: 'var(--font-sans)', fontWeight: 300, letterSpacing: '0.35em' }"
        >
          Marcenaria Mennozi · DESDE 1980
        </p>

        <!-- Título Principal -->
        <h1
          class="mb-8"
          :style="{ fontFamily: 'var(--font-serif)' }"
        >
          <span class="block text-5xl md:text-7xl lg:text-8xl leading-[1.1] mb-3 text-white" :style="{ fontWeight: 300 }">
            Celebração <span class="italic">do</span>
          </span>
          <span class="block text-5xl md:text-7xl lg:text-8xl leading-[1.1] text-white" :style="{ fontWeight: 300 }">
            Artesanato <span class="italic text-[var(--accent-gold)]">e</span> Tradição
          </span>
        </h1>

        <!-- Divisória Hairline Gradiente -->
        <div
          class="mx-auto mb-10"
          :style="{
            width: '160px',
            height: '1px',
            background: 'linear-gradient(to right, transparent, var(--accent-gold), transparent)'
          }"
        ></div>

        <!-- Descrição -->
        <p
          class="text-base md:text-lg text-white/95 max-w-2xl mx-auto mb-12 leading-relaxed italic"
          :style="{ fontFamily: 'var(--font-serif)', fontWeight: 300 }"
        >
          Situada no coração de São Paulo, esta marcenaria combina carpintaria tradicional
          com sensibilidade de design moderno, elaborada com paixão e
          precisão por artesãos experientes.
        </p>

        <!-- Botões de Chamada para Ação -->
        <div
          class="flex flex-col sm:flex-row gap-4 justify-center items-center"
        >
          <button
            @click="scrollToContact"
            class="px-10 py-4 bg-white text-[var(--text-dark)] hover:bg-white/90 transition-colors duration-500 text-xs tracking-[0.2em] uppercase"
            :style="{ fontFamily: 'var(--font-sans)', fontWeight: 300 }"
          >
            Solicitar Orçamento
          </button>
          <button
            @click="scrollToProjects"
            class="px-10 py-4 bg-white/20 backdrop-blur-md border border-white/30 text-white hover:bg-white/30 hover:border-[var(--accent-gold)]/50 transition-all duration-500 text-xs tracking-[0.2em] uppercase"
            :style="{ fontFamily: 'var(--font-sans)', fontWeight: 300 }"
          >
            Ver Projetos
          </button>
        </div>
      </div>

      <!-- Indicador de Rolagem -->
      <div class="absolute bottom-12 left-1/2 -translate-x-1/2">
        <div class="w-px h-16 bg-gradient-to-b from-transparent via-white/50 to-transparent"></div>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
const scrollToContact = () => {
  const element = document.getElementById('contato')
  if (element) {
    element.scrollIntoView({ behavior: 'smooth' })
  }
}

const scrollToProjects = () => {
  const element = document.getElementById('projetos')
  if (element) {
    element.scrollIntoView({ behavior: 'smooth' })
  }
}
</script>

