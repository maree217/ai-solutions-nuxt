<template>
  <section id="methodology" class="section-padding">
    <div class="container-custom">
      <!-- Section Header -->
      <div class="text-center mb-16">
        <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-primary/10 border border-primary/20 mb-6">
          <Icon name="ph:path-bold" class="w-4 h-4 text-primary" />
          <span class="text-sm font-medium text-primary">Our Methodology</span>
        </div>
        <h2 class="text-3xl md:text-4xl lg:text-5xl font-bold mb-6">
          From Conversation to Production
          <br class="hidden md:block" />
          <span class="gradient-text">in Weeks, Not Quarters</span>
        </h2>
        <p class="text-lg text-muted-foreground max-w-2xl mx-auto">
          A battle-tested four-phase approach that delivers working AI systems
          with clear decision points and zero wasted investment.
        </p>
      </div>

      <!-- Timeline -->
      <div class="relative">
        <!-- Connection Line -->
        <div class="hidden lg:block absolute top-1/2 left-0 right-0 h-px bg-gradient-to-r from-transparent via-primary/30 to-transparent -translate-y-1/2"></div>

        <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-6">
          <div
            v-for="(phase, index) in phases"
            :key="phase.title"
            class="relative group"
          >
            <!-- Phase Card -->
            <div class="card p-6 h-full card-hover relative z-10 bg-background">
              <!-- Phase Number -->
              <div class="flex items-center gap-3 mb-4">
                <div
                  class="w-10 h-10 rounded-xl flex items-center justify-center font-bold mono text-lg"
                  :class="phase.active ? 'bg-primary text-primary-foreground glow' : 'bg-secondary text-muted-foreground'"
                >
                  {{ index + 1 }}
                </div>
                <div class="text-xs text-muted-foreground mono">{{ phase.timeline }}</div>
              </div>

              <!-- Icon -->
              <div class="w-12 h-12 rounded-xl bg-primary/10 flex items-center justify-center mb-4 group-hover:bg-primary/20 transition-colors">
                <Icon :name="phase.icon" class="w-6 h-6 text-primary" />
              </div>

              <!-- Content -->
              <h3 class="text-xl font-semibold mb-2">{{ phase.title }}</h3>
              <p class="text-muted-foreground text-sm mb-4">{{ phase.description }}</p>

              <!-- Deliverables -->
              <div class="space-y-2">
                <div class="text-xs font-medium text-muted-foreground uppercase tracking-wider">Deliverables</div>
                <ul class="space-y-1">
                  <li
                    v-for="deliverable in phase.deliverables"
                    :key="deliverable"
                    class="text-sm text-foreground flex items-center gap-2"
                  >
                    <Icon name="ph:check-circle-bold" class="w-3 h-3 text-primary flex-shrink-0" />
                    {{ deliverable }}
                  </li>
                </ul>
              </div>

              <!-- Decision Point -->
              <div v-if="phase.decisionPoint" class="mt-4 pt-4 border-t border-border">
                <div class="flex items-center gap-2 text-xs text-primary">
                  <Icon name="ph:git-branch-bold" class="w-4 h-4" />
                  <span class="font-medium">{{ phase.decisionPoint }}</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- Summary -->
      <div class="mt-16 text-center">
        <div class="inline-flex items-center gap-6 px-8 py-4 rounded-2xl bg-primary/5 border border-primary/20">
          <div class="text-center">
            <div class="text-2xl font-bold text-primary mono">2-4 weeks</div>
            <div class="text-sm text-muted-foreground">Total Timeline</div>
          </div>
          <div class="w-px h-12 bg-border"></div>
          <div class="text-center">
            <div class="text-2xl font-bold text-foreground">Go/No-Go</div>
            <div class="text-sm text-muted-foreground">at Every Phase</div>
          </div>
          <div class="w-px h-12 bg-border"></div>
          <div class="text-center">
            <div class="text-2xl font-bold text-foreground">Zero Risk</div>
            <div class="text-sm text-muted-foreground">Pay for Results</div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const phases = [
  {
    title: 'Discover',
    timeline: '2-3 days',
    icon: 'ph:magnifying-glass-bold',
    description: 'Rapid assessment of your data, processes, and AI opportunities. No fluff, just technical validation.',
    deliverables: [
      'Data quality assessment',
      'Technical feasibility report',
      'Use case prioritization',
      'Implementation roadmap'
    ],
    decisionPoint: 'Go/No-Go: Is AI the right solution?',
    active: true
  },
  {
    title: 'Design',
    timeline: '3-5 days',
    icon: 'ph:blueprint-bold',
    description: 'Architecture decisions, success metrics, and a working prototype on your actual data.',
    deliverables: [
      'Solution architecture',
      'Success metrics defined',
      'Working prototype',
      'Risk mitigation plan'
    ],
    decisionPoint: 'Go/No-Go: Does the prototype prove value?',
    active: false
  },
  {
    title: 'Deliver',
    timeline: '1-2 weeks',
    icon: 'ph:rocket-launch-bold',
    description: 'Production implementation with enterprise security, testing, and deployment.',
    deliverables: [
      'Production-ready system',
      'Integration testing',
      'Security hardening',
      'Performance optimization'
    ],
    decisionPoint: 'Go/No-Go: Ready for production?',
    active: false
  },
  {
    title: 'Embed',
    timeline: '3-5 days',
    icon: 'ph:graduation-cap-bold',
    description: 'Knowledge transfer to your team. You own the system. No lock-in, no ongoing dependency.',
    deliverables: [
      'Team training sessions',
      'Technical documentation',
      'Operational runbooks',
      'Optimization playbook'
    ],
    decisionPoint: null,
    active: false
  }
]
</script>
