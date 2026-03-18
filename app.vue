<script setup lang="ts">
import { 
  Phone, Mail, MapPin, Instagram, Facebook, CheckCircle2, 
  ArrowRight, Shield, Droplet, Grid, Home, Clock, Users, 
  Award, MessageCircle, Menu 
} from 'lucide-vue-next'

const services = [
  {
    icon: Home,
    title: "Esquadrias de Alumínio",
    desc: "Portas, janelas e sistemas de correr sob medida com acabamento premium."
  },
  {
    icon: Droplet,
    title: "Box de Vidro",
    desc: "Box temperado, até o teto e com roldanas aparentes para banheiros modernos."
  },
  {
    icon: Grid,
    title: "Telas Mosquiteiras",
    desc: "Proteção eficiente contra insetos sem comprometer a ventilação e estética."
  },
  {
    icon: Shield,
    title: "Redes de Proteção",
    desc: "Segurança máxima para apartamentos, sacadas, janelas e piscinas."
  }
]

const features = [
  { title: "Materiais Premium", desc: "Alumínio de primeira linha e vidros temperados certificados." },
  { title: "Instalação Profissional", desc: "Equipe técnica especializada, uniformizada e treinada." },
  { title: "Garantia Estendida", desc: "Tranquilidade total com garantia de qualidade em todos os serviços." }
]

const stats = [
  { icon: Award, value: "15+", label: "Anos de Experiência" },
  { icon: Users, value: "5000+", label: "Clientes Satisfeitos" },
  { icon: Clock, value: "24h", label: "Atendimento Rápido" },
  { icon: Shield, value: "100%", label: "Garantia de Qualidade" }
]

const quickLinks = ['Empresa', 'Serviços', 'Projetos', 'Blog', 'Orçamento']
const serviceLinks = ['Esquadrias de Alumínio', 'Box de Vidro', 'Telas Mosquiteiras', 'Redes de Proteção']
const currentYear = new Date().getFullYear();
</script>

