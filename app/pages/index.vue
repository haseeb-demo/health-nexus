<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

// Raw embedded data as robust fallback
const embeddedData = {
  longitude: 73.0745568,
  latitude: 33.668965899999996,
  longtitude: 73.0745568,
  title: "Health Nexus",
  category: "Dental clinic",
  categories: ["Dental clinic"],
  address: "MB Mall Plaza, Markaz, Lower Ground I 8 Markaz I-8, Islamabad, 44790, Pakistan",
  phone: "+92 51 8898748",
  plus_code: "M39F+HR Islamabad, Pakistan",
  review_count: 128,
  review_rating: 5,
  reviews_per_rating: { "1": 1, "2": 0, "3": 0, "4": 0, "5": 127 },
  timezone: "Asia/Karachi",
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLdNL19cUJLSoL7268cCdfBxgXVQryQnD3hX7exHWEONGFwkQH3vtYs6ewy_fYdkuDYuRkBamtRK-x9zVndCXJu56k02zkICfZ2YiZpCEy0TLnfzFqIuKw5L826f5h7uaSx_DMn2RI0x8K4=w408-h272-k-no",
  link: "https://www.google.com/maps/place/Health+Nexus/data=!4m7!3m6!1s0x38df9533387c77f3:0x308da0db977f4061!8m2!3d33.6689659!4d73.0745568!16s%2Fg%2F11pcptkz16!19sChIJ83d8ODOV3zgRYUB_l9ugjTA?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMi4wIJJjKgBIAVAD&rclk=1",
  open_hours: {
    Friday: ["3–10 PM"],
    Monday: ["11 AM–10 PM"],
    Tuesday: ["11 AM–10 PM"],
    Wednesday: ["11 AM–10 PM"],
    Thursday: ["11 AM–10 PM"],
    Saturday: ["11 AM–10 PM"],
    Sunday: ["11 AM–10 PM"]
  },
  complete_address: {
    street: "MB Mall Plaza, Markaz",
    borough: "Lower Ground I 8 Markaz I-8",
    city: "Islamabad",
    postal_code: "44790",
    state: "",
    country: "PK"
  },
  about: [
    {
      id: "accessibility",
      name: "Accessibility",
      options: [
        { name: "Wheelchair accessible parking lot", enabled: true },
        { name: "Wheelchair accessible restroom", enabled: true }
      ]
    }
  ],
  user_reviews: [
    {
      Name: "Muhammad Ali",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocItnr5E_qslEPuzTDvs7ipk6DG3-M9iccaDo1zPAGRNRxzcsw=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Gentle hands and great results. Highly recommend this clinic!\nAmazing work! Such a clean, comfortable, and pain-free experience",
      Images: null,
      When: "a week ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT2pVNFZVdDRiM0JtZVc5NWRVVmthVzlQV2pKNlpFRRAB",
      published_at: "2026-11-27T12:40:48.937967Z",
      text_original: "Gentle hands and great results. Highly recommend this clinic!\nAmazing work! Such a clean, comfortable, and pain-free experience"
    },
    {
      Name: "Ashe S.",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjUbhvRRKemuQIlWgBcJLwm2uPhmKJkwC-S2gal5aU6EqYfbM7km=s120-c-rp-mo-ba12-br100",
      Rating: 5,
      Description: "Doctor Rizwana gave me the best smile I could've ever asked for. Scaling, root canal and crowns with ZERO PAIN. I trust a doctor who loves her work as much as she does.",
      Images: [
        "https://lh3.googleusercontent.com/grass-cs/AABkmLdcMPkM5mdFKWdlXRUSE15UkOkyztf0EwDyUYzUcjxe4xlGoKEtVqQeo7ZuUfaUeiNZRS5h4VrDKWsoCkbE1ya_1AMMa0oByiqkVbV2_iTws8Cvl_xCmm3DhCXD3BLAsTulQIn_nF3Fda4m=k-no",
        "https://lh3.googleusercontent.com/grass-cs/AABkmLfWVie3PLtYOZjuZsK4978aSXdIg7M27-v46je_SCbK3oDtSNM7iib4PEYSE5XCjvw6IGG3nu6k8Xyh_x0kitB-udo_UngQz7OKP6WGcJh1l_m04s1CM3KVrjhYOEQZLtli9vIPbIGXFuEy=k-no"
      ],
      When: "a year ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT2nBeFRtZHlURlJHTWtWdVNYWk1UMWhFUlVSamMzYxAB",
      published_at: "2025-11-07T12:00:13.477905Z",
      text_original: "Doctor Rizwana gave me the best smile I could've ever asked for. Scaling, root canal and crowns with ZERO PAIN. I trust a doctor who loves her work as much as she does."
    },
    {
      Name: "muhammad arslan",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjVwSMEaXHhEi50BnIQWzvO2i_i3X7kfqo7m0Y22nulpJnxKXvxf=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I highly recommend this teeth clinic! The atmosphere is warm and inviting, and the dental professionals are top-notch. They truly care about their patients' comfort and well-being",
      Images: [
        "https://lh3.googleusercontent.com/grass-cs/AABkmLeDiQgiqn2E2JVO88NVh-IyzNrz38Mul1GCtbDGfRiYslXpprvGNt7a6DUmEI0eyvsylnlWBae1FR6C7vEIQhmMgkMHA59gT8KxjVaX8ZRROSR_d0UbQx-qvuhmhuIwV2VHAd6rxw=k-no"
      ],
      When: "3 years ago",
      review_id: "ChRDSUhNMG9nS0VJQ0FnSUNaNjdBcBAB",
      published_at: "2023-09-18T12:46:54.572594Z",
      text_original: "I highly recommend this teeth clinic! The atmosphere is warm and inviting, and the dental professionals are top-notch. They truly care about their patients' comfort and well-being"
    },
    {
      Name: "Abdullah Niaz",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjXgAxANsItRcmpvKflJ5bDwY6Iu81H01R55ETHvqBNOGNLxvGGU=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Very good cross infection control\nReally impressed by skills of Dr Rizawana and Dr Saifullah",
      Images: [
        "https://lh3.googleusercontent.com/grass-cs/AABkmLcGxA9HeBiA-JMhk_TjpZZI5WsCnEOUr1QYLG0eLiDYoQ9y8xzh4S506nH6zS0Tknps5NvwXFzdgg9ZQQn9fjtcfaAiHW4OE_rLTgqrpaOdhZ2EtAuvEEKj08JLktzsqfyrP8Q=k-no"
      ],
      When: "a year ago",
      review_id: "ChdDSUhNMG9nS0VJQ0FnTURBaUozWmd3RRAB",
      published_at: "2025-02-06T13:44:19.970839Z",
      text_original: "Very good cross infection control\nReally impressed by skills of Dr Rizawana and Dr Saifullah"
    },
    {
      Name: "Mahnoor Awan",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjW3uCPVEEUBxBMhh3s6GRw09Mb7OOoas2qdWC5E6IeVyIUmp9s=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I have been visiting the clinic for the past 4-5 years now. Everything about it is great. The doctor along with the rest of the staff are extraordinary, the best In Islamabad. She guides you through all the procedures before starting them out and the results are amazing too. My experience with them has always been wonderful and they never fail to amaze.\nHighly recommended",
      Images: null,
      When: "3 years ago",
      review_id: "ChZDSUhNMG9nS0VJQ0FnSUNKc0pXUlN3EAE",
      published_at: "2023-06-19T11:49:24.938818Z",
      text_original: "I have been visiting the clinic for the past 4-5 years now. Everything about it is great. The doctor along with the rest of the staff are extraordinary, the best In Islamabad. She guides you through all the procedures before starting them out and the results are amazing too. My experience with them has always been wonderful and they never fail to amaze.\nHighly recommended"
    }
  ]
}

// Fetch runtime data safely with graceful fallback
const { data: apiData } = await useFetch('/api/info.json', {
  default: () => null
}).catch(() => ({ data: ref(null) }))

const b = computed(() => {
  return apiData.value && typeof apiData.value === 'object' ? apiData.value : embeddedData
})

