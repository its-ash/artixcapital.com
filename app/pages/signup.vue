<script setup lang="ts">
import { PhClock, PhEnvelopeSimple, PhPhone, PhShieldCheck } from '@phosphor-icons/vue'

usePageSeo({
  title: 'Open an account | Artix Capital',
  description: 'Apply for a live or demo trading account with Artix Capital on MetaTrader 5 and nTrader. Spreads from 0.0 pips and 24/5 human onboarding support.'
})

const tel = (s: string) => s.replace(/[^\d+]/g, '')
</script>

<template>
  <main id="main">
    <PageHero
      group="Account opening"
      title="Open your trading account"
      lead="Pick your account tier and trading platform, submit your details, and our onboarding desk will guide you through verification and activation."
      mascot="signup"
    />

    <section class="wrap pb-16 pt-10 md:pb-20 md:pt-12" aria-labelledby="signup-grid-title">
      <h2 id="signup-grid-title" class="sr-only">Account signup form and onboarding steps</h2>

      <div class="grid items-start gap-6 lg:grid-cols-12 lg:gap-8">
        <div class="lg:col-span-8">
          <SignupForm />
        </div>

        <aside class="grid gap-4 lg:sticky lg:top-24 lg:col-span-4">
          <div class="surface-lux rounded-2xl p-6">
            <h3 class="text-base font-semibold tracking-tight text-fg">What happens next</h3>
            <ol class="mt-4 grid gap-4">
              <li v-for="(s, i) in STEPS" :key="s.title" class="flex items-start gap-3">
                <span class="grid size-7 shrink-0 place-items-center rounded-full border border-line-strong bg-canvas font-mono text-xs tabular-nums text-accent-soft" aria-hidden="true">
                  {{ i + 1 }}
                </span>
                <div class="min-w-0">
                  <p class="text-sm font-medium text-fg">{{ s.title }}</p>
                  <p class="mt-0.5 text-xs leading-relaxed text-muted">{{ s.desc }}</p>
                </div>
              </li>
            </ol>
          </div>

          <div class="surface-lux rounded-2xl p-6">
            <h3 class="text-base font-semibold tracking-tight text-fg">Direct onboarding desk</h3>
            <ul class="mt-4 grid gap-3 text-sm">
              <li class="flex items-center gap-3">
                <PhPhone :size="16" weight="duotone" class="shrink-0 text-accent-soft" aria-hidden="true" />
                <a :href="`tel:${tel(PHONE)}`" class="font-mono text-fg transition-colors hover:text-accent-soft">{{ PHONE }}</a>
              </li>
              <li class="flex items-center gap-3">
                <PhEnvelopeSimple :size="16" weight="duotone" class="shrink-0 text-accent-soft" aria-hidden="true" />
                <a :href="`mailto:${EMAIL}`" class="font-mono text-fg transition-colors hover:text-accent-soft">{{ EMAIL }}</a>
              </li>
              <li class="flex items-center gap-3 text-muted">
                <PhClock :size="16" weight="duotone" class="shrink-0 text-accent-soft" aria-hidden="true" />
                <span>Staffed 24 hours, five days a week</span>
              </li>
            </ul>
          </div>

          <div class="surface-lux rounded-2xl p-6 text-xs leading-relaxed text-muted">
            <p class="flex items-center gap-2 font-medium text-fg">
              <PhShieldCheck :size="16" weight="duotone" class="shrink-0 text-accent-soft" aria-hidden="true" />
              Eligibility notice
            </p>
            <p class="mt-2">
              {{ COMPANY }} (Reg. {{ REG_NO }}) does not provide services to citizens or residents of {{ RESTRICTED_LIST }}.
            </p>
          </div>
        </aside>
      </div>
    </section>
  </main>
</template>
