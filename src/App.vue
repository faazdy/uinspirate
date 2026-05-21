<script setup>
import { onMounted, onUnmounted } from 'vue'
import projects from './assets/data'
import Nav from './components/Nav.vue'

const features = [
  { tag: 'UI Clones', title: 'REAL<br>INTERFACES', variant: 'c-red', orb: '#ff3300', pos: 'top:-50px;right:-50px' },
  { tag: 'Vue 3', title: 'MODERN<br>STACK', variant: 'c-teal', orb: '#00cc70', pos: 'bottom:-60px;left:-30px' },
  { tag: 'Demos Live', title: 'LIVE<br>DEMOS', variant: 'c-amber', orb: '#ff9900', pos: 'top:-60px;right:-60px' },
  { tag: 'Inspiration', title: 'TOP<br>BRANDS', variant: 'c-slate', orb: '#5566ff', pos: 'bottom:-40px;right:-40px' }
]

const stack = ['Vue 3', 'Vite', 'CSS', 'JavaScript', 'Vercel', 'GitHub', 'Framer', 'React', 'Vanilla']

const components = [
  { name: 'Landing Pages', tag: 'Layout', num: '01' },
  { name: 'Social Apps', tag: 'Clone', num: '02' },
  { name: 'Dashboards', tag: 'UI', num: '03' },
  { name: 'Animations', tag: 'Motion', num: '06' }
]

let io = null

onMounted(() => {
  io = new IntersectionObserver(
    (entries) => {
      entries.forEach((e) => {
        if (e.isIntersecting) {
          e.target.classList.add('vis')
          io.unobserve(e.target)
        }
      })
    },
    { threshold: 0.06 }
  )
  document.querySelectorAll('.anim').forEach((el) => io.observe(el))
})

onUnmounted(() => io?.disconnect())
</script>

