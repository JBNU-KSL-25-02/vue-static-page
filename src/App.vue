<template>
  <main class="app">
    <!-- 배경 장식 -->
    <div class="sky-gradient"></div>
    <div class="stars"></div>

    <!-- 떠다니는 구름 -->
    <div class="cloud cloud-1" aria-hidden="true"></div>
    <div class="cloud cloud-2" aria-hidden="true"></div>

    <!-- 달 & 토끼 실루엣 -->
    <section class="hero" role="img" aria-label="보름달과 토끼 실루엣">
      <div class="moon">
        <svg class="rabbit" viewBox="0 0 120 120" aria-hidden="true">
          <!-- 아주 단순화된 토끼 실루엣 -->
          <path
              d="M78 48c6-7 4-17-3-22-6-4-14-3-19 2 1-7-3-14-9-17-8-4-18 0-22 9-4 8-1 17 6 22-8 5-13 14-13 24 0 16 14 29 31 29s31-13 31-29c0-6-2-12-6-18l4 0z"
              fill="currentColor"
          />
          <circle cx="50" cy="70" r="6" fill="#ffecc9" opacity="0.5"/>
        </svg>
      </div>
      <h1 class="title">한가위 보름달처럼<br />마음도 가득 찼으면</h1>
      <p class="subtitle">풍성한 추석 보내세요 · 풍요와 안녕을 빌어요</p>

      <!-- 액션 버튼들 -->
      <div class="actions">
        <button class="btn" @click="toggleLanterns">
          <span v-if="lanternOn">연등 끄기</span>
          <span v-else>연등 켜기</span>
        </button>
        <button class="btn outline" @click="scrollToWishes">덕담 남기기</button>
      </div>
    </section>

    <!-- 떠다니는 연등 -->
    <transition-group name="lantern" tag="div" class="lantern-wrap" v-if="lanternOn">
      <div class="lantern" v-for="n in 6" :key="n" :style="lanternStyle(n)" aria-hidden="true">
        <div class="lantern-body"></div>
        <div class="lantern-light"></div>
        <div class="lantern-tail"></div>
      </div>
    </transition-group>

    <!-- 덕담 섹션 -->
    <section class="wishes" ref="wishesRef" aria-labelledby="wishes-title">
      <h2 id="wishes-title">오늘의 덕담</h2>
      <form class="wish-form" @submit.prevent="addWish">
        <input
            v-model.trim="draft"
            class="input"
            type="text"
            maxlength="60"
            placeholder="예) 가족 모두 건강하고, 하는 일마다 술술 풀리길!"
            aria-label="덕담 입력"
        />
        <button class="btn small" :disabled="!draft">남기기</button>
      </form>

      <ul class="wish-list" v-if="wishes.length">
        <li v-for="(w, i) in wishes" :key="w.id" class="wish-item">
          <span class="bullet" aria-hidden="true">🌕</span>
          <span class="text">{{ w.text }}</span>
          <button class="remove" @click="removeWish(i)" aria-label="삭제">×</button>
        </li>
      </ul>
      <p v-else class="empty">아직 덕담이 없어요. 첫 덕담을 남겨보세요!</p>
    </section>

    <footer class="footer">
      <small>© {{ new Date().getFullYear() }} 한가위 웹 · 만든이: 당신 💛</small>
    </footer>
  </main>
</template>

<script setup lang="ts">
import { ref } from 'vue'

type Wish = { id: number; text: string }

const lanternOn = ref(true)
const wishes = ref<Wish[]>([
  { id: 1, text: '보름달처럼 넉넉한 마음 가득하시길!' },
  { id: 2, text: '멀리 있어도 마음만은 한가위에 함께해요.' },
])
const draft = ref('')
const wishesRef = ref<HTMLElement | null>(null)

function toggleLanterns() {
  lanternOn.value = !lanternOn.value
}

function lanternStyle(n: number) {
  const delay = (n * 0.6) + 's'
  const left = (10 + n * 12) % 90
  const scale = 0.8 + (n % 3) * 0.1
  return {
    left: `${left}%`,
    animationDelay: delay,
    transform: `scale(${scale})`,
  }
}

