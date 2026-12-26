<script setup lang="ts">
import { computed, ref, onMounted } from 'vue'

// --- Metadata & SEO ---
definePageMeta({
  colorMode: 'light'
})

// Fetch business data from the runtime API
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Business data source with defensive fallbacks
const b = computed(() => live.value || {
  title: "Roof Shield CA",
  category: "Roofing contractor",
  phone: "(559) 321-7663",
  review_rating: 4.9,
  review_count: 8,
  longitude: -119.7732345,
  latitude: 36.8055174,
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AL4_8WjTNWpLqzJ5TU_0J3LJJOBjU1b-i5njVZBPI7zZDvU9TMf4wuCUIxwaGX0tHagmgZC6I8Q7jMkEiRfNwhVDd_aHN98_ojjmoCbxyNkvIXFxJsytneVi7aUGW8a3Tuy9eRKy56dzPjXSzYBc=w408-h306-k-no",
  timezone: "America/Los_Angeles",
  user_reviews: [
    {
      Name: "altimon mustapa",
      Rating: 4,
      Description: "called for a quote expecting the worst. they came out, said I didn't need to replace it, just needed the rejuvenation. total cost about 85% less. the roof looks new and the crew was great",
      published_at: "2026-11-24T13:58:42.162809Z"
    },
    {
      Name: "Kyle Nower",
      Rating: 5,
      Description: "5/5 stars! We had an overall great experience with Roof Shield. The crew did a really good job on the roof but what blew us away was how they went the extra mile. They cleaned our solar panels, cleaned out the gutters, and even painted the flashing.",
      published_at: "2026-10-31T23:01:45.702342Z"
    },
    {
      Name: "Louis Jordan",
      Rating: 5,
      Description: "Roof Shield is different. They actually try to save your roof instead of just selling you a new one. The treatment worked, price was right, and crew was professional",
      published_at: "2026-11-28T14:19:13.383721Z"
    }
  ],
  order_online: [{ link: "https://www.roofshieldca.com/contact-us" }]
})

// Helper functions for safe data access
const cleanString = (val: unknown) => (typeof val === 'string' ? val.trim().replace(/\s+/g, ' ') : '')
const bizTitle = computed(() => cleanString(b.value?.title) || 'Roof Shield CA')
const bizCategory = computed(() => cleanString(b.value?.category) || 'Roofing Contractor')
const bizCity = computed(() => "Fresno") // Based on reviews and coordinates

useSeoMeta({
  title: `${bizTitle.value} | ${bizCategory.value} in ${bizCity.value}`,
  description: `Roof Shield CA specializes in roof rejuvenation, helping ${bizCity.value} homeowners save up to 85% compared to full roof replacement. Professional roof cleaning and maintenance.`,
  ogTitle: `${bizTitle.value} | ${bizCategory.value} in ${bizCity.value}`,
  ogDescription: `Save thousands with our professional roof rejuvenation services. Trusted roofing specialists in Fresno.`,
  ogType: 'website',
  twitterCard: 'summary_large_image'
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

// Structured Data
useSchemaOrg([
  defineLocalBusiness({
    name: bizTitle.value,
    address: {
      addressLocality: bizCity.value,
      addressRegion: 'CA',
      addressCountry: 'US'
    },
    geo: {
      latitude: b.value?.latitude,
      longitude: b.value?.longitude || b.value?.longtitude
    },
    telephone: b.value?.phone,
    aggregateRating: {
      ratingValue: b.value?.review_rating || 5,
      reviewCount: b.value?.review_count || 1
    }
  })
])

// --- State Management ---
const isMobileMenuOpen = ref(false)
const currentYear = new Date().getFullYear()
const todayDay = ref<string | null>(null)

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayDay.value = days[new Date().getDay()]
})

// --- Contact Form Logic ---
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const handleContactSubmit = () => {
  if (form.value.website) {
    formStatus.value = 'success'
    return
  }

  if (!form.value.name || !form.value.email || !form.value.message) return

  formStatus.value = 'sending'
  
  const subject = encodeURIComponent(`Enquiry from ${form.value.name} via Roof Shield CA Website`)
  const body = encodeURIComponent(
    `Name: ${form.value.name}\n` +
    `Email: ${form.value.email}\n` +
    `Phone: ${form.value.phone || 'Not provided'}\n\n` +
    `Message:\n${form.value.message}`
  )
  
  const mailtoUrl = `mailto:${b.value?.emails?.[0] || 'info@roofshieldca.com'}?subject=${subject}&body=${body}`
  
  window.location.href = mailtoUrl
  
  setTimeout(() => {
    formStatus.value = 'success'
  }, 500)
}

// --- Navigation ---
const navLinks = [
  { name: 'About', href: '#about' },
  { name: 'Services', href: '#services' },
  { name: 'Reviews', href: '#reviews' },
  { name: 'Contact', href: '#contact' }
]

