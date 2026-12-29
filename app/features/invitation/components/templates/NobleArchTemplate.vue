<template>
  <div class="na-root" :style="themeVars">
    <!-- ============ 1. COVER ============ -->
    <Transition name="na-cover-fade">
      <section v-if="!opened" class="na-cover" @click="open">
        <span class="na-frame" aria-hidden="true"></span>
        <div class="na-seal"><span>{{ sealWord }}</span></div>
        <div class="na-open">{{ t('openCta') }}</div>
        <div class="na-brand">D A A W A</div>
      </section>
    </Transition>

    <!-- ============ INVITATION ============ -->
    <template v-if="opened">
      <button
        v-if="audioSrc"
        type="button"
        class="na-audio"
        :aria-label="audioOn ? 'إيقاف الموسيقى' : 'تشغيل الموسيقى'"
        @click="toggleAudio"
      >
        <svg v-if="audioOn" viewBox="0 0 24 24" width="18" height="18" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round">
          <polygon points="11 5 6 9 2 9 2 15 6 15 11 19 11 5" />
          <path d="M15.5 8.5a5 5 0 0 1 0 7" />
          <path d="M19 5a10 10 0 0 1 0 14" />
        </svg>
        <svg v-else viewBox="0 0 24 24" width="18" height="18" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round">
          <polygon points="11 5 6 9 2 9 2 15 6 15 11 19 11 5" />
          <line x1="23" y1="9" x2="17" y2="15" />
          <line x1="17" y1="9" x2="23" y2="15" />
        </svg>
      </button>
      <audio ref="audioEl" :src="audioSrc" loop preload="none"></audio>
      <!-- 2. HERO -->
      <section class="na-hero na-enter">
        <div class="na-arch na-anim-arch">
          <svg class="na-arch-outline" viewBox="0 0 350 430" preserveAspectRatio="none" aria-hidden="true">
            <defs>
              <clipPath :id="clipId" clipPathUnits="objectBoundingBox">
                <path d="M0.02286,1 L0.02286,0.46047 Q0.02286,0.2 0.5,0.04651 Q0.97714,0.2 0.97714,0.46047 L0.97714,1 Z" />
              </clipPath>
            </defs>
            <path d="M8,422 L8,198 Q8,86 175,20 Q342,86 342,198 L342,422" fill="none" stroke="currentColor" stroke-width="1.4" opacity="0.85" />
            <path d="M17,422 L17,201 Q17,92 175,32 Q333,92 333,201 L333,422" fill="none" stroke="currentColor" stroke-width="0.8" opacity="0.45" />
          </svg>
          <div class="na-photo" :style="{ clipPath: `url(#${clipId})` }">
            <img v-if="photo" :src="photo" :alt="`${inv.groomName} و ${inv.brideName}`" />
            <div v-else class="na-photo-empty"></div>
          </div>
        </div>

        <div class="na-names na-anim-names">
          <span class="na-name">{{ inv.groomName }}</span>
          <span class="na-wa">و</span>
          <span class="na-name">{{ inv.brideName }}</span>
        </div>
        <div class="na-divider na-anim-line"><i></i><b></b><i></i></div>
        <div v-if="inv.tagline" class="na-kicker na-anim-kicker">{{ inv.tagline }}</div>
      </section>

      <!-- 3. VERSE -->
      <section v-if="verse" class="na-verse na-reveal">
        <p>{{ verse }}</p>
      </section>

      <!-- 4. DETAILS -->
      <section class="na-details na-reveal">
        <div class="na-row">
          <span class="na-k">{{ t('date') }}</span>
          <span class="na-v">{{ longDate }}<small v-if="hijriDate">{{ hijriDate }}</small></span>
        </div>
        <div class="na-row">
          <span class="na-k">{{ t('time') }}</span>
          <span class="na-v">{{ timeText }}</span>
        </div>
        <div class="na-row">
          <span class="na-k">{{ t('venue') }}</span>
          <span class="na-v">{{ inv.venue }}<small v-if="inv.venueAddress">{{ inv.venueAddress }}</small></span>
        </div>
      </section>

      <!-- 5. COUNTDOWN -->
      <section v-if="remaining" class="na-count na-reveal">
        <div class="na-lbl">{{ t('countdown') }}</div>
        <div class="na-grid">
          <div class="na-cell"><div class="na-num">{{ pad(remaining.days) }}</div><div class="na-u">{{ t('day') }}</div></div>
          <div class="na-cell"><div class="na-num">{{ pad(remaining.hours) }}</div><div class="na-u">{{ t('hour') }}</div></div>
          <div class="na-cell"><div class="na-num">{{ pad(remaining.minutes) }}</div><div class="na-u">{{ t('minute') }}</div></div>
          <div class="na-cell"><div class="na-num">{{ pad(remaining.seconds) }}</div><div class="na-u">{{ t('second') }}</div></div>
        </div>
      </section>

      <!-- 6. STORY -->
      <section v-if="inv.enableLoveStory && story.length" class="na-story na-reveal">
        <h3>{{ inv.loveStoryTitle || t('story') }}</h3>
        <div v-for="(m, i) in story" :key="i" class="na-item">
          <div class="na-d">{{ m.date }}</div>
          <div class="na-t">{{ m.title }}</div>
          <div v-if="m.description" class="na-p">{{ m.description }}</div>
        </div>
      </section>

      <!-- 7. MAP -->
      <section v-if="inv.venue" class="na-map na-reveal">
        <div class="na-card">
          <div class="na-pin" aria-hidden="true"></div>
          <div class="na-vn">{{ inv.venue }}</div>
          <div v-if="inv.venueAddress" class="na-ad">{{ inv.venueAddress }}</div>
          <a v-if="mapUrl" class="na-btn" :href="mapUrl" target="_blank" rel="noopener">{{ t('openMap') }}</a>
        </div>
      </section>

      <!-- 8. RSVP -->
      <section v-if="inv.enableRsvp !== false" class="na-rsvp na-reveal">
        <h3>{{ t('rsvpTitle') }}</h3>
        <p class="na-sub">{{ t('rsvpSub') }}</p>

        <div v-if="sent" class="na-thanks">{{ t('rsvpThanks') }}</div>

        <template v-else>
          <input v-model="form.guestName" class="na-field" :placeholder="t('name')" type="text" />
          <div class="na-yesno">
            <button type="button" :class="{ on: form.attending }" @click="form.attending = true">{{ t('yes') }}</button>
            <button type="button" :class="{ on: !form.attending }" @click="form.attending = false">{{ t('no') }}</button>
          </div>
          <input v-if="form.attending" v-model.number="form.companionsCount" class="na-field" :placeholder="t('guests')" type="number" min="0" max="20" />
          <input v-model="form.wishMessage" class="na-field" :placeholder="t('wish')" type="text" />
          <button type="button" class="na-send" :disabled="!form.guestName || sending" @click="send">
            {{ sending ? t('sending') : t('send') }}
          </button>
        </template>
      </section>

      <!-- 9. FOOTER -->
      <section class="na-foot na-reveal">
        <svg class="na-bq" viewBox="0 0 120 60" fill="none" stroke="currentColor" stroke-width=".9" opacity=".85" stroke-linecap="round" aria-hidden="true">
          <path d="M60 56 C59 44 58 34 57 26" />
          <path d="M57 26 C57 18 60 12 66 9 C68 17 64 23 57 26 Z" />
          <path d="M57 26 C57 18 54 12 48 9 C46 17 50 23 57 26 Z" />
          <path d="M57 32 C50 32 43 27 40 20 C48 20 55 25 57 32 Z" />
          <path d="M57 32 C64 32 71 27 74 20 C66 20 59 25 57 32 Z" />
          <path d="M57 40 C52 40 47 37 45 33 C50 33 55 36 57 40 Z" />
          <path d="M57 40 C62 40 67 37 69 33 C64 33 59 36 57 40 Z" />
          <circle cx="57" cy="26" r="2.2" fill="currentColor" stroke="none" />
        </svg>
        <div class="na-brand">D A A W A</div>
      </section>
    </template>
  </div>
