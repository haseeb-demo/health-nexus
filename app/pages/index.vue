<script setup lang="ts">
/**
 * Health Nexus - Professional Dental Clinic Landing Page
 * Built with Nuxt 4, Tailwind CSS v4, and Nuxt UI
 */

import { computed, ref, onMounted } from 'vue'
import { 
  useFetch, 
  useSeoMeta, 
  useHead, 
  useSchemaOrg, 
  definePageMeta, 
  defineOgImage,
  defineLocalBusiness,
  defineWebPage,
  defineWebSite
} from '#imports'

// Page Meta
definePageMeta({
  colorMode: 'light'
})

// Types for Business Data
interface BusinessData {
  title?: string
  category?: string
  categories?: string[]
  address?: string
  phone?: string
  web_site?: string
  review_rating?: number
  review_count?: number
  thumbnail?: string
  images?: string[]
  latitude?: number
  longitude?: number
  longtitude?: number
  timezone?: string
  complete_address?: {
    street?: string
    city?: string
    postal_code?: string
    country?: string
    borough?: string
  }
  open_hours?: Record<string, string[]>
  user_reviews?: Array<{
    review_id: string
    Name?: string
    Rating?: number
    Description?: string
    text_original?: string
    Images?: string[]
    published_at?: string
    ProfilePicture?: string
  }>
  about?: Array<{
    name: string
    options: Array<{ name: string, enabled: boolean }>
  }>
}

// Data Fetching
const { data: rawData } = await useFetch<BusinessData>('/api/info.json', {
  default: () => null
})

const b = computed(() => rawData.value)

// Helper: Clean and format strings
const clean = (val: unknown): string => {
  if (typeof val !== 'string') return ''
  const trimmed = val.trim().replace(/\s+/g, ' ')
  return trimmed.toLowerCase() === 'n/a' ? '' : trimmed
}

// Helper: Safe Arrays
const safeArr = <T>(arr: unknown): T[] => Array.isArray(arr) ? arr as T[] : []

// State
const isMenuOpen = ref(false)
const currentDay = ref<string | null>(null)
const mounted = ref(false)

// Form State
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

onMounted(() => {
  mounted.value = true
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  currentDay.value = days[new Date().getDay()]
})

// Computed: Branding & Logic
const businessName = computed(() => clean(b.value?.title) || 'Health Nexus')
const primaryCategory = computed(() => clean(b.value?.category) || 'Dental Clinic')
const phoneNumber = computed(() => clean(b.value?.phone))
const displayAddress = computed(() => clean(b.value?.address))

const rating = computed(() => b.value?.review_rating || 0)
const reviewCount = computed(() => b.value?.review_count || 0)

const accentColor = '#0d9488' // Teal 600 - Trustworthy Healthcare

const reviews = computed(() => {
  const all = safeArr<any>(b.value?.user_reviews)
  // Deduplicate and filter for text content
  const seen = new Set()
  return all.filter(r => {
    if (!r.review_id || seen.has(r.review_id)) return false
    seen.add(r.review_id)
    return clean(r.text_original || r.Description).length > 10
  }).slice(0, 6)
})

const galleryImages = computed(() => {
  const imgs = new Set<string>()
  if (b.value?.thumbnail) imgs.add(b.value.thumbnail)
  safeArr<string>(b.value?.images).forEach(i => imgs.add(i))
  reviews.value.forEach(r => {
    safeArr<string>(r.Images).forEach(i => imgs.add(i))
  })
  return Array.from(imgs).slice(0, 9)
})

// Navigation Items
const navLinks = computed(() => {
  const links = [
    { name: 'About', href: '#about' },
    { name: 'Services', href: '#services' }
  ]
  if (reviews.value.length > 0) links.push({ name: 'Reviews', href: '#reviews' })
  links.push({ name: 'Location', href: '#location' })
  links.push({ name: 'Contact', href: '#contact' })
  return links
})

// SEO & Metadata
const seoTitle = computed(() => `${businessName.value} | ${primaryCategory.value} in Islamabad`)
const seoDesc = computed(() => `Health Nexus is a top-rated ${primaryCategory.value} in I-8 Markaz, Islamabad. Experience pain-free dentistry with Dr. Rizwana. Scaling, Root Canals, and more.`)

useSeoMeta({
  title: seoTitle,
  description: seoDesc,
  ogTitle: seoTitle,
  ogDescription: seoDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// Standard landscape OG image
defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630,
  }
)

