<template>
  <!-- Seção de Projetos -->
  <section id="projetos" class="py-10 bg-white">
    <Container size="xl">
      <!-- Cabeçalho com filtros integrados -->
      <div class="mb-12 text-center space-y-10">
        <!-- Título -->
        <Heading level="h2" variant="serif" align="center">
          Curated Selection
        </Heading>

        <!-- Componente de Filtro - Integrado -->
        <ProjectFilter
          :activeFilter="activeFilter"
          @filterChange="setActiveFilter"
          :activeColor="activeColor"
          @colorChange="setActiveColor"
        />
      </div>

      <!-- Grid de Projetos - Layout Masonry (4 colunas x 2/4 linhas) -->
      <div v-if="displayedProjects.length > 0" class="mb-16">
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-6">
          <Card
            v-for="(project, index) in displayedProjects"
            :key="index"
            :image="project.image"
            :title="project.title"
            :subtitle="project.subtitle"
            :location="project.location"
            :aspectRatio="getAspectRatio(index)"
            @click="handleProjectClick(project)"
          />
        </div>
      </div>

      <!-- Mensagem quando não há resultados -->
      <div v-else class="text-center py-20">
        <p
          class="text-base italic"
          style="font-family: var(--font-serif); font-weight: 300; color: #6B6B6B"
        >
          Nenhum projeto corresponde aos filtros selecionados. // TODO: Adicionar sugestão de filtro alternativo ou link para todos os projetos
        </p>
      </div>

      <!-- Botão "Ver Mais Projetos" - Apenas quando não expandido -->
      <div v-if="!showAll && filteredProjects.length > 8" class="flex justify-center">
        <Button variant="outline" size="md" @click="showAll = true">
          Ver Mais Projetos
        </Button>
      </div>

      <!-- Paginação Minimalista - Apenas quando expandido e há múltiplas páginas -->
      <Transition name="fade">
        <div
          v-if="showAll && totalPages > 1"
          class="flex items-center justify-center gap-6 mt-12"
        >
          <!-- Botão Anterior -->
          <button
            @click="handlePageChange(Math.max(1, currentPage - 1))"
            :disabled="currentPage === 1"
            class="flex items-center gap-2 transition-all duration-300 disabled:opacity-30 disabled:cursor-not-allowed hover:translate-x-[-2px]"
            :style="`color: ${currentPage === 1 ? '#CCCCCC' : '#2D4A3E'}`"
          >
            <IconButton
              size="sm"
              variant="ghost"
              :disabled="currentPage === 1"
              @click.stop="handlePageChange(Math.max(1, currentPage - 1))"
            >
              <ChevronLeft :size="16" :stroke-width="1.5" />
            </IconButton>
            <span
              class="text-xs uppercase tracking-[0.15em]"
              style="font-family: var(--font-serif); font-weight: 300"
            >
              Anterior
            </span>
          </button>

          <!-- Números de Página -->
          <div class="flex items-center gap-3">
            <button
              v-for="page in totalPages"
              :key="page"
              @click="handlePageChange(page)"
              class="transition-all duration-300"
              :style="`
                color: ${page === currentPage ? '#2D4A3E' : '#CCCCCC'};
                font-family: var(--font-serif);
                font-weight: ${page === currentPage ? 400 : 300};
                font-size: ${page === currentPage ? '16px' : '14px'};
              `"
            >
              {{ page }}
            </button>
          </div>

          <!-- Botão Próxima -->
          <button
            @click="handlePageChange(Math.min(totalPages, currentPage + 1))"
            :disabled="currentPage === totalPages"
            class="flex items-center gap-2 transition-all duration-300 disabled:opacity-30 disabled:cursor-not-allowed hover:translate-x-[2px]"
            :style="`color: ${currentPage === totalPages ? '#CCCCCC' : '#2D4A3E'}`"
          >
            <span
              class="text-xs uppercase tracking-[0.15em]"
              style="font-family: var(--font-serif); font-weight: 300"
            >
              Próxima
            </span>
            <IconButton
              size="sm"
              variant="ghost"
              :disabled="currentPage === totalPages"
              @click.stop="handlePageChange(Math.min(totalPages, currentPage + 1))"
            >
              <ChevronRight :size="16" :stroke-width="1.5" />
            </IconButton>
          </button>
        </div>
      </Transition>
    </Container>
  </section>

  <!-- Modal de Projeto -->
  <ProjectModal
    :isOpen="isModalOpen"
    @close="handleCloseModal"
    :project="selectedProject"
    :projects="allProjects"
    @filterChange="setActiveFilter"
    @colorChange="setActiveColor"
  />
</template>

<script setup lang="ts">
import { ref, computed } from 'vue'
import { ChevronLeft, ChevronRight } from 'lucide-vue-next'
import ProjectFilter from './ProjectFilter.vue'
import ProjectModal from './ProjectModal.vue'
// Importar componentes UI reutilizáveis
import { Button, IconButton, Card, Heading, Container } from './ui'

// Interface de Projeto
interface Project {
  title: string
  subtitle: string
  location: string
  image: string
  environment: string
  woodTone: string
  description?: string
  materials?: { name: string; color: string }[]
  gallery?: string[]
}

// Lista de todos os projetos
const allProjects: Project[] = [
  {
    title: "Luxury Library",
    subtitle: "Reading Sanctuary",
    location: "Higienópolis, SP",
    image: "https://images.unsplash.com/photo-1593430980602-d3165ab5f1b5?crop=entropy&cs=tinysrgb&fit=max&fm=jpg&ixid=M3w3Nzg4Nzd8MHwxfHNlYXJjaHwxfHxsdXh1cnklMjBob21lJTIwbGlicmFyeXxlbnwxfHx8fDE3NjkwMjM5MjJ8MA&ixlib=rb-4.1.0&q=80&w=1080",
    environment: "Living Room",
    woodTone: "Dark Mahogany",
    description: "Uma biblioteca de luxo que celebra o conhecimento e a cultura. Estantes imponentes em mogno criam um ambiente de contemplação e saber.",
    materials: [
      { name: "Mogno Velho", color: "#3B2414" },
      { name: "Couro Envelhecido", color: "#704214" },
      { name: "Latão Polido", color: "#B5A642" },
    ],
  },
  {
    title: "Sophisticated Dining",
    subtitle: "Luxury Table Setting",
    location: "Morumbi, SP",
    image: "https://images.unsplash.com/photo-1617098900591-3f90928e8c54?crop=entropy&cs=tinysrgb&fit=max&fm=jpg&ixid=M3w3Nzg4Nzd8MHwxfHNlYXJjaHwxfHxlbGVnYW50JTIwZGluaW5nJTIwcm9vbXxlbnwxfHx8fDE3NjkwMjM5MjN8MA&ixlib=rb-4.1.0&q=80&w=1080",
    environment: "Living Room",
    woodTone: "Walnut",
    description: "Uma sala de jantar que combina elegância clássica com conforto contemporâneo. Madeira nobre e detalhes em metal criam uma atmosfera refinada.",
    materials: [
      { name: "Nogueira Premium", color: "#5C4033" },
      { name: "Latão Escovado", color: "#B5A642" },
      { name: "Mármore Nero", color: "#2B2B2B" },
    ],
  },
  {
    title: "Minimalist Home Office",
    subtitle: "Clean Workspace",
    location: "Brooklin, SP",
    environment: "Office",
    image: "https://images.unsplash.com/photo-1504384308090-c894fdcc538d?crop=entropy&cs=tinysrgb&fit=max&fm=jpg&ixid=M3w3Nzg4Nzd8MHwxfHNlYXJjaHwxfHxob21lJTIwb2ZmaWNlfGVufDF8fHx8MTc2OTAyMzkyM3ww&ixlib=rb-4.1.0&q=80&w=1080",
    woodTone: "Light Oak",
    description: "Um escritório minimalista que prioriza funcionalidade e luz natural. Design limpo com tons claros promove produtividade e bem-estar.",
    materials: [
      { name: "Carvalho Escandinavo", color: "#E3D5C1" },
      { name: "Laca Off-White", color: "#F8F8F6" },
      { name: "Concreto Polido", color: "#A8A8A8" },
    ],
  },
  {
    title: "Luxury Master Suite",
    subtitle: "Private Retreat",
    location: "Alto de Pinheiros, SP",
    image: "https://images.unsplash.com/photo-1582268611958-ebfd161ef9cf?crop=entropy&cs=tinysrgb&fit=max&fm=jpg&ixid=M3w3Nzg4Nzd8MHwxfHNlYXJjaHwxfHxsdXh1cnklMjBtYXN0ZXIlMjBiZWRyb29tfGVufDF8fHx8MTc2OTAyMzkyM3ww&ixlib=rb-4.1.0&q=80&w=1080",
    environment: "Bedroom",
    woodTone: "Dark Mahogany",
    description: "Uma suíte master que é um verdadeiro refúgio de luxo. Mogno escuro e tecidos nobres criam um ambiente de máximo conforto e privacidade.",
    materials: [
      { name: "Mogno Premium", color: "#4A2511" },
      { name: "Veludo Cinza", color: "#8B8B8B" },
      { name: "Dourado Fosco", color: "#C9A66B" },
    ],
  },
  {
    title: "Modern Workspace",
    subtitle: "Design Studio",
    location: "Pinheiros, SP",
    environment: "Office",
    image: "/images/projects/escritorio-premium.jpg",
    woodTone: "Light Oak",
    description: "Ambiente de trabalho projetado para inspirar criatividade. Prateleiras iluminadas e acabamentos em madeira clara criam um espaço moderno e funcional.",
    materials: [
      { name: "Freijó Natural", color: "#D4A574" },
      { name: "Iluminação LED", color: "#FFFFFF" },
      { name: "Laca Bege", color: "#F5F1E8" },
    ],
  },
  {
    title: "Contemporary Kitchen",
    subtitle: "Smart Design",
    location: "Cidade Jardim, SP",
    image: "https://images.unsplash.com/photo-1556911220-bff31c812dba?crop=entropy&cs=tinysrgb&fit=max&fm=jpg&ixid=M3w3Nzg4Nzd8MHwxfHNlYXJjaHwxfHxjb250ZW1wb3JhcnklMjBraXRjaGVufGVufDF8fHx8MTc2OTAyMzkyM3ww&ixlib=rb-4.1.0&q=80&w=1080",
    environment: "Kitchen",
    woodTone: "Ebony",
    description: "Uma cozinha contemporânea com design inteligente e acabamentos de primeira linha. Ébano fosco cria um visual ousado e moderno.",
    materials: [
      { name: "Ébano Premium", color: "#1C1C1C" },
      { name: "Aço Inox Escovado", color: "#C0C0C0" },
      { name: "Quartzo Negro", color: "#2B2B2B" },
    ],
  },
  {
    title: "Elegant Living Room",
    subtitle: "Refined Comfort",
    location: "Panamby, SP",
    image: "https://images.unsplash.com/photo-1600210492486-724fe5c67fb0?crop=entropy&cs=tinysrgb&fit=max&fm=jpg&ixid=M3w3Nzg4Nzd8MHwxfHNlYXJjaHwxfHxlbGVnYW50JTIwbGl2aW5nJTIwcm9vbXxlbnwxfHx8fDE3NjkwMjM5MjN8MA&ixlib=rb-4.1.0&q=80&w=1080",
    environment: "Living Room",
    woodTone: "Light Oak",
    description: "Uma sala de estar elegante onde o conforto encontra a sofisticação. Tons claros e linhas contemporâneas criam um espaço acolhedor.",
    materials: [
      { name: "Carvalho Claro", color: "#D4A574" },
      { name: "Linho Natural", color: "#F5F1E8" },
      { name: "Pedra Travertino", color: "#E8D5C4" },
    ],
  },
  {
    title: "Executive Boardroom",
    subtitle: "Corporate Excellence",
    location: "Faria Lima, SP",
    image: "https://images.unsplash.com/photo-1497366216548-37526070297c?crop=entropy&cs=tinysrgb&fit=max&fm=jpg&ixid=M3w3Nzg4Nzd8MHwxfHNlYXJjaHwxfHxleGVjdXRpdmUlMjBib2FyZHJvb218ZW58MXx8fHwxNzY5MDIzOTIzfDA&ixlib=rb-4.1.0&q=80&w=1080",
    environment: "Office",
    woodTone: "Cherry",
    description: "Uma sala de reuniões executiva que impressiona. Cerejeira nobre e tecnologia de ponta criam o ambiente perfeito para decisões importantes.",
    materials: [
      { name: "Cerejeira Importada", color: "#B85450" },
      { name: "Couro Preto", color: "#1C1C1C" },
      { name: "Vidro Temperado", color: "#E8E8E8" },
    ],
  },
  {
    title: "Luxury Walk-in Closet",
    subtitle: "Organized Elegance",
    location: "Real Parque, SP",
    image: "https://images.unsplash.com/photo-1600585154340-be6161a56a0c?crop=entropy&cs=tinysrgb&fit=max&fm=jpg&ixid=M3w3Nzg4Nzd8MHwxfHNlYXJjaHwxfHx3YWxrLWluJTIwY2xvc2V0fGVufDF8fHx8MTc2OTAyMzkyM3ww&ixlib=rb-4.1.0&q=80&w=1080",
    environment: "Bedroom",
    woodTone: "Walnut",
    description: "Um closet walk-in de luxo com iluminação perfeita e organização impecável. Cada detalhe pensado para valorizar suas peças.",
    materials: [
      { name: "Nogueira Natural", color: "#654321" },
      { name: "LED Integrado", color: "#FFFFFF" },
      { name: "Vidro Espelhado", color: "#E8E8E8" },
    ],
  },
]

// Estado reativo dos filtros e modal
const activeFilter = ref("All")
const activeColor = ref("All")
const selectedProject = ref<Project | null>(null)
const isModalOpen = ref(false)
const showAll = ref(false)
const currentPage = ref(1)

// Projetos filtrados por categoria e cor
const filteredProjects = computed(() => {
  return allProjects.filter((project) => {
    // Lógica do filtro Featured - mostra primeiros 3 projetos
    if (activeFilter.value === "Featured") {
      const matchesColor = activeColor.value === "All" || project.woodTone === activeColor.value
      return matchesColor && allProjects.indexOf(project) < 3
    }

    const matchesCategory = activeFilter.value === "All" || project.environment === activeFilter.value
    const matchesColor = activeColor.value === "All" || project.woodTone === activeColor.value
    return matchesCategory && matchesColor
  })
})

// Configuração de paginação
const ITEMS_PER_PAGE = 16
const totalPages = computed(() => Math.ceil(filteredProjects.value.length / ITEMS_PER_PAGE))

const itemsToShow = computed(() => showAll.value ? ITEMS_PER_PAGE : 8)
const startIndex = computed(() => showAll.value ? (currentPage.value - 1) * ITEMS_PER_PAGE : 0)
const displayedProjects = computed(() =>
  filteredProjects.value.slice(startIndex.value, startIndex.value + itemsToShow.value)
)

// Manipulador de click no projeto
const handleProjectClick = (project: Project) => {
  selectedProject.value = project
  isModalOpen.value = true
}

// Manipulador de fechar modal
const handleCloseModal = () => {
  isModalOpen.value = false
  setTimeout(() => {
    selectedProject.value = null
  }, 300)
}

// Manipulador de mudança de página
const handlePageChange = (page: number) => {
  currentPage.value = page
  // Rolar para o topo da seção de projetos
  document.getElementById('projetos')?.scrollIntoView({ behavior: 'smooth' })
}

// Definir filtro ativo
const setActiveFilter = (filter: string) => {
  activeFilter.value = filter
}

// Definir cor ativa
const setActiveColor = (color: string) => {
  activeColor.value = color
}

// Obter proporção de aspecto variada para efeito masonry
const getAspectRatio = (index: number) => {
  const ratios = ['3/4', '3/3.5', '3/3.8', '3/3.6']
  return ratios[index % 4]
}
</script>

<style scoped>
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.6s ease;
}

.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}
</style>
