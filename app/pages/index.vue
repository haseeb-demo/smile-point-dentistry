<script setup lang="ts">
definePageMeta({ colorMode: 'light' })

const { data: b } = await useFetch('/api/info.json', { default: () => null })

const navOpen = ref(false)
const form = reactive({ name: '', email: '', phone: '', message: '', website: '' })
const status = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

const cleanedAddress = computed(() => {
  const addr = b.value?.complete_address
  if (!addr) return b.value?.address || ''
  return [addr.street, addr.borough, addr.city, addr.postal_code].filter(Boolean).join(', ')
})

const getDayName = (index: number) => ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday'][index]

const isToday = (day: string) => {
  if (process.server) return false
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  return days[new Date().getDay()] === day
}

const sendEmail = () => {
  if (form.website) return // Honeypot
  if (!form.name || !form.email || !form.message) {
    status.value = 'error'
    return
  }
  const mailto = `mailto:${b.value?.emails?.[0] || 'info@smilepoint.com'}?subject=${encodeURIComponent(`Enquiry from ${form.name}`)}&body=${encodeURIComponent(`Name: ${form.name}\nEmail: ${form.email}\nPhone: ${form.phone}\n\nMessage:\n${form.message}`)}`
  window.location.href = mailto
  status.value = 'success'
}

useSeoMeta({
  title: `${b.value?.title || 'Smile Point Dentistry'} | Dental Clinic in Karachi`,
  description: `Professional and caring dental care in Karachi. Services include cosmetic procedures, restorative dentistry, and dental checkups. Trusted by patients for professional and ethical care.`,
  ogTitle: b.value?.title,
  ogDescription: 'Professional and ethical dental services in Karachi.',
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

useSchemaOrg([
  defineLocalBusiness({
    name: b.value?.title,
    address: { addressLocality: b.value?.complete_address?.city, streetAddress: b.value?.complete_address?.street },
    telephone: b.value?.phone
  })
])
</script>

<template>
  <div class="min-h-dvh bg-white text-slate-900" style="--brand: #0f766e; --brand-dark: #115e59; --brand-soft: #f0fdfa; --brand-ink: #0f766e;">
    <a href="#main" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 bg-white text-(--brand)">Skip to content</a>

    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-sm border-b border-slate-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <span class="text-xl font-bold tracking-tight">{{ b?.title }}</span>
        
        <div class="hidden md:flex gap-8">
          <a v-for="link in ['About', 'Reviews', 'Contact']" :key="link" :href="`#${link.toLowerCase()}`" class="text-sm font-medium hover:text-(--brand)">{{ link }}</a>
        </div>

        <UButton :to="`tel:${b?.phone}`" icon="i-lucide-phone" variant="outline" class="hidden md:flex">{{ b?.phone }}</UButton>
        <button class="md:hidden" @click="navOpen = !navOpen" aria-label="Menu" aria-expanded="navOpen">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>
    </header>

    <main id="main" class="scroll-mt-20">
      <section class="py-20 px-4 sm:px-6 lg:px-8 bg-(--brand-soft)">
        <div class="max-w-4xl mx-auto text-center">
          <UBadge variant="soft" color="teal" class="mb-4">{{ b?.category }}</UBadge>
          <h1 class="text-5xl md:text-6xl font-extrabold tracking-tight mb-6 text-balance">Professional & Ethical Dental Care</h1>
          <p class="text-xl text-slate-600 mb-8 max-w-2xl mx-auto">Experience expert dental treatments in a professional and caring environment in Karachi.</p>
          <div class="flex gap-4 justify-center">
            <UButton size="xl" href="#contact" class="bg-(--brand)">Book an Appointment</UButton>
            <UButton size="xl" variant="ghost" :href="b?.link" target="_blank">Get Directions</UButton>
          </div>
        </div>
      </section>

      <section id="about" class="py-20 max-w-7xl mx-auto px-4">
        <h2 class="text-3xl font-bold mb-8">About Us</h2>
        <p class="text-lg text-slate-600 leading-relaxed max-w-3xl">Smile Point Dentistry is a professional dental clinic located in Badar Commercial Area, Karachi. Our dedicated team of dentists is committed to providing ethical, thorough, and gentle care, focusing on restorative healing and quality treatments for all our patients.</p>
      </section>

      <section id="reviews" class="py-20 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4">
          <h2 class="text-3xl font-bold mb-12">Selected Reviews</h2>
          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="review in b?.user_reviews?.slice(0, 6)" :key="review.review_id" class="bg-white p-6 rounded-xl border border-slate-100 shadow-sm">
              <div class="flex items-center gap-4 mb-4">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" />
                <div>
                  <div class="font-bold">{{ review.Name }}</div>
                  <div class="flex text-amber-400">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" :class="i <= review.Rating ? 'fill-current' : ''" />
                  </div>
                </div>
              </div>
              <p class="text-slate-600 text-sm line-clamp-4">{{ review.text_original }}</p>
            </div>
          </div>
        </div>
      </section>

      <section id="contact" class="py-20 max-w-7xl mx-auto px-4 grid md:grid-cols-2 gap-16">
        <div>
          <h2 class="text-3xl font-bold mb-8">Get In Touch</h2>
          <div class="space-y-6">
            <div class="flex items-start gap-4">
              <UIcon name="i-lucide-map-pin" class="text-(--brand) mt-1" />
              <p>{{ cleanedAddress }}</p>
            </div>
            <div class="flex items-center gap-4">
              <UIcon name="i-lucide-phone" class="text-(--brand)" />
              <a :href="`tel:${b?.phone}`" class="hover:text-(--brand)">{{ b?.phone }}</a>
            </div>
          </div>
        </div>
        
        <form @submit.prevent="sendEmail" class="bg-white p-8 rounded-2xl border border-slate-100 shadow-lg">
          <div class="mb-4">
            <label class="block text-sm font-medium mb-1">Name</label>
            <input v-model="form.name" required class="w-full p-3 border border-slate-200 rounded-lg" />
          </div>
          <div class="mb-4">
            <label class="block text-sm font-medium mb-1">Email</label>
            <input v-model="form.email" type="email" required class="w-full p-3 border border-slate-200 rounded-lg" />
          </div>
          <div class="mb-4 hidden">
            <input v-model="form.website" tabindex="-1" aria-hidden="true" />
          </div>
          <div class="mb-4">
            <label class="block text-sm font-medium mb-1">Message</label>
            <textarea v-model="form.message" required rows="4" class="w-full p-3 border border-slate-200 rounded-lg" />
          </div>
          <button type="submit" class="w-full py-3 bg-(--brand) text-white font-bold rounded-lg hover:bg-(--brand-dark)">Send Enquiry</button>
          <p class="text-xs text-slate-500 mt-4 text-center">This form opens your email app with your message ready to send.</p>
        </form>
      </section>
    </main>

    <footer class="py-12 bg-slate-900 text-slate-400 px-4">
      <div class="max-w-7xl mx-auto text-center">
        <p class="font-bold text-white mb-2">{{ b?.title }}</p>
        <p class="text-sm">&copy; {{ new Date().getFullYear() }} All rights reserved.</p>
      </div>
    </footer>

    <div class="md:hidden fixed bottom-0 w-full bg-white border-t border-slate-200 p-4 flex gap-4 pb-[env(safe-area-inset-bottom)]">
      <UButton :to="`tel:${b?.phone}`" class="grow bg-(--brand)">Call</UButton>
      <UButton :to="b?.link" target="_blank" class="grow" variant="outline">Directions</UButton>
    </div>
  </div>
</template>
