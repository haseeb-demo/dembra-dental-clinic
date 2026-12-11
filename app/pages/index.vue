<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

// --- Embedded Business Data & Single Source of Truth ---
const embeddedData = {
  "longitude": 67.0341547,
  "input_id": "8656dd96-a306-404d-8d8d-890c8711178d",
  "link": "https://www.google.com/maps/place/Dembra+Dental+Clinic/data=!4m7!3m6!1s0x3eb33d0a51819e2f:0xb6dc61702c0088a8!8m2!3d24.8362637!4d67.0341547!16s%2Fg%2F11fk4dqw73!19sChIJL56BUQo9sz4RqIgALHBh3LY?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMi4wIJJjKgBIAVAD&rclk=1",
  "cid": "13176513744181692584",
  "title": "Dembra Dental Clinic",
  "categories": [
    "Dental clinic",
    "Dental hygienist",
    "Dental insurance agency",
    "Dental radiology",
    "Dentist",
    "Health consultant",
    "Medical Center",
    "Pediatric dentist"
  ],
  "category": "Dental clinic",
  "address": "03332410839 .Suite.E44,Glass Tower Shoping Mall,Near Teen Talwar،, Clifton, Karachi, 75600, Pakistan",
  "open_hours": {
    "Friday": ["Open 24 hours"],
    "Monday": ["Open 24 hours"],
    "Saturday": ["Open 24 hours"],
    "Sunday": ["2\u202fAM\u201310\u202fPM"],
    "Thursday": ["Open 24 hours"],
    "Tuesday": ["Open 24 hours"],
    "Wednesday": ["Open 24 hours"]
  },
  "popular_times": {},
  "web_site": "",
  "phone": "+92 333 2410839",
  "plus_code": "R2PM+GM Clifton, Karachi, Pakistan",
  "review_count": 4,
  "review_rating": 4.5,
  "reviews_per_rating": {
    "1": 0,
    "2": 0,
    "3": 0,
    "4": 2,
    "5": 2
  },
  "latitude": 24.8362637,
  "longtitude": 67.0341547,
  "status": "",
  "description": "",
  "reviews_link": "",
  "thumbnail": "https://lh3.googleusercontent.com/grass-cs/AABkmLfFDMxXTOruWR-6wDJGYaRcQoJC6kR_kVHuY9x5Ts5OQr_HtIqJRYMqj2vOyTImgykqlCp3Tw0NTXTrnF0xYFNsyVQeTkstpGPjWbalM9Ffe6yTl8Djl9DYv7cPd2PZKRWb_9bB=w426-h240-k-no",
  "timezone": "Asia/Karachi",
  "price_range": "",
  "data_id": "0x3eb33d0a51819e2f:0xb6dc61702c0088a8",
  "street_view_url": "",
  "place_id": "ChIJL56BUQo9sz4RqIgALHBh3LY",
  "images": [],
  "reservations": null,
  "order_online": null,
  "menu": {
    "link": "",
    "source": ""
  },
  "complete_address": {
    "borough": "Block 8 Clifton",
    "street": "Suite E44, Glass Tower Shopping Mall, Near Teen Talwar",
    "city": "Karachi",
    "postal_code": "75600",
    "state": "Sindh",
    "country": "PK"
  },
  "credit_cards_accepted": null,
  "about": null,
  "user_reviews": [
    {
      "Name": "DR.KISHORE KUMAR UTRADI",
      "ProfilePicture": "https://lh3.googleusercontent.com/a-/ALV-UjWLFpzUY8LLA3sgWwIK2_Um0BumluH9QyomGz_TZ5i9K39hG0dT=s120-c-rp-mo-ba12-br100",
      "Rating": 4,
      "Description": "Dr.Naresh having deep expertise in his profession and nice way to deal with patients.",
      "Images": null,
      "When": "3 months ago",
      "review_id": "Ci9DQUlRQUNvZENodHljRjlvT2pCb1dsVlFlVUpCWmxkRGNXcHFVRXRrZFRscFRVRRAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 4,
      "author_url": "https://www.google.com/maps/contrib/106165133907663255565/reviews?hl=en-US",
      "posted_at_unix_micros": 1787042334647913,
      "updated_at_unix_micros": 1787042334647913,
      "language": "en",
      "translated_lang": "",
      "text_original": "Dr.Naresh having deep expertise in his profession and nice way to deal with patients.",
      "text_translated": "",
      "published_at": "2026-08-18T08:38:54.647913Z"
    },
    {
      "Name": "Amna Malik",
      "ProfilePicture": "https://lh3.googleusercontent.com/a/ACg8ocIRndIa2FPWe5VW_R6OTJ0K3kCzW9xANKlVS5SH4698FAJ3DA=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "He is very good doctors and always active. Whenever you're in pain, you can contact him. They do excellent work. Their clinic is very clean, and both the staff and doctors are very cooperative.",
      "Images": null,
      "When": "a year ago",
      "review_id": "ChdDSUhNMG9nS0VLV2M2SXVJMElXV25nRRAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/106064248898650995675/reviews?hl=en-US",
      "posted_at_unix_micros": 1747080700869352,
      "updated_at_unix_micros": 1747080700869352,
      "language": "en",
      "translated_lang": "",
      "text_original": "He is very good doctors and always active. Whenever you're in pain, you can contact him. They do excellent work. Their clinic is very clean, and both the staff and doctors are very cooperative.",
      "text_translated": "",
      "published_at": "2025-05-12T20:11:40.869352Z"
    },
    {
      "Name": "Rameez (Creative Manager)",
      "ProfilePicture": "https://lh3.googleusercontent.com/a-/ALV-UjUB1ddzJ1vLs7XjFEPIeHvXU5xVIkdcTfRxiLz4208mnKSh1VTp=s120-c-rp-mo-ba12-br100",
      "Rating": 5,
      "Description": "Best Ever",
      "Images": null,
      "When": "4 years ago",
      "review_id": "ChdDSUhNMG9nS0VJQ0FnSUNPcjRicjVBRRAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/113493988864431714142/reviews?hl=en-US",
      "posted_at_unix_micros": 1655965155786755,
      "updated_at_unix_micros": 1655965155786755,
      "language": "en",
      "translated_lang": "",
      "text_original": "Best Ever",
      "text_translated": "",
      "published_at": "2022-06-23T06:19:15.786755Z"
    },
    {
      "Name": "Ossama Muhammad",
      "ProfilePicture": "https://lh3.googleusercontent.com/a-/ALV-UjU9hcOyjowI2dQb7WRS383LW5yLx2fyV70VhJeztltTqRh5wBdf=s120-c-rp-mo-ba12-br100",
      "Rating": 4,
      "Description": "",
      "Images": null,
      "When": "7 years ago",
      "review_id": "ChZDSUhNMG9nS0VJQ0FnSUNZMG8teWFBEAE",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 4,
      "author_url": "https://www.google.com/maps/contrib/112229833665586583877/reviews?hl=en-US",
      "posted_at_unix_micros": 1554814960383760,
      "updated_at_unix_micros": 1554814966981056,
      "language": "",
      "translated_lang": "",
      "text_original": "",
      "text_translated": "",
      "published_at": "2019-04-09T13:02:40.38376Z"
    }
  ],
  "user_reviews_extended": null,
  "emails": null
}

const { data: liveData } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => liveData.value || embeddedData)

// --- Defensive Data Helpers ---
function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const res = val.trim().replace(/\s+/g, ' ')
  if (!res || res.toLowerCase() === 'n/a') return ''
  return res
}

function safeArray<T = unknown>(val: unknown): T[] {
  return Array.isArray(val) ? (val as T[]) : []
}

function safeNumber(val: unknown): number | null {
  if (val === null || val === undefined || val === '') return null
  const num = Number(val)
  return Number.isFinite(num) ? num : null
}

// --- Derived Business Information ---
const businessTitle = computed(() => cleanString(b.value?.title) || 'Dembra Dental Clinic')
const businessCategory = computed(() => cleanString(b.value?.category) || 'Dental Clinic')
const rawPhone = computed(() => cleanString(b.value?.phone) || '+92 333 2410839')
const phoneTelHref = computed(() => `tel:${rawPhone.value.replace(/[^\d+]/g, '')}`)

const formattedAddress = computed(() => {
  const comp = b.value?.complete_address
  const parts = [
    cleanString(comp?.street) || 'Suite E44, Glass Tower Shopping Mall, Near Teen Talwar',
    cleanString(comp?.borough) || 'Block 8 Clifton',
    cleanString(comp?.city) || 'Karachi',
    cleanString(comp?.postal_code) || '75600',
    cleanString(comp?.country) === 'PK' ? 'Pakistan' : cleanString(comp?.country)
  ].filter(Boolean)
  if (parts.length) return parts.join(', ')
  return cleanString(b.value?.address) || 'Glass Tower Shopping Mall, Near Teen Talwar, Clifton, Karachi, Pakistan'
})