function scrollToWishes() {
  wishesRef.value?.scrollIntoView({ behavior: 'smooth', block: 'start' })
}

function addWish() {
  if (!draft.value) return
  wishes.value.unshift({ id: Date.now(), text: draft.value })
  draft.value = ''
}

function removeWish(index: number) {
  wishes.value.splice(index, 1)
}
</script>

<style scoped>
/* 레이아웃 */
.app {
  min-height: 100svh;
  color: #f8f8fb;
  background: #0a0b18;
  display: grid;
  grid-template-rows: auto auto 1fr auto;
  overflow-x: hidden;
  font-family: ui-sans-serif, system-ui, -apple-system, Segoe UI, Roboto, Noto Sans KR, Apple SD Gothic Neo, 'Malgun Gothic', sans-serif;
}

.hero {
  position: relative;
  text-align: center;
  padding: clamp(3rem, 6vw, 6rem) 1rem 2rem;
}

/* 배경 그라디언트 & 별 */
.sky-gradient {
  position: fixed;
  inset: 0;
  background: radial-gradient(1200px 600px at 50% -10%, #1f235a 0%, #0a0b18 55%);
  z-index: -3;
}

.stars {
  position: fixed; inset: 0;
  background:
      radial-gradient(1px 1px at 10% 20%, #ffffffaa 99%, transparent) repeat,
      radial-gradient(1px 1px at 30% 80%, #ffffff99 99%, transparent) repeat,
      radial-gradient(1px 1px at 70% 10%, #ffffff88 99%, transparent) repeat,
      radial-gradient(1px 1px at 90% 60%, #ffffffaa 99%, transparent) repeat;
  background-size: 400px 400px, 500px 500px, 600px 600px, 700px 700px;
  animation: twinkle 6s linear infinite;
  z-index: -2;
}
@keyframes twinkle {
  0%, 100% { opacity: 0.9 }
  50% { opacity: 0.6 }
}

/* 구름 */
.cloud {
  position: absolute;
  top: 12%;
  width: 240px; height: 70px;
  background: radial-gradient(closest-side, #ffffff1a, #ffffff05);
  filter: blur(2px);
  border-radius: 50px;
  animation: float 28s linear infinite;
  z-index: -1;
}
.cloud-1 { left: -20%; animation-delay: 0s; }
.cloud-2 { left: -35%; top: 22%; width: 320px; animation-delay: 8s; }
@keyframes float {
  from { transform: translateX(0) }
  to { transform: translateX(150vw) }
}

/* 달 & 토끼 */
.moon {
  width: clamp(180px, 28vw, 320px);
  height: clamp(180px, 28vw, 320px);
  margin: 0 auto 1.25rem;
  border-radius: 50%;
  background:
      radial-gradient(circle at 35% 35%, #fff5d6 0%, #ffe5a8 40%, #ffd27d 60%, #fbc266 70%, #eaa95a 100%);
  box-shadow:
      0 0 40px 10px #ffd27d55,
      inset -8px -12px 30px #00000022;
  position: relative;
}
.moon::after {
  /* 달 크레이터 */
  content: '';
  position: absolute;
  inset: 0;
  border-radius: 50%;
  background:
      radial-gradient(circle at 25% 30%, #e9b86a66 0 18%, transparent 20%),
      radial-gradient(circle at 60% 40%, #e9b86a55 0 12%, transparent 15%),
      radial-gradient(circle at 45% 65%, #e9b86a55 0 10%, transparent 12%);
  mix-blend-mode: multiply;
}
.rabbit {
  position: absolute;
  width: 58%;
  left: 52%; top: 48%;
  transform: translate(-50%, -50%) rotate(-8deg);
  color: #a15e2a;
  opacity: 0.55;
  filter: blur(0.2px);
}

/* 타이포 */
.title {
  line-height: 1.2;
  font-size: clamp(1.6rem, 4.5vw, 3rem);
  font-weight: 800;
  letter-spacing: -0.02em;
  text-shadow: 0 2px 18px rgba(255, 214, 125, 0.25);
  margin-bottom: .4rem;
}
.subtitle {
  opacity: 0.85;
  font-size: clamp(0.95rem, 2.2vw, 1.1rem);
  margin-bottom: 1.25rem;
}

/* 버튼 */
.actions { display: inline-flex; gap: .6rem; }
.btn {
  appearance: none; border: none; cursor: pointer;
  background: #ffcc6f;
  color: #231a02;
  padding: .7rem 1rem; border-radius: 999px;
  font-weight: 700; box-shadow: 0 8px 24px rgba(255, 179, 0, .25);
  transition: transform .15s ease, box-shadow .2s ease, filter .2s ease;
}
.btn:hover { transform: translateY(-1px); filter: brightness(1.05) }
.btn:active { transform: translateY(0) scale(.98) }
.btn.outline {
  background: transparent; color: #ffcc6f; border: 2px solid #ffcc6f;
  box-shadow: none;
}
.btn.small { padding: .55rem .9rem; font-weight: 700; }

/* 연등 */
.lantern-wrap {
  position: relative; height: 40vh; min-height: 260px;
  pointer-events: none;
}
.lantern-enter-active, .lantern-leave-active { transition: opacity .5s ease; }
.lantern-enter-from, .lantern-leave-to { opacity: 0; }

.lantern {
  --rise: calc(40vh + 30svh);
  position: absolute; bottom: -80px;
  width: 44px; height: 64px;
  animation: rise 14s linear infinite;
}
@keyframes rise {
  from { transform: translateY(0) }
  to { transform: translateY(calc(-1 * var(--rise))) }
}
.lantern-body {
  width: 100%; height: 100%;
  background: linear-gradient(#ffdd9c, #ffb45d);
  border-radius: 12px 12px 18px 18px;
  box-shadow: inset 0 0 12px #00000022, 0 10px 30px rgba(255, 174, 56, .25);
}
.lantern-light {
  position: absolute; bottom: -12px; left: 50%; transform: translateX(-50%);
  width: 10px; height: 10px; border-radius: 50%;
  background: radial-gradient(circle, #ffd796 0, #ffb84d 60%, transparent 70%);
  filter: blur(0.5px);
}
.lantern-tail {
  position: absolute; bottom: -24px; left: 50%;
  width: 2px; height: 20px; background: #ffb45d; transform: translateX(-50%);
}

/* 덕담 */
.wishes {
  padding: 2.5rem 1rem 3.5rem;
  max-width: 860px; margin: 0 auto;
}
.wishes h2 {
  font-size: clamp(1.3rem, 3vw, 1.6rem);
  margin-bottom: 1rem; font-weight: 800;
}
.wish-form { display: grid; grid-template-columns: 1fr auto; gap: .6rem; }
.input {
  padding: .8rem 1rem; border-radius: 12px; border: 1px solid #ffffff26;
  background: #12142a; color: #eef1ff; outline: none;
  transition: border-color .2s ease, box-shadow .2s ease;
}
.input::placeholder { color: #b7bddb; opacity: .7; }
.input:focus { border-color: #ffcc6f; box-shadow: 0 0 0 4px #ffcc6f22; }

.wish-list { margin-top: 1rem; display: grid; gap: .5rem; }
.wish-item {
  display: grid; grid-template-columns: auto 1fr auto; align-items: center;
  gap: .6rem; padding: .7rem .9rem; background: #0f1226; border-radius: 12px;
  border: 1px solid #ffffff14;
}
.wish-item .bullet { filter: drop-shadow(0 2px 6px rgba(255, 215, 128, .25)); }
.wish-item .text { opacity: .95; }
.wish-item .remove {
  appearance: none; border: none; background: transparent; color: #ffffff90;
  font-size: 1.1rem; cursor: pointer; padding: .2rem .3rem; border-radius: 8px;
}
.wish-item .remove:hover { color: #fff; background: #ffffff14; }

/* 푸터 */
.footer {
  text-align: center; padding: 1.5rem; opacity: .8; font-size: .9rem;
}

/* 반응형 */
@media (min-width: 720px) {
  .lantern { width: 56px; height: 80px; }
  .wishes { padding-top: 3.5rem; }
}
</style>
