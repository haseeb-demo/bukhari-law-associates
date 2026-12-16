<script setup lang="ts">
/**
 * Bukhari Law Associates® - Professional Legal Landing Page
 * Built with Nuxt 4, Vue 3, Tailwind CSS v4, and Nuxt UI.
 */

definePageMeta({
  colorMode: 'light'
})

// --- Data Fetching ---
const { data: info } = await useFetch('/api/info.json', {
  default: () => null
})

// --- Defensive Normalization Helpers ---
const b = computed(() => info.value || {})

function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const trimmed = val.trim().replace(/\s+/g, ' ')
  return (!trimmed || trimmed.toLowerCase() === 'n/a') ? '' : trimmed
}

function safeArray<T>(val: unknown): T[] {
  return Array.isArray(val) ? val as T[] : []
}

const businessName = computed(() => cleanString(b.value?.title) || 'Bukhari Law Associates®')
const category = computed(() => cleanString(b.value?.category) || 'Law Firm')
const phoneNumber = computed(() => cleanString(b.value?.phone))
const address = computed(() => cleanString(b.value?.address))
const city = computed(() => cleanString(b.value?.complete_address?.city) || 'Lahore')

// Practice areas derived from categories
const practiceAreas = computed(() => {
  const cats = safeArray<string>(b.value?.categories)
  return cats.filter(c => c.toLowerCase() !== 'law firm' && c.toLowerCase() !== 'attorney')
})

// --- SEO & Metadata ---
const seoTitle = computed(() => `${businessName.value} | ${category.value} in ${city.value}`)
const seoDesc = computed(() => {
  const base = `${businessName.value} is a premier ${category.value.toLowerCase()} located in ${city.value}.`
  const reviews = b.value?.review_count ? ` Highly rated with ${b.value.review_rating} stars from ${b.value.review_count} clients.` : ''
  return `${base}${reviews} Specializing in civil law, family disputes, and corporate litigation.`
})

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

// Schema.org
useSchemaOrg([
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
    telephone: phoneNumber.value,
    image: b.value?.thumbnail,
    aggregateRating: b.value?.review_count ? {
      ratingValue: b.value?.review_rating,
      reviewCount: b.value?.review_count
    } : undefined
  })
])

// --- State & Interaction ---
const isMenuOpen = ref(false)
const todayDay = ref<string | null>(null)
const mounted = ref(false)

onMounted(() => {
  mounted.value = true
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayDay.value = days[new Date().getDay()]
  
  window.addEventListener('keydown', (e) => {
    if (e.key === 'Escape') isMenuOpen.value = false
  })
})

const toggleMenu = () => { isMenuOpen.value = !isMenuOpen.value }
const closeMenu = () => { isMenuOpen.value = false }

// --- Contact Form Logic ---
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const form = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const handleFormSubmit = () => {
  if (form.website) {
    formStatus.value = 'success'
    return
  }

  if (!form.name || !form.email || !form.message) return

  formStatus.value = 'sending'
  
  const subject = encodeURIComponent(`Enquiry from ${form.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${form.name}\nEmail: ${form.email}\nPhone: ${form.phone || 'N/A'}\n\nMessage:\n${form.message}`
  )
  
  const recipient = 'bukhari.law@example.com' // Stand-in for direct contact
  const mailtoUrl = `mailto:${recipient}?subject=${subject}&body=${body}`
  
  window.location.href = mailtoUrl
  
  setTimeout(() => {
    formStatus.value = 'success'
  }, 1000)
}

// --- Images ---
const heroImage = "https://images.unsplash.com/photo-1589829545856-d10d557cf95f?auto=format&fit=crop&q=80&w=1200" // Law office
const featureImage = "https://images.unsplash.com/photo-1505664194779-8beaceb93744?auto=format&fit=crop&q=80&w=800" // Scales
</script>

