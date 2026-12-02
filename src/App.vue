<script setup>
import { computed, ref, watch } from 'vue'

const activeCategory = ref('همه')
const search = ref('')
const categoryScroller = ref(null)

// سبد سفارش: اطلاعات در مرورگر کاربر ذخیره می‌شود
const CART_STORAGE_KEY = 'cafe-chi-cart'

const readCart = () => {
  try {
    const savedCart = localStorage.getItem(CART_STORAGE_KEY)
    const parsedCart = savedCart ? JSON.parse(savedCart) : []

    return Array.isArray(parsedCart)
      ? parsedCart.filter(
          (item) =>
            item &&
            typeof item.id === 'string' &&
            typeof item.name === 'string' &&
            typeof item.image === 'string' &&
            Number.isFinite(Number(item.price)) &&
            Number.isInteger(Number(item.quantity)) &&
            Number(item.quantity) > 0,
        )
      : []
  } catch {
    return []
  }
}

const cart = ref(readCart())
const isCartOpen = ref(false)

watch(
  cart,
  (newCart) => {
    try {
      localStorage.setItem(CART_STORAGE_KEY, JSON.stringify(newCart))
    } catch (error) {
      console.error('ذخیره سبد سفارش انجام نشد:', error)
    }
  },
  { deep: true },
)

const toEnglishDigits = (value) =>
  String(value)
    .replace(/[۰-۹]/g, (digit) => '۰۱۲۳۴۵۶۷۸۹'.indexOf(digit))
    .replace(/[٠-٩]/g, (digit) => '٠١٢٣٤٥٦٧٨٩'.indexOf(digit))

const getNumericPrice = (value) => {
  const normalized = toEnglishDigits(value).replace(/[,٬\s]/g, '')

  // قیمت‌های بازه‌ای مثل «۸۰ - ۱۰۰» و موارد استعلامی
  // تا زمان مشخص شدن قیمت دقیق قابل ثبت سفارش نیستند.
  if (!normalized || !/^\d+(\.\d+)?$/.test(normalized)) return null

  const price = Number(normalized)
  return Number.isFinite(price) && price > 0 ? price : null
}

const formatPrice = (value) => new Intl.NumberFormat('fa-IR').format(Number(value) || 0)

const cartCount = computed(() => cart.value.reduce((total, item) => total + item.quantity, 0))

const cartTotal = computed(() =>
  cart.value.reduce((total, item) => total + item.price * item.quantity, 0),
)

const addToCart = (item) => {
  if (item.numericPrice === null) return

  const existingItem = cart.value.find((cartItem) => cartItem.id === item.id)

  if (existingItem) {
    existingItem.quantity += 1
  } else {
    cart.value.push({
      id: item.id,
      name: item.name,
      image: item.image,
      price: item.numericPrice,
      quantity: 1,
    })
  }

  isCartOpen.value = true
}

const increaseQuantity = (itemId) => {
  const item = cart.value.find((cartItem) => cartItem.id === itemId)
  if (item) item.quantity += 1
}

const decreaseQuantity = (itemId) => {
  const item = cart.value.find((cartItem) => cartItem.id === itemId)
  if (!item) return

  if (item.quantity <= 1) {
    removeFromCart(itemId)
  } else {
    item.quantity -= 1
  }
}

const removeFromCart = (itemId) => {
  cart.value = cart.value.filter((item) => item.id !== itemId)
}

const clearCart = () => {
  cart.value = []
}

const categories = [
  'همه',
  'قهوه',
  'چای',
  'دمنوش',
  'آیس کافی',
  'شیک',
  'موکتل',
  'شربت',
  'بستنی',
  'صبحانه',
  'نیمرو و املت',
  'پیش‌غذا و غذا',
]

