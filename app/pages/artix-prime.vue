<script setup lang="ts">
usePageSeo({
  title: 'Artix Prime | Institutional Liquidity & Prime-of-Prime | Artix Capital',
  description: 'Artix Prime delivers multi-asset institutional liquidity, FIX 4.4 API connectivity, ultra-low latency execution and bespoke margin facilities for brokers, funds and prop firms.'
})

const stats = [
  ['Asset classes', '6+'],
  ['Raw spreads from', '0.0 pips'],
  ['Connectivity', 'FIX 4.4'],
  ['Desk coverage', '24/5']
] as const

const capabilities = [
  ['Multi-asset Prime liquidity', 'Aggregated Tier-1 bank and non-bank liquidity across FX, precious metals, indices, commodities, equities and crypto CFDs from a single margin account.'],
  ['FIX 4.4 & bridge connectivity', 'Direct low-latency cross-connects via FIX 4.4 API, nTrader, MetaTrader 5 gateways and leading institutional bridges with full depth-of-market feeds.'],
  ['Bespoke execution routing', 'Custom liquidity streams tailored to retail brokers, hedge funds, prop firms and quantitative desks with transparent post-trade analytics.'],
  ['Single-margin efficiency', 'Cross-margin across all six asset classes with flexible collateral options and automated real-time risk telemetry.'],
  ['Resilient infrastructure', 'Redundant matching engines and colocation near major pricing hubs keep fills consistent through high-impact macro releases.'],
  ['Dedicated institutional desk', 'Direct access to senior liquidity managers and technical integration engineers from onboarding through daily operations.']
] as const

const specs = [
  ['Eligible clients', 'Brokers, prop firms, hedge funds, family offices, asset managers'],
  ['Instruments', 'Spot FX, metals, global indices, energy, equities, crypto CFDs'],
  ['Connectivity', 'FIX 4.4 API, nTrader Institutional, MT5 Gateway, bridge plugins'],
  ['Pricing model', 'Raw institutional spreads from 0.0 pips with tiered volume commission'],
  ['Margin account', 'Unified multi-asset cross-margin in USD'],
  ['Reporting', 'Real-time exposure dashboard, execution quality and daily statements'],
  ['Support', '24/5 dedicated institutional desk & technical integration team']
] as const

const steps = [
  ['Scope your flow', 'Share your target instruments, monthly volume and preferred connectivity stack with our institutional desk.'],
  ['Integrate & test', 'Receive sandbox FIX 4.4 credentials or bridge routing, validate depth-of-market feeds and benchmark execution.'],
  ['Go live at scale', 'Activate unified cross-margin funding and scale across multi-asset liquidity pools with ongoing desk support.']
] as const

const faqs = [
  ['Who is Artix Prime built for?', 'Artix Prime serves regulated and offshore brokers, proprietary trading firms, hedge funds, family offices and high-volume quantitative desks requiring institutional liquidity and API execution.'],
  ['How do we connect to Artix Prime liquidity?', 'You can connect directly over FIX 4.4 API, through nTrader Institutional, via MetaTrader 5 gateway bridges, or using standard third-party liquidity bridges.'],
  ['Can we cross-margin multiple asset classes?', 'Yes. Artix Prime provides a single unified USD margin account covering FX, precious metals, indices, commodities, equities and crypto CFDs.'],
  ['Do you offer custom liquidity streams?', 'Yes. Our liquidity management team builds tailored pricing feeds and execution profiles matched to your order flow characteristics.']
] as const
</script>

<template>
  <main id="main">
    <PageHero
      group="Institutional · Artix Prime"
      title="Institutional liquidity, built to transform your execution"
      lead="Prime-of-Prime multi-asset liquidity, FIX 4.4 API connectivity and unified cross-margining — engineered for brokers, prop firms, funds and high-volume desks."
      mascot="prime"
    >
      <a :href="`mailto:${EMAIL}?subject=Artix%20Prime%20Institutional%20Enquiry`" class="btn btn-primary h-13 px-7">Request Prime access</a>
      <NuxtLink to="/contact-us/" class="btn btn-ghost h-13 px-7">Talk to the desk</NuxtLink>
    </PageHero>

    <PageSection id="prime-stats" title="Prime at a glance">
      <PageStats :items="stats" />
    </PageSection>

    <PageSection id="prime-capabilities" title="Built for institutional flow">
      <PageFeatures :items="capabilities" />
    </PageSection>

    <PageSection id="prime-steps" title="Onboarding to live liquidity">
      <PageSteps :items="steps" />
    </PageSection>

    <PageSection id="prime-specs" title="Institutional specifications">
      <PageSpecs :rows="specs" />
    </PageSection>

    <PageFaqSection id="prime-faq" title="Frequently asked questions" :items="faqs" />

    <PageCta title="Ready to plug into Artix Prime?" :demo="false" />
  </main>
</template>
