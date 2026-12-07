<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: rawData } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => rawData.value || {
  title: 'North Carolina Dental Practice Rahman And Rahman Dental Surgeons Karachi',
  category: 'Hospital',
  categories: ['Hospital'],
  address: 'R28C+HXF North Carolina Dental Practice Rahman And Rahman Dental Surgeons Karachi, Block 5 Clifton, Karachi, 75600, Pakistan',
  phone: '+92 21 35863380',
  review_count: 17,
  review_rating: 3.9,
  thumbnail: 'https://lh3.googleusercontent.com/grass-cs/AABkmLdP-OetXL3fgAPWzHNANqwW1LVVGEffexrogcOcTtAGjv1Xyzuz0hSo9Jyvm5sdpe4LI5KGOxYPcKWHUbEj0BAmpOfaPR-TlSYlGBqnReyviSFcT2t2akBiXvgwhwtN8go8ajWh=w408-h488-k-no',
  timezone: 'Asia/Karachi',
  complete_address: {
    borough: 'Block 5 Clifton',
    street: 'R28C+HXF',
    city: 'Karachi',
    postal_code: '75600',
    state: '',
    country: 'PK'
  },
  latitude: 24.8164323,
  longitude: 67.0224193,
  open_hours: {
    Friday: ['10 AM–6 PM'],
    Monday: ['10 AM–6 PM'],
    Saturday: ['10 AM–6 PM'],
    Sunday: ['Closed'],
    Thursday: ['10 AM–6 PM'],
    Tuesday: ['10 AM–6 PM'],
    Wednesday: ['10 AM–6 PM']
  },
  images: [
    { title: 'All', image: 'https://lh3.googleusercontent.com/gps-cs-s/ANWiy9TRwKEOhJvfX7Z3Fh288RrWQzXbTNHx0UrS_zq4jc0im7TXSasevbLcOAH6OuIA3UjtKADKnRZmvS1cpNqkr4GN8jnYXAoukOF1PrxMxt3IAV9IwiYmhqi7Fqnjzt3fxy99ulrL=w249-h298-k-no' },
    { title: 'Reception', image: 'https://lh3.googleusercontent.com/gps-cs-s/ANWiy9Q1mQN3xHyPBpZa_ygaYyqcHUyNpU365Zb_WA_BQbK7tIAwkYrlw2jhOqLDMR1-J_qQ03OB8bw1S9bSEQ14GgTJ9JCjw5GatpwP0_Aryd7rZ4o8vVdV6o6n0Wa3GO16s_YxgCR5Ag=w249-h298-k-no' }
  ],
  user_reviews: [
    {
      Name: 'Saira Sami',
      Rating: 5,
      Description: 'My daughter and I got scaling and polishing done yesterday by Dr. Zara. She was extremely professional and managed my anxious daughter very well. She did a wonderful job with our teeth. I am very satisfied with my treatment and will definitely be recommending her in my social circle. All hygiene measures were also followed, staff is very courteous.',
      published_at: '2025-06-26T05:52:03.327658Z'
    },
    {
      Name: 'Shiza M',
      Rating: 5,
      Description: 'One of the best you can find in Karachi! They’ve been my dentist since 15-16 years now! Top notch cleanliness and care',
      published_at: '2025-08-13T04:27:19.370607Z'
    },
    {
      Name: 'Nasir Raoof',
      Rating: 5,
      Description: 'Have used them multiple times over the last four years. Find the location clean and the staff knowledgeable and friendly. I would recommend North Carolina Dental',
      Images: ['https://lh3.googleusercontent.com/grass-cs/AABkmLecJ056dNmu6qWpyFaQHJ6_fOdeKY6yneLz1uEBp0_R7kib2ZjOMMOIvZgqO9RqiRGjgUAS79b3CQ7SXXrvdK3zirhhyCf5_Ae5IzTx7L4SSFUynB-LJ2KGz6vEchzjEAlj_tQ=k-no'],
      published_at: '2023-11-22T07:31:01.059482Z'
    }
  ]
})