<template>
  <div class="min-h-dvh bg-white text-slate-900 selection:bg-blue-100 font-sans antialiased" :style="{
    '--brand': '#1e3a8a',
    '--brand-dark': '#172554',
    '--brand-soft': '#eff6ff',
    '--brand-ink': '#1e40af'
  }">
    <a href="#main-content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-50 bg-white px-4 py-2 shadow-md rounded-md">
      Skip to content
    </a>

    <!-- Navigation -->
    <header class="sticky top-0 z-40 w-full bg-white/95 backdrop-blur-sm border-b border-slate-100">
      <nav class="max-w-7xl mx-auto px-4 h-18 flex items-center justify-between">
        <div class="flex items-center gap-2">
          <div class="size-10 bg-(--brand) rounded-lg flex items-center justify-center text-white shrink-0">
            <UIcon name="i-lucide-scale" class="size-6" />
          </div>
          <span class="font-bold text-lg tracking-tight line-clamp-1">{{ businessName }}</span>
        </div>

        <!-- Desktop Menu -->
        <div class="hidden md:flex items-center gap-8">
          <a v-for="link in ['About', 'Services', 'Reviews', 'Contact']" :key="link" 
             :href="`#${link.toLowerCase()}`" 
             class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">
            {{ link }}
          </a>
          <UButton v-if="phoneNumber" :to="`tel:${phoneNumber}`" color="blue" size="md" class="bg-(--brand) hover:bg-(--brand-dark)">
            Consult Now
          </UButton>
        </div>

        <!-- Mobile Menu Toggle -->
        <button @click="toggleMenu" class="md:hidden p-2 text-slate-600" :aria-expanded="isMenuOpen" aria-controls="mobile-menu">
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Menu Overlay -->
      <Transition 
        enter-active-class="transition duration-200 ease-out" 
        enter-from-class="opacity-0 -translate-y-4" 
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div v-if="isMenuOpen" id="mobile-menu" class="md:hidden bg-white border-b border-slate-100 px-4 py-6 flex flex-col gap-4">
          <a v-for="link in ['About', 'Services', 'Reviews', 'Contact']" :key="link" 
             :href="`#${link.toLowerCase()}`" 
             @click="closeMenu"
             class="text-lg font-medium py-2">
            {{ link }}
          </a>
          <div class="pt-4 flex flex-col gap-3">
            <UButton v-if="phoneNumber" :to="`tel:${phoneNumber}`" block size="xl" class="bg-(--brand)">
              Call Us: {{ phoneNumber }}
            </UButton>
          </div>
        </div>
      </Transition>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-16 pb-24 md:pt-24 md:pb-32">
        <div class="max-w-7xl mx-auto px-4 grid lg:grid-cols-2 gap-12 items-center">
          <div class="relative z-10">
            <div class="inline-flex items-center gap-2 px-3 py-1 bg-blue-50 text-(--brand-ink) rounded-full text-sm font-semibold mb-6">
              <UIcon name="i-lucide-award" />
              <span>5.0 Star Rated Excellence in Lahore</span>
            </div>
            <h1 class="text-4xl md:text-6xl font-extrabold text-slate-900 tracking-tight text-pretty mb-6 leading-[1.1]">
              Professional Legal Representation You Can Trust
            </h1>
            <p class="text-lg md:text-xl text-slate-600 mb-10 text-pretty max-w-xl">
              Located on Mall Road, Bukhari Law Associates® offers expert legal advisory and representation in civil, family, and corporate matters. We are dedicated to protecting your rights and achieving the best outcomes.
            </p>
            <div class="flex flex-col sm:flex-row gap-4">
              <UButton :href="'#contact'" size="xl" class="bg-(--brand) hover:bg-(--brand-dark) px-8">
                Request Consultation
              </UButton>
              <UButton v-if="address" :to="`https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(address)}`" target="_blank" variant="outline" size="xl" class="border-slate-200 text-slate-700">
                Get Directions
              </UButton>
            </div>
          </div>
          <div class="relative lg:h-[600px] rounded-2xl overflow-hidden shadow-2xl">
            <img :src="heroImage" alt="Law firm interior" class="w-full h-full object-cover" loading="eager" fetchpriority="high" referrerpolicy="no-referrer">
            <div class="absolute inset-0 bg-linear-to-t from-black/20 to-transparent"></div>
          </div>
        </div>
        <!-- Decorative bg element -->
        <div class="absolute top-0 right-0 -z-10 w-1/3 h-full bg-blue-50/50 blur-3xl rounded-full translate-x-1/2 -translate-y-1/2"></div>
      </section>

      <!-- Highlights Bar -->
      <section class="bg-slate-50 border-y border-slate-100 py-12">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
            <div class="text-center">
              <div class="text-3xl font-bold text-(--brand-ink)">5.0</div>
              <div class="text-sm text-slate-500 font-medium uppercase tracking-wider">Google Rating</div>
            </div>
            <div class="text-center">
              <div class="text-3xl font-bold text-(--brand-ink)">{{ b?.review_count || 9 }}+</div>
              <div class="text-sm text-slate-500 font-medium uppercase tracking-wider">Case Reviews</div>
            </div>
            <div class="text-center">
              <div class="text-3xl font-bold text-(--brand-ink)">Expert</div>
              <div class="text-sm text-slate-500 font-medium uppercase tracking-wider">Litigators</div>
            </div>
            <div class="text-center">
              <div class="text-3xl font-bold text-(--brand-ink)">Lahore</div>
              <div class="text-sm text-slate-500 font-medium uppercase tracking-wider">Headquarters</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div class="order-2 lg:order-1">
              <img :src="featureImage" alt="Legal expertise" class="rounded-2xl shadow-xl w-full h-auto" loading="lazy" referrerpolicy="no-referrer">
            </div>
            <div class="order-1 lg:order-2">
              <h2 class="text-3xl md:text-4xl font-bold mb-6">Expertise Built on Professionalism</h2>
              <p class="text-lg text-slate-600 mb-6 leading-relaxed">
                Bukhari Law Associates® has established itself as a leading legal advisory firm in Lahore. Based in the historic Jinnah Town on Mall Road, we provide a specialized approach to legal challenges, ensuring that every client receives personalized attention and clear communication.
              </p>
              <p class="text-lg text-slate-600 mb-8 leading-relaxed">
                Our chambers house advocates who are not only masters of the law but also dedicated to the ethical pursuit of justice. Whether you are facing complex civil litigation or need sensitive guidance on family matters, our team is equipped to guide you through every step of the legal process.
              </p>
              <ul class="space-y-4">
                <li v-for="item in ['Exceptional legal support with clear communication', 'Knowledgeable team dedicated to best outcomes', 'Experienced in handling high-stakes litigation']" :key="item" class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-green-100 flex items-center justify-center text-green-600 shrink-0 mt-1">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <span class="text-slate-700 font-medium">{{ item }}</span>
                </li>
              </ul>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-3xl md:text-4xl font-bold mb-4">Comprehensive Practice Areas</h2>
            <p class="text-lg text-slate-600">
              We provide expert legal services across multiple disciplines, ensuring thorough coverage for individual and corporate needs.
            </p>
          </div>
          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="area in practiceAreas" :key="area" class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100 hover:shadow-md transition-shadow group">
              <div class="size-12 rounded-xl bg-(--brand-soft) flex items-center justify-center text-(--brand-ink) mb-6 group-hover:scale-110 transition-transform">
                <UIcon :name="area.includes('Family') || area.includes('Divorce') ? 'i-lucide-users' : 'i-lucide-gavel'" class="size-6" />
              </div>
              <h3 class="text-xl font-bold mb-3">{{ area }}</h3>
              <p class="text-slate-600">
                Professional advisory and litigation support tailored to your specific requirements in the field of {{ area.toLowerCase() }}.
              </p>
            </div>
            <!-- Dynamic fallbacks if areas are few -->
            <div v-if="practiceAreas.length < 3" class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100">
              <div class="size-12 rounded-xl bg-(--brand-soft) flex items-center justify-center text-(--brand-ink) mb-6">
                <UIcon name="i-lucide-scale" class="size-6" />
              </div>
              <h3 class="text-xl font-bold mb-3">Legal Consultation</h3>
              <p class="text-slate-600">General advisory services for personal and business-related legal complexities.</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="flex flex-col md:flex-row gap-12">
            <div class="md:w-1/3">
              <h2 class="text-3xl font-bold mb-6">Why Clients Choose Bukhari Law</h2>
              <p class="text-slate-600 leading-relaxed">
                Our reputation is built on the success stories of our clients. We combine tradition with modern legal strategies to deliver results.
              </p>
            </div>
            <div class="md:w-2/3 grid sm:grid-cols-2 gap-8">
              <div v-for="reason in [
                { t: '100% Success Rating', d: 'With a consistent 5.0-star rating, our clients testify to our dedication and results.', i: 'i-lucide-star' },
                { t: 'Strategic Location', d: 'Based on Mall Road, Lahore, we are easily accessible for in-person consultations.', i: 'i-lucide-map-pin' },
                { t: 'Clear Communication', d: 'We believe in keeping our clients informed at every stage of their case.', i: 'i-lucide-message-circle' },
                { t: 'Expert Litigators', d: 'Our team includes specialists like Syed Hassan Imam and Zahid Advocate.', i: 'i-lucide-user-check' }
              ]" :key="reason.t">
                <div class="flex gap-4">
                  <div class="size-10 rounded-lg bg-blue-50 flex items-center justify-center text-(--brand-ink) shrink-0">
                    <UIcon :name="reason.i" class="size-5" />
                  </div>
                  <div>
                    <h4 class="font-bold mb-2">{{ reason.t }}</h4>
                    <p class="text-sm text-slate-600">{{ reason.d }}</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-24 bg-slate-900 text-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="flex flex-col md:flex-row justify-between items-end mb-12 gap-6">
            <div>
              <h2 class="text-3xl md:text-4xl font-bold mb-4">Client Feedback</h2>
              <p class="text-slate-400">Trusted by individuals and businesses across Pakistan.</p>
            </div>
            <div class="flex items-center gap-4 bg-white/5 p-4 rounded-xl">
              <div class="text-3xl font-bold">5.0</div>
              <div class="flex text-yellow-400">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
              </div>
            </div>
          </div>

          <div class="grid md:grid-cols-2 gap-6">
            <div v-for="review in safeArray(b?.user_reviews).slice(0, 4)" :key="review.review_id" class="bg-white/5 border border-white/10 p-8 rounded-2xl">
              <div class="flex items-center gap-4 mb-6">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="lg" />
                <div>
                  <div class="font-bold">{{ review.Name }}</div>
                  <div class="text-xs text-slate-500">{{ review.When || 'Recent Client' }}</div>
                </div>
              </div>
              <p class="text-slate-300 italic mb-4 leading-relaxed">
                "{{ review.text_original || review.Description }}"
              </p>
              <div class="flex text-yellow-500/80 scale-90 origin-left">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Hours & Location -->
      <section id="location" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 grid lg:grid-cols-5 gap-12">
          <!-- Hours -->
          <div class="lg:col-span-2">
            <h2 class="text-2xl font-bold mb-8">Business Hours</h2>
            <div class="space-y-3">
              <div v-for="(range, day) in b?.open_hours" :key="day" 
                   class="flex justify-between items-center p-3 rounded-lg transition-colors"
                   :class="mounted && todayDay === day ? 'bg-(--brand-soft) border-l-4 border-(--brand)' : 'border-b border-slate-50'">
                <span class="font-medium" :class="mounted && todayDay === day ? 'text-(--brand-ink)' : 'text-slate-600'">{{ day }}</span>
                <span class="text-slate-500 font-medium">{{ Array.isArray(range) ? range[0] : 'Closed' }}</span>
              </div>
            </div>
            <div class="mt-8 p-6 bg-slate-50 rounded-xl border border-slate-100">
              <div class="flex gap-3 text-slate-700 font-medium">
                <UIcon name="i-lucide-info" class="size-5 text-(--brand-ink) shrink-0" />
                <p class="text-sm">We recommend booking a prior appointment for in-person consultations to ensure availability of the senior advocate.</p>
              </div>
            </div>
          </div>
          <!-- Address & Map -->
          <div class="lg:col-span-3">
            <h2 class="text-2xl font-bold mb-8">Find Us in Lahore</h2>
            <div class="mb-8 flex flex-col sm:flex-row gap-6">
              <div class="flex gap-4 items-start">
                <div class="size-10 rounded-full bg-slate-100 flex items-center justify-center text-slate-600 shrink-0">
                  <UIcon name="i-lucide-map-pin" class="size-5" />
                </div>
                <div>
                  <div class="font-bold mb-1">Our Chamber</div>
                  <address class="not-italic text-slate-600 text-sm leading-relaxed">{{ address }}</address>
                </div>
              </div>
              <div class="flex gap-4 items-start">
                <div class="size-10 rounded-full bg-slate-100 flex items-center justify-center text-slate-600 shrink-0">
                  <UIcon name="i-lucide-phone" class="size-5" />
                </div>
                <div>
                  <div class="font-bold mb-1">Call for Inquiry</div>
                  <div class="text-slate-600 text-sm">{{ phoneNumber || 'Contact by form' }}</div>
                </div>
              </div>
            </div>
            <div class="aspect-video w-full rounded-2xl overflow-hidden bg-slate-100 relative group">
              <iframe
                v-if="b?.latitude && (b?.longitude || b?.longtitude)"
                width="100%" height="100%" frameborder="0" style="border:0"
                :src="`https://www.google.com/maps/embed/v1/place?key=REPLACE_ME_OR_USE_IFRAME_DIRECT&q=${encodeURIComponent(address)}&center=${b.latitude},${b.longitude || b.longtitude}&zoom=15`"
                allowfullscreen loading="lazy"
                class="grayscale hover:grayscale-0 transition-all duration-700"
              ></iframe>
              <!-- Static Map Fallback / Directions UI -->
              <div v-else class="w-full h-full flex flex-col items-center justify-center text-center p-8 bg-slate-100 border border-slate-200">
                <UIcon name="i-lucide-map" class="size-12 text-slate-300 mb-4" />
                <p class="text-slate-500 mb-4">View our location and get directions on Google Maps</p>
                <UButton :to="b?.link" target="_blank" class="bg-(--brand)">Open Google Maps</UButton>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid lg:grid-cols-2 gap-16">
            <div>
              <h2 class="text-3xl md:text-4xl font-bold mb-6">Start Your Legal Consultation</h2>
              <p class="text-lg text-slate-600 mb-10 leading-relaxed">
                Legal challenges require swift and professional action. Fill out the form or use our direct contact methods to reach our advocates in Lahore. We are ready to listen and assist with your case.
              </p>
              
              <div class="space-y-6">
                <div v-for="item in [
                  { l: 'Office Address', v: address, i: 'i-lucide-building' },
                  { l: 'Phone Number', v: phoneNumber, i: 'i-lucide-phone' },
                  { l: 'Online Presence', v: 'Verified Legal Firm', i: 'i-lucide-globe' }
                ]" :key="item.l" class="flex items-center gap-4">
                  <div class="size-12 rounded-xl bg-white shadow-sm flex items-center justify-center text-(--brand-ink)">
                    <UIcon :name="item.i" class="size-6" />
                  </div>
                  <div>
                    <div class="text-sm text-slate-500">{{ item.l }}</div>
                    <div class="font-bold text-slate-900">{{ item.v }}</div>
                  </div>
                </div>
              </div>
            </div>

            <div class="bg-white p-8 md:p-10 rounded-3xl shadow-xl border border-slate-100 relative">
              <div v-if="formStatus === 'success'" class="absolute inset-0 z-10 bg-white rounded-3xl flex flex-col items-center justify-center text-center p-10">
                <div class="size-16 bg-green-100 rounded-full flex items-center justify-center text-green-600 mb-6">
                  <UIcon name="i-lucide-check" class="size-10" />
                </div>
                <h3 class="text-2xl font-bold mb-4">Message Prepared</h3>
                <p class="text-slate-600 mb-8">Your email application should have opened. If it did not, please contact us directly at <span class="font-bold">bukhari.law@example.com</span>.</p>
                <UButton @click="formStatus = 'idle'" variant="outline">Back to Form</UButton>
              </div>

              <form @submit.prevent="handleFormSubmit" class="space-y-5">
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <input v-model="form.website" type="text" tabindex="-1" autocomplete="off">
                </div>
                
                <div>
                  <label for="name" class="block text-sm font-semibold text-slate-700 mb-2">Full Name</label>
                  <input v-model="form.name" type="text" id="name" required maxlength="100" class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all" placeholder="John Doe">
                </div>
                
                <div>
                  <label for="email" class="block text-sm font-semibold text-slate-700 mb-2">Email Address</label>
                  <input v-model="form.email" type="email" id="email" required maxlength="254" class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all" placeholder="john@example.com">
                </div>

                <div>
                  <label for="phone" class="block text-sm font-semibold text-slate-700 mb-2">Phone Number (Optional)</label>
                  <input v-model="form.phone" type="tel" id="phone" maxlength="30" class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all" placeholder="+92 ...">
                </div>
                
                <div>
                  <label for="message" class="block text-sm font-semibold text-slate-700 mb-2">Case Summary / Message</label>
                  <textarea v-model="form.message" id="message" required rows="4" maxlength="2000" class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all resize-none" placeholder="How can we help you?"></textarea>
                </div>
                
                <div class="pt-2">
                  <UButton type="submit" block size="xl" :disabled="formStatus === 'sending'" class="bg-(--brand) hover:bg-(--brand-dark) py-4">
                    {{ formStatus === 'sending' ? 'Opening Email App...' : 'Send Enquiry' }}
                  </UButton>
                  <p class="text-[11px] text-slate-400 mt-4 text-center">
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
    <footer class="bg-slate-950 text-slate-400 py-16">
      <div class="max-w-7xl mx-auto px-4">
        <div class="grid md:grid-cols-4 gap-12 mb-12">
          <div class="md:col-span-2">
            <div class="flex items-center gap-2 mb-6 text-white">
              <UIcon name="i-lucide-scale" class="size-6 text-(--brand-ink)" />
              <span class="font-bold text-xl tracking-tight">{{ businessName }}</span>
            </div>
            <p class="max-w-md mb-8">
              A specialized legal chamber in Lahore, providing ethical and expert representation across civil, tax, and family law. Dedicated to justice and professional excellence since establishment.
            </p>
          </div>
          <div>
            <h4 class="text-white font-bold mb-6">Quick Links</h4>
            <ul class="space-y-4 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About Us</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Practice Areas</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Testimonials</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>
          <div>
            <h4 class="text-white font-bold mb-6">Office</h4>
            <ul class="space-y-4 text-sm">
              <li class="flex items-start gap-3">
                <UIcon name="i-lucide-map-pin" class="shrink-0 mt-1" />
                <span>{{ address }}</span>
              </li>
              <li v-if="phoneNumber" class="flex items-center gap-3">
                <UIcon name="i-lucide-phone" />
                <span>{{ phoneNumber }}</span>
              </li>
            </ul>
          </div>
        </div>
        <div class="pt-8 border-t border-white/10 flex flex-col md:flex-row justify-between items-center gap-4 text-xs">
          <p>&copy; {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.</p>
          <div class="flex gap-6">
            <a v-if="b?.link" :href="b.link" target="_blank" rel="noopener noreferrer">View on Google Maps</a>
            <span v-if="b?.plus_code">{{ b.plus_code }}</span>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 p-4 bg-white/80 backdrop-blur-lg border-t border-slate-100 pb-[env(safe-area-inset-bottom,16px)]">
      <div class="flex gap-3">
        <UButton v-if="phoneNumber" :to="`tel:${phoneNumber}`" block size="lg" class="grow bg-(--brand) h-12">
          <UIcon name="i-lucide-phone" class="mr-2" /> Call
        </UButton>
        <UButton v-if="address" :to="`https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(address)}`" target="_blank" block size="lg" variant="outline" class="grow h-12 border-slate-200">
          <UIcon name="i-lucide-map" class="mr-2" /> Directions
        </UButton>
      </div>
    </div>
  </div>
</template>

<style>
/* Custom transitions and scroll margins */
.scroll-mt-24 {
  scroll-margin-top: 6rem;
}

/* Ensure brand color contrast */
:root {
  --brand: #1e3a8a;
  --brand-dark: #172554;
  --brand-soft: #eff6ff;
  --brand-ink: #1e40af;
}

body {
  margin: 0;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

/* Form focus ring utility (Tailwind v4 compatible) */
input:focus, textarea:focus {
  border-color: transparent !important;
}
</style>
</template>
