<script setup lang="ts">
import { ref, computed, onMounted, onBeforeUnmount } from 'vue'

definePageMeta({
  colorMode: 'light'
})

// Single business data source with fallback data
const EMBEDDED_BUSINESS_DATA = {
  longitude: 67.0284693,
  latitude: 24.8613953,
  longtitude: 67.0284693,
  input_id: "0a8dfbf8-eecb-40e0-bf91-1e06766fd768",
  link: "https://www.google.com/maps/place/Asif+Dental+Clinic/data=!4m7!3m6!1s0x3eb33e6de2b6b425:0xbe6f9b949349411c!8m2!3d24.8613953!4d67.0284693!16s%2Fg%2F11xfpwvg5!19sChIJJbS24m0-sz4RHEFJk5Sbb74?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMi4wIJJjKgBIAVAD&rclk=1",
  cid: "13722357652049707292",
  title: "Asif Dental Clinic",
  categories: ["Dental clinic"],
  category: "Dental clinic",
  address: "Saddar Karachi, Pakistan",
  open_hours: {
    Friday: ["11 AM–10 PM"],
    Monday: ["11 AM–10 PM"],
    Saturday: ["11 AM–10 PM"],
    Sunday: ["11 AM–8 PM"],
    Thursday: ["11 AM–10 PM"],
    Tuesday: ["11 AM–10 PM"],
    Wednesday: ["11 AM–10 PM"]
  },
  phone: "+92 345 2228820",
  plus_code: "V26H+H9 Saddar, Karachi, Pakistan",
  review_count: 19,
  review_rating: 4.6,
  reviews_per_rating: {
    "1": 2,
    "2": 0,
    "3": 0,
    "4": 0,
    "5": 17
  },
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLftNYpIetQmZ1TWEA7F8am2VS1T4oZHPUja1VDwjcsZfl5vKp4rqUtpJBKiMPpdTs_BDqFMcQDXcdnHo8rVrPYtpzfqepQywIH3-bWXE6JmrDck_W6jeQE6NgEFmad3Ace60cUzFA=w408-h544-k-no",
  timezone: "Asia/Karachi",
  place_id: "ChIJJbS24m0-sz4RHEFJk5Sbb74",
  images: [],
  complete_address: {
    borough: "Saddar",
    street: "",
    city: "Karachi",
    postal_code: "",
    state: "",
    country: "PK"
  },
  user_reviews: [
    {
      Name: "Golden Edge",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjVZukry7pWsQtsSUrs1CuaFmYX0uoSjCuKSQvpFo5N26vsnmPaL=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I recently visited Dr.Asif's dental clinic and had a great experience the clinic was clean, modern, and very welcoming. The staff was polite and helpful, making me feel comfortable from the moment I walked in. Dr. Asif explained everything clearly before starting the treatment, which really put me at ease. The procedure itself was painless and much quicker than I expected. What I appreciated most was the care and patience shown throughout the visit. I left feeling confident about my dental health and would definitely recommend this dentist to anyone looking for professional and friendly care",
      Images: [
        "https://lh3.googleusercontent.com/grass-cs/AABkmLcPYRld5nW9ztlT-9zyLd9ZAbpHkoXdEbdLcrzxcfE8JGT0TP5zTj6NCkqPOH7yjKF9KMZOXY8UD9G8GCpH0bBHjNsSMhR7vteWO2JKo1-OBK-r2NREptnPLazAqWIZCfaIWXyqXWIMP5o=k-no"
      ],
      When: "a year ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT2tKdWQzaHVVVWQzUVVoQlNERm9RMGxvZEc5T05WRRAB",
      language: "en",
      text_original: "I recently visited Dr.Asif's dental clinic and had a great experience the clinic was clean, modern, and very welcoming. The staff was polite and helpful, making me feel comfortable from the moment I walked in. Dr. Asif explained everything clearly before starting the treatment, which really put me at ease. The procedure itself was painless and much quicker than I expected. What I appreciated most was the care and patience shown throughout the visit. I left feeling confident about my dental health and would definitely recommend this dentist to anyone looking for professional and friendly care",
      published_at: "2025-09-19T15:30:11.277641Z"
    },
    {
      Name: "Arham Nazim",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjV2L6Sz0kSrba-wY-F-y0wYs0lgrRYqwkmrBgPQrBFFFT7zmeQ=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "A great dentist clinic experience goes beyond dental expertise, embracing a welcoming atmosphere, friendly staff, and patient comfort. With precise treatments, clear explanations, and a commitment to cleanliness, it ensures not only healthier smiles but also a positive and satisfying encounter for patients.You must to visit !!! 😊",
      Images: null,
      When: "2 years ago",
      review_id: "ChdDSUhNMG9nS0VJQ0FnSUMxN0xyM253RRAB",
      language: "en",
      text_original: "A great dentist clinic experience goes beyond dental expertise, embracing a welcoming atmosphere, friendly staff, and patient comfort. With precise treatments, clear explanations, and a commitment to cleanliness, it ensures not only healthier smiles but also a positive and satisfying encounter for patients.You must to visit !!! 😊",
      published_at: "2023-12-24T18:27:04.698358Z"
    },
    {
      Name: "Muhammad Hassan",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjUWehsIguUROf3xQ7-0pCqa4V_sieNupzA4Qe_AI--Xbq4RlUo=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "friendly staff. The care and attention provided by the professionals here were top-notch. The clinic was impeccably clean, creating a reassuring and comfortable atmosphere. I highly recommend this clinic for anyone seeking quality dental care. A five-star experience all around!",
      Images: null,
      When: "2 years ago",
      review_id: "ChZDSUhNMG9nS0VJQ0FnSUMxN01Tak9BEAE",
      language: "en",
      text_original: "friendly staff. The care and attention provided by the professionals here were top-notch. The clinic was impeccably clean, creating a reassuring and comfortable atmosphere. I highly recommend this clinic for anyone seeking quality dental care. A five-star experience all around!",
      published_at: "2023-12-24T17:16:11.22731Z"
    },
    {
      Name: "Hassan Ahmed",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjXPlfIoTZTNd1JcONBtqtU4b_kE81b-HbJIH6-cF3QcqehftXmF=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Overall a good experience for me. The staff is cooperative. They whitened my teeths in low price also their are tools are neat and clean i suggest everyone to check them out (appreciated) ❤️",
      Images: null,
      When: "2 years ago",
      review_id: "ChZDSUhNMG9nS0VJQ0FnSUMxN0lhYkFnEAE",
      language: "en",
      text_original: "Overall a good experience for me. The staff is cooperative. They whitened my teeths in low price also their are tools are neat and clean i suggest everyone to check them out (appreciated) ❤️",
      published_at: "2023-12-24T18:31:58.191358Z"
    },
    {
      Name: "Ali",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocIU3nB6pAeUowRBZ51GlcNNX98zOBVf87Mfx1KBjOocuRdHWg=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I highly recommend this clinic",
      Images: [
        "https://lh3.googleusercontent.com/grass-cs/AABkmLeEWTmpT6NoEXmEVeea3M4t2s8qIDxmR13sBSg_RyYf37e9nJH4t3RffdNDkfHvYWGeSrAZp87V2vvXnfhRy7KUSTelIZYrqiHiQIciaNrpbS18LSvzVifkMoZqYl6QBjDMlpNkTt3N6Z0=k-no"
      ],
      When: "a year ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT2tKdWQzaHVVVWQzUVVoQlNERm9RMGxvZEc5T05WRRAB2",
      language: "en",
      text_original: "I highly recommend this clinic",
      published_at: "2025-10-01T08:34:30.150527Z"
    }
  ]
}

const { data: apiData } = await useFetch('/api/info.json', {
  default: () => null
})

// Normalize & fallback business data safely
const b = computed(() => {
  const source = apiData.value && typeof apiData.value === 'object' ? apiData.value : EMBEDDED_BUSINESS_DATA
  return { ...EMBEDDED_BUSINESS_DATA, ...source }
})

// Defensive helper functions
function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const str = val.trim().replace(/\s+/g, ' ')
  return str.toLowerCase() === 'n/a' ? '' : str
}

function safeArray<T>(val: unknown): T[] {
  return Array.isArray(val) ? (val as T[]) : []
}

function safeNumber(val: unknown): number | null {
  if (val === null || val === undefined || val === '') return null
  const num = Number(val)
  return Number.isFinite(num) ? num : null
}

// Business detail computations
const businessTitle = computed(() => cleanString(b.value?.title) || 'Asif Dental Clinic')
const businessCategory = computed(() => cleanString(b.value?.category) || 'Dental Clinic')
const businessAddress = computed(() => cleanString(b.value?.address) || 'Saddar Karachi, Pakistan')
const businessPhone = computed(() => cleanString(b.value?.phone) || '+92 345 2228820')
const cleanPhoneLink = computed(() => {
  const raw = businessPhone.value
  return raw ? `tel:${raw.replace(/[^\d+]/g, '')}` : ''
})

