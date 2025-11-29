<template>
  <div>
    <HeroSection />
    <ProblemSection />
    <MethodologySection />
    <ServicesSection />
    <CredentialsSection />
    <ResultsSection />
    <CtaSection />
  </div>
</template>

<script setup>
// Component imports
import HeroSection from '~/components/HeroSection.vue'
import ProblemSection from '~/components/ProblemSection.vue'
import MethodologySection from '~/components/MethodologySection.vue'
import ServicesSection from '~/components/ServicesSection.vue'
import CredentialsSection from '~/components/CredentialsSection.vue'
import ResultsSection from '~/components/ResultsSection.vue'
import CtaSection from '~/components/CtaSection.vue'

// SEO
useSeoMeta({
  title: 'Forge AI Consulting - Working Systems. Not Slide Decks.',
  description: 'We build production AI systems in weeks, not months. 95% of AI pilots fail—ours ship. Direct senior engineering access with outcome-based pricing.',
  ogTitle: 'Forge AI Consulting - Working Systems. Not Slide Decks.',
  ogDescription: 'We build production AI systems in weeks, not months. Direct senior engineering access. Outcome-based pricing.',
  ogImage: '/og-image.jpg',
  twitterCard: 'summary_large_image'
})
</script>
