<script setup>
import { RouterLink } from 'vue-router'
import weekData from '@/data/fake_week.json'
import leaderboardData from '@/data/fake_leaderboard.json'

// Map keys to Arabic labels, icons, and colors
const progressCards = [
  { key: 'vocab_answers', label: 'الكلمات', icon: '📖', color: 'bg-amber-50 text-amber-600 border-amber-100' },
  { key: 'grammar_answers', label: 'النحو', icon: '📐', color: 'bg-indigo-50 text-indigo-600 border-indigo-100' },
  { key: 'listen_answers', label: 'الاستماع', icon: '🎧', color: 'bg-blue-50 text-blue-600 border-blue-100' },
  { key: 'read_answers', label: 'القراءة', icon: '📚', color: 'bg-emerald-50 text-emerald-600 border-emerald-100' },
  { key: 'written_words', label: 'كلمات الكتابة', icon: '✍️', color: 'bg-purple-50 text-purple-600 border-purple-100' },
  { key: 'speak_answers', label: 'التحدث', icon: '🗣️', color: 'bg-rose-50 text-rose-600 border-rose-100' },
]

// Country flag emoji helper (optional, or text)
const getFlag = (country) => {
  if (country === 'مصر') return '🇪🇬'
  if (country === 'السعودية') return '🇸🇦'
  return '🌍'
}
</script>

