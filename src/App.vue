<script setup>
import { computed, onMounted, onUnmounted, ref } from 'vue'
import { siteContent } from './site-content'

const pages = {
  home: 'Home',
  about: 'About',
  activities: 'Activities',
  contact: 'Contact',
}
const activePage = ref('home')

function showPage() {
  const hash = location.hash.slice(1)
  const redirects = { programs: 'activities', day: 'activities', approach: 'about', 'family-guide': 'contact' }
  const key = redirects[hash] || hash
  activePage.value = Object.hasOwn(pages, key) ? key : 'home'
  menuOpen.value = false
  window.scrollTo({ top: 0, behavior: 'instant' })
  updateBannerVideoPreference()
  if (bannerVideoAutoplay.value) bannerVideo.value?.play()?.catch(() => {})
}

const menuOpen = ref(false)
const bannerVideo = ref(null)
const bannerVideoAutoplay = ref(false)
let motionPreference = null
const contactEmail = computed(() => siteContent.contactEmail.trim())

const programs = [
  {
    className: 'art-babies',
    image: 'https://images.unsplash.com/photo-1596464716127-f2a82984de30?auto=format&fit=crop&w=700&q=80',
    alt: 'Illustrative photo of a child exploring a colorful activity',
    category: 'Early learning',
    name: 'Big questions',
    description: 'What makes the moon shine? How do animals move? We explore space, nature, and the human body through questions children ask.',
  },
  {
    className: 'art-toddlers',
    image: 'https://images.unsplash.com/photo-1503454537195-1dcabb73ffb9?auto=format&fit=crop&w=700&q=80',
    alt: 'Illustrative photo of a child enjoying a creative activity',
    category: 'Creative play',
    name: 'Make and imagine',
    description: 'Children experiment with colors and textures in arts and crafts, then bring their ideas to life through pretend play.',
  },
  {
    className: 'art-preschool',
    image: 'https://images.unsplash.com/photo-1560785496-3c9d27877182?auto=format&fit=crop&w=700&q=80',
    alt: 'Illustrative photo of a child drawing at a table',
    category: 'Social skills',
    name: 'Helping hands',
    description: 'Simple baking projects give children a chance to count scoops, take turns stirring, and make something together.',
  },
]

const approachItems = [
  {
    icon: '✦',
    title: 'Individual attention',
    description: 'Our small group lets us follow each child’s interests and offer help when needed.',
  },
  {
    icon: '☀',
    title: 'Growing together',
    description: 'Sharing supplies and taking turns help children build friendships.',
  },
  {
    icon: '♡',
    title: 'Family partnerships',
    description: 'We listen to families and celebrate each milestone together.',
  },
  {
    icon: '❀',
    title: 'Homemade meals and healthy habits',
    description: 'We pair fresh, homemade meals and snacks with new flavors to explore.',
  },
]

function updateBannerVideoPreference() {
  const shouldPlay = activePage.value === 'home' && !motionPreference.matches && navigator.connection?.saveData !== true
  bannerVideoAutoplay.value = shouldPlay
  if (!shouldPlay) bannerVideo.value?.pause()
}