// تصاویر محصولات
const images = {
  قهوه: [
    'photo-1442512595331-e89e73853f31',
    'photo-1495474472287-4d71bcdd2085',
    'photo-1509042239860-f550ce710b93',
    'photo-1511920170033-f8396924c348',
    'photo-1461023058943-07fcbe16d735',
  ],

  چای: [
    'photo-1544787219-7f47ccb76574',
    'photo-1576092768241-dec231879fc3',
    'photo-1540555700478-4be289fbecef',
  ],

  دمنوش: [
    'photo-1544787219-7f47ccb76574',
    'photo-1576092768241-dec231879fc3',
    'photo-1515823064-d6e0c04616a7',
  ],

  'آیس کافی': [
    'photo-1517701604599-bb29b565090c',
    'photo-1461023058943-07fcbe16d735',
    'photo-1498804103079-a6351b050096',
    'photo-1511920170033-f8396924c348',
  ],

  شیک: [
    'photo-1572490122747-3968b75cc699',
    'photo-1541658016709-82535e94bc69',
    'photo-1553787499-6f9133860278',
  ],

  موکتل: [
    'photo-1513558161293-cdaf765edfd4',
    'photo-1536935338788-846bb9981813',
    'photo-1544145945-f90425340c7e',
  ],

  شربت: ['photo-1513558161293-cdaf765edfd4', 'photo-1544145945-f90425340c7e'],

  بستنی: [
    'photo-1563805042-7684c019e1cb',
    'photo-1501446529957-6226bd447c46',
    'photo-1497034825429-c343d7c6a68f',
  ],

  صبحانه: [
    'photo-1533089860892-a7c6f0a88666',
    'photo-1525351484163-7529414344d8',
    'photo-1528207776546-365bb710ee93',
  ],

  'نیمرو و املت': [
    'photo-1525351484163-7529414344d8',
    'photo-1528207776546-365bb710ee93',
    'photo-1533089860892-a7c6f0a88666',
  ],

  'پیش‌غذا و غذا': [
    'photo-1513104890138-7c749659a591',
    'photo-1568901346375-23c9450c58cd',
    'photo-1573080496219-bb080dd4f877',
    'photo-1555939594-58d7cb561ad1',
    'photo-1565299624946-b28f40a0ae38',
    'photo-1550547660-d9450f859349',
  ],
}

