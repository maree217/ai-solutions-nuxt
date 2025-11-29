<template>
  <section class="section-padding">
    <div class="container-custom">
      <!-- Section Header -->
      <div class="text-center mb-16">
        <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-primary/10 border border-primary/20 mb-6">
          <Icon name="ph:certificate-bold" class="w-4 h-4 text-primary" />
          <span class="text-sm font-medium text-primary">Technical Credentials</span>
        </div>
        <h2 class="text-3xl md:text-4xl lg:text-5xl font-bold mb-6">
          Built by Engineers,
          <br class="hidden md:block" />
          <span class="gradient-text">Not Consultants</span>
        </h2>
        <p class="text-lg text-muted-foreground max-w-2xl mx-auto">
          Deep technical expertise across the full AI stack, with certifications
          and partnerships that matter.
        </p>
      </div>

      <!-- Credentials Grid -->
      <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-6 mb-16">
        <div
          v-for="credential in credentials"
          :key="credential.title"
          class="card p-6 text-center card-hover"
        >
          <div class="w-16 h-16 mx-auto rounded-xl bg-secondary flex items-center justify-center mb-4">
            <Icon :name="credential.icon" class="w-8 h-8 text-primary" />
          </div>
          <h3 class="font-semibold mb-1">{{ credential.title }}</h3>
          <p class="text-sm text-muted-foreground">{{ credential.description }}</p>
        </div>
      </div>

      <!-- Technical Stack -->
      <div class="max-w-4xl mx-auto">
        <h3 class="text-xl font-semibold text-center mb-8">Production-Ready Stack</h3>
        <div class="grid grid-cols-2 md:grid-cols-4 lg:grid-cols-6 gap-4">
          <div
            v-for="tech in techStack"
            :key="tech.name"
            class="flex flex-col items-center gap-2 p-4 rounded-xl bg-secondary/50 hover:bg-secondary transition-colors"
          >
            <Icon :name="tech.icon" class="w-8 h-8 text-foreground" />
            <span class="text-xs text-muted-foreground text-center">{{ tech.name }}</span>
          </div>
        </div>
      </div>

      <!-- Differentiators -->
      <div class="mt-16 grid md:grid-cols-3 gap-8">
        <div
          v-for="diff in differentiators"
          :key="diff.title"
          class="text-center"
        >
          <div class="text-4xl font-bold text-primary mono mb-2">{{ diff.stat }}</div>
          <h3 class="font-semibold mb-1">{{ diff.title }}</h3>
          <p class="text-sm text-muted-foreground">{{ diff.description }}</p>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const credentials = [
  {
    title: 'Azure AI Engineer',
    description: 'Microsoft certified for enterprise AI solutions',
    icon: 'simple-icons:microsoftazure'
  },
  {
    title: 'AWS ML Specialty',
    description: 'Amazon Web Services machine learning certified',
    icon: 'simple-icons:amazonaws'
  },
  {
    title: 'Production Systems',
    description: 'Shipped to millions of users across multiple industries',
    icon: 'ph:rocket-launch-bold'
  },
  {
    title: 'Open Source',
    description: 'Active contributor to AI/ML open source projects',
    icon: 'ph:github-logo-bold'
  }
]

const techStack = [
  { name: 'Python', icon: 'simple-icons:python' },
  { name: 'PyTorch', icon: 'simple-icons:pytorch' },
  { name: 'OpenAI', icon: 'simple-icons:openai' },
  { name: 'Azure', icon: 'simple-icons:microsoftazure' },
  { name: 'AWS', icon: 'simple-icons:amazonaws' },
  { name: 'Docker', icon: 'simple-icons:docker' },
  { name: 'Kubernetes', icon: 'simple-icons:kubernetes' },
  { name: 'PostgreSQL', icon: 'simple-icons:postgresql' },
  { name: 'Redis', icon: 'simple-icons:redis' },
  { name: 'FastAPI', icon: 'simple-icons:fastapi' },
  { name: 'TypeScript', icon: 'simple-icons:typescript' },
  { name: 'LangChain', icon: 'ph:link-bold' }
]

const differentiators = [
  {
    stat: '10+',
    title: 'Years in AI/ML',
    description: 'Building production systems since before the GenAI hype'
  },
  {
    stat: '100%',
    title: 'Senior Talent',
    description: 'No juniors, no pyramid. You get the expert directly.'
  },
  {
    stat: '0',
    title: 'Sales People',
    description: 'The person you talk to is the person who builds.'
  }
]
</script>
