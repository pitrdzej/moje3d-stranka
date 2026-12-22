<script setup>
import { onBeforeUnmount, onMounted, ref, watch } from 'vue'
import * as THREE from 'three'
import { GLTFLoader } from 'three/addons/loaders/GLTFLoader.js'

const props = defineProps({
  progress: { type: Number, default: 0 },
  modelUrl: { type: String, required: true },
  modelName: { type: String, required: true },
  runnerMode: { type: Boolean, default: false },
  compact: { type: Boolean, default: false },
})

const emit = defineEmits(['loaded', 'load-error'])
const host = ref(null)
const status = ref('Načítám Tuliho…')
const hasManualRotation = ref(false)
let renderer
let scene
let camera
let modelRoot
let resizeObserver
let animationFrame
let dragging = false
let isUnmounted = false
let modelRequest = 0
let currentModelUrl = ''
let activeModel = null
let modelReveal = 1
let lastAnimationTimestamp = 0
let lastPointerX = 0
let lastPointerY = 0
let dragRotation = 0
let dragTilt = 0
let groundShadow
let runnerLane = 1
let runnerJump = 0
const target = { x: 1.1, y: 0, yaw: 0, flip: 0, roll: 0, scale: 1 }
const restingPoses = [
  { x: 1.08, y: 0, yaw: 0.08, flip: 0, roll: 0, scale: 1 },
  { x: -1.08, y: 0, yaw: -0.42, flip: -Math.PI * (2 / 3), roll: 0.18, scale: 0.98 },
  { x: 1.05, y: -0.04, yaw: 0.44, flip: -Math.PI * (4 / 3), roll: -0.2, scale: 1.03 },
  { x: -1.08, y: 0, yaw: 0.12, flip: -Math.PI * 2, roll: 0, scale: 1 },
]

function setRunnerState(lane, jump = 0) {
  runnerLane = THREE.MathUtils.clamp(lane, 0, 2)
  runnerJump = THREE.MathUtils.clamp(jump, 0, 1)
  const mobile = window.innerWidth <= 760
  const scale = mobile ? 0.72 : 0.84
  const cameraDistance = camera?.position.z ?? (mobile ? 8.2 : 6.4)
  const aspect = camera?.aspect || 1
  const viewHeight = 2 * cameraDistance * Math.tan(THREE.MathUtils.degToRad(camera?.fov ?? 34) / 2)
  const viewWidth = viewHeight * aspect
  const laneOffset = Math.max(0.3, (viewWidth - 2.7 * scale) / 2 - 0.1)

  target.x = (runnerLane - 1) * laneOffset
  target.y = -1.05 + runnerJump * 1.24
  target.yaw = 0.08
  target.flip = 0
  target.roll = 0
  target.scale = scale
}

function updateTarget(progress) {
  const first = Math.min(Math.floor(progress), restingPoses.length - 1)
  const second = Math.min(first + 1, restingPoses.length - 1)
  const amount = progress - first
  const from = restingPoses[first]
  const to = restingPoses[second]
  const mobile = window.innerWidth <= 760
  const reduceMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches

  if (props.compact) {
    target.x = 0
    target.y = 0.02
    target.yaw = 0.08
    target.flip = 0
    target.roll = 0
    target.scale = mobile ? 0.58 : 0.7
    return
  }

  if (props.runnerMode) {
    setRunnerState(runnerLane, runnerJump)
    return
  }

  target.x = mobile ? 0 : THREE.MathUtils.lerp(from.x, to.x, amount)
  target.y = THREE.MathUtils.lerp(from.y, to.y, amount) - (mobile ? 0.94 : 0)
  target.yaw = reduceMotion ? 0.08 : THREE.MathUtils.lerp(from.yaw, to.yaw, amount)
  target.flip = reduceMotion ? 0 : THREE.MathUtils.lerp(from.flip, to.flip, amount)
  target.roll = reduceMotion ? 0 : THREE.MathUtils.lerp(from.roll, to.roll, amount)
  target.scale = THREE.MathUtils.lerp(from.scale, to.scale, amount) * (mobile ? 0.55 : 1)
}

