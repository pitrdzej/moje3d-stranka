<script setup>
import { computed, onBeforeUnmount, onMounted, ref } from 'vue'
import anime from 'animejs'
import StoryModel from './components/StoryModel.vue'
import { teddyModels } from './data/teddyModels.js'

const scenes = [
  {
    eyebrow: 'TULI · EROTICKÝ MÉĎA',
    title: [{ text: 'Měj intimní scénu se svým plyšovým medvídkem.' }],
    copy: 'Hebký medvídek pro všechny chvíle, kdy se cítíte extrémně osamělí.',
    action: 'Poznat TULIHO',
    href: '/hra.html',
    side: 'left',
  },
  {
    eyebrow: 'LÁSKA NA PRVNÍ DOTYK',
    title: [{ text: 'Tuli je jinotaj vašeho svědomí.' }],
    copy: 'Říše pohybu, osamocení a méněcennosti. Cítí se jako medvěd, bystrý je jako liška.',
    action: 'Osahat si kožíšek',
    href: '#scena-3',
    side: 'right',
  },
  {
    eyebrow: 'TVŮJ MÉĎA, TVÁ PENĚŽENKA',
    title: [
      { text: 'Tvůj svět.' },
      { text: 'Nyní s ', breakBefore: true },
      { text: 'peněženkou.', emphasis: true },
    ],
    copy: 'Medvídek, který umí vše. S vycpanou silikonovou peněženkou na jeho zadnici.',
    action: 'Pokračovat',
    href: '#scena-4',
    side: 'left',
  },
  {
    eyebrow: 'DEPRESE',
    title: [{ text: 'Tuli v minulosti krvavě zavraždil pět lidí.' }],
    copy: 'Dělám si srandu. Tuliho jsem si vymyslel. Není skutečný, ale co dnes je skutečné?',
    action: 'Objevit Tuliho',
    href: '/hra.html',
    side: 'right',
  },
]

const activeScene = ref(0)
const modelProgress = ref(0)
const selectedModelId = ref(teddyModels[0].id)
const selectedModel = computed(
  () => teddyModels.find((model) => model.id === selectedModelId.value) ?? teddyModels[0],
)
const story = ref(null)
let observer
let scrollFrame

function updateScroll() {
  if (scrollFrame) return

  scrollFrame = window.requestAnimationFrame(() => {
    scrollFrame = undefined
    if (!story.value) return

    const progress = (window.scrollY - story.value.offsetTop) / window.innerHeight
    modelProgress.value = Math.max(0, Math.min(scenes.length - 1, progress))
    activeScene.value = Math.round(modelProgress.value)
  })
}

function returnToStory() {
  story.value?.scrollIntoView({ behavior: 'smooth', block: 'start' })
}

onMounted(() => {
  anime({
    targets: '.site-header, .scene-1 .scene-content > *',
    opacity: [0, 1],
    translateY: [16, 0],
    delay: anime.stagger(75, { start: 100 }),
    duration: 720,
    easing: 'easeOutCubic',
  })

  observer = new IntersectionObserver(
    (entries) => {
      entries.forEach((entry) => {
        if (!entry.isIntersecting) return
        anime({
          targets: entry.target.querySelectorAll('.scene-content > *'),
          opacity: [0, 1],
          translateY: [18, 0],
          delay: anime.stagger(65),
          duration: 650,
          easing: 'easeOutCubic',
        })
      })
    },
    { threshold: 0.48 },
  )

  story.value?.querySelectorAll('.story-scene').forEach((scene) => observer.observe(scene))
  window.addEventListener('scroll', updateScroll, { passive: true })
  window.addEventListener('resize', updateScroll)
  updateScroll()
})

onBeforeUnmount(() => {
  observer?.disconnect()
  window.removeEventListener('scroll', updateScroll)
  window.removeEventListener('resize', updateScroll)
  if (scrollFrame) window.cancelAnimationFrame(scrollFrame)
})
</script>

