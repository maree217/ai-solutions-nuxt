<template>
  <header
    class="fixed top-0 left-0 right-0 z-50 transition-all duration-300"
    :class="scrolled ? 'bg-background/80 backdrop-blur-xl border-b border-border' : 'bg-transparent'"
  >
    <div class="container-custom">
      <nav class="flex items-center justify-between h-16 md:h-20">
        <!-- Logo -->
        <a href="#" class="flex items-center gap-2 group">
          <div class="w-8 h-8 md:w-10 md:h-10 rounded-lg bg-primary flex items-center justify-center glow">
            <Icon name="ph:hammer-bold" class="w-5 h-5 md:w-6 md:h-6 text-primary-foreground" />
          </div>
          <span class="text-lg md:text-xl font-bold">
            Forge<span class="text-primary">AI</span>
          </span>
        </a>

        <!-- Desktop Navigation -->
        <div class="hidden md:flex items-center gap-8">
          <a
            v-for="item in navItems"
            :key="item.href"
            :href="item.href"
            class="text-sm font-medium text-muted-foreground hover:text-foreground transition-colors"
          >
            {{ item.label }}
          </a>
        </div>

        <!-- CTA Button -->
        <div class="hidden md:flex items-center gap-4">
          <a href="#contact" class="btn btn-primary btn-lg">
            Book Discovery Call
          </a>
        </div>

        <!-- Mobile Menu Button -->
        <button
          @click="mobileMenuOpen = !mobileMenuOpen"
          class="md:hidden p-2 text-muted-foreground hover:text-foreground"
        >
          <Icon :name="mobileMenuOpen ? 'ph:x-bold' : 'ph:list-bold'" class="w-6 h-6" />
        </button>
      </nav>
    </div>

    <!-- Mobile Menu -->
    <div
      v-show="mobileMenuOpen"
      class="md:hidden bg-background/95 backdrop-blur-xl border-b border-border"
    >
      <div class="container-custom py-4 space-y-4">
        <a
          v-for="item in navItems"
          :key="item.href"
          :href="item.href"
          class="block text-sm font-medium text-muted-foreground hover:text-foreground transition-colors py-2"
          @click="mobileMenuOpen = false"
        >
          {{ item.label }}
        </a>
        <a href="#contact" class="btn btn-primary w-full" @click="mobileMenuOpen = false">
          Book Discovery Call
        </a>
      </div>
    </div>
  </header>
</template>

<script setup>
const scrolled = ref(false)
const mobileMenuOpen = ref(false)

const navItems = [
  { label: 'The Problem', href: '#problem' },
  { label: 'Our Approach', href: '#methodology' },
  { label: 'Services', href: '#services' },
  { label: 'Results', href: '#results' },
]

onMounted(() => {
  window.addEventListener('scroll', handleScroll)
})

onUnmounted(() => {
  window.removeEventListener('scroll', handleScroll)
})

function handleScroll() {
  scrolled.value = window.scrollY > 50
}
</script>
