<template>
  <section id="contact" class="section-padding relative overflow-hidden">
    <!-- Background Effects -->
    <div class="absolute inset-0 pointer-events-none">
      <div class="absolute top-0 left-1/4 w-96 h-96 bg-primary/5 rounded-full blur-3xl"></div>
      <div class="absolute bottom-0 right-1/4 w-80 h-80 bg-cyan-500/5 rounded-full blur-3xl"></div>
    </div>

    <div class="container-custom relative z-10">
      <div class="max-w-4xl mx-auto">
        <!-- Main CTA Card -->
        <div class="card p-8 md:p-12 border-primary/30 text-center relative overflow-hidden">
          <!-- Gradient Border Effect -->
          <div class="absolute inset-0 bg-gradient-to-br from-primary/10 via-transparent to-cyan-500/10 rounded-2xl"></div>

          <div class="relative z-10">
            <!-- Icon -->
            <div class="w-16 h-16 mx-auto rounded-2xl bg-primary flex items-center justify-center mb-6 glow-intense">
              <Icon name="ph:calendar-check-bold" class="w-8 h-8 text-primary-foreground" />
            </div>

            <!-- Headline -->
            <h2 class="text-3xl md:text-4xl font-bold mb-4">
              Ready to Ship AI That Works?
            </h2>
            <p class="text-lg text-muted-foreground mb-8 max-w-2xl mx-auto">
              Book a 30-minute technical discovery call. No sales pitch—just a
              conversation with an engineer about your AI challenges and whether
              we can help.
            </p>

            <!-- What to Expect -->
            <div class="grid md:grid-cols-3 gap-6 mb-10">
              <div class="flex flex-col items-center gap-2">
                <div class="w-10 h-10 rounded-xl bg-primary/10 flex items-center justify-center">
                  <Icon name="ph:chat-teardrop-bold" class="w-5 h-5 text-primary" />
                </div>
                <span class="text-sm font-medium">Technical Discussion</span>
                <span class="text-xs text-muted-foreground">Not a sales call</span>
              </div>
              <div class="flex flex-col items-center gap-2">
                <div class="w-10 h-10 rounded-xl bg-primary/10 flex items-center justify-center">
                  <Icon name="ph:lightbulb-bold" class="w-5 h-5 text-primary" />
                </div>
                <span class="text-sm font-medium">Honest Assessment</span>
                <span class="text-xs text-muted-foreground">Even if AI isn't right</span>
              </div>
              <div class="flex flex-col items-center gap-2">
                <div class="w-10 h-10 rounded-xl bg-primary/10 flex items-center justify-center">
                  <Icon name="ph:path-bold" class="w-5 h-5 text-primary" />
                </div>
                <span class="text-sm font-medium">Clear Next Steps</span>
                <span class="text-xs text-muted-foreground">No pressure follow-up</span>
              </div>
            </div>

            <!-- CTA Buttons -->
            <div class="flex flex-col sm:flex-row items-center justify-center gap-4 mb-6">
              <a
                href="mailto:hello@forgeai.consulting?subject=Discovery%20Call%20Request"
                class="btn btn-primary btn-xl w-full sm:w-auto glow-intense"
              >
                <Icon name="ph:envelope-bold" class="w-5 h-5 mr-2" />
                Request Discovery Call
              </a>
              <a
                href="https://linkedin.com/in/"
                target="_blank"
                class="btn btn-secondary btn-xl w-full sm:w-auto"
              >
                <Icon name="ph:linkedin-logo-bold" class="w-5 h-5 mr-2" />
                Connect on LinkedIn
              </a>
            </div>

            <!-- Trust Signal -->
            <p class="text-sm text-muted-foreground">
              <Icon name="ph:shield-check-bold" class="w-4 h-4 inline mr-1 text-primary" />
              Your data and requirements remain confidential. No obligation.
            </p>
          </div>
        </div>

        <!-- Alternative Contact -->
        <div class="mt-8 text-center">
          <p class="text-muted-foreground text-sm">
            Prefer to start with a question?
            <a href="mailto:hello@forgeai.consulting" class="text-primary hover:underline">
              hello@forgeai.consulting
            </a>
          </p>
        </div>
      </div>
    </div>
  </section>
</template>
