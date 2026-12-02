<script setup lang="ts">
import {
  PhArrowRight,
  PhCheck,
  PhCheckCircle,
  PhCircleNotch,
  PhEnvelopeSimple,
  PhWarningCircle
} from '@phosphor-icons/vue'

type TopicId = 'verification' | 'payments' | 'conditions' | 'platform' | 'general'
type Field = 'name' | 'email' | 'phone' | 'message'
type Status = 'idle' | 'sending' | 'sent' | 'error'

const NAME_RE = /^[\p{L}][\p{L}\s'’.-]*$/u
const EMAIL_RE = /^[a-zA-Z0-9.!#$%&'*+/=?^_`{|}~-]+@[a-zA-Z0-9](?:[a-zA-Z0-9-]{0,61}[a-zA-Z0-9])?(?:\.[a-zA-Z0-9](?:[a-zA-Z0-9-]{0,61}[a-zA-Z0-9])?)*\.[a-zA-Z]{2,24}$/
const PHONE_RE = /^\+?[\d\s().-]{7,24}$/
const CONTROL_RE = /[\p{C}]/u
const MSG_CONTROL_RE = /[\u0000-\u0008\u000B\u000C\u000E-\u001F\u007F]/
const REPEAT_RE = /(.)\1{4,}/u
const MAX_MESSAGE = 2000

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

const TOPICS: { id: TopicId; label: string }[] = [
  { id: 'verification', label: 'Verification help' },
  { id: 'payments', label: 'Payments' },
  { id: 'conditions', label: 'Trading conditions' },
  { id: 'platform', label: 'Platform access' },
  { id: 'general', label: 'General enquiry' }
]
const TOPIC_IDS = new Set<string>(TOPICS.map(t => t.id))

const FORM_NAME = 'contact'
const route = useRoute()
const runtimeConfig = useRuntimeConfig()
const endpoint = computed(() => String(runtimeConfig.public.leadsEndpoint || '').trim())
const formKey = computed(() => String(runtimeConfig.public.leadsFormKey || '').trim())

const form = reactive({
  topic: 'general' as TopicId,
  name: '',
  email: '',
  phone: '',
  message: ''
})

const honeypot = ref('')
const dirty = reactive<Record<Field, boolean>>({
  name: false,
  email: false,
  phone: false,
  message: false
})
const touched = reactive<Record<Field, boolean>>({
  name: false,
  email: false,
  phone: false,
  message: false
})
const status = ref<Status>('idle')
const submitError = ref('')
const liveAnnouncement = ref('')
const submitted = ref<{ name: string; email: string; topic: string } | null>(null)
const doneHeading = useTemplateRef<HTMLHeadingElement>('doneHeading')

let announceTimer: ReturnType<typeof setTimeout> | undefined

const activeTopic = computed(() => TOPICS.find(t => t.id === form.topic) ?? TOPICS[4]!)
const mailSubject = computed(() => `Contact desk: ${activeTopic.value.label}`)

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
    if (!v) return ''
    if (!isValidPhone(v)) return 'Enter a valid phone number including country code.'
    return ''
  }
  if (k === 'message') {
    const v = form.message.trim()
    if (v.length < 10) return 'Tell us a little more (at least 10 characters).'
    if (v.length > MAX_MESSAGE) return `Use ${MAX_MESSAGE} characters or fewer.`
    if (MSG_CONTROL_RE.test(v) || (v.match(/\p{L}/gu)?.length ?? 0) < 3) {
      return 'Enter a clear message with valid text.'
    }
    return ''
  }
  return ''
}

const errors = computed<Record<Field, string>>(() => ({
  name: touched.name ? validateField('name') : '',
  email: touched.email ? validateField('email') : '',
  phone: touched.phone ? validateField('phone') : '',
  message: touched.message ? validateField('message') : ''
}))

const describedBy = (k: Field, hintId?: string) => {
  const ids = [hintId ?? '', errors.value[k] ? `contact-${k}-err` : ''].filter(Boolean)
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
  const val = form[k].trim()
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
  const qTopic = typeof route.query.topic === 'string' ? route.query.topic.trim().toLowerCase() : ''
  if (qTopic && TOPIC_IDS.has(qTopic)) form.topic = qTopic as TopicId
}