// اطلاعات منو
const menu = [
  {
    category: 'قهوه',
    items: [
      ['اسپرسو روبوستا', '۱۰۰'],
      ['اسپرسو عربیکا', '۱۳۰'],
      ['اسپیرلوکس', '۱۵۰'],
      ['آمریکانو', '۱۳۰'],
      ['لاته', '۱۶۰'],
      ['لاته طعم‌دار', '۲۲۰'],
      ['کاپوچینو', '۲۷۰'],
      ['هات چاکلت', '۲۲۰'],
      ['وایت چاکلت', '۱۷۰'],
      ['نسکافه', '۱۷۰'],
      ['پیچی چاکلت', '۱۹۰'],
      ['استیکر چاکلت', '۲۰۰'],
      ['کورتادو', '۱۵۰'],
      ['داکونا', '۱۷۰'],
      ['ماکیاتو', '۱۸۰'],
      ['موکا', '۱۸۰'],
      ['قهوه ترک', '۱۶۰'],
      ['قهوه یونانی', '۱۷۰'],
      ['آفوگاتو', '۱۷۰'],
      ['قهوه پدری', '۲۲۰'],
    ],
  },

  {
    category: 'چای',
    items: [
      ['چای مراکشی', '۱۷۰'],
      ['چای ترش و زنجبیل', '۱۴۰'],
      ['چای سبز و گل سرخ', '۱۵۰'],
      ['چای ماسالا', '۱۷۰'],
      ['چای کرک', '۱۷۰'],
      ['چای ماچا', '۲۲۰'],
      ['چای اسپیرولینا', '۲۷۰'],
      ['چای تارو', '۲۲۰'],
    ],
  },

  {
    category: 'دمنوش',
    items: [
      ['گل گاوزبان و بابونه', '۱۲۰'],
      ['دانچیبا و نعنا', '۱۳۰'],
      ['بهار نارنج و به لیمو', '۱۴۰'],
      ['آویشن و پونه', '۱۴۰'],
      ['آرمنوش', '۱۷۰'],
      ['سنبل‌الطیب و اسطوخودوس', '۱۴۰'],
    ],
  },

  {
    category: 'آیس کافی',
    items: [
      ['آیس آمریکانو', '۱۴۰'],
      ['آیس لاته', '۱۷۰'],
      ['آیس لاته طعم‌دار', '۱۹۰'],
      ['آیس ماکیاتو', '۱۹۰'],
      ['آیس موکا', '۱۹۰'],
      ['آیس توت فرنگی', '۱۹۰'],
      ['آیس ماچا', '۲۲۰'],
      ['آیس نوتلا', '۲۳۰'],
      ['آیس فرایه', '۲۰۰'],
      ['آیس اسپیرولینا', '۲۸۰'],
      ['آیس تارو', '۲۳۰'],
      ['آیس لوتوس', '۲۳۰'],
      ['کافه گلاسه', '۲۵۰'],
    ],
  },

  {
    category: 'شیک',
    items: [
      ['شیک وانیل', '۲۱۰'],
      ['شیک شکلات', '۲۱۰'],
      ['شیک توت فرنگی', '۲۱۰'],
      ['شیک استوایی', '۲۲۰'],
      ['شیک نسکافه', '۲۲۰'],
      ['شیک نوتلا', '۲۵۰'],
      ['شیک اورئو', '۲۴۰'],
      ['شیک معجون', '۳۰۰'],
      ['شیک موز شکلات', '۲۵۰'],
      ['شیک کارامل', '۲۲۰'],
      ['شیک قهوه', '۲۵۰'],
      ['شیک بادام زمینی', '۲۵۰'],
      ['شیک نوستالژی', '۲۷۰'],
      ['شیک اسمارتیز', '۲۳۰'],
    ],
  },

  {
    category: 'موکتل',
    items: [
      ['اوشن دیپ', '۲۴۰'],
      ['لوکا', '۲۲۰'],
      ['موهیتو', '۱۸۰'],
      ['رد موهیتو', '۲۲۰'],
      ['بلو هاوایی', '۲۰۰'],
      ['سان ست', '۲۰۰'],
      ['روی راجرز', '۳۰۰'],
      ['لوسیفر', '۲۲۰'],
      ['جامائیکایی', '۲۲۰'],
      ['لیما جوی', '۲۷۰'],
    ],
  },

  {
    category: 'شربت',
    items: [
      ['سکنجبین', '۱۳۰'],
      ['بهار نارنج', '۱۳۰'],
      ['زعفران', '۱۵۰'],
      ['میکس', '۱۸۰'],
    ],
  },

  {
    category: 'بستنی',
    items: [
      ['معجون', ''],
      ['هوچ بستنی', ''],
      ['بستنی اسکوپی', '۲۷۰'],
      ['اسموتی', ''],
    ],
  },

  {
    category: 'صبحانه',
    items: [
      ['نیمرو', '۱۵۰'],
      ['نیمرو شکاری', '۲۰۰'],
      ['نیمرو قیساوا', '۲۰۰'],
      ['نیمرو و تن ماهی', '۲۵۰'],
      ['نیمرو قارچ و سوسیس', '۲۲۰'],
      ['صبحانه انگلیسی', '۵۵۰'],
      ['صبحانه ایرانی', '۴۵۰'],
      ['صبحانه آمریکایی', '۴۰۰'],
    ],
  },

  {
    category: 'نیمرو و املت',
    items: [
      ['املت ربی', '۱۷۰'],
      ['املت گوجه', '۲۲۰'],
      ['املت پنیر', '۲۲۰'],
      ['املت تن ماهی', '۲۷۰'],
      ['املت قارچ و سوسیس', '۲۵۰'],
      ['املت شکاری', '۲۲۰'],
      ['املت بیف اسپایسی', '۵۵۰'],
      ['املت قارچ', '۲۰۰'],
      ['املت سیب زمینی', '۲۰۰'],
      ['املت شاپوری', '۲۲۰'],
      ['املت شاهی', '۳۲۰'],
    ],
  },

  {
    category: 'پیش‌غذا و غذا',
    items: [
      ['سیب زمینی ساده', '۲۵۰'],
      ['سیب ویژه', '۴۰۰'],
      ['چیپس و پنیر ویژه', '۴۰۰'],
      ['چیپس و پنیر', '۲۵۰'],
      ['اسنک', '۱۸۰'],
      ['سیب رویال', '۴۵۰'],
      ['سوخاری کیلویی', '۴۵۰'],
      ['سالاد سزار', '۴۵۰'],
      ['پاستا', '۴۸۰'],
      ['ساندویچ کراکف', '۳۵۰'],
      ['رویال برگر', '۴۵۰'],
      ['ساندویچ فیله', '۳۵۰'],
      ['ساندویچ ژامبون', '۳۰۰'],
      ['بندری پرسی', '۲۵۰'],
      ['ساندویچ بمب', '۴۵۰'],
    ],
  },
]