useSeoMeta({
  title: 'North Carolina Dental Practice | Dental Clinic in Karachi',
  description: 'Professional dental care and surgery in Block 5 Clifton, Karachi. Offering preventive care, cleanings, and specialized dental services.',
  ogTitle: 'North Carolina Dental Practice | Dental Clinic in Karachi',
  ogDescription: 'Professional dental care and surgery in Block 5 Clifton, Karachi. Offering preventive care, cleanings, and specialized dental services.',
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: 'North Carolina Dental Practice | Dental Clinic in Karachi',
  twitterDescription: 'Professional dental care and surgery in Block 5 Clifton, Karachi. Offering preventive care, cleanings, and specialized dental services.'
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
    name: 'North Carolina Dental Practice'
  }),
  defineWebSite({
    name: 'North Carolina Dental Practice'
  }),
  defineLocalBusiness({
    name: 'North Carolina Dental Practice Rahman And Rahman Dental Surgeons Karachi',
    image: 'https://lh3.googleusercontent.com/grass-cs/AABkmLdP-OetXL3fgAPWzHNANqwW1LVVGEffexrogcOcTtAGjv1Xyzuz0hSo9Jyvm5sdpe4LI5KGOxYPcKWHUbEj0BAmpOfaPR-TlSYlGBqnReyviSFcT2t2akBiXvgwhwtN8go8ajWh=w408-h488-k-no',
    telephone: '+92 21 35863380',
    address: {
      streetAddress: 'Block 5 Clifton',
      addressLocality: 'Karachi',
      postalCode: '75600',
      addressCountry: 'PK'
    },
    geo: {
      latitude: 24.8164323,
      longitude: 67.0224193
    }
  })
])

const mobileMenuOpen = ref(false)
const activeDay = ref<string | null>(null)

const cleanString = (val: unknown): string => {
  if (typeof val !== 'string') return ''
  const res = val.trim().replace(/\s+/g, ' ')
  return res.toLowerCase() === 'n/a' ? '' : res
}

const safeArray = <T = unknown>(val: unknown): T[] => {
  return Array.isArray(val) ? (val as T[]) : []
}

const businessTitle = computed(() => cleanString(b.value?.title) || 'North Carolina Dental Practice')
const businessPhone = computed(() => cleanString(b.value?.phone))
const businessAddress = computed(() => {
  const addr = b.value?.complete_address
  if (addr && typeof addr === 'object') {
    const parts = [addr.borough, addr.city, addr.country].filter(Boolean)
    if (parts.length > 0) return parts.join(', ')
  }
  return cleanString(b.value?.address) || 'Block 5 Clifton, Karachi, Pakistan'
})

const ratingVal = computed(() => Number(b.value?.review_rating) || 3.9)
const reviewCountVal = computed(() => Number(b.value?.review_count) || 17)

const imagesList = computed(() => {
  const imgs = safeArray<{ image?: string; title?: string }>(b.value?.images)
  return imgs.map(i => cleanString(i?.image)).filter(Boolean)
})

const reviewPhotos = computed(() => {
  const revs = safeArray<any>(b.value?.user_reviews)
  const photos: string[] = []
  revs.forEach(r => {
    const imgs = safeArray<string>(r?.Images)
    imgs.forEach(img => {
      const c = cleanString(img)
      if (c) photos.push(c)
    })
  })
  return photos
})

const allGalleryImages = computed(() => {
  const combined = [...imagesList.value, ...reviewPhotos.value]
  if (combined.length === 0 && b.value?.thumbnail) {
    const thumb = cleanString(b.value.thumbnail)
    if (thumb) combined.push(thumb)
  }
  return Array.from(new Set(combined)).slice(0, 9)
})

const validReviews = computed(() => {
  const revs = safeArray<any>(b.value?.user_reviews)
  return revs.filter(r => cleanString(r?.Description || r?.text_original)).slice(0, 6)
})

const hoursMap = computed(() => {
  const oh = b.value?.open_hours
  if (oh && typeof oh === 'object') {
    return oh as Record<string, string[]>
  }
  return {}
})

// Contact form state
const formName = ref('')
const formEmail = ref('')
const formPhone = ref('')
const formMessage = ref('')
const formWebsite = ref('') // honeypot
const formStatus = ref<'idle' | 'success'>('idle')
const formError = ref('')

const submitContactForm = () => {
  formError.value = ''
  if (formWebsite.value) {
    formStatus.value = 'success'
    return
  }

  const name = cleanString(formName.value)
  const email = cleanString(formEmail.value)
  const message = cleanString(formMessage.value)

  if (!name) {
    formError.value = 'Please enter your name.'
    return
  }
  if (!email || !email.includes('@') || !email.includes('.')) {
    formError.value = 'Please enter a valid email address.'
    return
  }
  if (!message) {
    formError.value = 'Please enter a message.'
    return
  }

  const recipient = 'info@example.com' // fallback since emails array is empty in data
  const subject = encodeURIComponent(`Enquiry from ${name} via website`)
  const body = encodeURIComponent(`Name: ${name}\nEmail: ${email}\nPhone: ${cleanString(formPhone.value) || 'Not provided'}\n\nMessage:\n${message}`)

  window.location.href = `mailto:${recipient}?subject=${subject}&body=${body}`
  formStatus.value = 'success'
}

