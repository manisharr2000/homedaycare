<script setup>
import { onMounted, onUnmounted, ref } from 'vue'

const menuOpen = ref(false)
const tourDialog = ref(null)
const bannerVideo = ref(null)
const bannerVideoAutoplay = ref(false)
const formStatus = ref('')
let motionPreference = null

const programs = [
  {
    className: 'art-babies',
    image: 'https://images.unsplash.com/photo-1596464716127-f2a82984de30?auto=format&fit=crop&w=700&q=80',
    alt: 'Young child exploring a colorful activity',
    ages: '6 weeks – 18 months',
    name: 'Tiny Explorers',
    description: 'Gentle care, sensory discovery, and loving routines.',
  },
  {
    className: 'art-toddlers',
    image: 'https://images.unsplash.com/photo-1503454537195-1dcabb73ffb9?auto=format&fit=crop&w=700&q=80',
    alt: 'Child enjoying a creative painting activity',
    ages: '18 months – 3 years',
    name: 'Busy Blossoms',
    description: 'Movement, language, creativity, and new independence.',
  },
  {
    className: 'art-preschool',
    image: 'https://images.unsplash.com/photo-1560785496-3c9d27877182?auto=format&fit=crop&w=700&q=80',
    alt: 'A child completing a drawing activity',
    ages: '3 – 5 years',
    name: 'Curious Minds',
    description: 'Early academics through joyful, hands-on play.',
  },
]

