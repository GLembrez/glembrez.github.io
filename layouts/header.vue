<script setup>
import { onBeforeUnmount, onMounted, ref, watch } from 'vue'
import MediaSequence from '../components/MediaSequence.vue'

const props = defineProps({
  shortTitle: { type: String, required: true },
  subtitle: { type: String, required: true },
  authorLine: { type: String, required: true },
  media: { type: [String, Array], required: true },
  columns: { type: String, default: '1fr 1fr' },
})

const heading = ref(null)
const titleText = ref(null)
const maximumTitleSize = 64
let resizeObserver

function fitTitle() {
  const title = titleText.value
  const availableWidth = heading.value?.getBoundingClientRect().width
  if (!title || !availableWidth)
    return

  title.style.fontSize = `${maximumTitleSize}px`
  const titleWidth = title.getBoundingClientRect().width
  if (titleWidth > availableWidth) {
    const fittedSize = Math.floor(maximumTitleSize * availableWidth / titleWidth)
    title.style.fontSize = `${fittedSize}px`
  }
}

onMounted(() => {
  fitTitle()
  resizeObserver = new ResizeObserver(fitTitle)
  resizeObserver.observe(heading.value)
  void document.fonts.ready.then(fitTitle)
})

watch(() => props.shortTitle, fitTitle, { flush: 'post' })
onBeforeUnmount(() => resizeObserver?.disconnect())
</script>

<template>
  <div class="slidev-layout header" :style="{ gridTemplateColumns: props.columns }">
    <div class="header-figure">
      <MediaSequence :media="props.media" />
    </div>
    <div class="header-text">
      <h1 ref="heading"><span ref="titleText">{{ props.shortTitle }}</span></h1>
      <p class="subtitle">{{ props.subtitle }}</p>
      <p class="author">{{ props.authorLine }}</p>
    </div>
  </div>
</template>

<style scoped>
.slidev-layout.header {
  display: grid;
  grid-template-rows: minmax(0, 1fr);
  gap: 32px;
  width: 100%;
  height: 100%;
  padding: 40px 100px;
  align-items: center;
}

.header-text {
  min-width: 0;
  text-align: left;
}

.header h1 {
  margin: 0 0 16px;
  line-height: 1.05;
}

.header h1 span {
  display: inline-block;
  text-transform: uppercase;
  white-space: nowrap;
}

.header .subtitle {
  margin: 0;
  font-size: 16px;
  opacity: 1;
}

.header .author {
  margin: 24px 0 0;
  color: var(--muted);
  white-space: nowrap;
  font-size: 14px;
}

.header-figure {
  align-self: stretch;
  min-width: 0;
  min-height: 0;
}
</style>
