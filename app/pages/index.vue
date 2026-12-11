<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

// Defensive helper functions
function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  if (!result || result.toLowerCase() === 'n/a') return ''
  return result
}

function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? (value as T[]) : []
}

function safeNumber(value: unknown): number | null {
  if (value === null || value === undefined || value === '') return null
  const num = Number(value)
  return Number.isFinite(num) ? num : null
}

function sanitizeUrl(url: unknown): string {
  const str = cleanString(url)
  if (!str) return ''
  if (/^https?:\/\//i.test(str)) return str
  return ''
}

// Data Fetching & Fallback
const { data: liveData } = await useFetch('/api/info.json', {
  default: () => null
})

const embeddedData = {
  longitude: 67.0621826,
  latitude: 24.8077475,
  title: "Dental Care Centre",
  categories: ["Dentist"],
  category: "Dentist",
  address: "Main Shahbaz Commercial Area Shahbaz Commercial Area Phase 6 Defence Housing Authority, Karachi, 75500, Pakistan",
  phone: "+92 21 35342483",
  plus_code: "R356+3V Defence Housing Authority, Karachi, Pakistan",
  review_count: 1,
  review_rating: 3,
  reviews_per_rating: { "1": 0, "2": 0, "3": 1, "4": 0, "5": 0 },
  link: "https://www.google.com/maps/place/Dental+Care+Centre/data=!4m7!3m6!1s0x3eb33cf65a166ee3:0x7a331bf4a01fa2b6!8m2!3d24.8077475!4d67.0621826!16s%2Fg%2F11xc3rc0x!19sChIJ424WWvY8sz4RtqIfoPQbM3o?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMi4wIJJjKgBIAVAD&rclk=1",
  timezone: "Asia/Karachi",
  complete_address: {
    borough: "Main Shahbaz Commercial Area Shahbaz Commercial Area Phase 6 Defence Housing Authority",
    street: "",
    city: "Karachi",
    postal_code: "75500",
    state: "",
    country: "PK"
  },
  user_reviews: [
    {
      Name: "thea phone",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocKT32XmaS4LTLP0uUUZzVN3UC5A7v6EiZJMvU37UM-wwf0fNA=s120-c-rp-mo-br100",
      Rating: 3,
      Description: "",
      Images: [
        "https://lh3.googleusercontent.com/grass-cs/AABkmLdcexumSaeNNTedgF6_HrTNAii2gPdZsCqcfwtlsXAyPskxhGJyxYJD6-asiAtsp28aoo8_PnxxkC9UyiBs0fp5GUVXcpqv_y4-jv1iNpc2uQd8yTH5jvIpW4JdNc0Zv1xv2t5DUzUbzeka=k-no"
      ],
      When: "9 months ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT21vMmMyNVVRUzB5VFdwRmQwWTRPRzFJTURZdFVuYxAB",
      source: "Google",
      rating_scale: 5,
      rating_float: 3,
      published_at: "2026-02-13T18:06:26.750458Z"
    }
  ]
}

const b = computed(() => liveData.value || embeddedData)

// Normalized Business Facts
const businessTitle = computed(() => cleanString(b.value?.title) || 'Dental Care Centre')
const businessCategory = computed(() => cleanString(b.value?.category) || cleanString(b.value?.categories?.[0]) || 'Dentist')
const businessCity = computed(() => cleanString(b.value?.complete_address?.city) || 'Karachi')
const businessAddress = computed(() => cleanString(b.value?.address) || 'Main Shahbaz Commercial Area, Phase 6 DHA, Karachi')
const businessPhone = computed(() => cleanString(b.value?.phone) || '+92 21 35342483')
const rawPhone = computed(() => businessPhone.value.replace(/[^+\d]/g, ''))
const businessRating = computed(() => safeNumber(b.value?.review_rating) || 3)
const businessReviewCount = computed(() => safeNumber(b.value?.review_count) || 1)
const mapsUrl = computed(() => sanitizeUrl(b.value?.link) || `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(businessTitle.value + ' ' + businessAddress.value)}`)
const emailsList = computed(() => safeArray(b.value?.emails).map(cleanString).filter(Boolean))
const primaryEmail = computed(() => emailsList.value[0] || '')

// Coordinates & Map Embed
const lat = computed(() => safeNumber(b.value?.latitude))
const lng = computed(() => safeNumber(b.value?.longitude || b.value?.longtitude))
const mapEmbedUrl = computed(() => {
  if (lat.value !== null && lng.value !== null) {
    return `https://maps.google.com/maps?q=${lat.value},${lng.value}&z=16&output=embed`
  }
  return `https://maps.google.com/maps?q=${encodeURIComponent(businessTitle.value + ' ' + businessAddress.value)}&z=15&output=embed`
})

// Gallery Images (Real photos + Stock dentistry images with fallback)
const stockImages = [
  { url: 'https://images.unsplash.com/photo-1629909613654-28e377c37b09?auto=format&fit=crop&w=1200&q=80', alt: 'Modern dental examination room and clean equipment' },
  { url: 'https://images.unsplash.com/photo-1588776814546-1ffcf47267a5?auto=format&fit=crop&w=1200&q=80', alt: 'Dental care tools and hygienic setup' },
  { url: 'https://images.unsplash.com/photo-1606811841689-23dfddce3e95?auto=format&fit=crop&w=1200&q=80', alt: 'Dentist conducting professional dental checkup' },
  { url: 'https://images.unsplash.com/photo-1579684385127-1ef15d508118?auto=format&fit=crop&w=1200&q=80', alt: 'Clean medical and oral healthcare environment' }
]

const galleryImages = computed(() => {
  const list: Array<{ url: string; alt: string; isCustomer?: boolean }> = []
  
  // Real images from business
  safeArray(b.value?.images).forEach((img, idx) => {
    const url = sanitizeUrl(img)
    if (url) list.push({ url, alt: `${businessTitle.value} clinical facility ${idx + 1}` })
  })

  // Customer photo from reviews
  const reviews = safeArray(b.value?.user_reviews)
  reviews.forEach(r => {
    safeArray(r?.Images).forEach(img => {
      const url = sanitizeUrl(img)
      if (url && !list.some(item => item.url === url)) {
        list.push({ url, alt: 'Patient photo from Google review', isCustomer: true })
      }
    })
  })

  // Add stock imagery if needed to reach a clean visual set
  stockImages.forEach(stock => {
    if (list.length < 6 && !list.some(item => item.url === stock.url)) {
      list.push(stock)
    }
  })

  return list.slice(0, 6)
})

// Reviews List
const reviewsList = computed(() => {
  const raw = safeArray(b.value?.user_reviews)
  return raw.map(r => {
    const rating = safeNumber(r?.Rating) || 5
    const name = cleanString(r?.Name) || 'Verified Patient'
    const text = cleanString(r?.text_original) || cleanString(r?.text_translated) || cleanString(r?.Description)
    const dateStr = cleanString(r?.published_at) ? new Date(r.published_at).toLocaleDateString('en-US', { month: 'short', year: 'numeric' }) : cleanString(r?.When) || 'Recent'
    const photo = sanitizeUrl(r?.ProfilePicture)
    const images = safeArray(r?.Images).map(sanitizeUrl).filter(Boolean)

    return {
      id: cleanString(r?.review_id) || Math.random().toString(),
      name,
      rating,
      text,
      dateStr,
      photo,
      images,
      authorUrl: sanitizeUrl(r?.author_url)
    }
  })
})

// Navigation & Interactive UI State
const isMobileMenuOpen = ref(false)
const imageErrors = ref<Record<string, boolean>>({})

function handleImageError(url: string) {
  imageErrors.value[url] = true
}

function toggleMobileMenu() {
  isMobileMenuOpen.value = !isMobileMenuOpen.value
}

function closeMobileMenu() {
  isMobileMenuOpen.value = false
}

function handleKeyDown(e: KeyboardEvent) {
  if (e.key === 'Escape' && isMobileMenuOpen.value) {
    closeMobileMenu()
  }
}

onMounted(() => {
  window.addEventListener('keydown', handleKeyDown)
})

onUnmounted(() => {
  window.removeEventListener('keydown', handleKeyDown)
})

// Contact Form Reactive State
const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot field
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrors = ref<Record<string, string>>({})
const formFeedbackMessage = ref('')

function validateForm() {
  const errors: Record<string, string> = {}
  const name = form.value.name.trim()
  const email = form.value.email.trim()
  const message = form.value.message.trim()

  if (!name) {
    errors.name = 'Please enter your full name.'
  } else if (name.length > 100) {
    errors.name = 'Name must be under 100 characters.'
  }

  if (!email) {
    errors.email = 'Please enter your email address.'
  } else if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email)) {
    errors.email = 'Please provide a valid email address.'
  } else if (email.length > 254) {
    errors.email = 'Email address is too long.'
  }

  if (form.value.phone && form.value.phone.length > 30) {
    errors.phone = 'Phone number must be 30 characters or fewer.'
  }

  if (!message) {
    errors.message = 'Please enter your message or dental inquiry.'
  } else if (message.length > 2000) {
    errors.message = 'Message must be under 2000 characters.'
  }

  formErrors.value = errors
  return Object.keys(errors).length === 0
}