const mapsUrl = computed(() => {
  const directLink = cleanString(b.value?.link)
  if (directLink && (directLink.startsWith('http://') || directLink.startsWith('https://'))) {
    return directLink
  }
  const lat = safeNumber(b.value?.latitude)
  const lng = safeNumber(b.value?.longitude) ?? safeNumber(b.value?.longtitude)
  if (lat !== null && lng !== null) {
    return `https://www.google.com/maps/search/?api=1&query=${lat},${lng}`
  }
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(businessTitle.value + ' ' + formattedAddress.value)}`
})

const mapIframeUrl = computed(() => {
  const lat = safeNumber(b.value?.latitude) ?? 24.8362637
  const lng = safeNumber(b.value?.longitude) ?? safeNumber(b.value?.longtitude) ?? 67.0341547
  return `https://maps.google.com/maps?q=${lat},${lng}&hl=en&z=16&output=embed`
})

const ratingValue = computed(() => safeNumber(b.value?.review_rating) ?? 4.5)
const totalReviewsCount = computed(() => safeNumber(b.value?.review_count) ?? 4)

const filteredReviews = computed(() => {
  const rawList = safeArray<Record<string, any>>(b.value?.user_reviews)
  return rawList
    .map(r => {
      const text = cleanString(r?.text_original) || cleanString(r?.text_translated) || cleanString(r?.Description)
      const name = cleanString(r?.Name) || 'Patient'
      const rating = safeNumber(r?.Rating) ?? safeNumber(r?.rating_float) ?? 5
      const profilePic = cleanString(r?.ProfilePicture)
      const dateStr = cleanString(r?.published_at) ? new Date(r.published_at).toLocaleDateString('en-US', { year: 'numeric', month: 'short', day: 'numeric' }) : cleanString(r?.When) || 'Verified Patient'
      return {
        id: cleanString(r?.review_id) || Math.random().toString(),
        name,
        text,
        rating,
        profilePic,
        dateStr
      }
    })
    .filter(r => r.text.length > 0)
    .slice(0, 6)
})

// --- Illustrative Stock Imagery Fallbacks ---
const heroStockImg = 'https://images.unsplash.com/photo-1629909613654-28e377c37b09?q=80&w=1200&auto=format&fit=crop'
const clinicStockImg = 'https://images.unsplash.com/photo-1588776814546-1ffcf47267a5?q=80&w=1200&auto=format&fit=crop'
const equipmentStockImg = 'https://images.unsplash.com/photo-1598256989800-fe5f95da9787?q=80&w=1200&auto=format&fit=crop'
const smileStockImg = 'https://images.unsplash.com/photo-1606811841689-23dfddce3e95?q=80&w=1200&auto=format&fit=crop'

const galleryImages = [
  { url: heroStockImg, title: 'Modern Operatory Chair', desc: 'State-of-the-art dental treatment suite' },
  { url: clinicStockImg, title: 'Patient Consultation', desc: 'Gentle, attentive clinical consultation' },
  { url: equipmentStockImg, title: 'Sterile & Digital Tools', desc: 'Advanced diagnostic equipment & strict sterilization' },
  { url: smileStockImg, title: 'Comprehensive Care', desc: 'Dedicated to your healthy, radiant smile' }
]

function handleImgError(e: Event) {
  const target = e.target as HTMLImageElement
  if (target) {
    target.style.display = 'none'
  }
}

// --- Dynamic Today's Opening Hours ---
const todayWeekday = ref<string | null>(null)

onMounted(() => {
  try {
    const dayNames = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    const now = new Date()
    const options: Intl.DateTimeFormatOptions = { timeZone: 'Asia/Karachi', weekday: 'long' }
    const dayInKarachi = new Intl.DateTimeFormat('en-US', options).format(now)
    todayWeekday.value = dayInKarachi || dayNames[now.getDay()]
  } catch {
    todayWeekday.value = null
  }
})

const openHoursMap = computed(() => {
  const raw = b.value?.open_hours || {}
  const days = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']
  return days.map(day => {
    const list = safeArray<string>(raw[day])
    const statusText = list.length ? list.join(', ') : 'Contact for Hours'
    return {
      day,
      hours: statusText,
      isToday: todayWeekday.value === day
    }
  })
})

const todayHoursText = computed(() => {
  if (!todayWeekday.value) return 'Open 24 Hours (Mon–Sat) / Sun: 2 AM–10 PM'
  const match = openHoursMap.value.find(d => d.day === todayWeekday.value)
  return match ? `${match.day}: ${match.hours}` : 'Open 24 Hours'
})

// --- Category Offerings ---
const categoriesList = computed(() => {
  const cats = safeArray<string>(b.value?.categories)
  if (cats.length) return cats
  return ['Dental clinic', 'Dental hygienist', 'Dental radiology', 'Pediatric dentist', 'Dentist']
})

const servicesList = [
  {
    title: '24/7 Emergency Dental Care',
    icon: 'i-lucide-activity',
    desc: 'Immediate pain relief, toothache management, trauma care, and emergency procedures available around the clock when you need urgent help.'
  },
  {
    title: 'Dental Radiology & Diagnostics',
    icon: 'i-lucide-scan-line',
    desc: 'Low-radiation digital imaging and comprehensive diagnostic scans to accurately pinpoint oral health issues before treatment begins.'
  },
  {
    title: 'Pediatric Dentistry',
    icon: 'i-lucide-smile',
    desc: 'Gentle, friendly, and patient care specially designed for children, helping young patients feel comfortable while maintaining healthy growing smiles.'
  },
  {
    title: 'Dental Hygiene & Cleaning',
    icon: 'i-lucide-sparkles',
    desc: 'Professional scaling, polishing, fluoride treatments, and preventive care instructions to maintain clean teeth and healthy gums.'
  },
  {
    title: 'General & Restorative Dentistry',
    icon: 'i-lucide-shield-check',
    desc: 'High-quality dental fillings, root canal therapy, crowns, bridges, and tooth restorations performed with precision and patient comfort.'
  },
  {
    title: 'Oral Health Consultation',
    icon: 'i-lucide-clipboard-check',
    desc: 'Detailed clinical evaluation, personalized oral hygiene planning, and clear guidance tailored to your specific dental wellness goals.'
  }
]

// --- Frequently Asked Questions ---
const faqItems = [
  {
    q: 'What are the operating hours at Dembra Dental Clinic?',
    a: 'Dembra Dental Clinic is open 24 hours a day from Monday through Saturday. On Sundays, the clinic operates from 2:00 AM to 10:00 PM. This round-the-clock availability ensures you can access urgent dental care whenever severe tooth pain occurs.'
  },
  {
    q: 'Where is Dembra Dental Clinic located in Karachi?',
    a: 'We are conveniently located in Suite E44, Glass Tower Shopping Mall, Near Teen Talwar, Block 8 Clifton, Karachi, 75600, Pakistan. Our location is easily accessible from all parts of Clifton and main Karachi routes.'
  },
  {
    q: 'Do you offer emergency dental treatments for severe pain?',
    a: 'Yes, round-the-clock emergency care is one of our primary services. As noted by our patients, whenever you experience sudden acute pain, tooth injuries, or dental emergencies, you can contact our clinical team directly.'
  },
  {
    q: 'What specialized dental services are available?',
    a: 'Dembra Dental Clinic provides a full spectrum of oral healthcare including General Dentistry, Dental Hygiene, Dental Radiology (X-rays and diagnostic imaging), Pediatric Dentistry, Health Consultation, and emergency pain relief.'
  },
  {
    q: 'How can I schedule an appointment or contact the clinic?',
    a: 'You can call us directly at +92 333 2410839 or use the contact form on this page to send your details. For immediate assistance or urgent dental pain, calling our phone number provides the fastest response.'
  }
]

// --- Contact Form Logic ---
const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot field
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrorMessage = ref('')
const formFeedbackMessage = ref('')

function validateEmail(emailStr: string): boolean {
  const re = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  return re.test(emailStr)
}

function handleContactSubmit() {
  formErrorMessage.value = ''
  formFeedbackMessage.value = ''

  // Honeypot check
  if (form.value.website.trim() !== '') {
    formStatus.value = 'success'
    formFeedbackMessage.value = 'Your message has been received.'
    return
  }

  const nameClean = cleanString(form.value.name)
  const emailClean = cleanString(form.value.email)
  const phoneClean = cleanString(form.value.phone)
  const messageClean = cleanString(form.value.message)

  if (!nameClean) {
    formErrorMessage.value = 'Please provide your full name.'
    return
  }
  if (nameClean.length > 100) {
    formErrorMessage.value = 'Name must be 100 characters or fewer.'
    return
  }

  if (!emailClean || !validateEmail(emailClean)) {
    formErrorMessage.value = 'Please enter a valid email address.'
    return
  }
  if (emailClean.length > 254) {
    formErrorMessage.value = 'Email address is too long.'
    return
  }

  if (phoneClean && phoneClean.length > 30) {
    formErrorMessage.value = 'Phone number must be 30 characters or fewer.'
    return
  }

  if (!messageClean) {
    formErrorMessage.value = 'Please enter your message or enquiry.'
    return
  }
  if (messageClean.length > 2000) {
    formErrorMessage.value = 'Message must be 2000 characters or fewer.'
    return
  }

  formStatus.value = 'sending'

  // Construct mailto URL
  const subject = `Dental Enquiry from ${nameClean} - Dembra Dental Clinic`
  const bodyText = `Name: ${nameClean}\nEmail: ${emailClean}\nPhone: ${phoneClean || 'Not provided'}\n\nMessage:\n${messageClean}`
  
  const mailtoLink = `mailto:?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(bodyText)}`

  try {
    window.location.href = mailtoLink
    formStatus.value = 'success'
    formFeedbackMessage.value = `Your email app should have opened. If it did not, please call us directly at ${rawPhone.value}.`
  } catch {
    formStatus.value = 'error'
    formErrorMessage.value = `Unable to launch your email client. Please call us directly at ${rawPhone.value}.`
  }
}

