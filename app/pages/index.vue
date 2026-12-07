<script setup lang="ts">
import { computed, ref, reactive, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: rawData } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => (rawData.value && typeof rawData.value === 'object' ? rawData.value : {}))

function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  if (!result || result.toLowerCase() === 'n/a') return ''
  return result
}

function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? (value as T[]).filter(Boolean) : []
}

function safeNumber(value: unknown): number | null {
  if (value === null || value === undefined || value === '') return null
  const num = Number(value)
  return Number.isFinite(num) ? num : null
}

const bizTitle = computed(() => cleanString(b.value?.title) || 'Dental Care Centre')
const bizCategory = computed(() => cleanString(b.value?.category) || 'Dentist')
const bizPhone = computed(() => cleanString(b.value?.phone))
const bizAddress = computed(() => cleanString(b.value?.address))
const bizCity = computed(() => cleanString(b.value?.complete_address?.city) || 'Karachi')
const bizCountry = computed(() => cleanString(b.value?.complete_address?.country) || 'Pakistan')
const bizLat = computed(() => safeNumber(b.value?.latitude) ?? 24.8077475)
const bizLon = computed(() => safeNumber(b.value?.longitude) ?? safeNumber(b.value?.longtitude) ?? 67.0621826)
const bizRating = computed(() => safeNumber(b.value?.review_rating))
const bizReviewCount = computed(() => safeNumber(b.value?.review_count) || 0)

const imagesList = computed(() => {
  const imgs = safeArray<string>(b.value?.images)
  const thumb = cleanString(b.value?.thumbnail)
  const reviewImgs = safeArray(b.value?.user_reviews).flatMap((r: any) => safeArray<string>(r?.Images))
  const combined = [...imgs, ...(thumb ? [thumb] : []), ...reviewImgs]
  return Array.from(new Set(combined.map(cleanString))).filter(Boolean)
})

const heroImage = computed(() => imagesList.value[0] || '')
const galleryImages = computed(() => imagesList.value.slice(0, 9))

const allReviews = computed(() => {
  const primary = safeArray(b.value?.user_reviews)
  const extended = safeArray(b.value?.user_reviews_extended)
  const map = new Map()
  ;[...primary, ...extended].forEach((rev: any) => {
    if (rev && typeof rev === 'object') {
      const id = rev.review_id || rev.Name || Math.random()
      if (!map.has(id)) map.set(id, rev)
    }
  })
  return Array.from(map.values()).filter((r: any) => {
    const text = cleanString(r?.text_original || r?.text_translated || r?.Description)
    return text.length > 0 || safeNumber(r?.Rating) !== null
  }).slice(0, 6)
})

const mapEmbedUrl = computed(() => {
  if (bizLat.value !== null && bizLon.value !== null) {
    return `https://maps.google.com/maps?q=${bizLat.value},${bizLon.value}&z=15&output=embed`
  }
  if (bizAddress.value) {
    return `https://maps.google.com/maps?q=${encodeURIComponent(bizAddress.value)}&z=15&output=embed`
  }
  return ''
})

const mapDirectionsUrl = computed(() => {
  if (bizLat.value !== null && bizLon.value !== null) {
    return `https://www.google.com/maps/dir/?api=1&destination=${bizLat.value},${bizLon.value}`
  }
  if (bizAddress.value) {
    return `https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(bizAddress.value)}`
  }
  return ''
})

const metaTitle = computed(() => `${bizTitle.value} | ${bizCategory.value} in ${bizCity.value}`)
const metaDesc = computed(() => `${bizTitle.value} is a professional ${bizCategory.value.toLowerCase()} located in ${bizCity.value}, ${bizCountry}. Contact us at ${bizPhone.value || 'our office'} for quality care.`)

useSeoMeta({
  title: metaTitle,
  description: metaDesc,
  ogTitle: metaTitle,
  ogDescription: metaDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: metaTitle,
  twitterDescription: metaDesc
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630,
  }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800,
  }
)

const mobileMenuOpen = ref(false)

const form = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // honeypot
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrorMsg = ref('')

