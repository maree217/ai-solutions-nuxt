<template>
  <footer class="border-t border-border bg-card">
    <div class="container-custom py-12">
      <div class="grid md:grid-cols-4 gap-8 mb-8">
        <!-- Brand -->
        <div class="md:col-span-2">
          <a href="#" class="flex items-center gap-2 mb-4">
            <div class="w-10 h-10 rounded-lg bg-primary flex items-center justify-center glow">
              <Icon name="ph:hammer-bold" class="w-6 h-6 text-primary-foreground" />
            </div>
            <span class="text-xl font-bold">
              Forge<span class="text-primary">AI</span>
            </span>
          </a>
          <p class="text-muted-foreground text-sm mb-4 max-w-sm">
            We build production AI systems in weeks, not months.
            Working systems, not slide decks.
          </p>
          <div class="flex items-center gap-4">
            <a
              href="https://linkedin.com/in/"
              target="_blank"
              class="w-10 h-10 rounded-lg bg-secondary flex items-center justify-center hover:bg-primary/20 transition-colors"
            >
              <Icon name="ph:linkedin-logo-bold" class="w-5 h-5 text-muted-foreground hover:text-primary" />
            </a>
            <a
              href="https://github.com/"
              target="_blank"
              class="w-10 h-10 rounded-lg bg-secondary flex items-center justify-center hover:bg-primary/20 transition-colors"
            >
              <Icon name="ph:github-logo-bold" class="w-5 h-5 text-muted-foreground hover:text-primary" />
            </a>
            <a
              href="mailto:hello@forgeai.consulting"
              class="w-10 h-10 rounded-lg bg-secondary flex items-center justify-center hover:bg-primary/20 transition-colors"
            >
              <Icon name="ph:envelope-bold" class="w-5 h-5 text-muted-foreground hover:text-primary" />
            </a>
          </div>
        </div>

        <!-- Quick Links -->
        <div>
          <h3 class="font-semibold mb-4">Quick Links</h3>
          <ul class="space-y-2">
            <li>
              <a href="#problem" class="text-sm text-muted-foreground hover:text-foreground transition-colors">
                The Problem
              </a>
            </li>
            <li>
              <a href="#methodology" class="text-sm text-muted-foreground hover:text-foreground transition-colors">
                Our Approach
              </a>
            </li>
            <li>
              <a href="#services" class="text-sm text-muted-foreground hover:text-foreground transition-colors">
                Services
              </a>
            </li>
            <li>
              <a href="#results" class="text-sm text-muted-foreground hover:text-foreground transition-colors">
                Results
              </a>
            </li>
            <li>
              <a href="#contact" class="text-sm text-muted-foreground hover:text-foreground transition-colors">
                Contact
              </a>
            </li>
          </ul>
        </div>

        <!-- Contact -->
        <div>
          <h3 class="font-semibold mb-4">Get in Touch</h3>
          <ul class="space-y-3">
            <li class="flex items-center gap-2 text-sm text-muted-foreground">
              <Icon name="ph:envelope-bold" class="w-4 h-4 text-primary" />
              <a href="mailto:hello@forgeai.consulting" class="hover:text-foreground transition-colors">
                hello@forgeai.consulting
              </a>
            </li>
            <li class="flex items-center gap-2 text-sm text-muted-foreground">
              <Icon name="ph:map-pin-bold" class="w-4 h-4 text-primary" />
              <span>London, UK</span>
            </li>
            <li class="flex items-center gap-2 text-sm text-muted-foreground">
              <Icon name="ph:globe-bold" class="w-4 h-4 text-primary" />
              <span>Remote-first worldwide</span>
            </li>
          </ul>
        </div>
      </div>

      <!-- Bottom Bar -->
      <div class="pt-8 border-t border-border flex flex-col md:flex-row items-center justify-between gap-4">
        <p class="text-sm text-muted-foreground">
          © {{ new Date().getFullYear() }} Forge AI Consulting. All rights reserved.
        </p>
        <div class="flex items-center gap-6">
          <a href="#" class="text-sm text-muted-foreground hover:text-foreground transition-colors">
            Privacy Policy
          </a>
          <a href="#" class="text-sm text-muted-foreground hover:text-foreground transition-colors">
            Terms of Service
          </a>
        </div>
      </div>
    </div>
  </footer>
</template>
