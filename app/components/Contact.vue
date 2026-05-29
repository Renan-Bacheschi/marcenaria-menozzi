<template>
  <section id="contato" class="py-16 bg-white">
    <Container size="lg">
      <!-- Cabeçalho -->
      <div class="mb-14">
        <p
          class="text-xs tracking-[0.3em] uppercase mb-6"
          :style="{
            fontFamily: 'var(--font-sans)',
            fontWeight: 300,
            color: 'var(--text-light)',
          }"
        >
          Contato
        </p>
        <Heading level="h2" variant="serif" align="left">
          Vamos dar vida à sua visão com artesanato sob medida
        </Heading>
        <Divider
          color="gold"
          width="120px"
          :style="{ marginTop: '2rem', background: 'linear-gradient(to right, transparent, var(--accent-gold), transparent)' }"
        />
      </div>

      <div class="grid md:grid-cols-2 gap-20">
        <!-- Esquerda - Informações de Contato -->
        <div class="space-y-10">
          <div v-for="(info, index) in contactInfo" :key="index">
            <div class="flex items-center gap-3 mb-4">
              <component
                :is="info.icon"
                class="w-5 h-5"
                :stroke-width="1"
                :style="{ color: 'var(--deep-green)' }"
              />
              <h3
                class="text-xs tracking-wider uppercase"
                :style="{
                  fontFamily: 'var(--font-sans)',
                  fontWeight: 300,
                  color: 'var(--text-light)',
                }"
              >
                {{ info.label }}
              </h3>
            </div>
            <div
              class="space-y-1"
              :style="{
                fontFamily: 'var(--font-sans)',
                fontWeight: 300,
                color: 'var(--text-dark)',
              }"
            >
              <p v-for="(detail, idx) in info.details" :key="idx">{{ detail }}</p>
            </div>
            <!-- Linha dourada pequena -->
            <Divider
              v-if="index < contactInfo.length - 1"
              color="gold"
              width="60px"
              :style="{
                marginTop: '2rem',
                background: 'linear-gradient(to right, var(--accent-gold), transparent)'
              }"
            />
          </div>
        </div>

        <!-- Direita - Formulário de Contato -->
        <div>
          <form
            @submit.prevent="handleSubmit"
            class="space-y-8"
            :style="{ fontFamily: 'var(--font-sans)' }"
          >
            <div class="grid grid-cols-2 gap-8">
              <div>
                <label
                  for="name"
                  class="block text-xs tracking-wider uppercase mb-3"
                  :style="{
                    fontWeight: 300,
                    color: 'var(--text-light)',
                  }"
                >
                  Nome
                </label>
                <input
                  type="text"
                  id="name"
                  v-model="formData.name"
                  required
                  class="w-full px-0 py-2 border-0 transition-colors bg-transparent focus:outline-none"
                  :style="{
                    fontWeight: 300,
                    borderBottom: '1px solid rgba(0,0,0,0.1)',
                    color: 'var(--text-dark)',
                  }"
                />
              </div>

              <div>
                <label
                  for="phone"
                  class="block text-xs tracking-wider uppercase mb-3"
                  :style="{
                    fontWeight: 300,
                    color: 'var(--text-light)',
                  }"
                >
                  Telefone
                </label>
                <input
                  type="tel"
                  id="phone"
                  v-model="formData.phone"
                  required
                  class="w-full px-0 py-2 border-0 transition-colors bg-transparent focus:outline-none"
                  :style="{
                    fontWeight: 300,
                    borderBottom: '1px solid rgba(0,0,0,0.1)',
                    color: 'var(--text-dark)',
                  }"
                />
              </div>
            </div>

            <div>
              <label
                for="email"
                class="block text-xs tracking-wider uppercase mb-3"
                :style="{
                  fontWeight: 300,
                  color: 'var(--text-light)',
                }"
              >
                E-mail
              </label>
              <input
                type="email"
                id="email"
                v-model="formData.email"
                required
                class="w-full px-0 py-2 border-0 transition-colors bg-transparent focus:outline-none"
                :style="{
                  fontWeight: 300,
                  borderBottom: '1px solid rgba(0,0,0,0.1)',
                  color: 'var(--text-dark)',
                }"
              />
            </div>

            <div>
              <label
                for="message"
                class="block text-xs tracking-wider uppercase mb-3"
                :style="{
                  fontWeight: 300,
                  color: 'var(--text-light)',
                }"
              >
                Mensagem
              </label>
              <textarea
                id="message"
                v-model="formData.message"
                required
                rows="4"
                class="w-full px-0 py-2 border-0 transition-colors resize-none bg-transparent focus:outline-none"
                :style="{
                  fontWeight: 300,
                  borderBottom: '1px solid rgba(0,0,0,0.1)',
                  color: 'var(--text-dark)',
                }"
              ></textarea>
            </div>

            <Button
              variant="primary"
              size="lg"
              fullWidth
              type="submit"
            >
              Enviar Mensagem
            </Button>
          </form>
        </div>
      </div>

      <!-- Divisória Hairline -->
      <Divider
        color="gold"
        width="200px"
        :style="{
          margin: '4rem auto 0',
          background: 'linear-gradient(to right, transparent, var(--accent-gold), transparent)'
        }"
      />
    </Container>
  </section>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import { MapPin, Phone, Mail } from 'lucide-vue-next'
import { Button, Container, Heading, Divider } from './ui'

// Dados do formulário
const formData = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
})

// Manipulador de envio do formulário
const handleSubmit = () => {
  alert('Mensagem enviada! Entraremos em contato em breve.')
  formData.value = {
    name: '',
    email: '',
    phone: '',
    message: '',
  }
}

// Informações de contato
// TODO adc link google mais na localização, deixar visivel que é "clicavel"
const contactInfo = [
  {
    icon: MapPin,
    label: 'Localização',
    details: [
      'Av Tiete, 123',
      'Vila Gerty',
      'São Caetano Do Sul - SP, 01234-567',
    ],
  },
  {
    icon: Phone,
    label: 'Telefone',
    details: ['(11) 98765-4321', '(11) 3456-7890'],
  },
  {
    icon: Mail,
    label: 'E-mail',
    details: ['contato@marcenariamennozi.com.br'],
  },
]
</script>