// Square WhatsApp image
defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800,
  }
)

// Schema.org
useSchemaOrg([
  defineWebSite({ name: businessName.value }),
  defineWebPage(),
  defineLocalBusiness({
    name: businessName.value,
    address: {
      streetAddress: b.value?.complete_address?.street,
      addressLocality: b.value?.complete_address?.city,
      postalCode: b.value?.complete_address?.postal_code,
      addressCountry: b.value?.complete_address?.country
    },
    geo: {
      latitude: b.value?.latitude,
      longitude: b.value?.longitude || b.value?.longtitude
    },
    telephone: b.value?.phone,
    openingHoursSpecification: Object.entries(b.value?.open_hours || {}).map(([day, times]) => ({
      dayOfWeek: day,
      opens: times[0]?.split('–')[0],
      closes: times[0]?.split('–')[1]
    }))
  })
])

// Form Handler
const handleContact = () => {
  if (form.value.website) {
    // Honeypot caught a bot
    formStatus.value = 'success'
    return
  }

  if (!form.value.name || !form.value.email || !form.value.message) {
    formStatus.value = 'error'
    return
  }

  formStatus.value = 'sending'
  
  const recipient = 'healthnexus.pk@gmail.com' // Placeholder or use b.value.emails[0]
  const subject = encodeURIComponent(`Enquiry from ${form.value.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${form.value.name}\n` +
    `Email: ${form.value.email}\n` +
    `Phone: ${form.value.phone || 'Not provided'}\n\n` +
    `Message:\n${form.value.message}`
  )

  window.location.href = `mailto:${recipient}?subject=${subject}&body=${body}`
  
  setTimeout(() => {
    formStatus.value = 'success'
  }, 500)
}

const toggleMenu = () => { isMenuOpen.value = !isMenuOpen.value }
</script>