<template>
  <Nav />

  <main>
    <!-- Hero -->
    <div class="w anim">
      <section class="hero">
        <p class="hero-top">
          Colección de interfaces inspiradas en productos reales. Clones, landing pages y demos construidos con Vue —
          listos para explorar.
        </p>
        <div>
          <h1 class="hero-wordmark">UI<br>INSPIRED</h1>
          <p class="hero-sub">UI Showcase &nbsp;·&nbsp; Vue 3 &nbsp;·&nbsp; Open Demos</p>
        </div>
      </section>
    </div>

    <!-- Projects -->
    <div class="w anim" id="projects">
      <section class="journal">
        <div class="journal-header">
          <h2 class="journal-title">PROJECTS</h2>
          <a href="https://leorengifodev.vercel.app/" target="_blank" rel="noopener" class="journal-link">Ver portfolio
            →</a>
        </div>
        <div class="journal-grid">
          <a v-for="project in projects" :key="project.projectName" :href="project.url" target="_blank" rel="noopener"
            class="jcard">
            <div class="jcard-img" :class="project.gradient">
              <img v-if="project.imageUrl" :src="project.imageUrl" :alt="project.projectName" class="jcard-photo" />
            </div>
            <div class="jcard-body">
              <p class="jcard-tag">{{ project.tag }}</p>
              <p class="jcard-title">{{ project.projectName }}</p>
              <p class="jcard-inspo">Inspired by <span>{{ project.inspiration }}</span></p>
            </div>
          </a>
        </div>
      </section>
    </div>
    <!-- Feature cards -->
    <div class="g2" id="stack">
      <div v-for="(f, i) in features" :key="f.tag" class="fc anim" :class="[f.variant, `d${i + 1}`]">
        <div class="orb" :style="`width:200px;height:200px;background:${f.orb};${f.pos}`" />
        <span class="tag">{{ f.tag }}</span>
        <div class="big" v-html="f.title" />
      </div>
    </div>

    <!-- About -->
    <div class="w anim" id="about">
      <section class="about">
        <div>
          <div class="about-eyebrow">About &nbsp;·&nbsp; 01</div>
          <h2 class="about-title">ABOUT<br>UIINSPIRED</h2>
        </div>
        <div class="about-right">
          <p>
            UIInspired es un showcase de proyectos front-end inspirados en interfaces de marcas reconocidas. Cada demo
            replica patrones de diseño, layout y experiencia de usuario del producto original.
          </p>
          <p>
            Construido con Vue 3 y Vite. Sin frameworks CSS pesados — estilos propios, tokens de diseño y componentes
            modulares para aprender haciendo clones reales.
          </p>
        </div>
      </section>
    </div>

    <!-- Stats -->
    <div class="w anim">
      <section class="stats">
        <h2 class="stats-label">BUILT FOR BUILDERS.</h2>
        <div class="clients">
          <div v-for="s in stack" :key="s" class="chip">{{ s }}</div>
        </div>
        <div class="stats-grid">
          <div class="stat">
            <div class="stat-n">{{ projects.length }}<sup>+</sup></div>
            <div class="stat-l">Proyectos en showcase</div>
          </div>
          <div class="stat">
            <div class="stat-n">Vue<sup>3</sup></div>
            <div class="stat-l">Composition API</div>
          </div>
          <div class="stat">
            <div class="stat-n">100<sup>%</sup></div>
            <div class="stat-l">Responsive design</div>
          </div>
          <div class="stat">
            <div class="stat-n">0<sup>ms</sup></div>
            <div class="stat-l">Build con Vite</div>
          </div>
        </div>
      </section>
    </div>

    <!-- Split -->
    <div class="split anim">
      <div class="scard">
        <p class="scard-label">Categorías</p>
        <h3 class="scard-title">TIPOS</h3>
        <div class="svc-list">
          <div v-for="c in components" :key="c.num" class="svc-item">
            <span>{{ c.name }}</span>
            <span class="svc-tag">{{ c.tag }}</span>
            <span class="svc-num">{{ c.num }}</span>
          </div>
        </div>
      </div>
      <div class="scard">
        <p class="scard-label">Milestones</p>
        <h3 class="scard-title">NUMBERS</h3>
        <div class="ms-list">
          <div class="ms-item">
            <div class="ms-n">{{ projects.length }}<sup>+</sup></div>
            <div class="ms-l">Demos publicadas</div>
          </div>
          <div class="ms-item">
            <div class="ms-n">5<sup>+</sup></div>
            <div class="ms-l">Categorías de UI</div>
          </div>
          <div class="ms-item">
            <div class="ms-n">∞<sup></sup></div>
            <div class="ms-l">Inspiración por venir</div>
          </div>
        </div>
      </div>
    </div>



    <!-- Contact -->
    <div class="w anim" id="contact">
      <section class="contact">
        <div>
          <p class="contact-eyebrow">Get in touch &nbsp;·&nbsp; 04</p>
          <h2 class="contact-title">GET IN<br>TOUCH</h2>
          <p class="contact-sub">
            ¿Te gustó algún proyecto? ¿Quieres colaborar o ver más demos? Visita el portfolio del desarrollador.
          </p>
          <a href="https://leorengifodev.vercel.app/" target="_blank" rel="noopener" class="contact-email">
            LEORENGIFODEV →
          </a>
        </div>
        <div class="contact-cta-block">
          <p class="contact-cta-label">Enlaces rápidos</p>
          <a href="#projects" class="contact-cta-btn">Ver proyectos →</a>
          <a href="https://leorengifodev.vercel.app/" target="_blank" rel="noopener" class="contact-cta-btn outline">
            Portfolio completo →
          </a>
        </div>
      </section>
    </div>
  </main>

  <footer>
    <div class="footer-top">
      <div>
        <div class="footer-brand">UIInspired</div>
        <div class="footer-sub">UI Showcase &nbsp;·&nbsp; Vue 3 &nbsp;·&nbsp; Demos</div>
      </div>
      <a href="https://leorengifodev.vercel.app/" target="_blank" rel="noopener" class="footer-email">
        LEORENGIFODEV
      </a>
      <nav class="fnav">
        <a href="#">Home</a>
        <a href="#projects">Projects</a>
        <a href="#about">About</a>
        <a href="#stack">Stack</a>
        <a href="#contact">Contact</a>
      </nav>
    </div>
    <div class="footer-bottom">
      <p class="footer-copy">© 2026 UIInspired — Made with intention.</p>
      <p class="footer-tag">Built by Leo Rengifo &nbsp;·&nbsp; Colombia</p>
    </div>
  </footer>
</template>

<style scoped>
/* Hero */
.hero {
  background: var(--white);
  color: var(--black);
  display: grid;
  grid-template-columns: 1fr auto;
  align-items: end;
  padding: 3rem 3rem 0;
  min-height: 50vh;
  position: relative;
}

.hero-top {
  position: absolute;
  top: 2.5rem;
  right: 3rem;
  max-width: 260px;
  font-size: 0.8rem;
  line-height: 1.7;
  color: rgba(10, 10, 10, 0.45);
}

.hero-wordmark {
  font-family: var(--ff-d);
  font-weight: 800;
  font-size: clamp(4rem, 10vw, 9rem);
  letter-spacing: -0.07em;
  line-height: 0.88;
}