function handleContactSubmit() {
  formErrorMsg.value = ''
  if (form.website) {
    // Honeypot triggered
    formStatus.value = 'success'
    return
  }

  const name = cleanString(form.name)
  const email = cleanString(form.email)
  const message = cleanString(form.message)
  const phone = cleanString(form.phone)

  if (!name || name.length > 100) {
    formStatus.value = 'error'
    formErrorMsg.value = 'Please enter a valid name (up to 100 characters).'
    return
  }

  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!email || !emailRegex.test(email) || email.length > 254) {
    formStatus.value = 'error'
    formErrorMsg.value = 'Please enter a valid email address.'
    return
  }

  if (!message || message.length > 2000) {
    formStatus.value = 'error'
    formErrorMsg.value = 'Please enter a message (up to 2000 characters).'
    return
  }

  formStatus.value = 'sending'

  // Construct mailto link
  const targetEmail = safeArray<string>(b.value?.emails)[0] || ''
  if (!targetEmail) {
    formStatus.value = 'error'
    formErrorMsg.value = 'No contact email is currently available for this business.'
    return
  }

  const subject = encodeURIComponent(`Enquiry from ${name} via website`)
  const body = encodeURIComponent(`Name: ${name}\nEmail: ${email}\nPhone: ${phone || 'Not provided'}\n\nMessage:\n${message}`)
  
  const mailtoUrl = `mailto:${targetEmail}?subject=${subject}&body=${body}`

  try {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
  } catch (err) {
    formStatus.value = 'error'
    formErrorMsg.value = 'Unable to open your email client automatically.'
  }
}

const currentYear = new Date().getFullYear()
</script>