const approachItems = [
  {
    icon: '✦',
    title: 'Known by name',
    description: 'Small-group care leaves room for familiar faces, meaningful connection, and individual attention.',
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

function openTour() {
  tourDialog.value?.showModal()
}

function closeTour() {
  tourDialog.value?.close()
}

function closeTourOnBackdrop(event) {
  if (event.target === tourDialog.value) closeTour()
}

function submitTour(event) {
  event.preventDefault()
  formStatus.value = 'No request was sent. Connect a booking service before publishing this form.'
  event.currentTarget.reset()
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
    '.about-image-wrap, .program-card, .day-photo, .approach-card',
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
      </div>
      <button class="button button-small nav-cta" type="button" @click="openTour">Book a Tour</button>
    </nav>
  </header>

  <main>
    <section class="hero">
      <div class="container hero-grid">
        <div class="hero-copy">
          <p class="eyebrow"><span></span> A thoughtful home for little learners</p>
          <h1>Small days.<br /><em>Big discoveries.</em></h1>
          <p class="hero-lead">Play-based care in a warm home setting, with room for every child to feel known, curious, and free to grow.</p>
          <div class="hero-actions">
            <button class="button" type="button" @click="openTour">Schedule a Visit <span aria-hidden="true">→</span></button>
            <a class="text-link" href="#programs">Explore programs <span aria-hidden="true">↓</span></a>
          </div>
          <div class="trust-row" aria-label="Care highlights">
            <div><strong>Small group</strong><span>Care that feels personal</span></div>
            <div><strong>Play based</strong><span>Learning through wonder</span></div>
            <div><strong>Home care</strong><span>A warm everyday rhythm</span></div>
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
            <img src="https://images.unsplash.com/photo-1596464716127-f2a82984de30?auto=format&fit=crop&w=500&q=80" alt="A child exploring a creative activity" />
          </figure>
          <figure class="hero-photo hero-photo-bottom">
            <img src="https://images.unsplash.com/photo-1560785496-3c9d27877182?auto=format&fit=crop&w=500&q=80" alt="A child drawing at a table" />
          </figure>
        </div>
      </div>
    </section>

    <section id="about" class="about section">
      <div class="container about-grid">
        <div class="about-image-wrap">
          <img src="https://images.unsplash.com/photo-1596464716127-f2a82984de30?auto=format&fit=crop&w=850&q=85" alt="Child enjoying a creative learning activity" loading="lazy" />
          <div class="experience-badge"><strong>Play</strong><span>learn<br />together</span></div>
        </div>
        <div class="about-copy">
          <p class="section-kicker">Our little home</p>
          <h2>Child-led care, rooted in <em>connection.</em></h2>
          <p>We believe the best learning happens through wonder, relationships, and plenty of time to play. Our small setting gives every child the attention and freedom they need to thrive.</p>
          <div class="feature-list">
            <div class="feature">
              <span class="feature-icon">✦</span>
              <div><strong>A small, caring setting</strong><p>A cozy home atmosphere with space for real connection.</p></div>
            </div>
            <div class="feature">
              <span class="feature-icon">☀</span>
              <div><strong>Play with purpose</strong><p>Creative activities that build confidence and curiosity.</p></div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <section id="programs" class="programs section">
      <div class="container">
        <div class="section-heading centered">
          <p class="section-kicker">Our programs</p>
          <h2>A place for every <em>little stage.</em></h2>
        </div>
        <div class="program-grid">
          <article v-for="program in programs" :key="program.name" class="program-card">
            <div class="program-art" :class="program.className">
              <img :src="program.image" :alt="program.alt" loading="lazy" />
            </div>
            <div class="program-body">
              <p>{{ program.ages }}</p>
              <h3>{{ program.name }}</h3>
              <span>{{ program.description }}</span>
              <button type="button" @click="openTour">Learn more <b>→</b></button>
            </div>
          </article>
        </div>
      </div>
    </section>

    <section id="day" class="day section">
      <div class="container day-grid">
        <div class="day-copy">
          <p class="section-kicker">A typical day</p>
          <h2>Rhythm, wonder, and room to <em>be little.</em></h2>
          <div class="timeline">
            <div><time>7:30</time><span><strong>Warm welcomes</strong><small>Breakfast and free play</small></span></div>
            <div><time>9:00</time><span><strong>Explore &amp; create</strong><small>Circle time and themed activities</small></span></div>
            <div><time>11:30</time><span><strong>Outdoor adventures</strong><small>Fresh air and movement</small></span></div>
            <div><time>12:30</time><span><strong>Lunch &amp; rest</strong><small>Nourishing meals and quiet time</small></span></div>
          </div>
        </div>
        <div class="day-photo">
          <img src="https://images.unsplash.com/photo-1560785496-3c9d27877182?auto=format&fit=crop&w=900&q=85" alt="A child taking part in a hands-on learning activity" loading="lazy" />
          <div class="day-note">Every day is a little<br /><strong>different and delightful.</strong></div>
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

    <section class="cta-section">
      <div class="container cta-card">
        <div>
          <p class="section-kicker">Come say hello</p>
          <h2>See if we’re the right <em>fit for your family.</em></h2>
        </div>
        <button class="button button-light" type="button" @click="openTour">Schedule a Tour <span>→</span></button>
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
      <div class="footer-explore"><strong>Explore</strong><p><a href="#about">Our approach</a><br /><a href="#programs">Programs</a><br /><a href="#day">A day with us</a></p></div>
      <div class="footer-visit"><strong>Come say hello</strong><p>Curious if Little Sprouts feels right for your family?</p><button class="button footer-tour" type="button" @click="openTour">Schedule a visit <span aria-hidden="true">→</span></button></div>
    </div>
    <div class="container footer-bottom"><span>© 2026 Little Sprouts</span><span>Made with care ♥</span></div>
  </footer>

  <dialog
    id="tour-dialog"
    ref="tourDialog"
    class="tour-dialog"
    aria-labelledby="tour-dialog-title"
    aria-describedby="tour-dialog-description"
    @click="closeTourOnBackdrop"
  >
    <button class="dialog-close" type="button" aria-label="Close" @click="closeTour">×</button>
    <div class="dialog-content">
      <p class="section-kicker">Let’s meet!</p>
      <h2 id="tour-dialog-title">Book a daycare tour</h2>
      <p id="tour-dialog-description">Tell us a little about your family. This preview form does not send or store your details yet.</p>
      <form @submit="submitTour">
        <label>Parent name<input name="name" type="text" required placeholder="Your name" /></label>
        <label>Email<input name="email" type="email" required placeholder="you@example.com" /></label>
        <label>Child’s age
          <select name="age" required>
            <option value="">Choose an age group</option>
            <option>Under 18 months</option>
            <option>18 months – 3 years</option>
            <option>3 – 5 years</option>
          </select>
        </label>
        <button class="button" type="submit">Request a Tour <span>→</span></button>
        <p class="form-status" role="status">{{ formStatus }}</p>
      </form>
    </div>
  </dialog>
</template>