const getImage = (category, index) => {
  const list = images[category] || images['قهوه']
  const imageId = list[index % list.length]

  return `https://images.unsplash.com/${imageId}?auto=format&fit=crop&w=600&q=85`
}

const filteredItems = computed(() => {
  const query = search.value.trim()

  return menu
    .filter((group) => activeCategory.value === 'همه' || activeCategory.value === group.category)
    .map((group) => ({
      ...group,
      items: group.items
        .map(([name, price], index) => ({
          id: `${group.category}-${name}`,
          name,
          price,
          numericPrice: getNumericPrice(price),
          image: getImage(group.category, index),
        }))
        .filter((item) => item.name.includes(query)),
    }))
    .filter((group) => group.items.length)
})

const selectCategory = (category) => {
  activeCategory.value = category
}

const scrollCategories = (direction) => {
  if (!categoryScroller.value) return

  categoryScroller.value.scrollBy({
    left: direction === 'right' ? 220 : -220,
    behavior: 'smooth',
  })
}

const clearSearch = () => {
  search.value = ''
  activeCategory.value = 'همه'
}
</script>

<template>
  <main dir="rtl" class="min-h-screen overflow-hidden bg-[#f8f5ed] text-[#49372b]">
    <!-- HEADER -->
    <header class="sticky top-0 z-40 border-b border-[#e9dfd3] bg-[#f8f5ed]/95 backdrop-blur-xl">
      <div class="mx-auto flex max-w-7xl items-center justify-between px-5 py-4 sm:px-8">
        <div class="flex items-center gap-3">
          <img
            src="/image/Vintage Botanical Coffee Emblem (1).png"
            alt="Cafe Chi"
            class="size-12 rounded-full border border-[#e5d5c2] object-cover"
          />

          <div>
            <p class="text-[9px] font-bold tracking-[3px] text-[#9b795e]">CAFE CHI</p>

            <h1 class="mt-1 text-xl font-black text-[#49372b] sm:text-2xl">کافه‌چی</h1>
          </div>
        </div>

        <div class="flex items-center gap-3">
          <div class="hidden text-left sm:block">
            <p class="text-xs font-medium text-[#8c7867]">تجربه‌ای از طعم و آرامش</p>

            <p class="mt-1 text-[10px] tracking-wider text-[#b19b84]">COFFEE • FOOD • MOMENTS</p>
          </div>

          <button
            @click="isCartOpen = true"
            type="button"
            class="relative flex h-11 items-center gap-2 rounded-xl border border-[#e4d6c7] bg-[#fffdf9] px-3 text-xs font-bold text-[#76533c] shadow-sm transition hover:border-[#a47d5d]"
            aria-label="مشاهده سبد سفارش"
          >
            <svg
              class="h-5 w-5"
              viewBox="0 0 24 24"
              fill="none"
              stroke="currentColor"
              stroke-width="1.8"
            >
              <path d="M3 3h2l2.2 11.2a2 2 0 0 0 2 1.6h7.9a2 2 0 0 0 2-1.6L21 7H6" />
              <circle cx="10" cy="20" r="1" />
              <circle cx="18" cy="20" r="1" />
            </svg>
            <span class="hidden sm:inline">سبد سفارش</span>
            <span
              class="flex min-w-5 h-5 items-center justify-center rounded-full bg-[#76533c] px-1 text-[10px] text-white"
            >
              {{ cartCount }}
            </span>
          </button>
        </div>
      </div>
    </header>

    <!-- INTRO -->
    <section class="mx-auto max-w-7xl px-5 pt-10 sm:px-8 sm:pt-16">
      <div class="mb-9">
        <div
          class="mb-4 inline-flex items-center gap-2 rounded-full border border-[#e7d9c9] bg-[#f1e9df] px-4 py-2"
        >
          <span class="h-1.5 w-1.5 rounded-full bg-[#98704f]"></span>

          <span class="text-[10px] font-bold tracking-wide text-[#8b6c53]">
            به کافه‌چی خوش آمدید
          </span>
        </div>

        <h2 class="text-3xl font-black leading-[1.7] tracking-tight text-[#49372b] sm:text-5xl">
          طعم لحظه‌های خوب
        </h2>

        <p class="mt-3 max-w-lg text-sm leading-8 text-[#948371]">
          از میان نوشیدنی‌ها و خوراکی‌های مورد علاقه‌ات انتخاب کن و از لحظه‌هات لذت ببر.
        </p>
      </div>

      <!-- SEARCH -->
      <div class="relative mb-9">
        <svg
          class="absolute right-4 top-1/2 h-5 w-5 -translate-y-1/2 text-[#a58e79]"
          viewBox="0 0 24 24"
          fill="none"
          stroke="currentColor"
          stroke-width="1.7"
        >
          <circle cx="11" cy="11" r="7" />
          <path d="m16 16 4 4" />
        </svg>

        <input
          v-model="search"
          type="text"
          placeholder="نام نوشیدنی یا غذای مورد نظرت را جستجو کن..."
          class="h-14 w-full rounded-2xl border border-[#e8ded2] bg-[#fffdf9] px-12 text-xs text-[#49372b] shadow-sm shadow-[#76533c]/5 outline-none transition placeholder:text-[#b3a493] focus:border-[#a47d5d] focus:ring-4 focus:ring-[#76533c]/5 sm:text-sm"
        />

        <button
          v-if="search"
          @click="search = ''"
          class="absolute left-4 top-1/2 -translate-y-1/2 text-sm text-[#9b8169] hover:text-[#76533c]"
          aria-label="پاک کردن جستجو"
        >
          ✕
        </button>
      </div>

      <!-- CATEGORY FILTER -->
      <div class="mb-11">
        <div class="mb-4 flex items-center justify-between">
          <div>
            <h3 class="text-base font-black text-[#49372b]">دسته‌بندی منو</h3>

            <p class="mt-1 text-[11px] text-[#a18d79]">دسته مورد علاقه‌ات را انتخاب کن</p>
          </div>

          <!-- MOBILE SCROLL BUTTONS -->
          <div class="flex items-center gap-2 sm:hidden">
            <button
              @click="scrollCategories('right')"
              aria-label="اسکرول به راست"
              class="flex h-9 w-9 items-center justify-center rounded-xl border border-[#e4d6c7] bg-[#fffdf9] text-[#76533c] transition active:scale-95"
            >
              <svg
                class="h-4 w-4"
                viewBox="0 0 24 24"
                fill="none"
                stroke="currentColor"
                stroke-width="2"
              >
                <path d="m9 18 6-6-6-6" />
              </svg>
            </button>

            <button
              @click="scrollCategories('left')"
              aria-label="اسکرول به چپ"
              class="flex h-9 w-9 items-center justify-center rounded-xl border border-[#e4d6c7] bg-[#fffdf9] text-[#76533c] transition active:scale-95"
            >
              <svg
                class="h-4 w-4"
                viewBox="0 0 24 24"
                fill="none"
                stroke="currentColor"
                stroke-width="2"
              >
                <path d="m15 18-6-6 6-6" />
              </svg>
            </button>
          </div>
        </div>

        <div
          ref="categoryScroller"
          class="flex gap-2 overflow-x-auto scroll-smooth pb-3 scrollbar-hide"
        >
          <button
            v-for="category in categories"
            :key="category"
            @click="selectCategory(category)"
            class="shrink-0 rounded-xl border px-5 py-3 text-xs font-bold transition-all duration-200 sm:text-sm"
            :class="
              activeCategory === category
                ? 'border-[#76533c] bg-[#76533c] text-white shadow-md shadow-[#76533c]/15'
                : 'border-[#e7ddd1] bg-[#fffdf9] text-[#796957] hover:border-[#a47d5d] hover:text-[#76533c]'
            "
          >
            {{ category }}
          </button>
        </div>
      </div>
    </section>

    <!-- PRODUCTS -->
    <section class="mx-auto max-w-7xl px-5 pb-20 sm:px-8">
      <div v-if="filteredItems.length" class="space-y-14">
        <section v-for="group in filteredItems" :key="group.category">
          <!-- CATEGORY HEADER -->
          <div class="mb-6 flex items-center gap-3">
            <div>
              <h3 class="text-xl font-black text-[#49372b]">
                {{ group.category }}
              </h3>

              <p class="mt-1 text-[11px] text-[#a28d78]">{{ group.items.length }} محصول</p>
            </div>

            <div class="mr-auto h-px flex-1 bg-[#e6dbce]"></div>
          </div>

          <!-- PRODUCT GRID -->
          <div
            class="grid grid-cols-2 gap-2.5 sm:grid-cols-3 sm:gap-5 lg:grid-cols-4 xl:grid-cols-5"
          >
            <article
              v-for="item in group.items"
              :key="item.name"
              class="group flex min-w-0 flex-col overflow-hidden rounded-2xl border border-[#eae0d4] bg-[#fffdf9] transition-all duration-300 hover:-translate-y-1 hover:border-[#c9b39d] hover:shadow-lg hover:shadow-[#76533c]/10 sm:rounded-[20px]"
            >
              <div class="relative aspect-[5/4] overflow-hidden bg-[#eee5da] sm:aspect-[4/3]">
                <img
                  :src="item.image"
                  :alt="item.name"
                  loading="lazy"
                  class="h-full w-full object-cover transition-transform duration-700 group-hover:scale-105"
                />
                <div
                  class="absolute inset-0 bg-gradient-to-t from-black/20 via-transparent to-transparent"
                ></div>
                <span
                  class="absolute right-2 top-2 rounded-lg border border-white/50 bg-[#fffaf2]/90 px-2 py-1 text-[9px] font-bold text-[#76533c] backdrop-blur-md sm:right-3 sm:top-3 sm:px-3 sm:py-1.5 sm:text-[10px]"
                >
                  {{ group.category }}
                </span>
              </div>

              <div class="flex flex-1 flex-col p-2.5 sm:p-4">
                <div class="min-h-[42px] sm:min-h-[52px]">
                  <h4
                    class="line-clamp-2 text-xs font-extrabold leading-6 text-[#49372b] sm:text-base sm:leading-7"
                  >
                    {{ item.name }}
                  </h4>
                </div>

                <div
                  class="mt-2 flex min-w-0 items-center justify-between gap-1 rounded-lg border border-[#eee5db] bg-[#faf7f1] px-2 py-2 sm:mt-3 sm:rounded-xl sm:px-3 sm:py-2.5"
                >
                  <span class="shrink-0 text-[9px] font-medium text-[#a28d78] sm:text-xs"
                    >قیمت</span
                  >
                  <div class="flex min-w-0 items-center gap-1">
                    <span
                      v-if="item.price"
                      class="truncate text-[11px] font-black text-[#76533c] sm:text-base"
                      >{{ item.price }}</span
                    >
                    <span v-else class="text-[10px] font-semibold text-[#a28d78] sm:text-[11px]"
                      >استعلام</span
                    >
                    <span
                      v-if="item.price"
                      class="shrink-0 text-[8px] text-[#a28d78] sm:text-[10px]"
                      >تومان</span
                    >
                  </div>
                </div>

                <button
                  v-if="item.numericPrice !== null"
                  @click="addToCart(item)"
                  type="button"
                  class="mt-2.5 flex min-h-9 w-full items-center justify-center gap-1.5 rounded-lg bg-[#76533c] px-2 py-2 text-[10px] font-bold text-white transition-all duration-300 hover:bg-[#60422f] active:scale-[0.97] sm:mt-3 sm:min-h-11 sm:gap-2 sm:rounded-xl sm:px-3 sm:py-3 sm:text-xs"
                >
                  <svg
                    class="h-3.5 w-3.5 shrink-0 sm:h-4 sm:w-4"
                    viewBox="0 0 24 24"
                    fill="none"
                    stroke="currentColor"
                    stroke-width="2"
                  >
                    <path d="M12 5v14M5 12h14" stroke-linecap="round" />
                  </svg>
                  <span class="sm:hidden">افزودن</span>
                  <span class="hidden sm:inline">افزودن به سفارش</span>
                </button>

                <div
                  v-else
                  class="mt-2.5 flex min-h-9 items-center justify-center rounded-lg border border-dashed border-[#e5d8c9] bg-[#f7f2eb] px-1.5 py-2 text-center text-[9px] font-medium leading-4 text-[#9b8169] sm:mt-3 sm:min-h-11 sm:rounded-xl sm:px-2 sm:text-xs"
                >
                  قیمت نیاز به استعلام دارد
                </div>
              </div>
            </article>
          </div>
        </section>
      </div>

      <!-- EMPTY STATE -->
      <div
        v-else
        class="rounded-3xl border border-dashed border-[#dfd2c3] bg-[#fffdf9] px-5 py-20 text-center"
      >
        <div
          class="mx-auto mb-5 flex h-16 w-16 items-center justify-center rounded-2xl bg-[#f1e9df] text-3xl"
        >
          🔎
        </div>

        <h3 class="text-lg font-black text-[#49372b]">محصولی پیدا نشد!</h3>

        <p class="mt-2 text-sm text-[#a28d78]">عبارت دیگری را جستجو کن.</p>

        <button
          @click="clearSearch"
          class="mt-6 rounded-xl bg-[#76533c] px-6 py-3 text-xs font-bold text-white transition hover:bg-[#60422f]"
        >
          نمایش همه محصولات
        </button>
      </div>
    </section>

    <!-- CART DRAWER -->
    <div
      v-if="isCartOpen"
      class="fixed inset-0 z-[70] flex justify-end bg-[#24180f]/45 backdrop-blur-[2px]"
      @click.self="isCartOpen = false"
    >
      <aside
        class="flex h-full w-full max-w-md flex-col border-r border-[#e7ddd1] bg-[#fffdf9] shadow-2xl"
        aria-label="سبد سفارش"
      >
        <div class="flex items-center justify-between border-b border-[#eee5db] px-5 py-5">
          <div>
            <h3 class="text-lg font-black text-[#49372b]">سبد سفارش</h3>
            <p class="mt-1 text-xs text-[#a28d78]">{{ cartCount }} آیتم انتخاب‌شده</p>
          </div>

          <button
            @click="isCartOpen = false"
            type="button"
            class="flex h-9 w-9 items-center justify-center rounded-xl bg-[#f3eee7] text-lg text-[#76533c] transition hover:bg-[#eadfd2]"
            aria-label="بستن سبد سفارش"
          >
            ×
          </button>
        </div>

        <div v-if="cart.length" class="flex-1 space-y-3 overflow-y-auto p-4">
          <article
            v-for="item in cart"
            :key="item.id"
            class="flex gap-3 rounded-2xl border border-[#eee5db] bg-white p-3"
          >
            <img
              :src="item.image"
              :alt="item.name"
              class="h-20 w-20 shrink-0 rounded-xl object-cover"
            />

            <div class="min-w-0 flex-1">
              <h4 class="truncate text-sm font-bold text-[#49372b]">{{ item.name }}</h4>
              <p class="mt-1 text-xs font-semibold text-[#8f7258]">
                {{ formatPrice(item.price) }} تومان
              </p>

              <div class="mt-3 flex items-center justify-between gap-2">
                <div class="flex items-center gap-2 rounded-lg bg-[#f5f0e9] p-1">
                  <button
                    @click="increaseQuantity(item.id)"
                    type="button"
                    class="flex h-7 w-7 items-center justify-center rounded-md bg-white text-base font-bold text-[#76533c] shadow-sm"
                    :aria-label="`افزایش تعداد ${item.name}`"
                  >
                    +
                  </button>
                  <span class="min-w-5 text-center text-xs font-black text-[#49372b]">
                    {{ formatPrice(item.quantity) }}
                  </span>
                  <button
                    @click="decreaseQuantity(item.id)"
                    type="button"
                    class="flex h-7 w-7 items-center justify-center rounded-md bg-white text-base font-bold text-[#76533c] shadow-sm"
                    :aria-label="`کاهش تعداد ${item.name}`"
                  >
                    −
                  </button>
                </div>

                <span class="text-xs font-black text-[#49372b]">
                  {{ formatPrice(item.price * item.quantity) }} تومان
                </span>
              </div>
            </div>

            <button
              @click="removeFromCart(item.id)"
              type="button"
              class="h-8 w-8 shrink-0 rounded-lg text-[#b28b76] transition hover:bg-[#fbefeb] hover:text-red-600"
              :aria-label="`حذف ${item.name}`"
            >
              <svg
                class="mx-auto h-4 w-4"
                viewBox="0 0 24 24"
                fill="none"
                stroke="currentColor"
                stroke-width="1.8"
              >
                <path d="M4 7h16M10 11v6M14 11v6M5 7l1 14h12l1-14M9 7V4h6v3" />
              </svg>
            </button>
          </article>
        </div>

        <div v-else class="flex flex-1 flex-col items-center justify-center px-6 text-center">
          <div
            class="mb-4 flex h-16 w-16 items-center justify-center rounded-2xl bg-[#f1e9df] text-3xl"
          >
            🛒
          </div>
          <h4 class="text-base font-black text-[#49372b]">سبد سفارش خالی است</h4>
          <p class="mt-2 text-xs leading-6 text-[#a28d78]">
            از منو محصولات مورد علاقه‌ات را انتخاب کن.
          </p>
          <button
            @click="isCartOpen = false"
            type="button"
            class="mt-5 rounded-xl bg-[#76533c] px-5 py-3 text-xs font-bold text-white transition hover:bg-[#60422f]"
          >
            بازگشت به منو
          </button>
        </div>

        <div v-if="cart.length" class="border-t border-[#eee5db] bg-[#faf6f0] p-5">
          <div class="mb-4 flex items-center justify-between">
            <span class="text-sm font-bold text-[#8f7965]">مبلغ کل سفارش</span>
            <span class="text-lg font-black text-[#76533c]">
              {{ formatPrice(cartTotal) }} تومان
            </span>
          </div>

          <div class="flex gap-2">
            <button
              @click="clearCart"
              type="button"
              class="rounded-xl border border-[#e4d6c7] px-4 py-3 text-xs font-bold text-[#8f7258] transition hover:bg-white"
            >
              پاک کردن
            </button>
            <button
              @click="isCartOpen = false"
              type="button"
              class="flex-1 rounded-xl bg-[#76533c] px-4 py-3 text-xs font-bold text-white transition hover:bg-[#60422f]"
            >
              ادامه انتخاب
            </button>
          </div>
          <p class="mt-3 text-center text-[10px] leading-5 text-[#a28d78]">
            سفارش فعلاً فقط در همین مرورگر ذخیره می‌شود و هنوز برای کافه ارسال نمی‌شود.
          </p>
        </div>
      </aside>
    </div>

    <!-- FOOTER -->
    <footer class="border-t border-[#e7ddd1] bg-[#f1e9df]">
      <div
        class="mx-auto flex max-w-7xl flex-col items-center justify-between gap-4 px-5 py-8 text-center sm:flex-row sm:px-8"
      >
        <div>
          <p class="text-lg font-black text-[#49372b]">کافه‌چی</p>

          <p class="mt-1 text-xs text-[#998570]">لحظه‌هایت را با طعم خوب بساز</p>
        </div>

        <div class="flex items-center gap-2 text-xs text-[#998570]">
          <span>ساخته شده با عشق</span>
          <span class="text-[#76533c]">♥</span>
        </div>
      </div>
    </footer>
  </main>
</template>

<style>
.scrollbar-hide {
  -ms-overflow-style: none;
  scrollbar-width: none;
}

.scrollbar-hide::-webkit-scrollbar {
  display: none;
}

html {
  scroll-behavior: smooth;
}

body {
  margin: 0;
  background: #f8f5ed;
}
</style>
