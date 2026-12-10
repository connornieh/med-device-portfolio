<script setup>
  import About from './About.vue'
  import { devices, research } from '../data';
  const base = import.meta.env.BASE_URL
</script>

<template>
  <main class="home-page page-shell border-bottom">
    <section id="about">
      <About />
    </section>
    <section id="devices">
      <h4 class="mb-1 dark fw-light">Medical Devices</h4>
      <p class="medium mb-4 fw-light">Click each card to learn more about my projects!</p>
      <div class="project-grid">
        <div v-for="item in devices" :key="item.slug">
          <router-link class="project-link text-decoration-none" :to="{ name: 'detail', params: { type: 'devices', slug: item.slug } }">
            <div class="project-card border rounded-3 shadow-sm">
              <div class="ratio ratio-4x3 overflow-hidden border rounded-2 bg-light">
                <p v-if="!item.images" class="d-flex justify-content-center align-items-center medium">Photos coming soon!</p>
                <img v-else :src="base + item.images[0]" :alt="item.imageAlts?.[0] ?? item.title" class="w-100 h-100 object-fit-cover" />
              </div>
              <div>
                <p class="fs-6 dark">{{ item.title }}</p>
                <p class="time light">{{ item.time }}</p>
              </div>
            </div>
          </router-link>
        </div>
      </div> 
    </section>
    <section id="research">
      <h4 class="mb-1 dark fw-light">Research</h4>
      <p class="medium mb-4 fw-light">Click each card to learn more about my professional experiences!</p>
      <div class="project-grid">
        <div v-for="item in research" :key="item.slug">
           <router-link class="project-link text-decoration-none" :to="{ name: 'detail', params: { type: 'research', slug: item.slug } }">
            <div class="project-card border rounded-3 shadow-sm">
              <div class="ratio ratio-4x3 overflow-hidden border rounded-2 bg-light">
                <p v-if="!item.images" class="d-flex justify-content-center align-items-center medium">Photos coming soon!</p>
                <img v-else :src="base + item.images[0]" :alt="item.title" class="w-100 h-100 object-fit-cover" />
              </div>
              <div>
                <p class="fs-6 dark">{{ item.title }}</p>
                <p class="time light">{{ item.time }}</p>
              </div>
            </div>
          </router-link>
        </div>
      </div>
    </section>
  </main>
</template>

<style scoped>
  .home-page {
    display: flex;
    flex-direction: column;
    gap: var(--section-gap);
    padding-block: clamp(1rem, 3vw, 2rem) var(--section-gap);
  }

  section {
    min-width: 0;
  }

  #research {
    border-top: 1px solid var(--bs-border-color);
    padding-top: var(--section-gap);
  }

  .project-grid {
    display: grid;
    grid-template-columns: minmax(0, 1fr);
    gap: clamp(1rem, 2.5vw, 1.5rem);
  }

  .project-link {
    display: block;
    height: 100%;
  }

  .project-card {
    display: flex;
    flex-direction: column;
    height: 100%;
    gap: 1rem;
    padding: clamp(1rem, 2vw, 1.25rem);
  }

  .project-card > div:last-child {
    display: flex;
    flex: 1;
    flex-direction: column;
    gap: 0.5rem;
  }

  .time {
    margin-top: auto;
    font-size: 0.8rem;
  }

  @media (min-width: 576px) {
    .project-grid {
      grid-template-columns: repeat(2, minmax(0, 1fr));
    }
  }

  @media (min-width: 992px) {
    .project-grid {
      grid-template-columns: repeat(3, minmax(0, 1fr));
    }
  }
</style>
