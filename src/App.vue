<script setup>
import { computed, ref } from 'vue'

const activeCategory = ref('همه')
const search = ref('')
const categoryScroller = ref(null)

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
      ['اسپرسو روبوستا', '۸۰ - ۱۰۰'],
      ['اسپرسو عربیکا', '۱۱۰ - ۱۳۰'],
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
          name,
          price,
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

        <div class="hidden text-left sm:block">
          <p class="text-xs font-medium text-[#8c7867]">تجربه‌ای از طعم و آرامش</p>

          <p class="mt-1 text-[10px] tracking-wider text-[#b19b84]">COFFEE • FOOD • MOMENTS</p>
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
          <div class="grid grid-cols-2 gap-3 sm:grid-cols-3 sm:gap-5 lg:grid-cols-4 xl:grid-cols-5">
            <article
              v-for="item in group.items"
              :key="item.name"
              class="group overflow-hidden rounded-[20px] border border-[#eae0d4] bg-[#fffdf9] transition-all duration-300 hover:-translate-y-1 hover:border-[#c9b39d] hover:shadow-lg hover:shadow-[#76533c]/10"
            >
              <!-- PRODUCT IMAGE -->
              <div class="relative aspect-[4/3] overflow-hidden bg-[#eee5da]">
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
                  class="absolute right-3 top-3 rounded-lg border border-white/50 bg-[#fffaf2]/90 px-3 py-1.5 text-[10px] font-bold text-[#76533c] backdrop-blur-md"
                >
                  {{ group.category }}
                </span>
              </div>

              <!-- PRODUCT INFO -->
              <div class="p-3 sm:p-4">
                <h4 class="min-h-11 text-sm font-bold leading-7 text-[#49372b]">
                  {{ item.name }}
                </h4>

                <div
                  class="mt-3 flex items-center justify-between gap-2 border-t border-[#eee5db] pt-3"
                >
                  <span class="text-[10px] text-[#a28d78]"> قیمت </span>

                  <div class="flex items-center gap-1">
                    <span v-if="item.price" class="text-sm font-black text-[#76533c]">
                      {{ item.price }}
                    </span>

                    <span v-else class="text-[11px] font-semibold text-[#a28d78]"> استعلام </span>

                    <span v-if="item.price" class="text-[10px] text-[#a28d78]"> تومان </span>
                  </div>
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
