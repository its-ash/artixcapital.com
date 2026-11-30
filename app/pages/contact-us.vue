<script setup lang="ts">
import { PhArrowRight, PhClock, PhEnvelopeSimple, PhMapPin, PhPhone } from '@phosphor-icons/vue'

usePageSeo({
  title: 'Contact us | Artix Capital',
  description: 'Reach the Artix Capital support desk: +44 7822 018441 and support@artixcapital.com, staffed 24 hours a day, five days a week.'
})

const tel = (s: string) => s.replace(/[^\d+]/g, '')

const topics = [
  ['Verification help', 'Document checks, KYC retries, approval status.'],
  ['Payments', 'Deposits, withdrawals, provider questions.'],
  ['Trading conditions', 'Spreads, commissions, symbols, sessions.'],
  ['Platform access', 'Logins, terminals, MT5 credentials.']
] as const

const channels = [
  { icon: PhPhone, label: 'Phone, desk answers directly', value: PHONE, href: `tel:${tel(PHONE)}`, mono: true },
  { icon: PhEnvelopeSimple, label: 'Email, same-day replies', value: EMAIL, href: `mailto:${EMAIL}`, mono: true },
  { icon: PhMapPin, label: 'Registered office', value: OFFICE },
  { icon: PhClock, label: 'Hours', value: '24 hours, five days' }
]
</script>

<template>
  <main id="main">
    <PageHero
      group="Company"
      title="Talk to a real person"
      lead="No bots, no ticket maze. Questions about accounts, verification, payments or trading conditions get direct answers from the desk, through every session."
      mascot="contact"
    >
      <a href="#ct-form" class="btn btn-primary h-13 px-7">
        Send a message
        <span class="btn-icon" aria-hidden="true"><PhArrowRight :size="18" weight="bold" /><PhArrowRight :size="18" weight="bold" /></span>
      </a>
      <a :href="`tel:${tel(PHONE)}`" class="btn btn-ghost h-13 px-7">Call now</a>
      <template #aside>
        <ul class="grid gap-3">
          <li v-for="c in channels" :key="c.label" v-spot class="card flex items-center gap-4 px-5 py-4">
            <span class="card-icon shrink-0" aria-hidden="true"><component :is="c.icon" :size="20" weight="duotone" /></span>
            <span class="min-w-0">
              <span class="block text-xs text-muted">{{ c.label }}</span>
              <a v-if="c.href" :href="c.href" class="block break-words text-base transition-colors after:absolute after:inset-0 hover:text-accent-soft md:text-lg" :class="c.mono ? 'font-mono' : ''">{{ c.value }}</a>
              <span v-else class="block text-base leading-snug md:text-lg">{{ c.value }}</span>
            </span>
          </li>
        </ul>
      </template>
    </PageHero>

    <PageSection id="ct-form" title="Send a message" lead="Write directly to the support desk. Every enquiry goes straight to our team with a confirmation copy to your inbox.">
      <div class="grid items-start gap-6 lg:grid-cols-12 lg:gap-8">
        <div class="lg:col-span-8">
          <ContactForm />
        </div>
        <aside class="grid gap-4 lg:sticky lg:top-24 lg:col-span-4">
          <div class="surface-lux rounded-2xl p-6">
            <h3 class="text-base font-semibold tracking-tight text-fg">Most questions resolve on first contact</h3>
            <ul class="mt-4 grid gap-3.5">
              <li v-for="[t, d] in topics" :key="t">
                <p class="text-sm font-medium text-fg">{{ t }}</p>
                <p class="mt-0.5 text-xs leading-relaxed text-muted">{{ d }}</p>
              </li>
            </ul>
          </div>
        </aside>
      </div>
    </PageSection>
  </main>
</template>