<template>
  <div
    class="page"
    :class="[`page-scene-${activeScene + 1}`, `page-model-${selectedModel.id}`]"
  >
    <header class="site-header">
      <a class="wordmark" href="#nahoru" aria-label="Tuli — začátek stránky">tuli<span>.</span></a>
      <nav class="main-nav" aria-label="Hlavní navigace">
        <a href="#scena-2">Láska na první dotyk</a>
        <a href="#scena-3">Varianty</a>
      </nav>
      <a class="header-link" href="/hra.html">Poznat Tuliho <span aria-hidden="true">↗</span></a>
    </header>

    <main id="nahoru">
      <section ref="story" class="story" aria-label="Příběh medvídka Tuliho">
        <div class="story-stage">
          <div class="scene-light" aria-hidden="true"></div>
          <StoryModel
            :progress="modelProgress"
            :model-url="selectedModel.url"
            :model-name="selectedModel.name"
          />
          <div class="stage-label" aria-hidden="true">TULI&nbsp; / &nbsp;{{ selectedModel.name }}</div>
          <div class="stage-hint" aria-hidden="true"><span>↔</span> POTÁHNI A OTOČ</div>
        </div>

        <section
          v-for="(scene, index) in scenes"
          :id="`scena-${index + 1}`"
          :key="index"
          class="story-scene"
          :class="[`scene-${index + 1}`, `scene-${scene.side}`]"
        >
          <div class="scene-content">
            <p class="scene-eyebrow">
              <span class="eyebrow-mark"></span>
              {{ scene.eyebrow }}
            </p>
            <h1 v-if="index === 0" class="scene-title">
              <template v-for="(part, partIndex) in scene.title" :key="partIndex">
                <br v-if="part.breakBefore" />
                <em v-if="part.emphasis">{{ part.text }}</em>
                <span v-else>{{ part.text }}</span>
              </template>
            </h1>
            <h2 v-else class="scene-title">
              <template v-for="(part, partIndex) in scene.title" :key="partIndex">
                <br v-if="part.breakBefore" />
                <em v-if="part.emphasis">{{ part.text }}</em>
                <span v-else>{{ part.text }}</span>
              </template>
            </h2>
            <p class="scene-copy">{{ scene.copy }}</p>
            <a class="scene-action" :href="scene.href">
              {{ scene.action }}
              <span class="action-arrow" aria-hidden="true">↗</span>
            </a>
            <fieldset v-if="index === 2" class="model-picker">
              <legend>VYBER SI SVÉHO MEDVÍDKA</legend>
              <div class="model-options">
                <label
                  v-for="model in teddyModels"
                  :key="model.id"
                  class="model-choice"
                  :class="{ 'is-selected': selectedModelId === model.id }"
                >
                  <input
                    v-model="selectedModelId"
                    type="radio"
                    name="tuli-model"
                    :value="model.id"
                  />
                  <span class="model-swatch" :style="{ backgroundColor: model.color }"></span>
                  <span>{{ model.label }}</span>
                </label>
              </div>
              <p class="model-description">{{ selectedModel.name }} · samostatný 3D model</p>
            </fieldset>
          </div>
          <div v-if="index === 0" class="scroll-hint" aria-hidden="true">
            <span class="scroll-hint-line"></span>
            <span>SCROLLUJ DÁL</span>
          </div>
        </section>
      </section>

      <section id="zaver" class="closing">
        <div class="closing-content">
          <h2>Měkkost,<br>která <em>zůstává.</em></h2>
          <p class="closing-copy">
            Tuli je tu pro všechna malá dobrodružství. A pro ty chvíle, kdy stačí jen obejmout.
          </p>
          <button class="closing-button" type="button" @click="returnToStory">
            Ještě jednou od začátku <span aria-hidden="true">↑</span>
          </button>
        </div>
      </section>
    </main>
  </div>
</template>
