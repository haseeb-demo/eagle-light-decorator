<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({ colorMode: 'light' })

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

const business = {
  title: 'Eagle Light Decorator',
  category: 'Event planner',
  categories: ['Event planner'],
  address: 'Affandi Colony Sadiqabad, Rawalpindi, 43600, Pakistan',
  complete_address: {
    borough: 'Affandi Colony Sadiqabad',
    street: '',
    city: 'Rawalpindi',
    postal_code: '43600',
    state: '',
    country: 'PK'
  },
  latitude: 33.6315332,
  longitude: 73.08067799999999,
  phone: '+92 344 8515666',
  review_count: 17,
  review_rating: 4.8,
  reviews_per_rating: { '1': 0, '2': 0, '3': 0, '4': 4, '5': 13 },
  thumbnail: 'https://lh3.googleusercontent.com/grass-cs/AABkmLcZvKCeE9QN2bVWUVovZi9Wh4WPWM1zh0qG4IYt551ONSX8JpDUBfGYShTdXXPgpFgkwDGGTUujOjWLvBqLinMiNPu60JexRzbE3udxZbuDnHThPzHAIDX-L_d5gzhTxhzFtXyX=w493-h240-k-no',
  timezone: 'Asia/Karachi',
  link: 'https://www.google.com/maps/place/Eagle+Light+Decorator/data=!4m7!3m6!1s0x38df950b267b7609:0xad8eb20f64ae439b!8m2!3d33.6315332!4d73.080678!16s%2Fg%2F11h03dkdc6!19sChIJCXZ7JguV3zgRm0OuZA-yjq0?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMS4wIJJjKgBIAVAD&rclk=1',
  open_hours: {
    Monday: ['Open 24 hours'],
    Tuesday: ['Open 24 hours'],
    Wednesday: ['Open 24 hours'],
    Thursday: ['Open 24 hours'],
    Friday: ['Open 24 hours'],
    Saturday: ['Open 24 hours'],
    Sunday: ['Open 24 hours']
  },
  user_reviews: [
    {
      Name: 'Muhammad ali',
      ProfilePicture: 'https://lh3.googleusercontent.com/a-/ALV-UjUBUHZ8hDT4MuRihOFx4elVmZA7jfoJvc2uvONwsfWA0y9WPdPI=s120-c-rp-mo-br100',
      Rating: 5,
      Description: 'Mashallah eagle light my sister qawali function lights very grateful work ❤',
      Images: [
        'https://lh3.googleusercontent.com/grass-cs/AABkmLduo0V5qJxxAfXc76_q66DAb39nHW8bNuz8gESYoqfeo0own_7F_svNyeJ-7C3eIwiMA8Hjgy2d-1CVmebkHjdFaV-9ZSSpE7lkmkAn_8f5m7783JvHbdk4WNghlwXEUD3Of39HNS8KpaQ=k-no'
      ],
      published_at: '2025-11-04T15:31:18.302389Z'
    },
    {
      Name: 'Jawad Ahmad',
      ProfilePicture: 'https://lh3.googleusercontent.com/a-/ALV-UjXZMsCtDwTo5rKmcEu7Hmd_1SmyrYGIxjRhBlb_AKHvaO8l12w=s120-c-rp-mo-ba12-br100',
      Rating: 4,
      Description: 'Their charges are low as compared to big lighting decoraters but the quality of work is competitive.',
      Images: null,
      published_at: '2019-08-11T08:14:19.615223Z'
    },
    {
      Name: 'Ahmad Bilal Alvi',
      ProfilePicture: 'https://lh3.googleusercontent.com/a-/ALV-UjUJa4ICMGcDTP2ztjeugICWF14_Arp0XHrR8xZwAMPcuezCrIKp=s120-c-rp-mo-ba12-br100',
      Rating: 4,
      Description: 'Good light for marriage ceremony',
      Images: null,
      published_at: '2019-04-01T15:58:58.247474Z'
    },
    {
      Name: 'Umer Awan',
      ProfilePicture: 'https://lh3.googleusercontent.com/a/ACg8ocJHJCknyAq89s0RZtffj2P7LZkvJbcCq8syvlPM8hV-hT30Vw=s120-c-rp-mo-ba12-br100',
      Rating: 5,
      Description: 'Nice event lighting',
      Images: null,
      published_at: '2022-07-03T21:40:33.75693Z'
    },
    {
      Name: "Event's by Nafees",
      ProfilePicture: 'https://lh3.googleusercontent.com/a-/ALV-UjWA_fL45nnXwglLsFL3S8jBzJcUehg0zySCEE-2_TgQnCE1qK9HHg=s120-c-rp-mo-ba12-br100',
      Rating: 5,
      Description: 'Excellent service.',
      Images: null,
      published_at: '2021-12-08T07:18:31.141369Z'
    }
  ]
}

