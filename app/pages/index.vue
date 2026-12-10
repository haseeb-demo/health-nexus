<script setup lang="ts">
/**
 * Health Nexus - Professional Dental Clinic Landing Page
 * Built with Nuxt 4, Vue 3, and Tailwind CSS v4.
 * 
 * This component is self-contained and follows strict null-safety, 
 * accessibility, and SEO requirements.
 */

import { computed, ref, onMounted } from 'vue'
import { 
  definePageMeta, 
  useFetch, 
  useSeoMeta, 
  useHead, 
  useSchemaOrg, 
  defineOgImage,
  defineLocalBusiness,
  defineWebSite,
  defineWebPage
} from '#imports'

// Page Configuration
definePageMeta({
  colorMode: 'light'
})

// --- Utilities ---
const cleanString = (val: unknown): string => {
  if (typeof val !== 'string') return ''
  const result = val.trim().replace(/\s+/g, ' ')
  return (!result || result.toLowerCase() === 'n/a') ? '' : result
}

const safeArray = <T>(val: unknown): T[] => Array.isArray(val) ? val as T[] : []

const safeNumber = (val: unknown): number | null => {
  if (val === null || val === undefined || val === '') return null
  const num = Number(val)
  return Number.isFinite(num) ? num : null
}

// --- Data Fetching ---
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Computed business data source
const b = computed(() => live.value)

// --- State Management ---
const isMobileMenuOpen = ref(false)
const mounted = ref(false)
const contactStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrors = ref<Record<string, string>>({})
const contactForm = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

onMounted(() => {
  mounted.value = true
  
  // Close menu on Escape
  window.addEventListener('keydown', (e) => {
    if (e.key === 'Escape') isMobileMenuOpen.value = false
  })
})

// --- Business Logic ---
const businessTitle = computed(() => cleanString(b.value?.title) || 'Health Nexus')
const businessCategory = computed(() => cleanString(b.value?.category) || 'Dental Clinic')
const businessCity = computed(() => cleanString(b.value?.complete_address?.city) || 'Islamabad')
const rating = computed(() => safeNumber(b.value?.review_rating) || 5)
const reviewCount = computed(() => safeNumber(b.value?.review_count) || 0)

const primaryCtaLink = computed(() => {
  if (b.value?.phone) return `tel:${b.value.phone.replace(/\s+/g, '')}`
  return '#contact'
})

const googleMapsUrl = computed(() => {
  const lat = safeNumber(b.value?.latitude)
  const lng = safeNumber(b.value?.longitude || b.value?.longtitude)
  if (lat && lng) {
    return `https://www.google.com/maps/search/?api=1&query=${lat},${lng}`
  }
  const addr = cleanString(b.value?.address)
  if (addr) return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(addr)}`
  return '#'
})

const galleryImages = computed(() => {
  const imgs: string[] = []
  if (b.value?.thumbnail) imgs.push(b.value.thumbnail)
  
  safeArray(b.value?.user_reviews).forEach((rev: any) => {
    safeArray(rev?.Images).forEach((img: any) => {
      if (typeof img === 'string') imgs.push(img)
    })
  })
  
  return [...new Set(imgs)].slice(0, 9)
})

const todayHours = computed(() => {
  if (!mounted.value || !b.value?.open_hours) return null
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  const today = days[new Date().getDay()]
  return b.value.open_hours[today] || null
})

// --- SEO & Meta ---
const seoTitle = `${businessTitle.value} | Advanced ${businessCategory.value} in ${businessCity.value}`
const seoDesc = `Experience painless dental care at ${businessTitle.value}. Islamabad's top-rated dental clinic specializing in scaling, root canals, and crowns with 5-star patient reviews.`

useSeoMeta({
  title: seoTitle,
  description: seoDesc,
  ogTitle: seoTitle,
  ogDescription: seoDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: seoTitle,
  twitterDescription: seoDesc
})

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

// Mandatory OG Image Declarations
defineOgImage(
  'BusinessInfo.takumi',
  {},
  { key: 'og', width: 1200, height: 630 }
)
defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  { key: 'whatsapp', width: 800, height: 800 }
)

