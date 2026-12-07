<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: b } = await useFetch('/api/info.json', {
  default: () => null
})

useSeoMeta({
  title: computed(() => `${b.value?.title || 'Dental Clinic'} | Dental Clinic in ${b.value?.complete_address?.city || 'Karachi'}`),
  description: computed(() => `Visit ${b.value?.title || 'our dental clinic'} in ${b.value?.complete_address?.city || 'Karachi'}. Professional dental care and orthodontics. Rating: ${b.value?.review_rating || 5}/5.`),
  ogTitle: computed(() => b.value?.title),
  ogDescription: computed(() => b.value?.description || 'Professional dental care and orthodontics services.'),
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: computed(() => b.value?.title),
  twitterDescription: computed(() => b.value?.description || 'Professional dental care and orthodontics services.')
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

const isMobileMenuOpen = ref(false)
const todayHours = ref<string | null>(null)

function cleanString(value: unknown): string {
  return typeof value === 'string' ? value.trim().replace(/\s+/g, ' ') : ''
}

const businessName = computed(() => cleanString(b.value?.title) || 'Dental Clinic')
const phone = computed(() => cleanString(b.value?.phone))

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  const today = days[new Date().getDay()]
  const hours = b.value?.open_hours?.[today]
  if (Array.isArray(hours) && hours.length > 0) {
    todayHours.value = hours[0]
  }
})
</script>

<template>
  <div class="min-h-dvh bg-white text-gray-900" style="--brand: #0891b2; --brand-dark: #075985; --brand-soft: #f0f9ff; --brand-ink: #075985;">
    <header class="sticky top-0 z-50 bg-white border-b border-gray-100">
      <nav class="mx-auto flex max-w-7xl items-center justify-between p-4" aria-label="Global">
        <div class="font-bold text-lg text-gray-950">{{ businessName }}</div>
        <div class="hidden md:flex gap-8 text-sm font-medium">
          <a href="#about" class="hover:text-(--brand)">About</a>
          <a href="#services" class="hover:text-(--brand)">Services</a>
          <a href="#reviews" class="hover:text-(--brand)">Reviews</a>
          <a href="#contact" class="hover:text-(--brand)">Contact</a>
        </div>
        <UButton v-if="phone" :to="`tel:${phone}`" class="bg-(--brand) hover:bg-(--brand-dark) text-white rounded-full">Call Now</UButton>
      </nav>
    </header>

    <main id="main-content" class="scroll-smooth">
      <section id="hero" class="relative py-20 px-4 text-center">
        <h1 class="text-4xl md:text-6xl font-extrabold text-gray-950 mb-6 text-balance">{{ businessName }}</h1>
        <p class="text-xl text-gray-600 mb-8 max-w-2xl mx-auto">Providing high-quality dental surgery and orthodontic care in {{ b?.complete_address?.city || 'Karachi' }}.</p>
        <div class="flex flex-col sm:flex-row justify-center gap-4">
          <UButton to="#contact" class="px-8 py-3 bg-(--brand) hover:bg-(--brand-dark) text-white rounded-lg">Book Appointment</UButton>
        </div>
      </section>

      <section id="about" class="py-20 bg-(--brand-soft)">
        <div class="mx-auto max-w-4xl px-4 text-center">
          <h2 class="text-3xl font-bold mb-6">About Our Practice</h2>
          <p class="text-lg text-gray-700 leading-relaxed">
            We are dedicated to providing excellent dental care and orthodontic solutions. Our team focuses on patient honesty, talented surgical procedures, and comfortable treatment plans for all ages.
          </p>
        </div>
      </section>

      <section id="reviews" class="py-20 px-4">
        <div class="mx-auto max-w-5xl">
          <h2 class="text-3xl font-bold text-center mb-12">Selected Reviews</h2>
          <div class="grid md:grid-cols-2 gap-6">
            <div v-for="review in (b?.user_reviews || []).slice(0, 4)" :key="review.review_id" class="p-6 border rounded-xl bg-white shadow-sm">
              <div class="flex items-center gap-4 mb-4">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="md" />
                <div>
                  <p class="font-semibold">{{ review.Name }}</p>
                  <p class="text-sm text-gray-500">{{ review.When }}</p>
                </div>
              </div>
              <p class="text-gray-700">{{ review.text_original || review.Description }}</p>
            </div>
          </div>
        </div>
      </section>

      <section id="contact" class="py-20 bg-gray-50">
        <div class="mx-auto max-w-6xl px-4 grid md:grid-cols-2 gap-12">
          <div>
            <h2 class="text-3xl font-bold mb-6">Contact Us</h2>
            <p class="mb-8">Reach out for enquiries or to schedule your visit.</p>
            <div class="space-y-4">
              <p v-if="phone"><strong>Phone:</strong> {{ phone }}</p>
              <p v-if="b?.complete_address"><strong>Address:</strong> {{ b.complete_address.street }}, {{ b.complete_address.city }}</p>
              <p v-if="todayHours"><strong>Today's Hours:</strong> {{ todayHours }}</p>
            </div>
          </div>
          <div class="bg-white p-8 rounded-xl border">
            <form action="#" method="POST" class="space-y-4">
              <input type="hidden" name="website" tabindex="-1" autocomplete="off" aria-hidden="true" class="hidden">
              <div>
                <label for="name" class="block text-sm font-medium mb-1">Name</label>
                <input id="name" name="name" required class="w-full p-2 border rounded-md" />
              </div>
              <div>
                <label for="email" class="block text-sm font-medium mb-1">Email</label>
                <input id="email" name="email" type="email" required class="w-full p-2 border rounded-md" />
              </div>
              <div>
                <label for="message" class="block text-sm font-medium mb-1">Message</label>
                <textarea id="message" name="message" required rows="4" class="w-full p-2 border rounded-md"></textarea>
              </div>
              <button type="submit" class="w-full py-2 bg-(--brand) text-white rounded-md hover:bg-(--brand-dark)">Send via Email</button>
              <p class="text-xs text-gray-500 text-center">This form opens your email app with your message ready to send.</p>
            </form>
          </div>
        </div>
      </section>
    </main>

    <footer class="py-10 text-center border-t text-sm text-gray-600">
      <p>&copy; {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.</p>
    </footer>

    <div v-if="phone" class="md:hidden fixed bottom-0 left-0 right-0 p-4 bg-white border-t flex gap-4 pb-[env(safe-area-inset-bottom)]">
      <UButton :to="`tel:${phone}`" class="flex-1 justify-center bg-(--brand) text-white">Call Now</UButton>
      <UButton to="#contact" class="flex-1 justify-center bg-gray-100 text-gray-900">Message</UButton>
    </div>
  </div>
</template>

<style>
.scroll-smooth {
  scroll-behavior: smooth;
}
</style>