// --- Mobile Navigation State ---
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

onMounted(() => {
  window.addEventListener('keydown', handleKeydown)
})

onUnmounted(() => {
  window.removeEventListener('keydown', handleKeydown)
})

// --- SEO & Schema Declarations ---
useSeoMeta({
  title: `${businessTitle.value} | 24/7 Dental Clinic in Clifton, Karachi`,
  description: `Dembra Dental Clinic in Glass Tower Mall, Clifton, Karachi offers 24/7 emergency dental care, dental radiology, pediatric dentistry, and comprehensive oral health services. Call ${rawPhone.value}.`,
  ogTitle: `${businessTitle.value} | 24/7 Dental Clinic in Clifton, Karachi`,
  ogDescription: `Professional, clean, and 24/7 emergency dental care in Clifton, Karachi. Specializing in diagnostics, radiology, pediatric dentistry, and pain relief.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${businessTitle.value} | Dental Clinic Karachi`,
  twitterDescription: `24/7 Dental Care & Emergency Dental Services in Clifton, Karachi.`
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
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
  defineLocalBusiness({
    '@type': 'Dentist',
    name: businessTitle.value,
    description: 'Dembra Dental Clinic provides 24/7 emergency dental care, radiology, pediatric dentistry, hygiene care, and diagnostic dental services in Clifton, Karachi.',
    address: {
      streetAddress: 'Suite E44, Glass Tower Shopping Mall, Near Teen Talwar',
      addressLocality: 'Karachi',
      addressRegion: 'Sindh',
      postalCode: '75600',
      addressCountry: 'PK'
    },
    telephone: rawPhone.value,
    geo: {
      latitude: 24.8362637,
      longitude: 67.0341547
    },
    aggregateRating: {
      ratingValue: ratingValue.value,
      reviewCount: totalReviewsCount.value
    },
    openingHoursSpecification: [
      {
        dayOfWeek: ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday'],
        opens: '00:00',
        closes: '23:59'
      },
      {
        dayOfWeek: ['Sunday'],
        opens: '02:00',
        closes: '22:00'
      }
    ]
  }),
  defineWebPage({
    name: businessTitle.value
  }),
  defineWebSite({
    name: businessTitle.value
  })
])
</script>