.hero-sub {
  font-size: 0.68rem;
  letter-spacing: 0.14em;
  text-transform: uppercase;
  color: rgba(10, 10, 10, 0.35);
  margin-top: 0.75rem;
  font-family: var(--ff-d);
}



/* Grid 2x2 */
.g2 {
  width: calc(100% - 1.25rem);
  margin: var(--gap) auto;
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: var(--gap);
}

.fc {
  border-radius: var(--r);
  overflow: hidden;
  position: relative;
  min-height: 280px;
  display: flex;
  flex-direction: column;
  justify-content: flex-end;
  padding: 2rem;
}

.fc::before {
  content: '';
  position: absolute;
  inset: 0;
  background: linear-gradient(to top, rgba(0, 0, 0, 0.6) 0%, transparent 55%);
  z-index: 1;
}

.fc>* {
  position: relative;
  z-index: 2;
}

.fc .tag {
  position: absolute;
  top: 1.5rem;
  left: 2rem;
  z-index: 2;
  font-size: 0.62rem;
  font-weight: 700;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  color: rgba(255, 255, 255, 0.5);
  font-family: var(--ff-d);
}

.fc .big {
  font-family: var(--ff-d);
  font-weight: 800;
  font-size: clamp(1.75rem, 3.5vw, 2.75rem);
  letter-spacing: -0.05em;
  line-height: 1;
  color: #fff;
}

.fc .orb {
  position: absolute;
  border-radius: 50%;
  filter: blur(55px);
  opacity: 0.45;
  z-index: 0;
  pointer-events: none;
}

