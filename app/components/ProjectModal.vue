<template>
  <Transition name="modal">
    <div
        v-if="isOpen && project"
        class="fixed inset-0 z-50 flex items-center justify-center p-4 md:p-8"
        @click="handleClose"
    >
      <!-- Fundo desfocado -->
      <div
          class="absolute inset-0 bg-black/70"
          style="backdrop-filter: blur(20px)"
      />

      <!-- Container do Modal - Ilha Flutuante -->
      <div
          class="relative overflow-hidden"
          style="
          width: 90%;
          height: 95%;
          max-width: 90%;
          background-color: #FAFAF8;
          border-radius: 20px;
          box-shadow: 0 20px 60px rgba(0,0,0,0.3);
        "
          @click.stop
      >
        <!-- Botão Fechar - X Dourado -->
        <button
            @click="handleClose"
            class="absolute top-6 right-6 z-50 w-10 h-10 flex items-center justify-center rounded-full transition-all duration-300 hover:bg-black/5"
            style="color: #C9A66B"
        >
          <X :size="20" :stroke-width="1.5"/>
        </button>

        <!-- Conteúdo Principal - Divisão 65/35 -->
        <div class="flex flex-col md:flex-row h-full">
          <!-- Lado Esquerdo - Galeria (65%) - Dois Estados -->
          <div class="w-full md:w-[65%] relative p-8 md:p-12 overflow-hidden">
            <Transition name="fade" mode="out-in">
              <!-- Estado 1: Grid Geométrico Assimétrico -->
              <div
                  v-if="isGridView"
                  key="grid"
                  class="w-full h-full grid grid-cols-12 grid-rows-12 gap-3"
              >
                <!-- Imagem Principal Grande - Superior Esquerda -->
                <div
                    class="col-span-7 row-span-6 relative overflow-hidden group cursor-pointer"
                    style="border-radius: 16px"
                    @click="selectImage(0)"
                >
                  <NuxtImg
                      :src="galleryImages[0]"
                      :alt="project.title"
                      class="w-full h-full object-cover transition-transform duration-500 group-hover:scale-105"
                      loading="lazy"
                  />
                </div>

                <!-- Imagem Alta - Superior Direita -->
                <div
                    v-if="galleryImages[1]"
                    class="col-span-5 row-span-7 relative overflow-hidden group cursor-pointer"
                    style="border-radius: 16px"
                    @click="selectImage(1)"
                >
                  <NuxtImg
                      :src="galleryImages[1]"
                      :alt="project.title"
                      class="w-full h-full object-cover transition-transform duration-500 group-hover:scale-105"
                      loading="lazy"
                  />
                </div>

                <!-- Imagem Média - Meio Esquerda -->
                <div
                    v-if="galleryImages[2]"
                    class="col-span-4 row-span-5 relative overflow-hidden group cursor-pointer"
                    style="border-radius: 16px"
                    @click="selectImage(2)"
                >
                  <NuxtImg
                      :src="galleryImages[2]"
                      :alt="project.title"
                      class="w-full h-full object-cover transition-transform duration-500 group-hover:scale-105"
                      loading="lazy"
                  />
                </div>

                <!-- Imagem Pequena - Meio Centro -->
                <div
                    v-if="galleryImages[3]"
                    class="col-span-3 row-span-5 relative overflow-hidden group cursor-pointer"
                    style="border-radius: 16px"
                    @click="selectImage(3)"
                >
                  <NuxtImg
                      :src="galleryImages[3]"
                      :alt="project.title"
                      class="w-full h-full object-cover transition-transform duration-500 group-hover:scale-105"
                      loading="lazy"
                  />
                </div>

                <!-- Imagem Larga - Inferior Direita -->
                <div
                    v-if="galleryImages[4]"
                    class="col-span-5 row-span-4 relative overflow-hidden group cursor-pointer"
                    style="border-radius: 16px"
                    @click="selectImage(4)"
                >
                  <NuxtImg
                      :src="galleryImages[4]"
                      :alt="project.title"
                      class="w-full h-full object-cover transition-transform duration-500 group-hover:scale-105"
                      loading="lazy"
                  />
                </div>
              </div>

              <!-- Estado 2: Imagem Única em Tela Cheia -->
              <div
                  v-else
                  key="single"
                  class="w-full h-full flex items-center justify-center"
              >
                <div
                    class="relative w-full h-full overflow-hidden"
                    style="border-radius: 16px"
                >
                  <NuxtImg
                      :src="galleryImages[currentImageIndex!]"
                      :alt="project.title"
                      class="w-full h-full object-contain"
                      loading="lazy"
                  />
                </div>
              </div>
            </Transition>
          </div>

          <!-- Lado Direito - Sidebar Minimalista (35%) -->
          <div class="w-full md:w-[35%] bg-white flex flex-col"
               style="border-top-right-radius: 20px; border-bottom-right-radius: 20px">
            <div class="p-8 md:p-10 flex-1 flex flex-col overflow-y-auto">
              <!-- Título e Descrição do Projeto -->
              <div class="space-y-2 mb-4">
                <p
                    class="text-xs tracking-[0.25em]"
                    style="font-family: var(--font-sans); font-weight: 300; color: #6B6B6B"
                >
                  {{ project.subtitle }}
                </p>
                <Heading level="h2" variant="serif" align="left">
                  {{ project.title }}
                </Heading>
                <div class="flex items-center gap-3 pt-1">
                  <Divider color="gold" width="28px"/>
                  <p
                      class="text-sm"
                      style="font-family: var(--font-sans); font-weight: 300; color: #6B6B6B"
                  >
                    {{ project.location }}
                  </p>
                </div>
              </div>

              <!-- Descrição -->
              <div class="mb-6">
                <p
                    class="text-sm leading-relaxed"
                    style="font-family: var(--font-sans); font-weight: 300; color: #2D4A3E; line-height: 1.7"
                >
                  {{ description }}
                </p>
              </div>

              <!-- Paleta de Materiais - 2 Bolinhas Pequenas (16px) -->
              <div class="mt-2 mb-5 pb-5 border-b" style="border-color: rgba(45, 74, 62, 0.12)">
                <h3
                    class="text-xs tracking-[0.2em] uppercase mb-3"
                    style="font-family: var(--font-sans); font-weight: 400; color: #2D4A3E"
                >
                  Paleta de Materiais
                </h3>
                <div class="flex items-center gap-5">
                  <!-- Cor Principal -->
                  <div class="flex items-center gap-2">
                    <div
                        class="flex-shrink-0 rounded-full"
                        :style="`
                          width: 16px;
                          height: 16px;
                          background-color: ${primaryColor?.color || '#D4A574'};
                          border: 1px solid rgba(0,0,0,0.1);
                          box-shadow: 0 1px 3px rgba(0,0,0,0.08);
                        `"
                    />
                    <span
                        class="text-xs"
                        style="font-family: var(--font-sans); font-weight: 300; color: #6B6B6B"
                    >
                        Principal
                      </span>
                  </div>

                  <!-- Cor de Acento -->
                  <div class="flex items-center gap-2">
                    <div
                        class="flex-shrink-0 rounded-full"
                        :style="`
                          width: 16px;
                          height: 16px;
                          background-color: ${accentColor?.color || '#2D4A3E'};
                          border: 1px solid rgba(0,0,0,0.1);
                          box-shadow: 0 1px 3px rgba(0,0,0,0.08);
                        `"
                    />
                    <span
                        class="text-xs"
                        style="font-family: var(--font-sans); font-weight: 300; color: #6B6B6B"
                    >
                        Acento
                      </span>
                  </div>
                </div>
              </div>

              <!-- Informações de Ambiente e Tom de Madeira -->
              <div class="space-y-2.5 mb-5">
                <div class="flex items-center justify-between">
                  <span
                      class="text-xs uppercase tracking-[0.15em]"
                      style="font-family: var(--font-sans); font-weight: 400; color: #6B6B6B"
                  >
                    Ambiente
                  </span>
                  <span
                      class="flex items-center gap-1.5 text-xs"
                      style="font-family: var(--font-sans); font-weight: 400; color: #2D4A3E"
                  >
                    <component
                        :is="getEnvironmentIcon(project.environment)"
                        :size="13"
                        :stroke-width="1.5"
                        aria-hidden="true"
                    />
                    {{ getEnvironmentLabel(project.environment) }}
                  </span>
                </div>
                <div class="flex items-center justify-between">
                  <span
                      class="text-xs uppercase tracking-[0.15em]"
                      style="font-family: var(--font-sans); font-weight: 400; color: #6B6B6B"
                  >
                    Tom de Madeira
                  </span>
                  <span
                      class="text-xs"
                      style="font-family: var(--font-sans); font-weight: 400; color: #2D4A3E"
                  >
                    {{ project.woodTone }}
                  </span>
                </div>
              </div>

              <!-- Botões de Descoberta - Rodapé Compacto da Sidebar -->
              <div class="pt-5 border-t space-y-2.5" style="border-color: rgba(45, 74, 62, 0.12)">
                <h3
                    class="text-xs tracking-[0.2em] uppercase mb-3"
                    style="font-family: var(--font-sans); font-weight: 400; color: #2D4A3E"
                >
                  Descubra Mais
                </h3>

                <button
                    @click="handleDiscoverMore('environment')"
                    class="w-full text-left px-3 py-2.5 rounded-lg transition-all duration-300 hover:shadow-sm group"
                    style="background-color: rgba(201, 166, 107, 0.08); border: 1px solid rgba(201, 166, 107, 0.2)"
                >
                  <span
                      class="text-xs max-w-full whitespace-normal break-words group-hover:translate-x-1 inline-block transition-transform duration-300"
                      style="font-family: var(--font-sans); font-weight: 300; color: #2D4A3E"
                  >
                    Mais {{ getEnvironmentPluralLabel(project.environment) }}
                  </span>
                </button>

                <button
                    @click="handleDiscoverMore('wood')"
                    class="w-full text-left px-3 py-2.5 rounded-lg transition-all duration-300 hover:shadow-sm group"
                    style="background-color: rgba(201, 166, 107, 0.08); border: 1px solid rgba(201, 166, 107, 0.2)"
                >
                  <span
                      class="text-xs max-w-full whitespace-normal break-words group-hover:translate-x-1 inline-block transition-transform duration-300"
                      style="font-family: var(--font-sans); font-weight: 300; color: #2D4A3E"
                  >
                    Mais em {{ project.woodTone }}
                  </span>
                </button>
              </div>
            </div>
          </div>
        </div>

        <!-- Carrossel de Miniaturas Inferior - Centralizado com Setas nas Bordas -->
        <div
            class="absolute bottom-0 left-0 right-0 py-3 z-40"
            style="background-color: rgba(255,255,255,0.95); border-top: 1px solid rgba(45, 74, 62, 0.08); border-bottom-left-radius: 20px; border-bottom-right-radius: 20px"
        >
          <div class="px-8 md:px-12 flex items-center justify-center gap-4">
            <!-- Seta Esquerda - Junto ao Carrossel -->
            <IconButton
                size="md"
                variant="ghost"
                aria-label="Imagem anterior"
                @click="prevImage"
            >
              <ChevronLeft :size="16" :stroke-width="1.5"/>
            </IconButton>

            <!-- Navegação do Mosaico e Miniaturas Centralizadas -->
            <div class="flex gap-2 items-center justify-center">
              <button
                  aria-label="Voltar para o mosaico"
                  @click="showGrid"
                  class="relative flex-shrink-0 flex items-center justify-center overflow-hidden transition-all duration-300"
                  :style="`
                  width: 56px;
                  height: 56px;
                  border-radius: 10px;
                  border: ${isGridView ? '2px solid #C9A66B' : '2px solid transparent'};
                  opacity: ${isGridView ? 1 : 0.5};
                  background-color: rgba(45, 74, 62, 0.06);
                `"
              >
                <LayoutGrid :size="20" :stroke-width="1.5" style="color: #2D4A3E"/>
              </button>

              <button
                  v-for="(image, index) in galleryImages"
                  :key="index"
                  @click="selectImage(index)"
                  class="relative flex-shrink-0 overflow-hidden transition-all duration-300"
                  :style="`
                  width: 56px;
                  height: 56px;
                  border-radius: 10px;
                  border: ${currentImageIndex === index ? '2px solid #C9A66B' : '2px solid transparent'};
                  opacity: ${currentImageIndex === index ? 1 : 0.5};
                `"
              >
                <NuxtImg
                    :src="image"
                    :alt="`${project.title} ${index + 1}`"
                    class="w-full h-full object-cover"
                    loading="lazy"
                />
              </button>
            </div>

            <!-- Seta Direita - Junto ao Carrossel -->
            <IconButton
                size="md"
                variant="ghost"
                aria-label="Próxima imagem"
                @click="nextImage"
            >
              <ChevronRight :size="16" :stroke-width="1.5"/>
            </IconButton>
          </div>
        </div>
      </div>
    </div>
  </Transition>
</template>

<script setup lang="ts">
import {ref, computed, watch} from 'vue'
import {Armchair, BedDouble, BriefcaseBusiness, CookingPot, LayoutGrid, X, ChevronLeft, ChevronRight} from 'lucide-vue-next'
// Importar componentes UI reutilizáveis
import {IconButton, Heading, Divider} from './ui'

// Interface de Material
interface Material {
  name: string
  color: string
  image?: string
}

// Interface de Projeto
interface Project {
  title: string
  subtitle: string
  location: string
  image: string
  environment: string
  woodTone: string
  description?: string
  materials?: Material[]
  gallery?: string[]
}

// Props do componente
interface Props {
  isOpen: boolean
  project: Project | null
  projects: Project[]
}

const props = defineProps<Props>()
const emit = defineEmits<{
  close: []
  filterChange: [filter: string]
  colorChange: [color: string]
}>()

const currentImageIndex = ref<number | null>(null)

// Resetar para visualização em grid quando o modal abrir
watch(() => props.isOpen, (isOpen) => {
  if (!isOpen) {
    currentImageIndex.value = null
  }
})

// Imagens da galeria
const galleryImages = computed(() => {
  if (!props.project) return []
  if (props.project.gallery?.length) return props.project.gallery

  const placeholderImages = [
    props.project.image,
    ...props.projects
      .map(project => project.image)
      .filter(image => image !== props.project?.image),
  ]

  return placeholderImages.slice(0, 5)
})

// Descrição do projeto
const description = computed(() => {
  return props.project?.description ||
      "Uma obra-prima de design e funcionalidade, este projeto exemplifica a excelência em marcenaria de luxo. Cada detalhe foi cuidadosamente elaborado para criar um ambiente sofisticado e atemporal, utilizando madeiras nobres selecionadas e técnicas artesanais refinadas."
})


// Materiais do projeto
const materials = computed(() => {
  return props.project?.materials || [
    {name: "Freijó Natural", color: "#D4A574"},
    {name: "Laca Verde Mennozi", color: "#2D4A3E"},
    {name: "Mármore Carrara", color: "#F0F0F0"},
  ]
})

// Cor principal da paleta
const primaryColor = computed(() => materials.value[0])
// Cor de acento da paleta
const accentColor = computed(() => materials.value[1] || materials.value[0])

// Verifica se está na visualização em grid
const isGridView = computed(() => currentImageIndex.value === null)

// Avançar para próxima imagem
const nextImage = () => {
  if (currentImageIndex.value === null) {
    currentImageIndex.value = 0
  } else {
    currentImageIndex.value = (currentImageIndex.value + 1) % galleryImages.value.length
  }
}

// Voltar para imagem anterior
const prevImage = () => {
  if (currentImageIndex.value === null) {
    currentImageIndex.value = galleryImages.value.length - 1
  } else {
    currentImageIndex.value = (currentImageIndex.value - 1 + galleryImages.value.length) % galleryImages.value.length
  }
}

// Selecionar imagem específica
const selectImage = (index: number) => {
  currentImageIndex.value = index
}

// Voltar para a visualização em mosaico.
const showGrid = () => {
  currentImageIndex.value = null
}

// Manipular ação de "Descobrir Mais"
const handleDiscoverMore = (type: 'environment' | 'wood' | 'both') => {
  if (!props.project) return

  switch (type) {
    case 'environment':
      emit('filterChange', props.project.environment)
      emit('colorChange', 'All')
      break
    case 'wood':
      emit('filterChange', 'All')
      emit('colorChange', props.project.woodTone)
      break
    case 'both':
      emit('filterChange', props.project.environment)
      emit('colorChange', props.project.woodTone)
      break
  }
  handleClose()

  // Scroll suave para o topo da seção de projetos após fechar o modal
  setTimeout(() => {
    const projectsSection = document.getElementById('projetos')
    if (projectsSection) {
      projectsSection.scrollIntoView({behavior: 'smooth', block: 'start'})
    }
  }, 400) // Aguarda a animação de fechamento do modal (400ms)
}

// Fechar modal
const handleClose = () => {
  currentImageIndex.value = null
  emit('close')
}

// Obter label do ambiente em português
const getEnvironmentLabel = (env: string) => {
  const labels: Record<string, string> = {
    'Kitchen': 'Cozinha',
    'Office': 'Escritório',
    'Bedroom': 'Quarto',
    'Living Room': 'Sala'
  }
  return labels[env] || 'Sala'
}

// Ícone discreto correspondente a cada ambiente.
const getEnvironmentIcon = (env: string) => {
  const icons = {
    Kitchen: CookingPot,
    Office: BriefcaseBusiness,
    Bedroom: BedDouble,
    'Living Room': Armchair,
  }
  return icons[env as keyof typeof icons] || Armchair
}

// Obter label do ambiente no plural em português
const getEnvironmentPluralLabel = (env: string) => {
  const labels: Record<string, string> = {
    'Kitchen': 'Cozinhas',
    'Office': 'Escritórios',
    'Bedroom': 'Quartos',
    'Living Room': 'Salas'
  }
  return labels[env] || 'Salas'
}
</script>

<style scoped>
.modal-enter-active,
.modal-leave-active {
  transition: opacity 0.4s ease;
}

.modal-enter-from,
.modal-leave-to {
  opacity: 0;
}

.modal-enter-active > div:last-child,
.modal-leave-active > div:last-child {
  transition: transform 0.4s cubic-bezier(0.34, 1.56, 0.64, 1), opacity 0.4s ease;
}

.modal-enter-from > div:last-child,
.modal-leave-to > div:last-child {
  transform: scale(0.9) translateY(20px);
  opacity: 0;
}

.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.3s ease;
}

.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}
</style>
