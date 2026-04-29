<script setup>
import { onMounted, ref } from 'vue';

const LANG_STORAGE_KEY = 'polirium.lang';
const supportedLangs = ['vi', 'en'];

const year = new Date().getFullYear();
const currentLang = ref('vi');
const messages = ref({});

const getText = (key) => messages.value[key] || key;

function getInitialLang() {
  const saved = localStorage.getItem(LANG_STORAGE_KEY);
  if (saved && supportedLangs.includes(saved)) {
    return saved;
  }

  const browserLang = (navigator.language || 'vi').slice(0, 2).toLowerCase();
  return supportedLangs.includes(browserLang) ? browserLang : 'vi';
}

async function loadMessages(lang) {
  const response = await fetch(`/locales/${lang}.json`);
  if (!response.ok) {
    throw new Error(`Cannot load locale file: ${lang}`);
  }
  return response.json();
}

async function setLanguage(lang) {
  const targetLang = supportedLangs.includes(lang) ? lang : 'vi';
  const loadedMessages = await loadMessages(targetLang);

  messages.value = loadedMessages;
  currentLang.value = targetLang;

  document.documentElement.lang = targetLang;
  document.title = loadedMessages['page.title'] || document.title;

  const descriptionEl = document.querySelector('meta[name="description"]');
  if (descriptionEl && loadedMessages['meta.description']) {
    descriptionEl.setAttribute('content', loadedMessages['meta.description']);
  }

  localStorage.setItem(LANG_STORAGE_KEY, targetLang);
}

function setupReveal() {
  const revealElements = document.querySelectorAll('.reveal');

  const observer = new IntersectionObserver(
    (entries) => {
      entries.forEach((entry) => {
        if (entry.isIntersecting) {
          entry.target.classList.add('show');
          observer.unobserve(entry.target);
        }
      });
    },
    { threshold: 0.15 }
  );

  revealElements.forEach((el) => observer.observe(el));
}

onMounted(async () => {
  await setLanguage(getInitialLang());
  setupReveal();
});
</script>

<template>
  <div class="bg-grid" aria-hidden="true"></div>
  <header class="site-header">
    <a class="brand" href="#home" aria-label="Polirium home">
      <img src="/assets/polirium-logo.png" alt="Polirium ERP Core" />
    </a>
    <nav class="site-nav" aria-label="Điều hướng chính">
      <a href="#features">{{ getText('nav.features') }}</a>
      <a href="#architecture">{{ getText('nav.architecture') }}</a>
      <a href="#stack">{{ getText('nav.stack') }}</a>
      <a href="#contact">{{ getText('nav.contact') }}</a>
    </nav>
    <div class="header-actions">
      <div class="lang-switch" role="group" aria-label="Ngôn ngữ">
        <button
          class="lang-btn"
          type="button"
          :class="{ active: currentLang === 'vi' }"
          @click="setLanguage('vi')"
        >
          {{ getText('lang.vi') }}
        </button>
        <button
          class="lang-btn"
          type="button"
          :class="{ active: currentLang === 'en' }"
          @click="setLanguage('en')"
        >
          {{ getText('lang.en') }}
        </button>
      </div>
      <a class="btn btn-small" href="https://demo.polirium.com/" target="_blank" rel="noreferrer">
        {{ getText('nav.demo') }}
      </a>
    </div>
  </header>

  <main id="home">
    <section class="hero section reveal">
      <p class="eyebrow">{{ getText('hero.eyebrow') }}</p>
      <h1>{{ getText('hero.title') }}</h1>
      <p class="lead">
        {{ getText('hero.lead') }}
      </p>
      <div class="hero-actions">
        <a class="btn" href="https://demo.polirium.com/login" target="_blank" rel="noreferrer">
          {{ getText('hero.login') }}
        </a>
        <a class="btn btn-ghost" href="https://github.com/polirium/polirium" target="_blank" rel="noreferrer">
          {{ getText('hero.source') }}
        </a>
      </div>
      <div class="stats">
        <article>
          <h2>01</h2>
          <p>{{ getText('stats.one') }}</p>
        </article>
        <article>
          <h2>02</h2>
          <p>{{ getText('stats.two') }}</p>
        </article>
        <article>
          <h2>03</h2>
          <p>{{ getText('stats.three') }}</p>
        </article>
      </div>
    </section>

    <section id="features" class="section reveal">
      <div class="section-head">
        <p class="eyebrow">{{ getText('features.eyebrow') }}</p>
        <h2>{{ getText('features.title') }}</h2>
      </div>
      <div class="feature-grid">
        <article class="card">
          <h3>{{ getText('feature.sales.title') }}</h3>
          <p>{{ getText('feature.sales.desc') }}</p>
        </article>
        <article class="card">
          <h3>{{ getText('feature.inventory.title') }}</h3>
          <p>{{ getText('feature.inventory.desc') }}</p>
        </article>
        <article class="card">
          <h3>{{ getText('feature.cashbook.title') }}</h3>
          <p>{{ getText('feature.cashbook.desc') }}</p>
        </article>
        <article class="card">
          <h3>{{ getText('feature.hr.title') }}</h3>
          <p>{{ getText('feature.hr.desc') }}</p>
        </article>
        <article class="card">
          <h3>{{ getText('feature.analytics.title') }}</h3>
          <p>{{ getText('feature.analytics.desc') }}</p>
        </article>
        <article class="card">
          <h3>{{ getText('feature.branches.title') }}</h3>
          <p>{{ getText('feature.branches.desc') }}</p>
        </article>
      </div>
    </section>

    <section id="architecture" class="section reveal split">
      <div>
        <p class="eyebrow">{{ getText('architecture.eyebrow') }}</p>
        <h2>{{ getText('architecture.title') }}</h2>
        <p>
          {{ getText('architecture.desc') }}
        </p>
        <ul class="checks">
          <li>{{ getText('architecture.check1') }}</li>
          <li>{{ getText('architecture.check2') }}</li>
          <li>{{ getText('architecture.check3') }}</li>
          <li>{{ getText('architecture.check4') }}</li>
        </ul>
      </div>
      <aside class="panel">
        <h3>{{ getText('panel.usecase.title') }}</h3>
        <p>{{ getText('panel.usecase.desc') }}</p>
        <h3>{{ getText('panel.goal.title') }}</h3>
        <p>{{ getText('panel.goal.desc') }}</p>
      </aside>
    </section>

    <section id="stack" class="section reveal">
      <div class="section-head">
        <p class="eyebrow">{{ getText('stack.eyebrow') }}</p>
        <h2>{{ getText('stack.title') }}</h2>
      </div>
      <div class="stack-list">
        <span>Laravel 10+</span>
        <span>Livewire</span>
        <span>Alpine.js</span>
        <span>Tabler UI</span>
        <span>MySQL/PostgreSQL</span>
        <span>Redis (optional)</span>
      </div>
    </section>

    <section id="contact" class="section reveal cta">
      <p class="eyebrow">{{ getText('cta.eyebrow') }}</p>
      <h2>{{ getText('cta.title') }}</h2>
      <p>
        {{ getText('cta.desc') }}
      </p>
      <div class="hero-actions">
        <a class="btn" href="https://demo.polirium.com/admin" target="_blank" rel="noreferrer">
          {{ getText('cta.admin') }}
        </a>
        <a class="btn btn-ghost" href="https://github.com/polirium/polirium" target="_blank" rel="noreferrer">
          {{ getText('cta.repo') }}
        </a>
      </div>
    </section>
  </main>

  <footer class="site-footer">
    <p>© {{ year }} {{ getText('footer.text') }}</p>
  </footer>
</template>