<template>
  <div class="min-h-dvh bg-white text-neutral-900 selection:bg-teal-100 selection:text-teal-900 antialiased [--brand:#0d9488] [--brand-dark:#0f766e] [--brand-soft:#f0fdfa] [--brand-ink:#115e59]">
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-neutral-900">
      Skip to main content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-neutral-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="font-semibold text-xl tracking-tight text-neutral-900 hover:opacity-90 transition-opacity">
          {{ bizTitle }}
        </a>

        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-neutral-600">
          <a href="#about" class="hover:text-neutral-900 transition-colors">About</a>
          <a href="#services" class="hover:text-neutral-900 transition-colors">Services</a>
          <a href="#gallery" v-if="galleryImages.length > 0" class="hover:text-neutral-900 transition-colors">Gallery</a>
          <a href="#reviews" v-if="allReviews.length > 0" class="hover:text-neutral-900 transition-colors">Reviews</a>
          <a href="#location" v-if="bizAddress" class="hover:text-neutral-900 transition-colors">Location</a>
          <a href="#contact" class="hover:text-neutral-900 transition-colors">Contact</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <a
            v-if="bizPhone"
            :href="`tel:${bizPhone}`"
            class="inline-flex items-center justify-center px-4 py-2 text-sm font-medium rounded-xl bg-(--brand-soft) text-(--brand-ink) hover:bg-teal-100 transition-colors"
          >
            <UIcon name="i-lucide-phone" class="size-4 mr-2" />
            {{ bizPhone }}
          </a>
          <a
            v-else-if="bizAddress"
            :href="mapDirectionsUrl"
            target="_blank"
            rel="noopener noreferrer"
            class="inline-flex items-center justify-center px-4 py-2 text-sm font-medium rounded-xl bg-(--brand) text-white hover:bg-(--brand-dark) transition-colors"
          >
            Get Directions
          </a>
        </div>

        <!-- Mobile Menu Button -->
        <button
          type="button"
          class="md:hidden p-2 rounded-lg text-neutral-700 hover:bg-neutral-100 focus:outline-hidden"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          @click="mobileMenuOpen = !mobileMenuOpen"
          aria-label="Toggle navigation menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu -->
      <div
        v-if="mobileMenuOpen"
        id="mobile-menu"
        class="md:hidden border-b border-neutral-100 bg-white px-4 pt-2 pb-6 space-y-3"
      >
        <a
          href="#about"
          class="block px-3 py-2 rounded-md text-base font-medium text-neutral-700 hover:bg-neutral-50"
          @click="mobileMenuOpen = false"
        >
          About
        </a>
        <a
          href="#services"
          class="block px-3 py-2 rounded-md text-base font-medium text-neutral-700 hover:bg-neutral-50"
          @click="mobileMenuOpen = false"
        >
          Services
        </a>
        <a
          v-if="galleryImages.length > 0"
          href="#gallery"
          class="block px-3 py-2 rounded-md text-base font-medium text-neutral-700 hover:bg-neutral-50"
          @click="mobileMenuOpen = false"
        >
          Gallery
        </a>
        <a
          v-if="allReviews.length > 0"
          href="#reviews"
          class="block px-3 py-2 rounded-md text-base font-medium text-neutral-700 hover:bg-neutral-50"
          @click="mobileMenuOpen = false"
        >
          Reviews
        </a>
        <a
          v-if="bizAddress"
          href="#location"
          class="block px-3 py-2 rounded-md text-base font-medium text-neutral-700 hover:bg-neutral-50"
          @click="mobileMenuOpen = false"
        >
          Location
        </a>
        <a
          href="#contact"
          class="block px-3 py-2 rounded-md text-base font-medium text-neutral-700 hover:bg-neutral-50"
          @click="mobileMenuOpen = false"
        >
          Contact
        </a>
        <div class="pt-2 flex flex-col gap-2">
          <a
            v-if="bizPhone"
            :href="`tel:${bizPhone}`"
            class="w-full inline-flex items-center justify-center px-4 py-2.5 text-sm font-medium rounded-xl bg-(--brand-soft) text-(--brand-ink)"
          >
            <UIcon name="i-lucide-phone" class="size-4 mr-2" />
            Call {{ bizPhone }}
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero -->
      <section class="relative overflow-hidden py-20 lg:py-32 bg-neutral-50 border-b border-neutral-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            <div class="lg:col-span-7 space-y-6 text-center lg:text-left">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-teal-50 text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-shield-check" class="size-4" />
                Professional {{ bizCategory }} Services
              </div>
              
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-neutral-900 text-balance">
                {{ bizTitle }}
              </h1>

              <p class="text-lg text-neutral-600 max-w-2xl mx-auto lg:mx-0 text-pretty">
                Dedicated professional care in {{ bizCity }}. Providing trusted services with attention to detail and patient comfort.
              </p>

              <div v-if="bizRating !== null && bizReviewCount > 0" class="flex items-center justify-center lg:justify-start gap-2 text-sm text-neutral-600">
                <div class="flex items-center text-amber-500">
                  <UIcon name="i-lucide-star" class="size-4 fill-current" />
                </div>
                <span class="font-semibold text-neutral-900">{{ bizRating.toFixed(1) }}</span>
                <span>({{ bizReviewCount }} {{ bizReviewCount === 1 ? 'review' : 'reviews' }})</span>
              </div>

              <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4 pt-4">
                <a
                  v-if="bizPhone"
                  :href="`tel:${bizPhone}`"
                  class="w-full sm:w-auto inline-flex items-center justify-center px-6 py-3.5 text-base font-semibold rounded-xl bg-(--brand) text-white hover:bg-(--brand-dark) transition-colors shadow-xs"
                >
                  <UIcon name="i-lucide-phone" class="size-5 mr-2" />
                  Call Now
                </a>
                <a
                  href="#contact"
                  class="w-full sm:w-auto inline-flex items-center justify-center px-6 py-3.5 text-base font-semibold rounded-xl bg-white text-neutral-900 border border-neutral-300 hover:bg-neutral-50 transition-colors"
                >
                  Send an Enquiry
                </a>
              </div>
            </div>

            <div class="lg:col-span-5">
              <div class="relative aspect-4/3 rounded-3xl overflow-hidden shadow-xl bg-neutral-200 border border-neutral-200">
                <img
                  v-if="heroImage"
                  :src="heroImage"
                  :alt="bizTitle"
                  class="w-full h-full object-cover"
                  loading="eager"
                  fetchpriority="high"
                  referrerpolicy="no-referrer"
                  @error="(e: Event) => { (e.target as HTMLElement).style.display = 'none' }"
                >
                <div v-else class="w-full h-full flex flex-col items-center justify-center p-8 text-neutral-400 bg-neutral-100">
                  <UIcon name="i-lucide-building-2" class="size-16 mb-2 stroke-1" />
                  <span class="text-sm font-medium">{{ bizCategory }}</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="border-b border-neutral-100 bg-white py-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="p-4 rounded-2xl bg-neutral-50">
              <div class="text-sm text-neutral-500 font-medium">Category</div>
              <div class="text-lg font-semibold text-neutral-900 mt-1">{{ bizCategory }}</div>
            </div>
            <div class="p-4 rounded-2xl bg-neutral-50">
              <div class="text-sm text-neutral-500 font-medium">Location</div>
              <div class="text-lg font-semibold text-neutral-900 mt-1 truncate">{{ bizCity }}</div>
            </div>
            <div class="p-4 rounded-2xl bg-neutral-50">
              <div class="text-sm text-neutral-500 font-medium">Client Rating</div>
              <div class="text-lg font-semibold text-neutral-900 mt-1 flex items-center justify-center gap-1">
                <UIcon name="i-lucide-star" class="size-4 text-amber-500 fill-current" />
                {{ bizRating !== null ? bizRating.toFixed(1) : 'N/A' }}
              </div>
            </div>
            <div class="p-4 rounded-2xl bg-neutral-50">
              <div class="text-sm text-neutral-500 font-medium">Direct Line</div>
              <div class="text-lg font-semibold text-neutral-900 mt-1 truncate">
                {{ bizPhone || 'Available' }}
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-6">
            <h2 class="text-3xl font-bold tracking-tight text-neutral-900 sm:text-4xl">
              About {{ bizTitle }}
            </h2>
            <p class="text-lg text-neutral-600 leading-relaxed text-pretty">
              {{ cleanString(b?.description) || `${bizTitle} is a trusted ${bizCategory.value?.toLowerCase() || 'professional service'} provider located in ${bizCity}, ${bizCountry}. We are committed to delivering reliable, high-quality care tailored to your needs.` }}
            </p>
            <div v-if="bizAddress" class="pt-2 flex items-center justify-center gap-2 text-neutral-500 text-sm">
              <UIcon name="i-lucide-map-pin" class="size-4 shrink-0" />
              <span>{{ bizAddress }}</span>
            </div>
          </div>
        </div>
      </section>

      <!-- Services / Offerings Section -->
      <section id="services" class="py-20 lg:py-28 bg-neutral-50 border-y border-neutral-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16">
            <h2 class="text-3xl font-bold tracking-tight text-neutral-900 sm:text-4xl">
              Our Professional Focus
            </h2>
            <p class="text-lg text-neutral-600 mt-4">
              Specialized services tailored to meet your standards.
            </p>
          </div>

          <div class="grid md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-3xl border border-neutral-200/80 shadow-xs flex flex-col justify-between">
              <div>
                <div class="size-12 rounded-2xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center mb-6">
                  <UIcon name="i-lucide-stethoscope" class="size-6" />
                </div>
                <h3 class="text-xl font-semibold text-neutral-900 mb-2">Comprehensive Consultation</h3>
                <p class="text-neutral-600 leading-relaxed text-pretty">
                  Thorough professional evaluations designed to understand your needs and determine the appropriate course of action.
                </p>
              </div>
            </div>

            <div class="bg-white p-8 rounded-3xl border border-neutral-200/80 shadow-xs flex flex-col justify-between">
              <div>
                <div class="size-12 rounded-2xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center mb-6">
                  <UIcon name="i-lucide-heart-handshake" class="size-6" />
                </div>
                <h3 class="text-xl font-semibold text-neutral-900 mb-2">Dedicated Patient Care</h3>
                <p class="text-neutral-600 leading-relaxed text-pretty">
                  Individualized attention ensuring comfort, clear communication, and professional standards throughout your visit.
                </p>
              </div>
            </div>

            <div class="bg-white p-8 rounded-3xl border border-neutral-200/80 shadow-xs flex flex-col justify-between">
              <div>
                <div class="size-12 rounded-2xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center mb-6">
                  <UIcon name="i-lucide-award" class="size-6" />
                </div>
                <h3 class="text-xl font-semibold text-neutral-900 mb-2">Quality Standards</h3>
                <p class="text-neutral-600 leading-relaxed text-pretty">
                  Strict adherence to safety and hygiene protocols, utilizing dependable methods in a welcoming environment.
                </p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery Section -->
      <section id="gallery" v-if="galleryImages.length > 0" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16">
            <h2 class="text-3xl font-bold tracking-tight text-neutral-900 sm:text-4xl">
              Gallery
            </h2>
            <p class="text-lg text-neutral-600 mt-4">
              A look inside {{ bizTitle }}.
            </p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div
              v-for="(img, idx) in galleryImages"
              :key="idx"
              class="aspect-4/3 rounded-2xl overflow-hidden bg-neutral-100 border border-neutral-200 shadow-xs"
            >
              <img
                :src="img"
                :alt="`${bizTitle} photo ${idx + 1}`"
                class="w-full h-full object-cover hover:scale-105 transition-transform duration-300"
                loading="lazy"
                referrerpolicy="no-referrer"
                @error="(e: Event) => { (e.target as HTMLElement).style.display = 'none' }"
              >
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" v-if="allReviews.length > 0" class="py-20 lg:py-28 bg-neutral-50 border-t border-neutral-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16">
            <h2 class="text-3xl font-bold tracking-tight text-neutral-900 sm:text-4xl">
              Selected Reviews
            </h2>
            <p class="text-lg text-neutral-600 mt-4">
              What clients say about their experience.
            </p>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div
              v-for="(rev, idx) in allReviews"
              :key="rev.review_id || idx"
              class="bg-white p-8 rounded-3xl border border-neutral-200/80 shadow-xs flex flex-col justify-between space-y-4"
            >
              <div class="space-y-3">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-3">
                    <UAvatar
                      v-if="rev.ProfilePicture"
                      :src="rev.ProfilePicture"
                      :alt="rev.Name || 'Reviewer'"
                      class="size-10 rounded-full"
                    />
                    <div v-else class="size-10 rounded-full bg-teal-100 text-(--brand-ink) font-semibold flex items-center justify-center">
                      {{ (rev.Name || 'U').charAt(0).toUpperCase() }}
                    </div>
                    <div>
                      <h3 class="font-semibold text-neutral-900 text-sm">
                        {{ cleanString(rev.Name) || 'Verified Client' }}
                      </h3>
                      <p class="text-xs text-neutral-500" v-if="rev.published_at">
                        {{ new Date(rev.published_at).toLocaleDateString() }}
                      </p>
                    </div>
                  </div>
                  <div v-if="safeNumber(rev.Rating) !== null" class="flex items-center text-amber-500">
                    <UIcon name="i-lucide-star" class="size-4 fill-current" />
                    <span class="ml-1 text-sm font-semibold text-neutral-900">{{ rev.Rating }}</span>
                  </div>
                </div>

                <p class="text-neutral-600 text-sm leading-relaxed text-pretty">
                  "{{ cleanString(rev.text_original || rev.text_translated || rev.Description) }}"
                </p>
              </div>

              <div v-if="rev.author_url" class="pt-2 border-t border-neutral-100 flex justify-end">
                <a
                  :href="rev.author_url"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="text-xs font-medium text-(--brand-ink) hover:underline inline-flex items-center gap-1"
                >
                  View original review
                  <UIcon name="i-lucide-external-link" class="size-3" />
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" v-if="bizAddress" class="py-20 lg:py-28 bg-white border-t border-neutral-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <h2 class="text-3xl font-bold tracking-tight text-neutral-900 sm:text-4xl">
                Visit Our Location
              </h2>
              <p class="text-lg text-neutral-600 leading-relaxed text-pretty">
                Conveniently situated in {{ bizCity }}. Drop by or contact us ahead of time to schedule your visit.
              </p>

              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-3">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <div class="font-medium text-neutral-900">Address</div>
                    <div class="text-neutral-600 text-sm mt-0.5">{{ bizAddress }}</div>
                  </div>
                </div>

                <div v-if="bizPhone" class="flex items-start gap-3">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <div class="font-medium text-neutral-900">Phone</div>
                    <a :href="`tel:${bizPhone}`" class="text-(--brand-ink) hover:underline text-sm mt-0.5 block">
                      {{ bizPhone }}
                    </a>
                  </div>
                </div>
              </div>

              <div class="pt-4">
                <a
                  :href="mapDirectionsUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center justify-center px-6 py-3.5 text-base font-semibold rounded-xl bg-(--brand) text-white hover:bg-(--brand-dark) transition-colors shadow-xs"
                >
                  <UIcon name="i-lucide-navigation" class="size-5 mr-2" />
                  Get Directions
                </a>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="aspect-16/9 rounded-3xl overflow-hidden shadow-xl border border-neutral-200 bg-neutral-100">
                <iframe
                  v-if="mapEmbedUrl"
                  :src="mapEmbedUrl"
                  class="w-full h-full border-0"
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  title="Google Maps Location"
                />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 lg:py-28 bg-neutral-50 border-t border-neutral-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12">
            <div class="lg:col-span-5 space-y-6">
              <h2 class="text-3xl font-bold tracking-tight text-neutral-900 sm:text-4xl">
                Get in Touch
              </h2>
              <p class="text-lg text-neutral-600 leading-relaxed text-pretty">
                Have questions or need to schedule an appointment? Reach out to us directly or fill out the form.
              </p>

              <div class="space-y-4 pt-2">
                <div v-if="bizPhone" class="flex items-center gap-3">
                  <div class="size-10 rounded-xl bg-white border border-neutral-200 text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <div class="text-xs text-neutral-500 font-medium">Phone</div>
                    <a :href="`tel:${bizPhone}`" class="text-neutral-900 font-semibold hover:underline">
                      {{ bizPhone }}
                    </a>
                  </div>
                </div>

                <div v-if="bizAddress" class="flex items-center gap-3">
                  <div class="size-10 rounded-xl bg-white border border-neutral-200 text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <div class="text-xs text-neutral-500 font-medium">Location</div>
                    <div class="text-neutral-900 font-semibold text-sm">{{ bizAddress }}</div>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="bg-white p-8 sm:p-10 rounded-3xl border border-neutral-200 shadow-sm">
                <h3 class="text-xl font-semibold text-neutral-900 mb-2">Send us a Message</h3>
                <p class="text-sm text-neutral-600 mb-6">
                  Fill out the details below and we will get back to you promptly.
                </p>

                <form @submit.prevent="handleContactSubmit" class="space-y-5" novalidate>
                  <!-- Honeypot -->
                  <div class="hidden" aria-hidden="true">
                    <label for="website">Website</label>
                    <input type="text" id="website" v-model="form.website" tabindex="-1" autocomplete="off">
                  </div>

                  <div class="grid sm:grid-cols-2 gap-5">
                    <div>
                      <label for="name" class="block text-sm font-medium text-neutral-700 mb-1.5">
                        Your Name <span class="text-red-500">*</span>
                      </label>
                      <input
                        type="text"
                        id="name"
                        v-model="form.name"
                        required
                        maxlength="100"
                        autocomplete="name"
                        class="w-full px-4 py-3 rounded-xl border border-neutral-300 focus:outline-hidden focus:ring-2 focus:ring-teal-500 focus:border-transparent text-neutral-900 text-sm"
                        placeholder="John Doe"
                      >
                    </div>

                    <div>
                      <label for="email" class="block text-sm font-medium text-neutral-700 mb-1.5">
                        Email Address <span class="text-red-500">*</span>
                      </label>
                      <input
                        type="email"
                        id="email"
                        v-model="form.email"
                        required
                        maxlength="254"
                        autocomplete="email"
                        class="w-full px-4 py-3 rounded-xl border border-neutral-300 focus:outline-hidden focus:ring-2 focus:ring-teal-500 focus:border-transparent text-neutral-900 text-sm"
                        placeholder="john@example.com"
                      >
                    </div>
                  </div>

                  <div>
                    <label for="phone" class="block text-sm font-medium text-neutral-700 mb-1.5">
                      Phone Number (Optional)
                    </label>
                    <input
                      type="tel"
                      id="phone"
                      v-model="form.phone"
                      maxlength="30"
                      autocomplete="tel"
                      class="w-full px-4 py-3 rounded-xl border border-neutral-300 focus:outline-hidden focus:ring-2 focus:ring-teal-500 focus:border-transparent text-neutral-900 text-sm"
                      placeholder="+92 21 35342483"
                    >
                  </div>

                  <div>
                    <label for="message" class="block text-sm font-medium text-neutral-700 mb-1.5">
                      Message <span class="text-red-500">*</span>
                    </label>
                    <textarea
                      id="message"
                      v-model="form.message"
                      required
                      rows="4"
                      maxlength="2000"
                      class="w-full px-4 py-3 rounded-xl border border-neutral-300 focus:outline-hidden focus:ring-2 focus:ring-teal-500 focus:border-transparent text-neutral-900 text-sm"
                      placeholder="How can we help you?"
                    ></textarea>
                  </div>

                  <div v-if="formStatus === 'error'" class="p-4 rounded-xl bg-red-50 text-red-700 text-sm" aria-live="polite">
                    {{ formErrorMsg }}
                  </div>

                  <div v-if="formStatus === 'success'" class="p-4 rounded-xl bg-teal-50 text-(--brand-ink) text-sm" aria-live="polite">
                    Your email app should have opened with your message ready to send. If it did not, contact us directly at our listed phone or email.
                  </div>

                  <div>
                    <button
                      type="submit"
                      class="w-full sm:w-auto inline-flex items-center justify-center px-6 py-3.5 text-base font-semibold rounded-xl bg-(--brand) text-white hover:bg-(--brand-dark) transition-colors shadow-xs cursor-pointer min-h-[44px]"
                    >
                      Send Message
                    </button>
                    <p class="text-xs text-neutral-500 mt-2">
                      This form opens your email app with your message ready to send.
                    </p>
                  </div>
                </form>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-neutral-900 text-neutral-400 py-16">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-10 pb-12 border-b border-neutral-800">
          <div class="space-y-4">
            <h3 class="text-white font-semibold text-lg">{{ bizTitle }}</h3>
            <p class="text-sm leading-relaxed text-pretty">
              Professional {{ bizCategory.toLowerCase() }} services in {{ bizCity }}, {{ bizCountry }}.
            </p>
          </div>

          <div class="space-y-4">
            <h4 class="text-white font-medium text-sm">Quick Links</h4>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li v-if="galleryImages.length > 0"><a href="#gallery" class="hover:text-white transition-colors">Gallery</a></li>
              <li v-if="allReviews.length > 0"><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div class="space-y-4">
            <h4 class="text-white font-medium text-sm">Contact Info</h4>
            <ul class="space-y-2 text-sm">
              <li v-if="bizPhone">
                <a :href="`tel:${bizPhone}`" class="hover:text-white transition-colors">{{ bizPhone }}</a>
              </li>
              <li v-if="bizAddress" class="text-pretty">
                {{ bizAddress }}
              </li>
            </ul>
          </div>

          <div class="space-y-4">
            <h4 class="text-white font-medium text-sm">Location</h4>
            <p class="text-sm">
              {{ bizCity }}, {{ bizCountry }}
            </p>
          </div>
        </div>

        <div class="pt-8 flex flex-col sm:flex-row items-center justify-between text-xs text-neutral-500 gap-4">
          <p>&copy; {{ currentYear }} {{ bizTitle }}. All rights reserved.</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div v-if="bizPhone" class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-neutral-200 p-4 pb-[env(safe-area-inset-bottom)] flex items-center gap-3 shadow-lg">
      <a
        :href="`tel:${bizPhone}`"
        class="flex-1 inline-flex items-center justify-center px-4 py-3 text-sm font-semibold rounded-xl bg-(--brand) text-white shadow-xs"
      >
        <UIcon name="i-lucide-phone" class="size-4 mr-2" />
        Call Now
      </a>
      <a
        v-if="bizAddress"
        :href="mapDirectionsUrl"
        target="_blank"
        rel="noopener noreferrer"
        class="flex-1 inline-flex items-center justify-center px-4 py-3 text-sm font-semibold rounded-xl bg-neutral-100 text-neutral-900 border border-neutral-300"
      >
        <UIcon name="i-lucide-navigation" class="size-4 mr-2" />
        Directions
      </a>
    </div>
  </div>
</template>