<template>
  <div class="min-h-dvh bg-slate-50 text-slate-900 font-sans antialiased selection:bg-teal-100 selection:text-teal-900" style="--brand: #0d9488; --brand-dark: #0f766e; --brand-soft: #ccfbf1; --brand-ink: #115e59;">
    <!-- Skip to Content Accessibility Link -->
    <a 
      href="#main-content" 
      class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-teal-700 focus:text-white focus:rounded-md focus:shadow-lg focus:outline-hidden"
    >
      Skip to main content
    </a>

    <!-- Header & Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-200/80 shadow-xs">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex items-center justify-between h-20">
          
          <!-- Logo & Brand Title -->
          <a href="#hero" class="flex items-center gap-3 group focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:ring-offset-2 rounded-lg">
            <div class="size-11 rounded-xl bg-gradient-to-br from-teal-600 to-teal-800 flex items-center justify-center text-white shadow-md shadow-teal-700/20 group-hover:scale-105 transition-transform">
              <UIcon name="i-lucide-activity" class="size-6 shrink-0" aria-hidden="true" />
            </div>
            <div>
              <span class="block text-xl font-bold tracking-tight text-slate-900 group-hover:text-teal-700 transition-colors">
                {{ businessTitle }}
              </span>
              <span class="block text-xs font-medium text-teal-700 tracking-wide uppercase">
                24/7 Dental Clinic • Clifton, Karachi
              </span>
            </div>
          </a>

          <!-- Desktop Navigation -->
          <nav class="hidden md:flex items-center gap-8" aria-label="Main Navigation">
            <a href="#about" class="text-sm font-medium text-slate-700 hover:text-teal-700 transition-colors focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:ring-offset-2 rounded-md px-1 py-0.5">About Us</a>
            <a href="#services" class="text-sm font-medium text-slate-700 hover:text-teal-700 transition-colors focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:ring-offset-2 rounded-md px-1 py-0.5">Services</a>
            <a href="#why-us" class="text-sm font-medium text-slate-700 hover:text-teal-700 transition-colors focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:ring-offset-2 rounded-md px-1 py-0.5">Why Choose Us</a>
            <a href="#reviews" class="text-sm font-medium text-slate-700 hover:text-teal-700 transition-colors focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:ring-offset-2 rounded-md px-1 py-0.5">Reviews</a>
            <a href="#hours" class="text-sm font-medium text-slate-700 hover:text-teal-700 transition-colors focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:ring-offset-2 rounded-md px-1 py-0.5">Opening Hours</a>
            <a href="#location" class="text-sm font-medium text-slate-700 hover:text-teal-700 transition-colors focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:ring-offset-2 rounded-md px-1 py-0.5">Location</a>
            <a href="#faq" class="text-sm font-medium text-slate-700 hover:text-teal-700 transition-colors focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:ring-offset-2 rounded-md px-1 py-0.5">FAQ</a>
          </nav>

          <!-- Desktop Call CTA -->
          <div class="hidden md:flex items-center gap-3">
            <a 
              :href="phoneTelHref" 
              class="inline-flex items-center gap-2 px-4 py-2.5 rounded-lg text-sm font-semibold bg-teal-600 text-white hover:bg-teal-700 active:bg-teal-800 transition-all shadow-sm shadow-teal-600/20 focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:ring-offset-2"
            >
              <UIcon name="i-lucide-phone-call" class="size-4 shrink-0" aria-hidden="true" />
              <span>Call {{ rawPhone }}</span>
            </a>
          </div>

          <!-- Mobile Menu Button -->
          <button 
            type="button" 
            class="md:hidden p-2.5 text-slate-700 hover:text-teal-700 hover:bg-slate-100 rounded-lg transition-colors focus:outline-hidden focus:ring-2 focus:ring-teal-600"
            :aria-expanded="isMobileMenuOpen"
            aria-controls="mobile-menu"
            aria-label="Toggle navigation menu"
            @click="toggleMobileMenu"
          >
            <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6 shrink-0" aria-hidden="true" />
          </button>

        </div>
      </div>

      <!-- Mobile Navigation Drawer -->
      <div 
        id="mobile-menu"
        v-show="isMobileMenuOpen"
        class="md:hidden border-b border-slate-200 bg-white px-4 pt-2 pb-6 space-y-3 shadow-lg"
      >
        <a href="#about" @click="closeMobileMenu" class="block px-3 py-2.5 rounded-md text-base font-medium text-slate-800 hover:bg-teal-50 hover:text-teal-700 transition-colors">About Us</a>
        <a href="#services" @click="closeMobileMenu" class="block px-3 py-2.5 rounded-md text-base font-medium text-slate-800 hover:bg-teal-50 hover:text-teal-700 transition-colors">Services</a>
        <a href="#why-us" @click="closeMobileMenu" class="block px-3 py-2.5 rounded-md text-base font-medium text-slate-800 hover:bg-teal-50 hover:text-teal-700 transition-colors">Why Choose Us</a>
        <a href="#reviews" @click="closeMobileMenu" class="block px-3 py-2.5 rounded-md text-base font-medium text-slate-800 hover:bg-teal-50 hover:text-teal-700 transition-colors">Patient Reviews</a>
        <a href="#hours" @click="closeMobileMenu" class="block px-3 py-2.5 rounded-md text-base font-medium text-slate-800 hover:bg-teal-50 hover:text-teal-700 transition-colors">Opening Hours</a>
        <a href="#location" @click="closeMobileMenu" class="block px-3 py-2.5 rounded-md text-base font-medium text-slate-800 hover:bg-teal-50 hover:text-teal-700 transition-colors">Clinic Location</a>
        <a href="#faq" @click="closeMobileMenu" class="block px-3 py-2.5 rounded-md text-base font-medium text-slate-800 hover:bg-teal-50 hover:text-teal-700 transition-colors">FAQ</a>
        <a href="#contact" @click="closeMobileMenu" class="block px-3 py-2.5 rounded-md text-base font-medium text-slate-800 hover:bg-teal-50 hover:text-teal-700 transition-colors">Contact Form</a>
        
        <div class="pt-2">
          <a 
            :href="phoneTelHref" 
            class="flex items-center justify-center gap-2 w-full py-3 rounded-lg text-base font-semibold bg-teal-600 text-white hover:bg-teal-700 transition-colors"
          >
            <UIcon name="i-lucide-phone-call" class="size-5 shrink-0" aria-hidden="true" />
            <span>Call {{ rawPhone }}</span>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      
      <!-- HERO SECTION -->
      <section id="hero" class="relative bg-gradient-to-b from-teal-900/5 via-slate-50 to-slate-50 py-16 sm:py-24 lg:py-28 overflow-hidden scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            
            <!-- Left Hero Content -->
            <div class="lg:col-span-7 space-y-6">
              
              <!-- Badge & Rating Summary -->
              <div class="flex flex-wrap items-center gap-3">
                <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full text-xs font-semibold bg-teal-100 text-teal-800 border border-teal-200">
                  <span class="relative flex size-2 shrink-0">
                    <span class="animate-ping absolute inline-flex h-full w-full rounded-full bg-teal-400 opacity-75"></span>
                    <span class="relative inline-flex rounded-full size-2 bg-teal-600"></span>
                  </span>
                  Open 24 Hours For Emergency Dental Care
                </span>
                
                <div class="flex items-center gap-1.5 text-xs font-medium text-slate-600 bg-white px-3 py-1 rounded-full border border-slate-200 shadow-2xs">
                  <span class="text-amber-500 font-bold flex items-center gap-0.5">
                    {{ ratingValue }}
                    <UIcon name="i-lucide-star" class="size-3.5 fill-amber-400 text-amber-400 inline shrink-0" aria-hidden="true" />
                  </span>
                  <span class="text-slate-400">•</span>
                  <span>{{ totalReviewsCount }} Verified Reviews</span>
                </div>
              </div>

              <!-- Main Heading -->
              <h1 class="text-3xl sm:text-4xl lg:text-5xl font-extrabold text-slate-900 tracking-tight text-balance leading-tight">
                24/7 Dental Care &amp; Emergency Dentistry in Clifton, Karachi
              </h1>

              <!-- Hero Paragraph -->
              <p class="text-base sm:text-lg text-slate-600 leading-relaxed max-w-2xl text-pretty">
                Welcome to <strong class="text-slate-800 font-semibold">{{ businessTitle }}</strong>, located in Glass Tower Shopping Mall near Teen Talwar. We deliver compassionate, expert oral healthcare, advanced dental radiology, pediatric dentistry, and instant 24-hour emergency pain relief when you need it most.
              </p>

              <!-- Location & Hours Highlights -->
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 py-2 border-y border-slate-200/80">
                <div class="flex items-start gap-3">
                  <div class="p-2 rounded-lg bg-teal-50 text-teal-700 shrink-0 mt-0.5">
                    <UIcon name="i-lucide-map-pin" class="size-5 shrink-0" aria-hidden="true" />
                  </div>
                  <div>
                    <span class="block text-xs font-semibold uppercase text-slate-400 tracking-wider">Clinic Location</span>
                    <span class="text-sm font-medium text-slate-800">Suite E44, Glass Tower Mall, Clifton</span>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <div class="p-2 rounded-lg bg-teal-50 text-teal-700 shrink-0 mt-0.5">
                    <UIcon name="i-lucide-clock" class="size-5 shrink-0" aria-hidden="true" />
                  </div>
                  <div>
                    <span class="block text-xs font-semibold uppercase text-slate-400 tracking-wider">Today's Schedule</span>
                    <span class="text-sm font-medium text-teal-700">{{ todayHoursText }}</span>
                  </div>
                </div>
              </div>

              <!-- Action Buttons -->
              <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-4 pt-2">
                <a 
                  :href="phoneTelHref"
                  class="inline-flex items-center justify-center gap-2.5 px-6 py-3.5 rounded-xl text-base font-bold bg-teal-600 text-white hover:bg-teal-700 active:bg-teal-800 transition-all shadow-md shadow-teal-700/20 focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:ring-offset-2"
                >
                  <UIcon name="i-lucide-phone-call" class="size-5 shrink-0" aria-hidden="true" />
                  <span>Call Emergency Line: {{ rawPhone }}</span>
                </a>

                <a 
                  href="#contact"
                  class="inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl text-base font-semibold bg-white text-slate-800 border border-slate-300 hover:bg-slate-50 transition-colors focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:ring-offset-2"
                >
                  <UIcon name="i-lucide-calendar" class="size-5 text-slate-500 shrink-0" aria-hidden="true" />
                  <span>Send Enquiry / Book</span>
                </a>
              </div>

              <!-- Trust Attributes -->
              <div class="flex items-center gap-6 text-xs font-medium text-slate-500 pt-1">
                <span class="flex items-center gap-1.5">
                  <UIcon name="i-lucide-check-circle" class="size-4 text-teal-600 shrink-0" aria-hidden="true" />
                  Clean &amp; Hygienic Facility
                </span>
                <span class="flex items-center gap-1.5">
                  <UIcon name="i-lucide-check-circle" class="size-4 text-teal-600 shrink-0" aria-hidden="true" />
                  Deep Professional Expertise
                </span>
              </div>

            </div>

            <!-- Right Hero Visual Card -->
            <div class="lg:col-span-5 relative">
              <div class="relative rounded-2xl overflow-hidden shadow-2xl border border-slate-200/80 bg-white group">
                <img 
                  :src="heroStockImg" 
                  alt="Modern dental operatory room at Dembra Dental Clinic" 
                  width="1200" 
                  height="800" 
                  decoding="async"
                  fetchpriority="high"
                  loading="eager"
                  referrerpolicy="no-referrer"
                  class="w-full h-80 sm:h-96 lg:h-[420px] object-cover group-hover:scale-102 transition-transform duration-500"
                  @error="handleImgError"
                />
                <div class="absolute inset-0 bg-gradient-to-t from-slate-900/80 via-slate-900/20 to-transparent"></div>

                <div class="absolute bottom-0 inset-x-0 p-6 text-white space-y-2">
                  <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-teal-600/90 text-white text-xs font-semibold backdrop-blur-xs">
                    <UIcon name="i-lucide-shield-alert" class="size-3.5 shrink-0" aria-hidden="true" />
                    Always Active For Tooth Pain &amp; Relief
                  </div>
                  <h2 class="text-xl font-bold leading-snug">State-of-the-Art Dental Care in Clifton</h2>
                  <p class="text-xs text-slate-200 line-clamp-2">
                    Equipped for thorough diagnostics, digital radiology, gentle pediatric treatments, and routine dental hygiene.
                  </p>
                </div>
              </div>

              <!-- Floating Patient Review Pill -->
              <div class="hidden sm:flex items-center gap-3 absolute -bottom-6 -left-6 bg-white p-4 rounded-xl shadow-xl border border-slate-200 max-w-sm">
                <div class="size-10 rounded-full bg-teal-100 text-teal-800 font-bold flex items-center justify-center shrink-0">
                  AM
                </div>
                <div>
                  <div class="flex items-center gap-1 text-amber-400 text-xs">
                    <UIcon name="i-lucide-star" class="size-3 fill-amber-400 shrink-0" aria-hidden="true" />
                    <UIcon name="i-lucide-star" class="size-3 fill-amber-400 shrink-0" aria-hidden="true" />
                    <UIcon name="i-lucide-star" class="size-3 fill-amber-400 shrink-0" aria-hidden="true" />
                    <UIcon name="i-lucide-star" class="size-3 fill-amber-400 shrink-0" aria-hidden="true" />
                    <UIcon name="i-lucide-star" class="size-3 fill-amber-400 shrink-0" aria-hidden="true" />
                  </div>
                  <p class="text-xs text-slate-700 font-medium italic mt-0.5 line-clamp-1">
                    "Very clean clinic, both staff and doctors are cooperative..."
                  </p>
                  <span class="text-[10px] text-slate-400">Amna Malik — Verified Patient Review</span>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- HIGHLIGHTS STATS BAR -->
      <section class="bg-white border-y border-slate-200 py-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            
            <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
              <span class="block text-2xl sm:text-3xl font-extrabold text-teal-700">24 / 7</span>
              <span class="text-xs sm:text-sm font-medium text-slate-600 mt-1 block">Emergency Response (Mon–Sat)</span>
            </div>

            <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
              <span class="block text-2xl sm:text-3xl font-extrabold text-teal-700 flex items-center justify-center gap-1">
                {{ ratingValue }}
                <UIcon name="i-lucide-star" class="size-6 fill-amber-400 text-amber-400 shrink-0" aria-hidden="true" />
              </span>
              <span class="text-xs sm:text-sm font-medium text-slate-600 mt-1 block">Patient Rating (4 Reviews)</span>
            </div>

            <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
              <span class="block text-2xl sm:text-3xl font-extrabold text-teal-700">Clifton</span>
              <span class="text-xs sm:text-sm font-medium text-slate-600 mt-1 block">Glass Tower, Karachi</span>
            </div>

            <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
              <span class="block text-2xl sm:text-3xl font-extrabold text-teal-700">Full Scope</span>
              <span class="text-xs sm:text-sm font-medium text-slate-600 mt-1 block">Radiology &amp; Pediatrics</span>
            </div>

          </div>
        </div>
      </section>

      <!-- ABOUT SECTION -->
      <section id="about" class="py-16 sm:py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <!-- Left Image Stack -->
            <div class="lg:col-span-5 space-y-4">
              <div class="rounded-2xl overflow-hidden shadow-lg border border-slate-200 bg-white">
                <img 
                  :src="clinicStockImg" 
                  alt="Attentive dental doctor consultation at Dembra Dental Clinic" 
                  width="800" 
                  height="600" 
                  decoding="async"
                  loading="lazy"
                  referrerpolicy="no-referrer"
                  class="w-full h-72 sm:h-80 object-cover"
                  @error="handleImgError"
                />
              </div>

              <div class="p-5 rounded-xl bg-teal-900 text-white shadow-md space-y-2">
                <div class="flex items-center gap-2 text-teal-300 font-semibold text-sm uppercase tracking-wider">
                  <UIcon name="i-lucide-user-check" class="size-4 shrink-0" aria-hidden="true" />
                  Professional Patient Dealings
                </div>
                <p class="text-xs text-teal-100 leading-relaxed">
                  "Dr. Naresh has deep expertise in his profession and a nice way to deal with patients."
                </p>
                <span class="block text-[11px] text-teal-300 font-medium">— Customer Feedback from Dr. Kishore Kumar Utradi</span>
              </div>
            </div>

            <!-- Right Editorial Content -->
            <div class="lg:col-span-7 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full text-xs font-semibold bg-teal-100 text-teal-800">
                About Our Clinic
              </div>

              <h2 class="text-2xl sm:text-3xl lg:text-4xl font-extrabold text-slate-900 tracking-tight leading-tight">
                Comprehensive, Clean &amp; Active Dental Healthcare in Karachi
              </h2>

              <p class="text-base text-slate-600 leading-relaxed">
                At <strong class="text-slate-900 font-semibold">{{ businessTitle }}</strong>, we understand that dental pain and oral health concerns require swift, professional, and empathetic attention. Situated at Suite E44 in Glass Tower Shopping Mall (near Teen Talwar, Clifton), our clinic provides a peaceful, thoroughly sanitized environment where patients of all ages receive top-tier dental treatments.
              </p>

              <p class="text-base text-slate-600 leading-relaxed">
                Our multi-disciplinary facility spans general dentistry, dental hygiene, digital radiology diagnostics, pediatric dentistry, and health consultations. Operating on a 24-hour schedule for most of the week, our dedicated clinical staff ensures that whether you need routine maintenance or immediate late-night pain intervention, experienced assistance is always available.
              </p>

              <!-- Business Attributes Grid -->
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 pt-4 border-t border-slate-200">
                <div class="flex items-start gap-3">
                  <div class="size-8 rounded-lg bg-teal-100 text-teal-700 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-sparkles" class="size-4 shrink-0" aria-hidden="true" />
                  </div>
                  <div>
                    <h3 class="text-sm font-bold text-slate-900">Sanitized Environment</h3>
                    <p class="text-xs text-slate-500 mt-0.5">Strict hygiene protocols for safe, clean clinical procedures.</p>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <div class="size-8 rounded-lg bg-teal-100 text-teal-700 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-clock" class="size-4 shrink-0" aria-hidden="true" />
                  </div>
                  <div>
                    <h3 class="text-sm font-bold text-slate-900">Always Active Emergency Care</h3>
                    <p class="text-xs text-slate-500 mt-0.5">24-hour availability to address acute toothaches promptly.</p>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <div class="size-8 rounded-lg bg-teal-100 text-teal-700 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-heart-handshake" class="size-4 shrink-0" aria-hidden="true" />
                  </div>
                  <div>
                    <h3 class="text-sm font-bold text-slate-900">Cooperative Staff &amp; Doctors</h3>
                    <p class="text-xs text-slate-500 mt-0.5">Attentive patient care designed to make visits comfortable.</p>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <div class="size-8 rounded-lg bg-teal-100 text-teal-700 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-smile" class="size-4 shrink-0" aria-hidden="true" />
                  </div>
                  <div>
                    <h3 class="text-sm font-bold text-slate-900">Pediatric &amp; Family Care</h3>
                    <p class="text-xs text-slate-500 mt-0.5">Specialized approach to young patients and family dental wellness.</p>
                  </div>
                </div>
              </div>

            </div>

          </div>
        </div>
      </section>

      <!-- SERVICES / OFFERINGS SECTION -->
      <section id="services" class="py-16 sm:py-24 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <span class="inline-flex items-center gap-2 px-3 py-1 rounded-full text-xs font-semibold bg-teal-100 text-teal-800">
              Clinical Specializations
            </span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Our Comprehensive Dental Services
            </h2>
            <p class="text-base text-slate-600">
              Registered under essential healthcare classifications including Dental Clinic, Radiology, Hygienist, and Pediatric Care.
            </p>
          </div>

          <!-- Services Grid -->
          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div 
              v-for="(svc, idx) in servicesList" 
              :key="idx" 
              class="p-8 rounded-2xl bg-slate-50 border border-slate-200/80 hover:border-teal-500/50 hover:shadow-lg transition-all duration-300 flex flex-col justify-between group"
            >
              <div class="space-y-4">
                <div class="size-12 rounded-xl bg-teal-100 text-teal-800 flex items-center justify-center group-hover:bg-teal-600 group-hover:text-white transition-colors">
                  <UIcon :name="svc.icon" class="size-6 shrink-0" aria-hidden="true" />
                </div>
                <h3 class="text-xl font-bold text-slate-900 group-hover:text-teal-700 transition-colors">
                  {{ svc.title }}
                </h3>
                <p class="text-sm text-slate-600 leading-relaxed">
                  {{ svc.desc }}
                </p>
              </div>

              <div class="pt-6 mt-6 border-t border-slate-200/60 flex items-center justify-between text-xs font-semibold text-teal-700">
                <span>Available at Clifton Clinic</span>
                <UIcon name="i-lucide-arrow-right" class="size-4 group-hover:translate-x-1 transition-transform shrink-0" aria-hidden="true" />
              </div>
            </div>
          </div>

          <!-- Categories Badge Cloud -->
          <div class="mt-12 p-6 rounded-2xl bg-teal-900 text-white text-center space-y-4">
            <h3 class="text-lg font-bold">Registered Categories &amp; Clinical Focus</h3>
            <div class="flex flex-wrap justify-center gap-2">
              <span 
                v-for="(cat, cIdx) in categoriesList" 
                :key="cIdx"
                class="px-3.5 py-1.5 rounded-lg text-xs font-medium bg-teal-800 text-teal-100 border border-teal-700"
              >
                {{ cat }}
              </span>
            </div>
          </div>

        </div>
      </section>

      <!-- GALLERY SECTION -->
      <section id="gallery" class="py-16 sm:py-24 bg-slate-50 border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-2xl mx-auto space-y-3 mb-12">
            <span class="inline-flex items-center gap-2 px-3 py-1 rounded-full text-xs font-semibold bg-teal-100 text-teal-800">
              Clinic Atmosphere
            </span>
            <h2 class="text-3xl font-extrabold text-slate-900 tracking-tight">
              Clinical Care Environment
            </h2>
            <p class="text-sm text-slate-600">
              A look into modern, clean dental treatment facilities focused on safety and precision.
            </p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6">
            <div 
              v-for="(item, gIdx) in galleryImages" 
              :key="gIdx"
              class="group relative rounded-xl overflow-hidden shadow-md bg-slate-200 aspect-4/3"
            >
              <img 
                :src="item.url" 
                :alt="item.title"
                width="600"
                height="450"
                decoding="async"
                loading="lazy"
                referrerpolicy="no-referrer"
                class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500"
                @error="handleImgError"
              />
              <div class="absolute inset-0 bg-gradient-to-t from-slate-900/80 via-slate-900/20 to-transparent opacity-90 group-hover:opacity-100 transition-opacity"></div>
              <div class="absolute bottom-0 inset-x-0 p-4 text-white">
                <span class="block text-sm font-bold">{{ item.title }}</span>
                <span class="block text-xs text-slate-300 mt-0.5">{{ item.desc }}</span>
              </div>
            </div>
          </div>

        </div>
      </section>

      <!-- WHY CHOOSE US -->
      <section id="why-us" class="py-16 sm:py-24 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <span class="inline-flex items-center gap-2 px-3 py-1 rounded-full text-xs font-semibold bg-teal-100 text-teal-800">
              Patient Satisfaction
            </span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Why Patients Trust Dembra Dental Clinic
            </h2>
            <p class="text-base text-slate-600">
              Grounded in verified patient experiences and consistent healthcare standards in Clifton.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            
            <div class="p-8 rounded-2xl bg-slate-50 border border-slate-200 space-y-4">
              <div class="size-12 rounded-xl bg-teal-600 text-white flex items-center justify-center font-bold text-xl">
                01
              </div>
              <h3 class="text-xl font-bold text-slate-900">24/7 Availability &amp; Emergency Readiness</h3>
              <p class="text-sm text-slate-600 leading-relaxed">
                Dental emergencies do not follow regular office hours. Our round-the-clock schedule ensures that acute pain can be treated promptly without waiting days for an appointment.
              </p>
              <div class="text-xs font-medium text-teal-700 flex items-center gap-1.5 pt-2">
                <UIcon name="i-lucide-quote" class="size-4 shrink-0" aria-hidden="true" />
                "Whenever you're in pain, you can contact him."
              </div>
            </div>

            <div class="p-8 rounded-2xl bg-slate-50 border border-slate-200 space-y-4">
              <div class="size-12 rounded-xl bg-teal-600 text-white flex items-center justify-center font-bold text-xl">
                02
              </div>
              <h3 class="text-xl font-bold text-slate-900">Clinical Expertise &amp; Gentle Care</h3>
              <p class="text-sm text-slate-600 leading-relaxed">
                Our practitioners combine deep professional expertise with an approachable, respectful demeanor that reassures nervous patients during complex procedures.
              </p>
              <div class="text-xs font-medium text-teal-700 flex items-center gap-1.5 pt-2">
                <UIcon name="i-lucide-quote" class="size-4 shrink-0" aria-hidden="true" />
                "Deep expertise in his profession and nice way to deal..."
              </div>
            </div>

            <div class="p-8 rounded-2xl bg-slate-50 border border-slate-200 space-y-4">
              <div class="size-12 rounded-xl bg-teal-600 text-white flex items-center justify-center font-bold text-xl">
                03
              </div>
              <h3 class="text-xl font-bold text-slate-900">Clean Clinic &amp; Cooperative Team</h3>
              <p class="text-sm text-slate-600 leading-relaxed">
                Hygiene is paramount in dental surgery. Patients specifically highlight our immaculate, clean facility and the helpful support staff assisting throughout your visit.
              </p>
              <div class="text-xs font-medium text-teal-700 flex items-center gap-1.5 pt-2">
                <UIcon name="i-lucide-quote" class="size-4 shrink-0" aria-hidden="true" />
                "Their clinic is very clean, both staff and doctors cooperative."
              </div>
            </div>

          </div>

        </div>
      </section>

      <!-- MID-PAGE CTA BAND -->
      <section class="bg-gradient-to-r from-teal-900 via-teal-800 to-slate-900 text-white py-16">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-2xl sm:text-3xl lg:text-4xl font-extrabold tracking-tight text-balance">
            Experiencing Severe Tooth Pain or Need a Checkup?
          </h2>
          <p class="text-teal-100 max-w-2xl mx-auto text-base sm:text-lg">
            Call Dembra Dental Clinic immediately or visit Suite E44, Glass Tower Shopping Mall, Clifton, Karachi.
          </p>
          <div class="flex flex-col sm:flex-row items-center justify-center gap-4 pt-2">
            <a 
              :href="phoneTelHref"
              class="inline-flex items-center gap-2 px-8 py-4 rounded-xl text-base font-bold bg-white text-teal-900 hover:bg-teal-50 transition-colors shadow-lg"
            >
              <UIcon name="i-lucide-phone" class="size-5 shrink-0 text-teal-700" aria-hidden="true" />
              <span>Call {{ rawPhone }}</span>
            </a>
            <a 
              href="#contact"
              class="inline-flex items-center gap-2 px-8 py-4 rounded-xl text-base font-semibold bg-teal-800 text-white border border-teal-600 hover:bg-teal-700 transition-colors"
            >
              <UIcon name="i-lucide-mail" class="size-5 shrink-0" aria-hidden="true" />
              <span>Send Online Enquiry</span>
            </a>
          </div>
        </div>
      </section>

      <!-- REVIEWS SECTION -->
      <section id="reviews" class="py-16 sm:py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start">
            
            <!-- Overall Rating Summary Card -->
            <div class="lg:col-span-4 bg-white p-8 rounded-2xl border border-slate-200 shadow-sm space-y-6">
              <div>
                <span class="inline-flex items-center gap-2 px-3 py-1 rounded-full text-xs font-semibold bg-teal-100 text-teal-800">
                  Patient Reviews
                </span>
                <h2 class="text-2xl font-bold text-slate-900 mt-3">Selected Patient Reviews</h2>
                <p class="text-xs text-slate-500 mt-1">Authentic ratings from Google Maps reviewers.</p>
              </div>

              <div class="flex items-baseline gap-3">
                <span class="text-5xl font-extrabold text-slate-900">{{ ratingValue }}</span>
                <div>
                  <div class="flex items-center gap-1 text-amber-400">
                    <UIcon name="i-lucide-star" class="size-5 fill-amber-400 shrink-0" aria-hidden="true" />
                    <UIcon name="i-lucide-star" class="size-5 fill-amber-400 shrink-0" aria-hidden="true" />
                    <UIcon name="i-lucide-star" class="size-5 fill-amber-400 shrink-0" aria-hidden="true" />
                    <UIcon name="i-lucide-star" class="size-5 fill-amber-400 shrink-0" aria-hidden="true" />
                    <UIcon name="i-lucide-star-half" class="size-5 fill-amber-400 shrink-0" aria-hidden="true" />
                  </div>
                  <span class="text-xs text-slate-500 font-medium mt-1 block">Based on {{ totalReviewsCount }} reviews</span>
                </div>
              </div>

              <!-- Rating Distribution Bars -->
              <div class="space-y-2 border-t border-slate-100 pt-4">
                <div class="flex items-center text-xs gap-3">
                  <span class="w-12 font-medium text-slate-600">5 Stars</span>
                  <div class="flex-1 h-2 bg-slate-100 rounded-full overflow-hidden">
                    <div class="h-full bg-amber-400 w-1/2"></div>
                  </div>
                  <span class="w-6 text-right text-slate-400 font-mono">2</span>
                </div>
                <div class="flex items-center text-xs gap-3">
                  <span class="w-12 font-medium text-slate-600">4 Stars</span>
                  <div class="flex-1 h-2 bg-slate-100 rounded-full overflow-hidden">
                    <div class="h-full bg-amber-400 w-1/2"></div>
                  </div>
                  <span class="w-6 text-right text-slate-400 font-mono">2</span>
                </div>
                <div class="flex items-center text-xs gap-3">
                  <span class="w-12 font-medium text-slate-600">3 Stars</span>
                  <div class="flex-1 h-2 bg-slate-100 rounded-full overflow-hidden">
                    <div class="h-full bg-slate-200 w-0"></div>
                  </div>
                  <span class="w-6 text-right text-slate-400 font-mono">0</span>
                </div>
              </div>

            </div>

            <!-- Review Cards Grid -->
            <div class="lg:col-span-8 grid grid-cols-1 md:grid-cols-2 gap-6">
              <div 
                v-for="rev in filteredReviews" 
                :key="rev.id"
                class="p-6 rounded-2xl bg-white border border-slate-200 shadow-2xs flex flex-col justify-between space-y-4"
              >
                <div class="space-y-3">
                  <!-- Header: Profile & Name -->
                  <div class="flex items-center gap-3">
                    <img 
                      v-if="rev.profilePic"
                      :src="rev.profilePic" 
                      :alt="rev.name"
                      width="40"
                      height="40"
                      decoding="async"
                      loading="lazy"
                      referrerpolicy="no-referrer"
                      class="size-10 rounded-full object-cover border border-slate-200 shrink-0"
                      @error="handleImgError"
                    />
                    <div v-else class="size-10 rounded-full bg-teal-100 text-teal-800 font-bold flex items-center justify-center shrink-0 text-sm">
                      {{ rev.name.charAt(0) }}
                    </div>

                    <div>
                      <h3 class="text-sm font-bold text-slate-900 leading-tight">{{ rev.name }}</h3>
                      <span class="text-[11px] text-slate-400 block">{{ rev.dateStr }}</span>
                    </div>
                  </div>

                  <!-- Rating Stars -->
                  <div class="flex items-center gap-0.5 text-amber-400">
                    <UIcon 
                      v-for="star in 5" 
                      :key="star"
                      name="i-lucide-star"
                      :class="[
                        'size-4 shrink-0',
                        star <= rev.rating ? 'fill-amber-400 text-amber-400' : 'text-slate-200 fill-slate-200'
                      ]"
                      aria-hidden="true"
                    />
                  </div>

                  <!-- Review Body Text -->
                  <p class="text-sm text-slate-700 leading-relaxed italic">
                    "{{ rev.text }}"
                  </p>
                </div>

                <div class="pt-3 border-t border-slate-100 flex items-center gap-1.5 text-[11px] text-slate-400">
                  <UIcon name="i-lucide-check-circle-2" class="size-3.5 text-teal-600 shrink-0" aria-hidden="true" />
                  <span>Verified Google Review</span>
                </div>
              </div>
            </div>

          </div>

        </div>
      </section>

      <!-- OPENING HOURS SECTION -->
      <section id="hours" class="py-16 sm:py-24 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-5 space-y-4">
              <span class="inline-flex items-center gap-2 px-3 py-1 rounded-full text-xs font-semibold bg-teal-100 text-teal-800">
                Clinic Schedule
              </span>
              <h2 class="text-3xl font-extrabold text-slate-900 tracking-tight">
                Operating Hours &amp; Shift Availability
              </h2>
              <p class="text-base text-slate-600 leading-relaxed">
                Dembra Dental Clinic operates on an extended 24-hour schedule six days a week to support emergency care, late-night tooth pain emergencies, and flexible appointments for busy patients.
              </p>
              
              <div class="p-4 rounded-xl bg-amber-50 border border-amber-200 text-amber-900 text-xs space-y-1">
                <span class="font-bold block">Need Emergency Assistance Right Now?</span>
                <p>Call <a :href="phoneTelHref" class="underline font-semibold">{{ rawPhone }}</a> directly for immediate triage and guidance.</p>
              </div>
            </div>

            <!-- Hours Table -->
            <div class="lg:col-span-7 bg-slate-50 p-6 sm:p-8 rounded-2xl border border-slate-200 shadow-xs">
              <h3 class="text-lg font-bold text-slate-900 mb-6 flex items-center justify-between">
                <span>Weekly Schedule</span>
                <span class="text-xs font-normal text-slate-500">Timezone: Asia/Karachi</span>
              </h3>

              <div class="space-y-3">
                <div 
                  v-for="item in openHoursMap" 
                  :key="item.day"
                  :class="[
                    'flex items-center justify-between p-3.5 rounded-xl text-sm font-medium transition-colors',
                    item.isToday 
                      ? 'bg-teal-700 text-white shadow-sm ring-2 ring-teal-600 ring-offset-2' 
                      : 'bg-white text-slate-700 border border-slate-200/80 hover:bg-slate-100/80'
                  ]"
                >
                  <div class="flex items-center gap-2.5">
                    <span :class="['font-bold w-24', item.isToday ? 'text-white' : 'text-slate-900']">{{ item.day }}</span>
                    <span 
                      v-if="item.isToday" 
                      class="px-2 py-0.5 rounded-full text-[10px] font-bold bg-white text-teal-800 uppercase tracking-wider"
                    >
                      Today
                    </span>
                  </div>

                  <span :class="[item.isToday ? 'text-teal-100 font-semibold' : 'text-slate-600']">
                    {{ item.hours }}
                  </span>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- LOCATION & MAP SECTION -->
      <section id="location" class="py-16 sm:py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto space-y-3 mb-12">
            <span class="inline-flex items-center gap-2 px-3 py-1 rounded-full text-xs font-semibold bg-teal-100 text-teal-800">
              Find Our Clinic
            </span>
            <h2 class="text-3xl font-extrabold text-slate-900 tracking-tight">
              Location &amp; Directions in Clifton, Karachi
            </h2>
            <p class="text-base text-slate-600">
              Located inside Glass Tower Shopping Mall, near the Teen Talwar landmark in Clifton Block 8.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-stretch">
            
            <!-- Address Details Sidebar -->
            <div class="lg:col-span-5 bg-white p-8 rounded-2xl border border-slate-200 shadow-sm space-y-6 flex flex-col justify-between">
              
              <div class="space-y-6">
                <div>
                  <span class="text-xs font-bold uppercase tracking-wider text-teal-700 block mb-1">Full Clinic Address</span>
                  <p class="text-base font-semibold text-slate-900 leading-snug">
                    {{ formattedAddress }}
                  </p>
                  <p class="text-xs text-slate-500 mt-2">Plus Code: R2PM+GM Clifton, Karachi, Pakistan</p>
                </div>

                <div class="space-y-3 pt-4 border-t border-slate-100">
                  <div class="flex items-center gap-3 text-sm text-slate-700">
                    <UIcon name="i-lucide-phone" class="size-4 text-teal-600 shrink-0" aria-hidden="true" />
                    <span>Phone: <a :href="phoneTelHref" class="font-bold text-slate-900 hover:text-teal-700">{{ rawPhone }}</a></span>
                  </div>

                  <div class="flex items-center gap-3 text-sm text-slate-700">
                    <UIcon name="i-lucide-building-2" class="size-4 text-teal-600 shrink-0" aria-hidden="true" />
                    <span>Building: Glass Tower Shopping Mall (Suite E44)</span>
                  </div>

                  <div class="flex items-center gap-3 text-sm text-slate-700">
                    <UIcon name="i-lucide-navigation" class="size-4 text-teal-600 shrink-0" aria-hidden="true" />
                    <span>Landmark: Near Teen Talwar Roundabout</span>
                  </div>
                </div>
              </div>

              <div class="pt-6 border-t border-slate-100 space-y-3">
                <a 
                  :href="mapsUrl" 
                  target="_blank" 
                  rel="noopener noreferrer"
                  class="inline-flex items-center justify-center gap-2 w-full py-3.5 px-4 rounded-xl text-sm font-bold bg-teal-600 text-white hover:bg-teal-700 transition-colors shadow-sm"
                >
                  <UIcon name="i-lucide-external-link" class="size-4 shrink-0" aria-hidden="true" />
                  <span>Open Directions on Google Maps</span>
                </a>
              </div>

            </div>

            <!-- Google Maps Embed -->
            <div class="lg:col-span-7 rounded-2xl overflow-hidden border border-slate-200 shadow-md min-h-[350px] lg:min-h-[450px] bg-slate-200 relative">
              <iframe 
                :src="mapIframeUrl"
                width="100%" 
                height="100%" 
                style="border:0;" 
                allowfullscreen="false" 
                loading="lazy" 
                referrerpolicy="no-referrer-when-downgrade"
                title="Dembra Dental Clinic location map"
                class="absolute inset-0 w-full h-full"
              ></iframe>
            </div>

          </div>

        </div>
      </section>

      <!-- FAQ SECTION -->
      <section id="faq" class="py-16 sm:py-24 bg-white scroll-mt-24">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center space-y-3 mb-12">
            <span class="inline-flex items-center gap-2 px-3 py-1 rounded-full text-xs font-semibold bg-teal-100 text-teal-800">
              Got Questions?
            </span>
            <h2 class="text-3xl font-extrabold text-slate-900 tracking-tight">
              Frequently Asked Questions
            </h2>
            <p class="text-sm text-slate-600">
              Clear answers regarding emergency care, appointments, location, and clinic policies.
            </p>
          </div>

          <!-- Native Details/Summary Accordion -->
          <div class="space-y-4">
            <details 
              v-for="(faq, fIdx) in faqItems" 
              :key="fIdx"
              class="group rounded-2xl bg-slate-50 border border-slate-200 p-6 [&_summary::-webkit-details-marker]:hidden"
            >
              <summary class="flex items-center justify-between cursor-pointer font-bold text-slate-900 text-base sm:text-lg focus:outline-hidden focus:ring-2 focus:ring-teal-600 rounded-lg p-1">
                <span>{{ faq.q }}</span>
                <span class="size-8 rounded-full bg-white border border-slate-200 flex items-center justify-center text-teal-700 shrink-0 transition-transform group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-4 shrink-0" aria-hidden="true" />
                </span>
              </summary>
              <p class="mt-4 text-sm text-slate-600 leading-relaxed pt-3 border-t border-slate-200/60">
                {{ faq.a }}
              </p>
            </details>
          </div>

        </div>
      </section>

      <!-- CONTACT SECTION & FORM -->
      <section id="contact" class="py-16 sm:py-24 bg-slate-50 scroll-mt-24 border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start">
            
            <!-- Left Info Panel -->
            <div class="lg:col-span-5 space-y-6">
              <span class="inline-flex items-center gap-2 px-3 py-1 rounded-full text-xs font-semibold bg-teal-100 text-teal-800">
                Get In Touch
              </span>

              <h2 class="text-3xl font-extrabold text-slate-900 tracking-tight">
                Contact Dembra Dental Clinic
              </h2>

              <p class="text-base text-slate-600 leading-relaxed">
                Have a question about dental treatments, radiology services, or need to discuss an urgent dental condition? Send us your message using the form, or reach out directly by phone.
              </p>

              <div class="space-y-4 pt-4 border-t border-slate-200">
                <div class="flex items-start gap-3 p-4 rounded-xl bg-white border border-slate-200">
                  <div class="p-2.5 rounded-lg bg-teal-100 text-teal-800 shrink-0">
                    <UIcon name="i-lucide-phone-call" class="size-5 shrink-0" aria-hidden="true" />
                  </div>
                  <div>
                    <span class="block text-xs font-bold uppercase text-slate-400">Direct Phone Support</span>
                    <a :href="phoneTelHref" class="text-lg font-bold text-slate-900 hover:text-teal-700 transition-colors">{{ rawPhone }}</a>
                    <span class="block text-xs text-slate-500 mt-0.5">Available 24 hours (Mon–Sat)</span>
                  </div>
                </div>

                <div class="flex items-start gap-3 p-4 rounded-xl bg-white border border-slate-200">
                  <div class="p-2.5 rounded-lg bg-teal-100 text-teal-800 shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5 shrink-0" aria-hidden="true" />
                  </div>
                  <div>
                    <span class="block text-xs font-bold uppercase text-slate-400">Clinic Address</span>
                    <span class="text-sm font-semibold text-slate-900 block">Suite E44, Glass Tower Shopping Mall, Near Teen Talwar, Clifton, Karachi</span>
                  </div>
                </div>
              </div>
            </div>

            <!-- Right Form Column -->
            <div class="lg:col-span-7 bg-white p-8 sm:p-10 rounded-2xl border border-slate-200 shadow-md">
              <div class="mb-6 space-y-1">
                <h3 class="text-xl font-bold text-slate-900">Send an Online Enquiry</h3>
                <p class="text-xs text-slate-500">
                  Fill in your details below. Submitting this form prepares your message directly in your device's email client.
                </p>
              </div>

              <!-- Accessibility Live Region for Validation Feedback -->
              <div 
                v-if="formErrorMessage" 
                role="alert" 
                aria-live="polite"
                class="mb-6 p-4 rounded-xl bg-red-50 border border-red-200 text-red-800 text-xs font-medium flex items-start gap-2"
              >
                <UIcon name="i-lucide-alert-circle" class="size-4 shrink-0 text-red-600 mt-0.5" aria-hidden="true" />
                <span>{{ formErrorMessage }}</span>
              </div>

              <div 
                v-if="formFeedbackMessage" 
                role="status" 
                aria-live="polite"
                class="mb-6 p-4 rounded-xl bg-teal-50 border border-teal-200 text-teal-900 text-xs font-medium flex items-start gap-2"
              >
                <UIcon name="i-lucide-check-circle" class="size-4 shrink-0 text-teal-600 mt-0.5" aria-hidden="true" />
                <span>{{ formFeedbackMessage }}</span>
              </div>

              <form @submit.prevent="handleContactSubmit" class="space-y-5" novalidate>
                
                <!-- Honeypot Field -->
                <input 
                  type="text" 
                  name="website" 
                  v-model="form.website" 
                  class="hidden" 
                  tabindex="-1" 
                  autocomplete="off" 
                  aria-hidden="true" 
                />

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-5">
                  <div>
                    <label for="contact-name" class="block text-xs font-bold uppercase tracking-wider text-slate-700 mb-1.5">
                      Your Name <span class="text-red-500">*</span>
                    </label>
                    <input 
                      id="contact-name"
                      type="text" 
                      v-model="form.name"
                      required
                      maxlength="100"
                      autocomplete="name"
                      placeholder="e.g. Dr. Ahmed Khan"
                      class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:border-teal-600 focus:ring-2 focus:ring-teal-600/20 text-sm text-slate-900 outline-hidden transition-all"
                    />
                  </div>

                  <div>
                    <label for="contact-email" class="block text-xs font-bold uppercase tracking-wider text-slate-700 mb-1.5">
                      Email Address <span class="text-red-500">*</span>
                    </label>
                    <input 
                      id="contact-email"
                      type="email" 
                      v-model="form.email"
                      required
                      maxlength="254"
                      autocomplete="email"
                      placeholder="e.g. ahmed@example.com"
                      class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:border-teal-600 focus:ring-2 focus:ring-teal-600/20 text-sm text-slate-900 outline-hidden transition-all"
                    />
                  </div>
                </div>

                <div>
                  <label for="contact-phone" class="block text-xs font-bold uppercase tracking-wider text-slate-700 mb-1.5">
                    Phone Number <span class="text-slate-400 font-normal">(Optional)</span>
                  </label>
                  <input 
                    id="contact-phone"
                    type="tel" 
                    v-model="form.phone"
                    maxlength="30"
                    autocomplete="tel"
                    placeholder="e.g. +92 300 1234567"
                    class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:border-teal-600 focus:ring-2 focus:ring-teal-600/20 text-sm text-slate-900 outline-hidden transition-all"
                  />
                </div>

                <div>
                  <label for="contact-message" class="block text-xs font-bold uppercase tracking-wider text-slate-700 mb-1.5">
                    Your Message / Dental Query <span class="text-red-500">*</span>
                  </label>
                  <textarea 
                    id="contact-message"
                    rows="4" 
                    v-model="form.message"
                    required
                    maxlength="2000"
                    placeholder="Describe your tooth symptoms or enquiry..."
                    class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:border-teal-600 focus:ring-2 focus:ring-teal-600/20 text-sm text-slate-900 outline-hidden transition-all"
                  ></textarea>
                </div>

                <div class="pt-2">
                  <button 
                    type="submit" 
                    :disabled="formStatus === 'sending'"
                    class="w-full py-4 rounded-xl text-base font-bold bg-teal-600 text-white hover:bg-teal-700 active:bg-teal-800 disabled:opacity-50 transition-all shadow-md shadow-teal-600/20 focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:ring-offset-2 flex items-center justify-center gap-2"
                  >
                    <UIcon name="i-lucide-send" class="size-5 shrink-0" aria-hidden="true" />
                    <span>Open Email App to Send</span>
                  </button>
                  <p class="text-[11px] text-slate-400 text-center mt-2.5">
                    This form opens your email app with your message ready to send.
                  </p>
                </div>

              </form>
            </div>

          </div>

        </div>
      </section>

    </main>

    <!-- FOOTER -->
    <footer class="bg-slate-900 text-slate-300 py-12 border-t border-slate-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-8">
        
        <div class="grid grid-cols-1 md:grid-cols-12 gap-8 items-start">
          
          <div class="md:col-span-6 space-y-3">
            <div class="flex items-center gap-2">
              <div class="size-8 rounded-lg bg-teal-600 text-white flex items-center justify-center font-bold">
                <UIcon name="i-lucide-activity" class="size-5 shrink-0" aria-hidden="true" />
              </div>
              <span class="text-lg font-bold text-white">{{ businessTitle }}</span>
            </div>
            <p class="text-xs text-slate-400 max-w-md leading-relaxed">
              Providing 24-hour emergency dental care, diagnostics, radiology, pediatric dentistry, and preventive hygiene at Glass Tower Shopping Mall, Clifton, Karachi.
            </p>
          </div>

          <div class="md:col-span-3 space-y-2">
            <span class="block text-xs font-bold uppercase tracking-wider text-slate-400">Quick Links</span>
            <div class="flex flex-col gap-1.5 text-xs">
              <a href="#about" class="hover:text-teal-400 transition-colors">About Clinic</a>
              <a href="#services" class="hover:text-teal-400 transition-colors">Dental Specializations</a>
              <a href="#reviews" class="hover:text-teal-400 transition-colors">Patient Reviews</a>
              <a href="#hours" class="hover:text-teal-400 transition-colors">Operating Hours</a>
              <a href="#location" class="hover:text-teal-400 transition-colors">Location &amp; Map</a>
            </div>
          </div>

          <div class="md:col-span-3 space-y-2">
            <span class="block text-xs font-bold uppercase tracking-wider text-slate-400">Contact Info</span>
            <p class="text-xs text-slate-300 leading-relaxed">
              Phone: <a :href="phoneTelHref" class="text-white hover:text-teal-400 font-semibold">{{ rawPhone }}</a><br />
              Address: Suite E44, Glass Tower Mall, Near Teen Talwar, Clifton, Karachi.
            </p>
          </div>

        </div>

        <div class="pt-8 border-t border-slate-800/80 flex flex-col sm:flex-row items-center justify-between text-xs text-slate-500 gap-4">
          <p>&copy; {{ new Date().getFullYear() }} {{ businessTitle }}. All rights reserved.</p>
          <p class="text-[11px]">Suite E44, Glass Tower Mall, Clifton, Karachi, Pakistan</p>
        </div>

      </div>
    </footer>

    <!-- MOBILE STICKY ACTION BAR -->
    <div class="md:hidden fixed bottom-0 inset-x-0 z-30 bg-white border-t border-slate-200 p-3 shadow-lg pb-[env(safe-area-inset-bottom)]">
      <div class="grid grid-cols-2 gap-3">
        <a 
          :href="phoneTelHref"
          class="flex items-center justify-center gap-2 py-3 px-4 rounded-xl text-sm font-bold bg-teal-600 text-white active:bg-teal-700 shadow-sm"
        >
          <UIcon name="i-lucide-phone-call" class="size-4 shrink-0" aria-hidden="true" />
          <span>Call 24/7 Care</span>
        </a>

        <a 
          :href="mapsUrl"
          target="_blank"
          rel="noopener noreferrer"
          class="flex items-center justify-center gap-2 py-3 px-4 rounded-xl text-sm font-semibold bg-slate-100 text-slate-800 active:bg-slate-200 border border-slate-300"
        >
          <UIcon name="i-lucide-navigation" class="size-4 text-teal-700 shrink-0" aria-hidden="true" />
          <span>Directions</span>
        </a>
      </div>
    </div>

  </div>
</template>