onMounted(syncQuery)
watch(() => route.query.topic, syncQuery)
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

  const order: Field[] = ['name', 'email', 'phone', 'message']
  for (const k of order) touched[k] = true

  const firstBad = order.find(k => validateField(k))
  if (firstBad) {
    document.getElementById(`contact-${firstBad}`)?.focus()
    return
  }

  const senderName = form.name.trim()
  const senderEmail = form.email.trim()

  if (honeypot.value.trim()) {
    submitted.value = { name: senderName, email: senderEmail, topic: activeTopic.value.label }
    status.value = 'sent'
    await nextTick()
    doneHeading.value?.focus()
    return
  }

  if (!endpoint.value || !formKey.value) {
    status.value = 'error'
    submitError.value = `The contact form is temporarily unavailable. Email ${EMAIL} directly.`
    return
  }

  status.value = 'sending'
  const payload: Record<string, string> = {
    _form_name: FORM_NAME,
    name: senderName,
    email: senderEmail,
    topic: activeTopic.value.label,
    subject: mailSubject.value,
    message: form.message.trim()
  }
  if (form.phone.trim()) payload.phone = form.phone.trim()

  try {
    const res = await postPayload(endpoint.value, formKey.value, payload)
    const data = await res.json().catch(() => null) as { ok?: boolean; error?: string; message?: string } | null
    if (!res.ok || data?.ok === false) {
      throw new Error(data?.error || data?.message || `HTTP ${res.status}`)
    }
    submitted.value = { name: senderName, email: senderEmail, topic: activeTopic.value.label }
    status.value = 'sent'
    await nextTick()
    doneHeading.value?.focus()
  } catch (err) {
    status.value = 'error'
    const isTimeout = err instanceof DOMException && err.name === 'TimeoutError'
    submitError.value = isTimeout
      ? `The request timed out. Try again, or email ${EMAIL} directly.`
      : `We could not send your message right now. Try again, or email ${EMAIL} directly.`
  }
}