useSeoMeta({
  title: 'Eagle Light Decorator | Event planner in Rawalpindi',
  description: 'Professional event lighting and celebration decorator in Affandi Colony Sadiqabad, Rawalpindi. Rated 4.8 out of 5 stars based on Google reviews.',
  ogTitle: 'Eagle Light Decorator | Event planner in Rawalpindi',
  ogDescription: 'Professional event lighting and celebration decorator in Rawalpindi. Trusted for weddings, qawali functions, and special ceremonies.',
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: 'Eagle Light Decorator | Event planner in Rawalpindi',
  twitterDescription: 'Professional event lighting and celebration decorator in Rawalpindi.'
})

useSchemaOrg([
  defineLocalBusiness({
    name: business.title,
    image: business.thumbnail,
    telephone: business.phone,
    address: {
      streetAddress: business.complete_address.borough,
      addressLocality: business.complete_address.city,
      postalCode: business.complete_address.postal_code,
      addressCountry: business.complete_address.country
    },
    geo: {
      latitude: business.latitude,
      longitude: business.longitude
    },
    aggregateRating: {
      ratingValue: business.review_rating,
      reviewCount: business.review_count
    }
  })
])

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

const brandStyles = {
  '--brand': '#d97706',
  '--brand-dark': '#b45309',
  '--brand-soft': '#fef3c7',
  '--brand-ink': '#92400e'
}

const mobileMenuOpen = ref(false)
const todayWeekday = ref<string | null>(null)

onMounted(() => {
  try {
    todayWeekday.value = new Intl.DateTimeFormat('en-US', {
      weekday: 'long',
      timeZone: business.timezone
    }).format(new Date())
  } catch {
    todayWeekday.value = null
  }
})

const cleanAddress = computed(() => {
  const parts = [
    business.complete_address.borough,
    business.complete_address.city,
    business.complete_address.postal_code,
    business.complete_address.country
  ].filter(Boolean)
  return parts.length ? parts.join(', ') : business.address
})

const telHref = computed(() => {
  const digits = business.phone.replace(/[^\d+]/g, '')
  return `tel:${digits}`
})

const directionsUrl = computed(() => {
  return `https://www.google.com/maps/dir/?api=1&destination=${business.latitude},${business.longitude}`
})

const mapEmbedSrc = computed(() => {
  return `https://www.google.com/maps?q=${business.latitude},${business.longitude}&output=embed`
})

const galleryImages = computed(() => {
  const imgs: { url: string; alt: string }[] = []
  if (business.thumbnail) {
    imgs.push({ url: business.thumbnail, alt: 'Eagle Light Decorator event lighting and setup' })
  }
  for (const r of business.user_reviews) {
    if (r.Images) {
      for (const img of r.Images) {
        imgs.push({ url: img, alt: `Photo shared by ${r.Name} in a Google review` })
      }
    }
  }
  return imgs
})

