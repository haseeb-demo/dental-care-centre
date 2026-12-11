<script setup lang="ts">
/**
 * Dental Care Centre - Professional Landing Page
 * Built with Nuxt 4, Nuxt UI, and Tailwind CSS v4.
 */

definePageMeta({
  colorMode: 'light'
})

// --- Data Fetching & Normalization ---

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => live.value || null)

// Helper: Clean and normalize strings
function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  return (!result || result.toLowerCase() === 'n/a') ? '' : result
}

// Helper: Safe Array
function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? value as T[] : []
}

// Helper: Safe Number
function safeNumber(value: unknown): number | null {
  if (value === null || value === undefined || value === '') return null
  const num = Number(value)
  return Number.isFinite(num) ? num : null
}

// --- SEO & Metadata ---

const businessName = computed(() => cleanString(b.value?.title) || 'Dental Care Centre')
const businessCategory = computed(() => cleanString(b.value?.category) || 'Dental Clinic')
const city = computed(() => cleanString(b.value?.complete_address?.city) || 'Karachi')
const borough = computed(() => cleanString(b.value?.complete_address?.borough) || 'Clifton')

const seoTitle = computed(() => `${businessName.value} | ${businessCategory.value} in ${city.value}`)
const seoDescription = computed(() => {
  const rating = b.value?.review_rating ? `${b.value.review_rating} star rated ` : ''
  return `Visit ${businessName.value} in ${borough.value}, ${city.value}. ${rating}Dental care services providing professional attention and high-tech treatments. Open 7 days a week.`
})

useSeoMeta({
  title: seoTitle.value,
  description: seoDescription.value,
  ogTitle: seoTitle.value,
  ogDescription: seoDescription.value,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: seoTitle.value,
  twitterDescription: seoDescription.value,
})

// Mandatory OG Image Declarations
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

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// Schema.org
useSchemaOrg([
  defineLocalBusiness({
    name: businessName.value,
    address: {
      streetAddress: b.value?.complete_address?.street,
      addressLocality: b.value?.complete_address?.city,
      postalCode: b.value?.complete_address?.postal_code,
      addressCountry: b.value?.complete_address?.country,
    },
    geo: {
      latitude: b.value?.latitude,
      longitude: b.value?.longitude || b.value?.longtitude,
    },
    telephone: b.value?.phone,
    openingHoursSpecification: Object.entries(b.value?.open_hours || {}).map(([day, times]) => ({
      dayOfWeek: day,
      opens: Array.isArray(times) ? times[0]?.split('–')[0] : '',
      closes: Array.isArray(times) ? times[0]?.split('–')[1] : '',
    }))
  })
])

// --- State & UI Logic ---

const isMenuOpen = ref(false)
const isMounted = ref(false)
const todayDay = ref('')

onMounted(() => {
  isMounted.value = true
  try {
    const formatter = new Intl.DateTimeFormat('en-US', { weekday: 'long', timeZone: b.value?.timezone || 'Asia/Karachi' })
    todayDay.value = formatter.format(new Date())
  } catch {
    todayDay.value = new Intl.DateTimeFormat('en-US', { weekday: 'long' }).format(new Date())
  }
  
  window.addEventListener('keydown', (e) => {
    if (e.key === 'Escape') isMenuOpen.value = false
  })
})

const navLinks = [
  { name: 'About', href: '#about' },
  { name: 'Services', href: '#services' },
  { name: 'Reviews', href: '#reviews' },
  { name: 'Hours', href: '#hours' },
  { name: 'Contact', href: '#contact' },
]

// --- Contact Form Logic ---

const form = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formError = ref('')

async function handleFormSubmit() {
  if (formStatus.value === 'sending') return
  
  // Honeypot check
  if (form.website) {
    formStatus.value = 'success'
    return
  }

  // Validation
  if (!form.name.trim() || !form.email.trim() || !form.message.trim()) {
    formError.value = 'Please fill in all required fields.'
    return
  }

  formStatus.value = 'sending'
  formError.value = ''

  const businessEmail = b.value?.emails?.[0] || ''
  
  const subject = encodeURIComponent(`Enquiry from ${form.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${form.name}\n` +
    `Email: ${form.email}\n` +
    `Phone: ${form.phone || 'Not provided'}\n\n` +
    `Message:\n${form.message}`
  )

  if (businessEmail) {
    window.location.href = `mailto:${businessEmail}?subject=${subject}&body=${body}`
  } else {
    // Fallback if no email is found in data
    window.location.href = `mailto:?subject=${subject}&body=${body}`
  }

  formStatus.value = 'success'
}