</template>

<script setup lang="ts">
import { computed, nextTick, onBeforeUnmount, onMounted, reactive, ref } from 'vue'

/* self-contained fonts so the template does not depend on the global head */
useHead({
  link: [
    { rel: 'preconnect', href: 'https://fonts.gstatic.com', crossorigin: '' },
    {
      rel: 'stylesheet',
      href: 'https://fonts.googleapis.com/css2?family=Amiri:ital,wght@0,400;0,700;1,400&family=Tajawal:wght@300;400;500;700&display=swap',
    },
  ],
})
import type { InvitationItem, GuestRsvpItem } from '../../types/invitation.types'

const props = defineProps<{
  invitation: InvitationItem
  template?: { accentColor?: string; gradient?: string }
}>()

const emit = defineEmits<{ 'submit-rsvp': [payload: GuestRsvpItem] }>()

const inv = computed(() => props.invitation)
const opened = ref(false)
const sent = ref(false)
const sending = ref(false)
const clipId = `na-arch-${Math.random().toString(36).slice(2, 9)}`

const form = reactive<GuestRsvpItem>({
  guestName: '',
  attending: true,
  companionsCount: 1,
  wishMessage: '',
})

const accent = computed(() => props.template?.accentColor || '#C5A059')

const themeVars = computed(() => ({
  '--na-gold': accent.value,
  '--na-ink': '#22060E',
  '--na-ox': '#4A1525',
  '--na-cream': '#F5EFE6',
  '--na-cream2': '#EFE6D9',
  '--na-muted': '#7A6A5D',
}))

