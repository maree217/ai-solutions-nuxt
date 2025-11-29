<template>
  <section id="results" class="section-padding bg-card">
    <div class="container-custom">
      <!-- Section Header -->
      <div class="text-center mb-16">
        <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-primary/10 border border-primary/20 mb-6">
          <Icon name="ph:chart-line-up-bold" class="w-4 h-4 text-primary" />
          <span class="text-sm font-medium text-primary">Proven Results</span>
        </div>
        <h2 class="text-3xl md:text-4xl lg:text-5xl font-bold mb-6">
          Systems That Ship.
          <br class="hidden md:block" />
          <span class="gradient-text">Results That Matter.</span>
        </h2>
        <p class="text-lg text-muted-foreground max-w-2xl mx-auto">
          Real outcomes from production AI implementations—not pilot
          projects that never saw the light of day.
        </p>
      </div>

      <!-- Case Studies -->
      <div class="grid lg:grid-cols-2 gap-8 mb-16">
        <div
          v-for="caseStudy in caseStudies"
          :key="caseStudy.title"
          class="card p-8 card-hover"
        >
          <!-- Header -->
          <div class="flex items-start justify-between mb-6">
            <div>
              <div class="text-sm text-primary font-medium mb-1">{{ caseStudy.industry }}</div>
              <h3 class="text-xl font-semibold">{{ caseStudy.title }}</h3>
            </div>
            <div class="w-12 h-12 rounded-xl bg-primary/10 flex items-center justify-center flex-shrink-0">
              <Icon :name="caseStudy.icon" class="w-6 h-6 text-primary" />
            </div>
          </div>

          <!-- Challenge & Solution -->
          <div class="space-y-4 mb-6">
            <div>
              <div class="text-xs font-medium text-muted-foreground uppercase tracking-wider mb-1">Challenge</div>
              <p class="text-sm text-foreground">{{ caseStudy.challenge }}</p>
            </div>
            <div>
              <div class="text-xs font-medium text-muted-foreground uppercase tracking-wider mb-1">Solution</div>
              <p class="text-sm text-foreground">{{ caseStudy.solution }}</p>
            </div>
          </div>

          <!-- Results -->
          <div class="grid grid-cols-3 gap-4 pt-6 border-t border-border">
            <div
              v-for="result in caseStudy.results"
              :key="result.label"
              class="text-center"
            >
              <div class="text-2xl font-bold text-primary mono">{{ result.value }}</div>
              <div class="text-xs text-muted-foreground">{{ result.label }}</div>
            </div>
          </div>

          <!-- Timeline -->
          <div class="mt-4 flex items-center gap-2 text-sm text-muted-foreground">
            <Icon name="ph:clock-bold" class="w-4 h-4" />
            <span>Delivered in {{ caseStudy.timeline }}</span>
          </div>
        </div>
      </div>

      <!-- Aggregate Stats -->
      <div class="text-center">
        <h3 class="text-lg font-semibold mb-8">Across All Engagements</h3>
        <div class="flex flex-wrap justify-center gap-8 md:gap-16">
          <div
            v-for="stat in aggregateStats"
            :key="stat.label"
            class="text-center"
          >
            <div class="text-4xl md:text-5xl font-bold gradient-text mono">{{ stat.value }}</div>
            <div class="text-sm text-muted-foreground mt-1">{{ stat.label }}</div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const caseStudies = [
  {
    industry: 'Financial Services',
    title: 'Automated Document Processing',
    icon: 'ph:bank-bold',
    challenge: 'Manual processing of loan applications took 5 days average, with 15% error rate causing compliance issues.',
    solution: 'AI-powered document extraction and validation system with human-in-the-loop for edge cases.',
    results: [
      { value: '4 hrs', label: 'Processing time' },
      { value: '98%', label: 'Accuracy' },
      { value: '£2.1M', label: 'Annual savings' }
    ],
    timeline: '6 weeks'
  },
  {
    industry: 'Healthcare',
    title: 'Clinical Decision Support',
    icon: 'ph:heart-bold',
    challenge: 'Clinicians spending 40% of time on documentation, leading to burnout and reduced patient care quality.',
    solution: 'AI assistant for real-time documentation, differential diagnosis suggestions, and care gap identification.',
    results: [
      { value: '60%', label: 'Time saved' },
      { value: '23%', label: 'More patients' },
      { value: '4.8/5', label: 'Staff rating' }
    ],
    timeline: '8 weeks'
  },
  {
    industry: 'Manufacturing',
    title: 'Predictive Maintenance',
    icon: 'ph:factory-bold',
    challenge: 'Unplanned equipment downtime costing £50K per incident, with maintenance teams always reactive.',
    solution: 'ML model analyzing sensor data to predict failures 72+ hours in advance with 94% accuracy.',
    results: [
      { value: '73%', label: 'Less downtime' },
      { value: '£890K', label: 'Saved annually' },
      { value: '94%', label: 'Prediction accuracy' }
    ],
    timeline: '5 weeks'
  },
  {
    industry: 'Legal',
    title: 'Contract Intelligence',
    icon: 'ph:scales-bold',
    challenge: 'Associates spending 60+ hours per week on contract review, missing critical clauses under time pressure.',
    solution: 'AI-powered contract analysis extracting key terms, flagging risks, and suggesting negotiation points.',
    results: [
      { value: '80%', label: 'Faster review' },
      { value: '99.2%', label: 'Clause detection' },
      { value: '£1.8M', label: 'Risk avoided' }
    ],
    timeline: '4 weeks'
  }
]

const aggregateStats = [
  { value: '100%', label: 'Shipped to Production' },
  { value: '6 wks', label: 'Average Delivery' },
  { value: '340%', label: 'Average ROI' },
  { value: '4.9/5', label: 'Client Satisfaction' }
]
</script>
