<script setup>
import { computed } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import { devices, research } from '@/data'
import { ref, onMounted, onUnmounted } from 'vue'

const route = useRoute()
const router = useRouter()

const base = import.meta.env.BASE_URL

const type = computed(() => route.params.type)      // 'devices' | 'research'
const slug = computed(() => decodeURIComponent(route.params.slug))

const list = computed(() => (type.value === 'devices' ? devices : research))
const item = computed(() => list.value.find(x => x.slug === slug.value))
const images = computed(() => item.value?.images ?? [])
const hasImages = computed(() => images.value.length > 0)

if (!item.value) router.replace({ name: 'home' })

const current = ref(0)
let timer

function next() {
  if (hasImages.value) current.value = (current.value + 1) % images.value.length
}
function prev() {
  if (hasImages.value) current.value = (current.value - 1 + images.value.length) % images.value.length
}

function pauseTimer() {
  if (timer) {
    clearInterval(timer)
    timer = null
  }
}

function resumeTimer() {
  if (!timer && images.value.length > 1) {
    timer = setInterval(next, 5000)
  }
}

function setVideoPlaybackRate(event, playbackRate = 1) {
  event.currentTarget.defaultPlaybackRate = playbackRate
  event.currentTarget.playbackRate = playbackRate
}

onMounted(() => { if (images.value.length > 1) timer = setInterval(next, 5000) })
onUnmounted(() => clearInterval(timer))

</script>

<template>
  <main class="detail-page flex-fill border-bottom">
    <div v-if="item" class="item page-shell">
      <div class="overview-card detail-card border rounded-4 shadow-sm" :class="{ 'has-images': hasImages }">
        <div v-if="hasImages" class="image" @mouseenter="pauseTimer" @mouseleave="resumeTimer" @focusin="pauseTimer" @focusout="resumeTimer">
          <div class="gallery-frame rounded-3 border ratio ratio-4x3 overflow-hidden">
            <img :src="base + images[current]" :alt="item.imageAlts?.[current] ?? item.title" class="w-100 h-100 bg-white" :class="item.imageFit === 'contain' ? 'object-fit-contain' : 'object-fit-cover'" />
            <div v-if="images.length > 1" class="gallery-navigation">
              <button type="button" @click="prev" class="gallery-arrow" aria-label="Previous image">
                <i class="bi bi-chevron-left" aria-hidden="true"></i>
              </button>
              <button type="button" @click="next" class="gallery-arrow" aria-label="Next image">
                <i class="bi bi-chevron-right" aria-hidden="true"></i>
              </button>
            </div>
          </div>
          <div v-if="images.length > 1" class="gallery-indicators" role="group" aria-label="Project images">
            <button
              v-for="(image, index) in images"
              :key="image"
              type="button"
              @click="current = index"
              class="indicator"
              :class="{ active: current === index }"
              :aria-label="`Show image ${index + 1}`"
              :aria-pressed="current === index"
            ></button>
          </div>
        </div>
        <div class="info">
          <h4 class="dark fw-light">{{ item.title }}</h4>
          <p class="mb-3 light fw-light">{{ item.time }}</p>
          <p class="text fw-light dark">
            {{ item.description }}
          </p>
          <a v-if="item.repositoryUrl" :href="item.repositoryUrl" target="_blank" rel="noopener noreferrer" class="d-inline-flex align-items-center gap-2 text-decoration-none border rounded-4 py-2 px-4 shadow-sm dark mt-3">
            <i class="bi bi-github" aria-hidden="true"></i>
            View on GitHub
          </a>
          <div v-if="item.publications?.length" class="publication-links">
            <a v-for="publication in item.publications" :key="publication.url" :href="publication.url" :title="publication.title" :aria-label="`${publication.label}: ${publication.title}`" target="_blank" rel="noopener noreferrer" class="publication-link d-inline-flex align-items-center gap-2 text-decoration-none border rounded-4 py-2 px-4 shadow-sm dark">
              <i class="bi bi-box-arrow-up-right" aria-hidden="true"></i>
              {{ publication.label }}
            </a>
          </div>
        </div>
      </div>
      <div class="details-grid">
        <div class="detail-card rounded-4 shadow-sm border">
          <h4 class="dark fw-light mb-3">Tasks</h4>
          <ul class="m-0 ps-3">
            <li v-for="task in item.tasks" :key="task" class="mx-0 my-2 fw-light">{{ task }}</li>
          </ul>
        </div>
        <div class="detail-card rounded-4 shadow-sm border">
          <h4 class="dark fw-light mb-3">Skills</h4>
          <ul class="m-0 ps-3">
            <li v-for="skill in item.skills" :key="skill" class="mx-0 my-2 fw-light">{{ skill }}</li>
          </ul>
        </div>
      </div>
      <div v-for="video in item.videos ?? []" :key="video.src" class="detail-card rounded-4 shadow-sm border">
        <h4 class="dark fw-light mb-3">{{ video.title }}</h4>
        <video class="project-video w-100 rounded-3 border bg-dark" controls playsinline preload="metadata" :poster="video.poster ? base + video.poster : undefined" :aria-label="video.title" @loadedmetadata="setVideoPlaybackRate($event, video.playbackRate)">
          <source :src="base + video.src" type="video/mp4" />
          Your browser does not support embedded video. <a :href="base + video.src">Download the video</a>.
        </video>
        <p v-if="video.description" class="dark fw-light mt-2">{{ video.description }}</p>
      </div>
    </div>
    <div v-else class="page-shell">
      <h3>Not Found</h3>
    </div>
  </main>
