<script setup lang="ts">
import { PhPlus } from '@phosphor-icons/vue'

const props = defineProps<{ items: readonly (readonly [string, string])[]; name: string }>()
const open = ref(0)
const toggle = (i: number) => { open.value = open.value === i ? -1 : i }
</script>

<template>
  <div class="faq grid gap-3">
    <div
      v-for="(f, i) in props.items"
      :key="f[0]"
      class="faq-item rounded-2xl border bg-surface transition-colors duration-200"
      :class="open === i
        ? 'border-[color-mix(in_oklab,var(--color-accent)_48%,transparent)] bg-[linear-gradient(180deg,color-mix(in_oklab,var(--color-accent)_10%,var(--color-surface))_0%,var(--color-surface)_100%)]'
        : 'border-line hover:border-line-strong'"
    >
      <h3>
        <button
          :id="`${name}-b-${i}`"
          type="button"
          class="flex w-full cursor-pointer items-center gap-4 px-5 py-4.5 text-left md:gap-5 md:px-6"
          :aria-expanded="open === i"
          :aria-controls="`${name}-p-${i}`"
          @click="toggle(i)"
        >
          <span class="flex-1 text-base font-medium tracking-[-0.01em] text-fg md:text-lg">{{ f[0] }}</span>
          <span
            class="grid size-8 shrink-0 place-items-center rounded-full border transition-colors duration-200 md:size-9"
            :class="open === i ? 'border-accent bg-accent text-on-accent' : 'border-line-strong bg-canvas/60 text-muted'"
            aria-hidden="true"
          >
            <PhPlus :size="14" weight="bold" class="faq-icon" :class="{ 'is-open': open === i }" />
          </span>
        </button>
      </h3>
      <div
        :id="`${name}-p-${i}`"
        role="region"
        :aria-labelledby="`${name}-b-${i}`"
        class="faq-panel"
        :class="{ 'is-open': open === i }"
      >
        <div class="faq-inner min-h-0 overflow-hidden">
          <p class="max-w-[65ch] px-5 pb-5 text-sm leading-relaxed text-muted md:px-6 md:pb-6 md:text-base">{{ f[1] }}</p>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.faq-item {
  contain: layout style;
}
.faq-icon {
  transition: transform 180ms cubic-bezier(0.2, 0, 0, 1);
  will-change: transform;
}
.faq-icon.is-open {
  transform: rotate(45deg);
}
.faq-panel {
  display: grid;
  grid-template-rows: 0fr;
  transition: grid-template-rows 180ms cubic-bezier(0.2, 0, 0, 1);
}
.faq-panel.is-open {
  grid-template-rows: 1fr;
}
.faq-panel:not(.is-open) {
  visibility: hidden;
  transition: grid-template-rows 180ms cubic-bezier(0.2, 0, 0, 1), visibility 0s 180ms;
}
.faq-inner {
  opacity: 0;
  transform: translate3d(0, -4px, 0);
  transition: opacity 150ms ease-out, transform 180ms cubic-bezier(0.2, 0, 0, 1);
}
.faq-panel.is-open .faq-inner {
  opacity: 1;
  transform: translate3d(0, 0, 0);
}
@media (prefers-reduced-motion: reduce) {
  .faq-icon, .faq-panel, .faq-panel:not(.is-open), .faq-inner { transition: none; }
  .faq-inner { transform: none; }
}
</style>