// --- Image Handling ---

const allImages = computed(() => {
  const imgs = safeArray<string>(b.value?.images)
  if (b.value?.thumbnail) imgs.unshift(b.value.thumbnail)
  
  // Add customer images from reviews safely
  safeArray(b.value?.user_reviews).forEach(rev => {
    if (Array.isArray(rev.Images)) {
      rev.Images.forEach(img => {
        if (typeof img === 'string') imgs.push(img)
      })
    }
  })
  
  return [...new Set(imgs)].slice(0, 9)
})

const handleImageError = (e: Event) => {
  (e.target as HTMLImageElement).style.display = 'none'
}

// --- Reviews Handling ---

const reviews = computed(() => {
  const raw = safeArray(b.value?.user_reviews)
  return raw
    .filter(r => r.Description || r.text_original)
    .slice(0, 6)
})

// --- Opening Hours Normalization ---

const hours = computed(() => b.value?.open_hours || {})
const daysOrder = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']
</script>

<template>
  <div 
    class="min-h-dvh flex flex-col font-sans text-slate-900 bg-white selection:bg-teal-100 selection:text-teal-900"
    style="
      --brand: #0d9488; 
      --brand-dark: #0f766e; 
      --brand-soft: #f0fdfa; 
      --brand-ink: #134e4a;
    "
  >
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-(--brand-ink) focus:ring-2 focus:ring-(--brand)">
      Skip to content
    </a>

    <!-- Navigation Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-100">
      <div class="max-w-7xl mx-auto px-4 h-16 md:h-20 flex items-center justify-between">
        <div class="flex items-center gap-2">
          <div class="size-10 bg-(--brand) rounded-lg flex items-center justify-center text-white shrink-0">
            <UIcon name="i-lucide-stethoscope" class="size-6" />
          </div>
          <span class="font-bold text-xl tracking-tight text-slate-900">{{ businessName }}</span>
        </div>

        <!-- Desktop Nav -->
        <nav class="hidden md:flex items-center gap-8">
          <a 
            v-for="link in navLinks" 
            :key="link.href" 
            :href="link.href"
            class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors"
          >
            {{ link.name }}
          </a>
          <UButton 
            v-if="b?.phone"
            :to="`tel:${b.phone}`"
            size="md"
            class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold rounded-full px-6 shadow-sm shadow-teal-200/50"
          >
            Book Appointment
          </UButton>
        </nav>

        <!-- Mobile Toggle -->
        <button 
          class="md:hidden p-2 text-slate-600 focus:outline-hidden"
          @click="isMenuOpen = !isMenuOpen"
          :aria-expanded="isMenuOpen"
          aria-controls="mobile-menu"
        >
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-7" />
        </button>
      </div>

      <!-- Mobile Menu Overlay -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div 
          v-if="isMenuOpen" 
          id="mobile-menu"
          class="md:hidden absolute top-full left-0 w-full bg-white border-b border-slate-200 shadow-xl"
        >
          <div class="flex flex-col p-4 gap-4">
            <a 
              v-for="link in navLinks" 
              :key="link.href" 
              :href="link.href"
              @click="isMenuOpen = false"
              class="text-lg font-medium text-slate-800 p-2 hover:bg-(--brand-soft) rounded-md transition-colors"
            >
              {{ link.name }}
            </a>
            <UButton 
              v-if="b?.phone"
              :to="`tel:${b.phone}`"
              block
              size="lg"
              class="bg-(--brand) text-white font-bold"
            >
              Call to Book
            </UButton>
          </div>
        </div>
      </Transition>
    </header>

    <main id="main-content" class="grow">
      
      <!-- Hero Section -->
      <section class="relative bg-(--brand-soft) overflow-hidden border-b border-slate-100">
        <div class="max-w-7xl mx-auto px-4 py-16 md:py-24 lg:py-32 grid md:grid-cols-2 gap-12 items-center">
          <div class="relative z-10 text-center md:text-left">
            <UBadge 
              v-if="b?.review_rating"
              variant="subtle"
              color="teal"
              class="mb-6 rounded-full px-4 py-1 text-sm font-semibold uppercase tracking-wider"
            >
              <UIcon name="i-lucide-star" class="size-4 mr-1 text-yellow-500 fill-yellow-500" />
              {{ b.review_rating }} / 5 Customer Rating
            </UBadge>
            
            <h1 class="text-4xl lg:text-6xl font-extrabold text-slate-900 tracking-tight text-balance leading-tight mb-6">
              Modern Dental Excellence in the Heart of <span class="text-(--brand-ink)">{{ city }}</span>
            </h1>
            
            <p class="text-lg md:text-xl text-slate-600 mb-10 max-w-xl mx-auto md:mx-0 text-pretty">
              Comprehensive care and professional attention from Karachi's leading dentists. High-tech sterilization and friendly hospitality.
            </p>

            <div class="flex flex-col sm:flex-row items-center gap-4 justify-center md:justify-start">
              <UButton 
                v-if="b?.phone"
                :to="`tel:${b.phone}`"
                size="xl"
                class="w-full sm:w-auto bg-(--brand) hover:bg-(--brand-dark) text-white px-8 py-4 rounded-full text-lg shadow-lg shadow-teal-200/50"
              >
                Book Appointment
              </UButton>
              <UButton 
                v-if="b?.link"
                :to="b.link"
                target="_blank"
                variant="outline"
                color="gray"
                size="xl"
                class="w-full sm:w-auto px-8 py-4 rounded-full text-lg"
              >
                Find Us on Maps
              </UButton>
            </div>
          </div>

          <div class="relative group">
            <div class="absolute inset-0 bg-teal-500/10 blur-3xl rounded-full scale-110"></div>
            <div class="relative aspect-square md:aspect-4/5 lg:aspect-square rounded-3xl overflow-hidden shadow-2xl bg-slate-200 border-8 border-white">
              <img 
                v-if="b?.thumbnail"
                :src="b.thumbnail" 
                :alt="businessName"
                class="w-full h-full object-cover transition-transform duration-700 group-hover:scale-105"
                referrerpolicy="no-referrer"
                loading="eager"
                fetchpriority="high"
                decoding="async"
                @error="handleImageError"
              />
              <div v-else class="w-full h-full flex items-center justify-center bg-slate-100">
                <UIcon name="i-lucide-stethoscope" class="size-20 text-slate-300" />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Grid -->
      <section class="max-w-7xl mx-auto px-4 -translate-y-8 md:-translate-y-12">
        <div class="grid grid-cols-2 lg:grid-cols-4 gap-4 md:gap-6">
          <div class="bg-white p-6 md:p-8 rounded-2xl shadow-md border border-slate-100 text-center">
            <UIcon name="i-lucide-clock" class="size-8 text-(--brand) mx-auto mb-4" />
            <div class="font-bold text-xl text-slate-900">7 Days</div>
            <div class="text-sm text-slate-500 font-medium uppercase tracking-wide">Open All Week</div>
          </div>
          <div class="bg-white p-6 md:p-8 rounded-2xl shadow-md border border-slate-100 text-center">
            <UIcon name="i-lucide-shield-check" class="size-8 text-(--brand) mx-auto mb-4" />
            <div class="font-bold text-xl text-slate-900">ISO 9001</div>
            <div class="text-sm text-slate-500 font-medium uppercase tracking-wide">Certified Clinic</div>
          </div>
          <div class="bg-white p-6 md:p-8 rounded-2xl shadow-md border border-slate-100 text-center">
            <UIcon name="i-lucide-cpu" class="size-8 text-(--brand) mx-auto mb-4" />
            <div class="font-bold text-xl text-slate-900">High Tech</div>
            <div class="text-sm text-slate-500 font-medium uppercase tracking-wide">Modern Equipment</div>
          </div>
          <div class="bg-white p-6 md:p-8 rounded-2xl shadow-md border border-slate-100 text-center">
            <UIcon name="i-lucide-heart-pulse" class="size-8 text-(--brand) mx-auto mb-4" />
            <div class="font-bold text-xl text-slate-900">24/7 Care</div>
            <div class="text-sm text-slate-500 font-medium uppercase tracking-wide">Emergency Support</div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="max-w-7xl mx-auto px-4 py-16 md:py-24 scroll-mt-24">
        <div class="grid md:grid-cols-2 gap-16 items-center">
          <div>
            <h2 class="text-3xl md:text-4xl font-bold text-slate-900 mb-8 leading-tight">
              A Patient-Centered Experience in <span class="text-(--brand)">{{ borough }}</span>
            </h2>
            <p class="text-lg text-slate-600 mb-6 leading-relaxed">
              At Dental Care Centre, our dentists provide proper attention and high-tech care. Customers frequently mention our professional approach and patience in answering queries, ensuring every patient feels at home.
            </p>
            <p class="text-lg text-slate-600 mb-8 leading-relaxed">
              Located in the heart of Karachi, we pride ourselves on exceptional hospitality and high-tech sterilization protocols, maintaining the highest standards of safety for our community.
            </p>
            <div class="space-y-4">
              <div v-for="benefit in ['ISO 9001 Certified Quality', 'Patient-Patient Query Focus', 'High-Tech Sterilization Standards', 'Professional & Friendly Staff']" :key="benefit" class="flex items-center gap-3">
                <UIcon name="i-lucide-check-circle-2" class="size-6 text-(--brand) shrink-0" />
                <span class="text-slate-800 font-medium">{{ benefit }}</span>
              </div>
            </div>
          </div>
          <div class="bg-(--brand-soft) rounded-3xl p-8 md:p-12 border border-teal-100 relative overflow-hidden">
            <div class="relative z-10">
              <blockquote class="text-2xl font-medium text-(--brand-ink) mb-8 italic">
                "Professional and proper attention... answer all queries patiently. Friendly staff makes you feel at home. Excellent services at affordable rates."
              </blockquote>
              <div class="flex items-center gap-4">
                <div class="size-12 bg-teal-200 rounded-full flex items-center justify-center font-bold text-teal-800">SN</div>
                <div>
                  <div class="font-bold text-slate-900">Sarah Nadeem</div>
                  <div class="text-sm text-slate-500">Google Reviewer</div>
                </div>
              </div>
            </div>
            <UIcon name="i-lucide-quote" class="absolute bottom-4 right-4 size-32 text-teal-200/30 -z-0" />
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="bg-slate-50 py-16 md:py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-3xl md:text-4xl font-bold text-slate-900 mb-6">Our Dental Services</h2>
            <p class="text-lg text-slate-600">
              Professional attention across all aspects of dental health, from routine checks to high-tech procedures.
            </p>
          </div>

          <div class="grid md:grid-cols-3 gap-8">
            <div 
              v-for="(service, idx) in [
                { title: 'Emergency Dental', desc: 'Available 7 days a week for immediate care when you need it most.', icon: 'i-lucide-ambulance' },
                { title: 'Preventative Care', desc: 'Focusing on high-tech sterilization and thorough examinations.', icon: 'i-lucide-shield' },
                { title: 'General Dentistry', desc: 'Professional treatments tailored to your unique queries and needs.', icon: 'i-lucide-smile' }
              ]" 
              :key="idx" 
              class="bg-white p-8 rounded-2xl shadow-sm hover:shadow-md transition-shadow border border-slate-100"
            >
              <div class="size-14 bg-(--brand-soft) rounded-xl flex items-center justify-center text-(--brand) mb-6">
                <UIcon :name="service.icon" class="size-8" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-4">{{ service.title }}</h3>
              <p class="text-slate-600 leading-relaxed">{{ service.desc }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery Section -->
      <section v-if="allImages.length >= 3" class="py-16 md:py-24 max-w-7xl mx-auto px-4">
        <div class="flex flex-col md:flex-row md:items-end justify-between gap-6 mb-12">
          <div>
            <h2 class="text-3xl md:text-4xl font-bold text-slate-900 mb-4">Inside the Clinic</h2>
            <p class="text-lg text-slate-600">High-tech sterilization and professional medical environment.</p>
          </div>
          <div class="text-sm font-medium text-slate-500 uppercase tracking-widest">Selected Images</div>
        </div>
        
        <div class="grid grid-cols-2 md:grid-cols-3 gap-4 lg:gap-6">
          <div 
            v-for="(img, idx) in allImages" 
            :key="idx" 
            class="group relative aspect-square md:aspect-4/3 rounded-2xl overflow-hidden bg-slate-100 shadow-sm"
            :class="idx === 0 ? 'col-span-2 md:col-span-1 md:row-span-2 md:aspect-square' : ''"
          >
            <img 
              :src="img" 
              :alt="`Dental Care Centre Gallery Image ${idx + 1}`"
              class="w-full h-full object-cover transition-transform duration-500 group-hover:scale-110"
              loading="lazy"
              referrerpolicy="no-referrer"
              decoding="async"
              @error="handleImageError"
            />
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="bg-(--brand-soft) py-16 md:py-24 scroll-mt-24 border-y border-teal-50">
        <div class="max-w-7xl mx-auto px-4">
          <div class="text-center mb-16">
            <h2 class="text-3xl md:text-4xl font-bold text-slate-900 mb-4">Patient Feedback</h2>
            <div class="flex items-center justify-center gap-1 mb-2">
              <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-6 text-yellow-500 fill-yellow-500" />
            </div>
            <p class="text-lg font-semibold text-slate-900">5.0 Perfect Rating based on {{ b?.review_count }} Reviews</p>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div 
              v-for="review in reviews" 
              :key="review.review_id"
              class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100 flex flex-col"
            >
              <div class="flex items-center gap-4 mb-6">
                <UAvatar 
                  :src="review.ProfilePicture" 
                  :alt="review.Name"
                  size="lg"
                  class="shrink-0"
                >
                  <template #fallback>{{ (review.Name || '?')[0] }}</template>
                </UAvatar>
                <div>
                  <div class="font-bold text-slate-900">{{ review.Name || 'Patient' }}</div>
                  <div class="text-xs text-slate-400 font-medium">{{ review.When }}</div>
                </div>
              </div>
              <div class="flex gap-1 mb-4">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4" :class="i <= (review.Rating || 5) ? 'text-yellow-500 fill-yellow-500' : 'text-slate-200'" />
              </div>
              <p class="text-slate-600 text-pretty leading-relaxed grow">
                "{{ review.text_original || review.Description }}"
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Hours & Location -->
      <section id="hours" class="py-16 md:py-24 max-w-7xl mx-auto px-4 scroll-mt-24">
        <div class="grid lg:grid-cols-2 gap-16">
          
          <!-- Opening Hours -->
          <div class="bg-white rounded-3xl p-8 md:p-12 shadow-md border border-slate-100">
            <h2 class="text-2xl md:text-3xl font-bold text-slate-900 mb-8 flex items-center gap-3">
              <UIcon name="i-lucide-clock" class="text-(--brand)" />
              Clinic Hours
            </h2>
            <div class="space-y-4">
              <div 
                v-for="day in daysOrder" 
                :key="day" 
                class="flex items-center justify-between py-3 border-b border-slate-50 last:border-0"
                :class="{ 'bg-(--brand-soft) px-4 -mx-4 rounded-lg font-bold text-(--brand-ink)': isMounted && todayDay === day }"
              >
                <div class="flex items-center gap-2">
                  <span class="w-24">{{ day }}</span>
                  <UBadge v-if="isMounted && todayDay === day" color="teal" variant="solid" size="xs" class="rounded-full">Today</UBadge>
                </div>
                <div v-if="hours[day]" class="text-slate-700">
                  <span v-for="(time, tIdx) in hours[day]" :key="tIdx">
                    {{ time }}
                  </span>
                </div>
                <div v-else class="text-slate-400">Closed</div>
              </div>
            </div>
            <div class="mt-8 pt-8 border-t border-slate-100">
              <div class="flex items-start gap-3 text-slate-600 bg-slate-50 p-4 rounded-xl">
                <UIcon name="i-lucide-info" class="size-5 mt-0.5 text-teal-600 shrink-0" />
                <p class="text-sm italic leading-relaxed">
                  Available for 24-hour emergencies as mentioned by patients in Karachi's heart.
                </p>
              </div>
            </div>
          </div>

          <!-- Location Details -->
          <div>
            <h2 class="text-2xl md:text-3xl font-bold text-slate-900 mb-8 flex items-center gap-3">
              <UIcon name="i-lucide-map-pin" class="text-(--brand)" />
              Find Us
            </h2>
            <div class="mb-8">
              <div class="text-xl font-bold text-slate-900 mb-2">{{ borough }}, Karachi</div>
              <p class="text-slate-600 mb-6 leading-relaxed">
                {{ b?.complete_address?.street }}، Block 9 Clifton,<br />
                Karachi, {{ b?.complete_address?.postal_code }}, Pakistan
              </p>
              <div class="flex flex-wrap gap-4">
                <UButton 
                  v-if="b?.link" 
                  :to="b.link" 
                  target="_blank"
                  icon="i-lucide-external-link"
                  class="bg-(--brand) text-white"
                >
                  Open in Google Maps
                </UButton>
                <UButton 
                  v-if="b?.phone" 
                  :to="`tel:${b.phone}`" 
                  variant="outline"
                  icon="i-lucide-phone"
                  color="teal"
                >
                  Call Clinic
                </UButton>
              </div>
            </div>

            <!-- Embed Map -->
            <div v-if="b?.latitude && (b?.longitude || b?.longtitude)" class="aspect-video w-full rounded-2xl overflow-hidden shadow-sm border border-slate-100 bg-slate-100">
              <iframe
                class="w-full h-full border-0 grayscale hover:grayscale-0 transition-[filter] duration-700"
                :src="`https://www.google.com/maps/embed/v1/place?key=REPLACE_WITH_YOUR_KEY&q=${b.latitude},${b.longitude || b.longtitude}`"
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
                v-if="false" 
              ></iframe>
              <div class="w-full h-full flex flex-col items-center justify-center p-8 text-center">
                <UIcon name="i-lucide-map-pin" class="size-12 text-slate-300 mb-4" />
                <p class="text-slate-500 font-medium mb-4">View our location in Karachi</p>
                <UButton 
                  :to="`https://www.google.com/maps?q=${b.latitude},${b.longitude || b.longtitude}`" 
                  target="_blank"
                  variant="solid" 
                  color="teal"
                >
                  View Maps
                </UButton>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="bg-slate-900 py-16 md:py-24 text-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid lg:grid-cols-2 gap-16 items-start">
            <div>
              <h2 class="text-3xl md:text-4xl font-bold mb-8">Get in Touch</h2>
              <p class="text-slate-400 text-lg mb-12 max-w-xl leading-relaxed">
                Have a question about our services or need to book a professional check-up? Our friendly staff is ready to answer your queries patiently.
              </p>

              <div class="space-y-8">
                <div class="flex items-start gap-4">
                  <div class="size-12 bg-white/10 rounded-xl flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-6 text-teal-400" />
                  </div>
                  <div>
                    <div class="text-sm text-slate-400 uppercase tracking-widest font-bold mb-1">Phone</div>
                    <a :href="`tel:${b?.phone}`" class="text-xl font-bold hover:text-teal-400 transition-colors">{{ b?.phone }}</a>
                  </div>
                </div>
                <div class="flex items-start gap-4">
                  <div class="size-12 bg-white/10 rounded-xl flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-6 text-teal-400" />
                  </div>
                  <div>
                    <div class="text-sm text-slate-400 uppercase tracking-widest font-bold mb-1">Address</div>
                    <p class="text-xl font-bold leading-tight">{{ borough }}, {{ city }}</p>
                  </div>
                </div>
                <div class="flex items-start gap-4" v-if="b?.emails?.[0]">
                  <div class="size-12 bg-white/10 rounded-xl flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-mail" class="size-6 text-teal-400" />
                  </div>
                  <div>
                    <div class="text-sm text-slate-400 uppercase tracking-widest font-bold mb-1">Email</div>
                    <a :href="`mailto:${b?.emails[0]}`" class="text-xl font-bold hover:text-teal-400 transition-colors">{{ b?.emails[0] }}</a>
                  </div>
                </div>
              </div>
            </div>

            <div class="bg-white rounded-3xl p-8 md:p-10 text-slate-900 shadow-2xl">
              <h3 class="text-2xl font-bold mb-2">Send an Enquiry</h3>
              <p class="text-slate-500 mb-8">This form opens your email app with your message ready to send.</p>
              
              <form @submit.prevent="handleFormSubmit" class="space-y-6">
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <input v-model="form.website" type="text" tabindex="-1" autocomplete="off" />
                </div>

                <div v-if="formStatus === 'success'" class="bg-teal-50 text-teal-800 p-6 rounded-2xl border border-teal-100" aria-live="polite">
                  <div class="flex gap-3">
                    <UIcon name="i-lucide-circle-check" class="size-6 shrink-0" />
                    <div>
                      <p class="font-bold text-lg mb-1">Enquiry Prepared!</p>
                      <p>Your email application should have opened. If it did not, please contact us directly at {{ b?.phone }}.</p>
                    </div>
                  </div>
                </div>

                <div v-else class="space-y-6">
                  <div class="grid md:grid-cols-2 gap-6">
                    <div class="flex flex-col gap-2">
                      <label for="name" class="text-sm font-bold text-slate-700">Name *</label>
                      <input 
                        id="name" 
                        v-model="form.name" 
                        required 
                        maxlength="100"
                        placeholder="Your full name"
                        class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:outline-hidden focus:ring-2 focus:ring-teal-500 transition-all"
                      />
                    </div>
                    <div class="flex flex-col gap-2">
                      <label for="email" class="text-sm font-bold text-slate-700">Email Address *</label>
                      <input 
                        id="email" 
                        v-model="form.email" 
                        type="email" 
                        required 
                        maxlength="254"
                        placeholder="email@example.com"
                        class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:outline-hidden focus:ring-2 focus:ring-teal-500 transition-all"
                      />
                    </div>
                  </div>

                  <div class="flex flex-col gap-2">
                    <label for="phone" class="text-sm font-bold text-slate-700">Phone Number (Optional)</label>
                    <input 
                      id="phone" 
                      v-model="form.phone" 
                      type="tel" 
                      maxlength="30"
                      placeholder="+92 XXX XXXXXXX"
                      class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:outline-hidden focus:ring-2 focus:ring-teal-500 transition-all"
                    />
                  </div>

                  <div class="flex flex-col gap-2">
                    <label for="message" class="text-sm font-bold text-slate-700">Your Message *</label>
                    <textarea 
                      id="message" 
                      v-model="form.message" 
                      required 
                      maxlength="2000"
                      rows="4"
                      placeholder="How can we help you?"
                      class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:outline-hidden focus:ring-2 focus:ring-teal-500 transition-all resize-none"
                    ></textarea>
                  </div>

                  <div v-if="formError" class="text-red-600 text-sm font-bold" aria-live="assertive">
                    {{ formError }}
                  </div>

                  <button 
                    type="submit" 
                    :disabled="formStatus === 'sending'"
                    class="w-full py-4 bg-slate-900 text-white font-bold rounded-xl hover:bg-slate-800 focus:ring-4 focus:ring-slate-300 disabled:opacity-50 transition-all text-lg flex items-center justify-center gap-2"
                  >
                    <UIcon v-if="formStatus === 'sending'" name="i-lucide-loader-2" class="size-5 animate-spin" />
                    {{ formStatus === 'sending' ? 'Preparing Email...' : 'Send Message' }}
                  </button>
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-16 md:py-24 max-w-4xl mx-auto px-4">
        <h2 class="text-3xl font-bold text-slate-900 mb-12 text-center">Frequently Asked Questions</h2>
        <div class="space-y-4">
          <details 
            v-for="(faq, idx) in [
              { q: `Where is ${businessName} located?`, a: `We are located at ${b?.complete_address?.street || 'F-28 Service Ln'} in ${borough}, ${city}.` },
              { q: 'What are your opening hours?', a: `We are open 7 days a week, typically from 11:00 AM to 8:00 PM.` },
              { q: 'Do you handle dental emergencies?', a: 'Yes, our patients highlight our ability to handle 24-hour emergencies in the heart of Karachi.' },
              { q: 'Are you ISO certified?', a: 'Yes, Dental Care Centre is an ISO 9001 certified dental clinic.' }
            ]" 
            :key="idx"
            class="group bg-white border border-slate-200 rounded-2xl overflow-hidden"
          >
            <summary class="flex items-center justify-between p-6 cursor-pointer font-bold text-slate-800 list-none">
              {{ faq.q }}
              <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180" />
            </summary>
            <div class="px-6 pb-6 text-slate-600 leading-relaxed">
              {{ faq.a }}
            </div>
          </details>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-50 border-t border-slate-200 py-12 md:py-16">
      <div class="max-w-7xl mx-auto px-4 grid md:grid-cols-2 lg:grid-cols-4 gap-12 text-slate-600">
        <div class="lg:col-span-2">
          <div class="flex items-center gap-2 mb-6">
            <div class="size-8 bg-(--brand) rounded-lg flex items-center justify-center text-white">
              <UIcon name="i-lucide-stethoscope" class="size-5" />
            </div>
            <span class="font-bold text-lg text-slate-900">{{ businessName }}</span>
          </div>
          <p class="max-w-md text-pretty mb-8 leading-relaxed">
            A state of the art dental facility in Karachi providing professional attention and patiently answering all patient queries. 7-day service with emergency care.
          </p>
          <div class="flex items-center gap-4">
            <UButton v-if="b?.phone" :to="`tel:${b.phone}`" icon="i-lucide-phone" variant="ghost" color="gray" />
            <UButton v-if="b?.link" :to="b.link" target="_blank" icon="i-lucide-map" variant="ghost" color="gray" />
          </div>
        </div>
        
        <div>
          <h4 class="font-bold text-slate-900 mb-6 uppercase tracking-wider text-sm">Quick Links</h4>
          <ul class="space-y-4 font-medium">
            <li v-for="link in navLinks" :key="link.href">
              <a :href="link.href" class="hover:text-(--brand) transition-colors">{{ link.name }}</a>
            </li>
          </ul>
        </div>

        <div>
          <h4 class="font-bold text-slate-900 mb-6 uppercase tracking-wider text-sm">Location</h4>
          <p class="mb-2 font-bold text-slate-800">{{ city }}</p>
          <p class="text-sm leading-loose">
            {{ b?.complete_address?.street }}<br />
            {{ borough }}<br />
            {{ city }}, {{ b?.complete_address?.postal_code }}
          </p>
        </div>
      </div>
      <div class="max-w-7xl mx-auto px-4 mt-16 pt-8 border-t border-slate-200 text-center text-sm font-medium text-slate-400">
        &copy; {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 w-full z-50 p-4 bg-white/80 backdrop-blur-xl border-t border-slate-200 pb-[calc(1rem+env(safe-area-inset-bottom))]">
      <div class="flex gap-4">
        <UButton 
          v-if="b?.phone"
          :to="`tel:${b.phone}`"
          block
          size="xl"
          class="grow bg-(--brand) text-white font-bold h-14"
        >
          <UIcon name="i-lucide-phone-call" class="mr-2" />
          Call Now
        </UButton>
        <UButton 
          v-if="b?.link"
          :to="b.link"
          target="_blank"
          block
          size="xl"
          color="gray"
          variant="outline"
          class="grow font-bold h-14 bg-white"
        >
          <UIcon name="i-lucide-map" class="mr-2" />
          Directions
        </UButton>
      </div>
    </div>
  </div>
</template>

<style>
/* Custom selection and font tweaks if needed */
:root {
  color-scheme: light;
}

/* Ensure smooth scrolling even if JavaScript is disabled */
html {
  scroll-behavior: smooth;
}

/* Hide scrollbar for mobile menu if scrolling is needed */
#mobile-menu {
  max-height: calc(100vh - 80px);
  overflow-y: auto;
}
</style>
