<template>
  <section id="problem" class="section-padding bg-card">
    <div class="container-custom">
      <!-- Section Header -->
      <div class="text-center mb-16">
        <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-destructive/10 border border-destructive/20 mb-6">
          <Icon name="ph:warning-bold" class="w-4 h-4 text-destructive" />
          <span class="text-sm font-medium text-destructive">The AI Implementation Problem</span>
        </div>
        <h2 class="text-3xl md:text-4xl lg:text-5xl font-bold mb-6">
          <span class="text-primary mono">95%</span> of Enterprise AI
          <br class="hidden md:block" />
          <span class="text-muted-foreground">Pilots Never Reach Production</span>
        </h2>
        <p class="text-lg text-muted-foreground max-w-2xl mx-auto">
          MIT research confirms what enterprise teams already know: most AI initiatives
          deliver strategy decks, not working systems.
        </p>
      </div>

      <!-- Problem Cards -->
      <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-6 mb-16">
        <div
          v-for="problem in problems"
          :key="problem.title"
          class="card p-6 border-destructive/20 hover:border-destructive/40 transition-colors"
        >
          <div class="w-12 h-12 rounded-xl bg-destructive/10 flex items-center justify-center mb-4">
            <Icon :name="problem.icon" class="w-6 h-6 text-destructive" />
          </div>
          <h3 class="text-lg font-semibold mb-2">{{ problem.title }}</h3>
          <p class="text-muted-foreground text-sm">{{ problem.description }}</p>
        </div>
      </div>

      <!-- The Shift -->
      <div class="relative">
        <div class="absolute inset-0 bg-gradient-to-r from-destructive/5 via-transparent to-primary/5 rounded-3xl"></div>
        <div class="relative grid md:grid-cols-2 gap-8 p-8 md:p-12">
          <!-- Old Way -->
          <div class="space-y-4">
            <div class="flex items-center gap-3 mb-6">
              <div class="w-10 h-10 rounded-full bg-destructive/20 flex items-center justify-center">
                <Icon name="ph:x-bold" class="w-5 h-5 text-destructive" />
              </div>
              <h3 class="text-xl font-semibold text-destructive">The Big Firm Model</h3>
            </div>
            <ul class="space-y-3">
              <li v-for="item in oldWay" :key="item" class="flex items-start gap-3 text-muted-foreground">
                <Icon name="ph:minus-bold" class="w-4 h-4 mt-1 text-destructive/60" />
                <span>{{ item }}</span>
              </li>
            </ul>
          </div>

          <!-- New Way -->
          <div class="space-y-4">
            <div class="flex items-center gap-3 mb-6">
              <div class="w-10 h-10 rounded-full bg-primary/20 flex items-center justify-center">
                <Icon name="ph:check-bold" class="w-5 h-5 text-primary" />
              </div>
              <h3 class="text-xl font-semibold text-primary">The Forge Approach</h3>
            </div>
            <ul class="space-y-3">
              <li v-for="item in newWay" :key="item" class="flex items-start gap-3 text-foreground">
                <Icon name="ph:check-bold" class="w-4 h-4 mt-1 text-primary" />
                <span>{{ item }}</span>
              </li>
            </ul>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const problems = [
  {
    title: 'Strategy Over Systems',
    description: 'Big consultancies deliver slide decks and frameworks. You pay for advice, not working code.',
    icon: 'ph:presentation-chart-bold'
  },
  {
    title: 'Junior Pyramid Billing',
    description: 'Senior partners sell, juniors deliver. You pay premium rates for learning-on-the-job.',
    icon: 'ph:users-three-bold'
  },
  {
    title: 'Quarterly Timelines',
    description: '6-18 month implementations that drag on. By the time it ships, requirements have changed.',
    icon: 'ph:calendar-x-bold'
  },
  {
    title: 'Hourly Rate Misalignment',
    description: 'Billing by the hour incentivizes longer projects, not faster results.',
    icon: 'ph:clock-countdown-bold'
  },
  {
    title: 'Vendor Lock-in Design',
    description: 'Systems built to require ongoing support. Knowledge transfer is an afterthought.',
    icon: 'ph:lock-key-bold'
  },
  {
    title: 'Pilot Purgatory',
    description: 'Endless POCs that never reach production. Innovation theater without business impact.',
    icon: 'ph:infinity-bold'
  }
]

const oldWay = [
  '6-18 month implementation timelines',
  'Strategy decks instead of working code',
  'Junior consultants at senior rates',
  'Hourly billing misaligns incentives',
  'Knowledge hoarding creates dependency',
  'Pilots that never reach production'
]

const newWay = [
  'Production systems in 2-4 weeks',
  'Working code from day one',
  'Direct senior engineer access',
  'Outcome-based pricing',
  'Full knowledge transfer included',
  'We ship, or you don\'t pay'
]
</script>