const resetForm = () => {
  form.name = ''
  form.email = ''
  form.phone = ''
  form.message = ''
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
      <h3 id="contact-done-title" ref="doneHeading" tabindex="-1" class="h-section mt-5 scroll-mt-32 text-2xl outline-none sm:text-3xl">
        Message sent
      </h3>
      <p class="mt-3 max-w-[54ch] text-base leading-relaxed text-muted">
        Thank you, <strong class="font-medium text-fg">{{ submitted.name }}</strong>. Our desk received your
        <strong class="font-medium text-fg">{{ submitted.topic }}</strong> enquiry and will reply to
        <span class="font-mono text-fg">{{ submitted.email }}</span>.
      </p>
      <div class="mt-6 flex flex-wrap gap-3">
        <button type="button" class="btn btn-ghost h-11 px-6 text-sm" @click="resetForm">
          Send another message
        </button>
        <NuxtLink :to="SIGNUP" class="btn btn-primary h-11 px-6 text-sm">
          Open account
          <span class="btn-icon" aria-hidden="true"><PhArrowRight :size="16" weight="bold" /><PhArrowRight :size="16" weight="bold" /></span>
        </NuxtLink>
      </div>
    </div>

    <form
      v-else
      novalidate
      aria-labelledby="contact-form-heading"
      class="grid gap-6"
      @submit.prevent="submit"
    >
      <div class="border-b border-line pb-4">
        <h3 id="contact-form-heading" class="text-xl font-semibold tracking-tight sm:text-2xl">Write to the support desk</h3>
        <p class="mt-1 text-sm text-muted">Fields marked <span class="text-accent-soft" aria-hidden="true">*</span><span class="sr-only">with an asterisk</span> are required.</p>
      </div>

      <fieldset>
        <legend class="mb-2.5 text-sm font-medium text-fg">Topic</legend>
        <div class="flex flex-wrap gap-2">
          <label
            v-for="t in TOPICS"
            :key="t.id"
            class="opt-pill inline-flex min-h-10 cursor-pointer items-center gap-2 rounded-full border px-4 text-sm font-medium transition-colors"
            :class="form.topic === t.id
              ? 'border-[color-mix(in_oklab,var(--color-accent)_72%,transparent)] bg-[color-mix(in_oklab,var(--color-accent)_14%,var(--color-canvas))] text-fg'
              : 'border-line bg-canvas/70 text-muted hover:border-line-strong hover:text-fg'"
          >
            <input
              v-model="form.topic"
              type="radio"
              name="topic"
              :value="t.id"
              class="sr-only"
            />
            <span
              class="grid size-4 shrink-0 place-items-center rounded-full border transition-colors"
              :class="form.topic === t.id
                ? 'border-accent bg-accent text-on-accent'
                : 'border-line-strong bg-surface'"
              aria-hidden="true"
            >
              <PhCheck v-if="form.topic === t.id" :size="10" weight="bold" />
            </span>
            <span>{{ t.label }}</span>
          </label>
        </div>
      </fieldset>

      <div class="grid gap-5 sm:grid-cols-2">
        <div class="flex flex-col gap-1.5">
          <label for="contact-name" class="text-sm font-medium text-fg">
            Full name <span class="text-accent-soft" aria-hidden="true">*</span>
          </label>
          <span id="contact-name-hint" class="text-xs text-muted">How our desk should address you</span>
          <input
            id="contact-name"
            v-model="form.name"
            name="name"
            type="text"
            autocomplete="name"
            enterkeyhint="next"
            maxlength="100"
            required
            :aria-invalid="errors.name ? 'true' : 'false'"
            :aria-describedby="describedBy('name', 'contact-name-hint')"
            class="fld"
            @blur="onBlur('name', 'Full name')"
            @input="onInput('name')"
          />
          <p v-if="errors.name" id="contact-name-err" class="flex items-start gap-1.5 text-sm text-down">
            <PhWarningCircle :size="16" weight="bold" class="mt-0.5 shrink-0" aria-hidden="true" />
            <span><span class="sr-only">Error: </span>{{ errors.name }}</span>
          </p>
        </div>

        <div class="flex flex-col gap-1.5">
          <label for="contact-email" class="text-sm font-medium text-fg">
            Email address <span class="text-accent-soft" aria-hidden="true">*</span>
          </label>
          <span id="contact-email-hint" class="text-xs text-muted">Format: you@example.com</span>
          <input
            id="contact-email"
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
            :aria-describedby="describedBy('email', 'contact-email-hint')"
            class="fld"
            @blur="onBlur('email', 'Email address')"
            @input="onInput('email')"
          />
          <p v-if="errors.email" id="contact-email-err" class="flex items-start gap-1.5 text-sm text-down">
            <PhWarningCircle :size="16" weight="bold" class="mt-0.5 shrink-0" aria-hidden="true" />
            <span><span class="sr-only">Error: </span>{{ errors.email }}</span>
          </p>
        </div>

        <div class="flex flex-col gap-1.5 sm:col-span-2">
          <label for="contact-phone" class="text-sm font-medium text-fg">
            Phone number <span class="font-normal text-muted">(optional)</span>
          </label>
          <span id="contact-phone-hint" class="text-xs text-muted">Include country code if you prefer a callback</span>
          <input
            id="contact-phone"
            v-model="form.phone"
            name="phone"
            type="tel"
            inputmode="tel"
            autocomplete="tel"
            enterkeyhint="next"
            maxlength="24"
            :aria-invalid="errors.phone ? 'true' : 'false'"
            :aria-describedby="describedBy('phone', 'contact-phone-hint')"
            class="fld"
            @blur="onBlur('phone', 'Phone number')"
            @input="onInput('phone')"
          />
          <p v-if="errors.phone" id="contact-phone-err" class="flex items-start gap-1.5 text-sm text-down">
            <PhWarningCircle :size="16" weight="bold" class="mt-0.5 shrink-0" aria-hidden="true" />
            <span><span class="sr-only">Error: </span>{{ errors.phone }}</span>
          </p>
        </div>

        <div class="flex flex-col gap-1.5 sm:col-span-2">
          <div class="flex items-baseline justify-between gap-2">
            <label for="contact-message" class="text-sm font-medium text-fg">
              Message <span class="text-accent-soft" aria-hidden="true">*</span>
            </label>
            <span class="font-mono text-xs tabular-nums text-muted" aria-hidden="true">
              {{ form.message.length }}/{{ MAX_MESSAGE }}
            </span>
          </div>
          <span id="contact-message-hint" class="text-xs text-muted">Include account ID or symbol details if relevant (10 characters minimum)</span>
          <textarea
            id="contact-message"
            v-model="form.message"
            name="message"
            rows="5"
            :maxlength="MAX_MESSAGE"
            required
            :aria-invalid="errors.message ? 'true' : 'false'"
            :aria-describedby="describedBy('message', 'contact-message-hint')"
            class="fld min-h-34 resize-y py-3 [field-sizing:content]"
            @blur="onBlur('message', 'Message')"
            @input="onInput('message')"
          />
          <p v-if="errors.message" id="contact-message-err" class="flex items-start gap-1.5 text-sm text-down">
            <PhWarningCircle :size="16" weight="bold" class="mt-0.5 shrink-0" aria-hidden="true" />
            <span><span class="sr-only">Error: </span>{{ errors.message }}</span>
          </p>
        </div>
      </div>

      <div class="sr-only" aria-hidden="true">
        <label for="contact-company-url">Company website</label>
        <input id="contact-company-url" v-model="honeypot" name="_hp" type="text" tabindex="-1" autocomplete="off" />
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
          Same-day replies from the desk, 24 hours a day, five days a week.
        </p>
        <button
          type="submit"
          class="btn btn-primary h-13 w-full shrink-0 px-8 text-base disabled:cursor-not-allowed disabled:opacity-65 sm:w-auto"
          :disabled="status === 'sending'"
        >
          <PhCircleNotch v-if="status === 'sending'" :size="18" weight="bold" class="animate-spin" aria-hidden="true" />
          <span>{{ status === 'sending' ? 'Sending...' : 'Send message' }}</span>
          <span v-if="status !== 'sending'" class="btn-icon" aria-hidden="true">
            <PhArrowRight :size="18" weight="bold" /><PhArrowRight :size="18" weight="bold" />
          </span>
        </button>
      </div>
    </form>
  </div>
</template>

<style scoped>
.opt-pill:has(input:focus-visible) {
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
  transition: border-color 180ms ease, background-color 180ms ease;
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
