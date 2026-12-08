<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'
import { defineOgImage, useSeoMeta, useHead, useFetch, definePageMeta } from '#imports'

definePageMeta({ colorMode: 'light' })

// Data Fetching
const { data: b } = await useFetch('/api/info.json', { default: () => null })

// SEO Metadata
useSeoMeta({
  title: `${b.value?.title || 'Law Firm'} | ${b.value?.category || 'Legal Services'} in ${b.value?.complete_address?.city || 'Lahore'}`,
  description: `Professional legal services at ${b.value?.title || 'our firm'}. Expert assistance in civil law, family law, and litigation. Contact us for consultation.`,
  ogTitle: `${b.value?.title || 'Law Firm'} | ${b.value?.category || 'Legal Services'}`,
  ogDescription: 'Providing exceptional legal support with professionalism and clear communication.',
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: b.value?.title || 'Law Firm',
  twitterDescription: 'Professional legal services in Lahore.'
})

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

// Mandatory OG Images
defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

// Helpers
function cleanString(val: unknown): string {
  return typeof val === 'string' ? val.trim().replace(/\s+/g, ' ') : ''
}

const businessName = computed(() => cleanString(b.value?.title) || 'Bukhari Law Associates')
const address = computed(() => {
  const addr = b.value?.complete_address
  if (!addr) return cleanString(b.value?.address)
  return [addr.street, addr.borough, addr.city, addr.postal_code].filter(Boolean).join(', ')
})

// State
const mobileMenuOpen = ref(false)
const contactForm = ref({ name: '', email: '', phone: '', message: '' })
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

// Form Handler
function submitForm() {
  const { name, email, message } = contactForm.value
  if (!name || !email || !message) return
  
  const mailto = `mailto:${b.value?.emails?.[0] || 'info@bukharilaw.com'}?subject=${encodeURIComponent('Enquiry from ' + name)}&body=${encodeURIComponent(`Name: ${name}\nEmail: ${email}\nPhone: ${contactForm.value.phone}\n\nMessage:\n${message}`)}`
  
  window.location.href = mailto
  formStatus.value = 'success'
}

onMounted(() => {
  // Logic for dynamic display if needed
})
</script>

