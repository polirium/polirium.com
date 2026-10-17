<script setup>
import { computed, onMounted, ref } from 'vue';
import vi from './locales/vi.json';
import en from './locales/en.json';

const LANG_STORAGE_KEY = 'polirium.lang';
const REPO = 'polirium/polirium';
const FALLBACK_VERSION = '1.0.1';

const links = {
  demo: 'https://demo.polirium.com',
  source: `https://github.com/${REPO}`,
  releases: `https://github.com/${REPO}/releases`,
  latest: `https://github.com/${REPO}/releases/latest`,
  license: `https://github.com/${REPO}/blob/main/LICENSE`,
};

const catalogs = { vi, en };
const lang = ref('vi');
const version = ref(FALLBACK_VERSION);
const menuOpen = ref(false);
const year = new Date().getFullYear();

const t = (key, params = {}) => {
  const text = catalogs[lang.value][key] ?? catalogs.vi[key] ?? key;
  return text.replace(/\{(\w+)\}/g, (match, name) => params[name] ?? match);
};

const downloadUrl = computed(
  () => `https://github.com/${REPO}/releases/download/v${version.value}/polirium-${version.value}.zip`
);

const modules = [
  { key: 'product', icon: 'box' },
  { key: 'sale', icon: 'cart' },
  { key: 'accounting', icon: 'receipt' },
  { key: 'vendor', icon: 'truck' },
  { key: 'customer', icon: 'users' },
  { key: 'task', icon: 'kanban' },
  { key: 'print', icon: 'printer' },
  { key: 'report', icon: 'chart' },
];

const reasons = [
  { key: 'branches', icon: 'building' },
  { key: 'roles', icon: 'shield' },
  { key: 'audit', icon: 'list' },
  { key: 'updates', icon: 'refresh' },
  { key: 'own', icon: 'server' },
  { key: 'open', icon: 'code' },
];

const icons = {
  box: 'M21 8 12 3 3 8v8l9 5 9-5V8ZM3 8l9 5 9-5M12 13v8',
  cart: 'M3 4h2l2.4 11.2a2 2 0 0 0 2 1.6h7.7a2 2 0 0 0 2-1.5L21 8H6.2M10 20.5h.01M17 20.5h.01',
  receipt: 'M6 3h12v18l-3-2-3 2-3-2-3 2V3ZM9 8h6M9 12h6M9 16h3',
  truck: 'M3 6h11v10H3zM14 10h4l3 3v3h-7M7.5 19.5a1.5 1.5 0 1 0 0-3 1.5 1.5 0 0 0 0 3ZM17.5 19.5a1.5 1.5 0 1 0 0-3 1.5 1.5 0 0 0 0 3Z',
  users: 'M9 11a4 4 0 1 0 0-8 4 4 0 0 0 0 8ZM2 21v-1a6 6 0 0 1 12 0v1M16 3.5a4 4 0 0 1 0 7M22 21v-1a6 6 0 0 0-4-5.6',
  kanban: 'M4 4h16v16H4zM9 4v16M15 4v16M6 8h1M11 8h2M17 8h1M11 12h2M6 12h1',
  printer: 'M7 9V3h10v6M7 17H4v-7h16v7h-3M7 14h10v7H7z',
  chart: 'M4 20V4M4 20h16M8 16v-4M12 16V8M16 16v-6',
  building: 'M4 21V5l8-3v19M12 9h8v12M8 8h.01M8 12h.01M8 16h.01M16 13h.01M16 17h.01M2 21h20',
  shield: 'M12 3 4 6v6c0 5 3.5 8 8 9 4.5-1 8-4 8-9V6l-8-3ZM9 12l2 2 4-4',
  list: 'M9 6h11M9 12h11M9 18h11M4 6h.01M4 12h.01M4 18h.01',
  refresh: 'M20 11a8 8 0 0 0-14.9-3M4 4v4h4M4 13a8 8 0 0 0 14.9 3M20 20v-4h-4',
  server: 'M4 4h16v6H4zM4 14h16v6H4zM8 7h.01M8 17h.01',
  code: 'M8 8l-4 4 4 4M16 8l4 4-4 4M14 4l-4 16',
  arrow: 'M5 12h14M13 6l6 6-6 6',
  download: 'M12 4v11M7 10l5 5 5-5M5 20h14',
  github: 'M9 19c-4.3 1.4-4.3-2.5-6-3m12 5v-3.5c0-1 .1-1.4-.5-2 2.8-.3 5.5-1.4 5.5-6a4.6 4.6 0 0 0-1.3-3.2 4.2 4.2 0 0 0-.1-3.2s-1.1-.3-3.5 1.3a12 12 0 0 0-6.2 0C6.5 2.8 5.4 3.1 5.4 3.1a4.2 4.2 0 0 0-.1 3.2A4.6 4.6 0 0 0 4 9.5c0 4.6 2.7 5.7 5.5 6-.6.6-.6 1.2-.5 2V21',
  menu: 'M4 7h16M4 12h16M4 17h16',
  close: 'M6 6l12 12M18 6 6 18',
  check: 'M5 12l5 5L20 7',
};