const photo = computed(() => inv.value?.photoUrl || '')

/* ---------- audio ---------- */
const audioEl = ref<HTMLAudioElement | null>(null)
const audioOn = ref(false)
const audioSrc = computed(
  () => props.template?.defaultAudioUrl || inv.value?.customMusicName || '',
)

const toggleAudio = async () => {
  const el = audioEl.value
  if (!el) return
  try {
    if (audioOn.value) {
      el.pause()
      audioOn.value = false
    } else {
      await el.play()
      audioOn.value = true
    }
  } catch {
    audioOn.value = false
  }
}

/* ---------- scroll reveal ---------- */
let io: IntersectionObserver | null = null

const observeReveals = () => {
  if (typeof window === 'undefined') return
  io?.disconnect()
  io = new IntersectionObserver(
    (entries) => {
      for (const e of entries) {
        if (e.isIntersecting) {
          e.target.classList.add('is-in')
          io?.unobserve(e.target)
        }
      }
    },
    { threshold: 0.12, rootMargin: '0px 0px -8% 0px' },
  )
  document.querySelectorAll('.na-reveal').forEach((el) => io!.observe(el))
}

const sealWord = computed(() => (inv.value?.eventType === 'engagement' ? 'خطوبة' : 'دعوة'))

const verse = computed(() => {
  if (inv.value?.quoteType === 'none') return ''
  if (inv.value?.quoteType === 'custom') return inv.value?.customQuote || ''
  return 'وَمِنْ آيَاتِهِ أَنْ خَلَقَ لَكُم مِّنْ أَنفُسِكُمْ أَزْوَاجًا لِّتَسْكُنُوا إِلَيْهَا وَجَعَلَ بَيْنَكُم مَّوَدَّةً وَرَحْمَةً'
})

const story = computed(() => (inv.value?.loveStory || []).filter((m) => m.title))

const wedding = computed(() => (inv.value?.weddingDate ? new Date(inv.value.weddingDate) : null))

const longDate = computed(() => {
  if (!wedding.value) return ''
  try {
    return new Intl.DateTimeFormat('ar-EG', { weekday: 'long', day: 'numeric', month: 'long', year: 'numeric' }).format(wedding.value)
  } catch {
    return wedding.value.toLocaleDateString()
  }
})

const hijriDate = computed(() => {
  if (!wedding.value) return ''
  try {
    return new Intl.DateTimeFormat('ar-SA-u-ca-islamic', { day: 'numeric', month: 'long', year: 'numeric' }).format(wedding.value)
  } catch {
    return ''
  }
})

const timeText = computed(() => {
  if (!wedding.value) return ''
  try {
    return new Intl.DateTimeFormat('ar-EG', { hour: 'numeric', minute: '2-digit' }).format(wedding.value)
  } catch {
    return ''
  }
})

const mapUrl = computed(() => {
  if (inv.value?.mapUrl) return inv.value.mapUrl
  const q = [inv.value?.venue, inv.value?.venueAddress].filter(Boolean).join(' ')
  return q ? `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(q)}` : ''
})

const remaining = ref<{ days: number; hours: number; minutes: number; seconds: number } | null>(null)
let timer: ReturnType<typeof setInterval> | null = null

const tick = () => {
  if (!wedding.value) {
    remaining.value = null
    return
  }
  const diff = wedding.value.getTime() - Date.now()
  if (diff <= 0) {
    remaining.value = { days: 0, hours: 0, minutes: 0, seconds: 0 }
    return
  }
  remaining.value = {
    days: Math.floor(diff / 86400000),
    hours: Math.floor((diff / 3600000) % 24),
    minutes: Math.floor((diff / 60000) % 60),
    seconds: Math.floor((diff / 1000) % 60),
  }
}

