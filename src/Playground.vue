<script setup>
import { computed, onBeforeUnmount, onMounted, ref } from 'vue'
import anime from 'animejs'
import StoryModel from './components/StoryModel.vue'
import { teddyModels } from './data/teddyModels.js'

const columns = 16
const rows = 20
const selectedModelId = ref(teddyModels[0].id)
const selectedModel = computed(
  () => teddyModels.find((model) => model.id === selectedModelId.value) ?? teddyModels[0],
)
const modelLoaded = ref(false)
const modelFailed = ref(false)
const gameState = ref('ready')
const snake = ref([{ x: 7, y: 10 }, { x: 6, y: 10 }, { x: 5, y: 10 }])
const food = ref({ x: 11, y: 9 })
const score = ref(0)
const bestScore = ref(Number(window.localStorage.getItem('tuli-snake-best') || 0))
const gameMessage = ref('Med-věd už si brousí zuby na med (proto to jmeno haha).')

let frameId = 0
let lastFrame = 0
let elapsed = 0
let direction = { x: 1, y: 0 }
let queuedDirection = { x: 1, y: 0 }

const head = computed(() => snake.value[0] ?? { x: 8, y: 10 })
const headStyle = computed(() => cellStyle(head.value))
const foodStyle = computed(() => cellStyle(food.value))
const snakeSegments = computed(() => snake.value.slice(1).map((segment, index) => ({
  ...segment,
  style: cellStyle(segment),
  index,
})))

function cellStyle(position) {
  return {
    left: `${(position.x / columns) * 100}%`,
    top: `${(position.y / rows) * 100}%`,
    width: `${100 / columns}%`,
    height: `${100 / rows}%`,
  }
}

function onModelLoaded(url) {
  if (url !== selectedModel.value.url) return
  modelLoaded.value = true
  modelFailed.value = false
}

function onModelError(url) {
  if (url !== selectedModel.value.url) return
  modelLoaded.value = false
  modelFailed.value = true
}

function stopGameLoop() {
  if (frameId) window.cancelAnimationFrame(frameId)
  frameId = 0
}

function makeFood(occupied) {
  const free = []
  for (let y = 0; y < rows; y += 1) {
    for (let x = 0; x < columns; x += 1) {
      if (!occupied.some((part) => part.x === x && part.y === y)) free.push({ x, y })
    }
  }
  if (!free.length) return null
  return free[Math.floor(Math.random() * free.length)]
}

function resetGame() {
  stopGameLoop()
  gameState.value = 'ready'
  snake.value = [{ x: 7, y: 10 }, { x: 6, y: 10 }, { x: 5, y: 10 }]
  direction = { x: 1, y: 0 }
  queuedDirection = { ...direction }
  food.value = makeFood(snake.value) ?? { x: 11, y: 9 }
  score.value = 0
  elapsed = 0
  lastFrame = 0
  gameMessage.value = 'Tuli už si brousí zuby na med.'
}

function selectModel(modelId) {
  if (modelId === selectedModelId.value) return
  resetGame()
  selectedModelId.value = modelId
  modelLoaded.value = false
  modelFailed.value = false
}

function turn(dx, dy) {
  if (gameState.value !== 'playing') return
  if (dx === -direction.x && dy === -direction.y) return
  queuedDirection = { x: dx, y: dy }
}

function finishGame(message) {
  gameState.value = 'over'
  gameMessage.value = message
  stopGameLoop()
}

function advanceSnake() {
  direction = queuedDirection
  const nextHead = {
    x: head.value.x + direction.x,
    y: head.value.y + direction.y,
  }

  if (nextHead.x < 0 || nextHead.x >= columns || nextHead.y < 0 || nextHead.y >= rows) {
    finishGame('Narazil do zdi. Klasický medvěd.')
    return
  }

  const foundHoney = nextHead.x === food.value.x && nextHead.y === food.value.y
  const bodyToCheck = foundHoney ? snake.value : snake.value.slice(0, -1)
  if (bodyToCheck.some((part) => part.x === nextHead.x && part.y === nextHead.y)) {
    finishGame('Med asi padá daleko od stromu. Haha :)')
    return
  }

  snake.value = [nextHead, ...(foundHoney ? snake.value : snake.value.slice(0, -1))]
  if (foundHoney) {
    score.value += 10
    if (score.value > bestScore.value) {
      bestScore.value = score.value
      window.localStorage.setItem('tuli-snake-best', String(score.value))
    }
    food.value = makeFood(snake.value)
    if (!food.value) {
      finishGame('Vyjedl celé hřiště. Tohle je nový medvědí rekord!')
      return
    }
    gameMessage.value = ['Tohle bylo mega chytrácký.', 'To byla naprávačka.', 'Už je skoro tak tlustý jako tvoje m-'][
      Math.floor(Math.random() * 3)
    ]
  }
}