function initialLang() {
  try {
    const saved = localStorage.getItem(LANG_STORAGE_KEY);
    if (saved && catalogs[saved]) return saved;
  } catch {
    // Storage can be unavailable (private mode); fall back to the browser.
  }
  return (navigator.language || 'vi').toLowerCase().startsWith('vi') ? 'vi' : 'en';
}

function setLang(next) {
  lang.value = catalogs[next] ? next : 'vi';
  document.documentElement.lang = lang.value;
  document.title = t('page.title');
  document.querySelector('meta[name="description"]')?.setAttribute('content', t('meta.description'));
  try {
    localStorage.setItem(LANG_STORAGE_KEY, lang.value);
  } catch {
    // Not persisted; the choice still applies to this visit.
  }
}

async function loadLatestVersion() {
  try {
    const response = await fetch(`https://api.github.com/repos/${REPO}/releases/latest`, {
      headers: { Accept: 'application/vnd.github+json' },
    });
    if (!response.ok) return;
    const tag = (await response.json()).tag_name ?? '';
    if (/^v?\d+\.\d+\.\d+$/.test(tag)) version.value = tag.replace(/^v/, '');
  } catch {
    // Offline or rate-limited: keep the bundled version.
  }
}

function setupReveal() {
  const items = document.querySelectorAll('.reveal');
  if (!('IntersectionObserver' in window)) {
    items.forEach((el) => el.classList.add('show'));
    return;
  }
  const observer = new IntersectionObserver(
    (entries) => entries.forEach((entry) => {
      if (entry.isIntersecting) {
        entry.target.classList.add('show');
        observer.unobserve(entry.target);
      }
    }),
    { threshold: 0.12 }
  );
  items.forEach((el) => observer.observe(el));
}

onMounted(() => {
  setLang(initialLang());
  setupReveal();
  loadLatestVersion();
});
</script>

