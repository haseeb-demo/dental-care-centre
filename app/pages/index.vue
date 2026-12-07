<script setup lang="ts">
import { ref, computed, onMounted, onBeforeUnmount } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const EMBEDDED_DATA = {
  longitude: 67.0310889,
  input_id: "d57fb3b8-c0ff-47a4-b401-4da2c7591b0d",
  link: "https://www.google.com/maps/place/Dental+Care+Centre/data=!4m7!3m6!1s0x3eb33ff6b16558db:0xf28e8e7670b2bfd5!8m2!3d24.8674391!4d67.0310889!16s%2Fg%2F11g19qf6z_!19sChIJ21hlsfY_sz4R1b-ycHaOjvI?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMi4wIJJjKgBIAVAD&rclk=1",
  cid: "17478063843219521493",
  title: "Dental Care Centre",
  categories: ["Dental clinic"],
  category: "Dental clinic",
  address: "V28J+XCG Dental Care Centre, Unnamed Road, Central Jacob Lines Karachi, Pakistan",
  open_hours: {
    Friday: ["10 AM–10 PM"],
    Monday: ["10 AM–10 PM"],
    Saturday: ["10 AM–10 PM"],
    Sunday: ["Closed"],
    Thursday: ["10 AM–10 PM"],
    Tuesday: ["10 AM–10 PM"],
    Wednesday: ["3–5 PM"]
  },
  popular_times: {},
  web_site: "",
  phone: "+92 331 2009020",
  plus_code: "",
  review_count: 1,
  review_rating: 5,
  reviews_per_rating: {
    "1": 0,
    "2": 0,
    "3": 0,
    "4": 0,
    "5": 1
  },
  latitude: 24.8674391,
  longtitude: 67.0310889,
  status: "",
  description: "",
  reviews_link: "",
  thumbnail: "",
  timezone: "Asia/Karachi",
  price_range: "",
  data_id: "0x3eb33ff6b16558db:0xf28e8e7670b2bfd5",
  street_view_url: "",
  place_id: "ChIJ21hlsfY_sz4R1b-ycHaOjvI",
  images: [],
  reservations: null,
  order_online: null,
  menu: { link: "", source: "" },
  complete_address: {
    borough: "Central Jacob Lines",
    street: "V28J+XCG, Unnamed Road",
    city: "Karachi",
    postal_code: "",
    state: "",
    country: "PK"
  },
  credit_cards_accepted: null,
  about: null,
  user_reviews: [
    {
      Name: "ovais ahmed",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocJqVDUSxn__l18WjBRY_mvWge-WLW0xIcZE2Fpo3ny0IfooKg=s120-c-rp-mo-ba12-br100",
      Rating: 5,
      Description: "",
      Images: null,
      When: "8 years ago",
      review_id: "ChdDSUhNMG9nS0VJQ0FnSUN3cXByS25RRRAB",
      source: "Google",
      rating_scale: 5,
      rating_float: 5,
      author_url: "https://www.google.com/maps/contrib/115969779099486847711/reviews?hl=en-US",
      published_at: "2018-07-16T07:20:19.346Z"
    }
  ],
  user_reviews_extended: null,
  emails: null
}

const { data: liveData } = await useFetch('/api/info.json', {
  default: () => null
}).catch(() => ({ data: ref(null) }))

const b = computed(() => {
  if (liveData.value && typeof liveData.value === 'object' && Object.keys(liveData.value).length > 0) {
    return liveData.value
  }
  return EMBEDDED_DATA
})

function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const trimmed = val.trim().replace(/\s+/g, ' ')
  if (!trimmed || trimmed.toLowerCase() === 'n/a') return ''
  return trimmed
}

function safeArray<T = unknown>(val: unknown): T[] {
  return Array.isArray(val) ? (val as T[]) : []
}

function safeNumber(val: unknown): number | null {
  if (val === null || val === undefined || val === '') return null
  const num = Number(val)
  return Number.isFinite(num) ? num : null
}

const title = computed(() => cleanString(b.value?.title) || 'Dental Care Centre')
const category = computed(() => cleanString(b.value?.category) || 'Dental Clinic')
const city = computed(() => cleanString(b.value?.complete_address?.city) || 'Karachi')
const borough = computed(() => cleanString(b.value?.complete_address?.borough) || 'Central Jacob Lines')
const phone = computed(() => cleanString(b.value?.phone))
const rawAddress = computed(() => cleanString(b.value?.address))
const mapsLink = computed(() => {
  const link = cleanString(b.value?.link)
  if (link && (link.startsWith('http://') || link.startsWith('https://'))) {
    return link
  }
  const lat = safeNumber(b.value?.latitude)
  const lng = safeNumber(b.value?.longitude ?? b.value?.longtitude)
  if (lat !== null && lng !== null) {
    return `https://www.google.com/maps?q=${lat},${lng}`
  }
  if (rawAddress.value) {
    return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(rawAddress.value)}`
  }
  return ''
})

const rating = computed(() => safeNumber(b.value?.review_rating) ?? 5)
const reviewCount = computed(() => safeNumber(b.value?.review_count) ?? 1)

const pageTitle = computed(() => {
  const loc = city.value ? ` in ${city.value}` : ''
  return `${title.value} | ${category.value}${loc}`
})

const metaDescription = computed(() => {
  const desc = cleanString(b.value?.description)
  if (desc) return desc.slice(0, 155)
  return `${title.value} is a premier ${category.value.toLowerCase()} located in ${borough.value ? borough.value + ', ' : ''}${city.value}, offering professional oral health and dental care services.`
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSeoMeta({
  title: pageTitle.value,
  description: metaDescription.value,
  ogTitle: pageTitle.value,
  ogDescription: metaDescription.value,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: pageTitle.value,
  twitterDescription: metaDescription.value
})

defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630
  }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800
  }
)

const lat = computed(() => safeNumber(b.value?.latitude))
const lng = computed(() => safeNumber(b.value?.longitude ?? b.value?.longtitude))

const mapEmbedUrl = computed(() => {
  if (lat.value !== null && lng.value !== null) {
    return `https://maps.google.com/maps?q=${lat.value},${lng.value}&z=16&output=embed`
  }
  if (rawAddress.value) {
    return `https://maps.google.com/maps?q=${encodeURIComponent(rawAddress.value)}&output=embed`
  }
  return ''
})

useSchemaOrg([
  defineLocalBusiness({
    '@type': 'Dentist',
    name: title.value,
    description: metaDescription.value,
    telephone: phone.value || undefined,
    url: mapsLink.value || undefined,
    address: {
      '@type': 'PostalAddress',
      streetAddress: cleanString(b.value?.complete_address?.street) || undefined,
      addressLocality: city.value || undefined,
      addressRegion: cleanString(b.value?.complete_address?.state) || undefined,
      postalCode: cleanString(b.value?.complete_address?.postal_code) || undefined,
      addressCountry: cleanString(b.value?.complete_address?.country) || 'PK'
    },
    geo: lat.value !== null && lng.value !== null ? {
      '@type': 'GeoCoordinates',
      latitude: lat.value,
      longitude: lng.value
    } : undefined,
    aggregateRating: reviewCount.value > 0 ? {
      '@type': 'AggregateRating',
      ratingValue: rating.value,
      reviewCount: reviewCount.value
    } : undefined
  })
])