function disposeModel(object) {
  const textures = new Set()
  object.traverse((child) => {
    child.geometry?.dispose()
    const materials = Array.isArray(child.material)
      ? child.material
      : child.material
        ? [child.material]
        : []
    materials.forEach((material) => {
      Object.values(material).forEach((value) => {
        if (value?.isTexture) textures.add(value)
      })
      material.dispose()
    })
  })
  textures.forEach((texture) => texture.dispose())
}

function updateCanvasSemantics(modelName) {
  const canvas = renderer?.domElement
  if (!canvas) return

  canvas.setAttribute('role', props.compact ? 'img' : 'application')
  canvas.tabIndex = props.compact ? -1 : 0
  canvas.setAttribute(
    'aria-label',
    props.compact
      ? `3D model medvídka ${modelName}.`
      : `Interaktivní 3D prohlížeč medvídka ${modelName}. Použij šipky k otočení a Home k návratu do původní polohy.`,
  )
}

function loadModel(url) {
  if (!modelRoot || !url || isUnmounted) return
  if (url === currentModelUrl) {
    modelRequest += 1
    status.value = ''
    emit('loaded', url)
    return
  }

  const request = ++modelRequest
  const requestedName = props.modelName
  if (!activeModel) status.value = `Načítám ${requestedName}…`

  new GLTFLoader().load(
    url,
    (gltf) => {
      if (isUnmounted || request !== modelRequest || props.modelUrl !== url) {
        disposeModel(gltf.scene)
        return
      }

      const bear = new THREE.Group()
      bear.add(gltf.scene)
      const bounds = new THREE.Box3().setFromObject(bear)
      const size = bounds.getSize(new THREE.Vector3())
      const center = bounds.getCenter(new THREE.Vector3())
      const modelScale = 2.7 / Math.max(size.x, size.y, size.z)

      bear.position.set(-center.x * modelScale, -center.y * modelScale, -center.z * modelScale)
      bear.scale.setScalar(modelScale)
      const previousModel = activeModel
      if (previousModel) {
        modelRoot.remove(previousModel)
        disposeModel(previousModel)
        modelReveal = 0
      } else {
        modelReveal = 1
      }
      modelRoot.add(bear)
      activeModel = bear
      currentModelUrl = url
      status.value = ''
      updateCanvasSemantics(requestedName)
      updateTarget(props.progress)
      emit('loaded', url)
    },
    undefined,
    (error) => {
      if (isUnmounted || request !== modelRequest || props.modelUrl !== url) return
      console.error(`3D model „${requestedName}“ se nepodařilo načíst:`, error)
      emit('load-error', url)
      status.value = activeModel
        ? `Model „${requestedName}“ se nepodařilo načíst; zobrazuji předchozího medvídka.`
        : `Model „${requestedName}“ se nepodařilo načíst.`
    },
  )
}

function onPointerDown(event) {
  if (!modelRoot || (event.pointerType === 'mouse' && event.button !== 0)) return
  dragging = true
  lastPointerX = event.clientX
  lastPointerY = event.clientY
  event.currentTarget.setPointerCapture(event.pointerId)
  event.currentTarget.style.cursor = 'grabbing'
}

function onPointerMove(event) {
  if (!dragging) return
  const deltaX = event.clientX - lastPointerX
  const deltaY = event.clientY - lastPointerY
  lastPointerX = event.clientX
  lastPointerY = event.clientY
  dragRotation += deltaX * 0.008
  if (event.pointerType === 'mouse') {
    dragTilt = THREE.MathUtils.clamp(dragTilt + deltaY * 0.003, -0.22, 0.22)
  }
  hasManualRotation.value = true
}