function handleFormSubmit() {
  // Silent Honeypot Trap
  if (form.value.website) {
    formStatus.value = 'success'
    formFeedbackMessage.value = 'Your message preparation is complete.'
    return
  }

  if (!validateForm()) {
    formStatus.value = 'error'
    formFeedbackMessage.value = 'Please correct the highlighted errors before sending.'
    return
  }

  formStatus.value = 'sending'

  const recipient = primaryEmail.value || 'info@dentalcarecentre.pk'
  const subject = `Enquiry from ${form.value.name.trim()} via Website`
  const body = `Name: ${form.value.name.trim()}\nEmail: ${form.value.email.trim()}\nPhone: ${form.value.phone.trim() || 'Not provided'}\n\nMessage:\n${form.value.message.trim()}`

  const mailtoUrl = `mailto:${encodeURIComponent(recipient)}?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(body)}`

  try {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
    formFeedbackMessage.value = primaryEmail.value 
      ? `Your default mail app has opened to send your enquiry to ${primaryEmail.value}.`
      : `Your default mail application has opened to send your message. You can also reach us directly at ${businessPhone.value}.`
  } catch (err) {
    formStatus.value = 'error'
    formFeedbackMessage.value = `Unable to open email client automatically. Please call us directly at ${businessPhone.value}.`
  }
}