const isMobileMenuOpen = ref(false)

function toggleMobileMenu() {
  isMobileMenuOpen.value = !isMobileMenuOpen.value
}

function closeMobileMenu() {
  isMobileMenuOpen.value = false
}

function handleKeydown(e: KeyboardEvent) {
  if (e.key === 'Escape' && isMobileMenuOpen.value) {
    closeMobileMenu()
  }
}

const currentDayName = ref<string | null>(null)

onMounted(() => {
  window.addEventListener('keydown', handleKeydown)
  try {
    const tz = cleanString(b.value?.timezone) || 'Asia/Karachi'
    const formatter = new Intl.DateTimeFormat('en-US', { weekday: 'long', timeZone: tz })
    currentDayName.value = formatter.format(new Date())
  } catch {
    currentDayName.value = new Intl.DateTimeFormat('en-US', { weekday: 'long' }).format(new Date())
  }
})

onBeforeUnmount(() => {
  window.removeEventListener('keydown', handleKeydown)
})

const daysOrder = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']

const normalizedHours = computed(() => {
  const hoursObj = b.value?.open_hours
  if (!hoursObj || typeof hoursObj !== 'object') return []

  return daysOrder.map(day => {
    const rawVal = hoursObj[day as keyof typeof hoursObj]
    let schedule = 'Closed'
    if (Array.isArray(rawVal) && rawVal.length > 0) {
      const joined = rawVal.map(v => cleanString(v)).filter(Boolean).join(', ')
      if (joined) schedule = joined
    } else if (typeof rawVal === 'string') {
      const cleaned = cleanString(rawVal)
      if (cleaned) schedule = cleaned
    }
    return {
      day,
      schedule,
      isToday: currentDayName.value?.toLowerCase() === day.toLowerCase()
    }
  })
})

const todaySchedule = computed(() => {
  if (!currentDayName.value) return null
  const found = normalizedHours.value.find(h => h.isToday)
  return found ? found.schedule : null
})

const servicesList = [
  {
    icon: 'i-lucide-stethoscope',
    title: 'General Dental Consultations',
    desc: 'Comprehensive oral examinations, diagnostic evaluations, and personalized treatment plans tailored to your long-term oral health.'
  },
  {
    icon: 'i-lucide-sparkles',
    title: 'Preventive Dental Care',
    desc: 'Routine cleaning, plaque removal, fluoride treatments, and oral hygiene instruction to maintain strong teeth and healthy gums.'
  },
  {
    icon: 'i-lucide-shield-check',
    title: 'Restorative Treatments',
    desc: 'Professional cavity fillings, restorative procedures, and tooth preservation techniques designed for durability and comfort.'
  },
  {
    icon: 'i-lucide-activity',
    title: 'Urgent Dental Care',
    desc: 'Prompt diagnostic attention for sudden toothache, minor oral discomfort, and pressing dental concerns during clinic hours.'
  }
]

const faqItems = [
  {
    q: `What are the operating hours for ${title.value}?`,
    a: `${title.value} is open Monday, Tuesday, Thursday, Friday, and Saturday from 10:00 AM to 10:00 PM. On Wednesday, clinic hours are 3:00 PM to 5:00 PM. The clinic is closed on Sunday.`
  },
  {
    q: 'Where is the clinic located in Karachi?',
    a: `We are conveniently located in ${borough.value}, Karachi (Address: ${rawAddress.value || 'Central Jacob Lines, Karachi'}).`
  },
  {
    q: 'How can I schedule an appointment or contact the clinic?',
    a: `You can call us directly at ${phone.value || 'our official phone number'} or use the online enquiry form below to send us a direct message.`
  },
  {
    q: 'What should I bring to my first visit?',
    a: 'Please bring any previous dental records or X-rays if available, along with a valid photo ID and details of any current medication.'
  },
  {
    q: 'Do you offer evening appointments?',
    a: 'Yes, on Mondays, Tuesdays, Thursdays, Fridays, and Saturdays we are open until 10:00 PM for your convenience.'
  }
]

useSchemaOrg([
  {
    '@type': 'FAQPage',
    mainEntity: faqItems.map(item => ({
      '@type': 'Question',
      name: item.q,
      acceptedAnswer: {
        '@type': 'Answer',
        text: item.a
      }
    }))
  }
])

const formState = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: ''
})

const formErrors = ref<Record<string, string>>({})
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formFeedbackMessage = ref('')

function validateForm() {
  const errors: Record<string, string> = {}
  const name = formState.value.name.trim()
  const email = formState.value.email.trim()
  const message = formState.value.message.trim()

  if (!name) {
    errors.name = 'Please enter your full name.'
  } else if (name.length > 100) {
    errors.name = 'Name cannot exceed 100 characters.'
  }

  if (!email) {
    errors.email = 'Please enter your email address.'
  } else if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email)) {
    errors.email = 'Please enter a valid email address.'
  } else if (email.length > 254) {
    errors.email = 'Email address is too long.'
  }

  if (formState.value.phone.trim().length > 30) {
    errors.phone = 'Phone number cannot exceed 30 characters.'
  }

  if (!message) {
    errors.message = 'Please enter your enquiry or message.'
  } else if (message.length > 2000) {
    errors.message = 'Message cannot exceed 2000 characters.'
  }

  formErrors.value = errors
  return Object.keys(errors).length === 0
}

function handleFormSubmit() {
  if (formState.value.website) {
    formStatus.value = 'success'
    formFeedbackMessage.value = 'Thank you for your message! We will review it shortly.'
    return
  }

  if (!validateForm()) {
    formStatus.value = 'error'
    formFeedbackMessage.value = 'Please correct the errors in the form before submitting.'
    return
  }

  formStatus.value = 'sending'

  const recipientEmail = cleanString(b.value?.emails?.[0]) || ''
  const subject = `Enquiry from ${formState.value.name.trim()} via website`
  
  let body = `Name: ${formState.value.name.trim()}\n`
  body += `Email: ${formState.value.email.trim()}\n`
  if (formState.value.phone.trim()) {
    body += `Phone: ${formState.value.phone.trim()}\n`
  }
  body += `\nMessage:\n${formState.value.message.trim()}\n`

  const mailtoUrl = `mailto:${encodeURIComponent(recipientEmail)}?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(body)}`

  try {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
    formFeedbackMessage.value = recipientEmail
      ? `Your email application should have opened with your message ready to send. If it did not open automatically, please send your enquiry directly to ${recipientEmail}.`
      : `Your email application should have opened. If it did not open, please call us directly at ${phone.value || 'our clinic number'}.`
  } catch {
    formStatus.value = 'error'
    formFeedbackMessage.value = `Unable to launch your email app automatically. Please call us directly at ${phone.value || 'our main number'}.`
  }
}
</script>