onMounted(() => {
  document.documentElement.classList.add('js')
  motionPreference = window.matchMedia('(prefers-reduced-motion: reduce)')
  showPage()
  window.addEventListener('hashchange', showPage)
  motionPreference.addEventListener('change', updateBannerVideoPreference)

  const revealItems = document.querySelectorAll(
    '.about-image-wrap, .program-card, .approach-card, .family-detail, .educator-card, .gallery-item, .testimonial-card',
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
  window.removeEventListener('hashchange', showPage)
  motionPreference?.removeEventListener('change', updateBannerVideoPreference)
})
</script>

<template>
  <header class="site-header" id="top">
    <nav class="nav container" aria-label="Primary navigation">
      <a class="header-logo" href="#home" @click="activePage === 'home' && showPage()" aria-label="Bloomora Home Childcare home">
        <span class="logo-flower"><img src="/media/bloomora-logo.jpg" alt="" /></span>
        <span class="logo-name"><img src="/media/bloomora-logo.jpg" alt="Bloomora Home Childcare" /></span>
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
        <a v-for="(label, key) in pages" :key="key" :href="'#' + key"
          :aria-current="activePage === key ? 'page' : undefined"
          @click="activePage === key && showPage()">{{ label }}</a>
      </div>
    </nav>
  </header>

  <main :data-page="activePage">
    <section v-show="activePage === 'home'" class="hero">
      <div class="container hero-grid">
        <div class="hero-copy">
          <p class="eyebrow"><span></span> Opening January 25 · Foothill Ranch, CA</p>
          <h1>Where little<br /><em>minds blossom.</em></h1>
          <p class="hero-lead">Now enrolling at Bloomora Home Childcare. In our small group, each child gets individual attention and room to learn through play.</p>
          <div class="trust-row" aria-label="Care highlights">
            <div><strong>Ages</strong><span>6 months to 5 years</span></div>
            <div><strong>Mon–Fri</strong><span>8 AM to 5 PM</span></div>
            <div><strong>Licensed</strong><span>CPR &amp; first aid certified</span></div>
          </div>
          <div class="home-moments">
            <img src="/media/play-and-storytime.png" alt="Illustration of a toddler stacking wooden blocks" />
            <img src="/media/play-and-storytime.png" alt="Illustration of a caregiver and child reading an animal book together" />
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
              poster="/media/playtime-loop.jpg"
              aria-hidden="true"
            >
              <source src="/media/playtime-loop.mp4" type="video/mp4" />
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

    <section v-show="activePage === 'about'" class="about section">
      <div class="container about-grid">
        <div class="about-image-wrap">
          <img src="https://images.unsplash.com/photo-1596464716127-f2a82984de30?auto=format&fit=crop&w=850&q=85" alt="Illustrative photo of a child enjoying a creative activity" loading="lazy" />
          <div class="experience-badge"><strong>Play</strong><span>learn<br />together</span></div>
        </div>
        <div class="about-copy">
          <p class="section-kicker">About Bloomora</p>
          <h2>A place to feel <em>at home.</em></h2>
          <p>We learn what comforts each child and what sparks their curiosity. Familiar routines help children feel secure as they make friends and grow more independent.</p>
          <div class="feature-list">
            <div class="feature">
              <span class="feature-icon">✦</span>
              <div><strong>CPR and first aid certified</strong><p>Our Montessori-trained teacher is certified in CPR and first aid.</p></div>
            </div>
            <div class="feature">
              <span class="feature-icon">☀</span>
              <div><strong>Learning through play</strong><p>Age-appropriate activities invite children to ask questions and create.</p></div>
            </div>
            <div v-for="item in approachItems" :key="item.title" class="feature">
              <span class="feature-icon" aria-hidden="true">{{ item.icon }}</span>
              <div><strong>{{ item.title }}</strong><p>{{ item.description }}</p></div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <section v-show="activePage === 'activities'" class="programs section">
      <div class="container">
        <div class="section-heading centered">
          <p class="section-kicker">Learning through play</p>
          <h2>Discovery, creativity <em>and joy.</em></h2>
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
              <a class="program-link" href="#contact">Enrollment details <b aria-hidden="true">→</b></a>
            </div>
          </article>
        </div>
      </div>
    </section>

    <section v-show="activePage === 'contact'" class="family-guide section">
      <div class="container">
        <div class="section-heading">
          <p class="section-kicker">Contact Bloomora</p>
          <h2>Plan a <em>visit.</em></h2>
          <p>Tell us a little about your child, when you’d like to start, and what a good day of care looks like for your family.</p>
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
            <h3>Hours &amp; availability</h3>
            <p v-if="siteContent.scheduleOptions.length">{{ siteContent.scheduleOptions.join(' · ') }}</p>
            <p v-else>Schedule options have not been provided yet. Ask about available arrangements and hours.</p>
            <p v-if="siteContent.availability">{{ siteContent.availability }}</p>
          </article>
          <article class="family-detail">
            <span class="approach-icon" aria-hidden="true">♡</span>
            <h3>Before you visit</h3>
            <p>We open January 25 in Foothill Ranch, CA 92610. Call ahead to schedule a visit.</p>
            <a class="text-link family-contact-button" href="tel:+18182399189">818-239-9189</a>
          </article>
        </div>
      </div>
    </section>

    <section v-if="activePage === 'about' && siteContent.educator?.name && siteContent.educator?.biography" class="educator section">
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

    <section v-if="activePage === 'activities' && siteContent.gallery.length" class="gallery section">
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

    <section v-if="activePage === 'about' && siteContent.testimonials.length" class="testimonials section">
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


    <section v-show="activePage === 'home'" class="container section bloom-story">
      <h2>Our mission at <em>Bloomora Home Childcare</em></h2>
      <p>We think of every child as a little seed. Some are quick to reach for something new. Others like to watch for a while before joining in. At Bloomora, there’s room for both.</p>
      <p>Our mission is to give children a safe, loving home where they feel confident asking questions, trying new things, and learning through play. We choose activities that suit each child’s age and build on what catches their attention.</p>
      <p>We work with families to celebrate the small moments that mark a big change for a child, like inviting a friend to play or trying again when a tower tumbles.</p>

      <h3>Licensed home childcare in Foothill Ranch</h3>
      <p>We welcome children <strong>from 6 months to 5 years old</strong>. Our small group gives our Montessori-trained teacher time to get to know each child and offer individual attention.</p>
      <p><strong>Monday through Friday, 8 AM to 5 PM</strong></p>

      <h3>A day of discovery</h3>
      <p>A morning in the garden might start with a question about a tiny sprout and end with a drawing of how tall it might grow. We balance outdoor play, music, and movement with stories and quiet time.</p>

      <h3>Fresh, homemade meals and snacks</h3>
      <p>We prepare food at home with fresh ingredients. At the table, children can explore different flavors and build healthy habits at their own pace.</p>
    </section>
  </main>

  <footer v-show="activePage === 'home'" class="footer">
    <div class="container footer-grid">
      <div>
        <a class="brand brand-footer" href="#home" @click="activePage === 'home' && showPage()">
          <span class="brand-mark" aria-hidden="true"><svg viewBox="0 0 48 48"><path d="M24 39V24M24 26c-7 0-12-5-12-12 7 0 12 5 12 12Zm0-5c0-6 5-11 12-11 0 7-5 11-12 11Z" /></svg></span>
          <span>Bloomora<strong class="brand-sub">Home Childcare</strong></span>
        </a>
        <p>Play • Learn • Grow</p>
        <p class="media-credit">Banner video: <a href="https://www.pexels.com/video/mother-and-child-sitting-on-the-floor-9346291/">Anna Pou on Pexels</a> and <a href="https://mixkit.co/free-stock-video/little-girl-playing-with-her-legos-42196/">Mixkit</a></p>
      </div>
      <div class="footer-explore"><strong>Explore</strong><p><template v-for="(label, key) in pages" :key="key"><a :href="'#' + key" @click="activePage === key && showPage()">{{ label }}</a><br /></template></p></div>
      <div class="footer-visit"><strong>Contact</strong><p v-if="contactEmail"><a :href="`mailto:${contactEmail}`">{{ contactEmail }}</a></p><p v-else>Foothill Ranch, CA 92610 · <a href="tel:+18182399189">818-239-9189</a></p><a v-for="social in siteContent.socialLinks" :key="social.url" class="social-link" :href="social.url" target="_blank" rel="noopener noreferrer">{{ social.label }}</a></div>
    </div>
    <div class="container footer-bottom"><span>© 2026 Bloomora Home Childcare</span><span>Made with care ♥</span></div>
  </footer>

  <section class="cta-section compact-enrollment">
    <div class="container cta-card">
      <div>
        <p class="section-kicker">Now enrolling · Limited spots</p>
        <h2>Call <em><a href="tel:+18182399189">818-239-9189</a></em> to enroll.</h2>
      </div>
      <a v-if="contactEmail" class="button button-light" :href="`mailto:${contactEmail}`">Email about a visit <span aria-hidden="true">→</span></a>
    </div>
  </section>


</template>