const pad = (n: number) => String(n).padStart(2, '0')

const open = () => {
  opened.value = true
  if (typeof window !== 'undefined') window.scrollTo({ top: 0 })
  nextTick(() => {
    observeReveals()
    if (audioSrc.value) toggleAudio()
  })
}

const send = () => {
  if (!form.guestName) return
  sending.value = true
  emit('submit-rsvp', { ...form })
  sending.value = false
  sent.value = true
}

onMounted(() => {
  tick()
  timer = setInterval(tick, 1000)
})
onBeforeUnmount(() => {
  if (timer) clearInterval(timer)
  io?.disconnect()
  audioEl.value?.pause()
})

/* copy lives in one place so the template can be reused by any locale */
const copy = {
  ar: {
    openCta: 'اضغط لفتح الدعوة',
    date: 'التاريخ',
    time: 'الوقت',
    venue: 'المكان',
    countdown: 'بَاقِي عَلَى الفَرَح',
    day: 'يَوم',
    hour: 'سَاعَة',
    minute: 'دَقِيقَة',
    second: 'ثَانِيَة',
    story: 'حكايتنا',
    openMap: 'افتح الموقع على الخريطة',
    rsvpTitle: 'تأكيد الحضور',
    rsvpSub: 'وجودكم يشرفنا — نرجو تأكيد الحضور قبل الموعد',
    rsvpThanks: 'وصلنا تأكيدك، شكراً لك.',
    name: 'الاسم',
    guests: 'عدد الأشخاص',
    wish: 'كلمة للعروسين (اختياري)',
    yes: 'هحضر',
    no: 'مش هقدر',
    send: 'أكّد الحضور',
    sending: '...',
  },
}
const t = (key: keyof (typeof copy)['ar']) => copy.ar[key]
</script>

<style scoped>
.na-root {
  font-family: 'Tajawal', system-ui, -apple-system, sans-serif;
  color: #2D2320;
  background: var(--na-cream);
  max-width: 480px;
  margin: 0 auto;
  -webkit-font-smoothing: antialiased;
}
.na-root * { box-sizing: border-box; }

/* ---------- motion ---------- */
.na-cover-fade-leave-active { transition: opacity .42s ease, transform .42s ease; }
.na-cover-fade-leave-to { opacity: 0; transform: scale(1.03); }

.na-cover .na-seal { animation: na-breathe 3.6s ease-in-out infinite; }
.na-cover .na-open { animation: na-hint 2.6s ease-in-out infinite; }
@keyframes na-breathe { 0%,100% { transform: scale(1); } 50% { transform: scale(1.025); } }
@keyframes na-hint { 0%,100% { opacity: .45; } 50% { opacity: .9; } }

.na-anim-arch { animation: na-arch-in .95s cubic-bezier(.2,.7,.2,1) both; }
@keyframes na-arch-in { from { opacity: 0; transform: scale(.965); } to { opacity: 1; transform: none; } }

.na-anim-names { animation: na-rise .9s cubic-bezier(.2,.7,.2,1) .18s both; }
.na-anim-line { animation: na-fadein .8s ease .42s both; }
.na-anim-kicker { animation: na-rise .8s cubic-bezier(.2,.7,.2,1) .5s both; }
@keyframes na-rise { from { opacity: 0; transform: translateY(16px); } to { opacity: 1; transform: none; } }
@keyframes na-fadein { from { opacity: 0; } to { opacity: 1; } }

.na-reveal { opacity: 0; transform: translateY(26px); transition: opacity .7s cubic-bezier(.2,.7,.2,1), transform .7s cubic-bezier(.2,.7,.2,1); }
.na-reveal.is-in { opacity: 1; transform: none; }
@media (prefers-reduced-motion: reduce) {
  .na-reveal, .na-anim-arch, .na-anim-names, .na-anim-line, .na-anim-kicker { opacity: 1 !important; transform: none !important; animation: none !important; }
  .na-cover .na-seal, .na-cover .na-open { animation: none; }
}

/* floating audio toggle */
.na-audio {
  position: fixed; inset-inline-end: 16px; bottom: 20px; z-index: 40;
  width: 44px; height: 44px; border-radius: 50%;
  background: rgba(34,6,14,.55); backdrop-filter: blur(6px);
  border: 1px solid rgba(197,160,89,.5); color: var(--na-gold);
  display: flex; align-items: center; justify-content: center; cursor: pointer;
}