<template>
  <div dir="rtl" class="w-full flex flex-col items-center space-y-8 pb-8">
    
    <!-- Hero Greeting -->
    <section class="w-full max-w-2xl sm:max-w-3xl">
      <div class="bg-gradient-to-br from-indigo-600 to-indigo-800 text-white p-6 sm:p-8 rounded-3xl shadow-md text-center space-y-2">
        <h1 class="text-2xl sm:text-4xl font-extrabold tracking-tight">
          ماذا تود أن تتعلم اليوم؟ ✨
        </h1>
        <p class="text-indigo-100 text-sm sm:text-base font-medium">
          اختر أحد أقسام التعلم أدناه وابدأ رحلتك اليومية
        </p>
      </div>
    </section>

    <!-- Main Learning Categories Grid -->
    <section class="w-full max-w-2xl sm:max-w-3xl space-y-4">
      <h2 class="text-lg font-extrabold text-slate-800 px-1">أقسام التعلم</h2>
      
      <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
        <!-- الكلمات -->
        <RouterLink
          to="/words"
          class="group flex items-center gap-4 p-4 sm:p-5 bg-white rounded-2xl border-2 border-slate-100 shadow-xs hover:border-indigo-300 hover:shadow-md active:scale-[0.99] transition-all duration-200"
        >
          <div class="w-12 h-12 sm:w-14 sm:h-14 rounded-2xl bg-indigo-50 text-indigo-600 flex items-center justify-center shrink-0 group-hover:bg-indigo-600 group-hover:text-white transition-colors duration-200">
            <svg xmlns="http://www.w3.org/2000/svg" width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
              <path d="M10 19h-6a1 1 0 0 1 -1 -1v-14a1 1 0 0 1 1 -1h6a2 2 0 0 1 2 2a2 2 0 0 1 2 -2h6a1 1 0 0 1 1 1v14a1 1 0 0 1 -1 1h-6a2 2 0 0 0 -2 2a2 2 0 0 0 -2 -2" />
              <path d="M12 5v16" />
            </svg>
          </div>
          <h3 class="flex-1 text-lg sm:text-xl font-bold text-slate-800 group-hover:text-indigo-600 transition-colors">
            الكلمات
          </h3>
          <div class="text-slate-300 group-hover:text-indigo-500 group-hover:-translate-x-1 transition-all">
            <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round">
              <path d="M15 6l-6 6l6 6" />
            </svg>
          </div>
        </RouterLink>

        <!-- النحو -->
        <RouterLink
          to="/grammar"
          class="group flex items-center gap-4 p-4 sm:p-5 bg-white rounded-2xl border-2 border-slate-100 shadow-xs hover:border-indigo-300 hover:shadow-md active:scale-[0.99] transition-all duration-200"
        >
          <div class="w-12 h-12 sm:w-14 sm:h-14 rounded-2xl bg-indigo-50 text-indigo-600 flex items-center justify-center shrink-0 group-hover:bg-indigo-600 group-hover:text-white transition-colors duration-200">
            <svg xmlns="http://www.w3.org/2000/svg" width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
              <path d="M5 15v-7.5a3.5 3.5 0 0 1 7 0v7.5" />
              <path d="M5 10h7" />
              <path d="M10 18l3 3l7 -7" />
            </svg>
          </div>
          <h3 class="flex-1 text-lg sm:text-xl font-bold text-slate-800 group-hover:text-indigo-600 transition-colors">
            النحو
          </h3>
          <div class="text-slate-300 group-hover:text-indigo-500 group-hover:-translate-x-1 transition-all">
            <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round">
              <path d="M15 6l-6 6l6 6" />
            </svg>
          </div>
        </RouterLink>

        <!-- الاستماع -->
        <RouterLink
          to="/listen"
          class="group flex items-center gap-4 p-4 sm:p-5 bg-white rounded-2xl border-2 border-slate-100 shadow-xs hover:border-indigo-300 hover:shadow-md active:scale-[0.99] transition-all duration-200"
        >
          <div class="w-12 h-12 sm:w-14 sm:h-14 rounded-2xl bg-indigo-50 text-indigo-600 flex items-center justify-center shrink-0 group-hover:bg-indigo-600 group-hover:text-white transition-colors duration-200">
            <svg xmlns="http://www.w3.org/2000/svg" width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
              <path d="M4 15a2 2 0 0 1 2 -2h1a2 2 0 0 1 2 2v3a2 2 0 0 1 -2 2h-1a2 2 0 0 1 -2 -2l0 -3" />
              <path d="M15 15a2 2 0 0 1 2 -2h1a2 2 0 0 1 2 2v3a2 2 0 0 1 -2 2h-1a2 2 0 0 1 -2 -2l0 -3" />
              <path d="M4 15v-3a8 8 0 0 1 16 0v3" />
            </svg>
          </div>
          <h3 class="flex-1 text-lg sm:text-xl font-bold text-slate-800 group-hover:text-indigo-600 transition-colors">
            الاستماع
          </h3>
          <div class="text-slate-300 group-hover:text-indigo-500 group-hover:-translate-x-1 transition-all">
            <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round">
              <path d="M15 6l-6 6l6 6" />
            </svg>
          </div>
        </RouterLink>

        <!-- القراءة -->
        <RouterLink
          to="/read"
          class="group flex items-center gap-4 p-4 sm:p-5 bg-white rounded-2xl border-2 border-slate-100 shadow-xs hover:border-indigo-300 hover:shadow-md active:scale-[0.99] transition-all duration-200"
        >
          <div class="w-12 h-12 sm:w-14 sm:h-14 rounded-2xl bg-indigo-50 text-indigo-600 flex items-center justify-center shrink-0 group-hover:bg-indigo-600 group-hover:text-white transition-colors duration-200">
            <svg xmlns="http://www.w3.org/2000/svg" width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
              <path d="M3 19a9 9 0 0 1 9 0a9 9 0 0 1 9 0" />
              <path d="M3 6a9 9 0 0 1 9 0a9 9 0 0 1 9 0" />
              <path d="M3 6l0 13" />
              <path d="M12 6l0 13" />
              <path d="M21 6l0 13" />
            </svg>
          </div>
          <h3 class="flex-1 text-lg sm:text-xl font-bold text-slate-800 group-hover:text-indigo-600 transition-colors">
            القراءة
          </h3>
          <div class="text-slate-300 group-hover:text-indigo-500 group-hover:-translate-x-1 transition-all">
            <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round">
              <path d="M15 6l-6 6l6 6" />
            </svg>
          </div>
        </RouterLink>

        <!-- الكتابة -->
        <RouterLink
          to="/write"
          class="group sm:col-span-2 flex items-center gap-4 p-4 sm:p-5 bg-white rounded-2xl border-2 border-slate-100 shadow-xs hover:border-indigo-300 hover:shadow-md active:scale-[0.99] transition-all duration-200"
        >
          <div class="w-12 h-12 sm:w-14 sm:h-14 rounded-2xl bg-indigo-50 text-indigo-600 flex items-center justify-center shrink-0 group-hover:bg-indigo-600 group-hover:text-white transition-colors duration-200">
            <svg xmlns="http://www.w3.org/2000/svg" width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
              <path d="M4 20h4l10.5 -10.5a2.828 2.828 0 1 0 -4 -4l-10.5 10.5v4" />
              <path d="M13.5 6.5l4 4" />
            </svg>
          </div>
          <h3 class="flex-1 text-lg sm:text-xl font-bold text-slate-800 group-hover:text-indigo-600 transition-colors">
            الكتابة
          </h3>
          <div class="text-slate-300 group-hover:text-indigo-500 group-hover:-translate-x-1 transition-all">
            <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round">
              <path d="M15 6l-6 6l6 6" />
            </svg>
          </div>
        </RouterLink>
      </div>
    </section>

    <!-- Weekly Progress (6 Small Cards) -->
    <section class="w-full max-w-2xl sm:max-w-3xl space-y-4">
      <div class="flex items-center justify-between px-1">
        <h2 class="text-lg font-extrabold text-slate-800">إحصائيات هذا الأسبوع 📊</h2>
        <span class="text-xs font-bold text-slate-400">آخر 7 أيام</span>
      </div>

      <div class="grid grid-cols-2 sm:grid-cols-3 gap-3">
        <div
          v-for="card in progressCards"
          :key="card.key"
          class="bg-white p-4 rounded-2xl border-2 border-slate-100 shadow-xs flex flex-col items-center text-center space-y-1.5 hover:border-indigo-200 transition-all"
        >
          <div :class="['w-10 h-10 rounded-xl flex items-center justify-center text-lg border', card.color]">
            <span>{{ card.icon }}</span>
          </div>
          <span class="text-2xl font-extrabold text-slate-900">
            {{ weekData[card.key] ?? 0 }}
          </span>
          <span class="text-xs font-bold text-slate-500">
            {{ card.label }}
          </span>
        </div>
      </div>
    </section>

    <!-- Leaderboard Section (Scrollable Table for Responsiveness) -->
    <section class="w-full max-w-2xl sm:max-w-3xl space-y-4">
      <div class="flex items-center justify-between px-1">
        <h2 class="text-lg font-extrabold text-slate-800">لوحة الشرف 🏆</h2>
        <span class="text-xs font-bold text-emerald-600 bg-emerald-50 px-2.5 py-1 rounded-lg">المتصدرون هذا الأسبوع</span>
      </div>

      <div class="bg-white rounded-2xl border-2 border-slate-100 shadow-xs overflow-hidden">
        <div class="overflow-x-auto">
          <table class="w-full text-right border-collapse min-w-[320px]">
            <thead>
              <tr class="bg-slate-50/80 border-b border-slate-100 text-xs font-bold text-slate-400">
                <th class="py-3.5 px-4"># المركز</th>
                <th class="py-3.5 px-4">المستخدم</th>
                <th class="py-3.5 px-4">الدولة</th>
                <th class="py-3.5 px-4 text-left">النقاط</th>
              </tr>
            </thead>
            <tbody class="divide-y divide-slate-100 text-sm font-semibold text-slate-700">
              <tr v-for="(user, idx) in leaderboardData" :key="idx" class="hover:bg-slate-50/50 transition-colors">
                <td class="py-3.5 px-4">
                  <span
                    :class="[
                      idx === 0 ? 'bg-amber-100 text-amber-800' : '',
                      idx === 1 ? 'bg-slate-200 text-slate-800' : '',
                      idx === 2 ? 'bg-orange-100 text-orange-800' : '',
                      idx > 2 ? 'bg-slate-100 text-slate-600' : '',
                      'w-7 h-7 rounded-lg inline-flex items-center justify-center font-extrabold text-xs'
                    ]"
                  >
                    {{ idx + 1 }}
                  </span>
                </td>
                <td class="py-3.5 px-4 font-bold text-slate-900">
                  {{ user.name }}
                </td>
                <td class="py-3.5 px-4">
                  <span class="inline-flex items-center gap-1.5">
                    <span>{{ getFlag(user.country) }}</span>
                    <span class="text-xs font-medium text-slate-500">{{ user.country }}</span>
                  </span>
                </td>
                <td class="py-3.5 px-4 text-left font-extrabold text-indigo-600">
                  {{ user.score }} نقطة
                </td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>
    </section>

    <!-- Developer & Social Links Footer -->
    <footer class="w-full max-w-2xl sm:max-w-3xl pt-4 border-t border-slate-200/60 flex flex-col sm:flex-row items-center justify-between gap-4 px-2 text-center sm:text-right">
      <div class="space-y-0.5">
        <p class="text-xs font-bold text-slate-700">تطبيق يلا انجلش لتعلم الانجليزية 🗣</p>
        <p class="text-[11px] text-slate-400">تم تطويره ♥ بواسطة عمر حسام</p>
      </div>

      <div class="flex items-center gap-3">
        <!-- Facebook Link -->
        <a
          href="https://facebook.com/omarhossamdev"
          target="_blank"
          rel="noopener noreferrer"
          class="inline-flex items-center gap-1.5 px-3.5 py-2 bg-blue-50 text-blue-600 hover:bg-blue-100 font-bold text-xs rounded-xl transition-colors"
        >
          <span>🌐</span>
          <span>صفحة المطور</span>
        </a>

        <!-- Source Code Link -->
        <a
          href="https://github.com/omarhossdev/yalla-english"
          target="_blank"
          rel="noopener noreferrer"
          class="inline-flex items-center gap-1.5 px-3.5 py-2 bg-slate-900 text-white hover:bg-slate-800 font-bold text-xs rounded-xl transition-colors shadow-2xs"
        >
          <span>💻</span>
          <span>الكود المصدرى</span>
        </a>
      </div>
    </footer>

  </div>
</template>