function onPointerUp(event) {
  dragging = false
  if (event.currentTarget.hasPointerCapture(event.pointerId)) {
    event.currentTarget.releasePointerCapture(event.pointerId)
  }
  event.currentTarget.style.cursor = 'grab'
}

function onKeyDown(event) {
  if (
    props.compact &&
    ['ArrowLeft', 'ArrowRight', 'ArrowUp', 'ArrowDown'].includes(event.key)
  ) {
    return
  }

  if (
    props.runnerMode &&
    ['ArrowLeft', 'ArrowRight', 'ArrowUp', 'ArrowDown', ' ', 'Space'].includes(event.key)
  ) {
    return
  }

  const step = 0.16
  if (event.key === 'ArrowLeft') dragRotation -= step
  else if (event.key === 'ArrowRight') dragRotation += step
  else if (event.key === 'ArrowUp') dragTilt = THREE.MathUtils.clamp(dragTilt - step, -0.22, 0.22)
  else if (event.key === 'ArrowDown') dragTilt = THREE.MathUtils.clamp(dragTilt + step, -0.22, 0.22)
  else if (event.key === 'Home') {
    resetView()
    event.preventDefault()
    return
  } else return

  hasManualRotation.value = true
  event.preventDefault()
}

function resetView() {
  dragRotation = 0
  dragTilt = 0
  hasManualRotation.value = false
}

defineExpose({ resetView, setRunnerState })

function resizeScene() {
  if (!renderer || !host.value) return
  const { width, height } = host.value.getBoundingClientRect()
  if (!width || !height) return

  renderer.setSize(width, height, false)
  camera.aspect = width / height
  camera.position.z = props.runnerMode
    ? (window.innerWidth <= 760 ? 8.2 : 6.4)
    : (window.innerWidth <= 760 ? 7.1 : 5.8)
  camera.updateProjectionMatrix()
  updateTarget(props.progress)
}

function animate(timestamp) {
  animationFrame = window.requestAnimationFrame(animate)
  if (!renderer || !modelRoot) return

  const elapsed = performance.now() * 0.001
  const delta = lastAnimationTimestamp
    ? Math.min((timestamp - lastAnimationTimestamp) / 1000, 0.05)
    : 1 / 60
  lastAnimationTimestamp = timestamp
  const positionEase = 1 - Math.exp(-(props.runnerMode ? 11 : 2.8) * delta)
  const rotationEase = 1 - Math.exp(-2.1 * delta)
  const shadowEase = 1 - Math.exp(-3.1 * delta)

  modelRoot.position.x += (target.x - modelRoot.position.x) * positionEase
  const runBob = props.runnerMode
    ? Math.abs(Math.sin(elapsed * 9)) * 0.035
    : Math.sin(elapsed * 0.8) * 0.018
  const floatY = target.y + runBob
  modelRoot.position.y += (floatY - modelRoot.position.y) * positionEase
  modelRoot.rotation.x +=
    (target.flip + dragTilt + Math.sin(elapsed * 0.34) * 0.012 - modelRoot.rotation.x) * rotationEase
  modelRoot.rotation.y +=
    (target.yaw + dragRotation + Math.sin(elapsed * 0.25) * 0.025 - modelRoot.rotation.y) * rotationEase
  modelRoot.rotation.z +=
    (
      target.roll +
      (props.runnerMode ? Math.sin(elapsed * 7) * 0.025 : Math.sin(elapsed * 0.28) * 0.015) -
      modelRoot.rotation.z
    ) * rotationEase
  modelReveal += (1 - modelReveal) * 0.075
  const scale = target.scale + Math.sin(elapsed * 0.7) * 0.005
  modelRoot.scale.setScalar((0.88 + modelReveal * 0.12) * scale)
  if (groundShadow) {
    groundShadow.position.x += (modelRoot.position.x - groundShadow.position.x) * shadowEase
    const shadowY = props.runnerMode ? -1.95 : target.y - 1.34
    groundShadow.position.y += (shadowY - groundShadow.position.y) * shadowEase
  }
  renderer.render(scene, camera)
}

