<script setup>
import { ref, computed, onMounted, onUnmounted } from 'vue'
import speakingData from '@/data/speaking.json'
import levenshtein from 'fast-levenshtein'

const practiceItems = ref(speakingData)
const currentIndex = ref(0)
const currentItem = computed(() => practiceItems.value[currentIndex.value])

const isSupported = ref(true)
const isRecording = ref(false)
const transcript = ref('')
const feedback = ref(null)
const speechRate = ref(1.0)

let recognition = null

const speakWord = () => {
  if (!('speechSynthesis' in window)) return
  window.speechSynthesis.cancel()
  const utterance = new SpeechSynthesisUtterance(currentItem.value.text)
  utterance.lang = 'en-US'
  utterance.rate = speechRate.value
  window.speechSynthesis.speak(utterance)
}

onMounted(() => {
  const SpeechRecognition = window.SpeechRecognition || window.webkitSpeechRecognition
  if (!SpeechRecognition) {
    isSupported.value = false
    return
  }

  recognition = new SpeechRecognition()
  recognition.lang = 'en-US'
  recognition.interimResults = false
  recognition.maxAlternatives = 3 // Grab a few alternatives if available

  recognition.onresult = (event) => {
    // Check all alternatives returned by speech recognition for the best match
    const alternatives = Array.from(event.results[0]).map(alt => alt.transcript)
    const bestMatch = findBestAlternative(alternatives, currentItem.value.text)
    
    transcript.value = bestMatch
    evaluatePronunciation(bestMatch, currentItem.value.text)
  }

  recognition.onerror = () => {
    isRecording.value = false
    feedback.value = {
      score: 0,
      emoji: '🎙️',
      title: 'لم نسمع صوتك بوضوح',
      message: 'اقترب من الميكروفون وحاول التحدث بصوت واضح.',
      wordResults: []
    }
  }

  recognition.onend = () => {
    isRecording.value = false
  }

  speakWord()
})

onUnmounted(() => {
  if (recognition) recognition.abort()
  if ('speechSynthesis' in window) window.speechSynthesis.cancel()
})

const toggleRecord = () => {
  if (!recognition) return

  if (isRecording.value) {
    recognition.stop()
    isRecording.value = false
  } else {
    transcript.value = ''
    feedback.value = null
    try {
      recognition.start()
      isRecording.value = true
    } catch {
      isRecording.value = false
    }
  }
}