<template>
  <div 
    class="min-h-screen bg-white text-slate-900 font-sans antialiased"
    :style="{
      '--brand': accentColor,
      '--brand-dark': '#0f766e',
      '--brand-soft': '#f0fdfa',
      '--brand-ink': '#134e4a'
    }"
  >
    <!-- Skip to Content -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 bg-teal-600 text-white px-4 py-2 rounded-md z-50">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-slate-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex items-center justify-between h-16 sm:h-20" aria-label="Global">
        <div class="flex lg:flex-1">
          <a href="#" class="text-xl sm:text-2xl font-bold tracking-tight text-teal-700 flex items-center gap-2">
            <UIcon name="i-lucide-activity" class="size-6 sm:size-8" />
            <span>{{ businessName }}</span>
          </a>
        </div>
        
        <!-- Desktop Nav -->
        <div class="hidden lg:flex lg:gap-x-8">
          <a v-for="link in navLinks" :key="link.name" :href="link.href" class="text-sm font-semibold text-slate-600 hover:text-teal-600 transition-colors">
            {{ link.name }}
          </a>
        </div>

        <div class="hidden lg:flex lg:flex-1 lg:justify-end">
          <UButton 
            v-if="phoneNumber" 
            :to="`tel:${phoneNumber}`" 
            class="bg-(--brand) hover:bg-(--brand-dark) text-white font-bold px-6 py-2.5 rounded-full shadow-md"
          >
            Call Now
          </UButton>
        </div>

        <!-- Mobile Menu Toggle -->
        <div class="flex lg:hidden">
          <button 
            type="button" 
            class="p-2.5 text-slate-700" 
            @click="toggleMenu"
            :aria-expanded="isMenuOpen"
            aria-controls="mobile-menu"
          >
            <span class="sr-only">Open main menu</span>
            <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-7" />
          </button>
        </div>
      </nav>

      <!-- Mobile Menu -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div v-if="isMenuOpen" id="mobile-menu" class="lg:hidden absolute w-full bg-white border-b border-slate-100 shadow-xl overflow-hidden">
          <div class="space-y-1 px-4 py-6">
            <a 
              v-for="link in navLinks" 
              :key="link.name" 
              :href="link.href" 
              class="block rounded-lg px-3 py-4 text-base font-semibold text-slate-700 hover:bg-teal-50"
              @click="isMenuOpen = false"
            >
              {{ link.name }}
            </a>
            <div class="mt-6">
              <UButton 
                v-if="phoneNumber" 
                :to="`tel:${phoneNumber}`" 
                block
                class="bg-(--brand) text-white py-4 text-lg font-bold"
              >
                Call Clinic
              </UButton>
            </div>
          </div>
        </div>
      </Transition>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-16 pb-24 sm:pt-24 sm:pb-32 lg:pt-32">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="lg:grid lg:grid-cols-12 lg:gap-12 items-center">
            <div class="lg:col-span-7 xl:col-span-6">
              <UBadge color="teal" variant="soft" class="mb-6 rounded-full px-4 py-1 text-sm font-medium">
                {{ primaryCategory }} in Islamabad
              </UBadge>
              <h1 class="text-4xl sm:text-6xl font-extrabold tracking-tight text-slate-900 text-balance leading-[1.1]">
                Gentle Hands, <span class="text-teal-600">Great Results</span> at {{ businessName }}
              </h1>
              <p class="mt-6 text-lg sm:text-xl text-slate-600 leading-relaxed text-pretty max-w-2xl">
                Experience pain-free dental care in the heart of I-8 Markaz. Trusted by hundreds of families for over 5 years, Dr. Rizwana and her team provide world-class scaling, root canals, and cosmetic dentistry.
              </p>
              
              <div class="mt-10 flex flex-col sm:flex-row gap-4 sm:items-center">
                <UButton 
                  v-if="phoneNumber"
                  size="xl" 
                  class="bg-(--brand) hover:bg-(--brand-dark) text-white px-8 py-4 rounded-xl text-lg font-bold shadow-lg shadow-teal-600/20 grow sm:grow-0 justify-center"
                  :to="`tel:${phoneNumber}`"
                >
                  <UIcon name="i-lucide-phone" class="mr-2" />
                  Book Appointment
                </UButton>
                <UButton 
                  size="xl" 
                  variant="ghost"
                  class="text-slate-700 px-8 py-4 rounded-xl text-lg font-bold grow sm:grow-0 justify-center border border-slate-200 hover:bg-slate-50"
                  to="#location"
                >
                  <UIcon name="i-lucide-map-pin" class="mr-2 text-teal-600" />
                  Get Directions
                </UButton>
              </div>

              <div v-if="rating" class="mt-10 flex items-center gap-4 py-4 border-t border-slate-100">
                <div class="flex text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-6 fill-current" />
                </div>
                <p class="text-slate-600 font-medium">
                  <span class="text-slate-900 font-bold">{{ rating }} Rating</span> from {{ reviewCount }}+ Patients
                </p>
              </div>
            </div>

            <div class="mt-16 lg:mt-0 lg:col-span-5 xl:col-span-6 relative">
              <div class="aspect-square sm:aspect-[4/3] lg:aspect-square overflow-hidden rounded-3xl shadow-2xl bg-teal-50">
                <img 
                  v-if="b?.thumbnail"
                  :src="b.thumbnail" 
                  :alt="businessName"
                  class="w-full h-full object-cover"
                  fetchpriority="high"
                  loading="eager"
                  referrerpolicy="no-referrer"
                  @error="(e: any) => e.target.style.display = 'none'"
                />
                <div v-else class="flex items-center justify-center h-full">
                  <UIcon name="i-lucide-stethoscope" class="size-24 text-teal-200" />
                </div>
              </div>
              <!-- Floating Card -->
              <div class="absolute -bottom-6 -left-6 sm:-left-12 bg-white p-6 rounded-2xl shadow-xl border border-slate-100 hidden sm:block max-w-xs">
                <p class="text-sm font-bold text-teal-700 uppercase tracking-wider mb-2">Pain-Free Dentistry</p>
                <p class="text-slate-600 text-sm leading-snug">
                  "Scaling, root canal and crowns with ZERO PAIN. I trust Dr. Rizwana."
                </p>
                <div class="mt-3 flex items-center gap-2">
                  <div class="size-8 rounded-full bg-teal-100 flex items-center justify-center text-teal-700 font-bold text-xs">AS</div>
                  <span class="text-xs font-semibold text-slate-800">Ashe S., Verified Reviewer</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="bg-teal-900 text-white py-12">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8 text-center">
            <div v-if="rating">
              <div class="text-3xl sm:text-4xl font-bold">{{ rating }}/5</div>
              <div class="mt-1 text-teal-200 text-sm uppercase tracking-wide">Patient Rating</div>
            </div>
            <div>
              <div class="text-3xl sm:text-4xl font-bold">5+</div>
              <div class="mt-1 text-teal-200 text-sm uppercase tracking-wide">Years Service</div>
            </div>
            <div v-if="b?.complete_address?.city">
              <div class="text-2xl sm:text-4xl font-bold">{{ b.complete_address.city }}</div>
              <div class="mt-1 text-teal-200 text-sm uppercase tracking-wide">I-8 Markaz</div>
            </div>
            <div v-if="mounted && currentDay && b?.open_hours?.[currentDay]">
              <div class="text-xl sm:text-2xl font-bold">{{ b.open_hours[currentDay][0] }}</div>
              <div class="mt-1 text-teal-200 text-sm uppercase tracking-wide">Open Today</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="lg:flex lg:gap-16 items-center">
            <div class="lg:w-1/2 mb-12 lg:mb-0">
              <div class="grid grid-cols-2 gap-4">
                <div class="space-y-4">
                  <div class="h-64 rounded-2xl bg-slate-100 overflow-hidden shadow-md">
                    <img v-if="galleryImages[1]" :src="galleryImages[1]" alt="Clinic Interior" class="w-full h-full object-cover" loading="lazy" referrerpolicy="no-referrer" />
                    <div v-else class="flex items-center justify-center h-full"><UIcon name="i-lucide-camera" class="text-slate-300 size-12" /></div>
                  </div>
                  <div class="h-48 rounded-2xl bg-teal-50 flex flex-col justify-center p-6 border border-teal-100">
                    <p class="text-teal-700 font-bold text-3xl">100%</p>
                    <p class="text-slate-600 font-medium">Hygiene Protocol</p>
                  </div>
                </div>
                <div class="pt-12 space-y-4">
                  <div class="h-48 rounded-2xl bg-slate-800 text-white flex flex-col justify-center p-6">
                    <UIcon name="i-lucide-shield-check" class="size-8 text-teal-400 mb-2" />
                    <p class="font-bold text-lg leading-tight">Strict Infection Control</p>
                  </div>
                  <div class="h-64 rounded-2xl bg-slate-100 overflow-hidden shadow-md">
                    <img v-if="galleryImages[2]" :src="galleryImages[2]" alt="Equipment" class="w-full h-full object-cover" loading="lazy" referrerpolicy="no-referrer" />
                    <div v-else class="flex items-center justify-center h-full"><UIcon name="i-lucide-camera" class="text-slate-300 size-12" /></div>
                  </div>
                </div>
              </div>
            </div>
            
            <div class="lg:w-1/2">
              <h2 class="text-base font-bold text-teal-600 uppercase tracking-widest mb-4">The Nexus Way</h2>
              <h3 class="text-3xl sm:text-4xl font-bold text-slate-900 mb-6 leading-tight">Dedicated to Your Smile and Comfort</h3>
              <p class="text-slate-600 text-lg mb-6 leading-relaxed">
                Health Nexus is Islamabad's premier dental destination, known for its warm, inviting atmosphere and top-notch clinical skills. Under the expert guidance of Dr. Rizwana and Dr. Saifullah, we've built a reputation for meticulous care and extraordinary patient experiences.
              </p>
              <p class="text-slate-600 text-lg mb-8 leading-relaxed">
                Our patients frequently highlight our "gentle hands" and the thorough way our doctors guide you through every procedure. We believe in transparency, hygiene, and lasting results.
              </p>
              
              <ul class="space-y-4 mb-10">
                <li class="flex items-start gap-3">
                  <UIcon name="i-lucide-check-circle-2" class="size-6 text-teal-600 shrink-0 mt-0.5" />
                  <span class="text-slate-700 font-medium">Wheelchair accessible facilities</span>
                </li>
                <li class="flex items-start gap-3">
                  <UIcon name="i-lucide-check-circle-2" class="size-6 text-teal-600 shrink-0 mt-0.5" />
                  <span class="text-slate-700 font-medium">Modern digital sterilization & infection control</span>
                </li>
                <li class="flex items-start gap-3">
                  <UIcon name="i-lucide-check-circle-2" class="size-6 text-teal-600 shrink-0 mt-0.5" />
                  <span class="text-slate-700 font-medium">Evening hours available until 10 PM</span>
                </li>
              </ul>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 mb-4">Complete Dental Solutions</h2>
            <p class="text-lg text-slate-600">From routine scaling to complex surgery, we provide a full range of services with advanced technology.</p>
          </div>

          <div class="grid sm:grid-cols-2 lg:grid-cols-3 gap-8">
            <!-- Service 1 -->
            <div class="bg-white p-8 rounded-2xl shadow-sm hover:shadow-md transition-shadow border border-slate-100 group">
              <div class="size-14 rounded-xl bg-teal-50 flex items-center justify-center text-teal-600 mb-6 group-hover:bg-teal-600 group-hover:text-white transition-colors">
                <UIcon name="i-lucide-sparkles" class="size-8" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-3">Scaling & Polishing</h3>
              <p class="text-slate-600 mb-4">Maintain healthy gums and brighter teeth with our gentle dental hygiene treatments.</p>
            </div>

            <!-- Service 2 -->
            <div class="bg-white p-8 rounded-2xl shadow-sm hover:shadow-md transition-shadow border border-slate-100 group">
              <div class="size-14 rounded-xl bg-teal-50 flex items-center justify-center text-teal-600 mb-6 group-hover:bg-teal-600 group-hover:text-white transition-colors">
                <UIcon name="i-lucide-activity" class="size-8" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-3">Root Canal Treatment</h3>
              <p class="text-slate-600 mb-4">Advanced endodontic care designed to save your natural teeth with minimal discomfort.</p>
            </div>

            <!-- Service 3 -->
            <div class="bg-white p-8 rounded-2xl shadow-sm hover:shadow-md transition-shadow border border-slate-100 group">
              <div class="size-14 rounded-xl bg-teal-50 flex items-center justify-center text-teal-600 mb-6 group-hover:bg-teal-600 group-hover:text-white transition-colors">
                <UIcon name="i-lucide-crown" class="size-8" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-3">Crowns & Bridges</h3>
              <p class="text-slate-600 mb-4">Durable and aesthetic restorative solutions to bring back your smile's function and beauty.</p>
            </div>

            <!-- Service 4 -->
            <div class="bg-white p-8 rounded-2xl shadow-sm hover:shadow-md transition-shadow border border-slate-100 group">
              <div class="size-14 rounded-xl bg-teal-50 flex items-center justify-center text-teal-600 mb-6 group-hover:bg-teal-600 group-hover:text-white transition-colors">
                <UIcon name="i-lucide-shield-plus" class="size-8" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-3">Surgical Extractions</h3>
              <p class="text-slate-600 mb-4">Safe and expert removal of problematic teeth including wisdom tooth surgery.</p>
            </div>

            <!-- Service 5 -->
            <div class="bg-white p-8 rounded-2xl shadow-sm hover:shadow-md transition-shadow border border-slate-100 group">
              <div class="size-14 rounded-xl bg-teal-50 flex items-center justify-center text-teal-600 mb-6 group-hover:bg-teal-600 group-hover:text-white transition-colors">
                <UIcon name="i-lucide-smile" class="size-8" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-3">Cosmetic Dentistry</h3>
              <p class="text-slate-600 mb-4">Veneers, teeth whitening, and smile makeovers tailored to your facial aesthetics.</p>
            </div>

            <!-- Service 6 -->
            <div class="bg-white p-8 rounded-2xl shadow-sm hover:shadow-md transition-shadow border border-slate-100 group">
              <div class="size-14 rounded-xl bg-teal-50 flex items-center justify-center text-teal-600 mb-6 group-hover:bg-teal-600 group-hover:text-white transition-colors">
                <UIcon name="i-lucide-baby" class="size-8" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-3">Pediatric Care</h3>
              <p class="text-slate-600 mb-4">A gentle and fun introduction to dental care for our youngest patients.</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery -->
      <section v-if="galleryImages.length >= 3" class="py-24 bg-white overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="mb-12">
            <h2 class="text-3xl font-bold text-slate-900">Clinic Gallery</h2>
            <p class="text-slate-600 mt-2">A glimpse into our sterile and welcoming facility.</p>
          </div>
          <div class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-4">
            <div v-for="(img, idx) in galleryImages" :key="idx" 
                 class="group relative aspect-square overflow-hidden rounded-xl bg-slate-100"
                 :class="{ 'md:col-span-2 md:row-span-2': idx === 0 }">
              <img 
                :src="img" 
                :alt="`Gallery image ${idx + 1}`"
                class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500"
                loading="lazy"
                referrerpolicy="no-referrer"
                @error="(e: any) => e.target.parentElement.style.display = 'none'"
              />
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section v-if="reviews.length > 0" id="reviews" class="py-24 bg-teal-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16">
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 mb-4">What Our Patients Say</h2>
            <div class="flex items-center justify-center gap-2 text-amber-500 mb-2">
              <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-6 fill-current" />
              <span class="text-slate-900 font-bold ml-2 text-xl">5.0</span>
            </div>
            <p class="text-slate-600">Based on 128 verified Google Reviews</p>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="review in reviews" :key="review.review_id" class="bg-white p-8 rounded-2xl shadow-sm border border-teal-100 flex flex-col h-full">
              <div class="flex items-center gap-4 mb-6">
                <UAvatar 
                  :src="review.ProfilePicture" 
                  :alt="review.Name" 
                  size="lg"
                  class="bg-teal-100 text-teal-700 font-bold"
                />
                <div>
                  <p class="font-bold text-slate-900 leading-none">{{ review.Name || 'Verified Patient' }}</p>
                  <div class="flex text-amber-400 mt-1">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                  </div>
                </div>
              </div>
              <blockquote class="text-slate-600 leading-relaxed italic grow">
                "{{ review.text_original || review.Description }}"
              </blockquote>
              <div v-if="review.published_at" class="mt-6 pt-4 border-t border-slate-50 text-xs text-slate-400 uppercase tracking-widest font-medium">
                {{ new Date(review.published_at).toLocaleDateString('en-US', { month: 'long', year: 'numeric' }) }}
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-24 bg-white">
        <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
          <h2 class="text-3xl font-bold text-slate-900 text-center mb-12">Frequently Asked Questions</h2>
          <UAccordion 
            :items="[
              { label: 'Is the clinic wheelchair accessible?', content: 'Yes, Health Nexus is fully accessible with wheelchair accessible parking and restrooms to ensure all patients can receive care comfortably.', defaultOpen: true },
              { label: 'Do you offer emergency dental services?', content: 'Yes, we handle dental emergencies including severe pain, broken teeth, and infections. Please call our clinic number immediately.' },
              { label: 'What are your payment options?', content: 'We accept cash and major local payment methods. Please enquire at the reception for specific details regarding card payments.' },
              { label: 'Are evening appointments available?', content: 'Absolutely. We stay open until 10:00 PM every day of the week to accommodate working professionals and busy families.' },
              { label: 'How can I reach the clinic via public transport?', content: 'We are located in MB Mall Plaza, I-8 Markaz. Most local transport stops near the Markaz, and we are just a short walk from the main parking area.' }
            ]" 
            class="space-y-4"
          />
        </div>
      </section>

      <!-- Location & Hours Section -->
      <section id="location" class="py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16 items-start">
            <!-- Map and Address -->
            <div>
              <h2 class="text-3xl font-bold text-slate-900 mb-8">Visit Us</h2>
              <div class="bg-white p-8 rounded-3xl shadow-sm border border-slate-200 mb-8">
                <div class="flex items-start gap-4 mb-6">
                  <div class="size-12 rounded-full bg-teal-50 flex items-center justify-center text-teal-600 shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-6" />
                  </div>
                  <div>
                    <p class="font-bold text-slate-900 text-lg mb-1">Our Address</p>
                    <p class="text-slate-600 leading-relaxed">{{ displayAddress }}</p>
                  </div>
                </div>
                
                <div class="aspect-video w-full rounded-2xl overflow-hidden bg-slate-100 mb-6 border border-slate-200">
                  <iframe 
                    v-if="b?.latitude && (b?.longitude || b?.longtitude)"
                    width="100%" 
                    height="100%" 
                    style="border:0" 
                    loading="lazy" 
                    allowfullscreen 
                    referrerpolicy="no-referrer-when-downgrade"
                    :src="`https://www.google.com/maps/embed/v1/place?key=&q=${b.latitude},${b.longitude || b.longtitude}`"
                  ></iframe>
                </div>

                <UButton 
                  block
                  size="xl"
                  class="bg-teal-700 hover:bg-teal-800 text-white font-bold"
                  :to="b?.link || `https://www.google.com/maps/dir/?api=1&destination=${b?.latitude},${b?.longitude || b?.longtitude}`"
                  target="_blank"
                >
                  <UIcon name="i-lucide-navigation" class="mr-2" />
                  Get Directions
                </UButton>
              </div>
            </div>

            <!-- Opening Hours -->
            <div>
              <h2 class="text-3xl font-bold text-slate-900 mb-8">Clinic Hours</h2>
              <div class="bg-white rounded-3xl shadow-sm border border-slate-200 overflow-hidden">
                <table class="w-full text-left">
                  <tbody class="divide-y divide-slate-100">
                    <tr 
                      v-for="(times, day) in b?.open_hours" 
                      :key="day"
                      class="transition-colors"
                      :class="{ 'bg-teal-50/50': day === currentDay }"
                    >
                      <td class="px-8 py-5 font-bold text-slate-700 w-1/3">
                        <div class="flex items-center gap-3">
                          <span v-if="day === currentDay" class="size-2 rounded-full bg-teal-600 animate-pulse"></span>
                          {{ day }}
                        </div>
                      </td>
                      <td class="px-8 py-5 text-slate-600 font-medium">
                        {{ Array.isArray(times) ? times[0] : 'Closed' }}
                      </td>
                      <td class="px-8 py-5 text-right">
                        <UBadge v-if="day === currentDay" color="teal" variant="solid" size="xs">Today</UBadge>
                      </td>
                    </tr>
                  </tbody>
                </table>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-16">
            <div class="lg:col-span-5">
              <h2 class="text-4xl font-bold text-slate-900 mb-6">Contact Us</h2>
              <p class="text-lg text-slate-600 mb-12">Have a question or want to schedule a check-up? Reach out via phone or use the form. We are here to help your family smile.</p>
              
              <div class="space-y-8">
                <div v-if="phoneNumber" class="flex items-center gap-6">
                  <div class="size-14 rounded-2xl bg-teal-50 flex items-center justify-center text-teal-600 shrink-0">
                    <UIcon name="i-lucide-phone" class="size-7" />
                  </div>
                  <div>
                    <p class="text-sm font-bold text-slate-400 uppercase tracking-widest">Phone</p>
                    <a :href="`tel:${phoneNumber}`" class="text-2xl font-bold text-teal-800 hover:text-teal-600 transition-colors">{{ phoneNumber }}</a>
                  </div>
                </div>

                <div class="flex items-center gap-6">
                  <div class="size-14 rounded-2xl bg-teal-50 flex items-center justify-center text-teal-600 shrink-0">
                    <UIcon name="i-lucide-mail" class="size-7" />
                  </div>
                  <div>
                    <p class="text-sm font-bold text-slate-400 uppercase tracking-widest">Email</p>
                    <p class="text-xl font-bold text-slate-800">healthnexus.pk@gmail.com</p>
                  </div>
                </div>

                <div class="flex items-center gap-6">
                  <div class="size-14 rounded-2xl bg-teal-50 flex items-center justify-center text-teal-600 shrink-0">
                    <UIcon name="i-lucide-building" class="size-7" />
                  </div>
                  <div>
                    <p class="text-sm font-bold text-slate-400 uppercase tracking-widest">Location</p>
                    <p class="text-xl font-bold text-slate-800">MB Mall, I-8 Markaz, Islamabad</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="bg-slate-50 p-8 sm:p-10 rounded-3xl border border-slate-200">
                <form @submit.prevent="handleContact" class="space-y-6">
                  <!-- Honeypot -->
                  <div class="hidden" aria-hidden="true">
                    <input v-model="form.website" type="text" name="website" tabindex="-1" autocomplete="off" />
                  </div>

                  <div class="grid sm:grid-cols-2 gap-6">
                    <div>
                      <label for="name" class="block text-sm font-bold text-slate-700 mb-2">Full Name *</label>
                      <input 
                        id="name" 
                        v-model="form.name" 
                        type="text" 
                        required 
                        maxlength="100"
                        placeholder="John Doe"
                        class="w-full bg-white border border-slate-200 rounded-xl px-4 py-3.5 focus:ring-2 focus:ring-teal-600 focus:border-transparent outline-none transition-all"
                      />
                    </div>
                    <div>
                      <label for="email" class="block text-sm font-bold text-slate-700 mb-2">Email Address *</label>
                      <input 
                        id="email" 
                        v-model="form.email" 
                        type="email" 
                        required 
                        maxlength="254"
                        placeholder="john@example.com"
                        class="w-full bg-white border border-slate-200 rounded-xl px-4 py-3.5 focus:ring-2 focus:ring-teal-600 focus:border-transparent outline-none transition-all"
                      />
                    </div>
                  </div>

                  <div>
                    <label for="phone" class="block text-sm font-bold text-slate-700 mb-2">Phone Number (Optional)</label>
                    <input 
                      id="phone" 
                      v-model="form.phone" 
                      type="tel" 
                      maxlength="30"
                      placeholder="+92 XXX XXXXXXX"
                      class="w-full bg-white border border-slate-200 rounded-xl px-4 py-3.5 focus:ring-2 focus:ring-teal-600 focus:border-transparent outline-none transition-all"
                    />
                  </div>

                  <div>
                    <label for="message" class="block text-sm font-bold text-slate-700 mb-2">Your Message *</label>
                    <textarea 
                      id="message" 
                      v-model="form.message" 
                      required 
                      rows="4"
                      maxlength="2000"
                      placeholder="Tell us about your enquiry..."
                      class="w-full bg-white border border-slate-200 rounded-xl px-4 py-3.5 focus:ring-2 focus:ring-teal-600 focus:border-transparent outline-none transition-all resize-none"
                    ></textarea>
                  </div>

                  <div v-if="formStatus === 'success'" class="bg-teal-600 text-white p-4 rounded-xl text-center font-bold" aria-live="polite">
                    Opening your email app... If it doesn't open, contact us directly!
                  </div>

                  <div v-if="formStatus === 'error'" class="bg-red-500 text-white p-4 rounded-xl text-center font-bold" aria-live="polite">
                    Please fill in all required fields.
                  </div>

                  <button 
                    type="submit" 
                    :disabled="formStatus === 'sending'"
                    class="w-full bg-teal-700 hover:bg-teal-800 disabled:bg-slate-300 text-white py-4 rounded-xl text-lg font-bold shadow-md transition-all active:scale-[0.98]"
                  >
                    {{ formStatus === 'sending' ? 'Opening Email App...' : 'Send Message' }}
                  </button>
                  <p class="text-xs text-slate-400 text-center">This form opens your email app with your message ready to send.</p>
                </form>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-white pt-16 pb-24 md:pb-16">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-4 gap-12 mb-12">
          <div class="col-span-2">
            <h2 class="text-2xl font-bold text-teal-400 mb-6 flex items-center gap-2">
              <UIcon name="i-lucide-activity" />
              {{ businessName }}
            </h2>
            <p class="text-slate-400 text-lg max-w-sm mb-8 leading-relaxed">
              Professional Dental Clinic in Islamabad. Gentle care, pain-free treatments, and exceptional service for the whole family.
            </p>
          </div>
          
          <div>
            <h3 class="font-bold text-lg mb-6">Quick Links</h3>
            <ul class="space-y-4 text-slate-400">
              <li v-for="link in navLinks" :key="link.name">
                <a :href="link.href" class="hover:text-teal-400 transition-colors">{{ link.name }}</a>
              </li>
            </ul>
          </div>

          <div>
            <h3 class="font-bold text-lg mb-6">Visit Us</h3>
            <p class="text-slate-400 leading-relaxed">
              {{ displayAddress }}
            </p>
            <p class="mt-4 text-teal-400 font-bold">
              {{ phoneNumber }}
            </p>
          </div>
        </div>

        <div class="pt-8 border-t border-slate-800 flex flex-col md:flex-row justify-between items-center gap-6 text-slate-500 text-sm">
          <p>© {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.</p>
          <p>Deduplicated Review data provided by Google.</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white/95 backdrop-blur-sm border-t border-slate-200 px-4 py-3 flex gap-3 pb-[env(safe-area-inset-bottom)] shadow-[0_-8px_30px_rgb(0,0,0,0.12)]">
      <UButton 
        v-if="phoneNumber"
        :to="`tel:${phoneNumber}`"
        block
        class="bg-(--brand) text-white font-bold h-12 flex-1"
      >
        <UIcon name="i-lucide-phone" class="mr-2" />
        Call
      </UButton>
      <UButton 
        to="#location"
        block
        variant="outline"
        class="border-slate-200 text-slate-700 font-bold h-12 flex-1"
      >
        <UIcon name="i-lucide-map-pin" class="mr-2 text-teal-600" />
        Visit
      </UButton>
    </div>
  </div>
</template>

<style>
:root {
  --brand: #0d9488;
  --brand-dark: #0f766e;
  --brand-soft: #f0fdfa;
  --brand-ink: #134e4a;
}

@keyframes fadeIn {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}

main > section {
  animation: fadeIn 0.8s ease-out forwards;
}

@media (prefers-reduced-motion: reduce) {
  main > section, .scroll-smooth {
    animation: none;
    scroll-behavior: auto !important;
  }
}
</style>