const reviewHighlights = [
  {
    quote: 'Mashallah eagle light my sister qawali function lights very grateful work',
    author: 'Muhammad ali'
  },
  {
    quote: 'Their charges are low as compared to big lighting decoraters but the quality of work is competitive.',
    author: 'Jawad Ahmad'
  },
  {
    quote: 'Good light for marriage ceremony',
    author: 'Ahmad Bilal Alvi'
  }
]
</script>

<template>
  <div class="min-h-dvh bg-white text-zinc-900 font-sans selection:bg-(--brand-soft) selection:text-(--brand-ink)" :style="brandStyles">
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-zinc-900">
      Skip to main content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-zinc-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="text-xl font-bold tracking-tight text-zinc-900 flex items-center gap-2">
          <span class="w-8 h-8 rounded-full bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center font-serif text-sm">EL</span>
          <span>{{ business.title }}</span>
        </a>

        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-zinc-600">
          <a href="#about" class="hover:text-zinc-900 transition-colors">About</a>
          <a href="#services" class="hover:text-zinc-900 transition-colors">Services</a>
          <a v-if="galleryImages.length" href="#gallery" class="hover:text-zinc-900 transition-colors">Gallery</a>
          <a href="#reviews" class="hover:text-zinc-900 transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-zinc-900 transition-colors">Hours</a>
          <a href="#contact" class="hover:text-zinc-900 transition-colors">Contact</a>
        </nav>

        <div class="hidden md:flex items-center gap-3">
          <a :href="telHref" class="inline-flex items-center justify-center px-4 py-2 text-sm font-medium rounded-full text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors shadow-xs">
            <UIcon name="i-lucide-phone" class="w-4 h-4 mr-2" />
            Call Now
          </a>
        </div>

        <button 
          type="button" 
          class="md:hidden p-2 text-zinc-600 hover:text-zinc-900 focus:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand) rounded-lg"
          @click="mobileMenuOpen = !mobileMenuOpen"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="w-6 h-6" />
        </button>
      </div>

      <!-- Mobile Menu -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden border-b border-zinc-100 bg-white px-4 py-6 space-y-4">
        <nav class="flex flex-col space-y-3 text-base font-medium text-zinc-700">
          <a href="#about" @click="mobileMenuOpen = false" class="hover:text-zinc-950">About</a>
          <a href="#services" @click="mobileMenuOpen = false" class="hover:text-zinc-950">Services</a>
          <a v-if="galleryImages.length" href="#gallery" @click="mobileMenuOpen = false" class="hover:text-zinc-950">Gallery</a>
          <a href="#reviews" @click="mobileMenuOpen = false" class="hover:text-zinc-950">Reviews</a>
          <a href="#hours" @click="mobileMenuOpen = false" class="hover:text-zinc-950">Hours</a>
          <a href="#contact" @click="mobileMenuOpen = false" class="hover:text-zinc-950">Contact</a>
        </nav>
        <div class="pt-2">
          <a :href="telHref" class="w-full inline-flex items-center justify-center px-4 py-2.5 text-sm font-medium rounded-full text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors shadow-xs">
            <UIcon name="i-lucide-phone" class="w-4 h-4 mr-2" />
            Call Now
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero -->
      <section class="relative overflow-hidden pt-16 pb-24 lg:pt-24 lg:pb-32 bg-zinc-50 border-b border-zinc-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-7 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-star" class="w-3.5 h-3.5 fill-current" />
                {{ business.review_rating }} on Google · {{ business.review_count }} reviews
              </div>

              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-zinc-900 text-balance leading-[1.1]">
                {{ business.title }}
              </h1>

              <p class="text-lg text-zinc-600 max-w-2xl text-pretty leading-relaxed">
                Professional event planning, celebration lighting, and bespoke illumination for weddings, qawali functions, and memorable ceremonies in {{ business.complete_address.borough }}, {{ business.complete_address.city }}.
              </p>

              <div class="flex flex-wrap items-center gap-4 pt-2">
                <a :href="telHref" class="inline-flex items-center justify-center px-6 py-3 text-base font-medium rounded-full text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors shadow-sm">
                  <UIcon name="i-lucide-phone" class="w-5 h-5 mr-2" />
                  Call {{ business.phone }}
                </a>
                <a :href="directionsUrl" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center px-6 py-3 text-base font-medium rounded-full text-zinc-700 bg-white border border-zinc-300 hover:bg-zinc-50 transition-colors shadow-2xs">
                  <UIcon name="i-lucide-map-pin" class="w-5 h-5 mr-2 text-zinc-500" />
                  Get Directions
                </a>
              </div>

              <div class="pt-6 border-t border-zinc-200/60 flex items-center gap-6 text-sm text-zinc-500">
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-map-pin" class="w-4 h-4 text-zinc-400 shrink-0" />
                  <span>{{ cleanAddress }}</span>
                </div>
                <div v-if="todayWeekday" class="hidden sm:flex items-center gap-2">
                  <UIcon name="i-lucide-clock" class="w-4 h-4 text-zinc-400 shrink-0" />
                  <span>Open today (24 Hours)</span>
                </div>
              </div>
            </div>

            <div class="lg:col-span-5">
              <div class="relative rounded-2xl overflow-hidden shadow-xl bg-white border border-zinc-200 aspect-4/3 sm:aspect-square flex items-center justify-center">
                <img 
                  v-if="business.thumbnail"
                  :src="business.thumbnail" 
                  alt="Eagle Light Decorator – Event planner"
                  width="493"
                  height="240"
                  class="w-full h-full object-cover"
                  loading="eager"
                  fetchpriority="high"
                  decoding="async"
                  @error="($event.target as HTMLElement).style.display = 'none'"
                />
                <div v-else class="text-zinc-400 text-sm p-6 text-center">
                  {{ business.title }}
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Strip -->
      <section class="border-b border-zinc-200 bg-white py-6">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center md:text-left">
            <div class="space-y-1">
              <p class="text-xs uppercase tracking-wider font-semibold text-zinc-400">Rating</p>
              <p class="text-lg font-bold text-zinc-900 flex items-center justify-center md:justify-start gap-1">
                <UIcon name="i-lucide-star" class="w-4 h-4 fill-amber-400 text-amber-400" />
                {{ business.review_rating }} / 5.0
              </p>
            </div>
            <div class="space-y-1">
              <p class="text-xs uppercase tracking-wider font-semibold text-zinc-400">Verified Reviews</p>
              <p class="text-lg font-bold text-zinc-900">{{ business.review_count }} Reviews on Google</p>
            </div>
            <div class="space-y-1">
              <p class="text-xs uppercase tracking-wider font-semibold text-zinc-400">Primary Service</p>
              <p class="text-lg font-bold text-zinc-900">{{ business.category }}</p>
            </div>
            <div class="space-y-1">
              <p class="text-xs uppercase tracking-wider font-semibold text-zinc-400">Availability</p>
              <p class="text-lg font-bold text-zinc-900">Open 24 Hours Daily</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About -->
      <section id="about" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <span class="text-xs font-semibold tracking-wider uppercase text-(--brand-ink)">About the Business</span>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
                Exquisite illumination and event planning in Rawalpindi
              </h2>
              <p class="text-zinc-600 leading-relaxed text-base sm:text-lg">
                Eagle Light Decorator is an established event planning specialist based in {{ business.complete_address.borough }}, {{ business.complete_address.city }}. Known for competitive pricing and exceptional attention to detail, we illuminate weddings, qawali functions, and celebration ceremonies to create unforgettable atmospheres.
              </p>
              <p class="text-zinc-600 leading-relaxed text-base">
                Clients frequently commend our competitive rates compared to larger decorators without ever compromising on the competitive quality of our work. Open around the clock to support your event schedule.
              </p>
            </div>
            <div class="lg:col-span-6">
              <div class="bg-zinc-50 border border-zinc-200 rounded-2xl p-8 space-y-6">
                <h3 class="text-xl font-bold text-zinc-900">Quick Facts</h3>
                <ul class="space-y-4 text-zinc-700">
                  <li class="flex items-start gap-3">
                    <UIcon name="i-lucide-map-pin" class="w-5 h-5 text-(--brand) shrink-0 mt-0.5" />
                    <span><strong>Location:</strong> {{ cleanAddress }}</span>
                  </li>
                  <li class="flex items-start gap-3">
                    <UIcon name="i-lucide-phone" class="w-5 h-5 text-(--brand) shrink-0 mt-0.5" />
                    <span><strong>Phone:</strong> <a :href="telHref" class="hover:underline text-zinc-900">{{ business.phone }}</a></span>
                  </li>
                  <li class="flex items-start gap-3">
                    <UIcon name="i-lucide-clock" class="w-5 h-5 text-(--brand) shrink-0 mt-0.5" />
                    <span><strong>Hours:</strong> Open 24 hours, Monday through Sunday</span>
                  </li>
                  <li class="flex items-start gap-3">
                    <UIcon name="i-lucide-star" class="w-5 h-5 text-(--brand) shrink-0 mt-0.5" />
                    <span><strong>Reputation:</strong> Highly rated by local wedding and event hosts</span>
                  </li>
                </ul>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="py-20 lg:py-28 bg-zinc-50 border-t border-zinc-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <span class="text-xs font-semibold tracking-wider uppercase text-(--brand-ink)">Our Offerings</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">Specialized Event Lighting & Planning</h2>
            <p class="text-zinc-600 text-base sm:text-lg">
              Tailored decoration and professional lighting services for every significant celebration.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-2xl border border-zinc-200 shadow-2xs space-y-4">
              <div class="w-12 h-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-star" class="w-6 h-6" />
              </div>
              <h3 class="text-xl font-bold text-zinc-900">Wedding & Ceremony Lighting</h3>
              <p class="text-zinc-600 text-sm leading-relaxed">
                Transform your marriage ceremony venue with professional decorative lighting designed to create a warm, celebratory atmosphere.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-zinc-200 shadow-2xs space-y-4">
              <div class="w-12 h-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-star" class="w-6 h-6" />
              </div>
              <h3 class="text-xl font-bold text-zinc-900">Qawali Functions</h3>
              <p class="text-zinc-600 text-sm leading-relaxed">
                Specialized illumination tailored for traditional qawali nights and musical gatherings, praised by clients for exceptional visual ambiance.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-zinc-200 shadow-2xs space-y-4">
              <div class="w-12 h-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-star" class="w-6 h-6" />
              </div>
              <h3 class="text-xl font-bold text-zinc-900">Event Planning & Decor</h3>
              <p class="text-zinc-600 text-sm leading-relaxed">
                Comprehensive event planning support combining competitive pricing with rigorous quality standards for private and public functions.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery -->
      <section v-if="galleryImages.length > 0" id="gallery" class="py-20 lg:py-28 bg-white border-t border-zinc-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <span class="text-xs font-semibold tracking-wider uppercase text-(--brand-ink)">Visual Showcase</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">Photos shared by guests on Google</h2>
            <p class="text-zinc-600 text-base">Real moments and setups captured by clients at our events.</p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div v-for="(img, idx) in galleryImages" :key="idx" class="rounded-xl overflow-hidden bg-zinc-100 border border-zinc-200 aspect-4/3 flex items-center justify-center shadow-2xs">
              <img 
                :src="img.url" 
                :alt="img.alt"
                width="600"
                height="450"
                class="w-full h-full object-cover hover:scale-105 transition-transform duration-300"
                loading="lazy"
                decoding="async"
                @error="($event.target as HTMLElement).style.display = 'none'"
              />
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-20 lg:py-28 bg-zinc-50 border-t border-zinc-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <span class="text-xs font-semibold tracking-wider uppercase text-(--brand-ink)">Client Trust</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">Why Hosts Choose Eagle Light Decorator</h2>
            <p class="text-zinc-600 text-base">Insights drawn directly from verified customer experiences.</p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div v-for="(item, idx) in reviewHighlights" :key="idx" class="bg-white p-8 rounded-2xl border border-zinc-200 shadow-2xs flex flex-col justify-between space-y-6">
              <p class="text-zinc-700 italic text-base leading-relaxed">"{{ item.quote }}"</p>
              <p class="text-sm font-semibold text-zinc-900">— {{ item.author }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-20 lg:py-28 bg-white border-t border-zinc-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start mb-16">
            <div class="lg:col-span-5 space-y-4">
              <span class="text-xs font-semibold tracking-wider uppercase text-(--brand-ink)">Google Reviews</span>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">What Our Clients Say</h2>
              <div class="flex items-center gap-3 pt-2">
                <span class="text-4xl font-bold text-zinc-900">{{ business.review_rating }}</span>
                <div>
                  <div class="flex text-amber-400">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-5 h-5 fill-current" />
                  </div>
                  <p class="text-sm text-zinc-500 mt-1">Based on {{ business.review_count }} Google reviews</p>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7 space-y-3">
              <div v-for="(count, stars) in business.reviews_per_rating" :key="stars" class="flex items-center gap-4 text-sm">
                <span class="w-12 font-medium text-zinc-700">{{ stars }} star</span>
                <div class="flex-1 h-3 bg-zinc-100 rounded-full overflow-hidden">
                  <div 
                    class="h-full bg-amber-400 rounded-full" 
                    :style="{ width: business.review_count ? `${(Number(count) / business.review_count) * 100}%` : '0%' }"
                  ></div>
                </div>
                <span class="w-8 text-right text-zinc-500">{{ count }}</span>
              </div>
            </div>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="(review, index) in business.user_reviews" :key="index" class="bg-zinc-50 p-6 rounded-2xl border border-zinc-200 space-y-4 flex flex-col justify-between">
              <div class="space-y-3">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-3">
                    <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="sm" />
                    <div>
                      <h3 class="font-semibold text-zinc-900 text-sm">{{ review.Name }}</h3>
                    </div>
                  </div>
                  <div class="flex text-amber-400">
                    <UIcon v-for="i in review.Rating" :key="i" name="i-lucide-star" class="w-3.5 h-3.5 fill-current" />
                  </div>
                </div>
                <p class="text-zinc-700 text-sm whitespace-pre-line leading-relaxed">{{ review.Description }}</p>
              </div>
              <div class="pt-4 border-t border-zinc-200/60 text-xs text-zinc-400">
                Verified Google Review
              </div>
            </div>
          </div>

          <div class="mt-12 text-center" v-if="business.link">
            <a :href="business.link" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center px-6 py-3 text-sm font-medium rounded-full text-zinc-700 bg-zinc-100 hover:bg-zinc-200 transition-colors">
              Read all reviews on Google
              <UIcon name="i-lucide-arrow-right" class="w-4 h-4 ml-2" />
            </a>
          </div>
        </div>
      </section>

      <!-- Opening Hours -->
      <section id="hours" class="py-20 lg:py-28 bg-zinc-50 border-t border-zinc-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-16">
            <span class="text-xs font-semibold tracking-wider uppercase text-(--brand-ink)">Schedule</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">Opening Hours</h2>
            <p class="text-zinc-600 text-base">Available around the clock for your celebrations.</p>
          </div>

          <div class="bg-white rounded-2xl border border-zinc-200 overflow-hidden shadow-2xs divide-y divide-zinc-100">
            <div 
              v-for="(hoursList, day) in business.open_hours" 
              :key="day" 
              class="px-6 py-4 flex items-center justify-between text-sm sm:text-base"
              :class="{ 'bg-(--brand-soft)/50 font-semibold text-(--brand-ink)': todayWeekday === day }"
            >
              <span class="text-zinc-800 flex items-center gap-2">
                {{ day }}
                <span v-if="todayWeekday === day" class="text-xs px-2 py-0.5 rounded-full bg-(--brand) text-white font-normal">Today</span>
              </span>
              <span class="text-zinc-600">
                {{ hoursList.join(', ') }}
              </span>
            </div>
          </div>
        </div>
      </section>

      <!-- Visit Us / Location -->
      <section id="contact" class="py-20 lg:py-28 bg-white border-t border-zinc-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <span class="text-xs font-semibold tracking-wider uppercase text-(--brand-ink)">Location & Contact</span>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">Visit Our Location</h2>
              <p class="text-zinc-600 text-base leading-relaxed">
                Drop by or contact us directly to discuss your upcoming event requirements, lighting setups, and schedules.
              </p>

              <div class="space-y-4 text-zinc-700">
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-map-pin" class="w-5 h-5 text-(--brand) shrink-0 mt-1" />
                  <div>
                    <strong class="block text-zinc-900">Address</strong>
                    <span>{{ cleanAddress }}</span>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-phone" class="w-5 h-5 text-(--brand) shrink-0 mt-1" />
                  <div>
                    <strong class="block text-zinc-900">Phone</strong>
                    <a :href="telHref" class="hover:underline text-(--brand-ink) font-medium">{{ business.phone }}</a>
                  </div>
                </div>
              </div>

              <div class="pt-4 flex flex-wrap gap-4">
                <a :href="directionsUrl" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center px-6 py-3 text-base font-medium rounded-full text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors shadow-sm">
                  <UIcon name="i-lucide-map-pin" class="w-5 h-5 mr-2" />
                  Get Directions
                </a>
                <a :href="telHref" class="inline-flex items-center justify-center px-6 py-3 text-base font-medium rounded-full text-zinc-700 bg-zinc-100 hover:bg-zinc-200 transition-colors">
                  <UIcon name="i-lucide-phone" class="w-5 h-5 mr-2 text-zinc-500" />
                  Call Now
                </a>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="rounded-2xl overflow-hidden border border-zinc-200 shadow-xl h-[400px] sm:h-[450px]">
                <iframe
                  :src="mapEmbedSrc"
                  class="w-full h-full border-0"
                  loading="lazy"
                  :title="`Map showing ${business.title}`"
                  referrerpolicy="no-referrer-when-downgrade"
                ></iframe>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-zinc-950 text-zinc-400 py-16 border-t border-zinc-900">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
        <div class="grid grid-cols-1 md:grid-cols-3 gap-8 justify-between">
          <div class="space-y-4">
            <span class="text-lg font-bold text-white tracking-tight">{{ business.title }}</span>
            <p class="text-sm text-zinc-400 leading-relaxed max-w-sm">
              Professional event planning and illumination services in {{ business.complete_address.borough }}, {{ business.complete_address.city }}.
            </p>
          </div>

          <div class="space-y-4">
            <span class="text-sm font-semibold text-white uppercase tracking-wider">Quick Links</span>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li v-if="galleryImages.length"><a href="#gallery" class="hover:text-white transition-colors">Gallery</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div class="space-y-4">
            <span class="text-sm font-semibold text-white uppercase tracking-wider">Contact Info</span>
            <ul class="space-y-2 text-sm">
              <li>{{ cleanAddress }}</li>
              <li><a :href="telHref" class="hover:text-white transition-colors">{{ business.phone }}</a></li>
              <li v-if="business.link">
                <a :href="business.link" target="_blank" rel="noopener noreferrer" class="hover:text-white transition-colors inline-flex items-center gap-1">
                  View on Google Maps
                  <UIcon name="i-lucide-arrow-right" class="w-3.5 h-3.5" />
                </a>
              </li>
            </ul>
          </div>
        </div>

        <div class="pt-8 border-t border-zinc-900 flex flex-col sm:flex-row items-center justify-between text-xs text-zinc-500 gap-4">
          <p>© {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.</p>
          <p>Event planning and illumination services in Rawalpindi, Pakistan.</p>
        </div>
      </div>
    </footer>
  </div>
</template>