const cityLocation = computed(() => {
  const city = cleanString(b.value?.complete_address?.city)
  const borough = cleanString(b.value?.complete_address?.borough)
  if (borough && city) return `${borough}, ${city}`
  return city || borough || 'Karachi'
})

const ratingValue = computed(() => safeNumber(b.value?.review_rating) || 4.6)
const totalReviews = computed(() => safeNumber(b.value?.review_count) || 19)

// Illustrative stock photography for dental clinic
const DENTAL_STOCK_IMAGES = [
  {
    url: 'https://images.unsplash.com/photo-1629909613654-28e377c37b09?q=80&w=1200&auto=format&fit=crop',
    alt: 'Modern, clean dental treatment room with professional equipment'
  },
  {
    url: 'https://images.unsplash.com/photo-1588776814546-1ffcf47267a5?q=80&w=800&auto=format&fit=crop',
    alt: 'Dentist conducting a gentle dental consultation'
  },
  {
    url: 'https://images.unsplash.com/photo-1606811841689-23dfddce3e95?q=80&w=800&auto=format&fit=crop',
    alt: 'Clean, modern dental care environment'
  },
  {
    url: 'https://images.unsplash.com/photo-1579684385127-1ef15d508118?q=80&w=800&auto=format&fit=crop',
    alt: 'Professional teeth whitening and hygienic dental procedures'
  }
]

// Image error handling ref
const brokenImages = ref<Record<string, boolean>>({})
function handleImageError(key: string) {
  brokenImages.value[key] = true
}

// All gallery images compiled defensively
const galleryImages = computed(() => {
  const items: Array<{ url: string; alt: string; isCustomer?: boolean }> = []
  
  // Real business thumbnail
  const thumb = cleanString(b.value?.thumbnail)
  if (thumb) {
    items.push({ url: thumb, alt: `${businessTitle.value} clinic interior` })
  }

  // Customer review photos
  const reviews = safeArray<any>(b.value?.user_reviews)
  reviews.forEach((r, idx) => {
    const imgs = safeArray<string>(r?.Images)
    imgs.forEach((imgUrl) => {
      const cleanImg = cleanString(imgUrl)
      if (cleanImg && !items.some(i => i.url === cleanImg)) {
        items.push({
          url: cleanImg,
          alt: `Patient photo submitted by ${cleanString(r?.Name) || 'Visitor'}`,
          isCustomer: true
        })
      }
    })
  })

  // Add illustrative stock images if needed
  DENTAL_STOCK_IMAGES.forEach((stock) => {
    if (items.length < 6 && !items.some(i => i.url === stock.url)) {
      items.push({ url: stock.url, alt: stock.alt })
    }
  })

  return items.filter(img => !brokenImages.value[img.url])
})

// Mobile Menu State
const isMobileMenuOpen = ref(false)
function toggleMobileMenu() {
  isMobileMenuOpen.value = !isMobileMenuOpen.value
}
function closeMobileMenu() {
  isMobileMenuOpen.value = false
}

function handleKeyDown(e: KeyboardEvent) {
  if (e.key === 'Escape' && isMobileMenuOpen.value) {
    closeMobileMenu()
  }
}

// Today's Day & Opening Hours
const todayName = ref<string>('')
onMounted(() => {
  window.addEventListener('keydown', handleKeyDown)
  try {
    const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    const d = new Date()
    todayName.value = days[d.getDay()] || ''
  } catch {
    todayName.value = ''
  }
})

onBeforeUnmount(() => {
  if (import.meta.client) {
    window.removeEventListener('keydown', handleKeyDown)
  }
})

const openHoursMap = computed(() => {
  const hoursObj = b.value?.open_hours
  if (!hoursObj || typeof hoursObj !== 'object') return []
  
  const daysOrder = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']
  return daysOrder.map((day) => {
    const rawTimes = safeArray<string>(hoursObj[day])
    const formatted = rawTimes.length > 0 ? rawTimes.join(', ') : 'Closed'
    return {
      day,
      hours: formatted,
      isToday: todayName.value.toLowerCase() === day.toLowerCase()
    }
  })
})

const todayHoursSummary = computed(() => {
  if (!todayName.value) return 'Open today'
  const match = openHoursMap.value.find(h => h.isToday)
  return match ? `${match.day}: ${match.hours}` : 'Open 11 AM–10 PM'
})

// Services offered (truthful to clinic feedback & dental category)
const servicesList = [
  {
    icon: 'i-lucide-sparkles',
    title: 'Professional Teeth Whitening',
    description: 'Safe, precise, and affordable cosmetic teeth whitening treatments designed to remove stubborn stains and brighten your smile gently.'
  },
  {
    icon: 'i-lucide-shield-check',
    title: 'Cleanings & Preventive Care',
    description: 'Impeccably clean, hygienic dental scaling and check-ups using sanitized tools to maintain oral health and prevent cavities.'
  },
  {
    icon: 'i-lucide-heart-pulse',
    title: 'Painless Dental Treatments',
    description: 'Patient-first dental procedures performed with utmost gentleness, clear step-by-step explanations, and maximum comfort.'
  },
  {
    icon: 'i-lucide-stethoscope',
    title: 'General Dental Consultations',
    description: 'Comprehensive oral examinations and personalized advice for tooth pain, gum health, and overall dental wellness.'
  }
]

// Customer reviews processing
const processedReviews = computed(() => {
  const reviews = safeArray<any>(b.value?.user_reviews)
  return reviews
    .filter(r => cleanString(r?.Description || r?.text_original))
    .slice(0, 6)
    .map((r, i) => {
      const name = cleanString(r?.Name) || 'Patient'
      const text = cleanString(r?.text_original || r?.Description)
      const rating = safeNumber(r?.Rating || r?.rating_float) || 5
      const profilePic = cleanString(r?.ProfilePicture)
      const pubDate = cleanString(r?.published_at)
      
      let dateFormatted = cleanString(r?.When) || 'Recently'
      if (pubDate) {
        try {
          const parsed = new Date(pubDate)
          if (!isNaN(parsed.getTime())) {
            dateFormatted = parsed.toLocaleDateString('en-US', { month: 'short', year: 'numeric' })
          }
        } catch {}
      }

      const initial = name.charAt(0).toUpperCase() || 'P'
      return {
        id: r?.review_id || `review-${i}`,
        name,
        text,
        rating,
        profilePic,
        initial,
        dateFormatted
      }
    })
})

const reviewDistribution = [
  { stars: 5, count: 17, percentage: 89 },
  { stars: 4, count: 0, percentage: 0 },
  { stars: 3, count: 0, percentage: 0 },
  { stars: 2, count: 0, percentage: 0 },
  { stars: 1, count: 2, percentage: 11 }
]

// Expanded reviews state
const expandedReviews = ref<Record<string, boolean>>({})
function toggleReviewExpand(id: string) {
  expandedReviews.value[id] = !expandedReviews.value[id]
}

// Map coordinates and Google Maps Embed URL
const latitude = computed(() => safeNumber(b.value?.latitude || b.value?.lat))
const longitude = computed(() => safeNumber(b.value?.longitude || b.value?.longtitude))

const googleMapsEmbedUrl = computed(() => {
  const lat = latitude.value
  const lng = longitude.value
  if (lat !== null && lng !== null) {
    return `https://www.google.com/maps?q=${lat},${lng}&hl=en&z=16&output=embed`
  }
  const addr = encodeURIComponent(businessAddress.value)
  return `https://www.google.com/maps?q=${addr}&hl=en&z=16&output=embed`
})