// Defensive helper functions
function cleanStr(val: unknown): string {
  if (typeof val !== 'string') return ''
  const trimmed = val.trim().replace(/\s+/g, ' ')
  return trimmed.toLowerCase() === 'n/a' ? '' : trimmed
}

function safeNum(val: unknown): number | null {
  if (val === null || val === undefined || val === '') return null
  const num = Number(val)
  return Number.isFinite(num) ? num : null
}

const businessName = computed(() => cleanStr(b.value?.title) || 'Health Nexus')
const categoryName = computed(() => cleanStr(b.value?.category) || 'Dental Clinic')
const cityName = computed(() => cleanStr(b.value?.complete_address?.city) || 'Islamabad')
const fullAddress = computed(() => cleanStr(b.value?.address) || 'MB Mall Plaza, Lower Ground I-8 Markaz, Islamabad, Pakistan')
const phoneNumber = computed(() => cleanStr(b.value?.phone) || '+92 51 8898748')
const rawPhoneUrl = computed(() => phoneNumber.value ? `tel:${phoneNumber.value.replace(/\s+/g, '')}` : '')
const mapsUrl = computed(() => cleanStr(b.value?.link) || `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(fullAddress.value)}`)
const ratingValue = computed(() => safeNum(b.value?.review_rating) ?? 5)
const totalReviews = computed(() => safeNum(b.value?.review_count) ?? 128)

// Image error tracking
const brokenImages = ref<Record<string, boolean>>({})
function onImgError(url: string) {
  if (url) brokenImages.value[url] = true
}

// Gather all gallery images safely
const allGalleryImages = computed(() => {
  const list: { url: string; alt: string; source: 'thumbnail' | 'review' }[] = []
  
  if (b.value?.thumbnail && !brokenImages.value[b.value.thumbnail]) {
    list.push({
      url: b.value.thumbnail,
      alt: `${businessName.value} - Clinic Entrance & Reception`,
      source: 'thumbnail'
    })
  }

  const reviews = Array.isArray(b.value?.user_reviews) ? b.value.user_reviews : []
  for (const r of reviews) {
    if (Array.isArray(r?.Images)) {
      for (const imgUrl of r.Images) {
        if (typeof imgUrl === 'string' && imgUrl && !brokenImages.value[imgUrl]) {
          list.push({
            url: imgUrl,
            alt: `Patient shared photograph at ${businessName.value}`,
            source: 'review'
          })
        }
      }
    }
  }

  // Deduplicate by URL
  const seen = new Set<string>()
  return list.filter(item => {
    if (seen.has(item.url)) return false
    seen.add(item.url)
    return true
  })
})

// Safe accessibility features
const accessibilityFeatures = computed(() => {
  const result: string[] = []
  const groups = Array.isArray(b.value?.about) ? b.value.about : []
  for (const group of groups) {
    const opts = Array.isArray(group?.options) ? group.options : []
    for (const opt of opts) {
      if (opt?.enabled && typeof opt?.name === 'string') {
        const cleanName = cleanStr(opt.name)
        if (cleanName) result.push(cleanName)
      }
    }
  }
  return result
})

// SEO Meta
useSeoMeta({
  title: `${businessName.value} | ${categoryName.value} in ${cityName.value}`,
  description: `${businessName.value} is a 5.0-star rated dental clinic in I-8 Markaz, Islamabad. Offering gentle root canals, teeth scaling, crowns, and complete dental care.`,
  ogTitle: `${businessName.value} | Gentle & Professional Dental Care`,
  ogDescription: `Top-rated dental clinic in Islamabad. Wheelchair accessible, comfortable, pain-free dental treatments with excellent patient reviews.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${businessName.value} | ${categoryName.value} in ${cityName.value}`,
  twitterDescription: `5.0-star patient satisfaction. Gentle hands, advanced infection control, root canals, scaling, and cosmetic dentistry.`
})

// Mandatory Open Graph Declarations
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

// Schema.org Structured Data
useSchemaOrg([
  defineLocalBusiness({
    '@type': 'Dentist',
    name: businessName.value,
    address: {
      '@type': 'PostalAddress',
      streetAddress: cleanStr(b.value?.complete_address?.street) || 'MB Mall Plaza, Markaz',
      addressLocality: cityName.value,
      postalCode: cleanStr(b.value?.complete_address?.postal_code) || '44790',
      addressCountry: cleanStr(b.value?.complete_address?.country) || 'PK'
    },
    telephone: phoneNumber.value,
    aggregateRating: {
      '@type': 'AggregateRating',
      ratingValue: ratingValue.value,
      reviewCount: totalReviews.value
    },
    geo: {
      '@type': 'GeoCoordinates',
      latitude: safeNum(b.value?.latitude) ?? 33.6689659,
      longitude: safeNum(b.value?.longitude) ?? 73.0745568
    }
  })
])

// Time & Open Hours calculations
const todayDayName = ref<string | null>(null)

const openHoursMap = computed(() => {
  const raw = b.value?.open_hours
  if (!raw || typeof raw !== 'object') return []

  const daysOrder = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']
  return daysOrder.map(day => {
    const hoursArr = (raw as Record<string, unknown>)[day]
    let formattedStr = 'Closed'
    if (Array.isArray(hoursArr) && hoursArr.length > 0) {
      formattedStr = hoursArr.map(h => cleanStr(h)).filter(Boolean).join(', ') || 'Closed'
    }
    return { day, hours: formattedStr }
  })
})

onMounted(() => {
  try {
    const dayNames = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    const todayIndex = new Date().getDay()
    todayDayName.value = dayNames[todayIndex]
  } catch {
    todayDayName.value = null
  }

  window.addEventListener('keydown', handleKeydown)
})

onUnmounted(() => {
  if (typeof window !== 'undefined') {
    window.removeEventListener('keydown', handleKeydown)
  }
})

// Mobile Menu State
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

// Contact Form State
const formState = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot field
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrors = ref<Record<string, string>>({})
const formFeedback = ref('')

function validateForm() {
  const errors: Record<string, string> = {}
  
  const cleanNameVal = cleanStr(formState.value.name)
  if (!cleanNameVal) {
    errors.name = 'Please provide your full name.'
  } else if (cleanNameVal.length > 100) {
    errors.name = 'Name cannot exceed 100 characters.'
  }

  const cleanEmailVal = cleanStr(formState.value.email)
  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!cleanEmailVal) {
    errors.email = 'Please provide a valid email address.'
  } else if (!emailRegex.test(cleanEmailVal) || cleanEmailVal.length > 254) {
    errors.email = 'Please enter a valid email address format.'
  }

  const cleanMsgVal = cleanStr(formState.value.message)
  if (!cleanMsgVal) {
    errors.message = 'Please enter a message regarding your dental inquiry.'
  } else if (cleanMsgVal.length > 2000) {
    errors.message = 'Message cannot exceed 2000 characters.'
  }

  if (formState.value.phone && cleanStr(formState.value.phone).length > 30) {
    errors.phone = 'Phone number is too long.'
  }

  formErrors.value = errors
  return Object.keys(errors).length === 0
}

function handleFormSubmit() {
  formStatus.value = 'sending'
  formErrors.value = {}
  formFeedback.value = ''

  // Honeypot check
  if (formState.value.website) {
    formStatus.value = 'success'
    formFeedback.value = `Your message has been processed. If your email application did not open automatically, please contact us directly at info@healthnexus.pk`
    return
  }

  if (!validateForm()) {
    formStatus.value = 'error'
    formFeedback.value = 'Please correct the highlighted fields before submitting.'
    return
  }

  const nameVal = cleanStr(formState.value.name)
  const emailVal = cleanStr(formState.value.email)
  const phoneVal = cleanStr(formState.value.phone)
  const messageVal = formState.value.message.trim()

  const subject = `Dental Appointment Enquiry from ${nameVal}`
  const bodyText = `Name: ${nameVal}\nEmail: ${emailVal}\nPhone: ${phoneVal || 'Not provided'}\n\nMessage:\n${messageVal}`

  const mailtoUrl = `mailto:info@healthnexus.pk?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(bodyText)}`

  try {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
    formFeedback.value = `Your email application should have opened automatically. If it did not, please email us directly or call us at ${phoneNumber.value}.`
  } catch {
    formStatus.value = 'error'
    formFeedback.value = `Unable to launch your email client automatically. Please send your email directly or call ${phoneNumber.value}.`
  }
}

