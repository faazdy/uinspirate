<template>
  <nav>
    <a href="#" class="nav-logo">UIInspired<sub>Showcase</sub></a>
    <div class="nav-links">
      <a href="#projects">Projects</a>
      <a href="#about">About</a>
      <a href="#stack">Stack</a>
      <a href="#contact">Contact</a>
    </div>
    <a href="https://leorengifodev.vercel.app/" target="_blank" rel="noopener" class="nav-cta">Developer →</a>
  </nav>
</template>

<style scoped>
nav {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  z-index: 100;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0 2.5rem;
  height: 58px;
  background: rgba(10, 10, 10, 0.8);
  backdrop-filter: blur(20px);
  -webkit-backdrop-filter: blur(20px);
  border-bottom: 1px solid var(--dim3);
}

.nav-logo {
  font-family: var(--ff-d);
  font-weight: 800;
  font-size: 1rem;
  letter-spacing: -0.04em;
}

.nav-logo sub {
  font-size: 0.5rem;
  font-weight: 400;
  color: var(--dim);
  vertical-align: super;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  margin-left: 4px;
}

.nav-links {
  display: flex;
  gap: 0;
}

.nav-links a {
  font-size: 0.8rem;
  color: var(--dim);
  padding: 6px 14px;
  transition: color 0.15s;
}

.nav-links a:hover {
  color: var(--white);
}

.nav-cta {
  font-family: var(--ff-d);
  font-weight: 700;
  font-size: 0.8rem;
  padding: 8px 18px;
  border-radius: 999px;
  background: var(--white);
  color: var(--black);
  transition: opacity 0.15s;
}

.nav-cta:hover {
  opacity: 0.85;
}

@media (max-width: 640px) {
  nav {
    padding: 0 1rem;
  }
}
</style>