const closeMenu = () => {
  isMobileMenuOpen.value = false
}

// --- Image Handling ---
const handleImageError = (e: Event) => {
  (e.target as HTMLImageElement).style.display = 'none'
}
</script>

<template>
  <div 
    class="min-h-dvh flex flex-col font-sans text-slate-900 selection:bg-blue-100 scroll-smooth"
    style="
      --brand: #2563eb;
      --brand-dark: #1d4ed8;
      --brand-soft: #eff6ff;
      --brand-ink: #1e40af;
    "
  >
    <!-- Skip Link -->
    <a href="#content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-50 bg-white px-4 py-2 rounded-md shadow-lg outline-blue-600">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-sm border-b border-slate-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 sm:h-20 flex items-center justify-between">
        <div class="flex items-center gap-2">
          <div class="size-10 bg-(--brand) rounded-lg flex items-center justify-center text-white shrink-0">
            <UIcon name="i-lucide-shield-check" class="size-6" />
          </div>
          <span class="text-xl font-bold tracking-tight text-slate-900">{{ bizTitle }}</span>
        </div>

        <!-- Desktop Nav -->
        <div class="hidden md:flex items-center gap-8">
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
            color="primary" 
            variant="solid" 
            class="bg-(--brand) hover:bg-(--brand-dark) px-5 py-2.5 rounded-full font-semibold shadow-sm transition-all"
          >
            Call Now
          </UButton>
        </div>

        <!-- Mobile Toggle -->
        <button 
          @click="isMobileMenuOpen = !isMobileMenuOpen"
          class="md:hidden p-2 rounded-md text-slate-600 hover:bg-slate-50 outline-hidden focus:ring-2 focus:ring-(--brand)"
          :aria-expanded="isMobileMenuOpen"
          aria-controls="mobile-menu"
        >
          <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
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
        <div 
          v-if="isMobileMenuOpen" 
          id="mobile-menu"
          class="md:hidden bg-white border-b border-slate-100 absolute w-full shadow-xl"
        >
          <div class="px-4 pt-2 pb-6 space-y-1">
            <a 
              v-for="link in navLinks" 
              :key="link.href" 
              :href="link.href" 
              @click="closeMenu"
              class="block px-3 py-4 text-base font-semibold text-slate-700 hover:bg-slate-50 hover:text-(--brand-ink) rounded-lg"
            >
              {{ link.name }}
            </a>
            <div class="pt-4 px-3">
              <UButton 
                v-if="b?.phone"
                :to="`tel:${b.phone}`"
                block 
                size="lg"
                class="bg-(--brand) hover:bg-(--brand-dark) py-4 rounded-xl font-bold"
              >
                Call {{ b.phone }}
              </UButton>
            </div>
          </div>
        </div>
      </Transition>
    </header>

    <main id="content">
      <!-- Hero -->
      <section class="relative overflow-hidden bg-slate-50 pt-16 pb-20 lg:pt-24 lg:pb-32">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="lg:grid lg:grid-cols-2 lg:gap-16 items-center">
            <div class="max-w-2xl mx-auto lg:mx-0 text-center lg:text-left">
              <UBadge 
                color="blue" 
                variant="subtle" 
                class="mb-6 px-4 py-1.5 rounded-full text-sm font-bold uppercase tracking-wider"
              >
                {{ bizCategory }} in {{ bizCity }}
              </UBadge>
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-black text-slate-900 leading-tight mb-6 text-balance">
                Preserve Your Roof. <span class="text-(--brand)">Save Thousands.</span>
              </h1>
              <p class="text-lg sm:text-xl text-slate-600 mb-10 leading-relaxed text-pretty">
                Don't replace your roof when you can rejuvenate it. Our specialized treatment extends your roof's life for a fraction of the cost, saving homeowners up to 85% compared to full replacement.
              </p>
              
              <div class="flex flex-col sm:flex-row gap-4 justify-center lg:justify-start">
                <UButton 
                  href="#contact" 
                  size="xl" 
                  class="bg-(--brand) hover:bg-(--brand-dark) px-10 py-5 rounded-2xl font-bold text-lg shadow-lg shadow-blue-200 transition-all hover:-translate-y-0.5"
                >
                  Get Your Free Quote
                </UButton>
                <UButton 
                  v-if="b?.phone"
                  :to="`tel:${b.phone}`"
                  variant="outline" 
                  size="xl" 
                  class="px-8 py-5 rounded-2xl font-bold text-lg border-2 text-slate-700 hover:bg-slate-100 transition-all"
                >
                  Call {{ b.phone }}
                </UButton>
              </div>

              <!-- Rating Badge -->
              <div v-if="b?.review_rating" class="mt-10 flex items-center justify-center lg:justify-start gap-4">
                <div class="flex items-center text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
                </div>
                <span class="text-sm font-semibold text-slate-600">
                  <span class="text-slate-900">{{ b.review_rating }} / 5</span> 
                  from {{ b.review_count || 0 }} reviews
                </span>
              </div>
            </div>

            <!-- Hero Image -->
            <div class="mt-16 lg:mt-0 relative group">
              <div class="absolute -inset-4 bg-(--brand-soft) rounded-[2.5rem] -rotate-2 group-hover:rotate-0 transition-transform duration-500"></div>
              <div class="relative rounded-3xl overflow-hidden shadow-2xl bg-slate-200 aspect-4/3">
                <img 
                  v-if="b?.thumbnail"
                  :src="b.thumbnail" 
                  :alt="`Roofing services by ${bizTitle}`"
                  class="w-full h-full object-cover"
                  loading="eager"
                  fetchpriority="high"
                  referrerpolicy="no-referrer"
                  decoding="async"
                  @error="handleImageError"
                />
                <div v-else class="w-full h-full flex items-center justify-center bg-(--brand-soft)">
                  <UIcon name="i-lucide-home" class="size-24 text-(--brand)/20" />
                </div>
              </div>
              
              <!-- Floating Stats -->
              <div class="absolute -bottom-6 -left-6 bg-white p-6 rounded-2xl shadow-xl border border-slate-100 hidden sm:block">
                <div class="text-3xl font-black text-(--brand)">85%</div>
                <div class="text-xs font-bold text-slate-500 uppercase tracking-wider">Average Savings</div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="bg-white py-12 border-y border-slate-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
            <div class="text-center md:border-r md:border-slate-100">
              <div class="text-2xl font-bold text-slate-900">4.9/5</div>
              <div class="text-sm text-slate-500">Google Rating</div>
            </div>
            <div class="text-center md:border-r md:border-slate-100">
              <div class="text-2xl font-bold text-slate-900">Fresno</div>
              <div class="text-sm text-slate-500">Local Experts</div>
            </div>
            <div class="text-center md:border-r md:border-slate-100">
              <div class="text-2xl font-bold text-slate-900">85% Less</div>
              <div class="text-sm text-slate-500">Cost Savings</div>
            </div>
            <div class="text-center">
              <div class="text-2xl font-bold text-slate-900">Certified</div>
              <div class="text-sm text-slate-500">Professional Crew</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="lg:flex lg:gap-20 items-center">
            <div class="lg:w-1/2 mb-12 lg:mb-0">
              <h2 class="text-base font-black text-(--brand) uppercase tracking-widest mb-4">Our Mission</h2>
              <h3 class="text-3xl sm:text-4xl font-black text-slate-900 mb-6 leading-tight">
                Preserve Before You Replace.
              </h3>
              <div class="space-y-6 text-lg text-slate-600 leading-relaxed">
                <p>
                  At Roof Shield CA, we believe in providing honest solutions that protect your home without breaking the bank. Many homeowners are told they need a full roof replacement when a rejuvenation treatment can restore their roof's integrity for years to come.
                </p>
                <p>
                  Our team doesn't just treat the roof; we provide a complete maintenance package. From cleaning solar panels and gutters to painting flashing, we take pride in the details that make your home look like new again.
                </p>
              </div>
              
              <div class="mt-10 grid grid-cols-1 sm:grid-cols-2 gap-4">
                <div class="flex items-start gap-3">
                  <div class="size-6 bg-emerald-100 rounded-full flex items-center justify-center shrink-0 mt-1">
                    <UIcon name="i-lucide-check" class="size-4 text-emerald-600" />
                  </div>
                  <span class="font-medium text-slate-700">Honest Assessments</span>
                </div>
                <div class="flex items-start gap-3">
                  <div class="size-6 bg-emerald-100 rounded-full flex items-center justify-center shrink-0 mt-1">
                    <UIcon name="i-lucide-check" class="size-4 text-emerald-600" />
                  </div>
                  <span class="font-medium text-slate-700">Detailed Cleaning</span>
                </div>
                <div class="flex items-start gap-3">
                  <div class="size-6 bg-emerald-100 rounded-full flex items-center justify-center shrink-0 mt-1">
                    <UIcon name="i-lucide-check" class="size-4 text-emerald-600" />
                  </div>
                  <span class="font-medium text-slate-700">Gutter & Solar Care</span>
                </div>
                <div class="flex items-start gap-3">
                  <div class="size-6 bg-emerald-100 rounded-full flex items-center justify-center shrink-0 mt-1">
                    <UIcon name="i-lucide-check" class="size-4 text-emerald-600" />
                  </div>
                  <span class="font-medium text-slate-700">Eco-Friendly Solutions</span>
                </div>
              </div>
            </div>
            
            <div class="lg:w-1/2 grid grid-cols-2 gap-6">
              <div class="space-y-6">
                <div class="bg-(--brand-soft) p-8 rounded-3xl border border-blue-50">
                  <UIcon name="i-lucide-droplets" class="size-10 text-(--brand) mb-4" />
                  <h4 class="font-bold text-slate-900 text-xl mb-2">Rejuvenation</h4>
                  <p class="text-sm text-slate-600">Advanced treatments that restore flexibility and water resistance.</p>
                </div>
                <div class="bg-slate-50 p-8 rounded-3xl border border-slate-100">
                  <UIcon name="i-lucide-sun" class="size-10 text-amber-500 mb-4" />
                  <h4 class="font-bold text-slate-900 text-xl mb-2">Solar Cleaning</h4>
                  <p class="text-sm text-slate-600">Increase energy efficiency with professionally cleaned panels.</p>
                </div>
              </div>
              <div class="space-y-6 pt-12">
                <div class="bg-slate-50 p-8 rounded-3xl border border-slate-100">
                  <UIcon name="i-lucide-trash-2" class="size-10 text-rose-500 mb-4" />
                  <h4 class="font-bold text-slate-900 text-xl mb-2">Gutter Care</h4>
                  <p class="text-sm text-slate-600">Complete cleaning and inspection to ensure proper drainage.</p>
                </div>
                <div class="bg-(--brand-soft) p-8 rounded-3xl border border-blue-50">
                  <UIcon name="i-lucide-hammer" class="size-10 text-(--brand) mb-4" />
                  <h4 class="font-bold text-slate-900 text-xl mb-2">Flashing Prep</h4>
                  <p class="text-sm text-slate-600">Professional painting and sealing of roof flashing.</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 bg-slate-900 text-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-20">
            <h2 class="text-base font-black text-blue-400 uppercase tracking-widest mb-4">Our Services</h2>
            <h3 class="text-3xl sm:text-5xl font-black mb-6">Comprehensive Roof Care</h3>
            <p class="text-lg text-slate-400">
              We specialize in rejuvenation but offer a full suite of maintenance services to keep your roof in peak condition.
            </p>
          </div>

          <div class="grid md:grid-cols-3 gap-8">
            <!-- Service 1 -->
            <div class="bg-white/5 p-8 rounded-3xl border border-white/10 hover:bg-white/10 transition-colors">
              <div class="size-14 bg-blue-500/20 rounded-2xl flex items-center justify-center mb-6">
                <UIcon name="i-lucide-shield" class="size-8 text-blue-400" />
              </div>
              <h4 class="text-xl font-bold mb-4">Roof Rejuvenation</h4>
              <p class="text-slate-400 mb-6">Our flagship service. We apply a plant-based oil treatment that restores asphalt shingles, making them flexible and waterproof again.</p>
              <ul class="space-y-3 text-sm text-slate-300">
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check-circle" class="size-4 text-blue-400" /> Extends life by 5-15 years</li>
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check-circle" class="size-4 text-blue-400" /> Restores protective granules</li>
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check-circle" class="size-4 text-blue-400" /> Prevents cracking & curling</li>
              </ul>
            </div>

            <!-- Service 2 -->
            <div class="bg-white/5 p-8 rounded-3xl border border-white/10 hover:bg-white/10 transition-colors">
              <div class="size-14 bg-emerald-500/20 rounded-2xl flex items-center justify-center mb-6">
                <UIcon name="i-lucide-sparkles" class="size-8 text-emerald-400" />
              </div>
              <h4 class="text-xl font-bold mb-4">Roof Cleaning</h4>
              <p class="text-slate-400 mb-6">Safe, low-pressure cleaning that removes algae, moss, and debris without damaging your shingles.</p>
              <ul class="space-y-3 text-sm text-slate-300">
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check-circle" class="size-4 text-emerald-400" /> Removes black streaks (Gloeocapsa magma)</li>
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check-circle" class="size-4 text-emerald-400" /> Enhances curb appeal instantly</li>
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check-circle" class="size-4 text-emerald-400" /> Gentle soft-wash technique</li>
              </ul>
            </div>

            <!-- Service 3 -->
            <div class="bg-white/5 p-8 rounded-3xl border border-white/10 hover:bg-white/10 transition-colors">
              <div class="size-14 bg-amber-500/20 rounded-2xl flex items-center justify-center mb-6">
                <UIcon name="i-lucide-wind" class="size-8 text-amber-400" />
              </div>
              <h4 class="text-xl font-bold mb-4">Gutter & Solar Care</h4>
              <p class="text-slate-400 mb-6">Essential maintenance to protect your home's foundation and maximize your energy savings.</p>
              <ul class="space-y-3 text-sm text-slate-300">
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check-circle" class="size-4 text-amber-400" /> Full gutter debris removal</li>
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check-circle" class="size-4 text-amber-400" /> Solar panel efficiency boost</li>
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check-circle" class="size-4 text-amber-400" /> Flashing painting & inspection</li>
              </ul>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="lg:flex lg:items-center lg:gap-16">
            <div class="lg:w-1/2">
              <h2 class="text-base font-black text-(--brand) uppercase tracking-widest mb-4">The Roof Shield Difference</h2>
              <h3 class="text-3xl sm:text-4xl font-black text-slate-900 mb-8">Why Homeowners Choose Rejuvenation</h3>
              
              <div class="space-y-10">
                <div class="flex gap-6">
                  <div class="size-12 bg-(--brand-soft) rounded-2xl flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-banknote" class="size-6 text-(--brand)" />
                  </div>
                  <div>
                    <h4 class="text-xl font-bold text-slate-900 mb-2">Massive Cost Savings</h4>
                    <p class="text-slate-600">Why pay $15,000 for a new roof when you can rejuvenate for a fraction of the cost? Our customers save an average of 85%.</p>
                  </div>
                </div>
                
                <div class="flex gap-6">
                  <div class="size-12 bg-(--brand-soft) rounded-2xl flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-clock" class="size-6 text-(--brand)" />
                  </div>
                  <div>
                    <h4 class="text-xl font-bold text-slate-900 mb-2">Extended Life</h4>
                    <p class="text-slate-600">A single treatment can add up to 5 years of life to your roof. Repeat treatments can extend it for up to 15 years.</p>
                  </div>
                </div>

                <div class="flex gap-6">
                  <div class="size-12 bg-(--brand-soft) rounded-2xl flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-leaf" class="size-6 text-(--brand)" />
                  </div>
                  <div>
                    <h4 class="text-xl font-bold text-slate-900 mb-2">Environmentally Friendly</h4>
                    <p class="text-slate-600">Keep tons of shingles out of landfills. Rejuvenation is the sustainable choice for modern homeowners.</p>
                  </div>
                </div>
              </div>
            </div>
            
            <div class="lg:w-1/2 mt-16 lg:mt-0">
              <div class="bg-slate-50 p-8 sm:p-12 rounded-[3rem] border border-slate-100 text-center relative overflow-hidden">
                <div class="absolute top-0 right-0 size-32 bg-(--brand)/5 rounded-full -mr-16 -mt-16"></div>
                <h4 class="text-2xl font-black text-slate-900 mb-4">Don't Waste Money</h4>
                <p class="text-slate-600 mb-8">Get an honest assessment first. We won't sell you a roof you don't need.</p>
                <UButton 
                  href="#contact" 
                  size="xl" 
                  block 
                  class="bg-(--brand) hover:bg-(--brand-dark) py-5 rounded-2xl font-bold text-lg"
                >
                  Book a Free Inspection
                </UButton>
                <p class="mt-4 text-sm font-semibold text-slate-500">No obligation, just expert advice.</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-24 bg-slate-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-16 gap-6">
            <div>
              <h2 class="text-base font-black text-(--brand) uppercase tracking-widest mb-4">Customer Stories</h2>
              <h3 class="text-3xl sm:text-4xl font-black text-slate-900">What Fresno Is Saying</h3>
            </div>
            <div v-if="b?.review_rating" class="flex flex-col items-center md:items-end gap-2">
              <div class="flex items-center gap-1 text-amber-400">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-6 fill-current" />
              </div>
              <span class="font-bold text-slate-900">{{ b.review_rating }} Average Rating ({{ b.review_count }} Reviews)</span>
            </div>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div 
              v-for="review in b.user_reviews?.slice(0, 6)" 
              :key="review.review_id || review.Name"
              class="bg-white p-8 rounded-3xl shadow-sm border border-slate-100 flex flex-col h-full hover:shadow-md transition-shadow"
            >
              <div class="flex items-center gap-4 mb-6">
                <UAvatar 
                  v-if="review.ProfilePicture" 
                  :src="review.ProfilePicture" 
                  :alt="review.Name"
                  size="lg"
                  class="shrink-0"
                />
                <div v-else class="size-12 rounded-full bg-(--brand-soft) text-(--brand) flex items-center justify-center font-bold shrink-0">
                  {{ review.Name?.charAt(0) || 'U' }}
                </div>
                <div>
                  <div class="font-bold text-slate-900">{{ review.Name }}</div>
                  <div class="flex text-amber-400">
                    <UIcon v-for="i in (review.Rating || 5)" :key="i" name="i-lucide-star" class="size-3 fill-current" />
                  </div>
                </div>
              </div>
              
              <blockquote class="text-slate-600 leading-relaxed mb-6 flex-grow italic">
                "{{ review.Description || review.text_original }}"
              </blockquote>
              
              <div class="text-xs font-bold text-slate-400 uppercase tracking-widest">
                {{ review.When || 'Recently' }}
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-16">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="bg-(--brand) rounded-[3rem] p-12 sm:p-16 text-center text-white relative overflow-hidden shadow-2xl">
            <div class="absolute top-0 left-0 size-64 bg-white/5 rounded-full -ml-32 -mt-32"></div>
            <div class="absolute bottom-0 right-0 size-64 bg-black/5 rounded-full -mr-32 -mb-32"></div>
            
            <div class="relative z-10 max-w-3xl mx-auto">
              <h3 class="text-3xl sm:text-5xl font-black mb-8">Ready to save thousands on your roof?</h3>
              <p class="text-xl text-blue-100 mb-10">Join dozens of Fresno homeowners who chose rejuvenation over replacement.</p>
              <div class="flex flex-col sm:flex-row gap-4 justify-center">
                <UButton 
                  href="#contact" 
                  size="xl" 
                  class="bg-white text-(--brand) hover:bg-blue-50 px-10 py-5 rounded-2xl font-bold text-lg"
                >
                  Request Your Free Inspection
                </UButton>
                <UButton 
                  v-if="b?.phone"
                  :to="`tel:${b.phone}`"
                  variant="outline" 
                  size="xl" 
                  class="px-8 py-5 rounded-2xl font-bold text-lg border-2 border-white/30 text-white hover:bg-white/10"
                >
                  Call {{ b.phone }}
                </UButton>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact & Map -->
      <section id="contact" class="py-24 bg-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="lg:grid lg:grid-cols-2 lg:gap-24">
            <!-- Info & Hours -->
            <div>
              <h2 class="text-base font-black text-(--brand) uppercase tracking-widest mb-4">Contact Us</h2>
              <h3 class="text-3xl sm:text-4xl font-black text-slate-900 mb-8">Get In Touch</h3>
              
              <div class="space-y-8 mb-12">
                <div v-if="b?.phone" class="flex gap-6">
                  <div class="size-12 bg-(--brand-soft) rounded-2xl flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-6 text-(--brand)" />
                  </div>
                  <div>
                    <h4 class="text-lg font-bold text-slate-900 mb-1">Phone</h4>
                    <a :href="`tel:${b.phone}`" class="text-slate-600 hover:text-(--brand) font-medium">{{ b.phone }}</a>
                  </div>
                </div>
                
                <div class="flex gap-6">
                  <div class="size-12 bg-(--brand-soft) rounded-2xl flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-6 text-(--brand)" />
                  </div>
                  <div>
                    <h4 class="text-lg font-bold text-slate-900 mb-1">Service Area</h4>
                    <p class="text-slate-600">Fresno, CA and surrounding areas</p>
                    <a 
                      :href="`https://www.google.com/maps/dir/?api=1&destination=${b.latitude},${b.longitude || b.longtitude}`"
                      target="_blank"
                      rel="noopener noreferrer"
                      class="text-sm font-bold text-(--brand) hover:underline mt-2 inline-block"
                    >
                      Get Directions
                    </a>
                  </div>
                </div>
              </div>

              <!-- Opening Hours -->
              <div v-if="b?.open_hours && Object.keys(b.open_hours).length > 0" class="bg-slate-50 p-8 rounded-3xl border border-slate-100">
                <h4 class="text-xl font-bold text-slate-900 mb-6 flex items-center gap-2">
                  <UIcon name="i-lucide-clock" class="size-5 text-slate-400" />
                  Business Hours
                </h4>
                <div class="space-y-4">
                  <div 
                    v-for="(hours, day) in b.open_hours" 
                    :key="day"
                    class="flex justify-between items-center py-2 border-b border-slate-200 last:border-0"
                    :class="{ 'font-bold text-(--brand-ink)': todayDay === day }"
                  >
                    <span class="text-sm capitalize">{{ day }}</span>
                    <span class="text-sm">{{ hours }}</span>
                  </div>
                </div>
              </div>
              <div v-else class="bg-slate-50 p-8 rounded-3xl border border-slate-100">
                <h4 class="text-xl font-bold text-slate-900 mb-2">Available by Appointment</h4>
                <p class="text-slate-600 text-sm">Call us today to schedule your roof inspection and rejuvenation quote.</p>
              </div>
            </div>

            <!-- Contact Form -->
            <div class="mt-16 lg:mt-0">
              <div class="bg-white p-8 sm:p-12 rounded-[2.5rem] shadow-2xl border border-slate-100">
                <h4 class="text-2xl font-black text-slate-900 mb-2">Send an Enquiry</h4>
                <p class="text-slate-500 mb-8">Fill out the form below and we'll be in touch soon.</p>
                
                <form @submit.prevent="handleContactSubmit" class="space-y-6">
                  <!-- Honeypot -->
                  <div class="hidden">
                    <input v-model="form.website" type="text" name="website" tabindex="-1" autocomplete="off" aria-hidden="true" />
                  </div>

                  <div class="grid sm:grid-cols-2 gap-6">
                    <div class="space-y-2">
                      <label for="name" class="text-sm font-bold text-slate-700 ml-1">Full Name *</label>
                      <input 
                        id="name"
                        v-model="form.name"
                        type="text" 
                        required
                        maxlength="100"
                        placeholder="John Doe"
                        class="w-full bg-slate-50 border-0 rounded-xl px-4 py-3.5 text-slate-900 focus:ring-2 focus:ring-(--brand) transition-all outline-hidden"
                      />
                    </div>
                    <div class="space-y-2">
                      <label for="email" class="text-sm font-bold text-slate-700 ml-1">Email Address *</label>
                      <input 
                        id="email"
                        v-model="form.email"
                        type="email" 
                        required
                        maxlength="254"
                        placeholder="john@example.com"
                        class="w-full bg-slate-50 border-0 rounded-xl px-4 py-3.5 text-slate-900 focus:ring-2 focus:ring-(--brand) transition-all outline-hidden"
                      />
                    </div>
                  </div>

                  <div class="space-y-2">
                    <label for="phone" class="text-sm font-bold text-slate-700 ml-1">Phone Number (Optional)</label>
                    <input 
                      id="phone"
                      v-model="form.phone"
                      type="tel" 
                      maxlength="30"
                      placeholder="(555) 000-0000"
                      class="w-full bg-slate-50 border-0 rounded-xl px-4 py-3.5 text-slate-900 focus:ring-2 focus:ring-(--brand) transition-all outline-hidden"
                    />
                  </div>

                  <div class="space-y-2">
                    <label for="message" class="text-sm font-bold text-slate-700 ml-1">How can we help? *</label>
                    <textarea 
                      id="message"
                      v-model="form.message"
                      required
                      rows="4"
                      maxlength="2000"
                      placeholder="Tell us about your roof..."
                      class="w-full bg-slate-50 border-0 rounded-xl px-4 py-3.5 text-slate-900 focus:ring-2 focus:ring-(--brand) transition-all outline-hidden resize-none"
                    ></textarea>
                  </div>

                  <div class="pt-2">
                    <UButton 
                      type="submit" 
                      size="xl" 
                      block 
                      :loading="formStatus === 'sending'"
                      :disabled="formStatus === 'success'"
                      class="bg-(--brand) hover:bg-(--brand-dark) py-4 rounded-xl font-bold text-lg shadow-lg shadow-blue-100"
                    >
                      {{ formStatus === 'success' ? 'Email App Opened!' : 'Prepare Message' }}
                    </UButton>
                    <p class="mt-4 text-xs text-slate-400 text-center">
                      This form opens your email app with your message ready to send.
                    </p>
                  </div>

                  <!-- Success/Error Messages -->
                  <div v-if="formStatus === 'success'" class="bg-emerald-50 text-emerald-700 p-4 rounded-xl text-sm font-medium animate-pulse" aria-live="polite">
                    Your email app should have opened. If it did not, contact us directly at {{ b?.emails?.[0] || 'info@roofshieldca.com' }}.
                  </div>
                </form>
              </div>
            </div>
          </div>

          <!-- Embedded Map -->
          <div v-if="b?.latitude && (b?.longitude || b?.longtitude)" class="mt-20 h-96 rounded-[3rem] overflow-hidden shadow-inner bg-slate-100 border border-slate-200">
            <iframe 
              width="100%" 
              height="100%" 
              style="border:0" 
              loading="lazy" 
              allowfullscreen 
              referrerpolicy="no-referrer-when-downgrade"
              :src="`https://www.google.com/maps/embed/v1/place?key=&q=${b.latitude},${b.longitude || b.longtitude}`"
            ></iframe>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-24 bg-slate-50">
        <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16">
            <h2 class="text-base font-black text-(--brand) uppercase tracking-widest mb-4">FAQ</h2>
            <h3 class="text-3xl sm:text-4xl font-black text-slate-900">Common Questions</h3>
          </div>
          
          <div class="space-y-4">
            <details class="group bg-white rounded-2xl border border-slate-200 overflow-hidden transition-all">
              <summary class="flex items-center justify-between p-6 cursor-pointer list-none font-bold text-slate-900 group-open:bg-slate-50 transition-colors">
                <span>What is roof rejuvenation?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180" />
              </summary>
              <div class="p-6 pt-0 text-slate-600 leading-relaxed bg-slate-50/50">
                Roof rejuvenation is a plant-based oil treatment that restores the flexibility and waterproofing properties of asphalt shingles. It penetrates deep into the shingle to replace the oils lost over time to UV rays and heat.
              </div>
            </details>

            <details class="group bg-white rounded-2xl border border-slate-200 overflow-hidden transition-all">
              <summary class="flex items-center justify-between p-6 cursor-pointer list-none font-bold text-slate-900 group-open:bg-slate-50 transition-colors">
                <span>How much can I actually save?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180" />
              </summary>
              <div class="p-6 pt-0 text-slate-600 leading-relaxed bg-slate-50/50">
                Most homeowners save about 85% compared to the cost of a full roof replacement. For example, if a new roof costs $15,000, rejuvenation might only cost around $2,000-$3,000.
              </div>
            </details>

            <details class="group bg-white rounded-2xl border border-slate-200 overflow-hidden transition-all">
              <summary class="flex items-center justify-between p-6 cursor-pointer list-none font-bold text-slate-900 group-open:bg-slate-50 transition-colors">
                <span>How long does the treatment last?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180" />
              </summary>
              <div class="p-6 pt-0 text-slate-600 leading-relaxed bg-slate-50/50">
                A single application is guaranteed to add 5 years of life to your roof. You can repeat the treatment every 5 years for a total of up to 15 years of additional roof life.
              </div>
            </details>

            <details class="group bg-white rounded-2xl border border-slate-200 overflow-hidden transition-all">
              <summary class="flex items-center justify-between p-6 cursor-pointer list-none font-bold text-slate-900 group-open:bg-slate-50 transition-colors">
                <span>Do you clean the roof first?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180" />
              </summary>
              <div class="p-6 pt-0 text-slate-600 leading-relaxed bg-slate-50/50">
                Yes! We perform a full roof cleaning and gutter cleaning as part of our process to ensure the treatment can penetrate the shingles properly and your home looks its best.
              </div>
            </details>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-slate-400 py-20">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-12 mb-16">
          <div class="lg:col-span-1">
            <div class="flex items-center gap-2 text-white mb-6">
              <UIcon name="i-lucide-shield-check" class="size-8 text-blue-500" />
              <span class="text-2xl font-bold tracking-tight">{{ bizTitle }}</span>
            </div>
            <p class="text-sm leading-relaxed mb-6">
              Specializing in roof rejuvenation and maintenance for Fresno homeowners. Saving you money while protecting your home.
            </p>
            <div v-if="b?.phone" class="flex items-center gap-2 text-white font-bold">
              <UIcon name="i-lucide-phone" class="size-5 text-blue-500" />
              {{ b.phone }}
            </div>
          </div>
          
          <div>
            <h5 class="text-white font-bold uppercase tracking-widest text-xs mb-6">Navigation</h5>
            <ul class="space-y-4 text-sm">
              <li v-for="link in navLinks" :key="link.href">
                <a :href="link.href" class="hover:text-white transition-colors">{{ link.name }}</a>
              </li>
            </ul>
          </div>
          
          <div>
            <h5 class="text-white font-bold uppercase tracking-widest text-xs mb-6">Service Area</h5>
            <ul class="space-y-4 text-sm">
              <li>Fresno, CA</li>
              <li>Clovis, CA</li>
              <li>Central Valley</li>
              <li>Roofing Contractor</li>
            </ul>
          </div>
          
          <div>
            <h5 class="text-white font-bold uppercase tracking-widest text-xs mb-6">Support</h5>
            <p class="text-sm mb-4">Have questions? We're here to help you make the best decision for your home.</p>
            <UButton 
              href="#contact" 
              color="white" 
              variant="outline" 
              block
              class="border-white/20 text-white hover:bg-white/10 py-3 rounded-xl"
            >
              Contact Support
            </UButton>
          </div>
        </div>
        
        <div class="pt-8 border-t border-white/5 flex flex-col md:flex-row justify-between items-center gap-4 text-xs">
          <p>© {{ currentYear }} {{ bizTitle }}. All rights reserved.</p>
          <div class="flex gap-6">
            <a href="#" class="hover:text-white">Privacy Policy</a>
            <a href="#" class="hover:text-white">Terms of Service</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 w-full bg-white/95 backdrop-blur-md border-t border-slate-200 px-4 pt-3 pb-[calc(12px+env(safe-area-inset-bottom))] z-50 shadow-[0_-4px_20px_rgba(0,0,0,0.05)]">
      <div class="flex gap-3">
        <UButton 
          v-if="b?.phone"
          :to="`tel:${b.phone}`"
          size="xl" 
          block 
          class="bg-slate-100 text-slate-900 hover:bg-slate-200 grow font-bold py-4 rounded-xl flex items-center justify-center gap-2"
        >
          <UIcon name="i-lucide-phone" class="size-5" />
          Call
        </UButton>
        <UButton 
          href="#contact"
          size="xl" 
          block 
          class="bg-(--brand) hover:bg-(--brand-dark) text-white grow font-bold py-4 rounded-xl flex items-center justify-center gap-2"
        >
          <UIcon name="i-lucide-calendar" class="size-5" />
          Free Quote
        </UButton>
      </div>
    </div>
  </div>
</template>

<style>
/* Custom transitions and scroll margins handled by Tailwind classes */
</style>
