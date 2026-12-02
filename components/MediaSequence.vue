<script setup lang="ts">
import { resolveAssetUrl, useSlideContext } from '@slidev/client'
import { computed, onBeforeUnmount, ref, watch } from 'vue'

type MediaItem = {
  src: string
  at?: number
  type?: 'image' | 'video'
  alt?: string
  fit?: 'contain' | 'cover'
  autoplay?: boolean
  muted?: boolean
  loop?: boolean
  controls?: boolean
}

const props = withDefaults(defineProps<{
  media: string | (string | MediaItem)[]
  fit?: 'contain' | 'cover'
  autoplay?: boolean
  muted?: boolean
  loop?: boolean
  controls?: boolean
}>(), {
  fit: 'contain',
  autoplay: true,
  muted: true,
  loop: true,
  controls: true,
})

const { $clicks } = useSlideContext()
const video = ref<{ $el: HTMLVideoElement } | null>(null)

function assetUrl(src: string) {
  // Dynamic component inputs need the deployment base, including on GitHub Pages.
  if (/^(?:[a-z][a-z\d+.-]*:|\/\/)/i.test(src))
    return src
  return resolveAssetUrl(`/${src.replace(/^(?:\.\/|\/)/, '')}`)
}

const items = computed(() => {
  const input = typeof props.media === 'string' ? [props.media] : props.media
  let nextStep = 0

  return input.map((value, index) => {
    const item = typeof value === 'string' ? { src: value } : value
    if (!item || typeof item.src !== 'string' || !item.src.trim())
      throw new Error(`[MediaSequence] Item ${index + 1} needs a nonempty src.`)

    const at = item.at ?? nextStep
    if (!Number.isInteger(at) || at < nextStep) {
      throw new Error(
        `[MediaSequence] Item ${index + 1}: at must be an integer >= ${nextStep}.`,
      )
    }
    nextStep = at + 1

    const src = item.src.trim()
    const type = item.type ?? (/\.(?:mp4|webm|ogv|ogg|mov|m4v)(?:$|[?#])/i.test(src) ? 'video' : 'image')
    if (type !== 'image' && type !== 'video')
      throw new Error(`[MediaSequence] Item ${index + 1}: type must be image or video.`)

    return { ...item, src: assetUrl(src), at, type }
  })
})

const lastStep = computed(() => items.value.at(-1)?.at ?? 0)
const currentItem = computed(() => items.value.findLast(item => item.at <= $clicks.value))

function pauseVideo() {
  video.value?.$el.pause()
}

// Stop the old video before Vue replaces it with the next image or video.
watch(currentItem, pauseVideo, { flush: 'pre' })
onBeforeUnmount(pauseVideo)
</script>

<template>
  <div class="media-sequence">
    <!-- An absolute click index reserves steps without shifting v-clicks lists. -->
    <span
      v-if="lastStep > 0"
      :key="lastStep"
      v-click="lastStep"
      class="click-registration"
      aria-hidden="true"
    />

    <img
      v-if="currentItem?.type === 'image'"
      :key="`image:${currentItem.at}:${currentItem.src}`"
      :src="currentItem.src"
      :alt="currentItem.alt ?? ''"
      :style="{ objectFit: currentItem.fit ?? props.fit }"
      class="media-item"
    >

    <SlidevVideo
      v-else-if="currentItem?.type === 'video'"
      :key="`video:${currentItem.at}:${currentItem.src}`"
      ref="video"
      :src="currentItem.src"
      :autoplay="currentItem.autoplay ?? props.autoplay"
      :muted="currentItem.muted ?? props.muted"
      :loop="currentItem.loop ?? props.loop"
      :controls="currentItem.controls ?? props.controls"
      :style="{ objectFit: currentItem.fit ?? props.fit }"
      autoreset="slide"
      playsinline
      preload="metadata"
      class="media-item"
    />
  </div>
</template>

<style scoped>
.media-sequence {
  position: relative;
  width: 100%;
  height: 100%;
  min-width: 0;
  min-height: 0;
}

.media-item {
  position: absolute;
  inset: 0;
  display: block;
  width: 100%;
  height: 100%;
  max-width: 100%;
  max-height: 100%;
}

.click-registration {
  display: none;
}
</style>