const cleanText = (str) =>
  str.toLowerCase().trim().replace(/[.,/#!$%^&*;:{}=\-_`~()?]/g, '')

// Find the alternative speech result that is closest to our target text
const findBestAlternative = (alternatives, target) => {
  const cleanTarget = cleanText(target)
  let best = alternatives[0]
  let lowestDist = Infinity

  for (const alt of alternatives) {
    const dist = levenshtein.get(cleanText(alt), cleanTarget)
    if (dist < lowestDist) {
      lowestDist = dist
      best = alt
    }
  }
  return best
}

const evaluatePronunciation = (userSaid, targetText) => {
  const cleanUser = cleanText(userSaid)
  const cleanTarget = cleanText(targetText)

  const maxLen = Math.max(cleanUser.length, cleanTarget.length)
  const dist = levenshtein.get(cleanUser, cleanTarget)
  const overallScore = maxLen === 0 ? 100 : Math.round(((maxLen - dist) / maxLen) * 100)

  const userWords = cleanUser.split(/\s+/)
  const targetRawWords = targetText.trim().split(/\s+/)

  const wordResults = targetRawWords.map((rawWord) => {
    const cleanTargetWord = cleanText(rawWord)
    // Check if the user said this word or something very similar (allowing minor speech-to-text typo)
    const matched = userWords.some(
      (uWord) => levenshtein.get(uWord, cleanTargetWord) <= Math.floor(cleanTargetWord.length / 2)
    )
    return {
      word: rawWord,
      correct: matched
    }
  })

  const missedWords = wordResults
    .filter((w) => !w.correct)
    .map((w) => cleanText(w.word))

  if (overallScore >= 80 || missedWords.length === 0) {
    feedback.value = {
      score: overallScore,
      emoji: '🔥',
      title: 'ممتاز! نطق دقيق وسليم',
      message: 'أحسنت! كلامك كان واضح جداً ومطابق للمطلوب.',
      wordResults
    }
  } else {
    feedback.value = {
      score: overallScore,
      emoji: '💪',
      title: 'محاولة طيبة، ركز في بعض الكلمات',
      message: missedWords.length
        ? `حاول تعيد النطق مع التركيز على: (${missedWords.join(' - ')})`
        : 'استمع للنطق الصحيح ثم حاول مجدداً.',
      wordResults
    }
  }
}

const nextItem = () => {
  feedback.value = null
  transcript.value = ''
  currentIndex.value =
    currentIndex.value < practiceItems.value.length - 1 ? currentIndex.value + 1 : 0;
  speakWord()
}
</script>

<template>
  <div dir="rtl" class="w-full flex flex-col items-center space-y-6">
    <!-- Header -->
    <header class="w-full bg-white p-6 sm:p-8 rounded-3xl border border-slate-100 shadow-sm text-center space-y-1.5">
      <h1 class="text-2xl sm:text-3xl font-extrabold text-slate-800 flex items-center justify-center gap-2">
        <span>التحدث والنطق</span>
        <span>🗣️</span>
      </h1>
      <p class="text-sm sm:text-base text-slate-500">
        اسمع الجملة، وبعدها اضغط على المايك وانطقها بصوتك
      </p>
    </header>

    <!-- Unsupported Browser Warning -->
    <div
      v-if="!isSupported"
      class="w-full bg-amber-50 border-2 border-amber-200 text-amber-900 p-6 rounded-3xl text-center space-y-2"
    >
      <p class="text-lg font-extrabold">⚠️ متصفحك لا يدعم ميزة التعرف على الصوت</p>
      <p class="text-sm">يرجى فتح التطبيق باستخدام متصفح <strong>Google Chrome</strong> أو <strong>Microsoft Edge</strong> لتجربة التحدث.</p>
    </div>

    <!-- Main Practice Card -->
    <section
      v-else-if="currentItem"
      class="w-full bg-white p-6 sm:p-8 rounded-3xl border border-slate-100 shadow-sm space-y-6"
    >
      <!-- Top Counter -->
      <div class="flex items-center justify-between text-xs font-bold text-slate-400">
        <span>جملة {{ currentIndex + 1 }} من {{ practiceItems.length }}</span>
        <span class="px-2.5 py-1 bg-indigo-50 text-indigo-600 rounded-lg">تقييم النطق الفوري</span>
      </div>

      <!-- Target Sentence Box -->
      <div class="p-6 bg-slate-50 border-2 border-slate-200/70 rounded-2xl text-center space-y-3">
        <!-- Show word-by-word color breakdown after speaking, otherwise plain sentence -->
        <p
          v-if="feedback?.wordResults?.length"
          dir="ltr"
          class="text-xl sm:text-2xl font-extrabold tracking-wide flex flex-wrap justify-center gap-2"
        >
          <span
            v-for="(item, idx) in feedback.wordResults"
            :key="idx"
            :class="
              item.correct
                ? 'text-emerald-700 bg-emerald-100/80 px-2 py-0.5 rounded-lg'
                : 'text-rose-700 bg-rose-100/80 px-2 py-0.5 rounded-lg underline decoration-wavy'
            "
          >
            {{ item.word }}
          </span>
        </p>

        <p
          v-else
          dir="ltr"
          class="text-xl sm:text-2xl font-extrabold text-slate-900 tracking-wide"
        >
          {{ currentItem.text }}
        </p>

        <p class="text-sm font-medium text-slate-500">
          {{ currentItem.translation }}
        </p>
      </div>

      <!-- Listen & Speed Controls -->
      <div class="flex flex-wrap items-center justify-between gap-3 bg-indigo-50/60 p-3.5 sm:p-4 rounded-2xl border border-indigo-100">
        <button
          type="button"
          @click="speakWord"
          class="inline-flex items-center gap-2 px-4 py-2.5 bg-indigo-600 hover:bg-indigo-700 active:scale-95 text-white font-bold text-sm rounded-xl shadow-xs transition-all cursor-pointer"
        >
          <span>🔊 استمع للنطق</span>
        </button>

        <!-- Speed Pills -->
        <div class="flex items-center gap-1 bg-white p-1 rounded-xl border border-indigo-100">
          <span class="text-xs font-bold text-slate-400 px-2">السرعة:</span>
          <button
            v-for="rate in [0.5, 0.75, 1.0]"
            :key="rate"
            type="button"
            @click="speechRate = rate"
            :class="
              speechRate === rate
                ? 'bg-indigo-600 text-white font-bold'
                : 'text-slate-600 hover:bg-slate-100 font-semibold'
            "
            class="px-2.5 py-1 text-xs rounded-lg transition-all cursor-pointer"
          >
            {{ rate }}x
          </button>
        </div>
      </div>

      <!-- Mic Record Button -->
      <div class="flex flex-col items-center justify-center py-3 space-y-3">
        <button
          type="button"
          @click="toggleRecord"
          :class="
            isRecording
              ? 'bg-rose-500 hover:bg-rose-600 animate-pulse ring-8 ring-rose-500/20'
              : 'bg-emerald-600 hover:bg-emerald-700 shadow-lg hover:shadow-xl'
          "
          class="w-20 h-20 sm:w-22 sm:h-22 text-white rounded-full flex items-center justify-center transition-all duration-200 active:scale-95 cursor-pointer"
          aria-label="تسجيل الصوت"
        >
          <svg
            xmlns="http://www.w3.org/2000/svg"
            width="36"
            height="36"
            viewBox="0 0 24 24"
            fill="none"
            stroke="currentColor"
            stroke-width="2.2"
            stroke-linecap="round"
            stroke-linejoin="round"
            aria-hidden="true"
          >
            <path d="M9 2m0 3a3 3 0 0 1 3 -3h0a3 3 0 0 1 3 3v5a3 3 0 0 1 -3 3h0a3 3 0 0 1 -3 -3z" />
            <path d="M5 10a7 7 0 0 0 14 0" />
            <path d="M8 21l8 0" />
            <path d="M12 17l0 4" />
          </svg>
        </button>

        <span class="text-sm font-bold text-slate-600">
          {{ isRecording ? 'جاري الاستماع... اتكلم دلوقتي 🎙️' : 'اضغط على المايك وانطق الجملة' }}
        </span>
      </div>

      <!-- Results & Feedback -->
      <div v-if="feedback || transcript" class="space-y-4 pt-2">
        <div
          v-if="transcript"
          class="p-3.5 bg-slate-50 rounded-xl border border-slate-200/80 text-sm flex items-center justify-between gap-2"
        >
          <span class="font-bold text-slate-500 shrink-0">اللي سمعناه منك:</span>
          <span dir="ltr" class="font-bold text-indigo-950 text-left">{{ transcript }}</span>
        </div>

        <div
          v-if="feedback"
          :class="
            feedback.score >= 80
              ? 'bg-emerald-50 border-emerald-200 text-emerald-950'
              : 'bg-amber-50 border-amber-200 text-amber-950'
          "
          class="p-5 rounded-2xl border-2 space-y-1.5"
        >
          <div class="flex items-start gap-3">
            <span class="text-3xl leading-none">{{ feedback.emoji }}</span>
            <div class="space-y-1">
              <h2 class="text-base sm:text-lg font-extrabold">{{ feedback.title }}</h2>
              <p class="text-xs sm:text-sm font-medium opacity-90 leading-relaxed">
                {{ feedback.message }}
              </p>
            </div>
          </div>
        </div>

        <button
          type="button"
          @click="nextItem"
          class="w-full py-3.5 px-6 bg-indigo-600 hover:bg-indigo-700 text-white font-bold text-base rounded-xl shadow-md active:scale-[0.99] transition-all cursor-pointer"
        >
          الجملة التالية ←
        </button>
      </div>
    </section>
  </div>
</template>