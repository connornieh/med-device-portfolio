<script setup>
  import { ref, onMounted, onUnmounted } from 'vue'
  import resumePdf from '../assets/resume.pdf'
  import { handleEmailClick } from '../util/util.js'
  
  const slides = [
    `${import.meta.env.BASE_URL}images/portrait.jpg`,
    `${import.meta.env.BASE_URL}images/mom.png`,
    `${import.meta.env.BASE_URL}images/scuba.png`,
    `${import.meta.env.BASE_URL}images/grandma.png`,
    `${import.meta.env.BASE_URL}images/parents.png`,
  ]
  const current = ref(0)
  let timer

  function next() {
    current.value = (current.value + 1) % slides.length
  }
  function prev() {
    current.value = (current.value - 1 + slides.length) % slides.length
  }

  function pauseTimer() {
    if (timer) {
      clearInterval(timer)
      timer = null
    }
  }

  function resumeTimer() {
    if (!timer) {
      timer = setInterval(next, 5000)
    }
  }

  onMounted(() => { timer = setInterval(next, 5000) })
  onUnmounted(() => clearInterval(timer))
</script>

<template>
  <div class="hero">
    <div class="intro-card border rounded-4 shadow-sm">
      <div class="image rounded-3 border ratio ratio-1x1 overflow-hidden" @mouseenter="pauseTimer" @mouseleave="resumeTimer">
        <img :src="slides[current]" alt="Connor Nieh and personal photos" class="w-100 h-100 object-fit-cover" />
        <div class="slide-selectors">
            <button
              v-for="(slide, index) in slides"
              :key="index"
              @click="current = index"
              class="indicator"
              :class="{ active: current === index }"
              type="button"
              :aria-label="`Show photo ${index + 1}`"
              :aria-pressed="current === index"
            ></button>
        </div>
        <div class="slide-arrows d-flex justify-content-between">
          <button @click="prev" type="button" aria-label="Previous photo" class="p-3 bg-transparent border-0">
            <i class="bi bi-chevron-left text-white fs-2"></i>
          </button>
          <button @click="next" type="button" aria-label="Next photo" class="p-3 bg-transparent border-0">
            <i class="bi bi-chevron-right text-white fs-2"></i>
          </button>
        </div>
      </div>
      <div class="info">
        <h4 class="mb-3 dark fw-light">Hey there, I'm Connor 🤙</h4>
        <p class="text fw-light dark">
          I am a bioengineer currently pursuing a Master of Engineering
          degree in MedTech Design at Duke University, with a B.S. in Bioengineering from UC Riverside. 
          I am passionate about applying my strong background in biomedical research and expertise 
          in the design process to create patient-driven innovations with impactful clinical 
          applications. My goal is to contribute to a healthcare landscape that is not only more 
          effective but also more inclusive, using technology as a tool to drive health equity 
          and ensure that high-quality care is accessible to all. I look forward to working with 
          interdisciplinary teams, from clinicians to engineers, to translate unmet clinical needs 
          into safe and effective healthcare technologies.
        </p>
      </div>
    </div>
    <div class="actions">
      <a href="https://www.linkedin.com/in/connor-nieh" target="_blank" aria-label="LinkedIn profile" class="action text-center text-decoration-none bg-white border rounded-4 py-2 px-4 shadow-sm dark" role="button">Connect on LinkedIn!</a>
      <button type="button" @click="handleEmailClick();" aria-label="Email profile" class="action text-center text-decoration-none bg-white border rounded-4 py-2 px-4 shadow-sm dark">Email Me!</button>
      <button data-bs-toggle="modal" data-bs-target="#resumeModal" class="action text-center text-decoration-none bg-white border rounded-4 py-2 px-4 shadow-sm dark d-none d-md-flex" role="button">View my Resume!</button>
      <a :href="resumePdf" download="Connor Nieh Resume.pdf" class="action text-center text-decoration-none bg-white border rounded-4 py-2 px-4 shadow-sm dark d-flex d-md-none" role="button">View my Resume!</a>
    </div>
    <div class="scroll-prompt">
      <p class="text-center light">Scroll to see my projects and professional experiences!</p>
    </div>
  </div>
</template>

<style scoped>
  .hero {
    display: flex;
    flex-direction: column;
    gap: clamp(1.25rem, 3vw, 2rem);
  }

  .intro-card {
    display: grid;
    grid-template-columns: minmax(0, 2fr) minmax(0, 3fr);
    align-items: center;
    gap: clamp(1.25rem, 3vw, 2rem);
    padding: clamp(1rem, 2.5vw, 1.5rem);
  }

  .image, .info {
    width: 100%;
    min-width: 0;
  }

  .text {
    line-height: 1.7;
    text-align: left;
  }

  .actions {
    display: grid;
    grid-template-columns: repeat(3, minmax(0, 1fr));
    gap: 1rem;
  }

  .action {
    display: flex;
    align-items: center;
    justify-content: center;
    min-width: 0;
    min-height: 3rem;
    line-height: 1.5;
  }

  .scroll-prompt {
    display: flex;
    align-items: center;
    gap: 0.75rem;
    font-size: 0.85rem;
    line-height: 1.5;
  }

  .scroll-prompt::before, .scroll-prompt::after {
    content: '';
    flex: 1;
    min-width: 1rem;
    height: 1px;
    background: var(--bs-border-color);
  }

  .scroll-prompt p {
    flex: 0 1 auto;
  }

  .slide-selectors {
    top: auto;
    bottom: 0.5rem;
    left: 0;
    display: flex;
    justify-content: center;
    height: auto;
    z-index: 1;
    pointer-events: none;
  }

  .slide-arrows {
    pointer-events: none;
  }

  .slide-arrows button {
    pointer-events: auto;
    min-width: 2.75rem;
  }

  .indicator {
    display: grid;
    place-items: center;
    width: 2.75rem;
    height: 2.75rem;
    padding: 0;
    border: 0;
    background: transparent;
    cursor: pointer;
    pointer-events: auto;
  }

  .indicator::after {
    content: '';
    width: 0.75rem;
    height: 0.75rem;
    border-radius: 50%;
    border: 1px solid #FFFFFF;
    background-color: rgba(255, 255, 255, 0.5);
    transition: background-color 0.3s ease;
  }
  
  .indicator.active::after {
    background-color: #FFF;
    box-shadow: 0 0 10px 3px rgba(255, 255, 255, 0.75);
  }

  @media (max-width: 991.98px) {
    .intro-card {
      grid-template-columns: minmax(0, 1fr);
    }

    .image {
      max-width: 28rem;
      justify-self: center;
    }
  }

  @media (max-width: 575.98px) {
    .actions {
      grid-template-columns: minmax(0, 1fr);
      gap: 0.75rem;
    }
  }

</style>