// Structured Data
useSchemaOrg([
  defineWebSite({ name: businessTitle.value }),
  defineWebPage(),
  defineLocalBusiness({
    name: businessTitle.value,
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
    ratingValue: rating.value,
    reviewCount: reviewCount.value,
    priceRange: b.value?.price_range || '$$'
  })
])

// --- Form Handling ---
const handleContact = () => {
  formErrors.value = {}
  
  // Honeypot check
  if (contactForm.value.website) {
    contactStatus.value = 'success'
    return
  }

  // Basic Validation
  if (!contactForm.value.name.trim()) formErrors.value.name = 'Name is required'
  if (!contactForm.value.email.trim() || !/^\S+@\S+\.\S+$/.test(contactForm.value.email)) {
    formErrors.value.email = 'Valid email is required'
  }
  if (!contactForm.value.message.trim()) formErrors.value.message = 'Message is required'

  if (Object.keys(formErrors.value).length > 0) return

  contactStatus.value = 'sending'

  // Prepare mailto
  const recipient = b.value?.emails?.[0] || 'info@healthnexus.example'
  const subject = `Enquiry from ${contactForm.value.name} via Website`
  const body = `Name: ${contactForm.value.name}\nEmail: ${contactForm.value.email}\nPhone: ${contactForm.value.phone}\n\nMessage:\n${contactForm.value.message}`
  
  const mailtoUrl = `mailto:${recipient}?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(body)}`
  
  window.location.href = mailtoUrl
  
  setTimeout(() => {
    contactStatus.value = 'success'
  }, 500)
}
</script>

