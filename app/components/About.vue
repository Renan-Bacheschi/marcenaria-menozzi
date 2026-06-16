<template>
  <section id="sobre" class="py-12 bg-white">
    <Container size="lg">
      <!-- Divisória Hairline -->
      <Divider
        color="gold"
        width="200px"
        :style="{
          margin: '0 auto 2rem',
          background: 'linear-gradient(to right, transparent, var(--accent-gold), transparent)'
        }"
      />

      <!-- Cabeçalho -->
      <div class="text-center mb-12">
        <p
          class="text-xs tracking-[0.3em] uppercase mb-6"
          :style="{ fontFamily: 'var(--font-sans)', fontWeight: 300, color: 'var(--text-light)' }"
        >
          Sobre
        </p>
        <Heading level="h2" variant="serif" align="center">
          Situada no coração <span :style="{ color: 'var(--deep-green)' }">do</span> centro
          <br />
          de São Paulo, <span class="not-italic">esta marcenaria</span>
        </Heading>
        <Divider
          color="gold"
          width="120px"
          :style="{
            margin: '2rem auto 0',
            background: 'linear-gradient(to right, transparent, var(--accent-gold), transparent)'
          }"
        />
      </div>

      <!-- Conteúdo Principal -->
      <div class="grid md:grid-cols-2 gap-20">
        <!-- Esquerda - Descrição -->
        <div
          class="space-y-6"
          :style="{ fontFamily: 'var(--font-sans)', fontWeight: 300 }"
        >
          <p class="text-base leading-loose" :style="{ color: 'var(--text-dark)' }">
            <span class="capitalize" :style="{ fontFamily: 'var(--font-serif)' }">
              A Marcenaria Mennozi combina
            </span>{" "}
            artesanato tradicional com sensibilidade de design moderno.
            Cada peça conta uma história de dedicação e arte transmitida
            através de gerações da familia Mennozi.
          </p>
          <p class="text-base leading-loose" :style="{ color: 'var(--text-dark)' }">
            A oficina mescla perfeitamente o charme rústico com a elegância contemporânea,
            criando móveis sob medida que transformam espaços em refúgios de
            conforto sofisticado.
          </p>
          <p class="text-base leading-loose" :style="{ color: 'var(--text-dark)' }">
            Cada projeto começa com madeiras nobres cuidadosamente selecionadas,
            adquiridas de forma sustentável e tratadas com o respeito que merecem.
            O resultado são móveis feitos para durar gerações.
          </p>
        </div>

        <!-- Direita - Destaques -->
        <div
          class="pl-12"
          style="border-left: 1px solid rgba(0,0,0,0.08)"
        >
          <h3
            class="text-2xl mb-8 italic"
            :style="{ fontFamily: 'var(--font-serif)', fontWeight: 300, color: 'var(--text-dark)' }"
          >
            O ambiente equilibra elegância moderna com charme rústico
          </h3>
          <p
            class="text-sm leading-loose mb-8"
            :style="{ fontFamily: 'var(--font-sans)', fontWeight: 300, color: 'var(--text-light)' }"
          >
            Perfeito para quem busca móveis atemporais que combinam funcionalidade
            com beleza, ou simplesmente uma adição refinada ao seu espaço.
          </p>
          <div class="space-y-4">
            <div class="flex items-center gap-3 text-sm" :style="{ color: 'var(--text-dark)' }">
              <div class="w-1.5 h-1.5 rounded-full" :style="{ background: 'var(--deep-green)' }"></div>
              <span :style="{ fontFamily: 'var(--font-sans)', fontWeight: 300 }">
                Artesanato artesanal
              </span>
            </div>
            <div class="flex items-center gap-3 text-sm" :style="{ color: 'var(--text-dark)' }">
              <div class="w-1.5 h-1.5 rounded-full" :style="{ background: 'var(--deep-green)' }"></div>
              <span :style="{ fontFamily: 'var(--font-sans)', fontWeight: 300 }">
                Materiais sustentáveis
              </span>
            </div>
            <div class="flex items-center gap-3 text-sm" :style="{ color: 'var(--text-dark)' }">
              <div class="w-1.5 h-1.5 rounded-full" :style="{ background: 'var(--deep-green)' }"></div>
              <span :style="{ fontFamily: 'var(--font-sans)', fontWeight: 300 }">
                Soluções de design sob medida
              </span>
            </div>
          </div>
        </div>
      </div>

      <!-- Divisória Hairline -->
      <Divider
        color="gold"
        width="200px"
        :style="{
          margin: '3rem auto 0',
          background: 'linear-gradient(to right, transparent, var(--accent-gold), transparent)'
        }"
      />
    </Container>
  </section>
</template>

<script setup lang="ts">
import { Container, Heading, Divider } from './ui'
</script>

