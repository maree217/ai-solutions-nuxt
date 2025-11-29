<template>
  <section class="relative min-h-screen flex items-center pt-20 overflow-hidden">
    <!-- Background Effects -->
    <div class="absolute inset-0 pointer-events-none">
      <div class="absolute top-1/4 left-1/4 w-96 h-96 bg-primary/10 rounded-full blur-3xl animate-pulse-slow"></div>
      <div class="absolute bottom-1/4 right-1/4 w-80 h-80 bg-cyan-500/10 rounded-full blur-3xl animate-pulse-slow" style="animation-delay: 1s"></div>
      <div class="absolute top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2 w-[800px] h-[800px] border border-primary/5 rounded-full"></div>
      <div class="absolute top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2 w-[600px] h-[600px] border border-primary/10 rounded-full"></div>
    </div>

    <div class="container-custom relative z-10">
      <div class="max-w-4xl mx-auto text-center">
        <!-- Badge -->
        <div class="inline-flex items-center gap-2 px-4 py-2 rounded-full bg-primary/10 border border-primary/20 mb-8">
          <span class="w-2 h-2 bg-primary rounded-full animate-pulse"></span>
          <span class="text-sm font-medium text-primary">AI Systems That Actually Ship</span>
        </div>

        <!-- Main Headline -->
        <h1 class="text-4xl sm:text-5xl md:text-6xl lg:text-7xl font-bold tracking-tight mb-6">
          <span class="text-foreground">Working Systems.</span>
          <br />
          <span class="gradient-text">Not Slide Decks.</span>
        </h1>

        <!-- Subheadline -->
        <p class="text-lg md:text-xl text-muted-foreground max-w-2xl mx-auto mb-8 text-balance">
          We build production AI systems in weeks, not months.
          Direct senior engineering access. No junior pyramid.
          Outcome-based pricing that aligns our success with yours.
        </p>

        <!-- Stats Row -->
        <div class="flex flex-wrap justify-center gap-8 md:gap-12 mb-10">
          <div class="text-center">
            <div class="text-3xl md:text-4xl font-bold text-primary mono">95%</div>
            <div class="text-sm text-muted-foreground">of AI pilots fail</div>
          </div>
          <div class="text-center">
            <div class="text-3xl md:text-4xl font-bold text-foreground mono">Ours ship.</div>
            <div class="text-sm text-muted-foreground">to production</div>
          </div>
        </div>

        <!-- CTA Buttons -->
        <div class="flex flex-col sm:flex-row items-center justify-center gap-4">
          <a href="#contact" class="btn btn-primary btn-xl w-full sm:w-auto glow-intense">
            <Icon name="ph:calendar-check-bold" class="w-5 h-5 mr-2" />
            Book a Discovery Call
          </a>
          <a href="#methodology" class="btn btn-secondary btn-xl w-full sm:w-auto">
            <Icon name="ph:play-bold" class="w-5 h-5 mr-2" />
            See Our Approach
          </a>
        </div>

        <!-- Trust Signal -->
        <p class="mt-10 text-sm text-muted-foreground">
          <Icon name="ph:shield-check-bold" class="w-4 h-4 inline mr-1 text-primary" />
          No sales pitch. Just a technical conversation about your AI challenges.
        </p>
      </div>
    </div>

    <!-- Scroll Indicator -->
    <div class="absolute bottom-8 left-1/2 -translate-x-1/2 animate-bounce">
      <Icon name="ph:caret-down-bold" class="w-6 h-6 text-muted-foreground" />
    </div>
  </section>
</template>