function animateGame(timestamp) {
  if (gameState.value !== 'playing') return
  if (lastFrame) elapsed += timestamp - lastFrame
  lastFrame = timestamp
  const stepDuration = Math.max(78, 150 - score.value * 0.6)

  if (elapsed >= stepDuration) {
    elapsed %= stepDuration
    advanceSnake()
  }

  if (gameState.value === 'playing') frameId = window.requestAnimationFrame(animateGame)
}

function startGame() {
  if (!modelLoaded.value) return
  resetGame()
  gameState.value = 'playing'
  frameId = window.requestAnimationFrame(animateGame)
}

function onKeyDown(event) {
  const key = event.key.toLowerCase()
  const directions = {
    arrowup: [0, -1],
    w: [0, -1],
    arrowdown: [0, 1],
    s: [0, 1],
    arrowleft: [-1, 0],
    a: [-1, 0],
    arrowright: [1, 0],
    d: [1, 0],
  }
  const next = directions[key]
  if (!next || gameState.value !== 'playing') return
  event.preventDefault()
  turn(next[0], next[1])
}

onMounted(() => {
  document.title = 'Tuli Snake — medvědí klasika'
  window.addEventListener('keydown', onKeyDown)
  anime({
    targets: '.play-header, .play-intro > *, .snake-board-wrap, .snake-panel',
    opacity: [0, 1],
    translateY: [18, 0],
    delay: anime.stagger(75, { start: 60 }),
    duration: 720,
    easing: 'easeOutCubic',
  })
})

onBeforeUnmount(() => {
  window.removeEventListener('keydown', onKeyDown)
  stopGameLoop()
})
</script>