.c-red {
  background:
    radial-gradient(ellipse 65% 55% at 25% 35%, #8b1500 0%, transparent 55%),
    linear-gradient(135deg, #660708 0%, #1a0404 100%);
}

.c-teal {
  background:
    radial-gradient(ellipse 60% 55% at 75% 30%, #0d4a38 0%, transparent 55%),
    linear-gradient(135deg, #083024 0%, #030f0a 100%);
}

.c-amber {
  background:
    radial-gradient(ellipse 70% 55% at 50% 40%, #7a4400 0%, transparent 55%),
    linear-gradient(135deg, #3a2000 0%, #120900 100%);
}

.c-slate {
  background:
    radial-gradient(ellipse 60% 55% at 60% 35%, #1c2040 0%, transparent 55%),
    linear-gradient(135deg, #0e1020 0%, #04040c 100%);
}

/* About */
.about {
  display: grid;
  grid-template-columns: 1fr 1fr;
  align-items: center;
  gap: 3rem;
  padding: 4rem 3rem;
  background:
    radial-gradient(ellipse 80% 70% at 55% 50%, #b85500 0%, transparent 60%),
    radial-gradient(ellipse 50% 50% at 15% 80%, #7a3200 0%, transparent 55%),
    linear-gradient(135deg, #7a4000 0%, #280e00 100%);
}

.about-eyebrow {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  border: 1px solid rgba(255, 255, 255, 0.2);
  border-radius: 999px;
  padding: 4px 12px;
  font-size: 0.62rem;
  font-weight: 700;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  color: rgba(255, 255, 255, 0.45);
  margin-bottom: 0.75rem;
  font-family: var(--ff-d);
}

.about-title {
  font-family: var(--ff-d);
  font-weight: 800;
  font-size: clamp(3rem, 7vw, 6.5rem);
  letter-spacing: -0.07em;
  line-height: 0.88;
  color: #fff;
}

.about-right p {
  font-size: 0.9375rem;
  color: rgba(255, 255, 255, 0.6);
  line-height: 1.75;
}

.about-right p+p {
  margin-top: 1rem;
}

/* Stats */
.stats {
  background: var(--black-2);
  border: 1px solid var(--dim3);
  padding: 3rem;
}

.stats-label {
  font-family: var(--ff-d);
  font-weight: 800;
  font-size: clamp(1.75rem, 4vw, 3.5rem);
  letter-spacing: -0.05em;
  margin-bottom: 2rem;
}

.clients {
  display: flex;
  flex-wrap: wrap;
  gap: 0.75rem;
  margin-bottom: 2.5rem;
}

.chip {
  padding: 0.6rem 1.25rem;
  border-radius: 999px;
  background: var(--black-3);
  border: 1px solid var(--dim3);
  font-size: 0.78rem;
  color: var(--dim);
  font-family: var(--ff-d);
  font-weight: 600;
  transition: border-color 0.2s, color 0.2s;
}

.chip:hover {
  border-color: var(--dim2);
  color: var(--white);
}

.stats-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 1px;
  background: var(--dim3);
}

.stat {
  padding: 1.75rem;
  background: var(--black-2);
}

.stat-n {
  font-family: var(--ff-d);
  font-weight: 800;
  font-size: clamp(2rem, 5vw, 3.75rem);
  letter-spacing: -0.06em;
  line-height: 1;
  margin-bottom: 0.4rem;
}

.stat-n sup {
  font-size: 0.38em;
  color: var(--dim);
  vertical-align: super;
  font-weight: 400;
}

.stat-l {
  font-size: 0.78rem;
  color: var(--dim);
  line-height: 1.4;
}

/* Split */
.split {
  width: calc(100% - 1.25rem);
  margin: var(--gap) auto;
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: var(--gap);
}

.scard {
  border-radius: var(--r);
  background: var(--black-2);
  border: 1px solid var(--dim3);
  padding: 2.5rem;
}

.scard-label {
  font-size: 0.62rem;
  font-weight: 700;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  color: var(--dim2);
  margin-bottom: 1.25rem;
  font-family: var(--ff-d);
}

.scard-title {
  font-family: var(--ff-d);
  font-weight: 800;
  font-size: clamp(1.5rem, 3vw, 2.25rem);
  letter-spacing: -0.05em;
  margin-bottom: 1.5rem;
}

.svc-list {
  display: flex;
  flex-direction: column;
}

.svc-item {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0.9rem 0;
  border-bottom: 1px solid var(--dim3);
  font-size: 0.875rem;
  color: var(--dim);
  transition: color 0.2s;
}

.svc-item:hover {
  color: var(--white);
}

.svc-item:last-child {
  border-bottom: none;
}

.svc-num {
  font-family: var(--ff-m);
  font-size: 0.65rem;
  color: var(--dim2);
}

.svc-tag {
  font-size: 0.6rem;
  padding: 2px 8px;
  border-radius: 999px;
  border: 1px solid var(--dim3);
  color: var(--dim2);
}

.ms-list {
  display: flex;
  flex-direction: column;
}

.ms-item {
  padding: 1.5rem 0;
  border-bottom: 1px solid var(--dim3);
}

.ms-item:last-child {
  border-bottom: none;
}

.ms-n {
  font-family: var(--ff-d);
  font-weight: 800;
  font-size: clamp(2.5rem, 6vw, 4.5rem);
  letter-spacing: -0.06em;
  line-height: 1;
  color: #fff;
}

.ms-n sup {
  font-size: 0.3em;
  color: var(--dim);
  vertical-align: super;
}

.ms-l {
  font-size: 0.78rem;
  color: var(--dim);
  margin-top: 0.2rem;
}

/* Journal / Projects */
.journal {
  background: var(--black-2);
  border: 1px solid var(--dim3);
  padding: 3rem;
}

.journal-header {
  display: flex;
  align-items: baseline;
  justify-content: space-between;
  margin-bottom: 2.5rem;
}

.journal-title {
  font-family: var(--ff-d);
  font-weight: 800;
  font-size: clamp(2rem, 5vw, 4rem);
  letter-spacing: -0.05em;
}

.journal-link {
  font-size: 0.8rem;
  color: var(--dim);
  display: flex;
  align-items: center;
  gap: 6px;
  transition: color 0.15s;
}

.journal-link:hover {
  color: var(--white);
}

.journal-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 1rem;
}

.jcard {
  border-radius: 18px;
  overflow: hidden;
  background: var(--black-3);
  transition: transform 0.2s;
}

.jcard:hover {
  transform: translateY(-4px);
}

.jcard-img {
  height: 700px;
  position: relative;
  overflow: hidden;
}

.jcard-photo {
  width: 100%;
  height: 100%;
  object-fit: cover;
  opacity: 0.85;
  transition: transform 0.3s, opacity 0.3s;
}

.jcard:hover .jcard-photo {
  transform: scale(1.04);
  opacity: 1;
}

.ji1 {
  background:
    radial-gradient(ellipse at 40% 60%, #7a1500 0%, transparent 60%),
    linear-gradient(135deg, #350800, #0f0300);
}

.ji2 {
  background:
    radial-gradient(ellipse at 50% 40%, #7a5a00 0%, transparent 60%),
    linear-gradient(135deg, #302000, #100b00);
}

.ji3 {
  background:
    radial-gradient(ellipse at 60% 50%, #165040 0%, transparent 60%),
    linear-gradient(135deg, #082a1e, #020e08);
}

.jcard-body {
  padding: 1.25rem;
}

.jcard-tag {
  font-size: 0.6rem;
  font-weight: 700;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  color: var(--dim2);
  margin-bottom: 0.5rem;
  font-family: var(--ff-d);
}

.jcard-title {
  font-family: var(--ff-d);
  font-weight: 700;
  font-size: 0.95rem;
  letter-spacing: -0.02em;
  line-height: 1.35;
  color: var(--white);
}

.jcard-inspo {
  font-size: 0.78rem;
  color: var(--dim);
  margin-top: 0.35rem;
}

.jcard-inspo span {
  color: var(--white);
  font-weight: 500;
}

/* Contact */
.contact {
  background: var(--black);
  border: 1px solid var(--dim3);
  padding: 4rem 3rem;
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 4rem;
  align-items: start;
}

.contact-eyebrow {
  font-size: 0.62rem;
  font-weight: 700;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  color: var(--dim2);
  margin-bottom: 1rem;
  font-family: var(--ff-d);
}

.contact-title {
  font-family: var(--ff-d);
  font-weight: 800;
  font-size: clamp(2.5rem, 5vw, 4.5rem);
  letter-spacing: -0.07em;
  line-height: 0.9;
  margin-bottom: 1.25rem;
  color: #fff;
}

.contact-sub {
  font-size: 0.9rem;
  color: var(--dim);
  line-height: 1.7;
  max-width: 340px;
}

.contact-email {
  display: inline-block;
  margin-top: 1.75rem;
  font-family: var(--ff-d);
  font-weight: 700;
  font-size: 1rem;
  letter-spacing: -0.02em;
  color: #fff;
  border-bottom: 1px solid var(--dim2);
  padding-bottom: 4px;
  transition: border-color 0.15s;
}

.contact-email:hover {
  border-color: #fff;
}

.contact-cta-block {
  display: flex;
  flex-direction: column;
  gap: 1rem;
  align-self: center;
}

.contact-cta-label {
  font-size: 0.62rem;
  font-weight: 700;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  color: var(--dim2);
  font-family: var(--ff-d);
  margin-bottom: 0.25rem;
}

.contact-cta-btn {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  padding: 12px 24px;
  border-radius: 999px;
  background: var(--white);
  color: var(--black);
  font-family: var(--ff-d);
  font-weight: 700;
  font-size: 0.875rem;
  width: fit-content;
  transition: opacity 0.15s, transform 0.2s cubic-bezier(0.34, 1.56, 0.64, 1);
}

.contact-cta-btn:hover {
  opacity: 0.85;
  transform: scale(0.98);
}

.contact-cta-btn.outline {
  background: transparent;
  color: var(--white);
  border: 1px solid var(--dim3);
}

.contact-cta-btn.outline:hover {
  border-color: var(--dim2);
  transform: none;
}

/* Footer */
footer {
  width: calc(100% - 1.25rem);
  margin: var(--gap) auto var(--gap);
  border-radius: var(--r);
  background: var(--black-2);
  border: 1px solid var(--dim3);
  padding: 2.5rem 3rem;
}

.footer-top {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  margin-bottom: 2rem;
  padding-bottom: 2rem;
  border-bottom: 1px solid var(--dim3);
  flex-wrap: wrap;
  gap: 2rem;
}

.footer-brand {
  font-family: var(--ff-d);
  font-weight: 800;
  font-size: 1.4rem;
  letter-spacing: -0.05em;
  margin-bottom: 0.35rem;
}

.footer-sub {
  font-size: 0.7rem;
  color: var(--dim2);
  letter-spacing: 0.08em;
  text-transform: uppercase;
}

.footer-email {
  font-family: var(--ff-d);
  font-weight: 700;
  font-size: 1.25rem;
  letter-spacing: -0.03em;
  color: var(--dim);
  transition: color 0.15s;
}

.footer-email:hover {
  color: var(--white);
}

.fnav {
  display: flex;
  gap: 2rem;
  flex-wrap: wrap;
}

.fnav a {
  font-size: 0.8rem;
  color: var(--dim);
  transition: color 0.15s;
}

.fnav a:hover {
  color: var(--white);
}

.footer-bottom {
  display: flex;
  align-items: center;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 0.75rem;
}

.footer-copy,
.footer-tag {
  font-size: 0.72rem;
  color: var(--dim2);
}

.footer-tag {
  font-style: italic;
}

@media (max-width: 640px) {

  .hero,
  .about,
  .stats,
  .journal,
  .contact {
    padding: 2rem 1.5rem;
  }

  footer {
    padding: 1.75rem 1.5rem;
    border-radius: 20px;
  }
}
</style>
