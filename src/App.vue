<script setup>
import { computed, onMounted, onUnmounted, ref } from 'vue'
import { siteContent } from './site-content'

const menuOpen = ref(false)
const tourDialog = ref(null)
const bannerVideo = ref(null)
const bannerVideoAutoplay = ref(false)
let motionPreference = null
const contactEmail = computed(() => siteContent.contactEmail.trim())

const programs = [
  {
    className: 'art-babies',
    image: 'https://images.unsplash.com/photo-1596464716127-f2a82984de30?auto=format&fit=crop&w=700&q=80',
    alt: 'Illustrative photo of a child exploring a colorful activity',
    category: 'Sensory play',
    name: 'Little discoveries',
    description: 'Textures, colors, and simple activities invite curiosity.',
  },
  {
    className: 'art-toddlers',
    image: 'https://images.unsplash.com/photo-1503454537195-1dcabb73ffb9?auto=format&fit=crop&w=700&q=80',
    alt: 'Illustrative photo of a child enjoying a creative activity',
    category: 'Creative play',
    name: 'Make and imagine',
    description: 'Art, stories, and open-ended play spark new ideas.',
  },
  {
    className: 'art-preschool',
    image: 'https://images.unsplash.com/photo-1560785496-3c9d27877182?auto=format&fit=crop&w=700&q=80',
    alt: 'Illustrative photo of a child drawing at a table',
    category: 'Everyday learning',
    name: 'Growing together',
    description: 'Everyday moments offer room to explore and practice new skills.',
  },
]

const approachItems = [
  {
    icon: '✦',
    title: 'Known by name',
    description: 'Familiar faces and warm connections help children feel welcome.',
  },
  {
    icon: '☀',
    title: 'Free to wonder',
    description: 'Art, stories, movement, and outdoor play invite children to follow their curiosity.',
  },
  {
    icon: '♡',
    title: 'A gentle rhythm',
    description: 'Welcoming routines make space for play, rest, and the little transitions in between.',
  },
]

function openVisitInfo() {
  tourDialog.value?.showModal()
}

function closeVisitInfo() {
  tourDialog.value?.close()
}

function closeVisitInfoOnBackdrop(event) {
  if (event.target === tourDialog.value) closeVisitInfo()
}

function updateBannerVideoPreference() {
  const shouldPlay = !motionPreference.matches && navigator.connection?.saveData !== true
  bannerVideoAutoplay.value = shouldPlay
  if (!shouldPlay) bannerVideo.value?.pause()
}

onMounted(() => {
  document.documentElement.classList.add('js')
  motionPreference = window.matchMedia('(prefers-reduced-motion: reduce)')
  updateBannerVideoPreference()
  motionPreference.addEventListener('change', updateBannerVideoPreference)

  const revealItems = document.querySelectorAll(
    '.about-image-wrap, .program-card, .day-photo, .approach-card, .family-detail, .educator-card, .gallery-item, .testimonial-card',
  )

  if ('IntersectionObserver' in window) {
    const revealObserver = new IntersectionObserver((entries, observer) => {
      entries.forEach((entry) => {
        if (entry.isIntersecting) {
          entry.target.classList.add('is-visible')
          observer.unobserve(entry.target)
        }
      })
    }, { threshold: 0.15 })

    revealItems.forEach((item, index) => {
      item.classList.add('reveal')
      item.style.transitionDelay = `${(index % 3) * 90}ms`
      revealObserver.observe(item)
    })
  } else {
    revealItems.forEach((item) => item.classList.add('is-visible'))
  }
})

onUnmounted(() => {
  motionPreference?.removeEventListener('change', updateBannerVideoPreference)
})
</script>