<template>
  <div
    class="min-h-dvh bg-slate-50 text-slate-800 font-sans antialiased selection:bg-teal-100 selection:text-teal-900"
    style="
      --brand: #0d9488;
      --brand-dark: #0f766e;
      --brand-soft: #f0fdf4;
      --brand-ink: #115e59;
    "
  >
    <!-- Skip to content link -->
    <a
      href="#main-content"
      class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-teal-700 focus:text-white focus:rounded-md focus:shadow-lg focus:outline-hidden"
    >
      Skip to main content
    </a>

    <!-- Top Announcement Bar -->
    <div v-if="todaySchedule" class="bg-teal-900 text-teal-100 text-xs py-2 px-4 text-center font-medium border-b border-teal-800">
      <div class="max-w-7xl mx-auto flex items-center justify-center gap-2">
        <UIcon name="i-lucide-clock" class="size-3.5 text-teal-300 shrink-0" aria-hidden="true" />
        <span>Today's Hours ({{ currentDayName }}): <strong class="text-white">{{ todaySchedule }}</strong></span>
      </div>
    </div>

    <!-- Sticky Header & Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-xs border-b border-slate-200/80 shadow-xs transition-colors">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex items-center justify-between h-20">
          <!-- Logo / Business Name -->
          <a href="#" class="flex items-center gap-3 group focus:outline-hidden focus:ring-2 focus:ring-teal-600 rounded-lg p-1">
            <div class="size-11 rounded-xl bg-(--brand) text-white flex items-center justify-center shadow-md group-hover:bg-(--brand-dark) transition-colors shrink-0">
              <UIcon name="i-lucide-smile" class="size-6" aria-hidden="true" />
            </div>
            <div>
              <span class="block text-xl font-bold tracking-tight text-slate-900 group-hover:text-(--brand-ink) transition-colors">
                {{ title }}
              </span>
              <span class="block text-xs font-medium text-slate-500 uppercase tracking-wider">
                {{ category }} • {{ city }}
              </span>
            </div>
          </a>

          <!-- Desktop Navigation -->
          <nav class="hidden md:flex items-center gap-1 lg:gap-2" aria-label="Main Navigation">
            <a href="#about" class="px-3 py-2 text-sm font-medium text-slate-600 hover:text-teal-700 rounded-md hover:bg-slate-100 transition-colors">About</a>
            <a href="#services" class="px-3 py-2 text-sm font-medium text-slate-600 hover:text-teal-700 rounded-md hover:bg-slate-100 transition-colors">Services</a>
            <a href="#hours" class="px-3 py-2 text-sm font-medium text-slate-600 hover:text-teal-700 rounded-md hover:bg-slate-100 transition-colors">Hours</a>
            <a href="#location" class="px-3 py-2 text-sm font-medium text-slate-600 hover:text-teal-700 rounded-md hover:bg-slate-100 transition-colors">Location</a>
            <a href="#faq" class="px-3 py-2 text-sm font-medium text-slate-600 hover:text-teal-700 rounded-md hover:bg-slate-100 transition-colors">FAQ</a>
            <a href="#contact" class="px-3 py-2 text-sm font-medium text-slate-600 hover:text-teal-700 rounded-md hover:bg-slate-100 transition-colors">Contact</a>
          </nav>

          <!-- Desktop Action CTA -->
          <div class="hidden md:flex items-center gap-3">
            <a
              v-if="phone"
              :href="`tel:${phone.replace(/\s+/g, '')}`"
              class="inline-flex items-center gap-2 px-4 py-2.5 rounded-lg text-sm font-semibold bg-(--brand) text-white hover:bg-(--brand-dark) shadow-xs transition-colors focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:ring-offset-2"
            >
              <UIcon name="i-lucide-phone" class="size-4 shrink-0" aria-hidden="true" />
              <span>Call {{ phone }}</span>
            </a>
            <a
              v-else
              href="#contact"
              class="inline-flex items-center gap-2 px-4 py-2.5 rounded-lg text-sm font-semibold bg-(--brand) text-white hover:bg-(--brand-dark) shadow-xs transition-colors"
            >
              <span>Book Appointment</span>
            </a>
          </div>

          <!-- Mobile Hamburger Button -->
          <button
            type="button"
            class="md:hidden inline-flex items-center justify-center p-2 rounded-lg text-slate-600 hover:text-slate-900 hover:bg-slate-100 focus:outline-hidden focus:ring-2 focus:ring-teal-600"
            :aria-expanded="isMobileMenuOpen"
            aria-controls="mobile-menu"
            aria-label="Toggle navigation menu"
            @click="toggleMobileMenu"
          >
            <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" aria-hidden="true" />
          </button>
        </div>
      </div>

      <!-- Mobile Navigation Drawer -->
      <div
        id="mobile-menu"
        v-show="isMobileMenuOpen"
        class="md:hidden border-b border-slate-200 bg-white px-4 pt-2 pb-6 space-y-2 shadow-lg"
      >
        <a
          href="#about"
          class="block px-3 py-2.5 rounded-lg text-base font-medium text-slate-700 hover:bg-slate-100 hover:text-teal-700"
          @click="closeMobileMenu"
        >About Us</a>
        <a
          href="#services"
          class="block px-3 py-2.5 rounded-lg text-base font-medium text-slate-700 hover:bg-slate-100 hover:text-teal-700"
          @click="closeMobileMenu"
        >Services</a>
        <a
          href="#hours"
          class="block px-3 py-2.5 rounded-lg text-base font-medium text-slate-700 hover:bg-slate-100 hover:text-teal-700"
          @click="closeMobileMenu"
        >Opening Hours</a>
        <a
          href="#location"
          class="block px-3 py-2.5 rounded-lg text-base font-medium text-slate-700 hover:bg-slate-100 hover:text-teal-700"
          @click="closeMobileMenu"
        >Location & Directions</a>
        <a
          href="#faq"
          class="block px-3 py-2.5 rounded-lg text-base font-medium text-slate-700 hover:bg-slate-100 hover:text-teal-700"
          @click="closeMobileMenu"
        >Frequently Asked Questions</a>
        <a
          href="#contact"
          class="block px-3 py-2.5 rounded-lg text-base font-medium text-slate-700 hover:bg-slate-100 hover:text-teal-700"
          @click="closeMobileMenu"
        >Contact Us</a>

        <div class="pt-4 border-t border-slate-100 flex flex-col gap-2">
          <a
            v-if="phone"
            :href="`tel:${phone.replace(/\s+/g, '')}`"
            class="flex items-center justify-center gap-2 w-full py-3 px-4 rounded-lg bg-(--brand) text-white font-semibold text-center shadow-xs"
            @click="closeMobileMenu"
          >
            <UIcon name="i-lucide-phone" class="size-5" aria-hidden="true" />
            <span>Call {{ phone }}</span>
          </a>
          <a
            v-if="mapsLink"
            :href="mapsLink"
            target="_blank"
            rel="noopener noreferrer"
            class="flex items-center justify-center gap-2 w-full py-3 px-4 rounded-lg bg-slate-100 text-slate-800 font-medium text-center"
            @click="closeMobileMenu"
          >
            <UIcon name="i-lucide-map-pin" class="size-5 text-teal-600" aria-hidden="true" />
            <span>Get Directions</span>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- HERO SECTION -->
      <section class="relative bg-gradient-to-b from-teal-50/70 via-white to-slate-50 pt-12 pb-16 md:pt-20 md:pb-28 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <!-- Left Hero Content -->
            <div class="lg:col-span-7 space-y-6 text-left">
              <!-- Rating Pill -->
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-teal-100/80 border border-teal-200/80 text-teal-900 text-sm font-semibold">
                <div class="flex items-center text-amber-500">
                  <UIcon name="i-lucide-star" class="size-4 fill-current" aria-hidden="true" />
                </div>
                <span>{{ rating.toFixed(1) }} Star Rated {{ category }}</span>
                <span class="text-teal-400">•</span>
                <span class="text-teal-800 font-normal">{{ borough }}, {{ city }}</span>
              </div>

              <!-- Main Heading H1 -->
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold text-slate-900 tracking-tight leading-tight text-balance">
                Professional & Caring Dental Care at <span class="text-(--brand-ink)">{{ title }}</span>
              </h1>

              <!-- Subheading -->
              <p class="text-lg sm:text-xl text-slate-600 leading-relaxed max-w-2xl text-pretty">
                Dedicated to providing gentle, reliable, and high-quality oral healthcare services for patients in {{ borough }} and across {{ city }}. Your comfort and dental health are our top priorities.
              </p>

              <!-- Key Attributes Grid -->
              <div class="grid grid-cols-2 sm:grid-cols-3 gap-3 pt-2">
                <div class="flex items-center gap-2 text-slate-700 text-sm font-medium">
                  <UIcon name="i-lucide-check-circle-2" class="size-5 text-teal-600 shrink-0" aria-hidden="true" />
                  <span>Evening Hours</span>
                </div>
                <div class="flex items-center gap-2 text-slate-700 text-sm font-medium">
                  <UIcon name="i-lucide-check-circle-2" class="size-5 text-teal-600 shrink-0" aria-hidden="true" />
                  <span>Experienced Care</span>
                </div>
                <div class="flex items-center gap-2 text-slate-700 text-sm font-medium">
                  <UIcon name="i-lucide-check-circle-2" class="size-5 text-teal-600 shrink-0" aria-hidden="true" />
                  <span>Central Location</span>
                </div>
              </div>

              <!-- Hero CTAs -->
              <div class="pt-4 flex flex-col sm:flex-row items-stretch sm:items-center gap-4">
                <a
                  v-if="phone"
                  :href="`tel:${phone.replace(/\s+/g, '')}`"
                  class="inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl text-base font-bold bg-(--brand) text-white hover:bg-(--brand-dark) shadow-md hover:shadow-lg transition-all focus:outline-hidden focus:ring-2 focus:ring-teal-600"
                >
                  <UIcon name="i-lucide-phone-call" class="size-5" aria-hidden="true" />
                  <span>Call Us: {{ phone }}</span>
                </a>
                <a
                  href="#contact"
                  class="inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl text-base font-bold bg-white text-slate-800 border border-slate-300 hover:bg-slate-50 shadow-xs transition-all focus:outline-hidden focus:ring-2 focus:ring-slate-400"
                >
                  <UIcon name="i-lucide-calendar" class="size-5 text-teal-600" aria-hidden="true" />
                  <span>Book Consultation</span>
                </a>
              </div>
            </div>

            <!-- Right Hero Card / Visual Element -->
            <div class="lg:col-span-5">
              <div class="bg-white rounded-3xl p-6 sm:p-8 shadow-xl border border-slate-100 space-y-6 relative">
                <div class="absolute -top-3 -right-3 bg-teal-600 text-white p-3 rounded-2xl shadow-md">
                  <UIcon name="i-lucide-shield-heart" class="size-8" aria-hidden="true" />
                </div>

                <div class="space-y-2">
                  <span class="text-xs font-bold text-teal-700 uppercase tracking-wider">Clinical Excellence</span>
                  <h2 class="text-2xl font-bold text-slate-900">Patient-Centered Oral Care</h2>
                  <p class="text-sm text-slate-600 leading-relaxed">
                    We focus on creating a calm, hygienic, and comforting environment for all your dental needs.
                  </p>
                </div>

                <!-- Quick Fact Cards -->
                <div class="space-y-3 pt-2">
                  <div class="p-3.5 rounded-xl bg-slate-50 border border-slate-100 flex items-start gap-3">
                    <div class="p-2 rounded-lg bg-teal-100 text-teal-800 shrink-0">
                      <UIcon name="i-lucide-map-pin" class="size-5" aria-hidden="true" />
                    </div>
                    <div>
                      <span class="block text-xs font-semibold text-slate-500">Clinic Location</span>
                      <span class="text-sm font-medium text-slate-800 block leading-tight">{{ borough }}, {{ city }}</span>
                    </div>
                  </div>

                  <div class="p-3.5 rounded-xl bg-slate-50 border border-slate-100 flex items-start gap-3">
                    <div class="p-2 rounded-lg bg-teal-100 text-teal-800 shrink-0">
                      <UIcon name="i-lucide-clock" class="size-5" aria-hidden="true" />
                    </div>
                    <div>
                      <span class="block text-xs font-semibold text-slate-500">Mon - Sat Schedule</span>
                      <span class="text-sm font-medium text-slate-800 block leading-tight">10:00 AM – 10:00 PM (Wed: 3–5 PM)</span>
                    </div>
                  </div>

                  <div class="p-3.5 rounded-xl bg-slate-50 border border-slate-100 flex items-start gap-3">
                    <div class="p-2 rounded-lg bg-teal-100 text-teal-800 shrink-0">
                      <UIcon name="i-lucide-star" class="size-5" aria-hidden="true" />
                    </div>
                    <div>
                      <span class="block text-xs font-semibold text-slate-500">Patient Satisfaction</span>
                      <span class="text-sm font-medium text-slate-800 block leading-tight">5.0 Star Rating (Google Verified)</span>
                    </div>
                  </div>
                </div>

                <div class="pt-2">
                  <a
                    href="#contact"
                    class="block text-center w-full py-3 px-4 rounded-xl bg-teal-50 hover:bg-teal-100 text-teal-900 font-semibold text-sm transition-colors"
                  >
                    Send Direct Message &rarr;
                  </a>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- HIGHLIGHTS / STATS BAR -->
      <section class="bg-teal-900 text-white py-8 border-y border-teal-800">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="p-3">
              <span class="block text-3xl font-extrabold text-teal-300">5.0 / 5.0</span>
              <span class="text-xs uppercase tracking-wider text-teal-100 mt-1 block">Google Rating</span>
            </div>
            <div class="p-3">
              <span class="block text-3xl font-extrabold text-teal-300">6 Days</span>
              <span class="text-xs uppercase tracking-wider text-teal-100 mt-1 block">Weekly Availability</span>
            </div>
            <div class="p-3">
              <span class="block text-3xl font-extrabold text-teal-300">10 PM</span>
              <span class="text-xs uppercase tracking-wider text-teal-100 mt-1 block">Late Evening Hours</span>
            </div>
            <div class="p-3">
              <span class="block text-3xl font-extrabold text-teal-300">Karachi</span>
              <span class="text-xs uppercase tracking-wider text-teal-100 mt-1 block">Central Location</span>
            </div>
          </div>
        </div>
      </section>

      <!-- ABOUT SECTION -->
      <section id="about" class="py-16 md:py-24 bg-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <!-- Graphic Illustration Box -->
            <div class="lg:col-span-5 order-2 lg:order-1">
              <div class="bg-gradient-to-br from-teal-50 to-slate-100 rounded-3xl p-8 border border-slate-200/80 shadow-sm relative overflow-hidden">
                <div class="space-y-6">
                  <div class="size-16 rounded-2xl bg-teal-600 text-white flex items-center justify-center shadow-md">
                    <UIcon name="i-lucide-heart-handshake" class="size-8" aria-hidden="true" />
                  </div>
                  <h3 class="text-2xl font-bold text-slate-900">Your Health, Our Commitment</h3>
                  <p class="text-slate-600 text-sm leading-relaxed">
                    At {{ title }}, we believe that high-quality dental care should be accessible, comforting, and personalized for every member of the family.
                  </p>
                  <ul class="space-y-3 pt-2">
                    <li class="flex items-center gap-3 text-slate-700 text-sm font-medium">
                      <div class="size-6 rounded-full bg-teal-100 text-teal-800 flex items-center justify-center shrink-0">
                        <UIcon name="i-lucide-check" class="size-4" aria-hidden="true" />
                      </div>
                      <span>Clean and hygienic clinical standards</span>
                    </li>
                    <li class="flex items-center gap-3 text-slate-700 text-sm font-medium">
                      <div class="size-6 rounded-full bg-teal-100 text-teal-800 flex items-center justify-center shrink-0">
                        <UIcon name="i-lucide-check" class="size-4" aria-hidden="true" />
                      </div>
                      <span>Attentive & courteous patient care</span>
                    </li>
                    <li class="flex items-center gap-3 text-slate-700 text-sm font-medium">
                      <div class="size-6 rounded-full bg-teal-100 text-teal-800 flex items-center justify-center shrink-0">
                        <UIcon name="i-lucide-check" class="size-4" aria-hidden="true" />
                      </div>
                      <span>Flexible appointment timings</span>
                    </li>
                  </ul>
                </div>
              </div>
            </div>

            <!-- About Text Content -->
            <div class="lg:col-span-7 order-1 lg:order-2 space-y-6">
              <div>
                <span class="text-xs font-bold text-teal-700 uppercase tracking-widest">About Our Practice</span>
                <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 mt-2 tracking-tight">
                  Welcome to {{ title }}
                </h2>
              </div>

              <p class="text-base sm:text-lg text-slate-600 leading-relaxed">
                Situated in {{ borough }}, {{ title }} provides comprehensive dental care services for residents of {{ city }}. Whether you require routine preventive checkups, consultation for oral discomfort, or specialized treatments, our practice is dedicated to delivering professional care in a supportive environment.
              </p>

              <p class="text-slate-600 leading-relaxed">
                We prioritize patient comfort and clear communication, helping you understand your treatment options so you can make informed decisions about your oral health. With convenient late-evening opening hours up to 10:00 PM on most weekdays and Saturdays, scheduling a visit around your work or family commitments is seamless.
              </p>

              <div class="pt-4 flex flex-wrap gap-4">
                <a
                  href="#services"
                  class="inline-flex items-center gap-2 px-5 py-3 rounded-lg bg-slate-900 text-white font-semibold text-sm hover:bg-slate-800 transition-colors"
                >
                  <span>Explore Our Services</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4" aria-hidden="true" />
                </a>
                <a
                  href="#location"
                  class="inline-flex items-center gap-2 px-5 py-3 rounded-lg bg-slate-100 text-slate-800 font-semibold text-sm hover:bg-slate-200 transition-colors"
                >
                  <UIcon name="i-lucide-map-pin" class="size-4 text-teal-600" aria-hidden="true" />
                  <span>View Location</span>
                </a>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- SERVICES SECTION -->
      <section id="services" class="py-16 md:py-24 bg-slate-50 border-t border-slate-200/60 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto space-y-4">
            <span class="text-xs font-bold text-teal-700 uppercase tracking-widest">What We Provide</span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Our Dental Healthcare Services
            </h2>
            <p class="text-slate-600 text-base sm:text-lg">
              Comprehensive oral healthcare treatments provided with precision, care, and focus on long-term dental wellness.
            </p>
          </div>

          <!-- Services Grid -->
          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6 mt-12">
            <div
              v-for="(service, idx) in servicesList"
              :key="idx"
              class="bg-white rounded-2xl p-6 border border-slate-200/80 shadow-xs hover:shadow-md hover:border-teal-300 transition-all flex flex-col justify-between"
            >
              <div class="space-y-4">
                <div class="size-12 rounded-xl bg-teal-50 text-teal-800 flex items-center justify-center">
                  <UIcon :name="service.icon" class="size-6" aria-hidden="true" />
                </div>
                <h3 class="text-xl font-bold text-slate-900">{{ service.title }}</h3>
                <p class="text-sm text-slate-600 leading-relaxed">{{ service.desc }}</p>
              </div>

              <div class="pt-6 border-t border-slate-100 mt-6">
                <a href="#contact" class="inline-flex items-center gap-1.5 text-xs font-bold text-teal-700 hover:text-teal-900 uppercase tracking-wider">
                  <span>Enquire Now</span>
                  <UIcon name="i-lucide-chevron-right" class="size-3.5" aria-hidden="true" />
                </a>
              </div>
            </div>
          </div>

          <!-- Additional Services Callout -->
          <div class="mt-12 bg-teal-900 text-white rounded-2xl p-8 text-center sm:text-left flex flex-col sm:flex-row items-center justify-between gap-6">
            <div class="space-y-2 max-w-2xl">
              <h3 class="text-xl font-bold">Need a specific dental consultation?</h3>
              <p class="text-teal-100 text-sm">
                Get in touch with {{ title }} to discuss your specific oral health concerns with our dental team.
              </p>
            </div>
            <a
              v-if="phone"
              :href="`tel:${phone.replace(/\s+/g, '')}`"
              class="shrink-0 px-6 py-3 rounded-xl bg-white text-teal-900 font-bold text-sm hover:bg-teal-50 shadow-xs transition-colors"
            >
              Call {{ phone }}
            </a>
          </div>

        </div>
      </section>

      <!-- WHY CHOOSE US -->
      <section class="py-16 md:py-24 bg-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <span class="text-xs font-bold text-teal-700 uppercase tracking-widest">Why Choose Us</span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Patient-First Dental Care in {{ city }}
            </h2>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="p-6 rounded-2xl bg-slate-50 border border-slate-100 space-y-3">
              <div class="size-10 rounded-lg bg-teal-100 text-teal-800 flex items-center justify-center font-bold text-lg">
                1
              </div>
              <h3 class="text-lg font-bold text-slate-900">Verified 5.0 Star Feedback</h3>
              <p class="text-sm text-slate-600 leading-relaxed">
                Our commitment to patient comfort and quality care is reflected in our 5.0 star patient review rating.
              </p>
            </div>

            <div class="p-6 rounded-2xl bg-slate-50 border border-slate-100 space-y-3">
              <div class="size-10 rounded-lg bg-teal-100 text-teal-800 flex items-center justify-center font-bold text-lg">
                2
              </div>
              <h3 class="text-lg font-bold text-slate-900">Convenient Evening Hours</h3>
              <p class="text-sm text-slate-600 leading-relaxed">
                Open until 10:00 PM on most weekdays and Saturdays, allowing you to visit after work or school commitments.
              </p>
            </div>

            <div class="p-6 rounded-2xl bg-slate-50 border border-slate-100 space-y-3">
              <div class="size-10 rounded-lg bg-teal-100 text-teal-800 flex items-center justify-center font-bold text-lg">
                3
              </div>
              <h3 class="text-lg font-bold text-slate-900">Central & Accessible</h3>
              <p class="text-sm text-slate-600 leading-relaxed">
                Located in {{ borough }}, Karachi, providing convenient access for residents across the surrounding neighborhoods.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- REVIEWS SUMMARY SECTION -->
      <section id="reviews" class="py-16 md:py-24 bg-slate-50 border-t border-slate-200/60 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto bg-white rounded-3xl p-8 sm:p-12 border border-slate-200 shadow-sm text-center space-y-6">
            
            <div class="inline-flex items-center justify-center size-16 rounded-full bg-amber-50 text-amber-500 mb-2">
              <UIcon name="i-lucide-star" class="size-8 fill-current" aria-hidden="true" />
            </div>

            <h2 class="text-3xl font-extrabold text-slate-900">
              Verified 5.0 Star Patient Rating
            </h2>

            <div class="flex items-center justify-center gap-1 text-amber-400">
              <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-6 fill-current" aria-hidden="true" />
            </div>

            <p class="text-slate-600 text-base max-w-xl mx-auto leading-relaxed">
              {{ title }} maintains a 5.0 out of 5 star rating from patient feedback on Google Maps. We treat every patient with care, patience, and dedication.
            </p>

            <div v-if="mapsLink" class="pt-2">
              <a
                :href="mapsLink"
                target="_blank"
                rel="noopener noreferrer"
                class="inline-flex items-center gap-2 px-6 py-3 rounded-xl bg-slate-900 text-white text-sm font-semibold hover:bg-slate-800 transition-colors"
              >
                <UIcon name="i-lucide-external-link" class="size-4" aria-hidden="true" />
                <span>View Google Listing</span>
              </a>
            </div>
          </div>
        </div>
      </section>

      <!-- OPENING HOURS SECTION -->
      <section id="hours" class="py-16 md:py-24 bg-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-5 space-y-6">
              <span class="text-xs font-bold text-teal-700 uppercase tracking-widest">Operating Schedule</span>
              <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
                Clinic Opening Hours
              </h2>
              <p class="text-slate-600 leading-relaxed">
                We offer flexible schedule options for your convenience. Please review our weekly hours below or call ahead to verify appointment availability.
              </p>

              <div v-if="phone" class="p-4 rounded-xl bg-teal-50 border border-teal-100 flex items-center gap-3">
                <UIcon name="i-lucide-phone" class="size-6 text-teal-700 shrink-0" aria-hidden="true" />
                <div>
                  <span class="block text-xs font-bold text-teal-800 uppercase">Questions about timings?</span>
                  <a :href="`tel:${phone.replace(/\s+/g, '')}`" class="text-sm font-bold text-teal-900 hover:underline">
                    Call {{ phone }}
                  </a>
                </div>
              </div>
            </div>

            <!-- Schedule Card -->
            <div class="lg:col-span-7">
              <div class="bg-slate-50 rounded-2xl p-6 sm:p-8 border border-slate-200/80 shadow-xs">
                <h3 class="text-lg font-bold text-slate-900 mb-6 flex items-center gap-2">
                  <UIcon name="i-lucide-calendar-days" class="size-5 text-teal-600" aria-hidden="true" />
                  <span>Weekly Schedule ({{ b?.timezone || 'Asia/Karachi' }})</span>
                </h3>

                <ul class="divide-y divide-slate-200/80" role="list">
                  <li
                    v-for="item in normalizedHours"
                    :key="item.day"
                    class="py-3.5 px-3 flex items-center justify-between rounded-lg transition-colors"
                    :class="item.isToday ? 'bg-teal-100/70 font-semibold text-teal-900' : 'hover:bg-slate-100/50 text-slate-700'"
                  >
                    <div class="flex items-center gap-2">
                      <span class="text-sm">{{ item.day }}</span>
                      <span v-if="item.isToday" class="px-2 py-0.5 rounded-full text-xs font-bold bg-teal-700 text-white">
                        Today
                      </span>
                    </div>
                    <span
                      class="text-sm font-medium"
                      :class="item.schedule === 'Closed' ? 'text-rose-600 font-bold' : 'text-slate-900'"
                    >
                      {{ item.schedule }}
                    </span>
                  </li>
                </ul>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- LOCATION & MAP SECTION -->
      <section id="location" class="py-16 md:py-24 bg-slate-50 border-t border-slate-200/60 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-12">
            <span class="text-xs font-bold text-teal-700 uppercase tracking-widest">Find Our Clinic</span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Location & Directions
            </h2>
            <p v-if="rawAddress" class="text-slate-600 text-base sm:text-lg">
              {{ rawAddress }}
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-start">
            <!-- Address Details Card -->
            <div class="lg:col-span-5 bg-white rounded-2xl p-6 sm:p-8 border border-slate-200 shadow-xs space-y-6">
              <h3 class="text-xl font-bold text-slate-900">Clinic Address</h3>

              <div class="space-y-4">
                <div class="flex items-start gap-3">
                  <div class="p-2.5 rounded-lg bg-teal-50 text-teal-800 shrink-0 mt-1">
                    <UIcon name="i-lucide-map-pin" class="size-5" aria-hidden="true" />
                  </div>
                  <div>
                    <span class="block text-xs font-bold text-slate-400 uppercase">Address</span>
                    <span class="text-sm font-medium text-slate-800 block mt-0.5 leading-relaxed">
                      {{ rawAddress || 'Central Jacob Lines, Karachi, Pakistan' }}
                    </span>
                  </div>
                </div>

                <div v-if="phone" class="flex items-start gap-3">
                  <div class="p-2.5 rounded-lg bg-teal-50 text-teal-800 shrink-0 mt-1">
                    <UIcon name="i-lucide-phone" class="size-5" aria-hidden="true" />
                  </div>
                  <div>
                    <span class="block text-xs font-bold text-slate-400 uppercase">Telephone</span>
                    <a :href="`tel:${phone.replace(/\s+/g, '')}`" class="text-sm font-semibold text-teal-700 hover:underline block mt-0.5">
                      {{ phone }}
                    </a>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <div class="p-2.5 rounded-lg bg-teal-50 text-teal-800 shrink-0 mt-1">
                    <UIcon name="i-lucide-building-2" class="size-5" aria-hidden="true" />
                  </div>
                  <div>
                    <span class="block text-xs font-bold text-slate-400 uppercase">Borough / Area</span>
                    <span class="text-sm font-medium text-slate-800 block mt-0.5">
                      {{ borough }}, {{ city }}
                    </span>
                  </div>
                </div>
              </div>

              <div v-if="mapsLink" class="pt-4 border-t border-slate-100">
                <a
                  :href="mapsLink"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="flex items-center justify-center gap-2 w-full py-3 px-4 rounded-xl bg-(--brand) text-white font-semibold text-sm hover:bg-(--brand-dark) transition-colors shadow-xs"
                >
                  <UIcon name="i-lucide-navigation" class="size-4" aria-hidden="true" />
                  <span>Get Directions on Google Maps</span>
                </a>
              </div>
            </div>

            <!-- Map Iframe Container -->
            <div class="lg:col-span-7 bg-white rounded-2xl overflow-hidden border border-slate-200 shadow-xs h-[400px] relative">
              <iframe
                v-if="mapEmbedUrl"
                :src="mapEmbedUrl"
                width="100%"
                height="100%"
                style="border:0;"
                allowfullscreen="false"
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
                title="Dental Care Centre Map Location"
                class="w-full h-full"
              ></iframe>
              <div v-else class="w-full h-full flex flex-col items-center justify-center p-8 text-center bg-slate-100 text-slate-500 space-y-3">
                <UIcon name="i-lucide-map-pin-off" class="size-10 text-slate-400" aria-hidden="true" />
                <p class="text-sm font-medium">Map preview unavailable</p>
                <a v-if="mapsLink" :href="mapsLink" target="_blank" rel="noopener noreferrer" class="text-xs text-teal-700 font-bold hover:underline">
                  Open Google Maps
                </a>
              </div>
            </div>
          </div>

        </div>
      </section>

      <!-- FAQ SECTION -->
      <section id="faq" class="py-16 md:py-24 bg-white scroll-mt-20">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-12">
            <span class="text-xs font-bold text-teal-700 uppercase tracking-widest">Common Questions</span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Frequently Asked Questions
            </h2>
          </div>

          <div class="space-y-4">
            <details
              v-for="(faq, idx) in faqItems"
              :key="idx"
              class="group bg-slate-50 rounded-2xl p-6 border border-slate-200/80 [&_summary::-webkit-details-marker]:hidden"
            >
              <summary class="flex items-center justify-between cursor-pointer focus:outline-hidden focus:ring-2 focus:ring-teal-600 rounded-lg">
                <h3 class="text-base sm:text-lg font-bold text-slate-900 pr-4">
                  {{ faq.q }}
                </h3>
                <div class="size-8 rounded-full bg-white border border-slate-200 flex items-center justify-center shrink-0 group-open:rotate-180 transition-transform">
                  <UIcon name="i-lucide-chevron-down" class="size-4 text-slate-600" aria-hidden="true" />
                </div>
              </summary>
              <p class="mt-4 text-sm sm:text-base text-slate-600 leading-relaxed border-t border-slate-200/60 pt-4">
                {{ faq.a }}
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- CONTACT SECTION & FORM -->
      <section id="contact" class="py-16 md:py-24 bg-slate-900 text-white scroll-mt-20 relative">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            
            <!-- Contact Info Sidebar -->
            <div class="lg:col-span-5 space-y-8">
              <div class="space-y-4">
                <span class="text-xs font-bold text-teal-400 uppercase tracking-widest">Get In Touch</span>
                <h2 class="text-3xl sm:text-4xl font-extrabold text-white tracking-tight">
                  Contact {{ title }}
                </h2>
                <p class="text-slate-300 text-base leading-relaxed">
                  Have a question about our dental services or need to schedule a consultation? Reach out to us via phone or submit an enquiry using the form.
                </p>
              </div>

              <div class="space-y-6">
                <div v-if="phone" class="flex items-start gap-4">
                  <div class="size-12 rounded-xl bg-teal-800 text-teal-300 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-6" aria-hidden="true" />
                  </div>
                  <div>
                    <span class="block text-xs font-semibold text-slate-400 uppercase">Phone Number</span>
                    <a :href="`tel:${phone.replace(/\s+/g, '')}`" class="text-lg font-bold text-white hover:text-teal-300 transition-colors">
                      {{ phone }}
                    </a>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-12 rounded-xl bg-teal-800 text-teal-300 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-6" aria-hidden="true" />
                  </div>
                  <div>
                    <span class="block text-xs font-semibold text-slate-400 uppercase">Address</span>
                    <span class="text-sm font-medium text-slate-200 block mt-0.5 leading-relaxed">
                      {{ rawAddress || 'Central Jacob Lines, Karachi, Pakistan' }}
                    </span>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-12 rounded-xl bg-teal-800 text-teal-300 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-clock" class="size-6" aria-hidden="true" />
                  </div>
                  <div>
                    <span class="block text-xs font-semibold text-slate-400 uppercase">Opening Hours</span>
                    <span class="text-sm font-medium text-slate-200 block mt-0.5">
                      Mon - Sat: 10:00 AM – 10:00 PM (Wed: 3–5 PM)<br>
                      Sunday: Closed
                    </span>
                  </div>
                </div>
              </div>
            </div>

            <!-- Contact Form Box -->
            <div class="lg:col-span-7">
              <div class="bg-white text-slate-900 rounded-3xl p-6 sm:p-10 shadow-2xl">
                <h3 class="text-2xl font-bold text-slate-900 mb-2">Send an Enquiry</h3>
                <p class="text-sm text-slate-600 mb-6">
                  Fill out your details below. Submitting this form prepares a message in your device's email application.
                </p>

                <!-- Feedback banner -->
                <div
                  v-if="formFeedbackMessage"
                  class="mb-6 p-4 rounded-xl text-sm"
                  :class="formStatus === 'success' ? 'bg-emerald-50 text-emerald-900 border border-emerald-200' : 'bg-rose-50 text-rose-900 border border-rose-200'"
                  aria-live="polite"
                >
                  {{ formFeedbackMessage }}
                </div>

                <form @submit.prevent="handleFormSubmit" novalidate class="space-y-5">
                  <!-- Honeypot -->
                  <div class="hidden" aria-hidden="true">
                    <label for="website-hp">Website</label>
                    <input
                      id="website-hp"
                      v-model="formState.website"
                      type="text"
                      name="website"
                      tabindex="-1"
                      autocomplete="off"
                    />
                  </div>

                  <!-- Name -->
                  <div>
                    <label for="name" class="block text-sm font-semibold text-slate-700 mb-1.5">
                      Full Name <span class="text-rose-500">*</span>
                    </label>
                    <input
                      id="name"
                      v-model="formState.name"
                      type="text"
                      name="name"
                      autocomplete="name"
                      maxlength="100"
                      required
                      class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:border-teal-600 text-slate-900 text-sm"
                      :aria-invalid="!!formErrors.name"
                      :aria-describedby="formErrors.name ? 'name-error' : undefined"
                    />
                    <p v-if="formErrors.name" id="name-error" class="mt-1 text-xs text-rose-600 font-medium">
                      {{ formErrors.name }}
                    </p>
                  </div>

                  <!-- Email & Phone Grid -->
                  <div class="grid grid-cols-1 sm:grid-cols-2 gap-5">
                    <div>
                      <label for="email" class="block text-sm font-semibold text-slate-700 mb-1.5">
                        Email Address <span class="text-rose-500">*</span>
                      </label>
                      <input
                        id="email"
                        v-model="formState.email"
                        type="email"
                        name="email"
                        autocomplete="email"
                        maxlength="254"
                        required
                        class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:border-teal-600 text-slate-900 text-sm"
                        :aria-invalid="!!formErrors.email"
                        :aria-describedby="formErrors.email ? 'email-error' : undefined"
                      />
                      <p v-if="formErrors.email" id="email-error" class="mt-1 text-xs text-rose-600 font-medium">
                        {{ formErrors.email }}
                      </p>
                    </div>

                    <div>
                      <label for="phone-input" class="block text-sm font-semibold text-slate-700 mb-1.5">
                        Phone Number <span class="text-slate-400 font-normal">(Optional)</span>
                      </label>
                      <input
                        id="phone-input"
                        v-model="formState.phone"
                        type="tel"
                        name="tel"
                        autocomplete="tel"
                        maxlength="30"
                        class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:border-teal-600 text-slate-900 text-sm"
                        :aria-invalid="!!formErrors.phone"
                        :aria-describedby="formErrors.phone ? 'phone-error' : undefined"
                      />
                      <p v-if="formErrors.phone" id="phone-error" class="mt-1 text-xs text-rose-600 font-medium">
                        {{ formErrors.phone }}
                      </p>
                    </div>
                  </div>

                  <!-- Message -->
                  <div>
                    <label for="message" class="block text-sm font-semibold text-slate-700 mb-1.5">
                      Your Message <span class="text-rose-500">*</span>
                    </label>
                    <textarea
                      id="message"
                      v-model="formState.message"
                      name="message"
                      rows="4"
                      maxlength="2000"
                      required
                      class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:border-teal-600 text-slate-900 text-sm resize-y"
                      :aria-invalid="!!formErrors.message"
                      :aria-describedby="formErrors.message ? 'message-error' : undefined"
                    ></textarea>
                    <p v-if="formErrors.message" id="message-error" class="mt-1 text-xs text-rose-600 font-medium">
                      {{ formErrors.message }}
                    </p>
                  </div>

                  <p class="text-xs text-slate-500">
                    This form opens your email app with your message ready to send.
                  </p>

                  <!-- Submit button -->
                  <button
                    type="submit"
                    :disabled="formStatus === 'sending'"
                    class="w-full py-4 px-6 rounded-xl bg-(--brand) text-white font-bold text-base hover:bg-(--brand-dark) transition-colors shadow-md disabled:opacity-50 min-h-[44px] cursor-pointer"
                  >
                    <span v-if="formStatus === 'sending'">Preparing Email...</span>
                    <span v-else>Prepare Email Message</span>
                  </button>
                </form>
              </div>
            </div>

          </div>

        </div>
      </section>
    </main>

    <!-- FOOTER -->
    <footer class="bg-slate-950 text-slate-400 py-12 border-t border-slate-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-8">
        
        <div class="grid grid-cols-1 md:grid-cols-4 gap-8 pb-8 border-b border-slate-800">
          
          <!-- Col 1: Brand -->
          <div class="md:col-span-2 space-y-4">
            <div class="flex items-center gap-3">
              <div class="size-9 rounded-lg bg-teal-600 text-white flex items-center justify-center">
                <UIcon name="i-lucide-smile" class="size-5" aria-hidden="true" />
              </div>
              <span class="text-xl font-bold text-white">{{ title }}</span>
            </div>
            <p class="text-sm text-slate-400 leading-relaxed max-w-sm">
              Dedicated oral healthcare clinic providing professional dental services, preventative care, and patient consultations in {{ borough }}, {{ city }}.
            </p>
          </div>

          <!-- Col 2: Navigation -->
          <div class="space-y-3">
            <h4 class="text-xs font-bold text-slate-200 uppercase tracking-wider">Quick Links</h4>
            <ul class="space-y-2 text-sm" role="list">
              <li><a href="#about" class="hover:text-white transition-colors">About Us</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Opening Hours</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
              <li><a href="#faq" class="hover:text-white transition-colors">FAQ</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <!-- Col 3: Contact Summary -->
          <div class="space-y-3">
            <h4 class="text-xs font-bold text-slate-200 uppercase tracking-wider">Contact Info</h4>
            <p v-if="phone" class="text-sm">
              Phone: <a :href="`tel:${phone.replace(/\s+/g, '')}`" class="text-teal-400 hover:underline">{{ phone }}</a>
            </p>
            <p class="text-sm leading-relaxed">
              {{ rawAddress || 'Central Jacob Lines, Karachi, Pakistan' }}
            </p>
          </div>

        </div>

        <div class="flex flex-col sm:flex-row items-center justify-between text-xs text-slate-500 gap-4">
          <p>&copy; {{ new Date().getFullYear() }} {{ title }}. All rights reserved.</p>
          <p>{{ category }} in {{ city }}, Pakistan</p>
        </div>

      </div>
    </footer>

    <!-- MOBILE STICKY ACTION BAR -->
    <div class="md:hidden fixed bottom-0 inset-x-0 z-30 bg-white/95 backdrop-blur-xs border-t border-slate-200 p-3 shadow-lg pb-[calc(0.75rem+env(safe-area-inset-bottom))]">
      <div class="grid grid-cols-2 gap-3">
        <a
          v-if="phone"
          :href="`tel:${phone.replace(/\s+/g, '')}`"
          class="flex items-center justify-center gap-2 py-3 px-4 rounded-xl bg-(--brand) text-white text-sm font-bold shadow-xs min-h-[44px]"
        >
          <UIcon name="i-lucide-phone" class="size-4" aria-hidden="true" />
          <span>Call Now</span>
        </a>
        <a
          v-if="mapsLink"
          :href="mapsLink"
          target="_blank"
          rel="noopener noreferrer"
          class="flex items-center justify-center gap-2 py-3 px-4 rounded-xl bg-slate-900 text-white text-sm font-bold shadow-xs min-h-[44px]"
        >
          <UIcon name="i-lucide-navigation" class="size-4 text-teal-400" aria-hidden="true" />
          <span>Directions</span>
        </a>
      </div>
    </div>
  </div>
</template>
