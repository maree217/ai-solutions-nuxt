<template>
  <section id="services" class="section-padding bg-card">
    <div class="container-custom">
      <!-- Section Header -->
      <div class="text-center mb-16">
        <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-primary/10 border border-primary/20 mb-6">
          <Icon name="ph:package-bold" class="w-4 h-4 text-primary" />
          <span class="text-sm font-medium text-primary">Engagement Options</span>
        </div>
        <h2 class="text-3xl md:text-4xl lg:text-5xl font-bold mb-6">
          Three Ways to Work Together
        </h2>
        <p class="text-lg text-muted-foreground max-w-2xl mx-auto">
          Fixed-scope packages with transparent pricing. No surprise invoices.
          No scope creep. Just results.
        </p>
      </div>

      <!-- Pricing Cards -->
      <div class="grid lg:grid-cols-3 gap-8 mb-16">
        <div
          v-for="tier in tiers"
          :key="tier.name"
          class="card p-8 relative overflow-hidden"
          :class="tier.featured ? 'border-primary glow' : ''"
        >
          <!-- Featured Badge -->
          <div
            v-if="tier.featured"
            class="absolute top-0 right-0 bg-primary text-primary-foreground text-xs font-bold px-3 py-1 rounded-bl-lg"
          >
            Most Popular
          </div>

          <!-- Header -->
          <div class="mb-6">
            <div class="w-12 h-12 rounded-xl bg-primary/10 flex items-center justify-center mb-4">
              <Icon :name="tier.icon" class="w-6 h-6 text-primary" />
            </div>
            <h3 class="text-xl font-bold mb-1">{{ tier.name }}</h3>
            <p class="text-sm text-muted-foreground">{{ tier.description }}</p>
          </div>

          <!-- Pricing -->
          <div class="mb-6 pb-6 border-b border-border">
            <div class="flex items-baseline gap-1">
              <span class="text-3xl font-bold">{{ tier.price }}</span>
              <span class="text-muted-foreground text-sm">{{ tier.priceNote }}</span>
            </div>
            <div class="text-sm text-muted-foreground mt-1">{{ tier.timeline }}</div>
          </div>

          <!-- Features -->
          <ul class="space-y-3 mb-8">
            <li
              v-for="feature in tier.features"
              :key="feature"
              class="flex items-start gap-3 text-sm"
            >
              <Icon name="ph:check-bold" class="w-4 h-4 text-primary mt-0.5 flex-shrink-0" />
              <span>{{ feature }}</span>
            </li>
          </ul>

          <!-- CTA -->
          <a
            href="#contact"
            class="btn w-full"
            :class="tier.featured ? 'btn-primary' : 'btn-secondary'"
          >
            {{ tier.cta }}
          </a>

          <!-- Best For -->
          <div class="mt-4 text-center">
            <span class="text-xs text-muted-foreground">Best for: {{ tier.bestFor }}</span>
          </div>
        </div>
      </div>

      <!-- Value-Based Note -->
      <div class="max-w-3xl mx-auto text-center">
        <div class="card p-8 border-primary/20">
          <div class="flex items-center justify-center gap-3 mb-4">
            <Icon name="ph:scales-bold" class="w-6 h-6 text-primary" />
            <h3 class="text-lg font-semibold">Outcome-Based Options Available</h3>
          </div>
          <p class="text-muted-foreground mb-4">
            For larger implementations with measurable ROI, we offer outcome-based pricing
            at 10-25% of delivered value. If the system doesn't deliver measurable results,
            you don't pay the full fee.
          </p>
          <a href="#contact" class="text-primary font-medium hover:underline inline-flex items-center gap-1">
            Discuss outcome-based pricing
            <Icon name="ph:arrow-right-bold" class="w-4 h-4" />
          </a>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const tiers = [
  {
    name: 'Discovery Sprint',
    description: 'Validate AI opportunity with zero risk',
    icon: 'ph:compass-bold',
    price: '£5,000-10,000',
    priceNote: 'fixed fee',
    timeline: '2-3 weeks',
    features: [
      'Data quality & availability assessment',
      'Technical feasibility validation',
      'Use case prioritization workshop',
      'Implementation roadmap',
      'Go/no-go recommendation',
      'No-obligation next steps'
    ],
    cta: 'Start Discovery',
    bestFor: 'Teams exploring AI possibilities',
    featured: false
  },
  {
    name: 'Implementation Package',
    description: 'From prototype to production',
    icon: 'ph:rocket-bold',
    price: '£25,000-75,000',
    priceNote: 'phased delivery',
    timeline: '4-8 weeks',
    features: [
      'Everything in Discovery Sprint',
      'Working prototype on your data',
      'Production-ready implementation',
      'Enterprise security & compliance',
      'Integration with existing systems',
      'Full knowledge transfer',
      '30-day post-launch support'
    ],
    cta: 'Get Implementation Quote',
    bestFor: 'Teams ready to build',
    featured: true
  },
  {
    name: 'Strategic Partnership',
    description: 'Ongoing AI capability development',
    icon: 'ph:handshake-bold',
    price: '£5,000-15,000',
    priceNote: 'per month',
    timeline: 'Ongoing',
    features: [
      '15-30 hours monthly support',
      'Continuous optimization',
      'New use case development',
      'Team mentoring & upskilling',
      'Quarterly business reviews',
      'Priority response SLA',
      'Roadmap planning'
    ],
    cta: 'Explore Partnership',
    bestFor: 'Teams scaling AI capabilities',
    featured: false
  }
]
</script>