<template>
  <header class="site-header" id="top">
    <nav class="nav container" aria-label="Primary navigation">
      <a class="brand" href="#top" aria-label="Little Sprouts home">
        <span class="brand-mark" aria-hidden="true">
          <svg viewBox="0 0 48 48"><path d="M24 39V24M24 26c-7 0-12-5-12-12 7 0 12 5 12 12Zm0-5c0-6 5-11 12-11 0 7-5 11-12 11Z" /></svg>
        </span>
        <span>Little <strong>Sprouts</strong></span>
      </a>
      <button
        class="menu-button"
        type="button"
        :aria-expanded="menuOpen"
        aria-controls="nav-links"
        @click="menuOpen = !menuOpen"
      >
        <span></span><span></span><span></span>
        <span class="sr-only">Toggle menu</span>
      </button>
      <div id="nav-links" class="nav-links" :class="{ open: menuOpen }">
        <a href="#about" @click="menuOpen = false">About</a>
        <a href="#programs" @click="menuOpen = false">Programs</a>
        <a href="#day" @click="menuOpen = false">A Day with Us</a>
        <a href="#approach" @click="menuOpen = false">Our approach</a>
        <a href="#family-guide" @click="menuOpen = false">Family guide</a>
      </div>
      <a v-if="contactEmail" class="button button-small nav-cta" :href="`mailto:${contactEmail}`">Ask about a visit</a>
      <button v-else class="button button-small nav-cta" type="button" @click="openVisitInfo">Plan a visit</button>
    </nav>
  </header>

  <main>
    <section class="hero">
      <div class="container hero-grid">
        <div class="hero-copy">
          <p class="eyebrow"><span></span> A thoughtful home for little learners</p>
          <h1>Small days.<br /><em>Big discoveries.</em></h1>
          <p class="hero-lead">A play-based approach to little learners, with room for curiosity, connection, and discovery.</p>
          <div class="hero-actions">
            <a v-if="contactEmail" class="button" :href="`mailto:${contactEmail}`">Ask about a visit <span aria-hidden="true">→</span></a>
            <button v-else class="button" type="button" @click="openVisitInfo">Plan a visit <span aria-hidden="true">→</span></button>
            <a class="text-link" href="#programs">Explore programs <span aria-hidden="true">↓</span></a>
          </div>
          <div class="trust-row" aria-label="Care highlights">
            <div><strong>Play based</strong><span>Learning through wonder</span></div>
            <div><strong>Curiosity</strong><span>Room to explore</span></div>
            <div><strong>Connection</strong><span>Care that feels warm</span></div>
          </div>
        </div>
        <div class="hero-visual">
          <div class="blob"></div>
          <figure class="hero-photo hero-photo-main">
            <video
              ref="bannerVideo"
              :autoplay="bannerVideoAutoplay"
              muted
              loop
              playsinline
              preload="none"
              poster="https://images.unsplash.com/photo-1503454537195-1dcabb73ffb9?auto=format&fit=crop&w=900&q=85"
              aria-hidden="true"
            >
              <source src="/media/daycare-play.webm" type="video/webm" />
            </video>
            <figcaption>Little hands, big ideas <span>✦</span></figcaption>
          </figure>
          <figure class="hero-photo hero-photo-top">
            <img src="https://images.unsplash.com/photo-1596464716127-f2a82984de30?auto=format&fit=crop&w=500&q=80" alt="Illustrative photo of a child exploring a creative activity" />
          </figure>
          <figure class="hero-photo hero-photo-bottom">
            <img src="https://images.unsplash.com/photo-1560785496-3c9d27877182?auto=format&fit=crop&w=500&q=80" alt="Illustrative photo of a child drawing at a table" />
          </figure>
        </div>
      </div>
    </section>

    <section id="about" class="about section">
      <div class="container about-grid">
        <div class="about-image-wrap">
          <img src="https://images.unsplash.com/photo-1596464716127-f2a82984de30?auto=format&fit=crop&w=850&q=85" alt="Illustrative photo of a child enjoying a creative activity" loading="lazy" />
          <div class="experience-badge"><strong>Play</strong><span>learn<br />together</span></div>
        </div>
        <div class="about-copy">
          <p class="section-kicker">Our little home</p>
          <h2>Child-led care, rooted in <em>connection.</em></h2>
          <p>We believe the best learning happens through wonder, relationships, and plenty of time to play. Our approach makes space for children to explore at their own pace.</p>
          <div class="feature-list">
            <div class="feature">
              <span class="feature-icon">✦</span>
              <div><strong>Care rooted in connection</strong><p>Warm interactions create a foundation for belonging.</p></div>
            </div>
            <div class="feature">
              <span class="feature-icon">☀</span>
              <div><strong>Learning through play</strong><p>Creative experiences make room for confidence and curiosity.</p></div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <section id="programs" class="programs section">
      <div class="container">
        <div class="section-heading centered">
          <p class="section-kicker">Learning through play</p>
          <h2>Ideas for curious <em>little minds.</em></h2>
        </div>
        <div class="program-grid">
          <article v-for="program in programs" :key="program.name" class="program-card">
            <div class="program-art" :class="program.className">
              <img :src="program.image" :alt="program.alt" loading="lazy" />
            </div>
            <div class="program-body">
              <p>{{ program.category }}</p>
              <h3>{{ program.name }}</h3>
              <span>{{ program.description }}</span>
              <a class="program-link" href="#family-guide">Explore family details <b aria-hidden="true">→</b></a>
            </div>
          </article>
        </div>
      </div>
    </section>

    <section id="day" class="day section">
      <div class="container day-grid">
        <div class="day-copy">
          <p class="section-kicker">A day, in broad strokes</p>
          <h2>Make room for <em>little moments.</em></h2>
          <p>Every family has questions about the day. Here are a few topics to explore together when discussing a care arrangement.</p>
          <div class="timeline">
            <div><span class="timeline-marker" aria-hidden="true">01</span><span><strong>Arrivals &amp; transitions</strong><small>How does the day begin and how are goodbyes supported?</small></span></div>
            <div><span class="timeline-marker" aria-hidden="true">02</span><span><strong>Play &amp; exploration</strong><small>What kinds of play and learning experiences are offered?</small></span></div>
            <div><span class="timeline-marker" aria-hidden="true">03</span><span><strong>Meals &amp; rest</strong><small>How are meals, naps, and individual routines handled?</small></span></div>
            <div><span class="timeline-marker" aria-hidden="true">04</span><span><strong>Family updates</strong><small>How will you hear about your child's day?</small></span></div>
          </div>
        </div>
        <div class="day-photo">
          <img src="https://images.unsplash.com/photo-1560785496-3c9d27877182?auto=format&fit=crop&w=900&q=85" alt="Illustrative photo of a child taking part in a hands-on activity" loading="lazy" />
          <div class="day-note">A helpful conversation<br /><strong>starts with your questions.</strong></div>
        </div>
      </div>
    </section>

    <section id="approach" class="approach section">
      <div class="container">
        <div class="section-heading centered">
          <p class="section-kicker">The Little Sprouts approach</p>
          <h2>Care for the <em>little things.</em></h2>
        </div>
        <div class="approach-grid">
          <article v-for="item in approachItems" :key="item.title" class="approach-card">
            <span class="approach-icon" aria-hidden="true">{{ item.icon }}</span>
            <h3>{{ item.title }}</h3>
            <p>{{ item.description }}</p>
          </article>
        </div>
      </div>
    </section>

    <section id="family-guide" class="family-guide section">
      <div class="container">
        <div class="section-heading">
          <p class="section-kicker">Family guide</p>
          <h2>Details for finding the <em>right fit.</em></h2>
          <p>Age eligibility, availability, and schedule options are shared here only when confirmed by the daycare.</p>
        </div>
        <div class="family-details">
          <article class="family-detail">
            <span class="approach-icon" aria-hidden="true">↗</span>
            <h3>Age eligibility</h3>
            <p v-if="siteContent.ageEligibility">{{ siteContent.ageEligibility }}</p>
            <p v-else>Not provided yet. Please confirm age eligibility directly before making plans.</p>
          </article>
          <article class="family-detail">
            <span class="approach-icon" aria-hidden="true">◷</span>
            <h3>Schedules &amp; availability</h3>
            <p v-if="siteContent.scheduleOptions.length">{{ siteContent.scheduleOptions.join(' · ') }}</p>
            <p v-else>Schedule options have not been provided yet. Ask about available arrangements and hours.</p>
            <p v-if="siteContent.availability">{{ siteContent.availability }}</p>
          </article>
          <article class="family-detail">
            <span class="approach-icon" aria-hidden="true">♡</span>
            <h3>Before you visit</h3>
            <p>Bring your questions about routines, communication, and the details that matter to your family.</p>
            <a v-if="contactEmail" class="text-link" :href="`mailto:${contactEmail}`">Email about a visit <span aria-hidden="true">→</span></a>
            <button v-else class="text-link family-contact-button" type="button" @click="openVisitInfo">Visit information <span aria-hidden="true">→</span></button>
          </article>
        </div>
      </div>
    </section>

    <section v-if="siteContent.educator?.name && siteContent.educator?.biography" class="educator section">
      <div class="container educator-card">
        <img
          v-if="siteContent.educator.image && siteContent.educator.imageAlt"
          :src="siteContent.educator.image"
          :alt="siteContent.educator.imageAlt"
          loading="lazy"
        />
        <div>
          <p class="section-kicker">Meet the educator</p>
          <h2>{{ siteContent.educator.name }}</h2>
          <p>{{ siteContent.educator.biography }}</p>
        </div>
      </div>
    </section>

    <section v-if="siteContent.gallery.length" class="gallery section">
      <div class="container">
        <div class="section-heading centered">
          <p class="section-kicker">Little moments</p>
          <h2>A glimpse of <em>our days.</em></h2>
        </div>
        <div class="gallery-grid">
          <figure v-for="photo in siteContent.gallery" :key="photo.src" class="gallery-item">
            <img :src="photo.src" :alt="photo.alt" loading="lazy" />
            <figcaption v-if="photo.caption">{{ photo.caption }}</figcaption>
          </figure>
        </div>
      </div>
    </section>

    <section v-if="siteContent.testimonials.length" class="testimonials section">
      <div class="container">
        <div class="section-heading centered">
          <p class="section-kicker">Words from families</p>
          <h2>Shared with <em>permission.</em></h2>
        </div>
        <div class="testimonial-grid">
          <figure v-for="review in siteContent.testimonials" :key="review.quote" class="testimonial-card">
            <blockquote>{{ review.quote }}</blockquote>
            <figcaption>{{ review.attribution }}</figcaption>
          </figure>
        </div>
      </div>
    </section>

    <section class="cta-section">
      <div class="container cta-card">
        <div>
          <p class="section-kicker">Start with a conversation</p>
          <h2>Find the details that matter to <em>your family.</em></h2>
        </div>
        <a v-if="contactEmail" class="button button-light" :href="`mailto:${contactEmail}`">Email about a visit <span aria-hidden="true">→</span></a>
        <button v-else class="button button-light" type="button" @click="openVisitInfo">Visit information <span aria-hidden="true">→</span></button>
      </div>
    </section>
  </main>

  <footer class="footer">
    <div class="container footer-grid">
      <div>
        <a class="brand brand-footer" href="#top">
          <span class="brand-mark" aria-hidden="true"><svg viewBox="0 0 48 48"><path d="M24 39V24M24 26c-7 0-12-5-12-12 7 0 12 5 12 12Zm0-5c0-6 5-11 12-11 0 7-5 11-12 11Z" /></svg></span>
          <span>Little <strong>Sprouts</strong></span>
        </a>
        <p>Thoughtful care for bright beginnings.</p>
        <p class="media-credit">Banner video: <a href="https://commons.wikimedia.org/wiki/File:Knabo_ludas_en_la_Transtjumenka_parko_01.webm">RG72</a> · <a href="https://creativecommons.org/licenses/by-sa/4.0/">CC BY-SA 4.0</a></p>
      </div>
      <div class="footer-explore"><strong>Explore</strong><p><a href="#about">Our approach</a><br /><a href="#programs">Learning through play</a><br /><a href="#day">Questions about the day</a><br /><a href="#family-guide">Family guide</a></p></div>
      <div class="footer-visit"><strong>Visit information</strong><p v-if="contactEmail"><a :href="`mailto:${contactEmail}`">{{ contactEmail }}</a></p><p v-else>Contact information has not been provided yet.</p><a v-for="social in siteContent.socialLinks" :key="social.url" class="social-link" :href="social.url" target="_blank" rel="noopener noreferrer">{{ social.label }}</a></div>
    </div>
    <div class="container footer-bottom"><span>© 2026 Little Sprouts</span><span>Made with care ♥</span></div>
  </footer>

  <dialog
    id="visit-dialog"
    ref="tourDialog"
    class="tour-dialog"
    aria-labelledby="visit-dialog-title"
    aria-describedby="visit-dialog-description"
    @click="closeVisitInfoOnBackdrop"
  >
    <button class="dialog-close" type="button" aria-label="Close" @click="closeVisitInfo">×</button>
    <div class="dialog-content">
      <p class="section-kicker">Visit information</p>
      <h2 id="visit-dialog-title">Start with a conversation</h2>
      <p id="visit-dialog-description">This website does not collect or send family information. Contact details are not published yet.</p>
      <a v-if="contactEmail" class="button dialog-contact" :href="`mailto:${contactEmail}`">Email about a visit <span aria-hidden="true">→</span></a>
    </div>
  </dialog>
</template>
