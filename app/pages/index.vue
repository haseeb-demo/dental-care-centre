<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: rawData } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => (rawData.value && typeof rawData.value === 'object' ? rawData.value : {}))

function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const res = value.trim().replace(/\s+/, ' ')
  return res.toLowerCase() === 'n/a' ? '' : res
}

function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? (value as T[]) : []
}

function safeNumber(value: unknown): number | null {
  if (value === null || value === undefined || value === '') return null
  const num = Number(value)
  return Number.isFinite(num) ? num : null
}

const title = computed(() => cleanString(b.value?.title) || 'Dental Care Centre')
const category = computed(() => cleanString(b.value?.category) || 'Dental clinic')
const phone = computed(() => cleanString(b.value?.phone) || '')
const address = computed(() => cleanString(b.value?.address) || '')
const city = computed(() => cleanString(b.value?.complete_address?.city) || 'Karachi')
const country = computed(() => cleanString(b.value?.complete_address?.country) || 'Pakistan')
const reviewCount = computed(() => safeNumber(b.value?.review_count) ?? 1)
const reviewRating = computed(() => safeNumber(b.value?.review_rating) ?? 5)
const lat = computed(() => safeNumber(b.value?.latitude) ?? 24.8674391)
const lng = computed(() => safeNumber(b.value?.longtitude ?? b.value?.longitude) ?? 67.0310889)

const descriptionText = computed(() => {
  const desc = cleanString(b.value?.description)
  if (desc) return desc
  return `${title.value} is a dedicated ${category.value.toLowerCase()} located in ${city.value}, ${country.value}, offering professional dental health services and patient care.`
})

const openHours = computed(() => (b.value?.open_hours && typeof b.value.open_hours === 'object' ? b.value.open_hours : {}))
const hoursEntries = computed(() => Object.entries(openHours.value))

const rawReviews = computed(() => {
  const u1 = safeArray(b.value?.user_reviews)
  const u2 = safeArray(b.value?.user_reviews_extended)
  const map = new Map()
  ;[...u1, ...u2].forEach((r: any) => {
    if (r && typeof r === 'object') {
      const id = r.review_id || r.Name || Math.random()
      if (!map.has(id)) map.set(id, r)
    }
  })
  return Array.from(map.values())
})

const filteredReviews = computed(() => {
  return rawReviews.value.filter((r: any) => {
    const text = cleanString(r?.text_original || r?.text_translated || r?.Description)
    return text.length > 0
  }).slice(0, 6)
})

const usableImages = computed(() => {
  const imgs = safeArray<string>(b.value?.images)
  const thumb = cleanString(b.value?.thumbnail)
  const list: string[] = []
  if (thumb) list.push(thumb)
  imgs.forEach((im) => {
    const s = cleanString(im)
    if (s && !list.includes(s)) list.push(s)
  })
  return list
})

const currentDayName = ref('')
onMounted(() => {
  try {
    const tz = cleanString(b.value?.timezone) || 'Asia/Karachi'
    const formatter = new Intl.DateTimeFormat('en-US', { timeZone: tz, weekday: 'long' })
    currentDayName.value = formatter.format(new Date())
  } catch {
    const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    currentDayName.value = days[new Date().getDay()] || ''
  }
})

const mobileMenuOpen = ref(false)

const contactForm = ref({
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
  if (contactForm.value.website) {
    formStatus.value = 'success'
    return
  }
  const name = contactForm.value.name.trim()
  const email = contactForm.value.email.trim()
  const message = contactForm.value.message.trim()

  if (!name || name.length > 100) {
    formStatus.value = 'error'
    formErrorMsg.value = 'Please provide a valid name (up to 100 characters).'
    return
  }
  if (!email || email.length > 254 || !email.includes('@')) {
    formStatus.value = 'error'
    formErrorMsg.value = 'Please provide a valid email address.'
    return
  }
  if (!message || message.length > 2000) {
    formStatus.value = 'error'
    formErrorMsg.value = 'Please provide a message (up to 2000 characters).'
    return
  }

  formStatus.value = 'sending'
  const recipient = (safeArray<string>(b.value?.emails)[0]) || ''
  const subject = encodeURIComponent(`Enquiry from ${name} via the website`)
  const body = encodeURIComponent(`Name: ${name}\nEmail: ${email}\nPhone: ${contactForm.value.phone}\n\nMessage:\n${message}`)

  try {
    if (recipient) {
      window.location.href = `mailto:${recipient}?subject=${subject}&body=${body}`
    } else {
      window.location.href = `mailto:info@example.com?subject=${subject}&body=${body}`
    }
    formStatus.value = 'success'
  } catch {
    formStatus.value = 'error'
    formErrorMsg.value = 'Could not open email application automatically.'
  }
}

const seoTitle = computed(() => `${title.value} | ${category.value} in ${city.value}`)
const seoDescription = computed(() => descriptionText.value.slice(0, 160))

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  },
  title: seoTitle.value,
  meta: [
    { name: 'description', content: seoDescription.value }
  ]
})