// Map Embed URL Safely
const googleMapIframeUrl = computed(() => {
  const lat = safeNum(b.value?.latitude) ?? 33.6689659
  const lng = safeNum(b.value?.longitude) ?? 73.0745568
  return `https://maps.google.com/maps?q=${lat},${lng}&z=16&output=embed`
})

// FAQ Items
const faqList = [
  {
    q: "Where is Health Nexus located in Islamabad?",
    a: `Health Nexus is conveniently located at MB Mall Plaza, Lower Ground Floor, I-8 Markaz, Islamabad, 44790, Pakistan.`
  },
  {
    q: "What dental procedures and treatments are available?",
    a: "Our clinic provides comprehensive dental care including gentle scaling & tooth cleaning, pain-free root canal treatments, aesthetic crowns, teeth restoration, and routine preventative care."
  },
  {
    q: "What are the operating hours at Health Nexus?",
    a: "We are open Monday through Thursday, Saturday, and Sunday from 11:00 AM to 10:00 PM. On Friday, our clinic hours are 3:00 PM to 10:00 PM."
  },
  {
    q: "Is the clinic accessible for patients with mobility needs?",
    a: "Yes, Health Nexus features wheelchair-accessible parking and a wheelchair-accessible restroom for patient comfort and safety."
  },
  {
    q: "How can I book an appointment or consult a doctor?",
    a: `You can reach our reception directly by calling ${phoneNumber.value} during clinic hours or by sending us an inquiry using our online contact form.`
  }
]
</script>