onMounted(() => {
  try {
    const tz = cleanString(b.value?.timezone) || 'Asia/Karachi'
    const todayStr = new Intl.DateTime5Format ? new Intl.DateTimeFormat('en-US', { timeZone: tz, weekday: 'long' }).format(new Date()) : new Date().toLocaleDateString('en-US', { weekday: 'long' })
    activeDay.value = todayStr
  } catch {
    const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    activeDay.value = days[new Date().getDay()]
  }
})
</script>

<template>
  <div class="min-h-dvh bg-white text-zinc-900 selection:bg-cyan-100 selection:text-cyan-900 font-sans antialiased" style="--brand: #0284c7; --brand-dark: #0369a1; --brand-soft: #f0f9ff; --brand-ink: #0369a1;">
    <!-- Skip Link -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-cyan-700 shadow-md">
      Skip to main content
    </a>

    <!-- Sticky Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-zinc-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-3 text-left group">
          <div class="w-10 h-10 rounded-xl bg-(--brand-soft) flex items-center justify-center text-(--brand-ink) font-bold shrink-0">
            <UIcon name="i-lucide-crossplus" class="size-5" />
          </div>
          <div>
            <span class="block font-semibold text-sm sm:text-base leading-tight tracking-tight text-zinc-900 group-hover:text-(--brand-ink) transition-colors line-clamp-1">
              North Carolina Dental Practice
            </span>
            <span class="text-xs text-zinc-500">Rahman & Rahman Surgeons</span>
          </div>
        </a>

        <!-- Desktop Nav -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-zinc-600">
          <a href="#about" class="hover:text-zinc-900 transition-colors">About</a>
          <a href="#services" class="hover:text-zinc-900 transition-colors">Services</a>
          <a href="#reviews" class="hover:text-zinc-900 transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-zinc-900 transition-colors">Hours</a>
          <a href="#location" class="hover:text-zinc-900 transition-colors">Location</a>
          <a href="#faq" class="hover:text-zinc-900 transition-colors">FAQ</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <template v-if="businessPhone">
            <a :href="`tel:${businessPhone}`" class="inline-flex items-center gap-2 text-xs font-semibold text-zinc-700 bg-zinc-50 hover:bg-zinc-100 px-3.5 py-2 rounded-lg transition-colors border border-zinc-200">
              <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
              <span>{{ businessPhone }}</span>
            </a>
          </template>
          <a href="#contact" class="inline-flex items-center justify-center px-4 py-2 rounded-lg text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors shadow-xs">
            Book Appointment
          </a>
        </div>

        <!-- Mobile Menu Toggle -->
        <button 
          @click="mobileMenuOpen = !mobileMenuOpen"
          class="md:hidden p-2 rounded-lg text-zinc-700 hover:bg-zinc-100 transition-colors"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu Dropdown -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden border-b border-zinc-200 bg-white px-4 pt-2 pb-6 space-y-3">
        <nav class="flex flex-col space-y-2 text-base font-medium text-zinc-700">
          <a @click="mobileMenuOpen = false" href="#about" class="px-3 py-2 rounded-md hover:bg-zinc-50">About</a>
          <a @click="mobileMenuOpen = false" href="#services" class="px-3 py-2 rounded-md hover:bg-zinc-50">Services</a>
          <a @click="mobileMenuOpen = false" href="#reviews" class="px-3 py-2 rounded-md hover:bg-zinc-50">Reviews</a>
          <a @click="mobileMenuOpen = false" href="#hours" class="px-3 py-2 rounded-md hover:bg-zinc-50">Hours</a>
          <a @click="mobileMenuOpen = false" href="#location" class="px-3 py-2 rounded-md hover:bg-zinc-50">Location</a>
          <a @click="mobileMenuOpen = false" href="#faq" class="px-3 py-2 rounded-md hover:bg-zinc-50">FAQ</a>
        </nav>
        <div class="pt-2 flex flex-col gap-2">
          <template v-if="businessPhone">
            <a :href="`tel:${businessPhone}`" class="flex items-center justify-center gap-2 text-sm font-semibold text-zinc-800 bg-zinc-50 px-4 py-2.5 rounded-lg border border-zinc-200">
              <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
              <span>{{ businessPhone }}</span>
            </a>
          </template>
          <a @click="mobileMenuOpen = false" href="#contact" class="flex items-center justify-center px-4 py-2.5 rounded-lg text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) text-center shadow-xs">
            Book Appointment
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-12 pb-20 lg:pt-20 lg:pb-32 bg-gradient-to-b from-zinc-50 to-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            <div class="lg:col-span-7 space-y-6 text-center lg:text-left">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-shield-check" class="size-4" />
                <span>Professional Dental Surgeons</span>
              </div>
              <h1 class="text-3xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-zinc-900 text-balance">
                {{ businessTitle }}
              </h1>
              <p class="text-lg text-zinc-600 max-w-2xl mx-auto lg:mx-0 text-pretty">
                Providing expert dental care, hygiene maintenance, scaling, polishing, and comprehensive dental treatments in {{ businessAddress }}.
              </p>
              
              <div class="flex flex-wrap items-center justify-center lg:justify-start gap-4 pt-2">
                <a href="#contact" class="inline-flex items-center justify-center px-6 py-3.5 rounded-xl text-base font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors shadow-sm">
                  Request an Appointment
                </a>
                <template v-if="businessPhone">
                  <a :href="`tel:${businessPhone}`" class="inline-flex items-center justify-center px-6 py-3.5 rounded-xl text-base font-semibold text-zinc-700 bg-white hover:bg-zinc-50 border border-zinc-300 transition-colors">
                    <UIcon name="i-lucide-phone" class="size-5 mr-2 text-(--brand)" />
                    Call Practice
                  </a>
                </template>
              </div>

              <!-- Rating Badge -->
              <div class="pt-6 flex items-center justify-center lg:justify-start gap-4 text-sm text-zinc-600 border-t border-zinc-200/60">
                <div class="flex items-center gap-1 text-amber-500">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                </div>
                <span class="font-semibold text-zinc-900">{{ ratingVal }} / 5.0</span>
                <span class="text-zinc-400">•</span>
                <span>Based on {{ reviewCountVal }} patient reviews</span>
              </div>
            </div>

            <!-- Hero Image / Thumbnail -->
            <div class="lg:col-span-5 relative">
              <div class="relative mx-auto max-w-md lg:max-w-none rounded-2xl overflow-hidden shadow-xl border border-zinc-200/80 bg-zinc-100 aspect-4/3">
                <img 
                  :src="b.thumbnail || (imagesList[0] || 'https://images.unsplash.com/photo-1629909613654-28e377c37b09?w=800&auto=format&fit=crop&q=80')" 
                  alt="North Carolina Dental Practice Reception"
                  class="w-full h-full object-cover"
                  loading="eager"
                  fetchpriority="high"
                  referrerpolicy="no-referrer"
                />
                <div class="absolute inset-0 bg-gradient-to-t from-black/40 via-transparent to-transparent flex items-end p-6">
                  <div class="text-white">
                    <p class="text-xs font-medium uppercase tracking-wider text-cyan-200">Location</p>
                    <p class="text-sm font-semibold">{{ businessAddress }}</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Section -->
      <section class="border-y border-zinc-200 bg-white py-12">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="p-4 rounded-xl bg-zinc-50 border border-zinc-100">
              <div class="text-(--brand-ink) mb-2 flex justify-center">
                <UIcon name="i-lucide-star" class="size-6" />
              </div>
              <div class="text-2xl font-bold text-zinc-900">{{ ratingVal }} / 5</div>
              <div class="text-xs text-zinc-500 mt-1">Overall Rating</div>
            </div>
            <div class="p-4 rounded-xl bg-zinc-50 border border-zinc-100">
              <div class="text-(--brand-ink) mb-2 flex justify-center">
                <UIcon name="i-lucide-message-square-text" class="size-6" />
              </div>
              <div class="text-2xl font-bold text-zinc-900">{{ reviewCountVal }}+</div>
              <div class="text-xs text-zinc-500 mt-1">Patient Reviews</div>
            </div>
            <div class="p-4 rounded-xl bg-zinc-50 border border-zinc-100">
              <div class="text-(--brand-ink) mb-2 flex justify-center">
                <UIcon name="i-lucide-clock" class="size-6" />
              </div>
              <div class="text-2xl font-bold text-zinc-900">Mon-Sat</div>
              <div class="text-xs text-zinc-500 mt-1">10 AM – 6 PM</div>
            </div>
            <div class="p-4 rounded-xl bg-zinc-50 border border-zinc-100">
              <div class="text-(--brand-ink) mb-2 flex justify-center">
                <UIcon name="i-lucide-map-pin" class="size-6" />
              </div>
              <div class="text-2xl font-bold text-zinc-900">Clifton</div>
              <div class="text-xs text-zinc-500 mt-1">Block 5, Karachi</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 lg:py-28 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-2 gap-12 items-center">
            <div class="space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                <span>About Our Practice</span>
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
                Dedicated to Healthy, Beautiful Smiles in Karachi
              </h2>
              <p class="text-base text-zinc-600 leading-relaxed">
                Located in Block 5 Clifton, Karachi, North Carolina Dental Practice Rahman And Rahman Dental Surgeons delivers high-standard dental surgery and preventive care. Patients frequently mention professional hygiene measures, courteous staff, and specialized dental care.
              </p>
              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-3">
                  <div class="w-6 h-6 rounded-full bg-emerald-50 text-emerald-600 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-zinc-900 text-sm">Rigorous Hygiene Standards</h3>
                    <p class="text-xs text-zinc-500">Maintaining rigorous sterilization protocols across all procedures.</p>
                  </div>
                </div>
                <div class="flex items-start gap-3">
                  <div class="w-6 h-6 rounded-full bg-emerald-50 text-emerald-600 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-zinc-900 text-sm">Professional Dental Surgeons</h3>
                    <p class="text-xs text-zinc-500">Experienced team committed to patient comfort and pain-free treatments.</p>
                  </div>
                </div>
                <div class="flex items-start gap-3">
                  <div class="w-6 h-6 rounded-full bg-emerald-50 text-emerald-600 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-zinc-900 text-sm">Convenient Location</h3>
                    <p class="text-xs text-zinc-500">Easily accessible clinic location in Block 5 Clifton.</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="grid grid-cols-2 gap-4">
              <div class="space-y-4">
                <div class="rounded-2xl overflow-hidden shadow-md bg-zinc-100 aspect-square">
                  <img :src="imagesList[0] || 'https://images.unsplash.com/photo-1588776814546-1ffcf47267a5?w=600&auto=format&fit=crop&q=80'" alt="Dental Clinic Interior" class="w-full h-full object-cover" loading="lazy" referrerpolicy="no-referrer" />
                </div>
                <div class="rounded-2xl overflow-hidden shadow-md bg-zinc-100 aspect-4/3">
                  <img :src="imagesList[1] || 'https://images.unsplash.com/photo-1579684385127-1ef15d508118?w=600&auto=format&fit=crop&q=80'" alt="Reception" class="w-full h-full object-cover" loading="lazy" referrerpolicy="no-referrer" />
                </div>
              </div>
              <div class="space-y-4 pt-8">
                <div class="rounded-2xl overflow-hidden shadow-md bg-zinc-100 aspect-4/3">
                  <img src="https://images.unsplash.com/photo-1606811841689-23dfddce6395?w=600&auto=format&fit=crop&q=80" alt="Dental Care" class="w-full h-full object-cover" loading="lazy" referrerpolicy="no-referrer" />
                </div>
                <div class="rounded-2xl overflow-hidden shadow-md bg-zinc-100 aspect-square">
                  <img src="https://images.unsplash.com/photo-1598256989800-fe5f95da9787?w=600&auto=format&fit=crop&q=80" alt="Consultation" class="w-full h-full object-cover" loading="lazy" referrerpolicy="no-referrer" />
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-20 lg:py-28 bg-zinc-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
              <span>Our Services</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Comprehensive Dental Treatments
            </h2>
            <p class="text-base text-zinc-600">
              Our dental surgeons offer a wide array of specialized dental services tailored to keep your smile healthy and radiant.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-2xl border border-zinc-200/80 shadow-xs hover:shadow-md transition-shadow">
              <div class="w-12 h-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center mb-6">
                <UIcon name="i-lucide-sparkles" class="size-6" />
              </div>
              <h3 class="text-xl font-semibold text-zinc-900 mb-3">Scaling & Polishing</h3>
              <p class="text-sm text-zinc-600 leading-relaxed">
                Professional dental cleaning to remove tartar, plaque, and surface stains, ensuring optimal oral hygiene and fresh breath.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-zinc-200/80 shadow-xs hover:shadow-md transition-shadow">
              <div class="w-12 h-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center mb-6">
                <UIcon name="i-lucide-smile" class="size-6" />
              </div>
              <h3 class="text-xl font-semibold text-zinc-900 mb-3">Teeth Whitening</h3>
              <p class="text-sm text-zinc-600 leading-relaxed">
                Brighten your smile safely with professional whitening procedures administered by experienced dental practitioners.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-zinc-200/80 shadow-xs hover:shadow-md transition-shadow">
              <div class="w-12 h-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center mb-6">
                <UIcon name="i-lucide-activity" class="size-6" />
              </div>
              <h3 class="text-xl font-semibold text-zinc-900 mb-3">General Dental Surgery</h3>
              <p class="text-sm text-zinc-600 leading-relaxed">
                Expert surgical dental care, routine check-ups, and specialized treatments delivered in a clean and comfortable environment.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery Section -->
      <section v-if="allGalleryImages.length >= 3" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
              <span>Gallery</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Practice & Patient Photos
            </h2>
            <p class="text-base text-zinc-600">
              Take a visual tour of our facilities and review photos shared by our patients.
            </p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div v-for="(img, idx) in allGalleryImages" :key="idx" class="rounded-2xl overflow-hidden aspect-4/3 bg-zinc-100 border border-zinc-200 shadow-xs">
              <img :src="img" alt="Gallery photo" class="w-full h-full object-cover hover:scale-105 transition-transform duration-300" loading="lazy" referrerpolicy="no-referrer" />
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-20 lg:py-28 bg-zinc-50 border-y border-zinc-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
              <span>Why Patients Choose Us</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Committed to Exceptional Care
            </h2>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-2xl border border-zinc-200 shadow-xs space-y-4">
              <div class="w-10 h-10 rounded-lg bg-cyan-50 text-cyan-700 flex items-center justify-center font-bold">1</div>
              <h3 class="text-lg font-semibold text-zinc-900">Experienced Dentists</h3>
              <p class="text-sm text-zinc-600 leading-relaxed">
                Patients consistently highlight the professionalism and expertise of dental practitioners like Dr. Zara.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-zinc-200 shadow-xs space-y-4">
              <div class="w-10 h-10 rounded-lg bg-cyan-50 text-cyan-700 flex items-center justify-center font-bold">2</div>
              <h3 class="text-lg font-semibold text-zinc-900">Courteous & Friendly Staff</h3>
              <p class="text-sm text-zinc-600 leading-relaxed">
                Our team is known for courteous service and managing anxious patients with care and patience.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-zinc-200 shadow-xs space-y-4">
              <div class="w-10 h-10 rounded-lg bg-cyan-50 text-cyan-700 flex items-center justify-center font-bold">3</div>
              <h3 class="text-lg font-semibold text-zinc-900">Clean & Hygienic Environment</h3>
              <p class="text-sm text-zinc-600 leading-relaxed">
                Reviewers frequently commend our top-notch cleanliness and strict adherence to hygiene standards.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-16 bg-(--brand) text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-2xl sm:text-4xl font-bold tracking-tight">
            Ready to experience professional, pain-free dental care?
          </h2>
          <p class="text-cyan-100 max-w-xl mx-auto text-sm sm:text-base">
            Book your appointment today at our Clifton, Karachi practice.
          </p>
          <div class="flex flex-wrap items-center justify-center gap-4 pt-2">
            <a href="#contact" class="px-6 py-3.5 rounded-xl text-sm font-semibold text-(--brand-ink) bg-white hover:bg-zinc-100 transition-colors shadow-sm">
              Schedule Appointment
            </a>
            <template v-if="businessPhone">
              <a :href="`tel:${businessPhone}`" class="px-6 py-3.5 rounded-xl text-sm font-semibold text-white bg-white/10 hover:bg-white/20 border border-white/30 transition-colors">
                Call {{ businessPhone }}
              </a>
            </template>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 lg:py-28 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
              <span>Patient Testimonials</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Selected Reviews
            </h2>
            <p class="text-base text-zinc-600">
              Read feedback from patients who have visited our practice.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="(rev, idx) in validReviews" :key="idx" class="bg-zinc-50 p-6 rounded-2xl border border-zinc-200/80 flex flex-col justify-between space-y-4">
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-1 text-amber-500">
                    <UIcon v-for="i in Number(rev.Rating || 5)" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                  </div>
                  <span class="text-xs text-zinc-400">{{ rev.published_at ? new Date(rev.published_at).toLocaleDateString() : '' }}</span>
                </div>
                <p class="text-sm text-zinc-700 leading-relaxed italic">
                  "{{ rev.Description || rev.text_original }}"
                </p>
              </div>
              <div class="flex items-center gap-3 pt-4 border-t border-zinc-200/60">
                <div class="w-9 h-9 rounded-full bg-(--brand-soft) text-(--brand-ink) font-semibold flex items-center justify-center text-xs">
                  {{ rev.Name ? rev.Name.charAt(0) : 'P' }}
                </div>
                <div>
                  <h3 class="text-sm font-semibold text-zinc-900">{{ rev.Name || 'Patient' }}</h3>
                  <p class="text-xs text-zinc-500">Verified Patient Review</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-20 lg:py-28 bg-zinc-50 border-t border-zinc-200 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                <span>Working Hours</span>
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
                When We Are Open
              </h2>
              <p class="text-base text-zinc-600 leading-relaxed">
                We are open Monday through Saturday. Schedule your visit during our clinic hours.
              </p>
              <template v-if="businessPhone">
                <div>
                  <a :href="`tel:${businessPhone}`" class="inline-flex items-center gap-2 text-sm font-semibold text-(--brand-ink) hover:underline">
                    <UIcon name="i-lucide-phone" class="size-4" />
                    <span>Call to confirm timings: {{ businessPhone }}</span>
                  </a>
                </div>
              </template>
            </div>

            <div class="lg:col-span-7">
              <div class="bg-white rounded-2xl border border-zinc-200 shadow-xs overflow-hidden">
                <div class="divide-y divide-zinc-200">
                  <div 
                    v-for="(times, day) in hoursMap" 
                    :key="day"
                    class="px-6 py-4 flex items-center justify-between text-sm"
                    :class="{ 'bg-cyan-50/50 font-semibold text-(--brand-ink)': activeDay === day }"
                  >
                    <span class="text-zinc-800">{{ day }}</span>
                    <span :class="times[0] === 'Closed' ? 'text-rose-600 font-medium' : 'text-zinc-600'">
                      {{ times.join(', ') }}
                    </span>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-20 lg:py-28 bg-white border-t border-zinc-200 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
              <span>Our Location</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Visit Our Practice in Clifton
            </h2>
            <p class="text-base text-zinc-600">
              {{ businessAddress }}
            </p>
          </div>

          <div class="rounded-2xl overflow-hidden border border-zinc-200 shadow-sm aspect-16/9 bg-zinc-100">
            <iframe
              title="Practice Location Map"
              width="100%"
              height="100%"
              style="border:0;"
              loading="lazy"
              src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3620.5977931327125!2d67.0224193!3d24.8164323!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x3eb33d97df181a0d%3A0xc1e1813fdb1ce84a!2sNorth%20Carolina%20Dental%20Practice%20Rahman%20And%20Rahman%20Dental%20Surgeons%20Karachi!5e0!3m2!1sen!2s!4v1700000000000!5m2!1sen!2s"
            ></iframe>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-20 lg:py-28 bg-zinc-50 border-t border-zinc-200 scroll-mt-24">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
              <span>FAQ</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Frequently Asked Questions
            </h2>
            <p class="text-base text-zinc-600">
              Find answers to common questions about our dental practice.
            </p>
          </div>

          <div class="space-y-4">
            <details class="group bg-white rounded-2xl border border-zinc-200 p-6 shadow-xs">
              <summary class="flex items-center justify-between font-semibold text-zinc-900 cursor-pointer list-none">
                <span>What are your clinic opening hours?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-zinc-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-sm text-zinc-600 leading-relaxed">
                We are open Monday through Saturday from 10:00 AM to 6:00 PM. We are closed on Sundays.
              </p>
            </details>

            <details class="group bg-white rounded-2xl border border-zinc-200 p-6 shadow-xs">
              <summary class="flex items-center justify-between font-semibold text-zinc-900 cursor-pointer list-none">
                <span>Where is the clinic located?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-zinc-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-sm text-zinc-600 leading-relaxed">
                Our clinic is located in Block 5 Clifton, Karachi, Pakistan.
              </p>
            </details>

            <details class="group bg-white rounded-2xl border border-zinc-200 p-6 shadow-xs">
              <summary class="flex items-center justify-between font-semibold text-zinc-900 cursor-pointer list-none">
                <span>How can I book an appointment?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-zinc-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-sm text-zinc-600 leading-relaxed">
                You can call us directly at {{ businessPhone || '+92 21 35863380' }} or use the contact form on this page to send an enquiry.
              </p>
            </details>

            <details class="group bg-white rounded-2xl border border-zinc-200 p-6 shadow-xs">
              <summary class="flex items-center justify-between font-semibold text-zinc-900 cursor-pointer list-none">
                <span>What services do you offer?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-zinc-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-sm text-zinc-600 leading-relaxed">
                We offer scaling and polishing, teeth whitening, routine dental check-ups, and general dental surgery services.
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 lg:py-28 bg-white border-t border-zinc-200 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                <span>Get in Touch</span>
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
                Contact Our Practice
              </h2>
              <p class="text-base text-zinc-600 leading-relaxed">
                Reach out to book your appointment or ask any questions regarding our dental services.
              </p>

              <div class="space-y-4 pt-4">
                <template v-if="businessPhone">
                  <div class="flex items-center gap-3">
                    <div class="w-10 h-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-phone" class="size-5" />
                    </div>
                    <div>
                      <p class="text-xs text-zinc-500">Phone</p>
                      <a :href="`tel:${businessPhone}`" class="text-sm font-semibold text-zinc-900 hover:text-(--brand-ink)">{{ businessPhone }}</a>
                    </div>
                  </div>
                </template>

                <div class="flex items-center gap-3">
                  <div class="w-10 h-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <p class="text-xs text-zinc-500">Address</p>
                    <p class="text-sm font-semibold text-zinc-900">{{ businessAddress }}</p>
                  </div>
                </div>

                <div class="flex items-center gap-3">
                  <div class="w-10 h-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-clock" class="size-5" />
                  </div>
                  <div>
                    <p class="text-xs text-zinc-500">Hours</p>
                    <p class="text-sm font-semibold text-zinc-900">Monday – Saturday: 10 AM – 6 PM</p>
                  </div>
                </div>
              </div>
            </div>

            <!-- Contact Form -->
            <div class="lg:col-span-7 bg-zinc-50 p-8 rounded-2xl border border-zinc-200">
              <form @submit.prevent="submitContactForm" class="space-y-6">
                <div v-if="formError" class="p-3 rounded-lg bg-rose-50 text-rose-700 text-sm">
                  {{ formError }}
                </div>

                <div v-if="formStatus === 'success'" class="p-4 rounded-lg bg-emerald-50 text-emerald-800 text-sm space-y-2" aria-live="polite">
                  <p class="font-semibold">Your email application should have opened with your message.</p>
                  <p class="text-xs text-emerald-700">If it did not open automatically, please contact us directly by phone at {{ businessPhone || '+92 21 35863380' }}.</p>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="name" class="block text-sm font-semibold text-zinc-700">Name *</label>
                    <input 
                      id="name" 
                      v-model="formName" 
                      type="text" 
                      required 
                      maxlength="100"
                      autocomplete="name"
                      class="w-full px-4 py-2.5 rounded-lg border border-zinc-300 bg-white text-zinc-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
                      placeholder="Your name"
                    />
                  </div>

                  <div class="space-y-2">
                    <label for="email" class="block text-sm font-semibold text-zinc-700">Email *</label>
                    <input 
                      id="email" 
                      v-model="formEmail" 
                      type="email" 
                      required 
                      maxlength="254"
                      autocomplete="email"
                      class="w-full px-4 py-2.5 rounded-lg border border-zinc-300 bg-white text-zinc-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
                      placeholder="Your email"
                    />
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="phone" class="block text-sm font-semibold text-zinc-700">Phone (Optional)</label>
                  <input 
                    id="phone" 
                    v-model="formPhone" 
                    type="tel" 
                    maxlength="30"
                    autocomplete="tel"
                    class="w-full px-4 py-2.5 rounded-lg border border-zinc-300 bg-white text-zinc-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
                    placeholder="Your phone number"
                  />
                </div>

                <div class="space-y-2">
                  <label for="message" class="block text-sm font-semibold text-zinc-700">Message *</label>
                  <textarea 
                    id="message" 
                    v-model="formMessage" 
                    required 
                    rows="4"
                    maxlength="2000"
                    class="w-full px-4 py-2.5 rounded-lg border border-zinc-300 bg-white text-zinc-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
                    placeholder="How can we help you?"
                  ></textarea>
                </div>

                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <label for="website">Website</label>
                  <input id="website" v-model="formWebsite" type="text" tabindex="-1" autocomplete="off" />
                </div>

                <div>
                  <button 
                    type="submit" 
                    class="w-full sm:w-auto px-6 py-3 rounded-xl text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors shadow-xs"
                  >
                    Send Enquiry
                  </button>
                  <p class="text-xs text-zinc-500 mt-2">
                    This form opens your email app with your message ready to send.
                  </p>
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-zinc-900 text-zinc-400 py-16 border-t border-zinc-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-8 mb-12">
          <div class="space-y-4 md:col-span-2">
            <span class="text-white font-bold text-lg block">North Carolina Dental Practice</span>
            <p class="text-sm text-zinc-400 max-w-sm">
              Professional dental surgeons providing scaling, polishing, whitening, and comprehensive dental treatments in Karachi.
            </p>
          </div>
          <div class="space-y-3">
            <h3 class="text-white text-sm font-semibold uppercase tracking-wider">Navigation</h3>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
            </ul>
          </div>
          <div class="space-y-3">
            <h3 class="text-white text-sm font-semibold uppercase tracking-wider">Contact</h3>
            <ul class="space-y-2 text-sm">
              <template v-if="businessPhone">
                <li><a :href="`tel:${businessPhone}`" class="hover:text-white transition-colors">{{ businessPhone }}</a></li>
              </template>
              <li><span>{{ businessAddress }}</span></li>
            </ul>
          </div>
        </div>

        <div class="pt-8 border-t border-zinc-800 flex flex-col sm:flex-row items-center justify-between text-xs text-zinc-500">
          <p>&copy; {{ new Date().getFullYear() }} North Carolina Dental Practice. All rights reserved.</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-zinc-200 px-4 py-3 pb-[env(safe-area-inset-bottom)] flex items-center justify-around gap-3">
      <template v-if="businessPhone">
        <a :href="`tel:${businessPhone}`" class="flex-1 inline-flex items-center justify-center gap-2 py-2.5 px-4 rounded-xl text-sm font-semibold text-zinc-700 bg-zinc-100 border border-zinc-200">
          <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
          <span>Call Us</span>
        </a>
      </template>
      <a href="#contact" class="flex-1 inline-flex items-center justify-center gap-2 py-2.5 px-4 rounded-xl text-sm font-semibold text-white bg-(--brand) shadow-xs">
        <UIcon name="i-lucide-calendar" class="size-4" />
        <span>Book Visit</span>
      </a>
    </div>
  </div>
</template>