watch([() => props.progress, () => props.runnerMode], ([progress]) => updateTarget(progress))
watch(() => props.modelUrl, loadModel)

onMounted(() => {
  try {
    scene = new THREE.Scene()
    camera = new THREE.PerspectiveCamera(34, 1, 0.1, 100)
    camera.position.set(0, 0.04, 5.8)
    camera.lookAt(0, 0, 0)

    renderer = new THREE.WebGLRenderer({ alpha: true, antialias: true })
    renderer.setPixelRatio(Math.min(window.devicePixelRatio || 1, 1.5))
    renderer.setClearColor(0x000000, 0)
    renderer.outputColorSpace = THREE.SRGBColorSpace
    renderer.toneMapping = THREE.ACESFilmicToneMapping
    renderer.toneMappingExposure = 1.1
    host.value.appendChild(renderer.domElement)

    scene.add(new THREE.HemisphereLight(0xfff9f1, 0x80695d, 2.1))

    const key = new THREE.DirectionalLight(0xfff6e8, 3.2)
    key.position.set(-3, 5, 5)
    scene.add(key)

    const fill = new THREE.DirectionalLight(0xffdfcc, 1.7)
    fill.position.set(4, 1.5, 4)
    scene.add(fill)

    const rim = new THREE.DirectionalLight(0xffffff, 2.2)
    rim.position.set(0, 3, -4)
    scene.add(rim)

    groundShadow = new THREE.Mesh(
      new THREE.CircleGeometry(0.62, 48),
      new THREE.MeshBasicMaterial({ color: 0x554b44, transparent: true, opacity: 0.08 }),
    )
    groundShadow.rotation.x = -Math.PI / 2
    groundShadow.position.y = -1.34
    groundShadow.scale.set(1.55, 0.62, 1)
    scene.add(groundShadow)

    modelRoot = new THREE.Group()
    scene.add(modelRoot)

    loadModel(props.modelUrl)

    resizeObserver = new ResizeObserver(resizeScene)
    resizeObserver.observe(host.value)
    const canvas = renderer.domElement
    canvas.style.cursor = 'grab'
    canvas.style.touchAction = 'pan-y'
    updateCanvasSemantics(props.modelName)
    canvas.addEventListener('pointerdown', onPointerDown)
    canvas.addEventListener('pointermove', onPointerMove)
    canvas.addEventListener('pointerup', onPointerUp)
    canvas.addEventListener('pointercancel', onPointerUp)
    canvas.addEventListener('keydown', onKeyDown)
    resizeScene()
    animate()
  } catch (error) {
    console.error('Three.js scénu medvídka se nepodařilo spustit:', error)
    status.value = '3D scénu se nepodařilo spustit.'
  }
})

onBeforeUnmount(() => {
  isUnmounted = true
  modelRequest += 1
  window.cancelAnimationFrame(animationFrame)
  resizeObserver?.disconnect()
  const canvas = renderer?.domElement
  canvas?.removeEventListener('pointerdown', onPointerDown)
  canvas?.removeEventListener('pointermove', onPointerMove)
  canvas?.removeEventListener('pointerup', onPointerUp)
  canvas?.removeEventListener('pointercancel', onPointerUp)
  canvas?.removeEventListener('keydown', onKeyDown)

  if (scene) disposeModel(scene)
  renderer?.dispose()
  renderer?.domElement.remove()
})
</script>

<template>
  <div ref="host" class="story-model">
    <span v-if="status" class="model-status" role="status" aria-live="polite">{{ status }}</span>
    <button
      v-if="hasManualRotation"
      class="model-reset"
      type="button"
      aria-label="Vrátit medvídka do pózy aktuální scény"
      @click.stop="resetView"
    >
      Vrátit pózu <span aria-hidden="true">↺</span>
    </button>
  </div>
</template>
