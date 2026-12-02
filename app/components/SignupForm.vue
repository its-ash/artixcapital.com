<script setup lang="ts">
import type { Component } from 'vue'
import {
  PhArrowRight,
  PhCheck,
  PhCheckCircle,
  PhCircleNotch,
  PhEnvelopeSimple,
  PhWarningCircle
} from '@phosphor-icons/vue'
import BrandMetaTrader from '~/components/icons/BrandMetaTrader.vue'
import BrandNtrader from '~/components/icons/BrandNtrader.vue'

type AccountId = 'core' | 'edge' | 'elite' | 'coverage' | 'demo'
type PlatformId = 'MetaTrader 5' | 'nTrader'
type Field = 'name' | 'email' | 'phone' | 'country' | 'notes' | 'consent'
type Status = 'idle' | 'sending' | 'sent' | 'error'

const NAME_RE = /^[\p{L}][\p{L}\s'’.-]*$/u
const COUNTRY_RE = /^[\p{L}][\p{L}\s'’.,()-]*$/u
const EMAIL_RE = /^[a-zA-Z0-9.!#$%&'*+/=?^_`{|}~-]+@[a-zA-Z0-9](?:[a-zA-Z0-9-]{0,61}[a-zA-Z0-9])?(?:\.[a-zA-Z0-9](?:[a-zA-Z0-9-]{0,61}[a-zA-Z0-9])?)*\.[a-zA-Z]{2,24}$/
const PHONE_RE = /^\+?[\d\s().-]{7,24}$/
const CONTROL_RE = /[\p{C}]/u
const URL_RE = /(?:https?:\/\/|www\.)/i
const REPEAT_RE = /(.)\1{4,}/u

const isValidEmail = (v: string) => {
  if (v.length > 254 || CONTROL_RE.test(v) || !EMAIL_RE.test(v)) return false
  const local = v.slice(0, v.indexOf('@'))
  return local.length <= 64 && !local.startsWith('.') && !local.endsWith('.') && !local.includes('..')
}

const isValidPhone = (v: string) => {
  if (!PHONE_RE.test(v)) return false
  const digits = v.replace(/\D/g, '')
  return digits.length >= 7 && digits.length <= 15 && !/^(\d)\1+$/.test(digits)
}

const PLATFORMS: { id: PlatformId; label: string; desc: string; icon: Component }[] = [
  { id: 'MetaTrader 5', label: 'MetaTrader 5', desc: 'Desktop, web & mobile', icon: BrandMetaTrader },
  { id: 'nTrader', label: 'nTrader', desc: 'Windows, browser & mobile', icon: BrandNtrader }
]

const COUNTRIES = [
  'Albania', 'Andorra', 'Argentina', 'Armenia', 'Australia', 'Austria', 'Azerbaijan',
  'Bahamas', 'Bahrain', 'Bangladesh', 'Belgium', 'Botswana', 'Brazil', 'Brunei', 'Bulgaria',
  'Cambodia', 'Canada', 'Chile', 'China', 'Colombia', 'Costa Rica', 'Croatia', 'Cyprus', 'Czechia',
  'Denmark', 'Dominican Republic', 'Ecuador', 'Egypt', 'Estonia', 'Finland', 'France',
  'Georgia', 'Germany', 'Ghana', 'Greece', 'Hong Kong', 'Hungary', 'Iceland', 'Indonesia', 'Ireland', 'Israel', 'Italy',
  'Jamaica', 'Japan', 'Jordan', 'Kazakhstan', 'Kenya', 'Kuwait', 'Latvia', 'Lebanon', 'Liechtenstein', 'Lithuania', 'Luxembourg',
  'Malaysia', 'Maldives', 'Malta', 'Mauritius', 'Mexico', 'Moldova', 'Monaco', 'Mongolia', 'Montenegro', 'Morocco',
  'Namibia', 'Netherlands', 'New Zealand', 'Nigeria', 'Norway', 'Oman',
  'Pakistan', 'Panama', 'Paraguay', 'Peru', 'Philippines', 'Poland', 'Portugal', 'Qatar',
  'Romania', 'Saint Lucia', 'Saudi Arabia', 'Serbia', 'Seychelles', 'Singapore', 'Slovakia', 'Slovenia', 'South Africa', 'South Korea', 'Spain', 'Sri Lanka', 'Sweden', 'Switzerland',
  'Taiwan', 'Tanzania', 'Thailand', 'Trinidad and Tobago', 'Tunisia', 'Turkey',
  'Uganda', 'Ukraine', 'United Kingdom', 'Uruguay', 'Uzbekistan', 'Vietnam', 'Zambia'
] as const

const RESTRICTED_TERMS = new Set([
  'united states', 'the united states', 'united states of america', 'usa', 'us', 'u s a', 'u s',
  'cuba', 'cu',
  'iraq', 'iq',
  'myanmar', 'burma', 'mm',
  'north korea', 'dprk', 'democratic peoples republic of korea', 'kp',
  'sudan', 'sd',
  'united arab emirates', 'the united arab emirates', 'uae', 'u a e', 'ae',
  'india', 'in'
])

const ACCOUNT_OPTIONS = ACCOUNTS.map(a => {
  const min = a.specs.find(s => s.k === 'Min. deposit')?.v
  const spread = a.specs.find(s => s.k === 'Spreads from')?.v
  const meta = a.id === 'demo' ? 'Virtual funds · No deposit' : [min ? `${min} min` : '', spread ? `${spread} spreads` : ''].filter(Boolean).join(' · ')
  return { id: a.id as AccountId, name: a.name, tag: a.tag, icon: a.icon, meta }
})

const ACCOUNT_IDS = new Set<string>(ACCOUNT_OPTIONS.map(a => a.id))
const PRIVACY_HREF = POLICIES.find(p => p.label === 'Privacy Policy')?.href ?? '/files/Privacy-Policy.pdf'
const RISK_HREF = POLICIES.find(p => p.label === 'Risk Disclosure')?.href ?? '/files/Risk-Disclosure-Policy.pdf'

const FORM_NAME = 'signup'
const route = useRoute()
const runtimeConfig = useRuntimeConfig()
const endpoint = computed(() => String(runtimeConfig.public.leadsEndpoint || '').trim())
const formKey = computed(() => String(runtimeConfig.public.leadsFormKey || '').trim())

const form = reactive({
  account: 'core' as AccountId,
  platform: 'MetaTrader 5' as PlatformId,
  name: '',
  email: '',
  phone: '',
  country: '',
  notes: '',
  consent: false
})

const honeypot = ref('')
const dirty = reactive<Record<Field, boolean>>({
  name: false,
  email: false,
  phone: false,
  country: false,
  notes: false,
  consent: false
})
const touched = reactive<Record<Field, boolean>>({
  name: false,
  email: false,
  phone: false,
  country: false,
  notes: false,
  consent: false
})
const status = ref<Status>('idle')
const submitError = ref('')
const liveAnnouncement = ref('')
const submitted = ref<{ name: string; email: string; account: string; platform: PlatformId } | null>(null)
const doneHeading = useTemplateRef<HTMLHeadingElement>('doneHeading')

let announceTimer: ReturnType<typeof setTimeout> | undefined

const activeAccount = computed(() => ACCOUNT_OPTIONS.find(a => a.id === form.account) ?? ACCOUNT_OPTIONS[0]!)
const mailSubject = computed(() => `New account application: ${activeAccount.value.name} (${form.platform})`)

const normalizeCountry = (v: string) => v.trim().toLowerCase().replace(/[^a-z\s]/g, ' ').replace(/\s+/g, ' ').trim()

const validateField = (k: Field): string => {
  if (k === 'name') {
    const v = form.name.trim()
    if (v.length < 2) return 'Enter your full name.'
    if (v.length > 100) return 'Use 100 characters or fewer.'
    if (CONTROL_RE.test(v) || !NAME_RE.test(v) || (v.match(/\p{L}/gu)?.length ?? 0) < 2 || REPEAT_RE.test(v)) {
      return 'Enter a valid full name using letters only.'
    }
    return ''
  }
  if (k === 'email') {
    const v = form.email.trim()
    if (!v) return 'Enter your email address.'
    if (!isValidEmail(v)) return 'Enter an email address in the format you@example.com.'
    return ''
  }
  if (k === 'phone') {
    const v = form.phone.trim()
    if (!v) return 'Enter your phone number.'
    if (!isValidPhone(v)) return 'Enter a valid phone number including country code.'
    return ''
  }
  if (k === 'country') {
    const v = form.country.trim()
    if (v.length < 2) return 'Enter your country of residence.'
    if (v.length > 80) return 'Use 80 characters or fewer.'
    if (CONTROL_RE.test(v) || !COUNTRY_RE.test(v) || (v.match(/\p{L}/gu)?.length ?? 0) < 2) {
      return 'Enter a valid country name.'
    }
    if (RESTRICTED_TERMS.has(normalizeCountry(v))) {
      return `Artix Capital Ltd does not offer services to residents of ${RESTRICTED_LIST}.`
    }
    return ''
  }
  if (k === 'notes') {
    const v = form.notes.trim()
    if (!v) return ''
    if (v.length > 160) return 'Use 160 characters or fewer.'
    if (CONTROL_RE.test(v) || URL_RE.test(v) || (v.match(/[\p{L}\p{N}]/gu)?.length ?? 0) < 2) {
      return 'Enter a valid referral code or note without URLs.'
    }
    return ''
  }
  if (k === 'consent') {
    return form.consent ? '' : 'Confirm eligibility and acceptance of the disclosures to continue.'
  }
  return ''
}

const errors = computed<Record<Field, string>>(() => ({
  name: touched.name ? validateField('name') : '',
  email: touched.email ? validateField('email') : '',
  phone: touched.phone ? validateField('phone') : '',
  country: touched.country ? validateField('country') : '',
  notes: touched.notes ? validateField('notes') : '',
  consent: touched.consent ? validateField('consent') : ''
}))

const describedBy = (k: Field, hintId?: string) => {
  const ids = [hintId ?? '', errors.value[k] ? `signup-${k}-err` : ''].filter(Boolean)
  return ids.length ? ids.join(' ') : undefined
}

const announce = (msg: string) => {
  clearTimeout(announceTimer)
  liveAnnouncement.value = ''
  if (!msg) return
  announceTimer = setTimeout(() => {
    liveAnnouncement.value = msg
  }, 450)
}

const onBlur = (k: Field, label: string) => {
  const val = k === 'consent' ? form.consent : form[k].trim()
  if (!touched[k] && !dirty[k] && !val) return
  touched[k] = true
  const err = validateField(k)
  if (err) announce(`${label}: ${err}`)
}

const onInput = (k: Field) => {
  dirty[k] = true
  if (!touched[k]) return
  if (!validateField(k)) liveAnnouncement.value = ''
}

const syncQuery = () => {
  const qEmail = typeof route.query.email === 'string' ? route.query.email.trim() : ''
  if (qEmail && !form.email) form.email = qEmail.slice(0, 254)

  const qAcc = typeof route.query.account === 'string' ? route.query.account.trim().toLowerCase() : ''
  if (qAcc && ACCOUNT_IDS.has(qAcc)) form.account = qAcc as AccountId

  const qPlat = typeof route.query.platform === 'string' ? route.query.platform.trim().toLowerCase() : ''
  if (qPlat === 'mt5' || qPlat === 'metatrader5' || qPlat === 'metatrader 5') form.platform = 'MetaTrader 5'
  else if (qPlat === 'ntrader') form.platform = 'nTrader'
}

onMounted(syncQuery)
watch(() => route.query, syncQuery)
onBeforeUnmount(() => clearTimeout(announceTimer))

const postPayload = async (url: string, key: string, payload: Record<string, string>) => {
  return fetch(url, {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      Accept: 'application/json',
      'X-Form-Key': key
    },
    body: JSON.stringify(payload),
    signal: AbortSignal.timeout(15000)
  })
}

const submit = async () => {
  if (status.value === 'sending') return
  submitError.value = ''

  const order: Field[] = ['name', 'email', 'phone', 'country', 'notes', 'consent']
  for (const k of order) touched[k] = true

  const firstBad = order.find(k => validateField(k))
  if (firstBad) {
    document.getElementById(`signup-${firstBad}`)?.focus()
    return
  }

  if (honeypot.value.trim()) {
    submitted.value = {
      name: form.name.trim(),
      email: form.email.trim(),
      account: activeAccount.value.name,
      platform: form.platform
    }
    status.value = 'sent'
    await nextTick()
    doneHeading.value?.focus()
    return
  }

  if (!endpoint.value || !formKey.value) {
    status.value = 'error'
    submitError.value = `Account registration is temporarily unavailable. Email ${EMAIL} for direct onboarding.`
    return
  }

  status.value = 'sending'
  const applicantName = form.name.trim()
  const applicantEmail = form.email.trim()
  const payload: Record<string, string> = {
    _form_name: FORM_NAME,
    name: applicantName,
    email: applicantEmail,
    phone: form.phone.trim(),
    country: form.country.trim(),
    account_type: activeAccount.value.name,
    platform: form.platform,
    subject: mailSubject.value
  }
  if (form.notes.trim()) payload.notes = form.notes.trim()

  try {
    const res = await postPayload(endpoint.value, formKey.value, payload)
    const data = await res.json().catch(() => null) as { ok?: boolean; error?: string; message?: string } | null
    if (!res.ok || data?.ok === false) {
      throw new Error(data?.error || data?.message || `HTTP ${res.status}`)
    }
    submitted.value = {
      name: applicantName,
      email: applicantEmail,
      account: activeAccount.value.name,
      platform: form.platform
    }
    status.value = 'sent'
    await nextTick()
    doneHeading.value?.focus()
  } catch (err) {
    status.value = 'error'
    const isTimeout = err instanceof DOMException && err.name === 'TimeoutError'
    submitError.value = isTimeout
      ? `The request timed out. Try again, or email ${EMAIL} directly.`
      : `We could not submit your application right now. Try again, or email ${EMAIL} directly.`
  }
}

const resetForm = () => {
  form.name = ''
  form.email = ''
  form.phone = ''
  form.country = ''
  form.notes = ''
  form.consent = false
  honeypot.value = ''
  for (const k of Object.keys(touched) as Field[]) {
    touched[k] = false
    dirty[k] = false
  }
  submitted.value = null
  submitError.value = ''
  liveAnnouncement.value = ''
  status.value = 'idle'
}
</script>

<template>
  <div class="surface-lux rounded-2xl p-6 sm:p-8">
    <p class="sr-only" aria-live="polite">{{ liveAnnouncement }}</p>

    <div v-if="status === 'sent' && submitted" role="status" class="flex flex-col items-start py-4">
      <span class="grid size-12 place-items-center rounded-2xl border border-[color-mix(in_oklab,var(--color-up)_40%,transparent)] bg-[color-mix(in_oklab,var(--color-up)_12%,transparent)] text-up">
        <PhCheckCircle :size="26" weight="duotone" aria-hidden="true" />
      </span>
      <h2 id="signup-done-title" ref="doneHeading" tabindex="-1" class="h-section mt-5 scroll-mt-32 text-2xl outline-none sm:text-3xl">
        Application received
      </h2>
      <p class="mt-3 max-w-[54ch] text-base leading-relaxed text-muted">
        Thank you, <strong class="font-medium text-fg">{{ submitted.name }}</strong>. Our onboarding desk received your
        <strong class="font-medium text-fg">{{ submitted.account }}</strong> application for
        <strong class="font-medium text-fg">{{ submitted.platform }}</strong> and will follow up at
        <span class="font-mono text-fg">{{ submitted.email }}</span>.
      </p>

      <dl class="mt-6 grid w-full gap-3 rounded-xl border border-line bg-canvas/70 p-4 text-sm sm:grid-cols-3">
        <div>
          <dt class="text-xs text-muted">Account tier</dt>
          <dd class="mt-1 font-medium text-fg">{{ submitted.account }}</dd>
        </div>
        <div>
          <dt class="text-xs text-muted">Platform</dt>
          <dd class="mt-1 font-medium text-fg">{{ submitted.platform }}</dd>
        </div>
        <div>
          <dt class="text-xs text-muted">Next step</dt>
          <dd class="mt-1 font-medium text-fg">Desk review &amp; KYC link</dd>
        </div>
      </dl>

      <div class="mt-7 flex flex-wrap gap-3">
        <NuxtLink to="/meta-trader-5/" class="btn btn-primary h-12 px-6 text-sm">
          Explore platforms
          <span class="btn-icon" aria-hidden="true"><PhArrowRight :size="16" weight="bold" /><PhArrowRight :size="16" weight="bold" /></span>
        </NuxtLink>
        <button type="button" class="btn btn-ghost h-12 px-6 text-sm" @click="resetForm">
          Submit another application
        </button>
      </div>
    </div>

    <form
      v-else
      novalidate
      aria-labelledby="signup-form-title"
      class="grid gap-7"
      @submit.prevent="submit"
    >
      <div class="flex flex-wrap items-baseline justify-between gap-2 border-b border-line pb-5">
        <div>
          <h2 id="signup-form-title" class="text-xl font-semibold tracking-tight sm:text-2xl">Account details</h2>
          <p class="mt-1 text-sm text-muted">Fields marked <span class="text-accent-soft" aria-hidden="true">*</span><span class="sr-only">with an asterisk</span> are required.</p>
        </div>
        <a :href="LOGIN" class="text-sm text-muted underline decoration-line-strong underline-offset-4 transition-colors hover:text-fg hover:decoration-accent-soft">
          Already registered? Log in
        </a>
      </div>

      <fieldset>
        <legend class="mb-3 text-sm font-medium text-fg">Select account tier</legend>
        <div class="grid gap-2.5 sm:grid-cols-2">
          <label
            v-for="a in ACCOUNT_OPTIONS"
            :key="a.id"
            class="opt-card group relative flex cursor-pointer items-start gap-3 rounded-xl border p-3.5 transition-colors"
            :class="[
              form.account === a.id
                ? 'border-[color-mix(in_oklab,var(--color-accent)_72%,transparent)] bg-[color-mix(in_oklab,var(--color-accent)_10%,var(--color-canvas))]'
                : 'border-line bg-canvas/70 hover:border-line-strong',
              a.id === 'demo' ? 'sm:col-span-2' : ''
            ]"
          >
            <input
              v-model="form.account"
              type="radio"
              name="account_type"
              :value="a.id"
              class="sr-only"
            />
            <span
              class="grid size-9 shrink-0 place-items-center rounded-lg border transition-colors"
              :class="form.account === a.id
                ? 'border-[color-mix(in_oklab,var(--color-accent)_55%,transparent)] bg-[color-mix(in_oklab,var(--color-accent)_18%,var(--color-canvas))] text-accent-soft'
                : 'border-line bg-surface text-muted'"
              aria-hidden="true"
            >
              <component :is="a.icon" :size="18" weight="duotone" />
            </span>
            <span class="min-w-0 flex-1">
              <span class="block text-sm font-semibold text-fg">{{ a.name }}</span>
              <span class="mt-0.5 block font-mono text-xs tabular-nums text-muted">{{ a.meta }}</span>
            </span>
            <span
              class="mt-0.5 grid size-5 shrink-0 place-items-center rounded-full border transition-colors"
              :class="form.account === a.id
                ? 'border-accent bg-accent text-on-accent'
                : 'border-line-strong bg-surface'"
              aria-hidden="true"
            >
              <PhCheck v-if="form.account === a.id" :size="12" weight="bold" />
            </span>
          </label>
        </div>
      </fieldset>

      <fieldset>
        <legend class="mb-3 text-sm font-medium text-fg">Preferred trading platform</legend>
        <div class="grid grid-cols-1 gap-2.5 sm:grid-cols-2">
          <label
            v-for="p in PLATFORMS"
            :key="p.id"
            class="opt-card relative flex cursor-pointer items-center gap-3 rounded-xl border px-4 py-3 transition-colors"
            :class="form.platform === p.id
              ? 'border-[color-mix(in_oklab,var(--color-accent)_72%,transparent)] bg-[color-mix(in_oklab,var(--color-accent)_10%,var(--color-canvas))]'
              : 'border-line bg-canvas/70 hover:border-line-strong'"
          >
            <input
              v-model="form.platform"
              type="radio"
              name="platform"
              :value="p.id"
              class="sr-only"
            />
            <component :is="p.icon" :size="24" class="shrink-0" aria-hidden="true" />
            <span class="min-w-0 flex-1">
              <span class="block text-sm font-semibold text-fg">{{ p.label }}</span>
              <span class="block text-xs text-muted">{{ p.desc }}</span>
            </span>
            <span
              class="grid size-5 shrink-0 place-items-center rounded-full border transition-colors"
              :class="form.platform === p.id
                ? 'border-accent bg-accent text-on-accent'
                : 'border-line-strong bg-surface'"
              aria-hidden="true"
            >
              <PhCheck v-if="form.platform === p.id" :size="12" weight="bold" />
            </span>
          </label>
        </div>
      </fieldset>

      <div class="grid gap-5 sm:grid-cols-2">
        <div class="flex flex-col gap-1.5">
          <label for="signup-name" class="text-sm font-medium text-fg">
            Full name <span class="text-accent-soft" aria-hidden="true">*</span>
          </label>
          <span id="signup-name-hint" class="text-xs text-muted">As shown on your government ID</span>
          <input
            id="signup-name"
            v-model="form.name"
            name="name"
            type="text"
            autocomplete="name"
            enterkeyhint="next"
            maxlength="100"
            required
            :aria-invalid="errors.name ? 'true' : 'false'"
            :aria-describedby="describedBy('name', 'signup-name-hint')"
            class="fld"
            @blur="onBlur('name', 'Full name')"
            @input="onInput('name')"
          />
          <p v-if="errors.name" id="signup-name-err" class="flex items-start gap-1.5 text-sm text-down">
            <PhWarningCircle :size="16" weight="bold" class="mt-0.5 shrink-0" aria-hidden="true" />
            <span><span class="sr-only">Error: </span>{{ errors.name }}</span>
          </p>
        </div>

        <div class="flex flex-col gap-1.5">
          <label for="signup-email" class="text-sm font-medium text-fg">
            Email address <span class="text-accent-soft" aria-hidden="true">*</span>
          </label>
          <span id="signup-email-hint" class="text-xs text-muted">Format: you@example.com</span>
          <input
            id="signup-email"
            v-model="form.email"
            name="email"
            type="email"
            inputmode="email"
            autocomplete="email"
            autocapitalize="none"
            autocorrect="off"
            spellcheck="false"
            enterkeyhint="next"
            maxlength="254"
            required
            :aria-invalid="errors.email ? 'true' : 'false'"
            :aria-describedby="describedBy('email', 'signup-email-hint')"
            class="fld"
            @blur="onBlur('email', 'Email address')"
            @input="onInput('email')"
          />
          <p v-if="errors.email" id="signup-email-err" class="flex items-start gap-1.5 text-sm text-down">
            <PhWarningCircle :size="16" weight="bold" class="mt-0.5 shrink-0" aria-hidden="true" />
            <span><span class="sr-only">Error: </span>{{ errors.email }}</span>
          </p>
        </div>

        <div class="flex flex-col gap-1.5">
          <label for="signup-phone" class="text-sm font-medium text-fg">
            Phone number <span class="text-accent-soft" aria-hidden="true">*</span>
          </label>
          <span id="signup-phone-hint" class="text-xs text-muted">Include country code, e.g. +44 7700 900077</span>
          <input
            id="signup-phone"
            v-model="form.phone"
            name="phone"
            type="tel"
            inputmode="tel"
            autocomplete="tel"
            enterkeyhint="next"
            maxlength="24"
            required
            :aria-invalid="errors.phone ? 'true' : 'false'"
            :aria-describedby="describedBy('phone', 'signup-phone-hint')"
            class="fld"
            @blur="onBlur('phone', 'Phone number')"
            @input="onInput('phone')"
          />
          <p v-if="errors.phone" id="signup-phone-err" class="flex items-start gap-1.5 text-sm text-down">
            <PhWarningCircle :size="16" weight="bold" class="mt-0.5 shrink-0" aria-hidden="true" />
            <span><span class="sr-only">Error: </span>{{ errors.phone }}</span>
          </p>
        </div>

        <div class="flex flex-col gap-1.5">
          <label for="signup-country" class="text-sm font-medium text-fg">
            Country of residence <span class="text-accent-soft" aria-hidden="true">*</span>
          </label>
          <span id="signup-country-hint" class="text-xs text-muted">Start typing to filter eligible countries</span>
          <input
            id="signup-country"
            v-model="form.country"
            name="country"
            type="text"
            list="signup-countries"
            autocomplete="country-name"
            enterkeyhint="next"
            maxlength="80"
            required
            :aria-invalid="errors.country ? 'true' : 'false'"
            :aria-describedby="describedBy('country', 'signup-country-hint')"
            class="fld"
            @blur="onBlur('country', 'Country of residence')"
            @input="onInput('country')"
          />
          <datalist id="signup-countries">
            <option v-for="c in COUNTRIES" :key="c" :value="c" />
          </datalist>
          <p v-if="errors.country" id="signup-country-err" class="flex items-start gap-1.5 text-sm text-down">
            <PhWarningCircle :size="16" weight="bold" class="mt-0.5 shrink-0" aria-hidden="true" />
            <span><span class="sr-only">Error: </span>{{ errors.country }}</span>
          </p>
        </div>

        <div class="flex flex-col gap-1.5 sm:col-span-2">
          <label for="signup-notes" class="text-sm font-medium text-fg">
            Referral code or note <span class="font-normal text-muted">(optional)</span>
          </label>
          <input
            id="signup-notes"
            v-model="form.notes"
            name="notes"
            type="text"
            enterkeyhint="done"
            maxlength="160"
            :aria-invalid="errors.notes ? 'true' : 'false'"
            :aria-describedby="describedBy('notes')"
            class="fld"
            @blur="onBlur('notes', 'Referral code or note')"
            @input="onInput('notes')"
          />
          <p v-if="errors.notes" id="signup-notes-err" class="flex items-start gap-1.5 text-sm text-down">
            <PhWarningCircle :size="16" weight="bold" class="mt-0.5 shrink-0" aria-hidden="true" />
            <span><span class="sr-only">Error: </span>{{ errors.notes }}</span>
          </p>
        </div>
      </div>

      <div class="sr-only" aria-hidden="true">
        <label for="signup-company-url">Company website</label>
        <input id="signup-company-url" v-model="honeypot" name="_hp" type="text" tabindex="-1" autocomplete="off" />
      </div>

      <div class="flex flex-col gap-2">
        <div class="flex items-start gap-3">
          <input
            id="signup-consent"
            v-model="form.consent"
            type="checkbox"
            required
            :aria-invalid="errors.consent ? 'true' : 'false'"
            :aria-describedby="describedBy('consent')"
            class="chk mt-0.5 shrink-0"
            @change="onBlur('consent', 'Eligibility confirmation')"
          />
          <label for="signup-consent" class="cursor-pointer text-sm leading-relaxed text-muted">
            I confirm that I am at least 18 years old, not a citizen or resident of a restricted jurisdiction, and have read the
            <a :href="PRIVACY_HREF" target="_blank" rel="noopener" class="text-fg underline decoration-line-strong underline-offset-4 hover:decoration-accent-soft">Privacy Policy</a>
            and
            <a :href="RISK_HREF" target="_blank" rel="noopener" class="text-fg underline decoration-line-strong underline-offset-4 hover:decoration-accent-soft">Risk Disclosure</a>.
            <span class="text-accent-soft" aria-hidden="true">*</span>
          </label>
        </div>
        <p v-if="errors.consent" id="signup-consent-err" class="flex items-start gap-1.5 text-sm text-down">
          <PhWarningCircle :size="16" weight="bold" class="mt-0.5 shrink-0" aria-hidden="true" />
          <span><span class="sr-only">Error: </span>{{ errors.consent }}</span>
        </p>
      </div>

      <div v-if="status === 'error' && submitError" role="alert" class="flex flex-col gap-2 rounded-xl border border-[color-mix(in_oklab,var(--color-down)_45%,transparent)] bg-[color-mix(in_oklab,var(--color-down)_10%,var(--color-canvas))] p-4 text-sm text-fg">
        <p class="flex items-start gap-2">
          <PhWarningCircle :size="18" weight="bold" class="mt-0.5 shrink-0 text-down" aria-hidden="true" />
          <span>{{ submitError }}</span>
        </p>
        <a :href="`mailto:${EMAIL}?subject=${encodeURIComponent(mailSubject)}`" class="inline-flex items-center gap-1.5 self-start font-mono text-xs text-accent-soft underline underline-offset-4">
          <PhEnvelopeSimple :size="14" aria-hidden="true" />{{ EMAIL }}
        </a>
      </div>

      <div class="flex flex-col gap-3 border-t border-line pt-5 sm:flex-row sm:items-center sm:justify-between">
        <p class="text-xs leading-relaxed text-muted">
          Onboarding desk responds 24/5. No payment details required to register.
        </p>
        <button
          type="submit"
          class="btn btn-primary h-13 w-full shrink-0 px-8 text-base disabled:cursor-not-allowed disabled:opacity-65 sm:w-auto"
          :disabled="status === 'sending'"
        >
          <PhCircleNotch v-if="status === 'sending'" :size="18" weight="bold" class="animate-spin" aria-hidden="true" />
          <span>{{ status === 'sending' ? 'Submitting...' : form.account === 'demo' ? 'Open demo account' : 'Open trading account' }}</span>
          <span v-if="status !== 'sending'" class="btn-icon" aria-hidden="true">
            <PhArrowRight :size="18" weight="bold" /><PhArrowRight :size="18" weight="bold" />
          </span>
        </button>
      </div>
    </form>
  </div>
</template>

<style scoped>
.opt-card:has(input:focus-visible) {
  outline: 2px solid var(--color-accent-soft);
  outline-offset: 2px;
}

.fld {
  width: 100%;
  min-height: 3rem;
  padding-inline: 0.95rem;
  border-radius: 0.75rem;
  border: 1px solid var(--color-line-strong);
  background: var(--color-canvas);
  color: var(--color-fg);
  font: inherit;
  font-size: max(1rem, 1em);
  transition: border-color 180ms ease, background-color 180ms ease, box-shadow 180ms ease;
}
.fld:hover {
  border-color: oklch(1 0 0 / 0.28);
}
.fld:focus-visible {
  outline: 2px solid var(--color-accent-soft);
  outline-offset: 2px;
  border-color: var(--color-accent);
}
.fld[required]:user-valid {
  border-color: color-mix(in oklab, var(--color-up) 50%, var(--color-line-strong));
}
.fld[aria-invalid="true"],
.fld:user-invalid {
  border-color: var(--color-down);
  background: color-mix(in oklab, var(--color-down) 7%, var(--color-canvas));
}

.chk {
  width: 1.25rem;
  height: 1.25rem;
  accent-color: var(--color-accent);
  cursor: pointer;
}
.chk:focus-visible {
  outline: 2px solid var(--color-accent-soft);
  outline-offset: 3px;
}

@media (pointer: coarse) {
  .fld {
    min-height: 3.25rem;
  }
}

@media (prefers-reduced-motion: reduce) {
  .fld {
    transition: none;
  }
}
</style>