const googleMapsExternalUrl = computed(() => {
  const link = cleanString(b.value?.link)
  if (link && (link.startsWith('http://') || link.startsWith('https://'))) return link
  const lat = latitude.value
  const lng = longitude.value
  if (lat !== null && lng !== null) {
    return `https://www.google.com/maps/search/?api=1&query=${lat},${lng}`
  }
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(businessAddress.value)}`
})

// FAQ Items
const faqList = [
  {
    label: 'Where is Asif Dental Clinic located in Karachi?',
    content: 'Asif Dental Clinic is located in Saddar, Karachi, Pakistan. Our central location makes it easy and convenient for patients across Karachi to visit us for quality dental care.'
  },
  {
    label: 'What are the opening hours of the clinic?',
    content: 'We are open Monday through Saturday from 11:00 AM to 10:00 PM, and on Sunday from 11:00 AM to 8:00 PM. Our evening hours allow patients to visit conveniently after work or school.'
  },
  {
    label: 'Do I need an appointment or can I walk in?',
    content: 'We welcome both walk-ins and appointments. However, to minimize your wait time, we recommend calling us beforehand at +92 345 2228820 or sending an enquiry online.'
  },
  {
    label: 'What dental treatments do you provide?',
    content: 'We offer a full range of general dental services including teeth whitening, tooth cleanings, fillings, consultations, and preventive oral health care.'
  },
  {
    label: 'Are procedures painful?',
    content: 'Patient comfort is our top priority. As noted by our patients, Dr. Asif explains every procedure clearly before starting and takes great care to ensure treatments are as gentle and painless as possible.'
  },
  {
    label: 'How can I contact the clinic directly?',
    content: 'You can call us directly at +92 345 2228820 during opening hours or use the online contact form on this page to send us an email message.'
  }
]

const accordionItems = computed(() => faqList)

// Contact Form Reactive State
const formState = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot field
})

const formErrors = ref<Record<string, string>>({})
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formFeedbackMessage = ref('')

function validateEmail(email: string): boolean {
  const re = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  return re.test(email)
}

function handleFormSubmit() {
  formErrors.value = {}
  
  // Spam honeypot check
  if (formState.value.website) {
    formStatus.value = 'success'
    formFeedbackMessage.value = 'Your message has been processed.'
    return
  }

  const cleanName = cleanString(formState.value.name)
  const cleanEmail = cleanString(formState.value.email)
  const cleanPhone = cleanString(formState.value.phone)
  const cleanMsg = cleanString(formState.value.message)

  if (!cleanName) {
    formErrors.value.name = 'Please enter your full name.'
  } else if (cleanName.length > 100) {
    formErrors.value.name = 'Name must be 100 characters or less.'
  }

  if (!cleanEmail) {
    formErrors.value.email = 'Please enter your email address.'
  } else if (!validateEmail(cleanEmail)) {
    formErrors.value.email = 'Please enter a valid email address.'
  } else if (cleanEmail.length > 254) {
    formErrors.value.email = 'Email address is too long.'
  }

  if (cleanPhone && cleanPhone.length > 30) {
    formErrors.value.phone = 'Phone number must be 30 characters or less.'
  }

  if (!cleanMsg) {
    formErrors.value.message = 'Please enter your message.'
  } else if (cleanMsg.length > 2000) {
    formErrors.value.message = 'Message must be 2000 characters or less.'
  }

  if (Object.keys(formErrors.value).length > 0) {
    formStatus.value = 'error'
    formFeedbackMessage.value = 'Please correct the errors above before submitting.'
    return
  }

  formStatus.value = 'sending'

  try {
    const subject = `Enquiry from ${cleanName} via website`
    let body = `Name: ${cleanName}\nEmail: ${cleanEmail}\n`
    if (cleanPhone) body += `Phone: ${cleanPhone}\n`
    body += `\nMessage:\n${cleanMsg}`

    const mailtoUrl = `mailto:info@asifdental.example?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(body)}`
    
    // Open default mail client
    if (import.meta.client) {
      window.location.href = mailtoUrl
    }

    formStatus.value = 'success'
    formFeedbackMessage.value = `Your email application has been opened with your message ready. If your mail app did not launch, please call us directly at ${businessPhone.value}.`
  } catch {
    formStatus.value = 'error'
    formFeedbackMessage.value = 'Unable to launch your email client. Please call us directly.'
  }
}

// SEO & Schema.org Setup
useSeoMeta({
  title: `${businessTitle.value} | Gentle & Clean Dental Clinic in ${cityLocation.value}`,
  description: `Visit ${businessTitle.value} in ${businessAddress.value}. Professional, gentle, and clean dental care including teeth whitening and preventive check-ups. Call ${businessPhone.value}.`,
  ogTitle: `${businessTitle.value} | Dental Care in Saddar, Karachi`,
  ogDescription: `Trusted dental clinic in Saddar Karachi. Painless treatments, clean equipment, friendly staff, and evening hours. Call ${businessPhone.value}.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${businessTitle.value} | Dental Clinic in Saddar Karachi`,
  twitterDescription: `Gentle and affordable dental treatments in Saddar Karachi. 4.6 star rated by 19 patients.`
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
  defineWebSite({
    name: businessTitle.value
  }),
  defineWebPage({
    name: `${businessTitle.value} - Homepage`
  }),
  defineLocalBusiness({
    '@type': 'Dentist',
    name: businessTitle.value,
    telephone: businessPhone.value,
    address: {
      '@type': 'PostalAddress',
      streetAddress: cleanString(b.value?.complete_address?.street) || 'Saddar',
      addressLocality: 'Karachi',
      addressCountry: 'PK'
    },
    geo: {
      '@type': 'GeoCoordinates',
      latitude: latitude.value || 24.8613953,
      longitude: longitude.value || 67.0284693
    },
    aggregateRating: {
      '@type': 'AggregateRating',
      ratingValue: ratingValue.value,
      reviewCount: totalReviews.value
    },
    openingHoursSpecification: [
      {
        '@type': 'OpeningHoursSpecification',
        dayOfWeek: ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday'],
        opens: '11:00',
        closes: '22:00'
      },
      {
        '@type': 'OpeningHoursSpecification',
        dayOfWeek: ['Sunday'],
        opens: '11:00',
        closes: '20:00'
      }
    ]
  })
])

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})
</script>

<template>
  <div 
    class="min-h-dvh bg-slate-50 text-slate-800 antialiased font-sans selection:bg-teal-500 selection:text-white"
    style="--brand: #0891b2; --brand-dark: #0e7490; --brand-soft: #ecfeff; --brand-ink: #155e75;"
  >
    <!-- Skip to main content -->
    <a 
      href="#main-content" 
      class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-white focus:text-teal-700 focus:font-semibold focus:shadow-lg focus:rounded-md focus:outline-hidden"
    >
      Skip to main content
    </a>

    <!-- Sticky Header Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-200/80 shadow-xs">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex items-center justify-between h-20">
          
          <!-- Logo / Business Title -->
          <a href="#" class="flex items-center gap-3 group focus:outline-hidden focus:ring-2 focus:ring-teal-500 rounded-md p-1">
            <div class="w-10 h-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center font-bold text-xl shadow-xs group-hover:scale-105 transition-transform duration-200">
              <UIcon name="i-lucide-activity" class="w-6 h-6 text-teal-600" aria-hidden="true" />
            </div>
            <div>
              <span class="block text-xl font-bold tracking-tight text-slate-900 group-hover:text-teal-600 transition-colors">
                {{ businessTitle }}
              </span>
              <span class="block text-xs font-medium text-slate-500">
                {{ businessCategory }} • {{ cityLocation }}
              </span>
            </div>
          </a>

          <!-- Desktop Navigation Anchors -->
          <nav class="hidden md:flex items-center gap-1 lg:gap-2 text-sm font-medium text-slate-600" aria-label="Main Navigation">
            <a href="#about" class="px-3 py-2 rounded-md hover:text-teal-600 hover:bg-slate-100 transition-colors focus:outline-hidden focus:ring-2 focus:ring-teal-500">About</a>
            <a href="#services" class="px-3 py-2 rounded-md hover:text-teal-600 hover:bg-slate-100 transition-colors focus:outline-hidden focus:ring-2 focus:ring-teal-500">Services</a>
            <a href="#why-us" class="px-3 py-2 rounded-md hover:text-teal-600 hover:bg-slate-100 transition-colors focus:outline-hidden focus:ring-2 focus:ring-teal-500">Why Choose Us</a>
            <a href="#gallery" class="px-3 py-2 rounded-md hover:text-teal-600 hover:bg-slate-100 transition-colors focus:outline-hidden focus:ring-2 focus:ring-teal-500">Gallery</a>
            <a href="#reviews" class="px-3 py-2 rounded-md hover:text-teal-600 hover:bg-slate-100 transition-colors focus:outline-hidden focus:ring-2 focus:ring-teal-500">Reviews</a>
            <a href="#hours" class="px-3 py-2 rounded-md hover:text-teal-600 hover:bg-slate-100 transition-colors focus:outline-hidden focus:ring-2 focus:ring-teal-500">Hours</a>
            <a href="#location" class="px-3 py-2 rounded-md hover:text-teal-600 hover:bg-slate-100 transition-colors focus:outline-hidden focus:ring-2 focus:ring-teal-500">Location</a>
            <a href="#faq" class="px-3 py-2 rounded-md hover:text-teal-600 hover:bg-slate-100 transition-colors focus:outline-hidden focus:ring-2 focus:ring-teal-500">FAQ</a>
            <a href="#contact" class="px-3 py-2 rounded-md hover:text-teal-600 hover:bg-slate-100 transition-colors focus:outline-hidden focus:ring-2 focus:ring-teal-500">Contact</a>
          </nav>

          <!-- Desktop Header CTA -->
          <div class="hidden md:flex items-center gap-3">
            <a 
              :href="cleanPhoneLink"
              class="inline-flex items-center gap-2 px-4 py-2.5 rounded-lg bg-teal-600 hover:bg-teal-700 text-white font-semibold text-sm shadow-sm hover:shadow-md transition-all focus:outline-hidden focus:ring-2 focus:ring-teal-500 focus:ring-offset-2"
            >
              <UIcon name="i-lucide-phone" class="w-4 h-4 shrink-0" aria-hidden="true" />
              <span>Call {{ businessPhone }}</span>
            </a>
          </div>

          <!-- Mobile Navigation Toggle -->
          <div class="flex items-center md:hidden">
            <button
              type="button"
              class="p-2 rounded-lg text-slate-600 hover:text-slate-900 hover:bg-slate-100 focus:outline-hidden focus:ring-2 focus:ring-teal-500"
              :aria-expanded="isMobileMenuOpen"
              aria-controls="mobile-menu"
              aria-label="Toggle navigation menu"
              @click="toggleMobileMenu"
            >
              <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="w-6 h-6" aria-hidden="true" />
            </button>
          </div>

        </div>
      </div>

      <!-- Mobile Dropdown Drawer -->
      <div 
        id="mobile-menu" 
        v-show="isMobileMenuOpen"
        class="md:hidden border-b border-slate-200 bg-white px-4 pt-2 pb-6 shadow-lg space-y-1"
      >
        <a 
          href="#about" 
          class="block px-3 py-2.5 rounded-md font-medium text-slate-700 hover:bg-teal-50 hover:text-teal-700 transition-colors" 
          @click="closeMobileMenu"
        >About Us</a>
        <a 
          href="#services" 
          class="block px-3 py-2.5 rounded-md font-medium text-slate-700 hover:bg-teal-50 hover:text-teal-700 transition-colors" 
          @click="closeMobileMenu"
        >Services</a>
        <a 
          href="#why-us" 
          class="block px-3 py-2.5 rounded-md font-medium text-slate-700 hover:bg-teal-50 hover:text-teal-700 transition-colors" 
          @click="closeMobileMenu"
        >Why Choose Us</a>
        <a 
          href="#gallery" 
          class="block px-3 py-2.5 rounded-md font-medium text-slate-700 hover:bg-teal-50 hover:text-teal-700 transition-colors" 
          @click="closeMobileMenu"
        >Gallery</a>
        <a 
          href="#reviews" 
          class="block px-3 py-2.5 rounded-md font-medium text-slate-700 hover:bg-teal-50 hover:text-teal-700 transition-colors" 
          @click="closeMobileMenu"
        >Patient Reviews</a>
        <a 
          href="#hours" 
          class="block px-3 py-2.5 rounded-md font-medium text-slate-700 hover:bg-teal-50 hover:text-teal-700 transition-colors" 
          @click="closeMobileMenu"
        >Opening Hours</a>
        <a 
          href="#location" 
          class="block px-3 py-2.5 rounded-md font-medium text-slate-700 hover:bg-teal-50 hover:text-teal-700 transition-colors" 
          @click="closeMobileMenu"
        >Location & Map</a>
        <a 
          href="#faq" 
          class="block px-3 py-2.5 rounded-md font-medium text-slate-700 hover:bg-teal-50 hover:text-teal-700 transition-colors" 
          @click="closeMobileMenu"
        >FAQ</a>
        <a 
          href="#contact" 
          class="block px-3 py-2.5 rounded-md font-medium text-slate-700 hover:bg-teal-50 hover:text-teal-700 transition-colors" 
          @click="closeMobileMenu"
        >Contact Form</a>
        
        <div class="pt-4 mt-2 border-t border-slate-100 flex flex-col gap-2">
          <a 
            :href="cleanPhoneLink"
            class="flex items-center justify-center gap-2 w-full py-3 rounded-lg bg-teal-600 text-white font-semibold text-center shadow-sm"
            @click="closeMobileMenu"
          >
            <UIcon name="i-lucide-phone" class="w-5 h-5" aria-hidden="true" />
            <span>Call {{ businessPhone }}</span>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      
      <!-- HERO SECTION -->
      <section class="relative bg-gradient-to-b from-teal-50/60 via-slate-50 to-white pt-12 pb-16 md:pt-20 md:pb-24 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-center">
            
            <!-- Left Hero Content -->
            <div class="lg:col-span-7 space-y-6">
              
              <!-- Location & Rating Badge -->
              <div class="flex flex-wrap items-center gap-3">
                <UBadge 
                  color="neutral"
                  variant="soft" 
                  class="px-3 py-1 text-xs font-semibold rounded-full border border-teal-200/80 bg-teal-50 text-teal-800"
                >
                  <UIcon name="i-lucide-map-pin" class="w-3.5 h-3.5 mr-1 text-teal-600" aria-hidden="true" />
                  Saddar, Karachi
                </UBadge>
                
                <div class="flex items-center gap-1.5 px-3 py-1 bg-amber-50 border border-amber-200/80 rounded-full text-xs font-semibold text-amber-900">
                  <UIcon name="i-lucide-star" class="w-3.5 h-3.5 fill-amber-400 text-amber-500" aria-hidden="true" />
                  <span>{{ ratingValue.toFixed(1) }} Rating</span>
                  <span class="text-amber-700/70">({{ totalReviews }} Patient Reviews)</span>
                </div>
              </div>

              <!-- Main H1 Headline -->
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold text-slate-900 tracking-tight leading-[1.15] text-balance">
                Gentle, Modern & Clean Dental Care in Saddar, Karachi
              </h1>

              <!-- Hero Supporting Copy -->
              <p class="text-lg sm:text-xl text-slate-600 leading-relaxed text-pretty max-w-2xl">
                Experience welcoming patient care, painless procedures, and clear explanations at {{ businessTitle }}. Dedicated to maintaining your healthy smile with sanitized equipment and comfortable evening hours.
              </p>

              <!-- Hero Action Buttons -->
              <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-4 pt-2">
                <a 
                  :href="cleanPhoneLink"
                  class="inline-flex items-center justify-center gap-2.5 px-6 py-3.5 rounded-xl bg-teal-600 hover:bg-teal-700 text-white font-semibold text-base shadow-md hover:shadow-lg transition-all focus:outline-hidden focus:ring-2 focus:ring-teal-500 focus:ring-offset-2"
                >
                  <UIcon name="i-lucide-phone-call" class="w-5 h-5 shrink-0" aria-hidden="true" />
                  <span>Call {{ businessPhone }}</span>
                </a>
                
                <a 
                  href="#contact"
                  class="inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl bg-white hover:bg-slate-100 text-slate-800 font-semibold text-base border border-slate-300 shadow-xs transition-all focus:outline-hidden focus:ring-2 focus:ring-teal-500"
                >
                  <UIcon name="i-lucide-calendar-check" class="w-5 h-5 text-teal-600" aria-hidden="true" />
                  <span>Send Enquiry</span>
                </a>
              </div>

              <!-- Hero Highlights Line -->
              <div class="pt-4 border-t border-slate-200/80 grid grid-cols-2 sm:grid-cols-3 gap-4 text-xs font-medium text-slate-600">
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-sparkles" class="w-4 h-4 text-teal-600 shrink-0" aria-hidden="true" />
                  <span>Teeth Whitening</span>
                </div>
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-shield-check" class="w-4 h-4 text-teal-600 shrink-0" aria-hidden="true" />
                  <span>Sanitized & Hygienic</span>
                </div>
                <div class="flex items-center gap-2 col-span-2 sm:col-span-1">
                  <UIcon name="i-lucide-clock" class="w-4 h-4 text-teal-600 shrink-0" aria-hidden="true" />
                  <span>Open Until 10 PM</span>
                </div>
              </div>

            </div>

            <!-- Right Hero Visual Card -->
            <div class="lg:col-span-5">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                
                <!-- Background Accent Glow -->
                <div class="absolute -inset-2 bg-gradient-to-r from-teal-500 to-cyan-500 rounded-3xl opacity-20 blur-xl"></div>
                
                <div class="relative bg-white rounded-2xl p-3 shadow-xl border border-slate-100 overflow-hidden">
                  <img 
                    src="https://images.unsplash.com/photo-1629909613654-28e377c37b09?q=80&w=1200&auto=format&fit=crop"
                    alt="Clean and modern treatment environment at Asif Dental Clinic in Saddar Karachi"
                    width="600"
                    height="450"
                    loading="eager"
                    fetchpriority="high"
                    decoding="async"
                    referrerpolicy="no-referrer"
                    class="w-full h-72 sm:h-80 object-cover rounded-xl"
                  />
                  
                  <!-- Floating Patient Comfort Card -->
                  <div class="p-4 bg-slate-900 text-white rounded-xl mt-3 flex items-center gap-4">
                    <div class="w-12 h-12 rounded-lg bg-teal-500/20 text-teal-400 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-smile" class="w-7 h-7" aria-hidden="true" />
                    </div>
                    <div>
                      <p class="text-sm font-semibold text-white">Patient Comfort First</p>
                      <p class="text-xs text-slate-300">Painless procedures & polite staff praised by 19 local reviewers.</p>
                    </div>
                  </div>

                </div>
              </div>
            </div>

          </div>
        </div>
      </section>


      <!-- QUICK HIGHLIGHTS BAND -->
      <section class="bg-white border-y border-slate-200/80 py-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6">
            
            <div class="flex items-start gap-3 p-3 rounded-lg bg-slate-50 border border-slate-100">
              <div class="p-2 rounded-md bg-teal-100 text-teal-700 shrink-0">
                <UIcon name="i-lucide-map-pin" class="w-5 h-5" aria-hidden="true" />
              </div>
              <div>
                <span class="block text-xs font-semibold text-slate-500 uppercase tracking-wider">Location</span>
                <span class="text-sm font-bold text-slate-900">Saddar, Karachi</span>
              </div>
            </div>

            <div class="flex items-start gap-3 p-3 rounded-lg bg-slate-50 border border-slate-100">
              <div class="p-2 rounded-md bg-amber-100 text-amber-700 shrink-0">
                <UIcon name="i-lucide-star" class="w-5 h-5" aria-hidden="true" />
              </div>
              <div>
                <span class="block text-xs font-semibold text-slate-500 uppercase tracking-wider">Patient Rating</span>
                <span class="text-sm font-bold text-slate-900">{{ ratingValue.toFixed(1) }} / 5.0 (19 Reviews)</span>
              </div>
            </div>

            <div class="flex items-start gap-3 p-3 rounded-lg bg-slate-50 border border-slate-100">
              <div class="p-2 rounded-md bg-teal-100 text-teal-700 shrink-0">
                <UIcon name="i-lucide-clock" class="w-5 h-5" aria-hidden="true" />
              </div>
              <div>
                <span class="block text-xs font-semibold text-slate-500 uppercase tracking-wider">Today's Schedule</span>
                <span class="text-sm font-bold text-slate-900">{{ todayHoursSummary }}</span>
              </div>
            </div>

            <div class="flex items-start gap-3 p-3 rounded-lg bg-slate-50 border border-slate-100">
              <div class="p-2 rounded-md bg-cyan-100 text-cyan-700 shrink-0">
                <UIcon name="i-lucide-shield-check" class="w-5 h-5" aria-hidden="true" />
              </div>
              <div>
                <span class="block text-xs font-semibold text-slate-500 uppercase tracking-wider">Care Standard</span>
                <span class="text-sm font-bold text-slate-900">Sanitized & Gentle</span>
              </div>
            </div>

          </div>
        </div>
      </section>


      <!-- ABOUT BUSINESS INTRODUCTION SECTION -->
      <section id="about" class="scroll-mt-24 py-16 md:py-24 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-teal-100 text-teal-800 text-xs font-semibold">
                <UIcon name="i-lucide-info" class="w-3.5 h-3.5" aria-hidden="true" />
                <span>About {{ businessTitle }}</span>
              </div>
              
              <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
                Dedicated Dental Care Built on Trust, Hygiene & Patience
              </h2>

              <p class="text-slate-600 leading-relaxed">
                Located in Saddar, Karachi, <strong>{{ businessTitle }}</strong> is committed to providing professional oral healthcare in a clean, modern, and welcoming environment. We understand that visiting a dentist can feel intimidating, which is why our clinic prioritizes patient comfort, gentle procedures, and thorough explanations at every step.
              </p>

              <p class="text-slate-600 leading-relaxed">
                From routine cleanings and tooth whitening to comprehensive oral health examinations, Dr. Asif and our cooperative staff ensure every treatment is performed with meticulous attention to detail and sanitized equipment.
              </p>

              <div class="grid sm:grid-cols-2 gap-4 pt-2">
                <div class="p-4 rounded-xl bg-white border border-slate-200/80 shadow-xs">
                  <UIcon name="i-lucide-sparkles" class="w-6 h-6 text-teal-600 mb-2" aria-hidden="true" />
                  <h3 class="font-bold text-slate-900 text-base">Clear Explanations</h3>
                  <p class="text-xs text-slate-600 mt-1">Every procedure is clearly explained before starting so you feel completely at ease.</p>
                </div>
                
                <div class="p-4 rounded-xl bg-white border border-slate-200/80 shadow-xs">
                  <UIcon name="i-lucide-check-circle" class="w-6 h-6 text-teal-600 mb-2" aria-hidden="true" />
                  <h3 class="font-bold text-slate-900 text-base">Neat & Clean Tools</h3>
                  <p class="text-xs text-slate-600 mt-1">Impeccably maintained instruments ensuring optimal hygiene standards.</p>
                </div>
              </div>

            </div>

            <div class="lg:col-span-6">
              <div class="relative">
                <img 
                  src="https://images.unsplash.com/photo-1588776814546-1ffcf47267a5?q=80&w=800&auto=format&fit=crop"
                  alt="Doctor explaining dental procedure to patient at Asif Dental Clinic"
                  width="600"
                  height="400"
                  loading="lazy"
                  decoding="async"
                  referrerpolicy="no-referrer"
                  class="w-full h-96 object-cover rounded-2xl shadow-lg border border-slate-200"
                />
                
                <!-- Overlay Quote Badge -->
                <div class="absolute -bottom-6 -left-6 max-w-xs bg-white p-4 rounded-xl shadow-xl border border-slate-100 hidden sm:block">
                  <p class="text-xs italic text-slate-700">
                    "Dr. Asif explained everything clearly before starting the treatment... The procedure itself was painless."
                  </p>
                  <p class="text-xs font-bold text-slate-900 mt-2">— Verified Patient Review</p>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>


      <!-- SERVICES & OFFERINGS SECTION -->
      <section id="services" class="scroll-mt-24 py-16 md:py-24 bg-white border-t border-slate-200/80">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-teal-100 text-teal-800 text-xs font-semibold">
              <UIcon name="i-lucide-stethoscope" class="w-3.5 h-3.5" aria-hidden="true" />
              <span>Dental Services</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
              Comprehensive Oral Healthcare Services
            </h2>
            <p class="text-slate-600 text-base sm:text-lg text-pretty">
              We focus on precise, gentle, and preventive dental care tailored to help you maintain a bright, healthy smile.
            </p>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-8">
            <div 
              v-for="(service, idx) in servicesList" 
              :key="`service-${idx}`"
              class="bg-slate-50 hover:bg-white p-6 rounded-2xl border border-slate-200/80 hover:border-teal-300 shadow-xs hover:shadow-md transition-all flex flex-col justify-between"
            >
              <div>
                <div class="w-12 h-12 rounded-xl bg-teal-100 text-teal-700 flex items-center justify-center mb-5">
                  <UIcon :name="service.icon" class="w-6 h-6" aria-hidden="true" />
                </div>
                <h3 class="text-xl font-bold text-slate-900 mb-2">
                  {{ service.title }}
                </h3>
                <p class="text-sm text-slate-600 leading-relaxed mb-6">
                  {{ service.description }}
                </p>
              </div>

              <a 
                href="#contact" 
                class="inline-flex items-center gap-1.5 text-xs font-bold text-teal-700 hover:text-teal-800 focus:outline-hidden"
              >
                <span>Inquire About Service</span>
                <UIcon name="i-lucide-arrow-right" class="w-4 h-4" aria-hidden="true" />
              </a>
            </div>
          </div>

        </div>
      </section>


      <!-- WHY CHOOSE US SECTION -->
      <section id="why-us" class="scroll-mt-24 py-16 md:py-24 bg-slate-900 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-teal-500/20 text-teal-300 text-xs font-semibold">
              <UIcon name="i-lucide-award" class="w-3.5 h-3.5" aria-hidden="true" />
              <span>Why Choose Us</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold text-white tracking-tight">
              Patient Care Centered on Hygiene & Comfort
            </h2>
            <p class="text-slate-300 text-base sm:text-lg">
              Here is what patients frequently highlight when visiting Asif Dental Clinic in Saddar, Karachi.
            </p>
          </div>

          <div class="grid md:grid-cols-3 gap-8">
            
            <div class="bg-slate-800/80 p-8 rounded-2xl border border-slate-700 space-y-4">
              <div class="w-12 h-12 rounded-xl bg-teal-500/20 text-teal-400 flex items-center justify-center">
                <UIcon name="i-lucide-sparkles" class="w-6 h-6" aria-hidden="true" />
              </div>
              <h3 class="text-xl font-bold text-white">Gentle & Painless Procedures</h3>
              <p class="text-sm text-slate-300 leading-relaxed">
                Patient care is delivered with patience and precision, ensuring treatments are smoother and quicker than expected with minimal discomfort.
              </p>
            </div>

            <div class="bg-slate-800/80 p-8 rounded-2xl border border-slate-700 space-y-4">
              <div class="w-12 h-12 rounded-xl bg-teal-500/20 text-teal-400 flex items-center justify-center">
                <UIcon name="i-lucide-shield-check" class="w-6 h-6" aria-hidden="true" />
              </div>
              <h3 class="text-xl font-bold text-white">Impeccably Clean Clinic</h3>
              <p class="text-slate-300 text-sm leading-relaxed">
                Cleanliness and sanitized tools are maintained consistently, creating a reassuring and welcoming environment for every visitor.
              </p>
            </div>

            <div class="bg-slate-800/80 p-8 rounded-2xl border border-slate-700 space-y-4">
              <div class="w-12 h-12 rounded-xl bg-teal-500/20 text-teal-400 flex items-center justify-center">
                <UIcon name="i-lucide-clock" class="w-6 h-6" aria-hidden="true" />
              </div>
              <h3 class="text-xl font-bold text-white">Convenient Evening Hours</h3>
              <p class="text-slate-300 text-sm leading-relaxed">
                Open until 10:00 PM Monday through Saturday, making it easy to schedule dental consultations after work or school hours.
              </p>
            </div>

          </div>

        </div>
      </section>


      <!-- GALLERY SECTION -->
      <section v-if="galleryImages.length >= 3" id="gallery" class="scroll-mt-24 py-16 md:py-24 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-teal-100 text-teal-800 text-xs font-semibold">
              <UIcon name="i-lucide-camera" class="w-3.5 h-3.5" aria-hidden="true" />
              <span>Clinic Gallery</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
              A Look Inside Our Clinic & Care Environment
            </h2>
            <p class="text-slate-600 text-base">
              Clean facilities, patient comfort, and sanitized treatment spaces in Saddar, Karachi.
            </p>
          </div>

          <div class="grid sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div 
              v-for="(img, idx) in galleryImages" 
              :key="`gallery-img-${idx}`"
              class="group relative overflow-hidden rounded-2xl bg-slate-200 border border-slate-200 shadow-xs hover:shadow-md transition-all"
            >
              <img 
                :src="img.url" 
                :alt="img.alt"
                width="400"
                height="300"
                loading="lazy"
                decoding="async"
                referrerpolicy="no-referrer"
                class="w-full h-64 object-cover group-hover:scale-105 transition-transform duration-300"
                @error="handleImageError(img.url)"
              />
              <div v-if="img.isCustomer" class="absolute top-3 right-3 px-2.5 py-1 bg-slate-900/80 backdrop-blur-xs text-white text-xs font-medium rounded-md">
                Patient Submitted Photo
              </div>
            </div>
          </div>

        </div>
      </section>


      <!-- MID-PAGE CONVERSION BAND -->
      <section class="bg-gradient-to-r from-teal-700 to-cyan-800 text-white py-12 md:py-16">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row items-center justify-between gap-8">
            <div class="space-y-2 text-center md:text-left">
              <h2 class="text-2xl sm:text-3xl font-extrabold text-white">
                Ready for a Cleaner, Healthier Smile?
              </h2>
              <p class="text-teal-100 text-sm sm:text-base max-w-xl">
                Call {{ businessTitle }} directly or send an online enquiry to schedule your consultation in Saddar, Karachi.
              </p>
            </div>
            
            <div class="flex flex-col sm:flex-row items-center gap-4 shrink-0 w-full md:w-auto">
              <a 
                :href="cleanPhoneLink"
                class="w-full sm:w-auto text-center inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl bg-white text-teal-800 font-bold text-sm shadow-md hover:bg-teal-50 transition-colors"
              >
                <UIcon name="i-lucide-phone-call" class="w-4 h-4 text-teal-700" aria-hidden="true" />
                <span>Call {{ businessPhone }}</span>
              </a>
              <a 
                href="#contact"
                class="w-full sm:w-auto text-center inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl bg-teal-900/60 hover:bg-teal-900 text-white font-bold text-sm border border-teal-400/30 transition-colors"
              >
                <span>Send Message</span>
              </a>
            </div>
          </div>
        </div>
      </section>


      <!-- SELECTED REVIEWS SECTION -->
      <section id="reviews" class="scroll-mt-24 py-16 md:py-24 bg-white border-b border-slate-200/80">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="grid lg:grid-cols-12 gap-12 items-start mb-16">
            
            <!-- Left Summary Column -->
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-teal-100 text-teal-800 text-xs font-semibold">
                <UIcon name="i-lucide-message-square" class="w-3.5 h-3.5" aria-hidden="true" />
                <span>Patient Feedback</span>
              </div>
              
              <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
                Selected Reviews from Our Patients
              </h2>

              <p class="text-slate-600 text-base">
                Read real experiences shared by patients who visited {{ businessTitle }}.
              </p>

              <!-- Overall Score Box -->
              <div class="p-6 rounded-2xl bg-slate-50 border border-slate-200/80 flex items-center gap-6">
                <div class="text-center shrink-0">
                  <span class="block text-4xl font-extrabold text-slate-900">{{ ratingValue.toFixed(1) }}</span>
                  <div class="flex items-center justify-center gap-0.5 text-amber-400 my-1">
                    <UIcon v-for="s in 5" :key="`star-${s}`" name="i-lucide-star" class="w-4 h-4 fill-amber-400" aria-hidden="true" />
                  </div>
                  <span class="text-xs text-slate-500 font-medium">Out of 5.0</span>
                </div>
                
                <div class="grow space-y-1.5">
                  <div v-for="d in reviewDistribution" :key="`dist-${d.stars}`" class="flex items-center gap-2 text-xs">
                    <span class="w-3 font-medium text-slate-600">{{ d.stars }}</span>
                    <div class="grow h-2 rounded-full bg-slate-200 overflow-hidden">
                      <div class="h-full bg-amber-400 rounded-full" :style="{ width: `${d.percentage}%` }"></div>
                    </div>
                    <span class="w-6 text-right text-slate-500">{{ d.count }}</span>
                  </div>
                </div>
              </div>

              <div v-if="b?.link" class="pt-2">
                <a 
                  :href="googleMapsExternalUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center gap-2 text-sm font-semibold text-teal-700 hover:text-teal-800"
                >
                  <span>View reviews on Google Maps</span>
                  <UIcon name="i-lucide-external-link" class="w-4 h-4" aria-hidden="true" />
                </a>
              </div>

            </div>

            <!-- Right Reviews Cards Grid -->
            <div class="lg:col-span-7 grid sm:grid-cols-2 gap-6">
              <div 
                v-for="rev in processedReviews" 
                :key="rev.id"
                class="bg-slate-50 p-6 rounded-2xl border border-slate-200/80 shadow-xs flex flex-col justify-between space-y-4"
              >
                <div class="space-y-3">
                  <!-- Star Rating -->
                  <div class="flex items-center justify-between">
                    <div class="flex items-center gap-0.5 text-amber-400">
                      <UIcon 
                        v-for="st in 5" 
                        :key="`rev-star-${st}`"
                        name="i-lucide-star" 
                        class="w-4 h-4" 
                        :class="st <= rev.rating ? 'fill-amber-400 text-amber-400' : 'text-slate-300'"
                        aria-hidden="true" 
                      />
                    </div>
                    <span class="text-xs text-slate-400 font-medium">{{ rev.dateFormatted }}</span>
                  </div>

                  <!-- Review Body -->
                  <p class="text-sm text-slate-700 leading-relaxed italic">
                    "{{ expandedReviews[rev.id] || rev.text.length <= 180 ? rev.text : rev.text.slice(0, 180) + '...' }}"
                  </p>

                  <button 
                    v-if="rev.text.length > 180" 
                    type="button"
                    class="text-xs font-semibold text-teal-700 hover:underline focus:outline-hidden"
                    @click="toggleReviewExpand(rev.id)"
                  >
                    {{ expandedReviews[rev.id] ? 'Show less' : 'Read full review' }}
                  </button>
                </div>

                <!-- Reviewer Profile -->
                <div class="flex items-center gap-3 pt-3 border-t border-slate-200/60">
                  <UAvatar 
                    :src="rev.profilePic || undefined" 
                    :alt="rev.name" 
                    size="sm"
                    class="bg-teal-600 text-white font-bold"
                  >
                    {{ rev.initial }}
                  </UAvatar>
                  <div>
                    <span class="block text-sm font-bold text-slate-900">{{ rev.name }}</span>
                    <span class="block text-xs text-slate-500">Verified Patient</span>
                  </div>
                </div>

              </div>
            </div>

          </div>

        </div>
      </section>


      <!-- OPENING HOURS SECTION -->
      <section id="hours" class="scroll-mt-24 py-16 md:py-24 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto">
            
            <div class="text-center space-y-4 mb-12">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-teal-100 text-teal-800 text-xs font-semibold">
                <UIcon name="i-lucide-clock" class="w-3.5 h-3.5" aria-hidden="true" />
                <span>Clinic Schedule</span>
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
                Opening Hours
              </h2>
              <p class="text-slate-600 text-base">
                We offer evening availability six days a week for your convenience.
              </p>
            </div>

            <div class="bg-white rounded-2xl border border-slate-200/80 shadow-sm overflow-hidden">
              <div class="p-6 sm:p-8 divide-y divide-slate-100">
                <div 
                  v-for="item in openHoursMap" 
                  :key="item.day"
                  class="py-3.5 flex items-center justify-between text-sm sm:text-base"
                  :class="item.isToday ? 'bg-teal-50/70 -mx-6 sm:-mx-8 px-6 sm:px-8 font-semibold text-teal-900' : 'text-slate-700'"
                >
                  <div class="flex items-center gap-2">
                    <span>{{ item.day }}</span>
                    <UBadge 
                      v-if="item.isToday" 
                      color="primary"
                      variant="solid" 
                      class="text-[10px] px-2 py-0.5 rounded-full bg-teal-600 text-white"
                    >
                      Today
                    </UBadge>
                  </div>
                  <span class="font-medium text-slate-900">{{ item.hours }}</span>
                </div>
              </div>
              
              <div class="p-4 bg-slate-100 border-t border-slate-200/80 text-center text-xs text-slate-600">
                <UIcon name="i-lucide-info" class="w-3.5 h-3.5 inline mr-1 text-teal-600" aria-hidden="true" />
                <span>Timezone: Asia/Karachi (PKT). Walk-ins welcome; appointments recommended.</span>
              </div>
            </div>

          </div>
        </div>
      </section>


      <!-- LOCATION & MAP SECTION -->
      <section id="location" class="scroll-mt-24 py-16 md:py-24 bg-white border-t border-slate-200/80">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="grid lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-teal-100 text-teal-800 text-xs font-semibold">
                <UIcon name="i-lucide-map-pin" class="w-3.5 h-3.5" aria-hidden="true" />
                <span>Location & Directions</span>
              </div>
              
              <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
                Conveniently Located in Saddar, Karachi
              </h2>

              <p class="text-slate-600 text-base leading-relaxed">
                Asif Dental Clinic is situated in the central district of Saddar, Karachi. Our central position provides easy access for patients traveling from across the city.
              </p>

              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-map-pin" class="w-5 h-5 text-teal-600 shrink-0 mt-0.5" aria-hidden="true" />
                  <div>
                    <span class="block font-bold text-slate-900 text-sm">Address</span>
                    <span class="text-sm text-slate-600">{{ businessAddress }}</span>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-phone" class="w-5 h-5 text-teal-600 shrink-0 mt-0.5" aria-hidden="true" />
                  <div>
                    <span class="block font-bold text-slate-900 text-sm">Telephone</span>
                    <a :href="cleanPhoneLink" class="text-sm text-teal-700 hover:underline">{{ businessPhone }}</a>
                  </div>
                </div>
              </div>

              <div class="pt-4 flex flex-wrap gap-4">
                <a 
                  :href="googleMapsExternalUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center gap-2 px-5 py-3 rounded-xl bg-teal-600 hover:bg-teal-700 text-white font-semibold text-sm shadow-xs transition-colors"
                >
                  <UIcon name="i-lucide-navigation" class="w-4 h-4" aria-hidden="true" />
                  <span>Get Directions on Google Maps</span>
                </a>
              </div>

            </div>

            <!-- Google Maps Embed Column -->
            <div class="lg:col-span-7">
              <div class="rounded-2xl border border-slate-200 overflow-hidden shadow-md bg-slate-100 h-96 relative">
                <iframe 
                  :src="googleMapsEmbedUrl"
                  width="100%" 
                  height="100%" 
                  style="border:0;" 
                  allowfullscreen 
                  loading="lazy" 
                  referrerpolicy="no-referrer-when-downgrade"
                  title="Asif Dental Clinic Location Map"
                  class="w-full h-full"
                ></iframe>
              </div>
            </div>

          </div>

        </div>
      </section>


      <!-- FAQ SECTION -->
      <section id="faq" class="scroll-mt-24 py-16 md:py-24 bg-slate-50">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center space-y-4 mb-12">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-teal-100 text-teal-800 text-xs font-semibold">
              <UIcon name="i-lucide-help-circle" class="w-3.5 h-3.5" aria-hidden="true" />
              <span>Got Questions?</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
              Frequently Asked Questions
            </h2>
            <p class="text-slate-600 text-base">
              Find answers to common questions about visiting Asif Dental Clinic.
            </p>
          </div>

          <div class="bg-white rounded-2xl border border-slate-200/80 p-6 shadow-xs">
            <UAccordion :items="accordionItems" class="space-y-4">
              <template #default="{ item, open }">
                <button 
                  type="button" 
                  class="flex items-center justify-between w-full p-4 font-bold text-left text-slate-900 bg-slate-50 hover:bg-teal-50/50 rounded-xl transition-colors focus:outline-hidden"
                >
                  <span>{{ item.label }}</span>
                  <UIcon 
                    name="i-lucide-chevron-down" 
                    class="w-5 h-5 text-slate-500 transition-transform duration-200"
                    :class="{ 'rotate-180 text-teal-600': open }"
                    aria-hidden="true"
                  />
                </button>
              </template>
              <template #item="{ item }">
                <p class="p-4 text-slate-600 text-sm leading-relaxed">
                  {{ item.content }}
                </p>
              </template>
            </UAccordion>
          </div>

        </div>
      </section>


      <!-- CONTACT SECTION & FORM -->
      <section id="contact" class="scroll-mt-24 py-16 md:py-24 bg-white border-t border-slate-200/80">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="grid lg:grid-cols-12 gap-12">
            
            <!-- Direct Contact Info -->
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-teal-100 text-teal-800 text-xs font-semibold">
                <UIcon name="i-lucide-mail" class="w-3.5 h-3.5" aria-hidden="true" />
                <span>Contact Us</span>
              </div>
              
              <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
                Get in Touch with Asif Dental Clinic
              </h2>

              <p class="text-slate-600 text-base leading-relaxed">
                Have questions regarding dental services, teeth whitening, or opening hours? Call us directly or fill out the form to prepare an email message to our clinic.
              </p>

              <div class="space-y-4 pt-4">
                <div class="p-4 rounded-xl bg-slate-50 border border-slate-200/80 flex items-center gap-4">
                  <div class="w-10 h-10 rounded-lg bg-teal-100 text-teal-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone-call" class="w-5 h-5" aria-hidden="true" />
                  </div>
                  <div>
                    <span class="block text-xs text-slate-500 font-medium">Direct Telephone</span>
                    <a :href="cleanPhoneLink" class="text-base font-bold text-slate-900 hover:text-teal-700">{{ businessPhone }}</a>
                  </div>
                </div>

                <div class="p-4 rounded-xl bg-slate-50 border border-slate-200/80 flex items-center gap-4">
                  <div class="w-10 h-10 rounded-lg bg-teal-100 text-teal-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="w-5 h-5" aria-hidden="true" />
                  </div>
                  <div>
                    <span class="block text-xs text-slate-500 font-medium">Clinic Address</span>
                    <span class="text-base font-bold text-slate-900">{{ businessAddress }}</span>
                  </div>
                </div>
              </div>

            </div>

            <!-- Native HTML Contact Form -->
            <div class="lg:col-span-7">
              <div class="bg-slate-50 p-6 sm:p-8 rounded-2xl border border-slate-200/80 shadow-xs">
                
                <h3 class="text-xl font-bold text-slate-900 mb-1">Send an Online Enquiry</h3>
                <p class="text-xs text-slate-500 mb-6">
                  Fill in your details below. Submitting this form prepares a message in your device's email app.
                </p>

                <form @submit.prevent="handleFormSubmit" class="space-y-4" novalidate>
                  
                  <!-- Honeypot spam protection -->
                  <div class="sr-only" aria-hidden="true">
                    <label for="website-hp">Website</label>
                    <input 
                      id="website-hp" 
                      type="text" 
                      v-model="formState.website" 
                      tabindex="-1" 
                      autocomplete="off" 
                    />
                  </div>

                  <div>
                    <label for="form-name" class="block text-xs font-bold text-slate-700 uppercase tracking-wider mb-1">
                      Full Name <span class="text-red-500">*</span>
                    </label>
                    <input 
                      id="form-name"
                      type="text"
                      v-model="formState.name"
                      maxlength="100"
                      autocomplete="name"
                      required
                      class="w-full px-4 py-2.5 rounded-lg border border-slate-300 bg-white text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-teal-500 focus:border-transparent"
                      :class="{ 'border-red-500': formErrors.name }"
                      :aria-invalid="!!formErrors.name"
                      aria-describedby="name-error"
                    />
                    <span id="name-error" v-if="formErrors.name" class="text-xs text-red-600 mt-1 block">
                      {{ formErrors.name }}
                    </span>
                  </div>

                  <div class="grid sm:grid-cols-2 gap-4">
                    <div>
                      <label for="form-email" class="block text-xs font-bold text-slate-700 uppercase tracking-wider mb-1">
                        Email Address <span class="text-red-500">*</span>
                      </label>
                      <input 
                        id="form-email"
                        type="email"
                        v-model="formState.email"
                        maxlength="254"
                        autocomplete="email"
                        required
                        class="w-full px-4 py-2.5 rounded-lg border border-slate-300 bg-white text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-teal-500 focus:border-transparent"
                        :class="{ 'border-red-500': formErrors.email }"
                        :aria-invalid="!!formErrors.email"
                        aria-describedby="email-error"
                      />
                      <span id="email-error" v-if="formErrors.email" class="text-xs text-red-600 mt-1 block">
                        {{ formErrors.email }}
                      </span>
                    </div>

                    <div>
                      <label for="form-phone" class="block text-xs font-bold text-slate-700 uppercase tracking-wider mb-1">
                        Phone Number <span class="text-slate-400 font-normal">(Optional)</span>
                      </label>
                      <input 
                        id="form-phone"
                        type="tel"
                        v-model="formState.phone"
                        maxlength="30"
                        autocomplete="tel"
                        class="w-full px-4 py-2.5 rounded-lg border border-slate-300 bg-white text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-teal-500 focus:border-transparent"
                        :class="{ 'border-red-500': formErrors.phone }"
                        :aria-invalid="!!formErrors.phone"
                        aria-describedby="phone-error"
                      />
                      <span id="phone-error" v-if="formErrors.phone" class="text-xs text-red-600 mt-1 block">
                        {{ formErrors.phone }}
                      </span>
                    </div>
                  </div>

                  <div>
                    <label for="form-message" class="block text-xs font-bold text-slate-700 uppercase tracking-wider mb-1">
                      Your Message <span class="text-red-500">*</span>
                    </label>
                    <textarea 
                      id="form-message"
                      rows="4"
                      v-model="formState.message"
                      maxlength="2000"
                      required
                      class="w-full px-4 py-2.5 rounded-lg border border-slate-300 bg-white text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-teal-500 focus:border-transparent"
                      :class="{ 'border-red-500': formErrors.message }"
                      :aria-invalid="!!formErrors.message"
                      aria-describedby="message-error"
                    ></textarea>
                    <span id="message-error" v-if="formErrors.message" class="text-xs text-red-600 mt-1 block">
                      {{ formErrors.message }}
                    </span>
                  </div>

                  <div class="pt-2">
                    <button 
                      type="submit"
                      :disabled="formStatus === 'sending'"
                      class="w-full sm:w-auto px-6 py-3.5 rounded-xl bg-teal-600 hover:bg-teal-700 text-white font-bold text-sm shadow-sm hover:shadow transition-all focus:outline-hidden focus:ring-2 focus:ring-teal-500 focus:ring-offset-2 disabled:opacity-50"
                    >
                      <span v-if="formStatus === 'sending'">Preparing Email...</span>
                      <span v-else>Open Email App to Send</span>
                    </button>
                    
                    <p class="text-[11px] text-slate-500 mt-2">
                      This form opens your default email client with your message prepared.
                    </p>
                  </div>

                  <!-- Feedback Alert Box -->
                  <div 
                    v-if="formFeedbackMessage" 
                    aria-live="polite"
                    class="p-4 rounded-lg text-xs leading-relaxed font-medium mt-4"
                    :class="formStatus === 'success' ? 'bg-emerald-50 text-emerald-800 border border-emerald-200' : 'bg-red-50 text-red-800 border border-red-200'"
                  >
                    {{ formFeedbackMessage }}
                  </div>

                </form>

              </div>
            </div>

          </div>

        </div>
      </section>

    </main>

    <!-- FOOTER -->
    <footer class="bg-slate-900 text-slate-300 pt-16 pb-24 md:pb-16 border-t border-slate-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-10 pb-12 border-b border-slate-800">
          
          <!-- Col 1: Business Summary -->
          <div class="space-y-4">
            <div class="flex items-center gap-3">
              <div class="w-8 h-8 rounded-lg bg-teal-500/20 text-teal-400 flex items-center justify-center font-bold">
                <UIcon name="i-lucide-activity" class="w-5 h-5" aria-hidden="true" />
              </div>
              <span class="text-lg font-bold text-white">{{ businessTitle }}</span>
            </div>
            <p class="text-xs text-slate-400 leading-relaxed">
              Professional, gentle, and clean dental care located in Saddar, Karachi. Serving patients with modern equipment, evening hours, and patient-first comfort.
            </p>
          </div>

          <!-- Col 2: Quick Links -->
          <div>
            <h4 class="text-xs font-bold text-white uppercase tracking-wider mb-4">Quick Navigation</h4>
            <ul class="space-y-2 text-xs">
              <li><a href="#about" class="hover:text-teal-400 transition-colors">About Clinic</a></li>
              <li><a href="#services" class="hover:text-teal-400 transition-colors">Services Offered</a></li>
              <li><a href="#why-us" class="hover:text-teal-400 transition-colors">Why Choose Us</a></li>
              <li><a href="#gallery" class="hover:text-teal-400 transition-colors">Clinic Gallery</a></li>
              <li><a href="#reviews" class="hover:text-teal-400 transition-colors">Patient Reviews</a></li>
              <li><a href="#faq" class="hover:text-teal-400 transition-colors">FAQ</a></li>
            </ul>
          </div>

          <!-- Col 3: Hours Summary -->
          <div>
            <h4 class="text-xs font-bold text-white uppercase tracking-wider mb-4">Opening Hours</h4>
            <ul class="space-y-1.5 text-xs text-slate-400">
              <li class="flex justify-between"><span class="text-slate-300">Mon - Sat:</span> <span>11:00 AM – 10:00 PM</span></li>
              <li class="flex justify-between"><span class="text-slate-300">Sunday:</span> <span>11:00 AM – 8:00 PM</span></li>
            </ul>
          </div>

          <!-- Col 4: Contact & Directions -->
          <div>
            <h4 class="text-xs font-bold text-white uppercase tracking-wider mb-4">Contact & Location</h4>
            <p class="text-xs text-slate-400 mb-2">{{ businessAddress }}</p>
            <p class="text-xs text-slate-300 font-semibold mb-4">{{ businessPhone }}</p>
            <a 
              :href="googleMapsExternalUrl" 
              target="_blank" 
              rel="noopener noreferrer"
              class="inline-flex items-center gap-1.5 text-xs text-teal-400 hover:underline"
            >
              <span>View Google Maps</span>
              <UIcon name="i-lucide-external-link" class="w-3.5 h-3.5" aria-hidden="true" />
            </a>
          </div>

        </div>

        <div class="pt-8 flex flex-col sm:flex-row items-center justify-between text-xs text-slate-500 gap-4">
          <p>© {{ new Date().getFullYear() }} {{ businessTitle }}. All rights reserved.</p>
          <p>Saddar, Karachi, Pakistan</p>
        </div>

      </div>
    </footer>

    <!-- MOBILE STICKY ACTION BAR -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-40 bg-white/95 backdrop-blur-md border-t border-slate-200 p-3 shadow-lg pb-[env(safe-area-inset-bottom)]">
      <div class="grid grid-cols-2 gap-3">
        <a 
          :href="cleanPhoneLink"
          class="flex items-center justify-center gap-2 py-3 px-4 rounded-xl bg-teal-600 text-white font-bold text-xs shadow-xs"
        >
          <UIcon name="i-lucide-phone-call" class="w-4 h-4" aria-hidden="true" />
          <span>Call Now</span>
        </a>
        
        <a 
          :href="googleMapsExternalUrl"
          target="_blank"
          rel="noopener noreferrer"
          class="flex items-center justify-center gap-2 py-3 px-4 rounded-xl bg-slate-900 text-white font-bold text-xs shadow-xs"
        >
          <UIcon name="i-lucide-navigation" class="w-4 h-4 text-teal-400" aria-hidden="true" />
          <span>Directions</span>
        </a>
      </div>
    </div>

  </div>
</template>
