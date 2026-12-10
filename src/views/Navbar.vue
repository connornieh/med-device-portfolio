<script setup>
  import { ref } from 'vue'
  import { useRouter } from 'vue-router'
  import resumePdf from '../assets/resume.pdf'
  import { handleEmailClick } from '../util/util.js'

  const router = useRouter()
  const showMobileMenu = ref(false)

  function navigateToHome() {
    router.push({ name: 'home' })
    showMobileMenu.value = false
  }

  function navigateToSection(section) {
    router.push({ name: 'home', hash: `#${section}` })
    showMobileMenu.value = false
  }
</script>

<template>
  <header class="site-header bg-white sticky-top shadow-sm rounded-4" :class="{ 'menu-open': showMobileMenu }" @keydown.esc="showMobileMenu = false">
    <div class="header-content page-shell">
      <h5 class="site-name fw-normal dark">Connor Nieh</h5>
      <nav class="desktop-navigation d-none d-md-flex" aria-label="Primary navigation">
        <button type="button" @click="navigateToHome" class="nav-btn dark">Home</button>
        <button type="button" @click="navigateToSection('devices')" class="nav-btn dark">Devices</button>
        <button type="button" @click="navigateToSection('research')" class="nav-btn dark">Research</button>
      </nav>
      <aside class="header-actions d-none d-md-flex">
        <a href="https://www.linkedin.com/in/connor-nieh" target="_blank" rel="noopener noreferrer" aria-label="LinkedIn profile" class="nav-btn icon-button dark">
          <i class="bi bi-linkedin fs-6" aria-hidden="true"></i>
        </a>
        <button type="button" @click="handleEmailClick();" aria-label="Email profile" class="nav-btn icon-button dark">
          <i class="bi bi-envelope fs-5" aria-hidden="true"></i>
        </button>
        <button type="button" data-bs-toggle="modal" data-bs-target="#resumeModal" class="nav-btn dark">Resume</button>
      </aside>
      <button type="button" class="menu-toggle nav-btn dark d-md-none" @click="showMobileMenu = !showMobileMenu" aria-label="Toggle navigation" :aria-expanded="showMobileMenu" aria-controls="mobile-navigation">
        <i :class="showMobileMenu ? 'bi bi-x-lg' : 'bi bi-list'" aria-hidden="true"></i>
      </button>
    </div>
    <nav v-if="showMobileMenu" id="mobile-navigation" class="mobile-navigation d-md-none rounded-bottom-4 shadow-sm bg-white" aria-label="Mobile navigation">
      <div class="mobile-menu-content page-shell">
        <button type="button" @click="navigateToHome" class="nav-btn dark">Home</button>
        <button type="button" @click="navigateToSection('devices')" class="nav-btn dark">Devices</button>
        <button type="button" @click="navigateToSection('research')" class="nav-btn dark">Research</button>
        <a href="https://www.linkedin.com/in/connor-nieh" target="_blank" rel="noopener noreferrer" aria-label="LinkedIn profile" class="nav-btn dark" @click="showMobileMenu = false">LinkedIn</a>
        <button type="button" @click="handleEmailClick(); showMobileMenu = false" class="nav-btn dark">Email</button>
        <a :href="resumePdf" download="Connor Nieh Resume.pdf" class="nav-btn dark" @click="showMobileMenu = false">Resume</a>
      </div>
    </nav>
  </header>
</template>

<style scoped>
  .site-header {
    flex-shrink: 0;
  }

  .header-content {
    min-height: var(--nav-height);
    display: grid;
    grid-template-columns: minmax(0, 1fr) auto minmax(0, 1fr);
    align-items: center;
    gap: 1rem;
  }

  .site-name {
    margin: 0;
    white-space: nowrap;
  }

  .desktop-navigation,
  .header-actions {
    align-items: center;
    gap: 0.25rem;
  }

  .header-actions {
    justify-self: end;
  }

  .nav-btn {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    min-height: 2.75rem;
    padding: 0.625rem 0.75rem;
    background-color: #FFFFFF;
    border: none;
    border-radius: 8px;
    transition: background-color 0.3s ease;
    text-decoration: none;
  }

  .nav-btn:hover,
  .nav-btn:focus-visible {
    background-color: #EEEEEE;
  }

  .nav-btn:focus-visible {
    outline: 2px solid #777777;
    outline-offset: 2px;
  }

  .icon-button,
  .menu-toggle {
    width: 2.75rem;
    flex-shrink: 0;
  }

  .menu-toggle {
    justify-self: end;
    font-size: 1.5rem;
  }

  .mobile-navigation {
    position: absolute;
    top: 100%;
    inset-inline: 0;
    max-height: calc(100dvh - var(--nav-height));
    overflow-y: auto;
  }

  .mobile-menu-content {
    display: grid;
    gap: 0.25rem;
    padding-block: 0.5rem 1rem;
  }

  .mobile-menu-content .nav-btn {
    width: 100%;
    justify-content: flex-start;
  }

  @media (max-width: 767.98px) {
    .header-content {
      grid-template-columns: minmax(0, 1fr) auto;
    }

    .site-header.menu-open {
      border-bottom-left-radius: 0 !important;
      border-bottom-right-radius: 0 !important;
    }
  }
</style>