/* 1 cover */
.na-cover {
  min-height: 100svh;
  background: radial-gradient(120% 80% at 50% 0%, #5a1a2c 0%, var(--na-ox) 45%, var(--na-ink) 100%);
  display: flex; flex-direction: column; align-items: center; justify-content: center;
  position: relative; cursor: pointer;
}
.na-frame { position: absolute; inset: 18px; border: 1px solid rgba(197,160,89,.35); }
.na-frame::after { content: ''; position: absolute; inset: 6px; border: 1px solid rgba(197,160,89,.18); }
.na-seal {
  width: 132px; height: 132px; border-radius: 50%;
  border: 1px solid rgba(197,160,89,.75);
  display: flex; align-items: center; justify-content: center; position: relative;
}
.na-seal::before { content: ''; position: absolute; inset: 9px; border-radius: 50%; border: 1px solid rgba(197,160,89,.45); }
.na-seal span { font-family: 'Amiri', serif; font-size: 34px; color: var(--na-gold); letter-spacing: 2px; }
.na-open { margin-top: 38px; font-size: 12px; letter-spacing: 3px; color: rgba(245,239,230,.6); font-weight: 300; }
.na-brand { font-size: 11px; letter-spacing: 5px; color: rgba(197,160,89,.75); }
.na-cover .na-brand { position: absolute; bottom: 34px; }

/* 2 hero */
.na-hero { background: var(--na-cream); padding: 56px 26px 52px; text-align: center; }
.na-arch { position: relative; width: 100%; height: 430px; color: var(--na-gold); }
.na-arch-outline { position: absolute; inset: 0; width: 100%; height: 100%; z-index: 2; }
.na-photo { position: absolute; inset: 0; overflow: hidden; }
.na-photo img { width: 100%; height: 100%; object-fit: cover; filter: saturate(.82) contrast(1.02); }
.na-photo::after { content: ''; position: absolute; inset: 0; background: linear-gradient(180deg, rgba(34,6,14,.05) 0%, rgba(34,6,14,.45) 100%); }
.na-photo-empty {
  width: 100%; height: 100%;
  background:
    radial-gradient(120% 90% at 50% 10%, rgba(197,160,89,.16), transparent 60%),
    linear-gradient(160deg, #4a1525, #22060e);
  position: relative;
}
.na-photo-empty::after {
  content: ''; position: absolute; inset: 22%;
  border: 1px solid rgba(197,160,89,.22);
  border-radius: 50% 50% 0 0 / 62% 62% 0 0;
}
.na-names { margin-top: 34px; line-height: 1.5; }
.na-name { font-family: 'Amiri', serif; font-size: 52px; font-weight: 700; color: var(--na-ox); display: block; }
.na-wa { font-family: 'Amiri', serif; font-size: 26px; color: var(--na-gold); display: block; margin: 2px 0 4px; }
.na-kicker { margin-top: 22px; font-size: 11px; letter-spacing: 3px; color: #9A8878; font-weight: 400; }
.na-divider { display: flex; align-items: center; justify-content: center; gap: 10px; margin: 26px auto 0; width: 150px; }
.na-divider i { height: 1px; background: var(--na-gold); flex: 1; opacity: .6; }
.na-divider b { width: 5px; height: 5px; background: var(--na-gold); transform: rotate(45deg); }

/* 3 verse */
.na-verse { background: var(--na-ox); padding: 52px 30px; text-align: center; position: relative; }
.na-verse::before, .na-verse::after { content: ''; position: absolute; left: 26px; right: 26px; height: 1px; background: rgba(197,160,89,.3); }
.na-verse::before { top: 18px; }
.na-verse::after { bottom: 18px; }
.na-verse p { font-family: 'Amiri', serif; font-size: 22px; line-height: 2.05; color: var(--na-gold); margin: 0; }

/* 4 details */
.na-details { background: var(--na-cream); padding: 46px 26px; }
.na-row { display: flex; align-items: baseline; justify-content: space-between; padding: 17px 0; border-bottom: 1px solid rgba(122,106,93,.22); }
.na-row:last-child { border-bottom: 0; }
.na-k { font-size: 11px; letter-spacing: 3px; color: var(--na-muted); font-weight: 500; }
.na-v { font-family: 'Amiri', serif; font-size: 20px; color: var(--na-ox); text-align: left; }
.na-v small { display: block; font-family: 'Tajawal', sans-serif; font-size: 12px; color: var(--na-muted); margin-top: 3px; }

/* 5 countdown */
.na-count { background: linear-gradient(180deg, #4a1525, #380f1d); padding: 46px 26px; text-align: center; }
.na-lbl { font-size: 11px; letter-spacing: 4px; color: rgba(245,239,230,.55); margin-bottom: 22px; }
.na-grid { display: flex; gap: 10px; justify-content: center; }
.na-cell { flex: 1; border: 1px solid rgba(197,160,89,.35); padding: 14px 4px 10px; background: rgba(0,0,0,.12); }
.na-num { font-family: 'Amiri', serif; font-size: 30px; color: var(--na-gold); line-height: 1; font-variant-numeric: tabular-nums; }
.na-u { font-size: 10px; letter-spacing: 2px; color: rgba(245,239,230,.5); margin-top: 7px; }

/* 6 story */
.na-story { background: var(--na-cream2); padding: 56px 26px; }
.na-story h3 { font-family: 'Amiri', serif; font-size: 26px; color: var(--na-ox); font-weight: 400; text-align: center; margin: 0; }
.na-item { margin-top: 34px; position: relative; padding-right: 26px; text-align: right; }
.na-item::before { content: ''; position: absolute; right: 0; top: 7px; width: 7px; height: 7px; border: 1px solid var(--na-gold); transform: rotate(45deg); }
.na-item::after { content: ''; position: absolute; right: 3px; top: 20px; bottom: -28px; width: 1px; background: rgba(197,160,89,.4); }
.na-item:last-child::after { display: none; }
.na-d { font-size: 10px; letter-spacing: 3px; color: var(--na-gold); font-weight: 500; }
.na-t { font-family: 'Amiri', serif; font-size: 19px; color: var(--na-ox); margin-top: 5px; }
.na-p { font-size: 13px; line-height: 1.85; color: var(--na-muted); margin-top: 4px; font-weight: 300; }

/* 7 map */
.na-map { background: var(--na-cream); padding: 0 26px 56px; }
.na-card { border: 1px solid rgba(197,160,89,.5); padding: 26px 22px; text-align: center; }
.na-pin { width: 34px; height: 34px; margin: 0 auto 12px; border: 1px solid var(--na-gold); border-radius: 50%; position: relative; }
.na-pin::after { content: ''; position: absolute; inset: 0; margin: auto; width: 8px; height: 8px; background: var(--na-gold); border-radius: 50%; }
.na-vn { font-family: 'Amiri', serif; font-size: 22px; color: var(--na-ox); }
.na-ad { font-size: 12px; color: var(--na-muted); margin-top: 6px; font-weight: 300; line-height: 1.7; }
.na-btn { display: inline-block; margin-top: 18px; border: 1px solid var(--na-ox); color: var(--na-ox); font-size: 12px; letter-spacing: 2px; padding: 11px 26px; font-weight: 500; text-decoration: none; }

/* 8 rsvp */
.na-rsvp { background: var(--na-ox); padding: 56px 26px 64px; text-align: center; }
.na-rsvp h3 { font-family: 'Amiri', serif; font-size: 28px; color: var(--na-gold); font-weight: 400; margin: 0; }
.na-sub { font-size: 12px; color: rgba(245,239,230,.6); margin: 8px 0 0; font-weight: 300; line-height: 1.8; }
.na-field { width: 100%; margin-top: 14px; border: 1px solid rgba(197,160,89,.35); padding: 14px 16px; text-align: right; font-size: 14px; color: #F5EFE6; background: rgba(0,0,0,.12); font-family: inherit; }
.na-field::placeholder { color: rgba(245,239,230,.45); }
.na-yesno { display: flex; gap: 10px; margin-top: 14px; }
.na-yesno button { flex: 1; border: 1px solid rgba(197,160,89,.35); padding: 13px; font-size: 13px; color: rgba(245,239,230,.75); background: transparent; font-family: inherit; cursor: pointer; }
.na-yesno button.on { background: var(--na-gold); color: #2A0812; border-color: var(--na-gold); font-weight: 700; }
.na-send { width: 100%; margin-top: 18px; background: var(--na-gold); color: #2A0812; padding: 15px; font-size: 14px; font-weight: 700; letter-spacing: 1px; border: 0; font-family: inherit; cursor: pointer; }
.na-send:disabled { opacity: .55; cursor: default; }
.na-thanks { margin-top: 22px; color: var(--na-gold); font-size: 14px; }

/* 9 footer */
.na-foot { background: var(--na-ink); padding: 46px 26px 40px; text-align: center; color: var(--na-gold); }
.na-bq { width: 120px; height: 60px; margin: 0 auto 18px; display: block; }
</style>
