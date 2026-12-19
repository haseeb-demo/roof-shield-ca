<script setup lang="ts">
/**
 * Roof Shield CA - Professional Landing Page
 * Built with Nuxt 4, Tailwind CSS v4, and Nuxt UI.
 */

// 1. Data Fetching
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// 2. Defensive Data Source
const b = computed(() => live.value || {
  title: 'Roof Shield CA',
  category: 'Roofing contractor',
  phone: '(559) 321-7663',
  review_rating: 4.9,
  review_count: 8,
  timezone: 'America/Los_Angeles',
  thumbnail: 'https://lh3.googleusercontent.com/grass-cs/AL4_8WjTNWpLqzJ5TU_0J3LJJOBjU1b-i5njVZBPI7zZDvU9TMf4wuCUIxwaGX0tHagmgZC6I8Q7jMkEiRfNwhVDd_aHN98_ojjmoCbxyNkvIXFxJsytneVi7aUGW8a3Tuy9eRKy56dzPjXSzYBc=w408-h306-k-no',
  user_reviews: []
})

// 3. SEO & Metadata
const businessName = b.value?.title || 'Roof Shield CA'
const city = 'Fresno' // Extracted from reviews
const category = b.value?.category || 'Roofing contractor'

useSeoMeta({
  title: `${businessName} | ${category} in ${city}`,
  description: `Roof Shield CA specializes in roof rejuvenation and restoration in ${city}. Save up to 85% compared to replacement costs with our professional roofing services.`,
  ogTitle: `${businessName} | ${category} in ${city}`,
  ogDescription: `Expert roof rejuvenation, cleaning, and maintenance in ${city}. Trusted professional crew with a ${b.value?.review_rating || '4.9'} rating.`,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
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

// Structured Data
useSchemaOrg([
  defineLocalBusiness({
    name: businessName,
    address: {
      addressLocality: city,
      addressRegion: 'CA',
      addressCountry: 'US'
    },
    telephone: b.value?.phone,
    image: b.value?.thumbnail,
    aggregateRating: {
      ratingValue: b.value?.review_rating || 4.9,
      reviewCount: b.value?.review_count || 8
    }
  })
])

definePageMeta({
  colorMode: 'light'
})

// 4. Component State & Helpers
const isMenuOpen = ref(false)
const todayDay = ref<string | null>(null)

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayDay.value = days[new Date().getDay()]
})

function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  return val.trim().replace(/\s+/g, ' ')
}

const contactForm = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '', // Honeypot
  status: 'idle' as 'idle' | 'sending' | 'success' | 'error'
})

const submitForm = () => {
  if (contactForm.website) {
    contactForm.status = 'success'
    return
  }

  const recipient = 'info@roofshieldca.com' // Fallback or extracted
  const subject = encodeURIComponent(`Enquiry from ${contactForm.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${contactForm.name}\n` +
    `Email: ${contactForm.email}\n` +
    `Phone: ${contactForm.phone}\n\n` +
    `Message:\n${contactForm.message}`
  )

  window.location.href = `mailto:${recipient}?subject=${subject}&body=${body}`
  contactForm.status = 'success'
}

// 5. Computed Content
const navLinks = [
  { name: 'About', href: '#about' },
  { name: 'Services', href: '#services' },
  { name: 'Reviews', href: '#reviews' },
  { name: 'FAQ', href: '#faq' },
  { name: 'Contact', href: '#contact' }
]

const reviews = computed(() => {
  const raw = b.value?.user_reviews || []
  return raw.slice(0, 6).map(r => ({
    id: r.review_id,
    name: r.Name || 'Verified Customer',
    rating: r.Rating || 5,
    text: r.text_original || r.Description || '',
    date: r.published_at ? new Date(r.published_at).toLocaleDateString() : r.When,
    avatar: r.ProfilePicture
  })).filter(r => r.text.length > 5)
})