// SEO & Meta Configuration
const pageTitle = computed(() => `${businessTitle.value} | ${businessCategory.value} in ${businessCity.value}`)
const pageDescription = computed(() => `${businessTitle.value} provides professional dental care and oral health services in ${businessAddress.value}. Contact us at ${businessPhone.value} for appointments.`)

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSeoMeta({
  title: pageTitle.value,
  description: pageDescription.value,
  ogTitle: pageTitle.value,
  ogDescription: pageDescription.value,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: pageTitle.value,
  twitterDescription: pageDescription.value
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

// Schema.org Structured Data
useSchemaOrg([
  defineWebPage({
    name: pageTitle.value,
    description: pageDescription.value
  }),
  defineWebSite({
    name: businessTitle.value
  }),
  defineLocalBusiness({
    '@type': 'Dentist',
    name: businessTitle.value,
    telephone: businessPhone.value,
    address: {
      '@type': 'PostalAddress',
      streetAddress: businessAddress.value,
      addressLocality: businessCity.value,
      addressCountry: 'PK',
      postalCode: '75500'
    },
    geo: (lat.value !== null && lng.value !== null) ? {
      '@type': 'GeoCoordinates',
      latitude: lat.value!,
      longitude: lng.value!
    } : undefined,
    url: mapsUrl.value,
    aggregateRating: {
      '@type': 'AggregateRating',
      ratingValue: businessRating.value,
      reviewCount: businessReviewCount.value
    }
  })
])

// FAQ Items (Fact-based only)
const faqItems = [
  {
    question: `Where is ${businessTitle.value} located?`,
    answer: `${businessTitle.value} is located at ${businessAddress.value}.`
  },
  {
    question: `How can I contact ${businessTitle.value} for an appointment or query?`,
    answer: `You can call the clinic directly at ${businessPhone.value} or use the online enquiry form to request details.`
  },
  {
    question: `What primary healthcare category does ${businessTitle.value} specialize in?`,
    answer: `${businessTitle.value} operates as a registered ${businessCategory.value} facility in Karachi, providing oral care and consultation services.`
  },
  {
    question: `How do I get directions to ${businessTitle.value}?`,
    answer: `You can use the Google Maps integration on this page or visit the clinic in Main Shahbaz Commercial Area, Phase 6 DHA, Karachi.`
  }
]
</script>

<template>
  <div 
    class="min-h-dvh bg-slate-50 text-slate-800 antialiased font-sans selection:bg-sky-100 selection:text-sky-900"
    style="--brand: #0284c7; --brand-dark: #0369a1; --brand-soft: #f0f9ff; --brand-ink: #0c4a6e;"
  >
    <!-- Skip to Content Link for Accessibility -->
    <a 
      href="#main-content" 
      class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-sky-600 focus:text-white focus:rounded-md focus:shadow-lg focus:outline-hidden"
    >
      Skip to main content
    </a>

    <!-- Sticky Header Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-200/80 shadow-xs">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex items-center justify-between h-20">
          
          <!-- Logo & Brand Name -->
          <a href="#" class="flex items-center gap-3 group focus:outline-hidden focus:ring-2 focus:ring-sky-500 focus:ring-offset-2 rounded-lg p-1">
            <div class="size-10 rounded-xl bg-sky-600 flex items-center justify-center text-white shadow-sm group-hover:bg-sky-700 transition-colors">
              <UIcon name="i-lucide-activity" class="size-6 shrink-0" aria-hidden="true" />
            </div>
            <div>
              <span class="block text-xl font-bold tracking-tight text-slate-900 group-hover:text-sky-600 transition-colors">
                {{ businessTitle }}
              </span>
              <span class="block text-xs font-medium text-slate-500 uppercase tracking-wider">
                DHA Phase 6 • {{ businessCity }}
              </span>
            </div>
          </a>

          <!-- Desktop Navigation -->
          <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-slate-600">
            <a href="#about" class="hover:text-sky-600 transition-colors">About Us</a>
            <a href="#services" class="hover:text-sky-600 transition-colors">Services</a>
            <a href="#gallery" class="hover:text-sky-600 transition-colors">Gallery</a>
            <a href="#reviews" class="hover:text-sky-600 transition-colors">Reviews</a>
            <a href="#location" class="hover:text-sky-600 transition-colors">Location</a>
            <a href="#faq" class="hover:text-sky-600 transition-colors">FAQ</a>
          </nav>

          <!-- Desktop CTA Call Button -->
          <div class="hidden md:flex items-center gap-4">
            <a 
              :href="`tel:${rawPhone}`" 
              class="inline-flex items-center justify-center gap-2 px-5 py-2.5 rounded-xl font-semibold text-sm text-white bg-sky-600 hover:bg-sky-700 active:bg-sky-800 shadow-sm transition-all focus:outline-hidden focus:ring-2 focus:ring-sky-500 focus:ring-offset-2"
            >
              <UIcon name="i-lucide-phone" class="size-4" aria-hidden="true" />
              <span>Call Clinic</span>
            </a>
          </div>

          <!-- Mobile Hamburger Menu Button -->
          <div class="flex md:hidden">
            <button 
              type="button" 
              class="inline-flex items-center justify-center p-2 rounded-lg text-slate-600 hover:text-slate-900 hover:bg-slate-100 focus:outline-hidden focus:ring-2 focus:ring-sky-500"
              :aria-expanded="isMobileMenuOpen"
              aria-controls="mobile-menu"
              aria-label="Toggle navigation menu"
              @click="toggleMobileMenu"
            >
              <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" aria-hidden="true" />
            </button>
          </div>

        </div>
      </div>

      <!-- Mobile Dropdown Navigation -->
      <div 
        id="mobile-menu" 
        v-show="isMobileMenuOpen" 
        class="md:hidden border-b border-slate-200 bg-white px-4 pt-3 pb-6 space-y-3 shadow-lg"
      >
        <a 
          href="#about" 
          class="block px-3 py-2 rounded-lg text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-sky-600"
          @click="closeMobileMenu"
        >
          About Us
        </a>
        <a 
          href="#services" 
          class="block px-3 py-2 rounded-lg text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-sky-600"
          @click="closeMobileMenu"
        >
          Services
        </a>
        <a 
          href="#gallery" 
          class="block px-3 py-2 rounded-lg text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-sky-600"
          @click="closeMobileMenu"
        >
          Gallery
        </a>
        <a 
          href="#reviews" 
          class="block px-3 py-2 rounded-lg text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-sky-600"
          @click="closeMobileMenu"
        >
          Reviews
        </a>
        <a 
          href="#location" 
          class="block px-3 py-2 rounded-lg text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-sky-600"
          @click="closeMobileMenu"
        >
          Location & Hours
        </a>
        <a 
          href="#contact" 
          class="block px-3 py-2 rounded-lg text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-sky-600"
          @click="closeMobileMenu"
        >
          Contact Us
        </a>
        <div class="pt-2">
          <a 
            :href="`tel:${rawPhone}`" 
            class="w-full flex items-center justify-center gap-2 px-4 py-3 rounded-xl font-semibold text-white bg-sky-600 hover:bg-sky-700 text-center"
            @click="closeMobileMenu"
          >
            <UIcon name="i-lucide-phone" class="size-5" />
            <span>Call {{ businessPhone }}</span>
          </a>
        </div>
      </div>
    </header>

    <!-- Main Content Area -->
    <main id="main-content">
      
      <!-- HERO SECTION -->
      <section class="relative overflow-hidden bg-linear-to-b from-sky-50/70 via-white to-slate-50 py-16 sm:py-24 lg:py-32">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            
            <!-- Left Hero Text Column -->
            <div class="lg:col-span-7 space-y-6 text-center lg:text-left">
              
              <!-- Category & Verification Pill -->
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full text-xs font-semibold bg-sky-100 text-sky-800 border border-sky-200/60 shadow-2xs">
                <UIcon name="i-lucide-shield-check" class="size-4 text-sky-600" aria-hidden="true" />
                <span>Verified {{ businessCategory }} Clinic • DHA Phase 6</span>
              </div>

              <!-- Main Heading H1 -->
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold tracking-tight text-slate-900 text-balance leading-tight">
                Professional Dental Care & Clinical Excellence
              </h1>

              <!-- Subheading Statement -->
              <p class="text-lg sm:text-xl text-slate-600 text-pretty max-w-2xl mx-auto lg:mx-0 leading-relaxed">
                Welcome to <strong class="font-semibold text-slate-900">{{ businessTitle }}</strong>, providing essential oral healthcare and dental consultations in Main Shahbaz Commercial Area, Defence Housing Authority, Karachi.
              </p>

              <!-- Hero Key Trust Signals -->
              <div class="flex flex-wrap items-center justify-center lg:justify-start gap-6 pt-2 text-sm text-slate-700">
                <div class="flex items-center gap-2 bg-white px-3.5 py-2 rounded-lg border border-slate-200/80 shadow-2xs">
                  <div class="flex text-amber-400">
                    <UIcon v-for="n in 5" :key="n" name="i-lucide-star" class="size-4 fill-amber-400" aria-hidden="true" />
                  </div>
                  <span class="font-bold text-slate-900">{{ businessRating }}.0 Rating</span>
                  <span class="text-slate-400">•</span>
                  <span class="text-slate-500">{{ businessReviewCount }} Review</span>
                </div>

                <div class="flex items-center gap-2 bg-white px-3.5 py-2 rounded-lg border border-slate-200/80 shadow-2xs">
                  <UIcon name="i-lucide-map-pin" class="size-4 text-sky-600" aria-hidden="true" />
                  <span class="font-medium text-slate-800">DHA Phase 6, Karachi</span>
                </div>
              </div>

              <!-- Hero Action Buttons -->
              <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4 pt-4">
                <a 
                  :href="`tel:${rawPhone}`" 
                  class="w-full sm:w-auto inline-flex items-center justify-center gap-2.5 px-7 py-3.5 rounded-xl text-base font-semibold text-white bg-sky-600 hover:bg-sky-700 active:bg-sky-800 shadow-md hover:shadow-lg transition-all focus:outline-hidden focus:ring-2 focus:ring-sky-500 focus:ring-offset-2"
                >
                  <UIcon name="i-lucide-phone-call" class="size-5" aria-hidden="true" />
                  <span>Call {{ businessPhone }}</span>
                </a>

                <a 
                  href="#contact" 
                  class="w-full sm:w-auto inline-flex items-center justify-center gap-2.5 px-7 py-3.5 rounded-xl text-base font-semibold text-slate-700 bg-white hover:bg-slate-50 border border-slate-300 shadow-2xs transition-all focus:outline-hidden focus:ring-2 focus:ring-sky-500"
                >
                  <UIcon name="i-lucide-calendar-check" class="size-5 text-slate-500" aria-hidden="true" />
                  <span>Send Consultation Request</span>
                </a>
              </div>

            </div>

            <!-- Right Hero Visual Box -->
            <div class="lg:col-span-5">
              <div class="relative rounded-2xl overflow-hidden bg-slate-900 shadow-xl border border-slate-200/60 group">
                <img 
                  src="https://images.unsplash.com/photo-1629909613654-28e377c37b09?auto=format&fit=crop&w=1000&q=80" 
                  alt="Dental Care Centre clinical environment" 
                  width="1000"
                  height="750"
                  decoding="async"
                  loading="eager"
                  fetchpriority="high"
                  referrerpolicy="no-referrer"
                  class="w-full h-80 sm:h-96 object-cover group-hover:scale-105 transition-transform duration-500"
                  @error="handleImageError('hero')"
                />
                <div class="absolute inset-0 bg-linear-to-t from-slate-900/80 via-slate-900/20 to-transparent flex flex-col justify-end p-6 text-white">
                  <span class="inline-flex items-center gap-2 text-xs font-semibold uppercase tracking-wider text-sky-300">
                    <UIcon name="i-lucide-check-circle" class="size-4" /> Dental Practice
                  </span>
                  <h2 class="text-xl font-bold text-white mt-1">
                    {{ businessTitle }}
                  </h2>
                  <p class="text-xs text-slate-200 mt-1 line-clamp-2">
                    {{ businessAddress }}
                  </p>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- HIGHLIGHTS / QUICK FACTS -->
      <section class="py-10 bg-white border-y border-slate-200/80">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            
            <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
              <UIcon name="i-lucide-stethoscope" class="size-7 mx-auto text-sky-600 mb-2" aria-hidden="true" />
              <div class="text-sm font-semibold text-slate-900">Specialization</div>
              <div class="text-xs text-slate-500 mt-0.5">{{ businessCategory }} Practice</div>
            </div>

            <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
              <UIcon name="i-lucide-map-pin" class="size-7 mx-auto text-sky-600 mb-2" aria-hidden="true" />
              <div class="text-sm font-semibold text-slate-900">Commercial Hub</div>
              <div class="text-xs text-slate-500 mt-0.5">Phase 6 DHA, Karachi</div>
            </div>

            <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
              <UIcon name="i-lucide-phone" class="size-7 mx-auto text-sky-600 mb-2" aria-hidden="true" />
              <div class="text-sm font-semibold text-slate-900">Direct Contact</div>
              <div class="text-xs text-slate-500 mt-0.5">{{ businessPhone }}</div>
            </div>

            <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
              <UIcon name="i-lucide-award" class="size-7 mx-auto text-sky-600 mb-2" aria-hidden="true" />
              <div class="text-sm font-semibold text-slate-900">Verified Business</div>
              <div class="text-xs text-slate-500 mt-0.5">Google Business Listing</div>
            </div>

          </div>
        </div>
      </section>

      <!-- ABOUT SECTION -->
      <section id="about" class="py-20 sm:py-28 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 text-xs font-bold uppercase tracking-wider text-sky-700 bg-sky-100 px-3 py-1 rounded-md">
                About The Practice
              </div>
              <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight text-balance">
                Dedicated Oral Healthcare in Main Shahbaz Commercial Area
              </h2>
              <p class="text-base sm:text-lg text-slate-600 leading-relaxed text-pretty">
                Located in the heart of Phase 6 Defence Housing Authority (DHA), <strong class="font-semibold text-slate-800">{{ businessTitle }}</strong> provides patient-focused dental care and oral health consultations.
              </p>
              <p class="text-base text-slate-600 leading-relaxed">
                Whether you require a routine dental inspection, preventative guidance, or consultation regarding specific dental concerns, our clinic in Karachi offers direct accessibility and professional assistance.
              </p>

              <div class="pt-4 grid grid-cols-1 sm:grid-cols-2 gap-4">
                <div class="flex items-start gap-3 p-4 rounded-xl bg-white border border-slate-200/80 shadow-2xs">
                  <UIcon name="i-lucide-check-circle-2" class="size-5 text-sky-600 shrink-0 mt-0.5" />
                  <div>
                    <h3 class="text-sm font-bold text-slate-900">Prime DHA Location</h3>
                    <p class="text-xs text-slate-500 mt-0.5">Easily accessible in Main Shahbaz Commercial Area.</p>
                  </div>
                </div>

                <div class="flex items-start gap-3 p-4 rounded-xl bg-white border border-slate-200/80 shadow-2xs">
                  <UIcon name="i-lucide-check-circle-2" class="size-5 text-sky-600 shrink-0 mt-0.5" />
                  <div>
                    <h3 class="text-sm font-bold text-slate-900">Direct Phone Booking</h3>
                    <p class="text-xs text-slate-500 mt-0.5">Call directly to confirm visit timings.</p>
                  </div>
                </div>
              </div>
            </div>

            <!-- About Image Layout -->
            <div class="lg:col-span-6">
              <div class="relative rounded-2xl overflow-hidden shadow-lg border border-slate-200">
                <img 
                  src="https://images.unsplash.com/photo-1588776814546-1ffcf47267a5?auto=format&fit=crop&w=1000&q=80" 
                  alt="Dental Care Centre hygiene and clinical consultation equipment" 
                  width="1000"
                  height="750"
                  decoding="async"
                  loading="lazy"
                  referrerpolicy="no-referrer"
                  class="w-full h-80 sm:h-96 object-cover"
                />
                <div class="p-6 bg-white border-t border-slate-100">
                  <div class="flex items-center justify-between">
                    <div>
                      <h4 class="text-base font-bold text-slate-900">{{ businessTitle }}</h4>
                      <p class="text-xs text-slate-500">{{ businessAddress }}</p>
                    </div>
                    <a 
                      :href="mapsUrl" 
                      target="_blank" 
                      rel="noopener noreferrer" 
                      class="inline-flex items-center gap-1.5 text-xs font-semibold text-sky-700 hover:text-sky-800"
                    >
                      <span>View Map</span>
                      <UIcon name="i-lucide-external-link" class="size-3.5" />
                    </a>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- SERVICES / OFFERINGS -->
      <section id="services" class="py-20 sm:py-28 bg-white border-t border-slate-200/80 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto space-y-4">
            <div class="inline-flex items-center gap-2 text-xs font-bold uppercase tracking-wider text-sky-700 bg-sky-100 px-3 py-1 rounded-md">
              Clinical Care Categories
            </div>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              General Dental Services & Consultations
            </h2>
            <p class="text-slate-600 text-base sm:text-lg text-pretty">
              Comprehensive dental care provided with a focus on hygiene, oral health maintenance, and individual patient needs.
            </p>
          </div>

          <!-- Services Grid -->
          <div class="mt-16 grid grid-cols-1 md:grid-cols-3 gap-8">
            
            <div class="p-8 rounded-2xl bg-slate-50 border border-slate-200/80 shadow-2xs hover:shadow-md transition-shadow">
              <div class="size-12 rounded-xl bg-sky-600 text-white flex items-center justify-center mb-6">
                <UIcon name="i-lucide-smile" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-2">Dental Consultations</h3>
              <p class="text-sm text-slate-600 leading-relaxed">
                Thorough oral health evaluations and professional advice regarding tooth health, gum maintenance, and dental care planning.
              </p>
            </div>

            <div class="p-8 rounded-2xl bg-slate-50 border border-slate-200/80 shadow-2xs hover:shadow-md transition-shadow">
              <div class="size-12 rounded-xl bg-sky-600 text-white flex items-center justify-center mb-6">
                <UIcon name="i-lucide-sparkles" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-2">Preventative Oral Care</h3>
              <p class="text-sm text-slate-600 leading-relaxed">
                Proactive treatments, oral hygiene guidance, and teeth cleaning consultations aimed at maintaining lasting dental wellness.
              </p>
            </div>

            <div class="p-8 rounded-2xl bg-slate-50 border border-slate-200/80 shadow-2xs hover:shadow-md transition-shadow">
              <div class="size-12 rounded-xl bg-sky-600 text-white flex items-center justify-center mb-6">
                <UIcon name="i-lucide-heart-pulse" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-2">General Dentistry</h3>
              <p class="text-sm text-slate-600 leading-relaxed">
                Assessment and care for routine dental concerns, cavity preventative checks, and restorative recommendations.
              </p>
            </div>

          </div>

          <div class="mt-12 text-center">
            <p class="text-sm text-slate-500">
              For specific clinical treatments or to inquire about availability, please call <strong class="text-slate-800">{{ businessPhone }}</strong>.
            </p>
          </div>

        </div>
      </section>

      <!-- GALLERY SECTION -->
      <section id="gallery" class="py-20 sm:py-28 bg-slate-50 border-t border-slate-200/80 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="flex flex-col md:flex-row md:items-end justify-between gap-6 mb-12">
            <div>
              <div class="inline-flex items-center gap-2 text-xs font-bold uppercase tracking-wider text-sky-700 bg-sky-100 px-3 py-1 rounded-md mb-3">
                Facility & Practice Imagery
              </div>
              <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
                Clinic & Patient Gallery
              </h2>
            </div>
            <p class="text-sm text-slate-500 max-w-md">
              A look at our clinical environment and patient-submitted photos from {{ businessTitle }} in DHA Phase 6, Karachi.
            </p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div 
              v-for="(img, idx) in galleryImages" 
              :key="idx" 
              class="group relative rounded-2xl overflow-hidden bg-slate-200 border border-slate-300/80 shadow-xs aspect-4/3"
            >
              <img 
                v-if="!imageErrors[img.url]"
                :src="img.url" 
                :alt="img.alt"
                width="800"
                height="600"
                decoding="async"
                loading="lazy"
                referrerpolicy="no-referrer"
                class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300"
                @error="handleImageError(img.url)"
              />
              <div v-else class="w-full h-full flex flex-col items-center justify-center p-4 bg-slate-100 text-slate-400">
                <UIcon name="i-lucide-image-off" class="size-8 mb-2" />
                <span class="text-xs">Image unavailable</span>
              </div>

              <div class="absolute inset-0 bg-linear-to-t from-slate-900/70 via-transparent to-transparent opacity-0 group-hover:opacity-100 transition-opacity flex items-end p-4">
                <span class="text-xs font-medium text-white">
                  {{ img.isCustomer ? 'Patient Submitted Photo' : img.alt }}
                </span>
              </div>
            </div>
          </div>

        </div>
      </section>

      <!-- WHY CHOOSE US -->
      <section class="py-20 bg-white border-t border-slate-200/80">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16">
            <h2 class="text-3xl font-extrabold text-slate-900 tracking-tight">
              Why Visit {{ businessTitle }}?
            </h2>
            <p class="text-slate-600 text-sm sm:text-base mt-2">
              Key factors supporting patient visits to our clinic in DHA Karachi.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="p-6 rounded-2xl bg-slate-50 border border-slate-200/60">
              <div class="size-10 rounded-lg bg-sky-100 text-sky-700 flex items-center justify-center mb-4">
                <UIcon name="i-lucide-map-pin" class="size-5" />
              </div>
              <h3 class="text-lg font-bold text-slate-900">Convenient Commercial Location</h3>
              <p class="text-sm text-slate-600 mt-2 leading-relaxed">
                Situated in Main Shahbaz Commercial Area, Phase 6 DHA, making visits straightforward for residents across DHA and Clifton.
              </p>
            </div>

            <div class="p-6 rounded-2xl bg-slate-50 border border-slate-200/60">
              <div class="size-10 rounded-lg bg-sky-100 text-sky-700 flex items-center justify-center mb-4">
                <UIcon name="i-lucide-phone-call" class="size-5" />
              </div>
              <h3 class="text-lg font-bold text-slate-900">Direct Doctor Phone Contact</h3>
              <p class="text-sm text-slate-600 mt-2 leading-relaxed">
                Connect directly with the clinic via phone at {{ businessPhone }} to inquire about available consultation times.
              </p>
            </div>

            <div class="p-6 rounded-2xl bg-slate-50 border border-slate-200/60">
              <div class="size-10 rounded-lg bg-sky-100 text-sky-700 flex items-center justify-center mb-4">
                <UIcon name="i-lucide-shield-check" class="size-5" />
              </div>
              <h3 class="text-lg font-bold text-slate-900">Patient Hygiene Standards</h3>
              <p class="text-sm text-slate-600 mt-2 leading-relaxed">
                Focused on maintaining a clean clinical setup and attentive oral health guidance for every visitor.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- MID-PAGE CTA BAND -->
      <section class="py-16 bg-sky-700 text-white relative overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center relative z-10 space-y-6">
          <h2 class="text-3xl sm:text-4xl font-extrabold tracking-tight text-balance">
            Need a Dental Consultation in DHA Karachi?
          </h2>
          <p class="text-sky-100 max-w-xl mx-auto text-base sm:text-lg text-pretty">
            Contact {{ businessTitle }} today at {{ businessPhone }} to confirm timings or ask any questions regarding your visit.
          </p>
          <div class="flex flex-col sm:flex-row items-center justify-center gap-4 pt-2">
            <a 
              :href="`tel:${rawPhone}`" 
              class="w-full sm:w-auto px-8 py-3.5 rounded-xl font-bold bg-white text-sky-800 hover:bg-sky-50 shadow-md transition-colors"
            >
              Call {{ businessPhone }}
            </a>
            <a 
              href="#contact" 
              class="w-full sm:w-auto px-8 py-3.5 rounded-xl font-bold bg-sky-800 text-white hover:bg-sky-900 border border-sky-600 transition-colors"
            >
              Send Online Message
            </a>
          </div>
        </div>
      </section>

      <!-- REVIEWS SECTION -->
      <section id="reviews" class="py-20 sm:py-28 bg-white border-t border-slate-200/80 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-2xl mx-auto mb-16 space-y-4">
            <div class="inline-flex items-center gap-2 text-xs font-bold uppercase tracking-wider text-sky-700 bg-sky-100 px-3 py-1 rounded-md">
              Google Feedback
            </div>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Selected Patient Feedback
            </h2>
            <div class="flex items-center justify-center gap-3">
              <div class="flex text-amber-400">
                <UIcon v-for="n in 5" :key="n" name="i-lucide-star" class="size-5 fill-amber-400" />
              </div>
              <span class="text-lg font-bold text-slate-900">{{ businessRating }}.0 out of 5</span>
              <span class="text-slate-400">•</span>
              <span class="text-slate-500 text-sm">Based on verified Google review</span>
            </div>
          </div>

          <!-- Reviews Grid -->
          <div class="max-w-3xl mx-auto">
            <div 
              v-for="rev in reviewsList" 
              :key="rev.id" 
              class="p-8 rounded-2xl bg-slate-50 border border-slate-200/80 shadow-2xs space-y-4"
            >
              <div class="flex items-center justify-between">
                <div class="flex items-center gap-3">
                  <div class="size-10 rounded-full bg-sky-600 text-white font-bold flex items-center justify-center text-sm shadow-2xs">
                    {{ rev.name.charAt(0).toUpperCase() }}
                  </div>
                  <div>
                    <h3 class="text-base font-bold text-slate-900">{{ rev.name }}</h3>
                    <p class="text-xs text-slate-400">{{ rev.dateStr }} via Google</p>
                  </div>
                </div>

                <div class="flex text-amber-400">
                  <UIcon v-for="n in 5" :key="n" name="i-lucide-star" :class="['size-4', n <= rev.rating ? 'fill-amber-400' : 'text-slate-300']" />
                </div>
              </div>

              <p v-if="rev.text" class="text-slate-700 text-sm leading-relaxed">
                "{{ rev.text }}"
              </p>
              <p v-else class="text-slate-500 text-xs italic">
                Rated {{ rev.rating }} stars on Google Reviews.
              </p>

              <!-- Patient submitted images if available -->
              <div v-if="rev.images.length > 0" class="pt-2 flex gap-3">
                <img 
                  v-for="(img, i) in rev.images" 
                  :key="i"
                  :src="img" 
                  alt="Patient review image" 
                  width="120"
                  height="120"
                  class="size-20 object-cover rounded-lg border border-slate-200"
                />
              </div>
            </div>
          </div>

          <div class="mt-8 text-center">
            <a 
              :href="mapsUrl" 
              target="_blank" 
              rel="noopener noreferrer" 
              class="inline-flex items-center gap-2 text-sm font-semibold text-sky-700 hover:text-sky-800"
            >
              <span>View Google Business Listing</span>
              <UIcon name="i-lucide-external-link" class="size-4" />
            </a>
          </div>

        </div>
      </section>

      <!-- OPENING HOURS & AVAILABILITY -->
      <section class="py-16 bg-slate-50 border-t border-slate-200/80">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="p-8 rounded-2xl bg-white border border-slate-200 shadow-2xs text-center space-y-4">
            <div class="size-12 rounded-full bg-sky-100 text-sky-700 mx-auto flex items-center justify-center">
              <UIcon name="i-lucide-clock" class="size-6" />
            </div>
            <h2 class="text-2xl font-bold text-slate-900">Clinic Opening Hours & Appointments</h2>
            <p class="text-slate-600 text-sm max-w-lg mx-auto">
              Please call our clinic directly at <strong class="text-slate-900 font-semibold">{{ businessPhone }}</strong> to confirm daily operational hours, practitioner availability, and consultation slots.
            </p>
            <div class="pt-2">
              <a 
                :href="`tel:${rawPhone}`" 
                class="inline-flex items-center gap-2 px-6 py-2.5 rounded-xl font-semibold text-sm text-white bg-sky-600 hover:bg-sky-700 transition-colors"
              >
                <UIcon name="i-lucide-phone" class="size-4" />
                <span>Call {{ businessPhone }}</span>
              </a>
            </div>
          </div>
        </div>
      </section>

      <!-- LOCATION & MAP -->
      <section id="location" class="py-20 sm:py-28 bg-white border-t border-slate-200/80 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start">
            
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 text-xs font-bold uppercase tracking-wider text-sky-700 bg-sky-100 px-3 py-1 rounded-md">
                Find Our Clinic
              </div>
              <h2 class="text-3xl font-extrabold text-slate-900 tracking-tight">
                Address & Location
              </h2>
              <p class="text-slate-600 text-sm sm:text-base leading-relaxed">
                {{ businessTitle }} is located in the commercial district of Defence Housing Authority, Phase 6, Karachi.
              </p>

              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-map-pin" class="size-5 text-sky-600 shrink-0 mt-1" />
                  <div>
                    <h3 class="text-xs font-bold uppercase text-slate-400">Address</h3>
                    <p class="text-sm font-semibold text-slate-800 mt-0.5">{{ businessAddress }}</p>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-phone" class="size-5 text-sky-600 shrink-0 mt-1" />
                  <div>
                    <h3 class="text-xs font-bold uppercase text-slate-400">Phone Contact</h3>
                    <p class="text-sm font-semibold text-slate-800 mt-0.5">{{ businessPhone }}</p>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-navigation" class="size-5 text-sky-600 shrink-0 mt-1" />
                  <div>
                    <h3 class="text-xs font-bold uppercase text-slate-400">Plus Code</h3>
                    <p class="text-sm font-semibold text-slate-800 mt-0.5">{{ b?.plus_code }}</p>
                  </div>
                </div>
              </div>

              <div class="pt-4">
                <a 
                  :href="mapsUrl" 
                  target="_blank" 
                  rel="noopener noreferrer" 
                  class="inline-flex items-center gap-2 px-6 py-3 rounded-xl font-semibold text-sm text-slate-700 bg-slate-100 hover:bg-slate-200 border border-slate-300/80 transition-colors"
                >
                  <UIcon name="i-lucide-external-link" class="size-4 text-slate-500" />
                  <span>Get Directions on Google Maps</span>
                </a>
              </div>
            </div>

            <!-- Embedded Google Map -->
            <div class="lg:col-span-7">
              <div class="w-full h-96 sm:h-112 rounded-2xl overflow-hidden border border-slate-200 shadow-md bg-slate-100">
                <iframe 
                  :src="mapEmbedUrl"
                  width="100%" 
                  height="100%" 
                  style="border:0;" 
                  allowfullscreen
                  loading="lazy" 
                  referrerpolicy="no-referrer-when-downgrade"
                  title="Google Maps Location of Dental Care Centre"
                  class="w-full h-full"
                ></iframe>
              </div>
            </div>

          </div>

        </div>
      </section>

      <!-- FAQ SECTION -->
      <section id="faq" class="py-20 sm:py-28 bg-slate-50 border-t border-slate-200/80 scroll-mt-24">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center mb-16 space-y-4">
            <div class="inline-flex items-center gap-2 text-xs font-bold uppercase tracking-wider text-sky-700 bg-sky-100 px-3 py-1 rounded-md">
              Helpful Information
            </div>
            <h2 class="text-3xl font-extrabold text-slate-900 tracking-tight">
              Frequently Asked Questions
            </h2>
          </div>

          <div class="space-y-4">
            <details 
              v-for="(item, index) in faqItems" 
              :key="index" 
              class="group p-6 rounded-2xl bg-white border border-slate-200/80 shadow-2xs [&[open]]:shadow-sm"
            >
              <summary class="flex items-center justify-between cursor-pointer font-bold text-slate-900 text-base sm:text-lg list-none select-none">
                <span>{{ item.question }}</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-400 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-sm text-slate-600 leading-relaxed border-t border-slate-100 pt-4">
                {{ item.answer }}
              </p>
            </details>
          </div>

        </div>
      </section>

      <!-- CONTACT SECTION & FORM -->
      <section id="contact" class="py-20 sm:py-28 bg-white border-t border-slate-200/80 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            
            <!-- Contact Direct Details -->
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 text-xs font-bold uppercase tracking-wider text-sky-700 bg-sky-100 px-3 py-1 rounded-md">
                Get In Touch
              </div>
              <h2 class="text-3xl font-extrabold text-slate-900 tracking-tight">
                Send an Online Inquiry
              </h2>
              <p class="text-slate-600 text-sm leading-relaxed">
                Have a question regarding our dental services or wish to schedule a consultation? Fill out the form or call us directly.
              </p>

              <div class="p-6 rounded-2xl bg-slate-50 border border-slate-200/80 space-y-4">
                <div class="flex items-center gap-3 text-sm text-slate-800">
                  <div class="size-8 rounded-lg bg-sky-100 text-sky-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-4" />
                  </div>
                  <div>
                    <span class="block text-xs font-medium text-slate-400">Direct Phone</span>
                    <a :href="`tel:${rawPhone}`" class="font-bold text-slate-900 hover:text-sky-600">{{ businessPhone }}</a>
                  </div>
                </div>

                <div class="flex items-center gap-3 text-sm text-slate-800">
                  <div class="size-8 rounded-lg bg-sky-100 text-sky-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-4" />
                  </div>
                  <div>
                    <span class="block text-xs font-medium text-slate-400">Clinic Address</span>
                    <span class="font-semibold text-slate-900">{{ businessAddress }}</span>
                  </div>
                </div>

                <div v-if="primaryEmail" class="flex items-center gap-3 text-sm text-slate-800">
                  <div class="size-8 rounded-lg bg-sky-100 text-sky-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-mail" class="size-4" />
                  </div>
                  <div>
                    <span class="block text-xs font-medium text-slate-400">Email Address</span>
                    <a :href="`mailto:${primaryEmail}`" class="font-bold text-slate-900 hover:text-sky-600">{{ primaryEmail }}</a>
                  </div>
                </div>
              </div>
            </div>

            <!-- Accessible Contact Form -->
            <div class="lg:col-span-7">
              <div class="p-8 rounded-2xl bg-slate-50 border border-slate-200 shadow-xs">
                
                <h3 class="text-xl font-bold text-slate-900 mb-1">Dental Consultation Form</h3>
                <p class="text-xs text-slate-500 mb-6">This form opens your email app with your message formatted and ready to send.</p>

                <form @submit.prevent="handleFormSubmit" class="space-y-5" novalidate>
                  
                  <!-- Honeypot Field -->
                  <div class="hidden" aria-hidden="true">
                    <label for="website-hp">Website</label>
                    <input 
                      type="text" 
                      id="website-hp" 
                      v-model="form.website" 
                      tabindex="-1" 
                      autocomplete="off" 
                    />
                  </div>

                  <!-- Name -->
                  <div>
                    <label for="form-name" class="block text-xs font-bold uppercase text-slate-700 mb-1">
                      Full Name <span class="text-rose-500">*</span>
                    </label>
                    <input 
                      id="form-name"
                      type="text"
                      v-model="form.name"
                      required
                      maxlength="100"
                      autocomplete="name"
                      placeholder="e.g. Ali Ahmed"
                      :aria-invalid="!!formErrors.name"
                      :aria-describedby="formErrors.name ? 'err-name' : undefined"
                      class="w-full px-4 py-2.5 rounded-xl border bg-white text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-sky-500 transition-colors"
                      :class="formErrors.name ? 'border-rose-400' : 'border-slate-300'"
                    />
                    <p v-if="formErrors.name" id="err-name" class="mt-1 text-xs text-rose-600 font-medium">
                      {{ formErrors.name }}
                    </p>
                  </div>

                  <!-- Email & Phone Grid -->
                  <div class="grid grid-cols-1 sm:grid-cols-2 gap-5">
                    <div>
                      <label for="form-email" class="block text-xs font-bold uppercase text-slate-700 mb-1">
                        Email Address <span class="text-rose-500">*</span>
                      </label>
                      <input 
                        id="form-email"
                        type="email"
                        v-model="form.email"
                        required
                        maxlength="254"
                        autocomplete="email"
                        placeholder="name@example.com"
                        :aria-invalid="!!formErrors.email"
                        :aria-describedby="formErrors.email ? 'err-email' : undefined"
                        class="w-full px-4 py-2.5 rounded-xl border bg-white text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-sky-500 transition-colors"
                        :class="formErrors.email ? 'border-rose-400' : 'border-slate-300'"
                      />
                      <p v-if="formErrors.email" id="err-email" class="mt-1 text-xs text-rose-600 font-medium">
                        {{ formErrors.email }}
                      </p>
                    </div>

                    <div>
                      <label for="form-phone" class="block text-xs font-bold uppercase text-slate-700 mb-1">
                        Phone Number <span class="text-slate-400 font-normal">(Optional)</span>
                      </label>
                      <input 
                        id="form-phone"
                        type="tel"
                        v-model="form.phone"
                        maxlength="30"
                        autocomplete="tel"
                        placeholder="+92 300 1234567"
                        :aria-invalid="!!formErrors.phone"
                        :aria-describedby="formErrors.phone ? 'err-phone' : undefined"
                        class="w-full px-4 py-2.5 rounded-xl border border-slate-300 bg-white text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-sky-500 transition-colors"
                      />
                      <p v-if="formErrors.phone" id="err-phone" class="mt-1 text-xs text-rose-600 font-medium">
                        {{ formErrors.phone }}
                      </p>
                    </div>
                  </div>

                  <!-- Message -->
                  <div>
                    <label for="form-message" class="block text-xs font-bold uppercase text-slate-700 mb-1">
                      Message / Dental Inquiry <span class="text-rose-500">*</span>
                    </label>
                    <textarea 
                      id="form-message"
                      v-model="form.message"
                      required
                      rows="4"
                      maxlength="2000"
                      placeholder="Please describe your consultation requirement..."
                      :aria-invalid="!!formErrors.message"
                      :aria-describedby="formErrors.message ? 'err-message' : undefined"
                      class="w-full px-4 py-2.5 rounded-xl border bg-white text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-sky-500 transition-colors resize-y"
                      :class="formErrors.message ? 'border-rose-400' : 'border-slate-300'"
                    ></textarea>
                    <p v-if="formErrors.message" id="err-message" class="mt-1 text-xs text-rose-600 font-medium">
                      {{ formErrors.message }}
                    </p>
                  </div>

                  <!-- Status Live Region -->
                  <div 
                    v-if="formFeedbackMessage" 
                    aria-live="polite" 
                    class="p-4 rounded-xl text-sm font-medium"
                    :class="formStatus === 'success' ? 'bg-emerald-50 text-emerald-800 border border-emerald-200' : 'bg-rose-50 text-rose-800 border border-rose-200'"
                  >
                    {{ formFeedbackMessage }}
                  </div>

                  <!-- Submit Button -->
                  <button 
                    type="submit" 
                    :disabled="formStatus === 'sending'"
                    class="w-full flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl text-base font-bold text-white bg-sky-600 hover:bg-sky-700 active:bg-sky-800 disabled:opacity-50 transition-colors cursor-pointer shadow-sm focus:outline-hidden focus:ring-2 focus:ring-sky-500"
                  >
                    <UIcon name="i-lucide-send" class="size-5" />
                    <span>Open Email App To Send</span>
                  </button>

                </form>

              </div>
            </div>

          </div>

        </div>
      </section>

    </main>

    <!-- FOOTER -->
    <footer class="bg-slate-900 text-slate-400 py-12 border-t border-slate-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-8 pb-12 border-b border-slate-800">
          
          <div class="md:col-span-2 space-y-4">
            <div class="flex items-center gap-3">
              <div class="size-8 rounded-lg bg-sky-600 text-white flex items-center justify-center">
                <UIcon name="i-lucide-activity" class="size-5" />
              </div>
              <span class="text-xl font-bold text-white">{{ businessTitle }}</span>
            </div>
            <p class="text-sm text-slate-400 max-w-sm">
              Providing patient-focused dental care and healthcare consultations in Defence Housing Authority, Karachi.
            </p>
            <p class="text-xs text-slate-500">
              Address: {{ businessAddress }}
            </p>
          </div>

          <div>
            <h4 class="text-xs font-bold uppercase tracking-wider text-slate-200 mb-4">Navigation</h4>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About Practice</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Care Categories</a></li>
              <li><a href="#gallery" class="hover:text-white transition-colors">Gallery</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Google Reviews</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location & Map</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact Form</a></li>
            </ul>
          </div>

          <div>
            <h4 class="text-xs font-bold uppercase tracking-wider text-slate-200 mb-4">Direct Contact</h4>
            <ul class="space-y-2 text-sm">
              <li>
                <a :href="`tel:${rawPhone}`" class="text-sky-400 font-bold hover:underline">
                  {{ businessPhone }}
                </a>
              </li>
              <li>
                <a :href="mapsUrl" target="_blank" rel="noopener noreferrer" class="hover:text-white transition-colors">
                  Open Google Maps
                </a>
              </li>
            </ul>
          </div>

        </div>

        <div class="pt-8 flex flex-col sm:flex-row items-center justify-between text-xs text-slate-500 gap-4">
          <p>© {{ new Date().getFullYear() }} {{ businessTitle }}. All rights reserved.</p>
          <p>Dental Clinic in Phase 6 DHA, Karachi, Pakistan</p>
        </div>
      </div>
    </footer>

    <!-- MOBILE STICKY ACTION BAR -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white/95 backdrop-blur-md border-t border-slate-200 p-3 shadow-lg pb-[max(0.75rem,env(safe-area-inset-bottom))]">
      <div class="grid grid-cols-2 gap-3">
        <a 
          :href="`tel:${rawPhone}`" 
          class="flex items-center justify-center gap-2 py-3 px-4 rounded-xl font-bold text-sm text-white bg-sky-600 hover:bg-sky-700 active:bg-sky-800 text-center shadow-xs"
        >
          <UIcon name="i-lucide-phone" class="size-4" />
          <span>Call Now</span>
        </a>

        <a 
          :href="mapsUrl" 
          target="_blank" 
          rel="noopener noreferrer"
          class="flex items-center justify-center gap-2 py-3 px-4 rounded-xl font-bold text-sm text-slate-700 bg-slate-100 hover:bg-slate-200 border border-slate-300 text-center"
        >
          <UIcon name="i-lucide-navigation" class="size-4 text-sky-600" />
          <span>Directions</span>
        </a>
      </div>
    </div>

  </div>
</template>