</template>

<style scoped>
  .detail-page {
    padding-block: clamp(1rem, 3vw, 2rem);
  }

  .item,
  .details-grid {
    display: grid;
    gap: clamp(1rem, 2.5vw, 1.5rem);
  }

  .detail-card {
    min-width: 0;
    padding: clamp(1rem, 2.5vw, 1.5rem);
  }

  .overview-card {
    display: grid;
    align-items: center;
    gap: clamp(1.25rem, 3vw, 2rem);
  }

  .image,
  .info {
    min-width: 0;
  }

  .info h4 {
    margin-bottom: 0.5rem;
  }

  .info > a {
    min-height: 2.75rem;
  }

  .publication-links {
    display: flex;
    flex-wrap: wrap;
    gap: 0.75rem;
    margin-top: 1rem;
  }

  .publication-link {
    min-height: 2.75rem;
    max-width: 100%;
  }

  .text,
  .detail-card li,
  .detail-card p {
    line-height: 1.7;
    overflow-wrap: anywhere;
  }

  .gallery-navigation {
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 0.5rem;
    pointer-events: none;
  }

  .gallery-arrow {
    display: grid;
    place-items: center;
    width: 2.75rem;
    height: 2.75rem;
    padding: 0;
    border: 1px solid rgba(68, 68, 68, 0.15);
    border-radius: 50%;
    background: rgba(255, 255, 255, 0.9);
    color: #444;
    pointer-events: auto;
  }

  .gallery-indicators {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    gap: 0.25rem;
    padding-top: 0.25rem;
  }

  .project-video {
    display: block;
    max-height: 36rem;
  }

  li::marker {
    font-size: 0.75rem; 
  }

  .indicator {
    display: grid;
    place-items: center;
    width: 2.75rem;
    height: 2.75rem;
    padding: 0;
    border: 0;
    border-radius: 50%;
    background: transparent;
    cursor: pointer;
  }

  .indicator::after {
    content: '';
    width: 0.75rem;
    height: 0.75rem;
    border-radius: 50%;
    border: 1px solid #777;
    background-color: #FFF;
    transition: background-color 0.3s ease;
  }

  .indicator.active::after {
    background-color: #777;
  }

  .indicator:focus-visible,
  .gallery-arrow:focus-visible {
    outline: 2px solid #444;
    outline-offset: 2px;
  }

  @media (min-width: 48rem) {
    .details-grid {
      grid-template-columns: repeat(2, minmax(0, 1fr));
    }
  }

  @media (min-width: 62rem) {
    .overview-card.has-images {
      grid-template-columns: repeat(2, minmax(0, 1fr));
    }
  }
</style>
