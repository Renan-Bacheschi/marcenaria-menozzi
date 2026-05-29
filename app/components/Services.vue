<template>
  <section id="servicos" class="py-12 bg-white">
    <Container size="lg">
      <!-- Cabeçalho -->
      <div class="mb-12">
        <p
          class="text-xs tracking-[0.3em] uppercase mb-6"
          :style="{ fontFamily: 'var(--font-sans)', fontWeight: 300, color: 'var(--text-light)' }"
        >
          Serviços
        </p>
        <Heading level="h2" variant="serif" align="left">
          Nossos serviços abrangentes de marcenaria atendem espaços residenciais e comerciais
        </Heading>
        <Divider
          color="gold"
          width="120px"
          :style="{
            marginTop: '2rem',
            background: 'linear-gradient(to right, transparent, var(--accent-gold), transparent)'
          }"
        />
      </div>

      <!-- Grid de Serviços -->
      <div class="grid md:grid-cols-2 gap-12">
        <div
          v-for="(service, index) in services"
          :key="index"
          class="group"
        >
          <div class="flex gap-6">
            <!-- Número com Efeito Dourado ao Hover -->
            <div
              class="text-5xl transition-colors duration-500 group-hover:text-[var(--accent-gold)]"
              :style="{
                fontFamily: 'var(--font-serif)',
                fontWeight: 300,
                color: 'rgba(0,0,0,0.1)'
              }"
            >
              {{ service.number }}
            </div>

            <!-- Conteúdo -->
            <div class="flex-1 pt-2">
              <h3
                class="text-2xl mb-2"
                :style="{ fontFamily: 'var(--font-serif)', fontWeight: 400, color: 'var(--text-dark)' }"
              >
                {{ service.title }}
              </h3>
              <p
                class="text-xs tracking-wider uppercase mb-4"
                :style="{ fontFamily: 'var(--font-sans)', fontWeight: 300, color: 'var(--text-light)' }"
              >
                {{ service.subtitle }}
              </p>
              <p
                class="text-sm leading-relaxed italic"
                :style="{ fontFamily: 'var(--font-serif)', fontWeight: 300, color: 'var(--text-dark)' }"
              >
                {{ service.description }}
              </p>
              <Divider
                color="gold"
                :width="`${index % 2 === 0 ? '32px' : '48px'}`"
                :style="{
                  marginTop: '1.5rem',
                  transition: 'width 0.5s'
                }"
                class="group-hover:!w-16"
              />
            </div>
          </div>
        </div>
      </div>
    </Container>
  </section>
</template>

<script setup lang="ts">
import { Container, Heading, Divider } from './ui'

// Lista de serviços
const services = [
  {
    number: '01',
    title: 'Cozinhas',
    subtitle: 'Espaços Culinários',
    description: 'Elegância funcional para o coração da sua casa, onde design encontra praticidade.',
  },
  {
    number: '02',
    title: 'Quartos',
    subtitle: 'Santuários Pessoais',
    description: 'Espaços íntimos criados para conforto, descanso e expressão pessoal refinada.',
  },
  {
    number: '03',
    title: 'Salas de Estar',
    subtitle: 'Reuniões Sociais',
    description: 'Mobiliário sofisticado que cria o ambiente perfeito para conexão.',
  },
  {
    number: '04',
    title: 'Home Office',
    subtitle: 'Refúgios Produtivos',
    description: 'Espaços de trabalho inspiradores que mesclam conforto com estética profissional.',
  },
  {
    number: '05',
    title: 'Closets',
    subtitle: 'Luxo Organizado',
    description: 'Soluções de armazenamento sob medida que transformam organização em arte.',
  },
  {
    number: '06',
    title: 'Corporativo',
    subtitle: 'Espaços Profissionais',
    description: 'Móveis executivos que refletem sofisticação e identidade corporativa.',
  },
]
</script>