<template>
  <header class="header">
    <div class="container header-inner">
      <a class="brand" href="#top" aria-label="Polirium ERP">
        <img src="/assets/polirium-logo.png" alt="Polirium ERP" width="120" height="52" />
      </a>

      <nav :class="['nav', { open: menuOpen }]" :aria-label="t('nav.modules')" @click="menuOpen = false">
        <a href="#modules">{{ t('nav.modules') }}</a>
        <a href="#why">{{ t('nav.why') }}</a>
        <a href="#install">{{ t('nav.install') }}</a>
        <a :href="links.source" target="_blank" rel="noopener">{{ t('nav.source') }}</a>
      </nav>

      <div class="header-actions">
        <div class="lang" role="group" aria-label="Language">
          <button type="button" :class="{ active: lang === 'vi' }" :aria-pressed="lang === 'vi'" @click="setLang('vi')">{{ t('lang.vi') }}</button>
          <button type="button" :class="{ active: lang === 'en' }" :aria-pressed="lang === 'en'" @click="setLang('en')">{{ t('lang.en') }}</button>
        </div>
        <a class="btn btn-primary btn-sm hide-sm" :href="links.demo" target="_blank" rel="noopener">{{ t('nav.demo') }}</a>
        <button type="button" class="menu-toggle" :aria-expanded="menuOpen" aria-label="Menu" @click="menuOpen = !menuOpen">
          <svg viewBox="0 0 24 24" aria-hidden="true"><path :d="menuOpen ? icons.close : icons.menu" /></svg>
        </button>
      </div>
    </div>
  </header>

  <main id="top">
    <section class="hero">
      <div class="container hero-grid">
        <div class="hero-copy">
          <a class="badge" :href="links.latest" target="_blank" rel="noopener">
            <span class="dot" aria-hidden="true"></span>{{ t('hero.badge', { version }) }}
            <svg viewBox="0 0 24 24" aria-hidden="true"><path :d="icons.arrow" /></svg>
          </a>
          <h1>{{ t('hero.title') }} <span class="accent">{{ t('hero.title_accent') }}</span></h1>
          <p class="lead">{{ t('hero.lead') }}</p>
          <div class="actions">
            <a class="btn btn-primary" :href="links.demo" target="_blank" rel="noopener">
              {{ t('hero.demo') }}
              <svg viewBox="0 0 24 24" aria-hidden="true"><path :d="icons.arrow" /></svg>
            </a>
            <a class="btn btn-ghost" :href="downloadUrl">
              <svg viewBox="0 0 24 24" aria-hidden="true"><path :d="icons.download" /></svg>
              {{ t('hero.download', { version }) }}
            </a>
          </div>
          <p class="note">{{ t('hero.note') }}</p>
        </div>

        <div class="preview" aria-hidden="true">
          <div class="preview-bar"><i></i><i></i><i></i></div>
          <div class="preview-body">
            <div class="kpis">
              <div class="kpi"><span>{{ t('preview.revenue') }}</span><b class="w-70"></b></div>
              <div class="kpi"><span>{{ t('preview.orders') }}</span><b class="w-45"></b></div>
              <div class="kpi"><span>{{ t('preview.stock') }}</span><b class="w-55 ok"></b></div>
            </div>
            <div class="chart">
              <span>{{ t('preview.chart') }}</span>
              <div class="bars"><i style="--h:38%"></i><i style="--h:55%"></i><i style="--h:47%"></i><i style="--h:68%"></i><i style="--h:60%"></i><i style="--h:82%"></i><i style="--h:94%"></i></div>
            </div>
            <div class="rows"><i></i><i></i><i></i></div>
          </div>
        </div>
      </div>
    </section>

    <section id="modules" class="section">
      <div class="container">
        <div class="section-head reveal">
          <p class="eyebrow">{{ t('modules.eyebrow') }}</p>
          <h2>{{ t('modules.title') }}</h2>
          <p class="section-lead">{{ t('modules.lead') }}</p>
        </div>
        <div class="grid grid-4">
          <article v-for="m in modules" :key="m.key" class="card reveal">
            <span class="icon"><svg viewBox="0 0 24 24" aria-hidden="true"><path :d="icons[m.icon]" /></svg></span>
            <h3>{{ t(`module.${m.key}.title`) }}</h3>
            <p>{{ t(`module.${m.key}.desc`) }}</p>
          </article>
        </div>
      </div>
    </section>

    <section id="why" class="section section-alt">
      <div class="container">
        <div class="section-head reveal">
          <p class="eyebrow">{{ t('why.eyebrow') }}</p>
          <h2>{{ t('why.title') }}</h2>
        </div>
        <div class="grid grid-3">
          <article v-for="r in reasons" :key="r.key" class="feature reveal">
            <span class="icon icon-soft"><svg viewBox="0 0 24 24" aria-hidden="true"><path :d="icons[r.icon]" /></svg></span>
            <div>
              <h3>{{ t(`why.${r.key}.title`) }}</h3>
              <p>{{ t(`why.${r.key}.desc`) }}</p>
            </div>
          </article>
        </div>
      </div>
    </section>

    <section id="install" class="section">
      <div class="container">
        <div class="section-head reveal">
          <p class="eyebrow">{{ t('install.eyebrow') }}</p>
          <h2>{{ t('install.title') }}</h2>
        </div>
        <ol class="steps">
          <li v-for="n in 3" :key="n" class="step reveal">
            <span class="step-no">{{ n }}</span>
            <h3>{{ t(`install.step${n}.title`) }}</h3>
            <p>{{ t(`install.step${n}.desc`, { version }) }}</p>
          </li>
        </ol>
        <div class="requirements reveal">
          <svg viewBox="0 0 24 24" aria-hidden="true"><path :d="icons.check" /></svg>
          <p>{{ t('install.requirements') }}</p>
          <a :href="links.latest" target="_blank" rel="noopener">{{ t('install.notes') }} →</a>
        </div>
      </div>
    </section>

    <section class="section cta-wrap">
      <div class="container">
        <div class="cta reveal">
          <div>
            <h2>{{ t('cta.title') }}</h2>
            <p>{{ t('cta.desc') }}</p>
          </div>
          <div class="actions">
            <a class="btn btn-light" :href="links.demo" target="_blank" rel="noopener">{{ t('cta.demo') }}</a>
            <a class="btn btn-outline-light" :href="links.source" target="_blank" rel="noopener">
              <svg viewBox="0 0 24 24" aria-hidden="true"><path :d="icons.github" /></svg>
              {{ t('cta.source') }}
            </a>
          </div>
        </div>
      </div>
    </section>
  </main>

  <footer class="footer">
    <div class="container footer-inner">
      <div>
        <img src="/assets/polirium-logo.png" alt="Polirium ERP" width="96" height="42" />
        <p>{{ t('footer.tagline') }}</p>
      </div>
      <nav class="footer-links" aria-label="Footer">
        <a :href="links.releases" target="_blank" rel="noopener">{{ t('footer.releases') }}</a>
        <a :href="links.source" target="_blank" rel="noopener">{{ t('footer.source') }}</a>
        <a :href="links.demo" target="_blank" rel="noopener">{{ t('footer.demo') }}</a>
        <a :href="links.license" target="_blank" rel="noopener">{{ t('footer.license') }}</a>
      </nav>
      <p class="copy">© {{ year }} Polirium · v{{ version }}</p>
    </div>
  </footer>
</template>