<template>
  <div class="play-page" :class="`page-model-${selectedModel.id}`">
    <header class="play-header">
      <a class="wordmark play-wordmark" href="/" aria-label="Tuli — zpět na hlavní stránku">
        tuli<span>.</span>
      </a>
      <span class="play-header-label">TULI SNAKE · MEDVĚDÍ KLASIKA</span>
      <a class="play-back" href="/"><span aria-hidden="true">←</span> Zpět na příběh</a>
    </header>

    <main class="play-main">
      <section class="play-intro">
        <p class="play-eyebrow"><span></span> NOKIA VIBES. MEDVĚDÍ CHUŤ.</p>
        <h1>Had. Med. <em>Tuli.</em></h1>
        <p>Starý dobrý Snake, jen místo hada máš medvěda. A místo bodů? Med.</p>
      </section>

      <section class="snake-layout" aria-label="Hra Tuli Snake">
        <div class="snake-board-wrap">
          <section class="snake-console" aria-label="Herní konzole Tuli Snake">
            <div class="snake-screen-frame">
              <div class="snake-screen" role="group" aria-label="Obrazovka konzole">
                <div class="screen-topline">
                  <span>TULI SNAKE</span>
                  <span class="screen-signal" aria-hidden="true">▮▮▮</span>
                </div>
                <dl class="screen-stats" aria-label="Skóre hry" aria-live="polite" aria-atomic="true">
                  <div><dt>MED</dt><dd>{{ score }}</dd></div>
                  <div><dt>REKORD</dt><dd>{{ bestScore }}</dd></div>
                </dl>
                <div
                  class="snake-board"
                  role="group"
                  :aria-label="`Herní plocha Tuli Snake, skóre ${score}, délka hada ${snake.length}`"
                >
                  <span
                    v-for="(segment, index) in snakeSegments"
                    :key="`${segment.x}-${segment.y}-${index}`"
                    class="snake-segment"
                    :class="{ 'snake-tail': index === snakeSegments.length - 1 }"
                    :style="segment.style"
                    aria-hidden="true"
                  ></span>
                  <span class="snake-head" :style="headStyle" aria-hidden="true">
                    <span class="bear-face">🧸</span>
                  </span>
                  <span class="honey-pickup" :style="foodStyle" aria-hidden="true">🍯</span>

                  <div v-if="gameState !== 'playing'" class="snake-overlay">
                    <div class="snake-overlay-card">
                      <span class="pixel-heart" aria-hidden="true">{{ gameState === 'over' ? '×' : '♥' }}</span>
                      <p class="play-eyebrow">{{ gameState === 'over' ? 'KONEC HRY' : 'PŘIPRAVEN?' }}</p>
                      <h2>{{ gameState === 'over' ? 'Ajaj, Tuli!' : 'Nokia, ale chlupatá.' }}</h2>
                      <p>
                        {{
                          modelFailed
                            ? 'Medvídka se nepodařilo načíst. Vyber jiného a zkus to znovu.'
                            : gameState === 'over'
                              ? gameMessage
                              : 'S tím medvědem seber co nejvíc medu. Jen pozor na stěny a jeho zvětšující se panděro..'
                        }}
                      </p>
                      <button class="start-button" type="button" :disabled="!modelLoaded" @click="startGame">
                        {{ modelLoaded ? (gameState === 'over' ? 'Ještě jedno kolo' : 'Hrát Snake') : 'Načítám Tuliho…' }}
                        <span aria-hidden="true">{{ modelLoaded ? '→' : '· · ·' }}</span>
                      </button>
                      <span class="overlay-hint">← ↑ ↓ → nebo WASD</span>
                    </div>
                  </div>
                </div>
                <div class="screen-status" role="status" aria-live="polite">{{ gameMessage }}</div>
              </div>
            </div>
          </section>

          <div v-if="gameState === 'playing'" class="snake-dpad" role="group" aria-label="Ovládání hada">
            <button type="button" class="dpad-up" aria-label="Nahoru" @click="turn(0, -1)">↑</button>
            <button type="button" class="dpad-left" aria-label="Doleva" @click="turn(-1, 0)">←</button>
            <button type="button" class="dpad-down" aria-label="Dolů" @click="turn(0, 1)">↓</button>
            <button type="button" class="dpad-right" aria-label="Doprava" @click="turn(1, 0)">→</button>
          </div>
        </div>

        <aside class="snake-panel" aria-labelledby="snake-panel-title">
          <div class="panel-topline">
            <span class="pixel-spark" aria-hidden="true">✳</span>
          </div>
          <h2 id="snake-panel-title">Čím víc medu,<br />tím tlustčí Tuli.</h2>
          <p class="panel-description">
            Zatoč, seber sklenici a sleduj, jak Tuliho ocásek roste. Narazíš do zdi nebo sám do sebe?
            Klasika.
          </p>

          <div class="tuli-mini">
            <div class="mini-model">
              <StoryModel
                :progress="0"
                :model-url="selectedModel.url"
                :model-name="selectedModel.name"
                compact
                @loaded="onModelLoaded"
                @load-error="onModelError"
              />
            </div>
            <div>
              <span class="mini-label">HRDINA DNE</span>
              <span class="mini-caption">Ty jsi jediný hrdina dne. Žádný medvěd tě nenahradí.</span>
            </div>
          </div>

          <ul class="control-guide" aria-label="Ovládání hry">
            <li><kbd>← ↑ ↓ →</kbd><span>změnit směr</span></li>
            <li><kbd>W A S D</kbd><span>taky funguje</span></li>
            <li><span class="guide-touch" aria-hidden="true">✦</span><span>na mobilu použij šipky</span></li>
          </ul>

          <div class="bear-picker">
            <p class="picker-label">VYBER SI MEDVĚDA</p>
            <div class="bear-options" role="group" aria-label="Vyber medvídka">
              <button
                v-for="model in teddyModels"
                :key="model.id"
                type="button"
                :class="{ 'is-selected': selectedModelId === model.id }"
                :aria-pressed="selectedModelId === model.id"
                :aria-label="`Vybrat: ${model.name}`"
                @click="selectModel(model.id)"
              >
                <span :style="{ backgroundColor: model.color }" aria-hidden="true"></span>
                {{ model.label }}
              </button>
            </div>
          </div>
        </aside>
      </section>
    </main>
  </div>
</template>