<template>
  <div class="min-h-screen bg-zinc-900 text-zinc-50 font-sans selection:bg-amber-500 selection:text-zinc-900">
    <!-- Navbar -->
    <nav class="fixed w-full z-50 top-0 transition-all duration-300 bg-zinc-900/80 backdrop-blur-md border-b border-zinc-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex justify-between items-center h-20">
          <!-- Logo -->
          <div class="flex-shrink-0 flex items-center gap-2 cursor-pointer">
            <div class="w-10 h-10 bg-amber-500 rounded flex items-center justify-center text-zinc-900 font-bold text-xl tracking-tighter">
              IM
            </div>
            <span class="font-semibold text-xl tracking-tight hidden sm:block">Esquadrias</span>
          </div>

          <!-- Desktop Menu -->
          <div class="hidden md:flex items-center space-x-8">
            <a href="#" class="text-zinc-300 hover:text-amber-400 transition-colors text-sm font-medium">Início</a>
            <a href="#" class="text-zinc-300 hover:text-amber-400 transition-colors text-sm font-medium">Empresa</a>
            <a href="#" class="text-zinc-300 hover:text-amber-400 transition-colors text-sm font-medium">Serviços</a>
            <a href="#" class="text-zinc-300 hover:text-amber-400 transition-colors text-sm font-medium">Projetos</a>
            <a href="#" class="text-zinc-300 hover:text-amber-400 transition-colors text-sm font-medium">Contato</a>
          </div>

          <!-- CTA & Phone -->
          <div class="hidden md:flex items-center space-x-6">
            <div class="flex items-center gap-2 text-zinc-300">
              <Phone class="w-4 h-4 text-amber-500" />
              <span class="text-sm font-medium">(11) 94786-9837</span>
            </div>
            <button class="bg-transparent border border-amber-500 text-amber-500 hover:bg-amber-500 hover:text-zinc-900 px-5 py-2 rounded-full text-sm font-medium transition-all duration-300">
              Solicitar Orçamento
            </button>
          </div>

          <!-- Mobile menu button -->
          <div class="md:hidden flex items-center">
            <button class="text-zinc-300 hover:text-white">
              <Menu class="w-6 h-6" />
            </button>
          </div>
        </div>
      </div>
    </nav>

    <!-- Hero Section -->
    <section class="relative pt-32 pb-20 lg:pt-48 lg:pb-32 overflow-hidden">
      <!-- Background Image with Overlay -->
      <div class="absolute inset-0 z-0">
        <img 
          src="https://images.unsplash.com/photo-1600585154340-be6161a56a0c?ixlib=rb-4.0.3&auto=format&fit=crop&w=1920&q=80" 
          alt="Modern home with large windows" 
          class="w-full h-full object-cover"
        />
        <div class="absolute inset-0 bg-gradient-to-r from-zinc-950 via-zinc-900/90 to-zinc-900/40"></div>
      </div>

      <div class="relative z-10 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="max-w-3xl">
          <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-amber-500/10 border border-amber-500/20 text-amber-400 text-sm font-medium mb-6">
            <span class="w-2 h-2 rounded-full bg-amber-500 animate-pulse"></span>
            Especialistas em Alumínio
          </div>
          <h1 class="text-4xl md:text-5xl lg:text-6xl font-bold tracking-tight text-white leading-[1.1] mb-6">
            Elegância, Segurança e <span class="text-amber-500">Qualidade</span> em Esquadrias
          </h1>
          <p class="text-lg md:text-xl text-zinc-400 mb-10 max-w-2xl leading-relaxed">
            Soluções sob medida em alumínio e vidro para transformar sua casa ou empresa com design moderno e durabilidade excepcional.
          </p>
          
          <div class="flex flex-col sm:flex-row gap-4">
            <button class="flex items-center justify-center gap-2 bg-amber-500 text-zinc-950 px-8 py-4 rounded-full font-semibold hover:bg-amber-400 transition-all duration-300 group">
              Solicitar Orçamento
              <ArrowRight class="w-5 h-5 group-hover:translate-x-1 transition-transform" />
            </button>
            <button class="flex items-center justify-center gap-2 bg-zinc-800/50 backdrop-blur-sm border border-zinc-700 text-white px-8 py-4 rounded-full font-semibold hover:bg-zinc-800 transition-all duration-300">
              Ver Projetos
            </button>
          </div>

          <div class="mt-12 flex items-center gap-4">
            <div class="w-12 h-12 rounded-full bg-zinc-800 flex items-center justify-center border border-zinc-700">
              <Phone class="w-5 h-5 text-amber-500" />
            </div>
            <div>
              <p class="text-sm text-zinc-400">Atendimento imediato</p>
              <p class="text-lg font-semibold text-white">(11) 94786-9837</p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Services Section -->
    <section class="py-24 bg-zinc-950 relative">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="text-center max-w-2xl mx-auto mb-16">
          <h2 class="text-3xl md:text-4xl font-bold text-white mb-4">Nossos Serviços</h2>
          <p class="text-zinc-400 text-lg">
            Soluções completas e personalizadas para atender todas as necessidades do seu projeto.
          </p>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6">
          <div v-for="(service, idx) in services" :key="idx" class="group bg-zinc-900 border border-zinc-800 rounded-2xl p-8 hover:border-amber-500/50 hover:bg-zinc-800/50 transition-all duration-300">
            <div class="w-14 h-14 rounded-xl bg-amber-500/10 flex items-center justify-center text-amber-500 mb-6 group-hover:scale-110 transition-transform duration-300">
              <component :is="service.icon" class="w-8 h-8" />
            </div>
            <h3 class="text-xl font-semibold text-white mb-3">{{ service.title }}</h3>
            <p class="text-zinc-400 mb-6 leading-relaxed">
              {{ service.desc }}
            </p>
            <a href="#" class="inline-flex items-center gap-2 text-amber-500 font-medium group-hover:text-amber-400 transition-colors">
              Saiba mais <ArrowRight class="w-4 h-4 group-hover:translate-x-1 transition-transform" />
            </a>
          </div>
        </div>
      </div>
    </section>

    <!-- About & Stats Section -->
    <section class="py-24 bg-zinc-900">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid lg:grid-cols-2 gap-16 items-center">
          <!-- Left Content -->
          <div>
            <h2 class="text-3xl md:text-4xl font-bold text-white mb-6 leading-tight">
              Qualidade e Confiança há <span class="text-amber-500">Anos no Mercado</span>
            </h2>
            <p class="text-zinc-400 text-lg mb-8 leading-relaxed">
              A IM Esquadrias é referência em soluções de esquadrias de alumínio, box de vidro, telas mosquiteiras e redes de proteção. Trabalhamos com os melhores materiais e profissionais altamente qualificados para entregar resultados impecáveis.
            </p>
            
            <div class="space-y-6 mb-10">
              <div v-for="(item, idx) in features" :key="idx" class="flex gap-4">
                <div class="flex-shrink-0 mt-1">
                  <CheckCircle2 class="w-6 h-6 text-amber-500" />
                </div>
                <div>
                  <h4 class="text-white font-semibold mb-1">{{ item.title }}</h4>
                  <p class="text-zinc-400">{{ item.desc }}</p>
                </div>
              </div>
            </div>

            <button class="bg-white text-zinc-950 px-8 py-4 rounded-full font-semibold hover:bg-zinc-200 transition-colors">
              Conheça Nossa História
            </button>
          </div>

          <!-- Right Stats Grid -->
          <div class="grid grid-cols-2 gap-4 sm:gap-6">
            <div v-for="(stat, idx) in stats" :key="idx" class="bg-zinc-800/50 border border-zinc-700/50 backdrop-blur-sm rounded-2xl p-6 sm:p-8 text-center hover:bg-zinc-800 transition-colors">
              <div class="w-12 h-12 mx-auto rounded-full bg-amber-500/10 flex items-center justify-center text-amber-500 mb-4">
                <component :is="stat.icon" class="w-8 h-8" />
              </div>
              <div class="text-3xl sm:text-4xl font-bold text-white mb-2">{{ stat.value }}</div>
              <div class="text-sm text-zinc-400 font-medium">{{ stat.label }}</div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- CTA Section -->
    <section class="py-24 relative overflow-hidden">
      <div class="absolute inset-0 bg-amber-500"></div>
      <!-- Subtle pattern overlay -->
      <div class="absolute inset-0 opacity-10" style="background-image: radial-gradient(#000 1px, transparent 1px); background-size: 24px 24px"></div>
      
      <div class="relative z-10 max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
        <h2 class="text-3xl md:text-5xl font-bold text-zinc-950 mb-6">
          Pronto para Transformar seu Espaço?
        </h2>
        <p class="text-xl text-zinc-800 mb-10 max-w-2xl mx-auto font-medium">
          Solicite um orçamento gratuito e sem compromisso. Nossa equipe está pronta para entender e atender sua necessidade!
        </p>
        
        <div class="flex flex-col sm:flex-row justify-center gap-4">
          <button class="flex items-center justify-center gap-2 bg-green-500 text-white px-8 py-4 rounded-full font-bold hover:bg-green-600 transition-all duration-300 shadow-lg shadow-green-500/20 hover:shadow-green-500/40 hover:-translate-y-1">
            <MessageCircle class="w-5 h-5" />
            Chamar no WhatsApp
          </button>
          <button class="flex items-center justify-center gap-2 bg-zinc-950 text-white px-8 py-4 rounded-full font-semibold hover:bg-zinc-800 transition-all duration-300">
            Formulário de Orçamento
          </button>
        </div>
      </div>
    </section>

    <!-- Footer -->
    <footer class="bg-zinc-950 pt-20 pb-10 border-t border-zinc-900">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-12 mb-16">
          <!-- Brand -->
          <div>
            <div class="flex items-center gap-2 mb-6">
              <div class="w-8 h-8 bg-amber-500 rounded flex items-center justify-center text-zinc-900 font-bold text-lg">
                IM
              </div>
              <span class="font-semibold text-lg text-white">Esquadrias</span>
            </div>
            <p class="text-zinc-400 text-sm leading-relaxed mb-6">
              Especialistas em esquadrias de alumínio, box de vidro, telas mosquiteiras e redes de proteção com alto padrão de acabamento.
            </p>
            <div class="flex gap-4">
              <a href="#" class="w-10 h-10 rounded-full bg-zinc-900 flex items-center justify-center text-zinc-400 hover:bg-amber-500 hover:text-zinc-950 transition-colors">
                <Instagram class="w-5 h-5" />
              </a>
              <a href="#" class="w-10 h-10 rounded-full bg-zinc-900 flex items-center justify-center text-zinc-400 hover:bg-amber-500 hover:text-zinc-950 transition-colors">
                <Facebook class="w-5 h-5" />
              </a>
            </div>
          </div>

          <!-- Links -->
          <div>
            <h4 class="text-white font-semibold mb-6">Links Rápidos</h4>
            <ul class="space-y-4">
              <li v-for="item in quickLinks" :key="item">
                <a href="#" class="text-zinc-400 hover:text-amber-500 transition-colors text-sm flex items-center gap-2">
                  <ArrowRight class="w-3 h-3" /> {{ item }}
                </a>
              </li>
            </ul>
          </div>

          <!-- Services -->
          <div>
            <h4 class="text-white font-semibold mb-6">Serviços</h4>
            <ul class="space-y-4">
              <li v-for="item in serviceLinks" :key="item">
                <a href="#" class="text-zinc-400 hover:text-amber-500 transition-colors text-sm flex items-center gap-2">
                  <ArrowRight class="w-3 h-3" /> {{ item }}
                </a>
              </li>
            </ul>
          </div>

          <!-- Contact -->
          <div>
            <h4 class="text-white font-semibold mb-6">Contato</h4>
            <ul class="space-y-4">
              <li class="flex items-start gap-3 text-zinc-400 text-sm">
                <Phone class="w-5 h-5 text-amber-500 flex-shrink-0" />
                <span>(11) 94786-9837</span>
              </li>
              <li class="flex items-start gap-3 text-zinc-400 text-sm">
                <Mail class="w-5 h-5 text-amber-500 flex-shrink-0" />
                <span>contato@imesquadrias.com.br</span>
              </li>
              <li class="flex items-start gap-3 text-zinc-400 text-sm">
                <MapPin class="w-5 h-5 text-amber-500 flex-shrink-0" />
                <span>São Paulo, SP<br/>Atendemos toda a região</span>
              </li>
            </ul>
          </div>
        </div>

        <div class="pt-8 border-t border-zinc-900 flex flex-col md:flex-row justify-between items-center gap-4">
          <p class="text-zinc-500 text-sm">
            © {{ currentYear }} IM Esquadrias de Alumínio. Todos os direitos reservados.
          </p>
          <div class="flex gap-6 text-sm text-zinc-500">
            <a href="#" class="hover:text-white transition-colors">Política de Privacidade</a>
            <a href="#" class="hover:text-white transition-colors">Termos de Uso</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Floating WhatsApp Button -->
    <a 
      href="https://wa.me/5511947869837" 
      target="_blank" 
      rel="noopener noreferrer"
      class="fixed bottom-6 right-6 w-14 h-14 bg-green-500 text-white rounded-full flex items-center justify-center shadow-lg shadow-green-500/30 hover:bg-green-600 hover:scale-110 transition-all duration-300 z-50"
    >
      <MessageCircle class="w-7 h-7" />
    </a>
  </div>
</template>