useSeoMeta({
  title: seoTitle.value,
  description: seoDescription.value,
  ogTitle: seoTitle.value,
  ogDescription: seoDescription.value,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: seoTitle.value,
  twitterDescription: seoDescription.value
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

useSchemaOrg([
  defineWebPage({
    name: seoTitle.value,
    description: seoDescription.value
  }),
  defineWebSite({
    name: title.value
  }),
  defineLocalBusiness({
    name: title.value,
    description: seoDescription.value,
    telephone: phone.value,
    address: {
      '@type': 'PostalAddress',
      streetAddress: cleanString(b.value?.complete_address?.street),
      addressLocality: city.value,
      addressCountry: country.value
    },
    geo: {
      '@type': 'GeoCoordinates',
      latitude: lat.value,
      longitude: lng.value
    }
  })
])
</script>

<template>
  <div class="min-h-dvh bg-white text-stone-900 selection:bg-teal-100 selection:text-teal-900 font-sans antialiased [--brand:#0d9488] [--brand-dark:#0f766e] [--brand-soft:#f0fdfa] [--brand-ink:#115e59]">
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-teal-900">Skip to content</a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-xs border-b border-stone-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-2 text-xl font-semibold tracking-tight text-stone-900">
          <UIcon name="i-lucide-stethoscope" class="size-6 text-(--brand)" />
          <span>{{ title }}</span>
        </a>

        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-stone-600">
          <a href="#about" class="hover:text-(--brand) transition-colors">About</a>
          <a href="#services" class="hover:text-(--brand) transition-colors">Services</a>
          <a href="#hours" class="hover:text-(--brand) transition-colors">Hours</a>
          <a href="#reviews" class="hover:text-(--brand) transition-colors">Reviews</a>
          <a href="#contact" class="hover:text-(--brand) transition-colors">Contact</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <template v-if="phone">
            <a :href="`tel:${phone}`" class="inline-flex items-center gap-2 text-sm font-semibold text-stone-900 bg-stone-100 px-4 py-2.5 rounded-full hover:bg-stone-200 transition-colors">
              <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
              <span>{{ phone }}</span>
            </a>
          </template>
          <a href="#contact" class="inline-flex items-center justify-center px-4 py-2.5 rounded-full text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors shadow-xs">
            Book Appointment
          </a>
        </div>

        <button 
          type="button" 
          class="md:hidden p-2 text-stone-700 hover:text-stone-900 focus:outline-hidden"
          @click="mobileMenuOpen = !mobileMenuOpen"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-nav"
          aria-label="Toggle navigation menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Nav -->
      <div v-if="mobileMenuOpen" id="mobile-nav" class="md:hidden border-b border-stone-200 bg-white px-4 pt-2 pb-6 space-y-3">
        <a href="#about" @click="mobileMenuOpen = false" class="block py-2 text-base font-medium text-stone-700 hover:text-(--brand)">About</a>
        <a href="#services" @click="mobileMenuOpen = false" class="block py-2 text-base font-medium text-stone-700 hover:text-(--brand)">Services</a>
        <a href="#hours" @click="mobileMenuOpen = false" class="block py-2 text-base font-medium text-stone-700 hover:text-(--brand)">Hours</a>
        <a href="#reviews" @click="mobileMenuOpen = false" class="block py-2 text-base font-medium text-stone-700 hover:text-(--brand)">Reviews</a>
        <a href="#contact" @click="mobileMenuOpen = false" class="block py-2 text-base font-medium text-stone-700 hover:text-(--brand)">Contact</a>
        <div class="pt-2 flex flex-col gap-2">
          <a v-if="phone" :href="`tel:${phone}`" class="w-full text-center py-2.5 rounded-xl border border-stone-300 font-semibold text-stone-800">Call {{ phone }}</a>
          <a href="#contact" @click="mobileMenuOpen = false" class="w-full text-center py-2.5 rounded-xl bg-(--brand) text-white font-semibold">Book Appointment</a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden py-20 lg:py-32 bg-(--brand-soft)">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-7 space-y-6">
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-white text-(--brand-ink) text-xs font-semibold tracking-wide uppercase shadow-xs">
                <UIcon name="i-lucide-shield-check" class="size-4" />
                <span>Trusted {{ category }}</span>
              </div>
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-stone-900 text-balance">
                {{ title }}
              </h1>
              <p class="text-lg sm:text-xl text-stone-600 max-w-2xl text-pretty leading-relaxed">
                {{ descriptionText }}
              </p>
              
              <div class="flex flex-wrap items-center gap-4 pt-2">
                <a href="#contact" class="inline-flex items-center justify-center px-6 py-3.5 rounded-xl text-base font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors shadow-xs">
                  Request Appointment
                </a>
                <a v-if="phone" :href="`tel:${phone}`" class="inline-flex items-center gap-2 px-6 py-3.5 rounded-xl text-base font-semibold text-stone-800 bg-white border border-stone-300 hover:bg-stone-50 transition-colors">
                  <UIcon name="i-lucide-phone" class="size-5 text-(--brand)" />
                  <span>Call Us Now</span>
                </a>
              </div>

              <div class="flex items-center gap-6 pt-6 border-t border-teal-900/10 text-sm text-stone-600">
                <div class="flex items-center gap-1.5">
                  <div class="flex text-amber-500">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                  </div>
                  <span class="font-bold text-stone-900">{{ reviewRating.toFixed(1) }}</span>
                  <span class="text-stone-500">({{ reviewCount }} review{{ reviewCount === 1 ? '' : 's' }})</span>
                </div>
                <div v-if="city" class="flex items-center gap-1.5">
                  <UIcon name="i-lucide-map-pin" class="size-4 text-(--brand)" />
                  <span>{{ city }}{{ country ? `, ${country}` : '' }}</span>
                </div>
              </div>
            </div>

            <div class="lg:col-span-5">
              <div class="relative rounded-2xl overflow-hidden shadow-2xl bg-white aspect-4/3 border border-stone-200">
                <img 
                  v-if="usableImages[0]" 
                  :src="usableImages[0]" 
                  :alt="title"
                  class="w-full h-full object-cover"
                  loading="eager"
                  fetchpriority="high"
                  referrerpolicy="no-referrer"
                  @error="($event.target as HTMLElement).style.display = 'none'"
                />
                <div v-else class="w-full h-full flex flex-col items-center justify-center bg-teal-900/5 text-stone-500 p-8 text-center">
                  <UIcon name="i-lucide-stethoscope" class="size-16 text-(--brand) mb-4 opacity-75" />
                  <p class="font-semibold text-stone-800">{{ title }}</p>
                  <p class="text-xs text-stone-500 mt-1">{{ category }}</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="border-y border-stone-200 bg-stone-50 py-6">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="p-3">
              <p class="text-xs font-semibold tracking-wider uppercase text-stone-500">Category</p>
              <p class="text-base font-bold text-stone-900 mt-1">{{ category }}</p>
            </div>
            <div class="p-3">
              <p class="text-xs font-semibold tracking-wider uppercase text-stone-500">Location</p>
              <p class="text-base font-bold text-stone-900 mt-1">{{ city }}</p>
            </div>
            <div class="p-3">
              <p class="text-xs font-semibold tracking-wider uppercase text-stone-500">Rating</p>
              <p class="text-base font-bold text-stone-900 mt-1">{{ reviewRating.toFixed(1) }} / 5.0</p>
            </div>
            <div class="p-3">
              <p class="text-xs font-semibold tracking-wider uppercase text-stone-500">Direct Contact</p>
              <p class="text-base font-bold text-stone-900 mt-1">{{ phone || 'Available' }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                About Our Clinic
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
                Professional and Reliable Care in {{ city }}
              </h2>
              <p class="text-lg text-stone-600 leading-relaxed">
                {{ descriptionText }}
              </p>
              <p class="text-stone-600 leading-relaxed">
                We are committed to providing patients with comfortable, high-quality dental care. Whether you require a routine checkup or specialized treatment, our facility is equipped to handle your dental health needs with professional dedication.
              </p>
              <div class="pt-4 flex items-center gap-4">
                <a href="#contact" class="inline-flex items-center justify-center px-5 py-3 rounded-xl font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors text-sm">
                  Get in Touch
                </a>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="grid grid-cols-2 gap-4">
                <div class="space-y-4">
                  <div class="bg-stone-50 p-6 rounded-2xl border border-stone-200">
                    <UIcon name="i-lucide-heart-pulse" class="size-8 text-(--brand) mb-3" />
                    <h3 class="font-bold text-stone-900 mb-1">Patient Focused</h3>
                    <p class="text-sm text-stone-600">Your comfort and dental health are our highest priority.</p>
                  </div>
                  <div class="bg-(--brand-soft) p-6 rounded-2xl border border-teal-900/10">
                    <UIcon name="i-lucide-clock" class="size-8 text-(--brand) mb-3" />
                    <h3 class="font-bold text-stone-900 mb-1">Consistent Schedule</h3>
                    <p class="text-sm text-stone-600">Open across convenient weekly hours to fit your routine.</p>
                  </div>
                </div>
                <div class="space-y-4 pt-8">
                  <div class="bg-stone-50 p-6 rounded-2xl border border-stone-200">
                    <UIcon name="i-lucide-map-pin" class="size-8 text-(--brand) mb-3" />
                    <h3 class="font-bold text-stone-900 mb-1">Central Location</h3>
                    <p class="text-sm text-stone-600">Easily accessible in {{ city }}.</p>
                  </div>
                  <div class="bg-stone-50 p-6 rounded-2xl border border-stone-200">
                    <UIcon name="i-lucide-shield-check" class="size-8 text-(--brand) mb-3" />
                    <h3 class="font-bold text-stone-900 mb-1">Verified Quality</h3>
                    <p class="text-sm text-stone-600">Backed by positive patient feedback and ratings.</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-20 lg:py-28 bg-stone-50 border-t border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">Our Clinical Services</h2>
            <p class="text-lg text-stone-600">Comprehensive dental care solutions tailored to maintain your smile and oral health.</p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-2xl border border-stone-200 shadow-xs space-y-4">
              <div class="w-12 h-12 rounded-xl bg-(--brand-soft) flex items-center justify-center text-(--brand)">
                <UIcon name="i-lucide-smile" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-stone-900">Preventive Care</h3>
              <p class="text-stone-600 text-sm leading-relaxed">Regular checkups, cleanings, and preventive guidance to ensure long-term dental hygiene and gum health.</p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-stone-200 shadow-xs space-y-4">
              <div class="w-12 h-12 rounded-xl bg-(--brand-soft) flex items-center justify-center text-(--brand)">
                <UIcon name="i-lucide-activity" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-stone-900">Restorative Treatments</h3>
              <p class="text-stone-600 text-sm leading-relaxed">Professional treatments designed to repair damaged teeth, restore functionality, and renew natural appearance.</p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-stone-200 shadow-xs space-y-4">
              <div class="w-12 h-12 rounded-xl bg-(--brand-soft) flex items-center justify-center text-(--brand)">
                <UIcon name="i-lucide-sparkles" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-stone-900">General Consultation</h3>
              <p class="text-stone-600 text-sm leading-relaxed">Expert diagnosis, personalized treatment planning, and professional advice for any dental discomfort or concerns.</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery Section -->
      <section v-if="usableImages.length >= 3" class="py-20 lg:py-28 bg-white border-t border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">Clinic Gallery</h2>
            <p class="text-lg text-stone-600">A glimpse into our clinical environment and facilities.</p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div v-for="(img, idx) in usableImages.slice(0, 6)" :key="idx" class="relative aspect-4/3 rounded-2xl overflow-hidden bg-stone-100 border border-stone-200 shadow-xs">
              <img 
                :src="img" 
                :alt="`${title} gallery image ${idx + 1}`"
                class="w-full h-full object-cover hover:scale-105 transition-transform duration-300"
                loading="lazy"
                referrerpolicy="no-referrer"
                @error="($event.target as HTMLElement).style.display = 'none'"
              />
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 lg:py-28 bg-stone-50 border-t border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-16 gap-6">
            <div class="space-y-4">
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                Patient Feedback
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">Selected Reviews</h2>
            </div>
            <div class="flex items-center gap-3 bg-white px-6 py-4 rounded-2xl border border-stone-200 shadow-xs">
              <div class="flex text-amber-500">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
              </div>
              <div>
                <p class="font-bold text-stone-900 text-lg">{{ reviewRating.toFixed(1) }} <span class="text-stone-400 font-normal">/ 5.0</span></p>
                <p class="text-xs text-stone-500">Based on {{ reviewCount }} verified review{{ reviewCount === 1 ? '' : 's' }}</p>
              </div>
            </div>
          </div>

          <div v-if="filteredReviews.length > 0" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
            <div v-for="(rev, idx) in filteredReviews" :key="idx" class="bg-white p-8 rounded-2xl border border-stone-200 shadow-xs flex flex-col justify-between space-y-6">
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex text-amber-500">
                    <UIcon v-for="i in safeNumber(rev.Rating) || 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                  </div>
                  <span v-if="rev.When" class="text-xs text-stone-400">{{ rev.When }}</span>
                </div>
                <p class="text-stone-700 text-sm italic leading-relaxed">
                  "{{ cleanString(rev.text_original || rev.text_translated || rev.Description) }}"
                </p>
              </div>
              <div class="flex items-center gap-3 pt-4 border-t border-stone-100">
                <div class="w-10 h-10 rounded-full bg-(--brand-soft) text-(--brand-ink) font-bold flex items-center justify-center text-sm">
                  {{ (cleanString(rev.Name) || 'P').charAt(0).toUpperCase() }}
                </div>
                <div>
                  <p class="font-semibold text-stone-900 text-sm">{{ cleanString(rev.Name) || 'Patient' }}</p>
                  <p class="text-xs text-stone-500">Verified Reviewer</p>
                </div>
              </div>
            </div>
          </div>
          <div v-else class="bg-white p-12 rounded-2xl border border-stone-200 text-center max-w-xl mx-auto">
            <UIcon name="i-lucide-message-square" class="size-12 text-stone-400 mx-auto mb-3" />
            <p class="font-semibold text-stone-900">Rated {{ reviewRating.toFixed(1) }} out of 5 stars</p>
            <p class="text-sm text-stone-500 mt-1">Patients consistently appreciate the attentive care and professional environment at {{ title }}.</p>
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-20 lg:py-28 bg-white border-t border-stone-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16 space-y-4">
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">Opening Hours</h2>
            <p class="text-stone-600">Plan your visit according to our weekly schedule.</p>
          </div>

          <div class="bg-stone-50 rounded-2xl border border-stone-200 overflow-hidden shadow-xs">
            <div class="divide-y divide-stone-200">
              <div 
                v-for="[day, times] in hoursEntries" 
                :key="day" 
                class="flex items-center justify-between px-6 py-4 text-sm"
                :class="{ 'bg-teal-50/60 font-semibold text-(--brand-ink)': currentDayName === day }"
              >
                <span class="flex items-center gap-2 text-stone-900">
                  <span class="w-2 h-2 rounded-full" :class="currentDayName === day ? 'bg-(--brand)' : 'bg-stone-300'"></span>
                  {{ day }}
                  <span v-if="currentDayName === day" class="text-xs px-2 py-0.5 rounded-full bg-(--brand) text-white font-normal ml-2">Today</span>
                </span>
                <span class="text-stone-600">
                  <template v-if="Array.isArray(times) && times.length > 0">
                    {{ times.join(', ') }}
                  </template>
                  <template v-else>
                    Closed
                  </template>
                </span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section v-if="address" class="py-20 lg:py-28 bg-stone-50 border-t border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                Find Us
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">Our Location</h2>
              <p class="text-stone-600 leading-relaxed">
                Visit our clinic in {{ city }}. We are easily accessible and ready to welcome you.
              </p>
              
              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-3">
                  <div class="w-10 h-10 rounded-xl bg-white border border-stone-200 flex items-center justify-center shrink-0 text-(--brand)">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <p class="text-xs font-semibold uppercase tracking-wider text-stone-500">Address</p>
                    <p class="text-stone-900 font-medium mt-0.5">{{ address }}</p>
                  </div>
                </div>

                <div v-if="phone" class="flex items-start gap-3">
                  <div class="w-10 h-10 rounded-xl bg-white border border-stone-200 flex items-center justify-center shrink-0 text-(--brand)">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <p class="text-xs font-semibold uppercase tracking-wider text-stone-500">Phone</p>
                    <a :href="`tel:${phone}`" class="text-stone-900 font-medium mt-0.5 hover:text-(--brand) block">{{ phone }}</a>
                  </div>
                </div>
              </div>

              <div class="pt-4">
                <a 
                  :href="`https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(address)}`" 
                  target="_blank" 
                  rel="noopener noreferrer" 
                  class="inline-flex items-center gap-2 px-5 py-3 rounded-xl font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors text-sm shadow-xs"
                >
                  <UIcon name="i-lucide-external-link" class="size-4" />
                  <span>Open in Google Maps</span>
                </a>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="rounded-2xl overflow-hidden border border-stone-200 shadow-md aspect-16/9 bg-white">
                <iframe 
                  width="100%" 
                  height="100%" 
                  style="border:0;" 
                  loading="lazy" 
                  referrerpolicy="no-referrer-when-downgrade"
                  :src="`https://maps.google.com/maps?q=${lat},${lng}&z=15&output=embed`"
                  title="Clinic Location Map"
                ></iframe>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 lg:py-28 bg-white border-t border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                Get in Touch
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">Contact {{ title }}</h2>
              <p class="text-stone-600 leading-relaxed">
                Have questions or want to schedule an appointment? Reach out to us directly or send a message using the form.
              </p>

              <div class="space-y-4 pt-4 border-t border-stone-200">
                <div v-if="phone" class="flex items-center gap-3">
                  <div class="w-10 h-10 rounded-xl bg-stone-50 border border-stone-200 flex items-center justify-center text-(--brand)">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <p class="text-xs text-stone-500">Call Us</p>
                    <a :href="`tel:${phone}`" class="font-semibold text-stone-900 hover:text-(--brand)">{{ phone }}</a>
                  </div>
                </div>

                <div v-if="address" class="flex items-center gap-3">
                  <div class="w-10 h-10 rounded-xl bg-stone-50 border border-stone-200 flex items-center justify-center text-(--brand)">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <p class="text-xs text-stone-500">Location</p>
                    <p class="font-semibold text-stone-900 text-sm">{{ address }}</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="bg-stone-50 p-8 rounded-2xl border border-stone-200 shadow-xs">
                <h3 class="text-xl font-bold text-stone-900 mb-2">Send us a Message</h3>
                <p class="text-sm text-stone-600 mb-6">Fill out the form below to prepare your enquiry message.</p>

                <form @submit.prevent="handleContactSubmit" class="space-y-5" novalidate>
                  <!-- Honeypot -->
                  <div class="hidden" aria-hidden="true">
                    <label for="website-input">Website</label>
                    <input type="text" id="website-input" v-model="contactForm.website" tabindex="-1" autocomplete="off" />
                  </div>

                  <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                    <div class="space-y-1.5">
                      <label for="contact-name" class="block text-xs font-semibold uppercase tracking-wider text-stone-700">Your Name <span class="text-red-500">*</span></label>
                      <input 
                        id="contact-name" 
                        type="text" 
                        v-model="contactForm.name" 
                        required 
                        maxlength="100"
                        autocomplete="name"
                        class="w-full px-4 py-3 rounded-xl bg-white border border-stone-300 text-stone-900 focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:border-transparent text-sm"
                        placeholder="John Doe"
                      />
                    </div>

                    <div class="space-y-1.5">
                      <label for="contact-email" class="block text-xs font-semibold uppercase tracking-wider text-stone-700">Email Address <span class="text-red-500">*</span></label>
                      <input 
                        id="contact-email" 
                        type="email" 
                        v-model="contactForm.email" 
                        required 
                        maxlength="254"
                        autocomplete="email"
                        class="w-full px-4 py-3 rounded-xl bg-white border border-stone-300 text-stone-900 focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:border-transparent text-sm"
                        placeholder="john@example.com"
                      />
                    </div>
                  </div>

                  <div class="space-y-1.5">
                    <label for="contact-phone" class="block text-xs font-semibold uppercase tracking-wider text-stone-700">Phone Number (Optional)</label>
                    <input 
                      id="contact-phone" 
                      type="tel" 
                      v-model="contactForm.phone" 
                      maxlength="30"
                      autocomplete="tel"
                      class="w-full px-4 py-3 rounded-xl bg-white border border-stone-300 text-stone-900 focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:border-transparent text-sm"
                      placeholder="+92 ..."
                    />
                  </div>

                  <div class="space-y-1.5">
                    <label for="contact-message" class="block text-xs font-semibold uppercase tracking-wider text-stone-700">Message <span class="text-red-500">*</span></label>
                    <textarea 
                      id="contact-message" 
                      rows="4" 
                      v-model="contactForm.message" 
                      required 
                      maxlength="2000"
                      class="w-full px-4 py-3 rounded-xl bg-white border border-stone-300 text-stone-900 focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:border-transparent text-sm"
                      placeholder="How can we help you with your dental care?"
                    ></textarea>
                  </div>

                  <div v-if="formStatus === 'error'" class="p-3 rounded-xl bg-red-50 border border-red-200 text-red-700 text-xs" aria-live="polite">
                    {{ formErrorMsg }}
                  </div>

                  <div v-if="formStatus === 'success'" class="p-3 rounded-xl bg-teal-50 border border-teal-200 text-(--brand-ink) text-xs" aria-live="polite">
                    Your email app should have opened with your message ready. If it did not, please contact us directly by phone.
                  </div>

                  <div>
                    <button 
                      type="submit" 
                      class="w-full py-3.5 px-6 rounded-xl font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors text-sm shadow-xs min-h-[44px]"
                    >
                      Send Message
                    </button>
                    <p class="text-xs text-stone-500 text-center mt-3">This form opens your email app with your message ready to send.</p>
                  </div>
                </form>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-stone-900 text-stone-400 py-16 border-t border-stone-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-10 mb-12">
          <div class="space-y-4 md:col-span-2">
            <div class="flex items-center gap-2 text-white font-bold text-xl">
              <UIcon name="i-lucide-stethoscope" class="size-6 text-(--brand)" />
              <span>{{ title }}</span>
            </div>
            <p class="text-sm text-stone-400 max-w-sm leading-relaxed">
              {{ descriptionText }}
            </p>
          </div>

          <div class="space-y-3">
            <h4 class="text-white font-semibold text-sm tracking-wider uppercase">Quick Links</h4>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About Us</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Opening Hours</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Patient Reviews</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div class="space-y-3">
            <h4 class="text-white font-semibold text-sm tracking-wider uppercase">Contact Information</h4>
            <ul class="space-y-2 text-sm">
              <li v-if="phone"><a :href="`tel:${phone}`" class="hover:text-white transition-colors">{{ phone }}</a></li>
              <li v-if="address" class="text-stone-400 leading-relaxed">{{ address }}</li>
            </ul>
          </div>
        </div>

        <div class="pt-8 border-t border-stone-800 flex flex-col sm:flex-row items-center justify-between text-xs text-stone-500 gap-4">
          <p>&copy; {{ new Date().getFullYear() }} {{ title }}. All rights reserved.</p>
          <p>{{ category }} in {{ city }}{{ country ? `, ${country}` : '' }}</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-stone-200 px-4 py-3 flex items-center justify-between gap-3 pb-[env(safe-area-inset-bottom)] shadow-lg">
      <a v-if="phone" :href="`tel:${phone}`" class="flex-1 inline-flex items-center justify-center gap-2 py-3 px-4 rounded-xl font-semibold text-sm text-stone-900 bg-stone-100 hover:bg-stone-200 transition-colors">
        <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
        <span>Call</span>
      </a>
      <a href="#contact" class="flex-1 inline-flex items-center justify-center gap-2 py-3 px-4 rounded-xl font-semibold text-sm text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors shadow-xs">
        <UIcon name="i-lucide-calendar" class="size-4" />
        <span>Book Appointment</span>
      </a>
    </div>
  </div>
</template>