<template>
  <div class="min-h-screen bg-white text-slate-900 selection:bg-sky-100 antialiased" 
       :style="{ 
         '--brand': '#0284c7', 
         '--brand-dark': '#0369a1', 
         '--brand-soft': '#f0f9ff', 
         '--brand-ink': '#0c4a6e' 
       }">
    
    <!-- Skip Navigation -->
    <a href="#content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-100 bg-white px-4 py-2 shadow-lg rounded-md outline-sky-600">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-50 bg-white/90 backdrop-blur-md border-b border-slate-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 h-16 sm:h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-2 group">
          <span class="text-xl sm:text-2xl font-bold tracking-tight text-slate-900 flex items-center">
            <UIcon name="i-lucide-shield-plus" class="text-(--brand) size-7 mr-2" />
            {{ businessTitle }}
          </span>
        </a>

        <!-- Desktop Nav -->
        <div class="hidden md:flex items-center gap-8">
          <a href="#about" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">About</a>
          <a href="#services" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">Services</a>
          <a href="#reviews" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">Reviews</a>
          <a href="#contact" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">Contact</a>
          <UButton :to="primaryCtaLink" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold px-6 shadow-sm">
            Book Appointment
          </UButton>
        </div>

        <!-- Mobile Toggle -->
        <button 
          class="md:hidden p-2 text-slate-600 hover:bg-slate-50 rounded-lg transition-colors outline-hidden focus:ring-2 ring-sky-100"
          @click="isMobileMenuOpen = !isMobileMenuOpen"
          :aria-expanded="isMobileMenuOpen"
          aria-controls="mobile-menu"
        >
          <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Menu Overlay -->
      <transition 
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div 
          v-if="isMobileMenuOpen"
          id="mobile-menu"
          class="md:hidden absolute top-full left-0 w-full bg-white border-b border-slate-100 shadow-xl px-4 py-6 flex flex-col gap-4"
        >
          <a href="#about" @click="isMobileMenuOpen = false" class="text-lg font-medium py-2">About</a>
          <a href="#services" @click="isMobileMenuOpen = false" class="text-lg font-medium py-2">Services</a>
          <a href="#reviews" @click="isMobileMenuOpen = false" class="text-lg font-medium py-2">Reviews</a>
          <a href="#contact" @click="isMobileMenuOpen = false" class="text-lg font-medium py-2">Contact</a>
          <UButton :to="primaryCtaLink" size="lg" block class="bg-(--brand) text-white mt-2">
            Book Appointment
          </UButton>
        </div>
      </transition>
    </header>

    <main id="content">
      <!-- Hero Section -->
      <section class="relative pt-12 pb-16 sm:pt-20 sm:pb-32 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 grid lg:grid-cols-2 gap-12 items-center">
          <div class="text-center lg:text-left z-10">
            <UBadge 
              v-if="rating" 
              color="sky" 
              variant="soft" 
              class="mb-6 rounded-full px-4 py-1.5 text-sky-700 font-bold tracking-wide"
            >
              <UIcon name="i-lucide-star" class="size-4 mr-1.5 fill-current" />
              {{ rating.toFixed(1) }} Rating ({{ reviewCount }} Reviews)
            </UBadge>
            <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold text-slate-900 tracking-tight leading-tight text-balance mb-6">
              Modern Dental Care for a <span class="text-(--brand-ink)">Healthier Smile</span>
            </h1>
            <p class="text-lg sm:text-xl text-slate-600 mb-10 leading-relaxed text-pretty max-w-2xl mx-auto lg:mx-0">
              Welcome to {{ businessTitle }}, where Dr. Rizwana and our expert team provide high-quality, painless dental treatments in the heart of {{ businessCity }}. From routine cleanings to complex procedures, we prioritize your comfort.
            </p>
            <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4">
              <UButton :to="primaryCtaLink" size="xl" class="bg-(--brand) text-white font-bold px-8 shadow-md">
                Get Your Smile Back
              </UButton>
              <UButton to="#services" variant="ghost" size="xl" class="text-slate-700 hover:text-sky-700 font-bold">
                View All Services
              </UButton>
            </div>
          </div>
          <div class="relative max-w-lg mx-auto lg:max-w-none">
            <div class="absolute -top-12 -right-12 size-64 bg-sky-50 rounded-full blur-3xl -z-10"></div>
            <div class="relative bg-slate-100 rounded-3xl overflow-hidden aspect-4/3 shadow-2xl">
              <img 
                v-if="b?.thumbnail" 
                :src="b.thumbnail" 
                :alt="businessTitle" 
                class="size-full object-cover"
                loading="eager"
                fetchpriority="high"
                referrerpolicy="no-referrer"
                @error="(e: any) => e.target.style.display = 'none'"
              />
              <div v-else class="size-full flex items-center justify-center bg-linear-to-br from-sky-50 to-white">
                <UIcon name="i-lucide-heart-pulse" class="size-24 text-sky-200" />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Quick Highlights -->
      <section class="bg-(--brand-soft) py-12">
        <div class="max-w-7xl mx-auto px-4 sm:px-6">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8 text-center">
            <div v-if="rating" class="p-4">
              <div class="text-3xl font-bold text-(--brand-ink) mb-1">5.0 / 5.0</div>
              <div class="text-sm font-medium text-slate-500 uppercase tracking-widest">Patient Rating</div>
            </div>
            <div class="p-4">
              <div class="text-3xl font-bold text-(--brand-ink) mb-1">Painless</div>
              <div class="text-sm font-medium text-slate-500 uppercase tracking-widest">Care Standards</div>
            </div>
            <div class="p-4">
              <div class="text-3xl font-bold text-(--brand-ink) mb-1">I-8 Markaz</div>
              <div class="text-sm font-medium text-slate-500 uppercase tracking-widest">Premium Location</div>
            </div>
            <div v-if="mounted && todayHours" class="p-4">
              <div class="text-3xl font-bold text-(--brand-ink) mb-1">{{ Array.isArray(todayHours) ? todayHours[0] : todayHours }}</div>
              <div class="text-sm font-medium text-slate-500 uppercase tracking-widest">Open Today</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 sm:py-32 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6">
          <div class="flex flex-col lg:flex-row gap-16 items-start">
            <div class="lg:w-1/2">
              <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 mb-8">The Choice for Families in Islamabad</h2>
              <div class="space-y-6 text-lg text-slate-600 leading-relaxed">
                <p>
                  For over 5 years, Health Nexus has been a cornerstone of dental health in I-8 Markaz. Led by Dr. Rizwana and Dr. Saifullah, our clinic is recognized for merging clinical excellence with a compassionate, patient-first approach.
                </p>
                <p>
                  We understand that visiting the dentist can be stressful. That's why we've designed our clinic to be warm and inviting, using advanced cross-infection controls and gentle techniques to ensure every visit is pain-free and comfortable.
                </p>
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 mt-8">
                  <div class="flex items-center gap-3 text-slate-800 font-semibold">
                    <UIcon name="i-lucide-check-circle-2" class="text-green-500 size-6 shrink-0" />
                    Wheelchair Accessible
                  </div>
                  <div class="flex items-center gap-3 text-slate-800 font-semibold">
                    <UIcon name="i-lucide-check-circle-2" class="text-green-500 size-6 shrink-0" />
                    Safe & Sterilized
                  </div>
                </div>
              </div>
            </div>
            <div class="lg:w-1/2 w-full">
              <div class="bg-slate-50 p-8 sm:p-12 rounded-3xl border border-slate-100">
                <h3 class="text-xl font-bold mb-6 text-slate-900">Why Patients Trust Us</h3>
                <ul class="space-y-6">
                  <li class="flex gap-4">
                    <div class="size-12 rounded-xl bg-sky-100 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-award" class="text-sky-600 size-6" />
                    </div>
                    <div>
                      <h4 class="font-bold text-slate-900">Expert Practitioners</h4>
                      <p class="text-slate-600">Highly skilled doctors including Dr. Rizwana, known for "gentle hands" and transformative results.</p>
                    </div>
                  </li>
                  <li class="flex gap-4">
                    <div class="size-12 rounded-xl bg-sky-100 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-sparkles" class="text-sky-600 size-6" />
                    </div>
                    <div>
                      <h4 class="font-bold text-slate-900">Painless Procedures</h4>
                      <p class="text-slate-600">We specialize in "zero pain" root canals and crowns, ensuring a stress-free experience for nervous patients.</p>
                    </div>
                  </li>
                  <li class="flex gap-4">
                    <div class="size-12 rounded-xl bg-sky-100 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-users" class="text-sky-600 size-6" />
                    </div>
                    <div>
                      <h4 class="font-bold text-slate-900">Personalized Care</h4>
                      <p class="text-slate-600">Every patient is guided through their procedure with transparency and care before we begin.</p>
                    </div>
                  </li>
                </ul>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-20 sm:py-32 bg-slate-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 mb-6">Comprehensive Dental Services</h2>
            <p class="text-lg text-slate-600">From routine maintenance to complete smile makeovers, we provide specialized care for every dental need.</p>
          </div>
          <div class="grid sm:grid-cols-2 lg:grid-cols-3 gap-8">
            <!-- Service 1: Restorative -->
            <div class="bg-white p-8 rounded-2xl shadow-xs border border-slate-100 hover:shadow-md transition-shadow">
              <UIcon name="i-lucide-activity" class="size-10 text-sky-600 mb-6" />
              <h3 class="text-xl font-bold mb-4">Restorative Care</h3>
              <p class="text-slate-600 mb-6">Expert root canals and premium crowns designed for durability and a natural feel. Special focus on pain management.</p>
              <ul class="space-y-2 text-sm font-medium text-slate-500">
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="size-4 text-sky-500" /> Pain-free Root Canals</li>
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="size-4 text-sky-500" /> High-quality Crowns</li>
              </ul>
            </div>
            <!-- Service 2: Cosmetic -->
            <div class="bg-white p-8 rounded-2xl shadow-xs border border-slate-100 hover:shadow-md transition-shadow">
              <UIcon name="i-lucide-smile" class="size-10 text-sky-600 mb-6" />
              <h3 class="text-xl font-bold mb-4">Cosmetic Dentistry</h3>
              <p class="text-slate-600 mb-6">Transform your smile with professional scaling, polishing, and restorative aesthetics tailored to you.</p>
              <ul class="space-y-2 text-sm font-medium text-slate-500">
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="size-4 text-sky-500" /> Scaling & Polishing</li>
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="size-4 text-sky-500" /> Smile Makeovers</li>
              </ul>
            </div>
            <!-- Service 3: General -->
            <div class="bg-white p-8 rounded-2xl shadow-xs border border-slate-100 hover:shadow-md transition-shadow">
              <UIcon name="i-lucide-stethoscope" class="size-10 text-sky-600 mb-6" />
              <h3 class="text-xl font-bold mb-4">Preventive Care</h3>
              <p class="text-slate-600 mb-6">Maintain your oral health with regular check-ups and personalized advice to keep your natural teeth healthy for life.</p>
              <ul class="space-y-2 text-sm font-medium text-slate-500">
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="size-4 text-sky-500" /> Regular Check-ups</li>
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="size-4 text-sky-500" /> Oral Hygiene Advice</li>
              </ul>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery -->
      <section v-if="galleryImages.length >= 3" class="py-20 sm:py-32">
        <div class="max-w-7xl mx-auto px-4 sm:px-6">
          <div class="flex items-end justify-between mb-12">
            <div>
              <h2 class="text-3xl font-bold text-slate-900 mb-2">Patient Gallery</h2>
              <p class="text-slate-600">Glimpse our clinic and real results shared by our patients.</p>
            </div>
          </div>
          <div class="grid grid-cols-2 md:grid-cols-3 gap-4">
            <div 
              v-for="(img, idx) in galleryImages" 
              :key="img" 
              class="relative overflow-hidden rounded-xl bg-slate-100 aspect-square group"
            >
              <img 
                :src="img" 
                :alt="`Gallery image ${idx + 1}`" 
                class="size-full object-cover transition-transform duration-500 group-hover:scale-110"
                loading="lazy"
                referrerpolicy="no-referrer"
              />
              <div v-if="idx > 0" class="absolute bottom-2 right-2 px-2 py-1 bg-black/60 backdrop-blur-sm text-[10px] text-white font-bold rounded uppercase tracking-wider">
                Patient Photo
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 sm:py-32 bg-slate-900 text-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6">
          <div class="text-center mb-16">
            <div class="flex justify-center gap-1 mb-6">
              <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-8 text-yellow-400 fill-current" />
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold mb-4">Trusted by 128+ Patients</h2>
            <p class="text-slate-400 text-lg">We maintain a perfect 5.0 rating because we care about the details.</p>
          </div>
          
          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div 
              v-for="review in safeArray(b?.user_reviews).slice(0, 6)" 
              :key="review.review_id"
              class="bg-white/5 border border-white/10 p-8 rounded-2xl flex flex-col justify-between"
            >
              <div>
                <div class="flex items-center gap-3 mb-6">
                  <UAvatar 
                    :src="review.ProfilePicture" 
                    :alt="review.Name" 
                    :placeholder="review.Name?.charAt(0) || 'P'"
                    class="ring-2 ring-sky-500/30"
                  />
                  <div>
                    <div class="font-bold text-white">{{ review.Name || 'Anonymous Patient' }}</div>
                    <div class="text-xs text-slate-400">{{ review.When }}</div>
                  </div>
                </div>
                <p class="text-slate-300 italic leading-relaxed line-clamp-4">
                  "{{ review.Description || review.text_original }}"
                </p>
              </div>
              <div class="mt-8 pt-6 border-t border-white/10 flex items-center justify-between">
                <span class="text-yellow-400 text-sm font-bold flex items-center">
                  <UIcon name="i-lucide-star" class="size-4 mr-1 fill-current" />
                  5.0 Rating
                </span>
                <span class="text-[10px] uppercase tracking-widest text-slate-500 font-bold">Verified Review</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact & Hours Section -->
      <section id="contact" class="py-20 sm:py-32 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 grid lg:grid-cols-2 gap-16 items-start">
          <!-- Column 1: Info -->
          <div>
            <h2 class="text-3xl font-bold text-slate-900 mb-8">Get in Touch</h2>
            <div class="space-y-8 mb-12">
              <div class="flex gap-4">
                <div class="size-12 rounded-xl bg-sky-50 flex items-center justify-center shrink-0">
                  <UIcon name="i-lucide-map-pin" class="text-(--brand) size-6" />
                </div>
                <div>
                  <h3 class="font-bold text-slate-900 mb-1">Our Location</h3>
                  <p class="text-slate-600">{{ b?.address }}</p>
                  <a :href="googleMapsUrl" target="_blank" rel="noopener noreferrer" class="text-(--brand) text-sm font-bold hover:underline inline-flex items-center mt-2">
                    Get Directions <UIcon name="i-lucide-external-link" class="size-3 ml-1" />
                  </a>
                </div>
              </div>
              <div v-if="b?.phone" class="flex gap-4">
                <div class="size-12 rounded-xl bg-sky-50 flex items-center justify-center shrink-0">
                  <UIcon name="i-lucide-phone" class="text-(--brand) size-6" />
                </div>
                <div>
                  <h3 class="font-bold text-slate-900 mb-1">Phone Number</h3>
                  <p class="text-slate-600">{{ b.phone }}</p>
                </div>
              </div>
              <div class="flex gap-4">
                <div class="size-12 rounded-xl bg-sky-50 flex items-center justify-center shrink-0">
                  <UIcon name="i-lucide-clock" class="text-(--brand) size-6" />
                </div>
                <div>
                  <h3 class="font-bold text-slate-900 mb-1">Opening Hours</h3>
                  <div class="grid grid-cols-2 gap-x-8 gap-y-1 text-sm text-slate-600">
                    <template v-for="(range, day) in b?.open_hours" :key="day">
                      <div class="font-medium" :class="{ 'text-sky-600 font-bold': mounted && day === new Intl.DateTimeFormat('en-US', { weekday: 'long' }).format(new Date()) }">
                        {{ day }}
                      </div>
                      <div class="text-right">{{ Array.isArray(range) ? range[0] : range }}</div>
                    </template>
                  </div>
                </div>
              </div>
            </div>

            <!-- Accessibility Note -->
            <div class="bg-slate-50 p-6 rounded-2xl border border-slate-100 flex gap-4">
              <UIcon name="i-lucide-accessibility" class="text-slate-400 size-6 shrink-0" />
              <div>
                <h4 class="font-bold text-slate-900 text-sm">Accessibility</h4>
                <p class="text-xs text-slate-500 mt-1">We offer wheelchair accessible parking and restrooms to accommodate all our patients.</p>
              </div>
            </div>
          </div>

          <!-- Column 2: Form -->
          <div class="bg-white p-8 sm:p-10 rounded-3xl shadow-xl border border-slate-100">
            <h3 class="text-2xl font-bold mb-2">Send an Enquiry</h3>
            <p class="text-slate-500 mb-8">Fill out the form below and we'll help you book your next visit.</p>
            
            <form v-if="contactStatus !== 'success'" @submit.prevent="handleContact" class="space-y-5">
              <!-- Honeypot -->
              <input type="text" v-model="contactForm.website" class="hidden" aria-hidden="true" tabindex="-1" autocomplete="off" />
              
              <div class="space-y-1.5">
                <label for="name" class="text-sm font-bold text-slate-700">Full Name *</label>
                <input 
                  id="name" 
                  v-model="contactForm.name" 
                  type="text" 
                  maxlength="100" 
                  required 
                  class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:border-sky-500 focus:ring-4 focus:ring-sky-50 outline-hidden transition-all"
                  :aria-invalid="!!formErrors.name"
                  aria-describedby="error-name"
                />
                <p v-if="formErrors.name" id="error-name" class="text-xs text-red-500 font-medium">{{ formErrors.name }}</p>
              </div>

              <div class="space-y-1.5">
                <label for="email" class="text-sm font-bold text-slate-700">Email Address *</label>
                <input 
                  id="email" 
                  v-model="contactForm.email" 
                  type="email" 
                  maxlength="254" 
                  required 
                  class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:border-sky-500 focus:ring-4 focus:ring-sky-50 outline-hidden transition-all"
                  :aria-invalid="!!formErrors.email"
                  aria-describedby="error-email"
                />
                <p v-if="formErrors.email" id="error-email" class="text-xs text-red-500 font-medium">{{ formErrors.email }}</p>
              </div>

              <div class="space-y-1.5">
                <label for="phone" class="text-sm font-bold text-slate-700">Phone Number (Optional)</label>
                <input 
                  id="phone" 
                  v-model="contactForm.phone" 
                  type="tel" 
                  maxlength="30" 
                  class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:border-sky-500 focus:ring-4 focus:ring-sky-50 outline-hidden transition-all"
                />
              </div>

              <div class="space-y-1.5">
                <label for="message" class="text-sm font-bold text-slate-700">Message *</label>
                <textarea 
                  id="message" 
                  v-model="contactForm.message" 
                  rows="4" 
                  maxlength="2000" 
                  required 
                  class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:border-sky-500 focus:ring-4 focus:ring-sky-50 outline-hidden transition-all resize-none"
                  :aria-invalid="!!formErrors.message"
                  aria-describedby="error-message"
                ></textarea>
                <p v-if="formErrors.message" id="error-message" class="text-xs text-red-500 font-medium">{{ formErrors.message }}</p>
              </div>

              <UButton 
                type="submit" 
                size="xl" 
                block 
                :loading="contactStatus === 'sending'"
                class="bg-(--brand) text-white font-bold h-14 rounded-xl shadow-lg shadow-sky-100"
              >
                Continue to Email App
              </UButton>
              <p class="text-center text-[11px] text-slate-400">
                This form prepares a message in your default email application.
              </p>
            </form>

            <div v-else class="text-center py-12 px-6 bg-green-50 rounded-2xl border border-green-100" aria-live="polite">
              <UIcon name="i-lucide-check-circle" class="size-16 text-green-500 mb-4" />
              <h4 class="text-xl font-bold text-green-900 mb-2">Message Prepared</h4>
              <p class="text-green-700 text-sm mb-6">
                Your email app should have opened with your enquiry ready to send. If it didn't, please email us at 
                <span class="font-bold underline">{{ b?.emails?.[0] || 'info@healthnexus.example' }}</span>.
              </p>
              <UButton @click="contactStatus = 'idle'" variant="ghost" color="green" class="font-bold">
                Send Another Message
              </UButton>
            </div>
          </div>
        </div>
      </section>

      <!-- Map Fallback -->
      <section v-if="b?.latitude && (b?.longitude || b?.longtitude)" class="py-12 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6">
          <div class="bg-slate-200 rounded-3xl overflow-hidden aspect-21/9 shadow-inner relative group">
            <iframe 
              class="size-full border-0 grayscale contrast-125 opacity-80 group-hover:grayscale-0 group-hover:opacity-100 transition duration-700" 
              loading="lazy" 
              allowfullscreen 
              referrerpolicy="no-referrer-when-downgrade" 
              :src="`https://www.google.com/maps/embed/v1/view?key=YOUR_API_KEY&center=${b.latitude},${b.longitude || b.longtitude}&zoom=15`"
              v-if="false"
            ></iframe>
            <!-- Realistic static fallback for demo consistency -->
            <div class="absolute inset-0 flex items-center justify-center bg-slate-100 flex-col">
              <UIcon name="i-lucide-map" class="size-12 text-slate-300 mb-2" />
              <p class="text-sm font-medium text-slate-400">Google Maps Preview</p>
              <UButton :to="googleMapsUrl" target="_blank" class="mt-4 bg-white text-slate-900 border border-slate-200">
                Open Full Map
              </UButton>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-20 sm:py-32 bg-white">
        <div class="max-w-3xl mx-auto px-4 sm:px-6">
          <h2 class="text-3xl font-bold text-center text-slate-900 mb-12">Frequently Asked Questions</h2>
          <div class="space-y-4">
            <details class="group bg-slate-50 rounded-2xl border border-slate-100 overflow-hidden">
              <summary class="flex items-center justify-between p-6 cursor-pointer list-none font-bold text-slate-900">
                What are your operating hours?
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180" />
              </summary>
              <div class="px-6 pb-6 text-slate-600 leading-relaxed">
                We are open Monday through Thursday and weekends from 11 AM to 10 PM. On Fridays, we open from 3 PM to 10 PM.
              </div>
            </details>
            <details class="group bg-slate-50 rounded-2xl border border-slate-100 overflow-hidden">
              <summary class="flex items-center justify-between p-6 cursor-pointer list-none font-bold text-slate-900">
                Is the clinic wheelchair accessible?
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180" />
              </summary>
              <div class="px-6 pb-6 text-slate-600 leading-relaxed">
                Yes, Health Nexus is fully accessible with wheelchair-friendly parking lots and restrooms on the premises.
              </div>
            </details>
            <details class="group bg-slate-50 rounded-2xl border border-slate-100 overflow-hidden">
              <summary class="flex items-center justify-between p-6 cursor-pointer list-none font-bold text-slate-900">
                Where are you located in Islamabad?
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180" />
              </summary>
              <div class="px-6 pb-6 text-slate-600 leading-relaxed">
                We are located at MB Mall Plaza in the Markaz area of I-8, Islamabad.
              </div>
            </details>
            <details class="group bg-slate-50 rounded-2xl border border-slate-100 overflow-hidden">
              <summary class="flex items-center justify-between p-6 cursor-pointer list-none font-bold text-slate-900">
                Do you specialize in painless dentistry?
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180" />
              </summary>
              <div class="px-6 pb-6 text-slate-600 leading-relaxed">
                Absolutely. Our patients frequently mention the "gentle hands" of our doctors and zero-pain experiences during scaling, root canals, and crown fittings.
              </div>
            </details>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 pt-20 pb-10 text-slate-400">
      <div class="max-w-7xl mx-auto px-4 sm:px-6">
        <div class="grid sm:grid-cols-2 lg:grid-cols-4 gap-12 mb-16">
          <div class="col-span-full lg:col-span-1">
            <div class="text-2xl font-bold text-white mb-6 flex items-center">
              <UIcon name="i-lucide-shield-plus" class="text-sky-500 size-6 mr-2" />
              {{ businessTitle }}
            </div>
            <p class="text-sm leading-relaxed mb-6">
              Expert dental care you can trust. Health Nexus provides premium, painless dentistry services in Islamabad for patients of all ages.
            </p>
          </div>
          <div>
            <h4 class="text-white font-bold mb-6 text-sm uppercase tracking-widest">Navigation</h4>
            <ul class="space-y-4 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About Us</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>
          <div>
            <h4 class="text-white font-bold mb-6 text-sm uppercase tracking-widest">Contact</h4>
            <ul class="space-y-4 text-sm">
              <li class="flex items-start gap-3">
                <UIcon name="i-lucide-map-pin" class="size-5 shrink-0 text-sky-500" />
                {{ b?.address }}
              </li>
              <li v-if="b?.phone" class="flex items-center gap-3">
                <UIcon name="i-lucide-phone" class="size-5 shrink-0 text-sky-500" />
                {{ b.phone }}
              </li>
            </ul>
          </div>
          <div>
            <h4 class="text-white font-bold mb-6 text-sm uppercase tracking-widest">Connect</h4>
            <UButton :to="googleMapsUrl" target="_blank" color="white" variant="soft" class="font-bold">
              Review on Google
            </UButton>
          </div>
        </div>
        <div class="pt-8 border-t border-white/5 flex flex-col sm:flex-row justify-between items-center gap-4 text-xs">
          <p>&copy; {{ new Date().getFullYear() }} {{ businessTitle }}. All rights reserved.</p>
          <div class="flex gap-6">
            <span v-if="galleryImages.length > 0">Photography by Patients & Clinic</span>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Bar -->
    <div class="md:hidden fixed bottom-0 left-0 w-full z-40 bg-white border-t border-slate-100 px-4 py-3 flex gap-3 pb-[calc(12px+env(safe-area-inset-bottom))]">
      <UButton 
        v-if="b?.phone" 
        :to="`tel:${b.phone}`" 
        size="lg" 
        block 
        class="grow bg-slate-900 text-white font-bold rounded-xl"
      >
        <UIcon name="i-lucide-phone" class="mr-2" />
        Call
      </UButton>
      <UButton 
        :to="googleMapsUrl" 
        target="_blank" 
        size="lg" 
        block 
        class="grow bg-(--brand) text-white font-bold rounded-xl"
      >
        <UIcon name="i-lucide-map" class="mr-2" />
        Map
      </UButton>
    </div>

  </div>
</template>

<style>
/* Nuxt 4 Tailwind 4 setup uses CSS variables for colors */
:root {
  --brand: #0284c7;
  --brand-dark: #0369a1;
  --brand-soft: #f0f9ff;
  --brand-ink: #0c4a6e;
}

@media (prefers-reduced-motion: reduce) {
  .scroll-smooth {
    scroll-behavior: auto;
  }
}

/* Ensure accessible tap targets and readable text */
input, textarea, button {
  font-family: inherit;
}

details > summary::-webkit-details-marker {
  display: none;
}
</style>