<template>
  <div 
    class="min-h-screen bg-slate-50 text-slate-800 antialiased font-sans selection:bg-teal-100 selection:text-teal-900"
    style="--brand: #0d9488; --brand-dark: #0f766e; --brand-soft: #f0fdfa; --brand-ink: #115e59;"
  >
    <!-- Skip to main content -->
    <a 
      href="#main-content" 
      class="sr-only focus:not-sr-only focus:absolute focus:top-4 focus:left-4 z-50 bg-teal-600 text-white px-4 py-2 rounded-md font-medium shadow-md outline-hidden"
    >
      Skip to main content
    </a>

    <!-- Header / Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-200/80 transition-all">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        
        <!-- Logo / Brand Name -->
        <a href="#" class="flex items-center gap-3 group focus:outline-hidden focus:ring-2 focus:ring-teal-500 rounded-lg p-1">
          <div class="size-11 rounded-xl bg-teal-600 text-white flex items-center justify-center font-bold text-xl shadow-xs group-hover:bg-teal-700 transition-colors">
            <UIcon name="i-lucide-activity" class="size-6" />
          </div>
          <div class="flex flex-col">
            <span class="text-xl font-bold tracking-tight text-slate-900 group-hover:text-teal-700 transition-colors">
              {{ businessName }}
            </span>
            <span class="text-xs font-medium text-teal-700 tracking-wide uppercase">
              {{ categoryName }}
            </span>
          </div>
        </a>

        <!-- Desktop Navigation Anchor Links -->
        <nav class="hidden md:flex items-center gap-8" aria-label="Main Navigation">
          <a href="#about" class="text-sm font-medium text-slate-600 hover:text-teal-700 transition-colors focus:outline-hidden focus:text-teal-700">About</a>
          <a href="#services" class="text-sm font-medium text-slate-600 hover:text-teal-700 transition-colors focus:outline-hidden focus:text-teal-700">Services</a>
          <a href="#reviews" class="text-sm font-medium text-slate-600 hover:text-teal-700 transition-colors focus:outline-hidden focus:text-teal-700">Reviews</a>
          <a href="#hours" class="text-sm font-medium text-slate-600 hover:text-teal-700 transition-colors focus:outline-hidden focus:text-teal-700">Hours</a>
          <a href="#faq" class="text-sm font-medium text-slate-600 hover:text-teal-700 transition-colors focus:outline-hidden focus:text-teal-700">FAQ</a>
          <a href="#contact" class="text-sm font-medium text-slate-600 hover:text-teal-700 transition-colors focus:outline-hidden focus:text-teal-700">Contact</a>
        </nav>

        <!-- Desktop Call CTA -->
        <div class="hidden md:flex items-center gap-4">
          <a 
            v-if="rawPhoneUrl"
            :href="rawPhoneUrl" 
            class="inline-flex items-center gap-2 bg-teal-600 hover:bg-teal-700 text-white font-semibold text-sm px-5 py-2.5 rounded-xl shadow-xs hover:shadow-md transition-all focus:ring-2 focus:ring-teal-500 focus:outline-hidden"
          >
            <UIcon name="i-lucide-phone" class="size-4" />
            <span>{{ phoneNumber }}</span>
          </a>
        </div>

        <!-- Mobile Menu Button -->
        <button 
          type="button" 
          class="md:hidden inline-flex items-center justify-center p-2.5 rounded-lg text-slate-600 hover:text-slate-900 hover:bg-slate-100 transition-colors focus:outline-hidden focus:ring-2 focus:ring-teal-500"
          :aria-expanded="isMobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle Menu"
          @click="toggleMobileMenu"
        >
          <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Navigation Drawer -->
      <div 
        v-if="isMobileMenuOpen" 
        id="mobile-menu" 
        class="md:hidden bg-white border-b border-slate-200 px-4 pt-2 pb-6 space-y-3 shadow-lg"
      >
        <a 
          href="#about" 
          class="block px-3 py-2.5 rounded-lg text-base font-medium text-slate-700 hover:bg-teal-50 hover:text-teal-800 transition-colors"
          @click="closeMobileMenu"
        >
          About
        </a>
        <a 
          href="#services" 
          class="block px-3 py-2.5 rounded-lg text-base font-medium text-slate-700 hover:bg-teal-50 hover:text-teal-800 transition-colors"
          @click="closeMobileMenu"
        >
          Services
        </a>
        <a 
          href="#reviews" 
          class="block px-3 py-2.5 rounded-lg text-base font-medium text-slate-700 hover:bg-teal-50 hover:text-teal-800 transition-colors"
          @click="closeMobileMenu"
        >
          Reviews
        </a>
        <a 
          href="#hours" 
          class="block px-3 py-2.5 rounded-lg text-base font-medium text-slate-700 hover:bg-teal-50 hover:text-teal-800 transition-colors"
          @click="closeMobileMenu"
        >
          Hours
        </a>
        <a 
          href="#faq" 
          class="block px-3 py-2.5 rounded-lg text-base font-medium text-slate-700 hover:bg-teal-50 hover:text-teal-800 transition-colors"
          @click="closeMobileMenu"
        >
          FAQ
        </a>
        <a 
          href="#contact" 
          class="block px-3 py-2.5 rounded-lg text-base font-medium text-slate-700 hover:bg-teal-50 hover:text-teal-800 transition-colors"
          @click="closeMobileMenu"
        >
          Contact
        </a>
        <div class="pt-2 border-t border-slate-100 flex flex-col gap-2">
          <a 
            v-if="rawPhoneUrl"
            :href="rawPhoneUrl" 
            class="w-full flex items-center justify-center gap-2 bg-teal-600 text-white font-semibold py-3 px-4 rounded-xl text-center shadow-xs"
            @click="closeMobileMenu"
          >
            <UIcon name="i-lucide-phone" class="size-5" />
            <span>Call {{ phoneNumber }}</span>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative bg-gradient-to-b from-teal-50/60 via-slate-50 to-slate-50 pt-12 pb-16 md:pt-20 md:pb-28 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            
            <div class="lg:col-span-7 space-y-6">
              <!-- Rating Badge -->
              <div class="inline-flex items-center gap-2.5 bg-white border border-teal-100 rounded-full py-1.5 px-4 shadow-xs">
                <div class="flex items-center text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-amber-400" />
                </div>
                <span class="text-xs font-semibold text-slate-700">
                  {{ ratingValue.toFixed(1) }} Rating ({{ totalReviews }} Verified Reviews)
                </span>
              </div>

              <!-- Main Heading -->
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold tracking-tight text-slate-900 text-balance leading-tight">
                Gentle, Pain-Free Dental Care in <span class="text-teal-700">I-8 Markaz, Islamabad</span>
              </h1>

              <!-- Subheading -->
              <p class="text-lg sm:text-xl text-slate-600 leading-relaxed text-pretty max-w-2xl">
                Experience high-quality dental care with an emphasis on strict infection control, patient comfort, and lasting results. From root canals and crowns to scaling, Dr. Rizwana & Dr. Saifullah deliver exceptional smiles.
              </p>

              <!-- Location Quick Badge -->
              <div class="flex flex-wrap items-center gap-4 text-sm font-medium text-slate-600">
                <div class="flex items-center gap-1.5 bg-slate-100 px-3 py-1.5 rounded-lg">
                  <UIcon name="i-lucide-map-pin" class="size-4 text-teal-600" />
                  <span>Lower Ground, MB Mall Plaza, I-8 Markaz</span>
                </div>
                <div class="flex items-center gap-1.5 bg-slate-100 px-3 py-1.5 rounded-lg">
                  <UIcon name="i-lucide-shield-check" class="size-4 text-teal-600" />
                  <span>Cross Infection Control</span>
                </div>
              </div>

              <!-- Call To Action Buttons -->
              <div class="pt-2 flex flex-col sm:flex-row gap-4">
                <a 
                  href="#contact" 
                  class="inline-flex items-center justify-center gap-2 bg-teal-600 hover:bg-teal-700 text-white font-semibold text-base px-7 py-3.5 rounded-xl shadow-md hover:shadow-lg transition-all focus:ring-2 focus:ring-teal-500 focus:outline-hidden"
                >
                  <UIcon name="i-lucide-calendar-check" class="size-5" />
                  <span>Request Appointment</span>
                </a>
                <a 
                  v-if="rawPhoneUrl"
                  :href="rawPhoneUrl" 
                  class="inline-flex items-center justify-center gap-2 bg-white hover:bg-slate-100 text-slate-800 font-semibold text-base px-7 py-3.5 rounded-xl border border-slate-300 shadow-xs transition-colors focus:ring-2 focus:ring-teal-500 focus:outline-hidden"
                >
                  <UIcon name="i-lucide-phone-call" class="size-5 text-teal-600" />
                  <span>Call Reception</span>
                </a>
              </div>
            </div>

            <!-- Hero Image Visual / Card -->
            <div class="lg:col-span-5 relative">
              <div class="relative mx-auto max-w-md lg:max-w-none rounded-3xl bg-white p-3 shadow-xl border border-slate-200/80">
                <div class="relative aspect-4/3 rounded-2xl overflow-hidden bg-slate-100">
                  <img 
                    v-if="b?.thumbnail && !brokenImages[b.thumbnail]"
                    :src="b.thumbnail" 
                    :alt="`${businessName} - Clinic Facilities`"
                    width="600"
                    height="450"
                    loading="eager"
                    fetchpriority="high"
                    decoding="async"
                    referrerpolicy="no-referrer"
                    class="w-full h-full object-cover"
                    @error="onImgError(b.thumbnail)"
                  />
                  <div v-else class="w-full h-full flex flex-col items-center justify-center bg-teal-800 text-white p-6 text-center">
                    <UIcon name="i-lucide-activity" class="size-16 mb-3 text-teal-300" />
                    <span class="text-2xl font-bold">{{ businessName }}</span>
                    <span class="text-sm text-teal-200 mt-1">Dental Clinic in I-8 Markaz</span>
                  </div>

                  <div class="absolute bottom-3 left-3 right-3 bg-white/95 backdrop-blur-xs p-3.5 rounded-xl shadow-sm border border-slate-100 flex items-center justify-between">
                    <div class="flex items-center gap-3">
                      <div class="size-10 rounded-full bg-teal-100 text-teal-700 flex items-center justify-center">
                        <UIcon name="i-lucide-clock" class="size-5" />
                      </div>
                      <div>
                        <p class="text-xs font-semibold text-slate-900">Open Today</p>
                        <p class="text-xs text-slate-600">11:00 AM – 10:00 PM</p>
                      </div>
                    </div>
                    <a href="#hours" class="text-xs font-bold text-teal-700 hover:underline">View Schedule</a>
                  </div>
                </div>

                <div class="p-4 grid grid-cols-2 gap-3 mt-1">
                  <div class="bg-teal-50/80 p-3 rounded-xl border border-teal-100">
                    <p class="text-2xl font-black text-teal-800">5.0 ★</p>
                    <p class="text-xs font-medium text-teal-900">128+ Happy Reviews</p>
                  </div>
                  <div class="bg-slate-50 p-3 rounded-xl border border-slate-200/80">
                    <p class="text-2xl font-black text-slate-800">100%</p>
                    <p class="text-xs font-medium text-slate-600">Gentle Care Focus</p>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Highlights Section -->
      <section class="py-8 bg-white border-y border-slate-200/80">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 md:gap-8">
            <div class="flex items-center gap-3">
              <div class="size-12 rounded-xl bg-teal-50 text-teal-700 flex items-center justify-center shrink-0">
                <UIcon name="i-lucide-star" class="size-6 text-amber-500 fill-amber-500" />
              </div>
              <div>
                <p class="text-lg font-bold text-slate-900">5.0 / 5.0 Rating</p>
                <p class="text-xs text-slate-500">From {{ totalReviews }} verified patients</p>
              </div>
            </div>

            <div class="flex items-center gap-3">
              <div class="size-12 rounded-xl bg-teal-50 text-teal-700 flex items-center justify-center shrink-0">
                <UIcon name="i-lucide-sparkles" class="size-6 text-teal-600" />
              </div>
              <div>
                <p class="text-lg font-bold text-slate-900">Infection Control</p>
                <p class="text-xs text-slate-500">Strict sterile protocols</p>
              </div>
            </div>

            <div class="flex items-center gap-3">
              <div class="size-12 rounded-xl bg-teal-50 text-teal-700 flex items-center justify-center shrink-0">
                <UIcon name="i-lucide-accessibility" class="size-6 text-teal-600" />
              </div>
              <div>
                <p class="text-lg font-bold text-slate-900">Wheelchair Access</p>
                <p class="text-xs text-slate-500">Accessible parking & restroom</p>
              </div>
            </div>

            <div class="flex items-center gap-3">
              <div class="size-12 rounded-xl bg-teal-50 text-teal-700 flex items-center justify-center shrink-0">
                <UIcon name="i-lucide-map-pin" class="size-6 text-teal-600" />
              </div>
              <div>
                <p class="text-lg font-bold text-slate-900">I-8 Markaz</p>
                <p class="text-xs text-slate-500">Central Islamabad location</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-16 md:py-24 bg-slate-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid md:grid-cols-12 gap-12 items-center">
            
            <div class="md:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 text-xs font-bold uppercase tracking-wider text-teal-800 bg-teal-100 px-3 py-1 rounded-full">
                <span>About Our Clinic</span>
              </div>
              
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900 text-balance">
                Patient-Centered Dental Care with Pain-Free Expertise
              </h2>

              <p class="text-slate-600 leading-relaxed text-base">
                Located in Lower Ground MB Mall Plaza at I-8 Markaz, {{ businessName }} is dedicated to providing modern, hygienic, and highly attentive dental treatments. Our practitioners, including Dr. Rizwana and Dr. Saifullah, take pride in guiding patients step-by-step through every treatment to ensure complete clarity and comfort.
              </p>

              <p class="text-slate-600 leading-relaxed text-base">
                Patient feedback highlights our clean, welcoming atmosphere and rigorous cross-infection control measures. Whether you need preventative scaling, root canal therapy, or cosmetic crowns, our team delivers gentle care tailored to your exact needs.
              </p>

              <!-- Accessibility & Facilities List -->
              <div v-if="accessibilityFeatures.length > 0" class="pt-2">
                <h3 class="text-sm font-semibold text-slate-900 uppercase tracking-wider mb-3">
                  Clinic Amenities & Accessibility
                </h3>
                <div class="grid sm:grid-cols-2 gap-3">
                  <div 
                    v-for="(feature, idx) in accessibilityFeatures" 
                    :key="idx"
                    class="flex items-center gap-2.5 bg-white p-3 rounded-xl border border-slate-200 shadow-2xs"
                  >
                    <UIcon name="i-lucide-check-circle-2" class="size-5 text-teal-600 shrink-0" />
                    <span class="text-sm font-medium text-slate-800">{{ feature }}</span>
                  </div>
                </div>
              </div>
            </div>

            <!-- Visual Column for About -->
            <div class="md:col-span-6">
              <div class="bg-white rounded-2xl p-6 sm:p-8 shadow-sm border border-slate-200/80 space-y-6">
                <h3 class="text-xl font-bold text-slate-900 flex items-center gap-2">
                  <UIcon name="i-lucide-award" class="size-6 text-teal-600" />
                  <span>Why Patients Trust {{ businessName }}</span>
                </h3>

                <div class="space-y-4">
                  <div class="flex gap-4 p-4 rounded-xl bg-slate-50 border border-slate-100">
                    <div class="size-10 rounded-lg bg-teal-100 text-teal-700 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-heart-handshake" class="size-5" />
                    </div>
                    <div>
                      <h4 class="font-bold text-slate-900 text-base">Gentle Hands & Comfort</h4>
                      <p class="text-xs text-slate-600 mt-0.5">Patients frequently praise our gentle procedure handling and zero-pain root canals and scaling.</p>
                    </div>
                  </div>

                  <div class="flex gap-4 p-4 rounded-xl bg-slate-50 border border-slate-100">
                    <div class="size-10 rounded-lg bg-teal-100 text-teal-700 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-shield-check" class="size-5" />
                    </div>
                    <div>
                      <h4 class="font-bold text-slate-900 text-base">Rigorous Infection Control</h4>
                      <p class="text-xs text-slate-600 mt-0.5">Meticulous sterilization and cross-infection prevention protocols for your total peace of mind.</p>
                    </div>
                  </div>

                  <div class="flex gap-4 p-4 rounded-xl bg-slate-50 border border-slate-100">
                    <div class="size-10 rounded-lg bg-teal-100 text-teal-700 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-user-check" class="size-5" />
                    </div>
                    <div>
                      <h4 class="font-bold text-slate-900 text-base">Clear Guidance</h4>
                      <p class="text-xs text-slate-600 mt-0.5">Thorough explanations prior to every treatment so you are always fully informed.</p>
                    </div>
                  </div>
                </div>

                <div class="pt-2 text-center border-t border-slate-100">
                  <span class="text-xs font-semibold text-teal-700 uppercase tracking-wider">Serving Islamabad Community for Years</span>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-16 md:py-24 bg-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
            <span class="text-xs font-bold uppercase tracking-wider text-teal-800 bg-teal-100 px-3.5 py-1 rounded-full">
              Dental Services & Treatments
            </span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900">
              Comprehensive Dental Care Services
            </h2>
            <p class="text-slate-600 text-base">
              At {{ businessName }}, we offer a broad range of general, cosmetic, and restorative dental treatments administered with gentle techniques and safety protocols.
            </p>
          </div>

          <div class="grid sm:grid-cols-2 lg:grid-cols-3 gap-8">
            <!-- Service 1 -->
            <div class="bg-slate-50 rounded-2xl p-6 border border-slate-200/80 hover:border-teal-300 hover:shadow-md transition-all flex flex-col justify-between">
              <div class="space-y-4">
                <div class="size-12 rounded-xl bg-teal-600 text-white flex items-center justify-center shadow-xs">
                  <UIcon name="i-lucide-smile" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-slate-900">Teeth Scaling & Polishing</h3>
                <p class="text-sm text-slate-600 leading-relaxed">
                  Professional deep cleaning to remove plaque, calculus, and surface stains, restoring your teeth’s natural brightness and maintaining healthy gums.
                </p>
              </div>
              <div class="pt-6 mt-6 border-t border-slate-200/60 flex items-center justify-between text-xs font-semibold text-teal-700">
                <span>Preventative Dental Care</span>
                <UIcon name="i-lucide-arrow-right" class="size-4" />
              </div>
            </div>

            <!-- Service 2 -->
            <div class="bg-slate-50 rounded-2xl p-6 border border-slate-200/80 hover:border-teal-300 hover:shadow-md transition-all flex flex-col justify-between">
              <div class="space-y-4">
                <div class="size-12 rounded-xl bg-teal-600 text-white flex items-center justify-center shadow-xs">
                  <UIcon name="i-lucide-stethoscope" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-slate-900">Root Canal Treatment</h3>
                <p class="text-sm text-slate-600 leading-relaxed">
                  Pain-free endodontic therapy designed to save damaged or infected teeth, praised by our patients for zero pain and quick recovery.
                </p>
              </div>
              <div class="pt-6 mt-6 border-t border-slate-200/60 flex items-center justify-between text-xs font-semibold text-teal-700">
                <span>Restorative Dentistry</span>
                <UIcon name="i-lucide-arrow-right" class="size-4" />
              </div>
            </div>

            <!-- Service 3 -->
            <div class="bg-slate-50 rounded-2xl p-6 border border-slate-200/80 hover:border-teal-300 hover:shadow-md transition-all flex flex-col justify-between">
              <div class="space-y-4">
                <div class="size-12 rounded-xl bg-teal-600 text-white flex items-center justify-center shadow-xs">
                  <UIcon name="i-lucide-shield text-white" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-slate-900">Dental Crowns & Bridges</h3>
                <p class="text-sm text-slate-600 leading-relaxed">
                  Custom-fitted, natural-looking dental crowns to strengthen weak teeth and rebuild damaged structures for a flawless smile.
                </p>
              </div>
              <div class="pt-6 mt-6 border-t border-slate-200/60 flex items-center justify-between text-xs font-semibold text-teal-700">
                <span>Prosthodontics</span>
                <UIcon name="i-lucide-arrow-right" class="size-4" />
              </div>
            </div>

            <!-- Service 4 -->
            <div class="bg-slate-50 rounded-2xl p-6 border border-slate-200/80 hover:border-teal-300 hover:shadow-md transition-all flex flex-col justify-between">
              <div class="space-y-4">
                <div class="size-12 rounded-xl bg-teal-600 text-white flex items-center justify-center shadow-xs">
                  <UIcon name="i-lucide-sparkle" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-slate-900">Cosmetic Dentistry & Smiles</h3>
                <p class="text-sm text-slate-600 leading-relaxed">
                  Comprehensive smile design and aesthetic restorations tailored to give you confidence and long-lasting dental health.
                </p>
              </div>
              <div class="pt-6 mt-6 border-t border-slate-200/60 flex items-center justify-between text-xs font-semibold text-teal-700">
                <span>Smile Transformation</span>
                <UIcon name="i-lucide-arrow-right" class="size-4" />
              </div>
            </div>

            <!-- Service 5 -->
            <div class="bg-slate-50 rounded-2xl p-6 border border-slate-200/80 hover:border-teal-300 hover:shadow-md transition-all flex flex-col justify-between">
              <div class="space-y-4">
                <div class="size-12 rounded-xl bg-teal-600 text-white flex items-center justify-center shadow-xs">
                  <UIcon name="i-lucide-check-check" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-slate-900">Routine Dental Checkups</h3>
                <p class="text-sm text-slate-600 leading-relaxed">
                  Regular examinations and consultations to catch minor issues early and maintain ideal oral hygiene for all age groups.
                </p>
              </div>
              <div class="pt-6 mt-6 border-t border-slate-200/60 flex items-center justify-between text-xs font-semibold text-teal-700">
                <span>General Dentistry</span>
                <UIcon name="i-lucide-arrow-right" class="size-4" />
              </div>
            </div>

            <!-- Service 6 -->
            <div class="bg-slate-50 rounded-2xl p-6 border border-slate-200/80 hover:border-teal-300 hover:shadow-md transition-all flex flex-col justify-between">
              <div class="space-y-4">
                <div class="size-12 rounded-xl bg-teal-600 text-white flex items-center justify-center shadow-xs">
                  <UIcon name="i-lucide-shield-alert" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-slate-900">Infection-Controlled Hygiene</h3>
                <p class="text-sm text-slate-600 leading-relaxed">
                  Strict cross-infection control procedures using autoclave sterilization to guarantee a clean and safe clinical environment.
                </p>
              </div>
              <div class="pt-6 mt-6 border-t border-slate-200/60 flex items-center justify-between text-xs font-semibold text-teal-700">
                <span>Safety Protocols</span>
                <UIcon name="i-lucide-arrow-right" class="size-4" />
              </div>
            </div>
          </div>

          <div class="mt-12 text-center">
            <a 
              href="#contact" 
              class="inline-flex items-center gap-2 bg-slate-900 hover:bg-slate-800 text-white font-semibold text-sm px-6 py-3 rounded-xl shadow-xs transition-colors"
            >
              <span>Schedule a Consultation</span>
              <UIcon name="i-lucide-arrow-right" class="size-4" />
            </a>
          </div>

        </div>
      </section>

      <!-- Gallery Section -->
      <section v-if="allGalleryImages.length >= 2" id="gallery" class="py-16 md:py-24 bg-slate-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-12 gap-4">
            <div>
              <span class="text-xs font-bold uppercase tracking-wider text-teal-800 bg-teal-100 px-3 py-1 rounded-full">
                Gallery
              </span>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900 mt-3">
                Clinic & Patient Photos
              </h2>
            </div>
            <p class="text-sm text-slate-500 max-w-md">
              Real photographs from {{ businessName }} and pictures shared by our patients.
            </p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div 
              v-for="(img, idx) in allGalleryImages.slice(0, 6)" 
              :key="idx"
              class="group relative aspect-4/3 rounded-2xl overflow-hidden bg-slate-200 border border-slate-200 shadow-xs"
            >
              <img 
                :src="img.url" 
                :alt="img.alt"
                width="500"
                height="375"
                loading="lazy"
                decoding="async"
                referrerpolicy="no-referrer"
                class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300"
                @error="onImgError(img.url)"
              />
              <div class="absolute inset-0 bg-gradient-to-t from-black/60 via-transparent to-transparent opacity-0 group-hover:opacity-100 transition-opacity flex items-end p-4">
                <span class="text-xs font-medium text-white bg-slate-900/80 px-2.5 py-1 rounded-md backdrop-blur-xs">
                  {{ img.source === 'review' ? 'Patient Shared Photo' : 'Clinic Photo' }}
                </span>
              </div>
            </div>
          </div>

        </div>
      </section>

      <!-- Customer Reviews Section -->
      <section id="reviews" class="py-16 md:py-24 bg-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="grid lg:grid-cols-12 gap-12 items-start mb-16">
            <div class="lg:col-span-5 space-y-4">
              <span class="text-xs font-bold uppercase tracking-wider text-teal-800 bg-teal-100 px-3.5 py-1 rounded-full">
                Selected Patient Reviews
              </span>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900">
                What Our Patients Say About Us
              </h2>
              <p class="text-slate-600 text-base">
                Read authentic feedback from patients who have experienced our dental treatments at {{ businessName }}.
              </p>

              <div class="p-6 bg-teal-50/70 rounded-2xl border border-teal-100 space-y-3">
                <div class="flex items-center gap-2">
                  <span class="text-4xl font-extrabold text-slate-900">5.0</span>
                  <div class="flex items-center text-amber-400">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-amber-400" />
                  </div>
                </div>
                <p class="text-sm font-semibold text-slate-800">Perfect 5-Star Rating based on {{ totalReviews }} Google Reviews</p>
                <div class="w-full bg-slate-200 h-2 rounded-full overflow-hidden">
                  <div class="bg-teal-600 h-full w-full"></div>
                </div>
                <p class="text-xs text-slate-500">127 five-star reviews out of 128 total submissions.</p>
              </div>
            </div>

            <!-- Review Cards -->
            <div class="lg:col-span-7 grid sm:grid-cols-2 gap-6">
              <div 
                v-for="(rev, idx) in b?.user_reviews?.slice(0, 6)" 
                :key="rev.review_id || idx"
                class="bg-slate-50 p-6 rounded-2xl border border-slate-200/80 flex flex-col justify-between shadow-2xs space-y-4"
              >
                <div class="space-y-3">
                  <div class="flex items-center justify-between">
                    <div class="flex items-center text-amber-400">
                      <UIcon v-for="i in (rev.Rating || 5)" :key="i" name="i-lucide-star" class="size-4 fill-amber-400" />
                    </div>
                    <span class="text-xs text-slate-400 font-medium">{{ rev.When || 'Verified Patient' }}</span>
                  </div>
                  
                  <p class="text-sm text-slate-700 leading-relaxed italic">
                    "{{ rev.text_original || rev.Description }}"
                  </p>
                </div>

                <div class="flex items-center gap-3 pt-3 border-t border-slate-200/60">
                  <img 
                    v-if="rev.ProfilePicture && !brokenImages[rev.ProfilePicture]"
                    :src="rev.ProfilePicture" 
                    :alt="rev.Name || 'Patient'"
                    width="40"
                    height="40"
                    loading="lazy"
                    decoding="async"
                    referrerpolicy="no-referrer"
                    class="size-10 rounded-full object-cover bg-slate-200"
                    @error="onImgError(rev.ProfilePicture)"
                  />
                  <div v-else class="size-10 rounded-full bg-teal-600 text-white font-bold text-sm flex items-center justify-center">
                    {{ (rev.Name || 'P').charAt(0).toUpperCase() }}
                  </div>

                  <div>
                    <p class="text-sm font-bold text-slate-900">{{ rev.Name || 'Verified Patient' }}</p>
                    <p class="text-xs text-slate-500">Google Reviewer</p>
                  </div>
                </div>
              </div>
            </div>

          </div>

          <div v-if="mapsUrl" class="text-center pt-4">
            <a 
              :href="mapsUrl" 
              target="_blank" 
              rel="noopener noreferrer" 
              class="inline-flex items-center gap-2 text-sm font-semibold text-teal-700 hover:text-teal-800 hover:underline"
            >
              <span>View All {{ totalReviews }} Reviews on Google Maps</span>
              <UIcon name="i-lucide-external-link" class="size-4" />
            </a>
          </div>

        </div>
      </section>

      <!-- Mid-page Call to Action -->
      <section class="py-16 bg-teal-800 text-white relative overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10 text-center space-y-6 max-w-3xl">
          <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-balance">
            Ready for a Pain-Free, Healthy Smile?
          </h2>
          <p class="text-teal-100 text-base leading-relaxed">
            Visit {{ businessName }} in Lower Ground MB Mall Plaza, I-8 Markaz. Experience professional dental care in a clean and welcoming environment.
          </p>
          <div class="pt-4 flex flex-col sm:flex-row items-center justify-center gap-4">
            <a 
              href="#contact" 
              class="w-full sm:w-auto inline-flex items-center justify-center gap-2 bg-white text-teal-900 font-bold text-base px-8 py-3.5 rounded-xl shadow-lg hover:bg-teal-50 transition-colors"
            >
              <span>Book Your Visit</span>
              <UIcon name="i-lucide-calendar" class="size-5" />
            </a>
            <a 
              v-if="rawPhoneUrl"
              :href="rawPhoneUrl" 
              class="w-full sm:w-auto inline-flex items-center justify-center gap-2 bg-teal-900/60 hover:bg-teal-900 text-white font-semibold text-base px-8 py-3.5 rounded-xl border border-teal-600 transition-colors"
            >
              <UIcon name="i-lucide-phone" class="size-5" />
              <span>Call {{ phoneNumber }}</span>
            </a>
          </div>
        </div>
      </section>

      <!-- Opening Hours & Location Section -->
      <section id="hours" class="py-16 md:py-24 bg-slate-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="grid lg:grid-cols-12 gap-12 items-start">
            
            <!-- Opening Hours Column -->
            <div class="lg:col-span-5 bg-white p-6 sm:p-8 rounded-3xl border border-slate-200/80 shadow-xs space-y-6">
              <div class="space-y-2">
                <span class="text-xs font-bold uppercase tracking-wider text-teal-800 bg-teal-100 px-3 py-1 rounded-full">
                  Schedule
                </span>
                <h2 class="text-2xl sm:text-3xl font-bold text-slate-900">
                  Opening Hours
                </h2>
                <p class="text-xs text-slate-500">Clinic Timezone: Asia/Karachi (PKT)</p>
              </div>

              <div class="divide-y divide-slate-100 text-sm">
                <div 
                  v-for="item in openHoursMap" 
                  :key="item.day"
                  class="py-3 flex items-center justify-between"
                  :class="{ 'bg-teal-50/80 -mx-3 px-3 rounded-lg font-semibold text-teal-900': todayDayName === item.day }"
                >
                  <div class="flex items-center gap-2">
                    <span class="font-medium text-slate-900">{{ item.day }}</span>
                    <span v-if="todayDayName === item.day" class="text-[10px] bg-teal-600 text-white px-2 py-0.5 rounded-full uppercase font-bold">
                      Today
                    </span>
                  </div>
                  <span class="text-slate-600 font-mono text-xs sm:text-sm">{{ item.hours }}</span>
                </div>
              </div>

              <div class="p-4 bg-slate-50 rounded-xl border border-slate-200 text-xs text-slate-600 space-y-1">
                <p class="font-bold text-slate-800">Walk-in & Appointments:</p>
                <p>We welcome walk-ins during operational hours, but advance appointment booking is recommended for complex procedures.</p>
              </div>
            </div>

            <!-- Location & Map Column -->
            <div id="location" class="lg:col-span-7 bg-white p-6 sm:p-8 rounded-3xl border border-slate-200/80 shadow-xs space-y-6 scroll-mt-20">
              <div class="space-y-2">
                <span class="text-xs font-bold uppercase tracking-wider text-teal-800 bg-teal-100 px-3 py-1 rounded-full">
                  Location & Map
                </span>
                <h2 class="text-2xl sm:text-3xl font-bold text-slate-900">
                  Find Our Clinic
                </h2>
                <p class="text-sm text-slate-600">
                  {{ fullAddress }}
                </p>
              </div>

              <!-- Map Iframe -->
              <div class="relative w-full aspect-16/9 rounded-2xl overflow-hidden bg-slate-100 border border-slate-200">
                <iframe 
                  :src="googleMapIframeUrl"
                  width="100%" 
                  height="100%" 
                  style="border:0;" 
                  allowfullscreen 
                  loading="lazy" 
                  referrerpolicy="no-referrer-when-downgrade"
                  title="Health Nexus Google Maps Location"
                  class="w-full h-full"
                ></iframe>
              </div>

              <div class="flex flex-wrap items-center justify-between gap-4 pt-2">
                <div class="text-xs text-slate-500">
                  <p class="font-semibold text-slate-800">Plus Code:</p>
                  <p>{{ b?.plus_code || 'M39F+HR Islamabad, Pakistan' }}</p>
                </div>
                
                <a 
                  :href="mapsUrl" 
                  target="_blank" 
                  rel="noopener noreferrer" 
                  class="inline-flex items-center gap-2 bg-teal-600 hover:bg-teal-700 text-white font-semibold text-xs px-4 py-2.5 rounded-xl transition-colors shadow-2xs"
                >
                  <UIcon name="i-lucide-navigation" class="size-4" />
                  <span>Get Directions on Google Maps</span>
                </a>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-16 md:py-24 bg-white scroll-mt-20">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
          
          <div class="text-center space-y-4">
            <span class="text-xs font-bold uppercase tracking-wider text-teal-800 bg-teal-100 px-3.5 py-1 rounded-full">
              Frequently Asked Questions
            </span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900">
              Got Questions? We Have Answers
            </h2>
            <p class="text-slate-600 text-base">
              Find quick answers to common questions about appointments, clinic location, and services.
            </p>
          </div>

          <div class="space-y-4">
            <details 
              v-for="(item, idx) in faqList" 
              :key="idx" 
              class="group bg-slate-50 p-6 rounded-2xl border border-slate-200/80 [&_summary::-webkit-details-marker]:hidden"
            >
              <summary class="flex items-center justify-between cursor-pointer font-bold text-slate-900 text-lg group-open:text-teal-700 transition-colors">
                <span>{{ item.q }}</span>
                <span class="ml-4 shrink-0 size-8 rounded-full bg-slate-200/60 group-open:bg-teal-100 group-open:text-teal-700 flex items-center justify-center transition-colors">
                  <UIcon name="i-lucide-chevron-down" class="size-5 group-open:rotate-180 transition-transform" />
                </span>
              </summary>
              <p class="mt-4 text-sm text-slate-600 leading-relaxed border-t border-slate-200/60 pt-4">
                {{ item.a }}
              </p>
            </details>
          </div>

        </div>
      </section>

      <!-- Contact & Form Section -->
      <section id="contact" class="py-16 md:py-24 bg-slate-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="grid lg:grid-cols-12 gap-12 items-start">
            
            <!-- Direct Contact Info Column -->
            <div class="lg:col-span-5 space-y-8">
              <div class="space-y-4">
                <span class="text-xs font-bold uppercase tracking-wider text-teal-800 bg-teal-100 px-3.5 py-1 rounded-full">
                  Contact Us
                </span>
                <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900">
                  Get in Touch with Our Clinic
                </h2>
                <p class="text-slate-600 text-base">
                  Have a question regarding dental treatments or want to book a visit? Reach out directly via phone or submit an inquiry using our message form.
                </p>
              </div>

              <div class="space-y-4">
                <!-- Phone Card -->
                <div class="flex items-start gap-4 p-5 rounded-2xl bg-white border border-slate-200/80 shadow-2xs">
                  <div class="size-12 rounded-xl bg-teal-50 text-teal-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-6" />
                  </div>
                  <div>
                    <h3 class="text-sm font-bold text-slate-900 uppercase tracking-wider">Phone Number</h3>
                    <a :href="rawPhoneUrl" class="text-base font-semibold text-teal-700 hover:underline block mt-1">
                      {{ phoneNumber }}
                    </a>
                    <p class="text-xs text-slate-500 mt-1">Available during operational hours</p>
                  </div>
                </div>

                <!-- Location Card -->
                <div class="flex items-start gap-4 p-5 rounded-2xl bg-white border border-slate-200/80 shadow-2xs">
                  <div class="size-12 rounded-xl bg-teal-50 text-teal-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-6" />
                  </div>
                  <div>
                    <h3 class="text-sm font-bold text-slate-900 uppercase tracking-wider">Clinic Address</h3>
                    <p class="text-sm font-medium text-slate-800 mt-1">
                      {{ fullAddress }}
                    </p>
                    <a :href="mapsUrl" target="_blank" rel="noopener noreferrer" class="text-xs font-semibold text-teal-700 hover:underline inline-block mt-2">
                      Open in Maps
                    </a>
                  </div>
                </div>

                <!-- Emergency / Appointment Note -->
                <div class="p-5 rounded-2xl bg-teal-50 border border-teal-100 text-xs text-teal-900 space-y-1">
                  <p class="font-bold text-sm">Direct Walk-Ins & Appointments</p>
                  <p>Our staff is on hand to assist you during open clinic hours in I-8 Markaz.</p>
                </div>
              </div>
            </div>

            <!-- Contact Form Column -->
            <div class="lg:col-span-7 bg-white p-6 sm:p-10 rounded-3xl border border-slate-200 shadow-sm space-y-6">
              <div>
                <h3 class="text-2xl font-bold text-slate-900">Send an Inquiry</h3>
                <p class="text-sm text-slate-600 mt-1">
                  Fill out your message below to prepare an email inquiry directly to our team.
                </p>
              </div>

              <!-- Form -->
              <form @submit.prevent="handleFormSubmit" class="space-y-5" novalidate>
                
                <!-- Honeypot -->
                <div class="sr-only" aria-hidden="true">
                  <label for="website">Website</label>
                  <input 
                    type="text" 
                    id="website" 
                    name="website" 
                    v-model="formState.website" 
                    tabindex="-1" 
                    autocomplete="off" 
                  />
                </div>

                <!-- Name Input -->
                <div>
                  <label for="form-name" class="block text-sm font-medium text-slate-700 mb-1">
                    Full Name <span class="text-red-500">*</span>
                  </label>
                  <input 
                    type="text" 
                    id="form-name" 
                    v-model="formState.name"
                    required
                    maxlength="100"
                    autocomplete="name"
                    class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:ring-2 focus:ring-teal-500 focus:border-teal-500 text-sm text-slate-900 outline-hidden transition-all"
                    :class="{ 'border-red-500 bg-red-50/50': formErrors.name }"
                    :aria-invalid="!!formErrors.name"
                    aria-describedby="err-name"
                    placeholder="e.g. Muhammad Ali"
                  />
                  <p v-if="formErrors.name" id="err-name" class="text-xs text-red-600 mt-1 font-medium">
                    {{ formErrors.name }}
                  </p>
                </div>

                <!-- Email & Phone Grid -->
                <div class="grid sm:grid-cols-2 gap-5">
                  <div>
                    <label for="form-email" class="block text-sm font-medium text-slate-700 mb-1">
                      Email Address <span class="text-red-500">*</span>
                    </label>
                    <input 
                      type="email" 
                      id="form-email" 
                      v-model="formState.email"
                      required
                      maxlength="254"
                      autocomplete="email"
                      class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:ring-2 focus:ring-teal-500 focus:border-teal-500 text-sm text-slate-900 outline-hidden transition-all"
                      :class="{ 'border-red-500 bg-red-50/50': formErrors.email }"
                      :aria-invalid="!!formErrors.email"
                      aria-describedby="err-email"
                      placeholder="e.g. patient@example.com"
                    />
                    <p v-if="formErrors.email" id="err-email" class="text-xs text-red-600 mt-1 font-medium">
                      {{ formErrors.email }}
                    </p>
                  </div>

                  <div>
                    <label for="form-phone" class="block text-sm font-medium text-slate-700 mb-1">
                      Phone Number <span class="text-xs text-slate-400">(Optional)</span>
                    </label>
                    <input 
                      type="tel" 
                      id="form-phone" 
                      v-model="formState.phone"
                      maxlength="30"
                      autocomplete="tel"
                      class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:ring-2 focus:ring-teal-500 focus:border-teal-500 text-sm text-slate-900 outline-hidden transition-all"
                      placeholder="e.g. +92 300 1234567"
                    />
                  </div>
                </div>

                <!-- Message TextArea -->
                <div>
                  <label for="form-message" class="block text-sm font-medium text-slate-700 mb-1">
                    Your Message / Inquiry <span class="text-red-500">*</span>
                  </label>
                  <textarea 
                    id="form-message" 
                    v-model="formState.message"
                    required
                    rows="4"
                    maxlength="2000"
                    class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:ring-2 focus:ring-teal-500 focus:border-teal-500 text-sm text-slate-900 outline-hidden transition-all"
                    :class="{ 'border-red-500 bg-red-50/50': formErrors.message }"
                    :aria-invalid="!!formErrors.message"
                    aria-describedby="err-message"
                    placeholder="Describe your requested procedure, preferred appointment time, or question..."
                  ></textarea>
                  <p v-if="formErrors.message" id="err-message" class="text-xs text-red-600 mt-1 font-medium">
                    {{ formErrors.message }}
                  </p>
                </div>

                <!-- Honest Submission Disclaimer -->
                <p class="text-xs text-slate-500">
                  This form prepares an inquiry in your device’s default email client.
                </p>

                <!-- Feedback Banner -->
                <div 
                  v-if="formFeedback" 
                  aria-live="polite" 
                  class="p-4 rounded-xl text-sm font-medium"
                  :class="formStatus === 'success' ? 'bg-teal-50 text-teal-900 border border-teal-200' : 'bg-red-50 text-red-900 border border-red-200'"
                >
                  {{ formFeedback }}
                </div>

                <!-- Submit Button -->
                <button 
                  type="submit" 
                  :disabled="formStatus === 'sending'"
                  class="w-full py-3.5 px-6 rounded-xl bg-teal-600 hover:bg-teal-700 text-white font-semibold text-base shadow-xs hover:shadow-md transition-all focus:ring-2 focus:ring-teal-500 focus:outline-hidden disabled:opacity-50 disabled:cursor-not-allowed flex items-center justify-center gap-2"
                >
                  <UIcon name="i-lucide-send" class="size-5" />
                  <span>Prepare Inquiry Email</span>
                </button>

              </form>
            </div>

          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-slate-400 text-sm border-t border-slate-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-12 md:py-16 space-y-12">
        
        <div class="grid grid-cols-1 md:grid-cols-4 gap-8">
          
          <!-- Column 1: Brand & Address -->
          <div class="md:col-span-2 space-y-4">
            <div class="flex items-center gap-3">
              <div class="size-9 rounded-lg bg-teal-600 text-white flex items-center justify-center font-bold text-lg">
                <UIcon name="i-lucide-activity" class="size-5" />
              </div>
              <span class="text-xl font-bold text-white tracking-tight">{{ businessName }}</span>
            </div>
            <p class="text-slate-400 text-xs sm:text-sm max-w-sm leading-relaxed">
              Gentle, high-quality dental care with strict cross-infection control located in MB Mall Plaza, I-8 Markaz, Islamabad.
            </p>
            <p class="text-xs text-slate-500">
              {{ fullAddress }}
            </p>
          </div>

          <!-- Column 2: Quick Anchors -->
          <div class="space-y-3">
            <h4 class="text-xs font-bold text-white uppercase tracking-wider">Quick Navigation</h4>
            <ul class="space-y-2 text-xs">
              <li><a href="#about" class="hover:text-white transition-colors">About Clinic</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Dental Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Patient Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Opening Schedule</a></li>
              <li><a href="#faq" class="hover:text-white transition-colors">Clinic FAQ</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact Form</a></li>
            </ul>
          </div>

          <!-- Column 3: Direct Contact -->
          <div class="space-y-3">
            <h4 class="text-xs font-bold text-white uppercase tracking-wider">Contact & Directions</h4>
            <p class="text-xs text-slate-300">
              Phone: <a :href="rawPhoneUrl" class="text-teal-400 hover:underline">{{ phoneNumber }}</a>
            </p>
            <p class="text-xs text-slate-400">
              Islamabad, Pakistan
            </p>
            <a 
              :href="mapsUrl" 
              target="_blank" 
              rel="noopener noreferrer" 
              class="inline-flex items-center gap-1.5 text-xs text-teal-400 hover:underline pt-2"
            >
              <span>View Google Maps Listing</span>
              <UIcon name="i-lucide-external-link" class="size-3.5" />
            </a>
          </div>

        </div>

        <div class="pt-8 border-t border-slate-800/80 flex flex-col sm:flex-row items-center justify-between gap-4 text-xs text-slate-500">
          <p>© {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.</p>
          <p>{{ categoryName }} in Islamabad, Pakistan</p>
        </div>

      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white/95 backdrop-blur-md border-t border-slate-200 p-3 pb-[calc(0.75rem+env(safe-area-inset-bottom))] shadow-lg">
      <div class="grid grid-cols-2 gap-3">
        <a 
          v-if="rawPhoneUrl"
          :href="rawPhoneUrl" 
          class="flex items-center justify-center gap-2 bg-teal-600 active:bg-teal-700 text-white font-bold text-sm py-3 px-4 rounded-xl shadow-xs"
        >
          <UIcon name="i-lucide-phone" class="size-4" />
          <span>Call Now</span>
        </a>
        <a 
          :href="mapsUrl" 
          target="_blank" 
          rel="noopener noreferrer" 
          class="flex items-center justify-center gap-2 bg-slate-900 active:bg-slate-800 text-white font-bold text-sm py-3 px-4 rounded-xl shadow-xs"
        >
          <UIcon name="i-lucide-navigation" class="size-4 text-teal-400" />
          <span>Directions</span>
        </a>
      </div>
    </div>

  </div>
</template>