<template>
  <div class="min-h-screen bg-white text-gray-900" style="--brand: #1e3a8a; --brand-dark: #1e40af; --brand-soft: #eff6ff; --brand-ink: #1e3a8a;">
    
    <!-- Header -->
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-sm border-b border-gray-100">
      <nav class="max-w-7xl mx-auto px-6 h-20 flex items-center justify-between">
        <a href="#hero" class="text-xl font-bold tracking-tight text-(--brand)">{{ businessName }}</a>
        
        <div class="hidden md:flex gap-8 font-medium">
          <a href="#about" class="hover:text-(--brand)">About</a>
          <a href="#services" class="hover:text-(--brand)">Services</a>
          <a href="#reviews" class="hover:text-(--brand)">Reviews</a>
          <a href="#contact" class="hover:text-(--brand)">Contact</a>
        </div>
        
        <UButton href="tel:+923061336270" class="hidden md:flex bg-(--brand)">Call Now</UButton>
        <button class="md:hidden" @click="mobileMenuOpen = !mobileMenuOpen" aria-label="Menu">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>
    </header>

    <!-- Mobile Menu -->
    <div v-if="mobileMenuOpen" class="md:hidden fixed inset-0 z-40 bg-white p-6 pt-24" @click.self="mobileMenuOpen = false">
      <div class="flex flex-col gap-6 text-2xl font-bold">
        <a href="#about" @click="mobileMenuOpen = false">About</a>
        <a href="#services" @click="mobileMenuOpen = false">Services</a>
        <a href="#reviews" @click="mobileMenuOpen = false">Reviews</a>
        <a href="#contact" @click="mobileMenuOpen = false">Contact</a>
      </div>
    </div>

    <!-- Hero -->
    <section id="hero" class="py-24 max-w-7xl mx-auto px-6 text-center">
      <h1 class="text-5xl md:text-7xl font-bold mb-6 text-balance">Expert Legal Counsel in Lahore</h1>
      <p class="text-xl text-gray-600 mb-10 max-w-2xl mx-auto">Providing exceptional legal support with professionalism, integrity, and clear communication for your civil, family, and corporate matters.</p>
      <div class="flex gap-4 justify-center">
        <UButton href="#contact" size="xl" class="bg-(--brand)">Consultation Request</UButton>
        <UButton href="tel:+923061336270" variant="outline" size="xl">Call: {{ b?.phone }}</UButton>
      </div>
    </section>

    <!-- About -->
    <section id="about" class="py-24 bg-(--brand-soft)">
      <div class="max-w-5xl mx-auto px-6">
        <h2 class="text-3xl font-bold mb-8">Professional Excellence</h2>
        <div class="grid md:grid-cols-2 gap-12 text-lg text-gray-700">
          <p>Bukhari Law Associates® is a premier law firm based in Lahore, dedicated to providing high-quality legal representation. Our team of experienced advocates offers expert guidance across various practice areas including civil litigation, family law, and estate matters.</p>
          <p>We pride ourselves on our client-focused approach, ensuring clear communication and strategic legal support to achieve the best possible outcomes for our clients.</p>
        </div>
      </div>
    </section>

    <!-- Services -->
    <section id="services" class="py-24 max-w-7xl mx-auto px-6">
      <h2 class="text-3xl font-bold mb-12">Our Legal Expertise</h2>
      <div class="grid md:grid-cols-3 gap-6">
        <div v-for="cat in (b?.categories || [])" :key="cat" class="p-6 border rounded-xl bg-white shadow-xs">
          <UIcon name="i-lucide-gavel" class="size-8 text-(--brand) mb-4" />
          <h3 class="font-bold text-lg">{{ cat }}</h3>
        </div>
      </div>
    </section>

    <!-- Reviews -->
    <section id="reviews" class="py-24 bg-gray-50">
      <div class="max-w-5xl mx-auto px-6">
        <h2 class="text-3xl font-bold mb-12">Selected Reviews</h2>
        <div class="grid md:grid-cols-2 gap-6">
          <div v-for="review in (b?.user_reviews || []).slice(0, 4)" :key="review.review_id" class="p-6 bg-white rounded-lg border shadow-sm">
            <div class="flex items-center gap-4 mb-4">
              <UAvatar :src="review.ProfilePicture" :alt="review.Name" />
              <div>
                <p class="font-bold">{{ review.Name }}</p>
                <div class="flex text-yellow-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4" />
                </div>
              </div>
            </div>
            <p class="text-gray-600 line-clamp-4">{{ review.Description }}</p>
          </div>
        </div>
      </div>
    </section>

    <!-- Contact -->
    <section id="contact" class="py-24 max-w-5xl mx-auto px-6">
      <h2 class="text-3xl font-bold mb-12">Get In Touch</h2>
      <div class="grid md:grid-cols-2 gap-12">
        <div>
          <h3 class="font-bold text-xl mb-4">Contact Information</h3>
          <p class="mb-2"><strong>Address:</strong> {{ address }}</p>
          <p class="mb-2"><strong>Phone:</strong> {{ b?.phone }}</p>
          <div class="mt-8 p-4 bg-gray-100 rounded-lg">
            <p class="text-sm">Office Hours: Mon-Sat, 9 AM - 6 PM</p>
          </div>
        </div>
        
        <form @submit.prevent="submitForm" class="space-y-4">
          <input type="hidden" name="website" tabindex="-1" autocomplete="off" aria-hidden="true" v-model="contactForm.message">
          <label class="block">
            <span class="text-sm font-medium">Name</span>
            <input v-model="contactForm.name" required class="w-full p-3 border rounded-md" />
          </label>
          <label class="block">
            <span class="text-sm font-medium">Email</span>
            <input v-model="contactForm.email" type="email" required class="w-full p-3 border rounded-md" />
          </label>
          <label class="block">
            <span class="text-sm font-medium">Message</span>
            <textarea v-model="contactForm.message" required class="w-full p-3 border rounded-md" rows="4"></textarea>
          </label>
          <UButton type="submit" size="lg" class="w-full bg-(--brand)">Send Message</UButton>
          <p v-if="formStatus === 'success'" class="text-sm text-green-600 text-center">Your email app should have opened.</p>
        </form>
      </div>
    </section>

    <!-- Footer -->
    <footer class="py-12 bg-gray-900 text-white text-center text-sm">
      <p class="mb-4">&copy; {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.</p>
      <p>{{ address }} | {{ b?.phone }}</p>
    </footer>

    <!-- Mobile Sticky Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 p-4 bg-white border-t flex gap-4 pb-[env(safe-area-inset-bottom)] z-40">
      <UButton href="tel:+923061336270" class="flex-1 justify-center bg-(--brand)">Call</UButton>
      <UButton href="#contact" class="flex-1 justify-center bg-gray-800">Enquire</UButton>
    </div>
  </div>
</template>

<style>
/* Responsive fix */
html { scroll-behavior: smooth; }
@media (max-width: 320px) { body { overflow-x: hidden; } }
</style>