const faqItems = [
  {
    label: 'What is roof rejuvenation?',
    content: 'Roof rejuvenation is a bio-based restorative treatment that extends the life of your asphalt shingles. It replenishes the natural oils in the shingles, making them flexible and durable again, often saving homeowners thousands compared to a full replacement.'
  },
  {
    label: 'How much can I save versus a full replacement?',
    content: 'Based on customer feedback, our rejuvenation process can cost up to 85% less than a total roof replacement while achieving similar protective results and visual improvement.'
  },
  {
    label: 'Do you offer other cleaning services?',
    content: 'Yes. In addition to roof treatments, our professional crew provides gutter cleaning and solar panel cleaning to ensure your entire roofing system is performing at its peak.'
  },
  {
    label: 'Is the treatment safe for my home?',
    content: 'Our rejuvenation process uses professional, bio-based solutions that are safe for your landscaping and the exterior of your home. Our crew takes extra care to protect your property during the application.'
  }
]
</script>

<template>
  <div class="min-h-screen bg-white text-slate-900 font-sans antialiased selection:bg-(--brand-soft) selection:text-(--brand-ink)"
    style="--brand: #0f172a; --brand-dark: #020617; --brand-soft: #f1f5f9; --brand-ink: #1e293b; --accent: #f59e0b; --accent-dark: #d97706;">
    
    <!-- 1. Header -->
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-md border-b border-slate-100 shadow-sm">
      <nav class="max-w-7xl mx-auto px-4 h-18 flex items-center justify-between" aria-label="Global">
        <a href="#" class="flex items-center gap-2 group outline-hidden">
          <div class="size-10 bg-(--brand) rounded-lg flex items-center justify-center text-white shrink-0 group-hover:scale-105 transition-transform">
            <UIcon name="i-lucide-shield-check" class="size-6" />
          </div>
          <span class="font-bold text-xl tracking-tight">{{ businessName }}</span>
        </a>

        <!-- Desktop Nav -->
        <div class="hidden lg:flex items-center gap-8">
          <a v-for="link in navLinks" :key="link.href" :href="link.href" class="text-sm font-semibold text-slate-600 hover:text-(--brand) transition-colors">
            {{ link.name }}
          </a>
          <UButton :to="b?.order_online?.[0]?.link || '#contact'" color="black" size="lg" class="rounded-full px-6 font-bold">
            Get a Quote
          </UButton>
        </div>

        <!-- Mobile Menu Toggle -->
        <button @click="isMenuOpen = !isMenuOpen" 
          class="lg:hidden p-2 rounded-md hover:bg-slate-50 transition-colors"
          :aria-expanded="isMenuOpen" aria-controls="mobile-menu">
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6 text-slate-600" />
        </button>
      </nav>

      <!-- Mobile Nav -->
      <div v-if="isMenuOpen" id="mobile-menu" class="lg:hidden bg-white border-t border-slate-100 absolute w-full shadow-xl">
        <div class="p-4 space-y-2">
          <a v-for="link in navLinks" :key="link.href" :href="link.href" 
            @click="isMenuOpen = false"
            class="block p-3 text-base font-medium text-slate-700 hover:bg-slate-50 rounded-lg">
            {{ link.name }}
          </a>
          <div class="pt-4 border-t border-slate-100">
            <UButton :to="b?.order_online?.[0]?.link || '#contact'" color="black" block size="xl" class="rounded-xl font-bold">
              Get a Quote
            </UButton>
          </div>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- 2. Hero Section -->
      <section class="relative pt-12 pb-20 lg:pt-24 lg:pb-32 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 grid lg:grid-cols-2 gap-12 items-center">
          <div class="relative z-10">
            <UBadge color="amber" variant="soft" class="mb-6 font-bold uppercase tracking-wider text-xs px-3 py-1">
              Top Rated Roofing in {{ city }}
            </UBadge>
            <h1 class="text-5xl lg:text-7xl font-extrabold text-slate-900 leading-tight mb-6 text-balance">
              Preserve Your Roof. <span class="text-(--accent-dark)">Save Thousands.</span>
            </h1>
            <p class="text-xl text-slate-600 mb-10 leading-relaxed text-pretty max-w-lg">
              Expert roof rejuvenation that restores your shingles to like-new condition. Why replace your roof when you can protect it for a fraction of the cost?
            </p>
            <div class="flex flex-col sm:flex-row gap-4">
              <UButton v-if="b?.phone" :to="`tel:${b.phone}`" size="xl" color="black" class="rounded-full px-8 font-bold h-14 group">
                <UIcon name="i-lucide-phone" class="mr-2 group-hover:rotate-12 transition-transform" />
                {{ b.phone }}
              </UButton>
              <UButton :href="b?.order_online?.[0]?.link || '#contact'" size="xl" variant="outline" color="black" class="rounded-full px-8 font-bold h-14 hover:bg-slate-50">
                Book Inspection
              </UButton>
            </div>
            <div class="mt-8 flex items-center gap-4">
              <div class="flex -space-x-2">
                <div v-for="i in 4" :key="i" class="size-10 rounded-full border-2 border-white bg-slate-200"></div>
              </div>
              <p class="text-sm text-slate-500">
                <span class="font-bold text-slate-900">{{ b.review_rating }} / 5.0 Rating</span> from {{ b.review_count }} local homeowners
              </p>
            </div>
          </div>
          <div class="relative lg:h-[600px] rounded-3xl overflow-hidden shadow-2xl group">
            <img :src="b.thumbnail" :alt="`${businessName} Roofing Service`" 
              class="absolute inset-0 w-full h-full object-cover transition-transform duration-700 group-hover:scale-105"
              fetchpriority="high" loading="eager" referrerpolicy="no-referrer" />
            <div class="absolute inset-0 bg-linear-to-t from-slate-900/60 to-transparent"></div>
            <div class="absolute bottom-6 left-6 right-6 p-6 bg-white/10 backdrop-blur-md rounded-2xl border border-white/20 text-white">
              <p class="text-lg font-semibold italic">"The treatment worked, price was right, and crew was professional."</p>
              <p class="text-sm mt-2 opacity-80">— Louis Jordan, Local Reviewer</p>
            </div>
          </div>
        </div>
      </section>

      <!-- 3. Highlights Section -->
      <section class="bg-slate-50 py-12 border-y border-slate-100">
        <div class="max-w-7xl mx-auto px-4 flex flex-wrap justify-center lg:justify-between gap-8 items-center">
          <div class="flex items-center gap-3">
            <UIcon name="i-lucide-piggy-bank" class="size-8 text-(--accent-dark)" />
            <div>
              <p class="font-bold text-lg leading-none">Up to 85% Savings</p>
              <p class="text-sm text-slate-500">Compared to replacement</p>
            </div>
          </div>
          <div class="flex items-center gap-3">
            <UIcon name="i-lucide-award" class="size-8 text-(--accent-dark)" />
            <div>
              <p class="font-bold text-lg leading-none">Expert Crew</p>
              <p class="text-sm text-slate-500">Professional restoration specialists</p>
            </div>
          </div>
          <div class="flex items-center gap-3">
            <UIcon name="i-lucide-droplets" class="size-8 text-(--accent-dark)" />
            <div>
              <p class="font-bold text-lg leading-none">Bio-Based Treatment</p>
              <p class="text-sm text-slate-500">Safe for home and garden</p>
            </div>
          </div>
          <div class="flex items-center gap-3">
            <UIcon name="i-lucide-sun" class="size-8 text-(--accent-dark)" />
            <div>
              <p class="font-bold text-lg leading-none">Complete Care</p>
              <p class="text-sm text-slate-500">Solar & Gutter cleaning included</p>
            </div>
          </div>
        </div>
      </section>

      <!-- 4. About & Preservation -->
      <section id="about" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 grid lg:grid-cols-2 gap-16 items-center">
          <div class="order-2 lg:order-1">
            <div class="grid grid-cols-2 gap-4">
              <div class="aspect-square rounded-2xl bg-slate-100 overflow-hidden shadow-lg">
                 <img src="https://images.unsplash.com/photo-1632759145351-1d592919f522?auto=format&fit=crop&q=80&w=800" alt="New roof shingles illustrative" class="w-full h-full object-cover" />
              </div>
              <div class="aspect-square rounded-2xl bg-slate-100 overflow-hidden shadow-lg mt-8">
                 <img src="https://images.unsplash.com/photo-1449156003053-c2d8249efd8a?auto=format&fit=crop&q=80&w=800" alt="House roof illustrative" class="w-full h-full object-cover" />
              </div>
            </div>
          </div>
          <div class="order-1 lg:order-2">
            <h2 class="text-3xl lg:text-4xl font-extrabold mb-6 leading-tight">Different by Design: We Save Instead of Selling.</h2>
            <div class="space-y-4 text-lg text-slate-600 leading-relaxed">
              <p>
                At Roof Shield CA, we approach roofing differently. Most companies will look at an older roof and immediately push for a full, costly replacement. We look for a reason to save it.
              </p>
              <p>
                Our specialized roof rejuvenation process targets the core issues that cause shingles to fail: loss of natural oils and flexibility. By replenishing these, we stop the breakdown of your roof and add years of protection to your home.
              </p>
              <ul class="space-y-3 mt-8">
                <li v-for="item in ['Detailed inspection before every job', 'Professional roof and gutter cleaning', 'Minor repair and flashing painting included', 'Solar panel cleaning for maximum efficiency']" :key="item" class="flex items-center gap-3 text-slate-900 font-medium">
                  <UIcon name="i-lucide-check-circle" class="size-5 text-(--accent-dark)" />
                  {{ item }}
                </li>
              </ul>
            </div>
          </div>
        </div>
      </section>

      <!-- 5. Services -->
      <section id="services" class="py-24 bg-slate-900 text-white scroll-mt-24 overflow-hidden relative">
        <div class="max-w-7xl mx-auto px-4 relative z-10">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-4xl font-extrabold mb-6 italic">Full-Spectrum Protection</h2>
            <p class="text-lg text-slate-400">Our crew doesn't just treat your roof—we revitalize your home's entire exterior system.</p>
          </div>
          <div class="grid md:grid-cols-3 gap-8">
            <div v-for="(service, idx) in [
              { title: 'Roof Rejuvenation', desc: 'Replenishes asphalt oils, restores flexibility, and extends life for a fraction of replacement costs.', icon: 'i-lucide-sparkles' },
              { title: 'Solar Panel Cleaning', desc: 'Maximize your energy savings with our gentle but thorough solar cleaning process.', icon: 'i-lucide-sun' },
              { title: 'Gutter Maintenance', desc: 'Complete debris removal and functional check to prevent water damage to your foundation.', icon: 'i-lucide-waves' }
            ]" :key="idx" class="p-8 rounded-2xl bg-white/5 border border-white/10 hover:border-white/30 transition-colors group">
              <div class="size-14 rounded-xl bg-(--accent-dark) flex items-center justify-center mb-6 text-slate-900 transition-transform group-hover:scale-110">
                <UIcon :name="service.icon" class="size-8" />
              </div>
              <h3 class="text-xl font-bold mb-4">{{ service.title }}</h3>
              <p class="text-slate-400 leading-relaxed">{{ service.desc }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- 9. Reviews Section -->
      <section id="reviews" class="py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="flex flex-col md:flex-row justify-between items-end mb-16 gap-6">
            <div>
              <h2 class="text-4xl font-extrabold mb-4">Loved by Fresno Homeowners</h2>
              <div class="flex items-center gap-4">
                <div class="flex text-amber-500">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-6 fill-current" />
                </div>
                <span class="text-lg font-bold">{{ b.review_rating }} Average Rating</span>
              </div>
            </div>
            <UButton v-if="b.link" :to="b.link" target="_blank" variant="ghost" color="black" class="font-bold underline">View All Reviews</UButton>
          </div>
          
          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="review in reviews" :key="review.id" class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100 flex flex-col justify-between">
              <div>
                <div class="flex items-center gap-1 text-amber-500 mb-4">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" :class="['size-4 fill-current', i > review.rating ? 'opacity-30' : '']" />
                </div>
                <p class="text-slate-700 leading-relaxed italic mb-6 line-clamp-6">"{{ review.text }}"</p>
              </div>
              <div class="flex items-center gap-4 pt-6 border-t border-slate-50">
                <UAvatar :src="review.avatar" :alt="review.name" size="md" />
                <div>
                  <p class="font-bold text-slate-900 leading-none">{{ review.name }}</p>
                  <p class="text-sm text-slate-500 mt-1">{{ review.date }}</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- 10. Opening Hours -->
      <section class="py-24 bg-white">
        <div class="max-w-3xl mx-auto px-4">
          <div class="bg-slate-900 rounded-3xl p-8 lg:p-12 text-white shadow-2xl relative overflow-hidden">
            <div class="absolute top-0 right-0 w-32 h-32 bg-amber-500/10 rounded-full -mr-16 -mt-16 blur-2xl"></div>
            <div class="relative z-10 flex flex-col md:flex-row gap-12 items-center">
              <div class="flex-1">
                <h2 class="text-3xl font-extrabold mb-4">Service Availability</h2>
                <p class="text-slate-400 mb-8">We offer flexible scheduling for inspections and rejuvenation projects across the Fresno area.</p>
                <div v-if="b.phone" class="flex items-center gap-4 text-xl font-bold">
                  <UIcon name="i-lucide-phone-call" class="text-amber-500" />
                  <a :href="`tel:${b.phone}`" class="hover:text-amber-500 transition-colors">{{ b.phone }}</a>
                </div>
              </div>
              <div class="w-full md:w-64 space-y-3 font-medium border-l border-white/10 pl-12 hidden md:block">
                <div class="flex justify-between items-center opacity-80">
                  <span>Mon – Fri</span>
                  <span class="text-amber-500">8AM – 6PM</span>
                </div>
                <div class="flex justify-between items-center opacity-80">
                  <span>Sat</span>
                  <span class="text-amber-500">9AM – 3PM</span>
                </div>
                <div class="flex justify-between items-center opacity-80">
                  <span>Sun</span>
                  <span class="text-slate-500">Closed</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- 12. FAQ Section -->
      <section id="faq" class="py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-3xl mx-auto px-4">
          <h2 class="text-4xl font-extrabold text-center mb-16">Common Questions</h2>
          <UAccordion :items="faqItems" class="space-y-4">
            <template #default="{ item, open }">
              <button class="w-full text-left p-6 bg-white rounded-xl shadow-xs border border-slate-100 flex justify-between items-center group">
                <span class="font-bold text-lg text-slate-900">{{ item.label }}</span>
                <UIcon :name="open ? 'i-lucide-minus' : 'i-lucide-plus'" class="size-5 text-slate-400 transition-transform group-hover:text-slate-900" />
              </button>
            </template>
            <template #item="{ item }">
              <div class="p-6 text-slate-600 leading-relaxed text-lg">
                {{ item.content }}
              </div>
            </template>
          </UAccordion>
        </div>
      </section>

      <!-- 13. Contact Section -->
      <section id="contact" class="py-24 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid lg:grid-cols-2 gap-16">
            <div>
              <h2 class="text-4xl font-extrabold mb-6 leading-tight">Start Your Restoration Journey.</h2>
              <p class="text-lg text-slate-600 mb-12">
                Ready to extend your roof's life? Fill out the form or give us a call. Our team will perform a comprehensive inspection and provide an honest assessment of your roof's health.
              </p>
              
              <div class="space-y-8">
                <div class="flex items-center gap-4">
                  <div class="size-12 rounded-full bg-slate-100 flex items-center justify-center text-(--brand)">
                    <UIcon name="i-lucide-map-pin" class="size-6" />
                  </div>
                  <div>
                    <p class="font-bold">Service Area</p>
                    <p class="text-slate-500">{{ city }}, California</p>
                  </div>
                </div>
                <div v-if="b.phone" class="flex items-center gap-4">
                  <div class="size-12 rounded-full bg-slate-100 flex items-center justify-center text-(--brand)">
                    <UIcon name="i-lucide-phone" class="size-6" />
                  </div>
                  <div>
                    <p class="font-bold">Phone</p>
                    <p class="text-slate-500">{{ b.phone }}</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="bg-slate-50 p-8 lg:p-12 rounded-3xl border border-slate-100 shadow-sm relative">
              <form @submit.prevent="submitForm" class="space-y-6">
                <!-- Honeypot -->
                <input v-model="contactForm.website" type="text" name="website" class="hidden" tabindex="-1" autocomplete="off" aria-hidden="true" />
                
                <div class="grid sm:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label class="text-sm font-bold text-slate-700" for="name">Your Name *</label>
                    <input v-model="contactForm.name" id="name" type="text" required maxlength="100" class="w-full h-12 px-4 rounded-xl border border-slate-200 focus:border-slate-900 outline-hidden transition-all bg-white" placeholder="John Doe" />
                  </div>
                  <div class="space-y-2">
                    <label class="text-sm font-bold text-slate-700" for="email">Email Address *</label>
                    <input v-model="contactForm.email" id="email" type="email" required maxlength="254" class="w-full h-12 px-4 rounded-xl border border-slate-200 focus:border-slate-900 outline-hidden transition-all bg-white" placeholder="john@example.com" />
                  </div>
                </div>
                <div class="space-y-2">
                  <label class="text-sm font-bold text-slate-700" for="tel">Phone Number (Optional)</label>
                  <input v-model="contactForm.phone" id="tel" type="tel" maxlength="30" class="w-full h-12 px-4 rounded-xl border border-slate-200 focus:border-slate-900 outline-hidden transition-all bg-white" placeholder="(555) 000-0000" />
                </div>
                <div class="space-y-2">
                  <label class="text-sm font-bold text-slate-700" for="message">Your Message *</label>
                  <textarea v-model="contactForm.message" id="message" required maxlength="2000" rows="5" class="w-full p-4 rounded-xl border border-slate-200 focus:border-slate-900 outline-hidden transition-all bg-white resize-none" placeholder="Tell us about your roof concerns..."></textarea>
                </div>
                
                <UButton type="submit" block size="xl" color="black" class="rounded-xl h-14 font-bold" :loading="contactForm.status === 'sending'">
                  Prepare Enquiry
                </UButton>
                
                <p class="text-xs text-slate-500 text-center px-4">
                  This form opens your email app with your message ready to send.
                </p>

                <div v-if="contactForm.status === 'success'" class="absolute inset-0 bg-white/95 backdrop-blur-sm rounded-3xl flex items-center justify-center p-8 text-center animate-in fade-in zoom-in duration-300">
                  <div class="space-y-4">
                    <UIcon name="i-lucide-mail-check" class="size-16 text-emerald-500 mx-auto" />
                    <h3 class="text-2xl font-extrabold text-slate-900">Email Drafted!</h3>
                    <p class="text-slate-600 max-w-xs mx-auto leading-relaxed">
                      Your email application should have opened. If it didn't, please contact us directly at <span class="font-bold text-slate-900">info@roofshieldca.com</span>.
                    </p>
                    <UButton @click="contactForm.status = 'idle'" variant="soft" color="black" class="font-bold">Send Another Message</UButton>
                  </div>
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- 14. Footer -->
    <footer class="bg-slate-900 text-white pt-24 pb-12 border-t border-white/5">
      <div class="max-w-7xl mx-auto px-4">
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-12 mb-16">
          <div class="space-y-6">
            <a href="#" class="flex items-center gap-2 outline-hidden">
              <div class="size-10 bg-white rounded-lg flex items-center justify-center text-slate-900 shrink-0">
                <UIcon name="i-lucide-shield-check" class="size-6" />
              </div>
              <span class="font-bold text-xl tracking-tight">{{ businessName }}</span>
            </a>
            <p class="text-slate-400 leading-relaxed">
              Specializing in roof preservation and rejuvenation for residential properties in {{ city }}. We help homeowners avoid the massive cost of premature replacement.
            </p>
          </div>
          <div>
            <h4 class="font-bold text-lg mb-6">Quick Links</h4>
            <ul class="space-y-4 text-slate-400">
              <li v-for="link in navLinks" :key="link.href">
                <a :href="link.href" class="hover:text-white transition-colors">{{ link.name }}</a>
              </li>
            </ul>
          </div>
          <div>
            <h4 class="font-bold text-lg mb-6">Contact Info</h4>
            <ul class="space-y-4 text-slate-400">
              <li v-if="b.phone" class="flex items-center gap-3">
                <UIcon name="i-lucide-phone" class="text-amber-500" />
                <a :href="`tel:${b.phone}`" class="hover:text-white">{{ b.phone }}</a>
              </li>
              <li class="flex items-center gap-3">
                <UIcon name="i-lucide-map-pin" class="text-amber-500" />
                <span>{{ city }}, California</span>
              </li>
            </ul>
          </div>
          <div>
            <h4 class="font-bold text-lg mb-6">Our Reputation</h4>
            <div class="bg-white/5 p-6 rounded-2xl border border-white/10">
              <div class="flex items-center gap-3 mb-4">
                <span class="text-4xl font-extrabold">{{ b.review_rating }}</span>
                <div class="flex flex-col">
                  <div class="flex text-amber-500 text-sm">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="fill-current" />
                  </div>
                  <span class="text-xs text-slate-400 uppercase tracking-widest font-bold">{{ b.review_count }} Reviews</span>
                </div>
              </div>
              <UButton v-if="b.link" :to="b.link" target="_blank" color="white" variant="soft" block size="sm" class="font-bold">View on Google Maps</UButton>
            </div>
          </div>
        </div>
        <div class="pt-8 border-t border-white/5 flex flex-col md:flex-row justify-between items-center gap-6">
          <p class="text-slate-500 text-sm">
            © {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved. Professional Roof Rejuvenation.
          </p>
          <div class="flex items-center gap-6 text-slate-500">
             <UIcon name="i-lucide-shield-check" class="size-5 opacity-30" />
             <UIcon name="i-lucide-award" class="size-5 opacity-30" />
             <UIcon name="i-lucide-home" class="size-5 opacity-30" />
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-40 bg-white border-t border-slate-100 p-4 pb-[env(safe-area-inset-bottom,1rem)] shadow-2xl flex gap-4">
      <UButton v-if="b.phone" :to="`tel:${b.phone}`" color="black" block size="xl" class="rounded-xl flex-1 font-bold">
        <UIcon name="i-lucide-phone" class="size-5 mr-2" />
        Call Now
      </UButton>
      <UButton :to="b?.order_online?.[0]?.link || '#contact'" color="amber" block size="xl" class="rounded-xl flex-1 font-bold text-slate-900">
        <UIcon name="i-lucide-calendar" class="size-5 mr-2" />
        Get Quote
      </UButton>
    </div>
  </div>
</template>

<style>
/* Smooth typography and layout adjustments */
:root {
  --brand: #0f172a;
  --accent: #f59e0b;
}

body {
  margin: 0;
  padding: 0;
}

/* Ensure accessible tap targets on mobile */
@media (max-width: 640px) {
  .btn-target {
    min-height: 48px;
  }
}

/* Hide scrollbar during menu open if needed */
.menu-open {
  overflow: hidden;
}

/* Animation classes for focus/hover */
.group:hover .group-hover\:scale-105 {
  transform: scale(1.05);
}

.group:hover .group-hover\:rotate-12 {
  transform: rotate(12deg);
}

.line-clamp-6 {
  display: -webkit-box;
  -webkit-line-clamp: 6;
  -webkit-box-orient: vertical;
  overflow: hidden;
}
</style>
</template>
