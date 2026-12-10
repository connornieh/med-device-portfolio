<script setup>
  import resumePdf from '../assets/resume.pdf'
  import { handleEmailClick } from '../util/util.js'
</script>

<template>
  <footer class="site-footer page-shell">
    <aside class="footer-actions">
      <a href="https://www.linkedin.com/in/connor-nieh" target="_blank" rel="noopener noreferrer" aria-label="LinkedIn profile" class="nav-btn icon-button dark">
        <i class="bi bi-linkedin fs-6" aria-hidden="true"></i>
      </a>
      <button type="button" @click="handleEmailClick();" aria-label="Email profile" class="nav-btn icon-button dark">
        <i class="bi bi-envelope fs-5" aria-hidden="true"></i>
      </button>
      <button type="button" data-bs-toggle="modal" data-bs-target="#resumeModal" class="nav-btn dark d-none d-md-flex">Resume</button>
      <a :href="resumePdf" download="Connor Nieh Resume.pdf" class="nav-btn dark d-flex d-md-none">Resume</a>
    </aside>
    <p class="copyright light">© {{ new Date().getFullYear() }} - Connor Nieh</p>
  </footer>
</template>

<style scoped>
  .site-footer {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    justify-content: space-between;
    gap: 1rem;
    padding-block: 1.5rem;
  }

  .footer-actions {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    justify-content: center;
    gap: 0.25rem;
  }

  .copyright {
    margin: 0;
    font-size: 0.8rem;
    text-align: center;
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

  .icon-button {
    width: 2.75rem;
    flex-shrink: 0;
  }

  @media (max-width: 575.98px) {
    .site-footer {
      flex-direction: column;
    }
  }
</style>
