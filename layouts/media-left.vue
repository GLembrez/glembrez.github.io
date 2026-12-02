<script setup>
import MediaSequence from '../components/MediaSequence.vue'

const props = defineProps({
  media: {
    type: [String, Array],
    required: true,
  },

  columns: {
    type: String,
    default: '1fr 1fr',
  },
})
</script>

<template>
  <div
    class="slidev-layout media-left"
    :style="{ gridTemplateColumns: props.columns }"
  >
    <div class="media-column">
      <MediaSequence :media="props.media" />
    </div>

    <div class="content-column">
      <slot />
    </div>
  </div>
</template>

<style scoped>
.slidev-layout.media-left {
  display: grid;
  grid-template-rows: minmax(0, 1fr);

  width: 100%;
  height: 100%;
  padding: 40px 56px;

  align-items: center;
}

.media-column,
.content-column {
  min-width: 0;
}

.media-column {
  align-self: stretch;
  min-height: 0;
  padding: 7%;
}

.content-column {
  padding: 0 5% 5% 10%;
}
</style>
